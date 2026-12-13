# 02 · Protokollspezifikation – Positions-Datagramm, GeoJSON, MQTT

| Feld | Wert |
|---|---|
| Status | Draft v0.1 (2026-12-11) |
| Grundlage | [01-user-stories.md](./01-user-stories.md) (US-02/03/09/15/18/19/21, D3–D5, D10) |
| Scope | Funk-Payload (Sender → MeshCore-GroupData), Sender-/Host-Konfiguration, GeoJSON-Schema, MQTT-Topics, Host-Dekodierung inkl. Testvektoren. **Nicht** enthalten: konkrete CLI-Syntax und Code-Integration (Artefakt 03), Web-Karte (Phase 2, US-20). |

## 1. Überblick und Versionierung

- Transport im MeshCore-Netz: `PAYLOAD_TYPE_GRP_DATA` in einem konfigurierten
  Gruppenkanal (kein Chat, US-01).
- Anwendungs-Datentyp: **`data_type = 0xFF01`** (Little Endian) bis zur
  offiziellen Registrierung (D10).
- Formatversion **v1**: fester Payload von **29 Byte** (inkl. 3 Byte
  Gerätezusatz, s. u.). Änderungen am Layout ⇒ neuer `data_type` oder neue
  Formatversion; Empfänger akzeptieren in v1 nur exakt 29 Byte.
- Alle Integer Little Endian (MeshCore-Konvention, `docs/payloads.md`).

## 2. Einbettung in MeshCore GroupData

GroupData-Struktur (`BaseChatMesh::sendGroupData`, `docs/payloads.md`):

| Ebene | Inhalt | Größe |
|---|---|---|
| Mesh-Payload | Kanal-Hash (1) + MAC (2) + Chiffretext | 35 Byte |
| Chiffretext (AES, auf 16-Byte-Block aufgefüllt) | `data_type` u16 + `data_len` u8 + Daten | 32 Byte (29 Daten + 3 Kopf = 32, kein Padding-Überhang) |
| Paket beim Sender (Flood, Pfad leer) | Header 1 + Path-Länge 1 + Mesh-Payload | **37 Byte roh** (Airtime-Basis, US-21/§7) |

Hinweis: Optionale Transport-Codes (Region-Scope, +4 Byte) und Pfad-Hashes je
Hop (+1 Byte/Hop bei Hash-Größe 1) verlängern Weiterleitungen, nicht die
Erstsendung. Payloads **bis 29 Byte** kosten gleich viel Airtime; das 30. Byte
würde auf den nächsten AES-Block (48 Byte Chiffretext) springen (§7).

## 3. Payload-Layout v1 (29 Byte)

| Offset | Größe | Feld | Typ / Einheit | Gültig / Sentinel |
|---:|---:|---|---|---|
| 0 | 8 | `kennung` | ASCII, Format `[a-z]{4}[0-9]{4}` (D4) | Pflichtfeld, sonst nicht senden |
| 8 | 4 | `latitude_e6` | i32, Grad ×1e6 | −90 000 000…90 000 000; `INT32_MIN` = ungültig (empfängerseitig verwerfen) |
| 12 | 4 | `longitude_e6` | i32, Grad ×1e6 | −180 000 000…180 000 000; `INT32_MIN` = ungültig |
| 16 | 2 | `course_cdeg` | u16, 0,01° (0…35999) | `0xFFFF` = unbekannt (inkl. Stillstand, US-02). *Hinweis:* 1°-Auflösung würde kein Byte sparen (360 Werte passen nicht in u8) – die Zentigrad-Auflösung bleibt in v1 ungeprüft stehen, eine „Zusammenstreichung“ ist erst bei konkretem Bytebedarf Thema einer neuen Formatversion. |
| 18 | 2 | `speed_kmh_x10` | u16, 0,1 km/h | `0xFFFF` = unbekannt |
| 20 | 1 | `hdop10` | u8, HDOP ×10 (Provider-Nativformat) | 255 = unbekannt |
| 21 | 4 | `fix_time_unix` | u32, Sekunden seit Epoch (**UTC**, D5) | 0 = unbekannt/Uhr nicht gesetzt |
| 25 | 1 | `flags` | Bitfeld, s. §4 | — |
| 26 | 1 | `tank_percent` | u8, % (0…100) | 255 = unbekannt (kein Tank/keine Quelle) |
| 27 | 2 | `generator_power_dkva` | u16 LE, 0,1 kVA | `0xFFFF` = unbekannt (kein Generator/keine Quelle) |

Feldherkunft (Sender, D3): Breite/Länge/Zeit aus dem erweiterten
`LastFix`-Snapshot; Speed/Kurs/HDOP aus denselben Snapshot-Feldern
(MicroNMEA-Pfad; Rak-I2C-Pfad liefert sie zunächst als unbekannt/Sentinel).
Umrechnungen nur im Sender beim Packen: Kurs Milligrad → Zentigrad (/10),
Speed Knoten×1000 → km/h×10, HDOP unverändert (Zehntel).

## 4. Flags-Byte (Offset 25)

| Bit | Maske | Bedeutung |
|---:|---|---|
| 0 | `0x01` | `course_valid` — 0 ⇒ `course_cdeg` ist `0xFFFF` zu senden |
| 1 | `0x02` | `stationary_mode` — Sender war bei dieser Meldung im zeitgesteuerten Stillstands-Modus (US-04) |
| 2 | `0x04` | `time_valid` — `fix_time_unix` stammt aus GPS-gesyncter Zeit; 0 ⇒ Empfänger behandelt Zeit als unverifiziert |
| 3–4 | `0x18` | `fix_mode` = Provider-Wert (0 = unbekannt, 2 = 2D, 3 = 3D), um 3 bit-shifted |
| 5–7 | `0xE0` | reserviert: Sender 0, Empfänger ignorieren |

## 5. Sende- und Gültigkeitsregeln (Sender)

1. **Nur mit gültigem Fix senden** (US-07, D8): kein Payload mit
   Sentinel-Koordinaten, kein Senden ohne Fix und in v1 auch **kein**
   Status-/Heartbeat-Datagramm ohne Position. Zeitstempel 0 ist zulässig,
   dann `time_valid = 0`.
2. **Kurs:** `0xFFFF` + Flag 0, wenn Kurs unbekannt **oder** die (geglättete)
   Geschwindigkeit unter der konfigurierten Kurs-Schwelle liegt (Stillstand,
   US-02). Der Empfänger leitet keinen Kurs aus der Segmentrichtung ab.
3. **Zusatzwerte:** `tank_percent`/`generator_power_dkva` nur mit echter
   Quelle (Tanksensor/Fahrzeugdaten bzw. Generator-Regler, US-16), sonst
   Sentinel — niemals erfundene 0-Werte für „keine Quelle“.
4. **Kennung:** Konfigurierte, zum Gerät fest zugeordnete Kennung im
   Format `[a-z]{4}[0-9]{4}` (Großbuchstaben werden bei der Konfiguration
   in Kleinbuchstaben normalisiert). Ohne Kennung oder ohne gültigen
   Zielkanal wird nicht gesendet (US-05).
5. **Trigger** (Delta-Profil, `T_min`, Stillstand, Offset/Jitter) sind in
   [01-user-stories.md](./01-user-stories.md) US-03/US-04/US-13 festgelegt und
   hier nicht wiederholt; diese Spec legt nur die Codierung fest.
6. **Manueller Trigger ohne Override (D9):** Ein manueller Sende-Befehl
   respektiert `T_min` strikt; vor Ablauf wird er lokal mit Restzeit
   abgelehnt (kein Parameter/Bestätigungs-Override). Einzige Ausnahme ist die
   allererste Sendung nach Aktivierung ohne Vorgängersendung (US-10).

## 6. Konfiguration

### 6.1 Sender

**Konfigurationsweg (entschieden, D6):** Einzelne Werte über die
Companion-CLI (`examples/companion_radio/MyMesh.cpp::handleCommand`, lokal
über die serielle Konsole, gleicher Pfad wie die bestehenden
`set …`-Kommandos):

```
set trk.<param> <wert>     # z. B. "set trk.kennung odue2455", "set trk.enabled 1"
get trk.<param>            # Einzelwert lesen
get trk                    # Status-/Parameterübersicht (US-12)
```

Jedes `set` wird einzeln validiert (§6.1, US-06) und mit `OK`/`Error …`
quittiert; persistiert wird über die bestehenden Companion-Prefs
(`ConfigSerializer`, JSON-ähnliches Serialisat auf dem Gerät – internes
Format, keine externe Schnittstelle).

**Der Zielkanal wird mit-provisioniert (vor den `trk.*`-Parametern):**
Ein Tracker ohne passenden Gruppenkanal auf dem Gerät kann weder senden
noch (als Empfänger) entschlüsseln. Die Provisionierungskette des
Host-Werkzeugs (Artefakt 03) ist daher:

1. Kanäle enumerieren (`CMD_GET_CHANNEL`, 31) bis `NOT_FOUND` – die
   Slotzahl ist variantenabhängig (`MAX_GROUP_CHANNELS`). Freier Slot =
   leerer Name + Null-Secret; existiert ein Slot mit Zielnamen, dessen
   Secret nicht passt, ist das ein **Abbruch-Konflikt**, kein Überschreiben.
2. Kanal anlegen (`CMD_SET_CHANNEL`, 32): Index + Name (≤31 Zeichen) +
   **zufälliges 16-Byte-Secret je Zielgruppe** (128-Bit, Firmware-Stand).
   Öffentlicher Kanal und Hashtag-Kanäle (aus dem Namen ableitbares Secret,
   `docs/companion_protocol.md`) sind dafür **ungeeignet** – Positionen sind
   schützenswert und Fälschungsschutz ist NFR-01.
3. Erst dann Tracker-Parameter per CLI setzen, `channel_idx` auf den in
   Schritt 1/2 gefundenen Index, `enabled=1` zuletzt (§6.1).
4. Verifizieren: `CMD_GET_CHANNEL` (Name+Secret), `get trk` (Parameter) und
   `get trk.channel_idx` müssen zum Fleet-JSON passen.
5. **Empfänger-Node identisch provisionieren:** gleicher Name + gleiches
   Secret in *irgendeinem* freien Slot (der lokale Index darf vom Sender
   abweichen); erst dann liefert er unsere Datagramme an den Host (§9).

Das Secret liegt nur im Host-Provisioning-Store (Umgebungs-/Datei-Referenz,
**kein** Klartext-Secret im Repo) und auf den Geräten. Rotation =
Neu-Provisionierung aller Sender **und** Empfänger (Artefakt 03). **Kein JSON-Blob auf das Gerät:**
Die serielle CLI ist zeilenbasiert mit 80-Zeichen-Puffer
(`cli_command[80]`), ein Gesamt-JSON würde abgeschnitten. Stattdessen
führt die Verwaltung die Konfiguration als **JSON-Datei auf dem Host**
(Fleet-Konfiguration je Kennung) und ein Provisioning-Schritt übersetzt
sie in eine Folge einzelner `set`-Kommandos (Reihenfolge: `enabled=0`
zuerst, Parameter, `enabled=1` zuletzt) und verifiziert per `get` =
Read-back. Exakte Schlüssel/Prefs-Felder legt Artefakt 03 fest; ob
`set trk.*` auch per Mesh-CLI (Remote-Login) oder nur lokal (`sender_timestamp==0`)
gelten darf, entscheidet Artefakt 03 (Sicherheitsentscheidung).

| Parameter | Bedeutung | Default (Vorschlag, soweit nicht „Fest“) |
|---|---|---|
| `enabled` | Tracking aktiv | `false` (Fest: Default aus, US-08) |
| `kennung` | s. §3 | — (Pflicht bei `enabled`) |
| `channel_idx` | Index eines bestehenden Gruppenkanals (D6-Vorschlag) | — (Pflicht; kein Fallback, US-05) |
| `delta_a1_v_kmh` / `delta_a1_m` | Anker 1 (Fuß) | 6 / 500 |
| `delta_a2_v_kmh` / `delta_a2_m` | Anker 2 (Stadt) | 50 / 1000 (Alternative 2000, D7) |
| `delta_a3_v_kmh` / `delta_a3_m` | Anker 3 (Deckel) | 80 / 5000 |
| `min_delta_m` | Jitter-Boden | 50 (Vorschlag, D7) |
| `max_msgs_h` | nutzbares Budget `N` → `T_min = 3600/N` (US-21) | aus US-21-Tabelle je Preset/Flotte (Platzhalter: Profil-Maximum 50/h → 72 s) |
| `min_interval_s` | *abgeleitet* aus `max_msgs_h` (Anzeige/Status, US-12): hartes Mindestintervall zwischen Meldungen desselben Geräts, `max(gesetzliches Minimum, Flottenvorgabe)`; kein separater Konfigurationswert | z. B. 72 s bei 50/h; konzentrierte Flotten höher (bis `t_move_max_s`) |
| `stat_window_s` | Mittelungsfenster Stillstand | 1800 (30 min; 900 offen, D7) |
| `stat_avg_max_m` | Stillstands-Schwelle Ø-Koordinate | 100 |
| `t_move_max_s` | Bewegungs-Höchstintervall: spätestens alle X s in Bewegung senden, auch ohne Delta (US-03) | 900 (15 min, Richtwert) |
| `t_stat_s` | Stillstands-Takt (seltener als `t_move_max_s`) | 1800 (30 min, Richtwert; konzentrierte Flotten ggf. 3600) |
| `max_fix_age_s` | Fix darf nicht älter sein (US-07) | 120 (Vorschlag, D7) |
| `course_min_kmh` | Kursunterdrückung darunter (§5.2) | 1,0 (Vorschlag) |

Validierung (US-06): Anker strikt aufsteigend (SOG und Delta), alle Werte
> 0 (Delta ≥ 0 erlaubt nur > `min_delta_m`-Prüfung), Kennung formatgültig,
Kanal existiert. Ungültige Konfiguration ⇒ nicht senden + Fehler im Status
(US-12). Persistenz über die bestehenden Companion-Prefs (Artefakt 03).

### 6.2 Empfänger-Host (`tools/position_receiver/`)

| Parameter | Bedeutung | Default |
|---|---|---|
| `channel_name`, `channel_secret_ref` | Provisionierung des Zielkanals (§6.1): Name + Verweis auf das Secret im Host-Store (nie der Wert selbst im Repo) | — |
| `broker_url`, `topic_prefix` | MQTT-Ziel (US-19) | `position` |
| `broker_credentials`/TLS | Zugangsdaten (kein Klartext im Repo) | — |
| `registry_file` | Kennungen → Anzeigename/Auflösung (D4-Liste) | leer (= nur Kennung) |
| `trace_gap_s` | Segment-Split im Trace (US-15) | 3600 (Vorschlag, D2c) |
| `retention_days` | Aufbewahrung der Historie (NFR-02) | — (Betreiberfestlegung) |
| `geojson_current_path` / HTTP | Ablage des aktuellen Stands (US-18) | Vorschlag: Datei + HTTP |

## 7. GeoJSON-Schema (Empfängerseite)

Alle Geometrien `Point`/`LineString` mit **[Länge, Breite]** (RFC 7946).
Zeiten als ISO-8601/RFC-3339-Strings in UTC (`...Z`); Zahlen mit `null` für
unbekannt (keine erfundenen 0en). Gemeinsame `schema_version: 1`.

### 7.1 Ereignis-Feature (je empfangener Meldung, auch MQTT-Payload)

```json
{
  "type": "Feature",
  "geometry": {"type": "Point", "coordinates": [13.405, 52.52]},
  "properties": {
    "schema_version": 1,
    "message_type": "position_event",
    "kennung": "odue2455",
    "unit_name": null,
    "fix_time": "2026-12-10T21:30:00Z",
    "fix_time_unix": 1796938200,
    "received_time": "2026-12-10T21:30:02Z",
    "course_deg": 123.45,
    "speed_kmh": 50.0,
    "accuracy_hdop": 1.5,
    "mode": "delta",
    "fix_mode": "3D",
    "time_valid": true,
    "tank_percent": 73,
    "generator_power_kva": null,
    "snr_db": -8.5,
    "channel_idx": 2
  }
}
```

Felder: `unit_name` aus Registry (null = unbekannt), `mode` aus Flag
(`delta`/`stationary`), `fix_mode` als `"2D"`/`"3D"`/`null`, `snr_db`/
`channel_idx` aus dem Empfangskontext (Companion-Frame bzw. direktes
`onChannelDataRecv`; `null`, wenn nicht verfügbar).

### 7.2 Aktueller Stand (`FeatureCollection`)

Ein Ereignis-Feature je Kennung (jüngste Meldung). Ist die jüngste Meldung
`stationary`, **ersetzt** der Host die Geometrie durch die Stillstands-
Schwerpunkt-Koordinate (Mittel der Rohpunkte des Clusters, US-15) und setzt
zusätzlich `position_kind: "stationary_average"`, `average_from`,
`average_until`, `fixes_averaged`, `spread_m` (max. Abstand Punkt↔Schwerpunkt).
Sonst `position_kind: "fix"`. Ereignis-Features (MQTT) bleiben immer Roh-Koordinaten.

### 7.3 Trace-Feature (Auswertung)

Ob und wie eine Polyline entsteht, entscheidet **allein der Empfänger**
(Host-Konfiguration, z. B. `trace_gap_s`); der Sender liefert ausschließlich
Punkt-Meldungen und kennt kein Trace-Konzept. Je Kennung und Zeitraum
(Export/HTTP, US-15): Geometrie `LineString` bzw.
`MultiLineString` (Split bei Fix-Zeit-Lücke > `trace_gap_s`), Koordinaten aus
den Rohpunkten, Stillstands-Cluster zu je **einem** Schwerpunkt-Vertex
verdichtet. Properties:

```json
{
  "schema_version": 1,
  "message_type": "position_trace",
  "kennung": "odue2455",
  "unit_name": null,
  "start_time": "...Z", "end_time": "...Z",
  "point_count": 42,
  "averaged_point_count": 1,
  "segment_count": 1,
  "distance_m": 12345.6
}
```

`distance_m` = Summe der Großkreis-Segmentlängen zwischen den (verdichteten)
Vertices – Näherung, keine Weglänge. Nur tatsächlich empfangene Punkte;
keine Interpolation (US-15).

## 8. MQTT (Empfängerseite)

- **Topic je Einheit aus der Kennung:** `<prefix>/<Buchstaben>/<Ziffern>` →
  Default `position/odue/2455`. Wildcards: `position/odue/#` (Serie),
  `position/#` (alle).
- **Nachricht:** ein Ereignis-Feature (§7.1) als UTF-8-JSON je Meldung —
  der komplette Datensatz, keine Feld-Aufspaltung auf mehrere Topics.
- **QoS 1, Retain `false`** für Ereignisse (Vorschlag; Duplikate durch
  QoS 1 fängt die Dedup-Logik in §9 ab).
- Traces/Aktueller Stand werden **nicht** je Meldung als wachsende
  Gesamt-Nachricht publiziert; sie sind Datei/HTTP-Export (§7.2/§7.3).
- Das Topic-Schema ist reine Host-Konvention (US-19): Das Funk-Payload
  ändert sich dadurch nicht; der integrierte ESP32-Empfänger publiziert
  dasselbe Schema.

## 9. Host-Dekodierung

Eingänge: (a) Companion-Frame `RESP_CODE_CHANNEL_DATA_RECV (0x1B)` über
Seriell/Bluetooth (Layout: `docs/companion_protocol.md`: SNR×4, Kanal-Index,
Pfad-Länge, `data_type` u16 LE, `data_len` u8, Payload), (b) direkter
`onChannelDataRecv`-Callback des integrierten ESP32-Empfängers. Kern ist in
beiden Fällen derselbe Decoder über das 29-Byte-Payload.

Regeln:

1. `data_type != 0xFF01` ⇒ ignorieren (Fremdverkehr, nur zählen/loggen).
2. `data_len != 29` ⇒ verwerfen + loggen (v1-Festformat; künftige Versionen
   nur über neuen `data_type`).
3. Validierung: Kennung-Muster, Lat/Lon im Wertebereich und ≠ Sentinel,
   Kurs ≤ 35999 oder `0xFFFF`, Tank ≤ 100 oder 255. Verletzungen ⇒ verwerfen
   + loggen, Empfang läuft weiter (NFR-03).
4. Konvertierung nach §7.1 (Sentinels → `null`, Flags → Felder); Zeitstempel
   `0` ⇒ `fix_time: null`, `time_valid: false` (Empfangszeit bleibt gesetzt).
5. **Dedup:** identische Meldung (gleiche Kennung, `fix_time_unix`, Position —
   Flood-Duplikate) innerhalb des Host-Fensters wird nicht als neue
   Position/Trackpunkt gewertet (US-09).
6. Ablage: Ereignis-Historie (Quelle für §7.2/§7.3) nach
   `retention_days`-Konfiguration; Replays aufgezeichneter Frames müssen
   bytegleiche GeoJSON-Ergebnisse liefern (Testvektoren §10).

## 10. Testvektoren

Beide: `data_type=0xFF01`, `data_len=29`, 37-Byte-Rohpaket beim Sender (§2).

### V1 – Fahrzeug in Fahrt (`odue2455`, Berlin, stadtnah)

Payload (29 Byte, hex):

```
6f 64 75 65 32 34 35 35  40 64 21 03  48 8b cc 00  39 30  f4 01  0f
d8 19 1b 6b  1d  49  ff ff
```

Erwartete Ereignis-Properties (§7.1, ohne Empfangskontext):
`kennung=odue2455`, `[13.405, 52.52]`, `course_deg=123.45`,
`speed_kmh=50.0`, `accuracy_hdop=1.5`,
`fix_time=2026-12-10T21:30:00Z` (`1796938200`), `fix_mode="3D"`,
`time_valid=true`, `mode="delta"`, `tank_percent=73`,
`generator_power_kva=null` (Fahrzeug ohne Generatorleistung).

### V2 – Generator im Stillstand (`ohaa8600`)

Payload (29 Byte, hex):

```
6f 68 61 61 38 36 30 30  8c a4 30 03  28 ae ce 00  ff ff  00 00  08
0c 22 1b 6b  16  14  d2 04
```

Erwartet: `kennung=ohaa8600`, `[13.545, 53.5195]`, `course_deg=null`
(Flag + Sentinel), `speed_kmh=0.0`, `accuracy_hdop=0.8`,
`fix_time=2026-12-10T22:05:00Z` (`1796940300`), `fix_mode="2D"`,
`mode="stationary"`, `tank_percent=20`, `generator_power_kva=123.4`.

### Negativfälle (Decoder muss verwerfen/loggen, nicht abstürzen)

- `data_type != 0xFF01` (Fremd-Datagramm im selben Kanal)
- `data_len = 28` oder `30` (kein v1-Payload)
- Kennung `odue245` (7 Zeichen, Muster verletzt) bzw. `ODUE2455` **roh** im
  Payload (der Host akzeptiert nur die normalisierte Form; Normalisierung
  ist Sender-Konfigurationssache, §5.4)
- Latitude `INT32_MIN` oder 91 000 000 (> 90°)
- Kurs `36000` (0x8CA0, > 359,99° und ≠ `0xFFFF`)

## 11. Offene Punkte (Verweise)

- D6: Kanalwahl per Index (hier angenommen) vs. Name; CLI-Syntax → Artefakt 03
- D7: konkrete Default-Zahlen der §6.1-Vorschläge, Profil-Skalierung nach
  Flottengröße; Preset ist fixiert (**869,6118 MHz / 62,5 kHz / SF8 / CR8 /
  22 dBm**, 10-%-Subband, ≈509 ms/Paket → `N_max` ≈707/h, s. 01 §7)
- D2c: QoS/Retain final, Broker-TLS, Host-Sprache/ESP32-Variante, `trace_gap_s`
  und Exaktheit der Stillstands-Mittelung, `retention_days`
- Artefakt 03: Offset-Ableitung (Hash vs. persistierte Zufallszahl),
  GPS-Betriebsart (`gps_interval`-Kopplung), Sensorquellen für Tank/Leistung,
  Rak-I2C-Speed/Kurs-Nachrüstung
