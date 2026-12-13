# 01 · User Stories – Automatische Positionsmeldung

| Feld | Wert |
|---|---|
| Status | Draft v0.1 (2026-12-10) |
| Priorisierung | MoSCoW: **Must** = für erste nutzbare Version nötig · **Should** = wichtig, v1.1 möglich · **Could** = nice to have · **Won’t** = explizit nicht in v1 |
| Begriffe | **SOG** = Geschwindigkeit über Grund (Speed over Ground) · **COG** = Kurs über Grund (Course over Ground) · **HDOP** = Horizontal Dilution of Precision (kleiner = besser) |

## 1. Kontext und Ziele

Im Katastrophenschutz (z. B. Feuerwehr, THW, Hilfsorganisationen) soll die
Lageführung wissen, wo sich Einheiten/Fahrzeuge gerade befinden – auch ohne
dass jemand aktiv Nachrichten schreibt. MeshCore-Geräte mit GPS senden daher
periodisch ihre Position. **Primär in Fahrzeugen** (Boote, Anhänger, Lkw,
Pkw), auch zu Fuß vorstellbar. Gesendet wird nicht nach fixer Zeit, sondern
wenn sich die Position um ein **geschwindigkeitsabhängiges Delta** verändert
hat (US-03): je schneller, desto größer das Delta, gemäß eines
konfigurierbaren Delta-Profils (Richtwerte §7) – gedeckelt durch ein aus
dem Duty Cycle abgeleitetes Meldungs-Budget (US-21). Im Stillstand (z. B. an
der Einsatzstelle, abgestellter Anhänger) geht die Meldung in eine
**zeitgesteuerte** Variante über (US-04).

**Ziele**

- Laufende, automatische Positionsmeldungen pro Einheit im Lagebild.
- Funklast proportional zur Bewegung: viel senden nur bei Bewegung.
- Keine Chat-Nachrichten für Positionsdaten (maschinenlesbar, kein Text-Rauschen
  im Gruppenchat).

**Nicht-Ziele (v1)**

- Kein SOS-/Alarm-Feature, keine Chat-Integration, kein Internet-Gateway,
  keine kryptografische Sender-Authentifizierung über das hinaus, was
  Group-Data bietet (siehe NFR-01).
- Keine Sicherheits-/Lebensschutz-Freigabe: Positionsdaten sind
  unverifizierte Zusatzinformation, kein alleiniges Lagebild.

## 2. Personas

| Persona | Beschreibung |
|---|---|
| **Einsatznutzer** | Fahrzeugbesatzung (Pkw/Lkw/Boot) oder Fußtrupp mit GPS-Gerät im Fahrzeug, am Anhänger/Gespann oder am Mann. Primär Fahrzeug, Fußbetrieb ebenfalls vorstellbar. Will nichts manuell senden müssen – gerade der Anhänger-Node fährt auch unbemannt/abgekoppelt mit bzw. bleibt an der Einsatzstelle zurück. |
| **Lagezentrum / Einsatzleitung** | Empfängt die Positionen und braucht ein aktuelles, zuordenbares Lagebild (Web-Karte). |
| **Empfänger-Host (stationär)** | Rechner (PC/Raspberry Pi/Tablet) **oder** integrierter ESP32, der die Datagramme ausliest/dekodiert, als GeoJSON bereitstellt, an MQTT weiterreicht und/oder die Web-Karte beliefert. Transport: Seriell (zuerst, am leichtesten zu testen), Bluetooth oder integriert im ESP32-Node. |
| **Geräteverwalter** | Richtet Geräte vor dem Einsatz ein (Kanal, Kennung, Delta-/Duty-Cycle-Budget) und gibt sie aus. |

## 3. Annahmen (bis zum Gegenentscheid im Review gültig)

- **[A1] Ziel-Firmware/-hardware (entschieden, D1):** Firmware-Basis ist
  das Companion-Radio (`examples/companion_radio`) – alle drei
  Zielplattformen haben dafür bereits Environments im Repo
  (`t1000e_companion_radio_usb/ble`, `Tbeam_SX1262_companion_radio_ble`,
  `RAK_4631_companion_radio_usb/ble`). **Senden nur auf Nodes mit
  GNSS-Chip** (Betreiber-Entscheid): im Einsatz sind **Seeed T1000-E**
  (vorhanden/Testgerät), **LilyGO T-Beam** und **Rak** (z. B. 4631). Deren
  GPS-Anbindung unterscheidet sich: T1000-E (Airoha, seriell) und T-Beam
  nutzen `MicroNMEALocationProvider` (D3-Erweiterung greift direkt);
  Rak4631 nutzt `RakLocationProvider` (serielles Fallback-Modul via
  MicroNMEA, primärer RAK12500-I2C-Pfad liefert heute nur
  Lat/Lon/Höhe/Sats/Zeit – Speed/Kurs/HDOP dort zunächst „unbekannt“).
  Der stationäre Empfänger braucht kein GNSS. *Offen nur noch: ggf.
  ESP32-Empfänger-Hardware (D2c).* 
- **[A2] Empfängerarchitektur (entschieden, D2/D2b):** Ein **stationärer
  MeshCore-Node** empfängt die Positions-Datagramme. Diese werden **alle** in
  einem normalisierten Format (**GeoJSON**, US-18) bereitgestellt, unabhängig
  vom Weg dorthin:
  1. **Host-Variante:** Node via **Seriell** (v1, am leichtesten zu testen –
     Frames lassen sich aufzeichnen und wieder abspielen) oder **Bluetooth**
     mit einem Host-Gerät (PC/Raspberry Pi/Tablet) verbunden; der Host liest
     über das Companion-Protokoll (`RESP_CODE_CHANNEL_DATA_RECV`, 0x1B, inkl.
     SNR/Kanal-Index/Pfad-Länge/Metadaten) aus und dekodiert.
  2. **Integrierte ESP32-Variante:** Ein ESP32-basierter Empfänger-Node
     dekodiert selbst (`onChannelDataRecv`) und reicht die Daten direkt an
     an einen **MQTT-Broker** weiter (US-19).
  Der Host-Code liegt in **diesem Repo** (`tools/position_receiver/`, neu).
  Die Web-Karte (Leaflet oder OpenLayers) hat einen **konfigurierbaren
  Layer** (online oder lokal/offline), US-20. Offene Details: *D2c.*
- **[A3] „Genauigkeit“** bedeutet zunächst **HDOP** (dimensionslos, vom
  GPS-Empfänger direkt geliefert). Ob zusätzlich Satellitenzahl oder ein
  geschätzter Fehler in Metern mitgesendet wird: *D3.*
- **[A4]** Ohne Senderkennung im Datagramm kann das Lagezentrum mehrere
  Einheiten auf demselben Kanal nicht unterscheiden (Group-Data ist
  unverifiziert und enthält keine Absender-ID). Eine Kennung im Payload wird
  daher als **Must** geführt (US-02, D4). **Format entschieden (D4):**
  8 Zeichen = **4 Buchstaben** (eindeutiger Index in einer Liste) +
  **4 Ziffern** (aus denen weitere Informationen abgeleitet werden);
  feste, dem Gerät zugeordnete Kennung, z. B. `odue2455`, `ohaa8600`.
  Die Firmware transportiert sie als opake 8 Byte; Auflösung der Liste
  und Bedeutung der Ziffern liegen bei Verwaltung/Empfänger (Artefakt 02).
- **[A5] Funkplanung (entschieden):** Preset **869,6118 MHz / 62,5 kHz /
  SF8 / CR8 (4/8) / 22 dBm** – liegt im 869,4–869,65-MHz-Subband mit
  **10 % Duty Cycle (360 s/h je Sender)**. Die frühere 868-MHz/1-%-
  Planungsannahme ist damit ersetzt. Sendeleistung/Antenne gegen die
  Subband-ERP-Grenze prüft Artefakt 03. In der Zielgruppe (logischer MeshCore-Gruppenkanal)
  sind **bis zu ~50 Nodes** absehbar (Größenordnung des Betreibers, kein
  festes Limit). **Maßgeblich ist dabei nicht der logische Kanal:** Rechtlich
  zählt das Duty-Cycle-Budget **je physischem Sender** (jedes Sendegerät,
  jeder weiterleitende Repeater), und die Kollisionen entstehen je
  **physischem Funkkanal** (gleiche Frequenz/Preset) im jeweiligen
  Hör-/Kollisionsbereich. Mehrere logische Kanäle auf demselben Preset
  teilen sich Medium und Repeater-Budgets – ein Wechsel des logischen
  Kanals schafft **keine** zusätzliche Kapazität (US-21/§7). Die Nodes
  dürfen **niemals synchron** senden; jeder erhält initial einen
  node-individuellen Offset (US-13).

## 4. Übersicht

| ID | Story | Prio |
|---|---|---|
| US-01 | Automatischer Versand als Datagramm, nicht als Chat | Must |
| US-02 | Inhalt: Pos., Kurs, SOG, Genauigkeit (+ Kennung, Zeit) | Must |
| US-03 | Senden nach Positions-Delta, das mit der Geschwindigkeit wächst | Must |
| US-04 | Stillstand = zeitgesteuerte Meldung, Losbewegen = Delta-Modus | Must |
| US-05 | Konfigurierbarer Kanal, kein stiller Fallback | Must |
| US-06 | Delta-Budget & Schwellen konfigurierbar & persistiert | Must |
| US-07 | Kein/stale Fix → kein Positions-Telegramm | Must |
| US-08 | Ein-/Ausschalten, Tracking am Gerät erkennbar | Must |
| US-09 | Empfängerseitig (stationärer Node + Host): auslesen, zuordnen, Karte | Must |
| US-10 | Sofortsendung bei Start/Bewegungsbeginn | Should |
| US-11 | Manuell „Position jetzt senden“ | Should |
| US-12 | Lokaler Status/Diagnose | Should |
| US-13 | Funk-/Airtime-Schutz: Budget, node-individueller Offset, Jitter | Must |
| US-14 | GPS nur so viel einschalten wie nötig (Energie) | Should |
| US-15 | Traces (Polyline) aus Positionsverlauf zur Auswertung | Should |
| US-16 | Tankstand (Fahrzeuge/Generatoren) + Generatorleistung statt Höhe/Satelliten | Could |
| US-17 | Empfänger-Host läuft unbeaufsichtigt & verbunden (Reconnect, Queue leeren) | Should |
| US-18 | Austauschformat GeoJSON (je Meldung + aktueller Stand) | Must |
| US-19 | Weiterleitung an MQTT (Host oder integrierter ESP32) | Should, integriert: Could |
| US-20 | Web-Karte mit konfigurierbarem Karten-Layer (Leaflet/OpenLayers) | Should |
| US-21 | Duty-Cycle-Budget: aus Paketgröße max. Meldungen/h ableiten | Must |

## 5. User Stories im Detail

### US-01 · Automatischer Versand als Datagramm, nicht als Chat

> Als **Einsatznutzer** möchte ich, dass mein Gerät seine Position automatisch
> sendet, **damit** die Einsatzleitung mich ohne mein Zutun verorten kann.

**Akzeptanzkriterien**

- [ ] Bei aktiviertem Tracking und gültigem GPS-Fix sendet das Gerät selbstständig
      ein Group-Data-Datagramm (`PAYLOAD_TYPE_GRP_DATA`) in den konfigurierten Kanal.
- [ ] Es wird **keine** Gruppen-Chat-Nachricht (`GRP_TXT`) erzeugt; Positionsdaten
      erscheinen in keinem Chat-Verlauf eines Empfängers.
- [ ] Senden läuft ohne Interaktion des Nutzers (kein Button-/Menüschritt nötig).

### US-02 · Inhalt der Positionsmeldung

> Als **Lagezentrum** möchte ich pro Meldung Breite/Länge, Kurs, Geschwindigkeit
> und Genauigkeit einer Einheit zuordnen können, **damit** ich Position und
> Bewegung verlässlich ins Lagebild übernehmen kann.

**Akzeptanzkriterien**

- [ ] Payload enthält: Breitengrad, Längengrad, COG (0–359°), SOG, Genauigkeit.
- [ ] Zusätzlich (als Teil von US-02 zu entscheiden, D4/D5): stabile
      Sender-/Einheitkennung und Zeitstempel des Fixes – ohne diese sind
      Zuordnung und Alter der Position nicht beurteilbar.
- [ ] Einheiten, Wertebereiche und Kodierung der Felder sind in Artefakt 02
      verbindlich festgelegt (z. B. Grad ×1e6 als int32 wie im Advert-Appdataformat,
      SOG in km/h oder m/s – *eine* Festlegung, keine Umrechen-Ratespiele).
- [ ] Fehlende/nicht ermittelbare Werte werden als „unbekannt“ markiert
      (Flag/Sentinel), **niemals** als plausibler Nullwert (kein „0,0“ mitten
      im Atlantik, kein Kurs 0° bei Stillstand).
- [ ] Bei (fast) Stillstand ist COG als ungültig/unbekannt gekennzeichnet,
      weil GPS-Kurse bei Schrittgeschwindigkeit nicht definiert sind.

### US-03 · Senden nach Positions-Delta, das mit der Geschwindigkeit wächst

> Als **Einsatznutzer/Lagezentrum** möchte ich eine neue Position erst dann
> senden, wenn sich die Position seit der letzten Meldung um ein
> geschwindigkeitsabhängiges Delta verändert hat, **damit** schnelle
> Fahrten das Funk-Budget nicht sprengen, langsame Bewegungen (Fußtrupp,
> Ortslage, Boot) aber fein aufgelöst im Trace landen.

**Modell (entschieden, Richtwerte §7)**

- Ein konfigurierbares **Delta-Profil** ordnet jeder Geschwindigkeit ein
  Positions-Delta zu, als Ankerpunkte `(SOG, Delta)` mit Interpolation
  dazwischen. **Richtwerte des Betreibers** (grob, zu bestätigen, D7):
  **500 m bei 6 km/h** (flottes Gehen), **≈1 km bei 50 km/h** (Stadtverkehr;
  Alternative 2 km offen), **≈5 km bei 80 km/h** (angenommene
  Höchstgeschwindigkeit, Lkw wie Pkw). Oberhalb des höchsten Ankers bleibt
  das Delta gedeckelt; Boote und Fußtrupp bewegen sich unterhalb der
  Fahrzeug-Anker und bekommen automatisch das kleinere Delta.
- Das **Duty-Cycle-Budget** (US-21) ist die unabhängige **Obergrenze der
  Rate**: höchstens `N` Meldungen/h je Gerät → Mindestabstand
  `T_min = 3600 s / N`. Das Profil darf diese Rate nicht überschreiten –
  maßgeblich ist der kürzeste implizierte Abstand `Delta(v)/v` aller
  Anker (mit den Richtwerten: 50 km/h → 1 km = alle 72 s = 50/h;
  §7 rechnet das gegen die Legal-Maxima). Greift ein `T_min` aus einem
  langsamen Funkpreset früher als das Profil, dominiert `T_min`.
- Gemessen wird die **Luftlinien-Distanz** (Großkreis) zwischen dem
  aktuellen gültigen Fix und der zuletzt *gesendeten* Position – nicht der
  gefahrene Weg (Odometer). Im Code ist dafür bereits
  `GPSLocHelper::calcGreatArcMeters()` vorhanden.

**Akzeptanzkriterien**

- [ ] In Bewegung sendet das Gerät, wenn seit der letzten Meldung **mindestens
      `T_min` vergangen ist** *und* die Positionsänderung das aktuelle
      Profil-Delta `Delta(v)` erreicht hat. `T_min` ist die harte
      Rate-Obergrenze (Duty-Cycle-Budget, US-13/US-21) – auch bei
      Geschwindigkeitsspitzen darf sie nicht unterschritten werden.
- [ ] Ein fälliger Delta-Versand wird zusätzlich um den
      **node-individuellen Offset/Jitter** (US-13) verzögert – **nur
      verzögert, nie vorgezogen**: Offset verschiebt Sendungen, er darf
      `T_min` niemals unterschreiten und die Positionsalterung nur um
      die konfigurierte Fensterbreite vergrößern.
- [ ] Das wirksame Delta kommt aus dem **konfigurierbaren Profil**
      (Anker + Interpolationsregel, Detail Artefakt 02; Vorschlag:
      stückweise lineare Interpolation, oberhalb des letzten Ankers
      gedeckelt). Default-Anker sind die Richtwerte oben (§7, D7) –
      sie sind Konfiguration (US-06), keine Festwerte im Code.
      *Begründung für große Deltas bei Tempo:* Hohe Geschwindigkeit entsteht
      vor allem bei Überlandfahrten, auf denen es nur wenige mögliche Routen
      gibt – grobe Ortsauflösung zwischen zwei Meldungen ist dort
      vertretbar. Bei langsamer Fahrt (Ortslage, Gelände, Wasser) führen
      die vielen möglichen Routen zu kleineren Deltas und feineren Traces.
- [ ] Es gilt ein konfigurierbares **Mindest-Delta** (Boden, z. B. gegen
      GPS-Jitter im Stand/schleichend): Das wirksame Delta ist nie kleiner
      als dieser Boden, auch wenn das Profil darunter läge.
- [ ] Die für `Delta(v)` verwendete Geschwindigkeit ist **geglättet**
      (z. B. Mittel über mehrere Fixes); einzelne GPS-Ausreißer oder ein
      kurzer Geschwindigkeitssprung dürfen weder einen Verstoß gegen
      `T_min` noch das Überspringen des Deltas auslösen. Die exakte
      Glättung legt Artefakt 03 fest.
- [ ] Nach jeder Sendung werden Referenzposition und Zeitmarken auf die
      gesendeten Werte zurückgesetzt.
- [ ] Ist das Delta bei langsamer Bewegung trotz `T_min` noch nicht erreicht,
      wird **nicht** unbegrenzt gewartet: Spätestens nach `T_move_max`
      (konfigurierbares **Bewegungs-Höchstintervall, Richtwert 15 min**)
      wird auch in Bewegung zeitgesteuert gesendet. Das ist eine
      Obergrenze (Heartbeat im Stau/Schleichfahrt), **kein** Festintervall –
      das Delta darf weiterhin früher auslösen. Für konzentrierte Flotten
      kann der Verwalter per `T_min`/`max_msgs_h` (US-21) gezielt ein
      reines 10–15-min-Raster erzwingen; das vergrößert die Positionslücken
      bei Tempo bewusst (15 min ≙ 20 km bei 80 km/h) und ist als
      Betriebsart-, nicht als Default-Einstellung zu dokumentieren.
- [ ] Alle Parameter (Profil-Anker, Budget `N` bzw. `T_min`, Mindest-Delta)
      sind Konfiguration (US-06), der wirksame Wert lokal abfragbar
      (US-12) – keine im Code festzurrenden Konstanten. Zahlenwerte: §7, D7.

### US-04 · Stillstand: zeitgesteuerte Meldung; Losbewegen: zurück ins Delta

> Als **Lagezentrum** möchte ich auch von stillstehenden Einheiten
> regelmäßig ein Lebenszeichen, **damit** ich „steht an Einsatzstelle“
> (Fahrzeug, abgestellter Anhänger, Boot) von „Gerät aus / kein Empfang /
> kein GPS“ unterscheiden kann.

**Akzeptanzkriterien**

- [ ] **Stillstandserkennung über gemittelte Koordinaten:** Das Gerät bildet
      laufend Durchschnittskoordinaten über ein konfigurierbares Fenster
      (Vorschlag: 15 oder 30 min) und vergleicht deren Verschiebung
      (Vorschlag: aktuelle Fenster-Mitte gegen vorherige Fenster-Mitte bzw.
      letzte gesendete Position – exakte Basis Artefakt 03). Bleibt die
      Verschiebung **kleiner als 100 m** (konfigurierbar), gilt das Gerät als
      stillstehend. Diese Mittelung macht die Erkennung robust gegen
      GPS-Jitter im Stand, den die Momentan-SOG allein nicht liefern würde;
      ein kurzer Halt (z. B. Ampel) löst **keinen** Moduswechsel aus.
- [ ] Im Stillstand wechselt das Gerät in die **zeitgesteuerte Variante**:
      Es meldet alle `T_stat` (**Default-Richtwert 30 min**, konfigurierbar;
      bei 50 Nodes in einem Repeater-Bereich ggf. 60 min, §7 Flottenlast)
      mit aktueller Position und SOG ≈ 0 – unabhängig vom Positions-Delta.
      Die Stillstands-Takte sind an den node-individuellen Offset (US-13)
      verankert, damit eine Flotte parkender Fahrzeuge nicht gemeinsam auf
      der 30-min-Grenze sendet.
      Das Verlassen des Stillstands wird schneller erkannt als ein volles
      Fenster (laufende Distanz/SOG gegen die Stillstands-Mitte, US-10).
- [ ] Beim **Losbewegen** kehrt es in den Delta-Modus (US-03) zurück und
      sendet beim Bewegungsbeginn zeitnah eine neue Position
      (Sofortsendung, US-10), statt das nächste `T_stat` abzuwarten.
- [ ] Sendet ein Gerät über die konfigurierbare Grace-Frist (größer als sein
      aktuelles `T_stat` bzw. `T_min`) nichts, gilt es empfängerseitig als
      „unbekannt/möglicherweise ausgefallen“ – nicht stillschweigend als
      „weiterhin hier“ (US-09).

### US-05 · Konfigurierbarer Kanal

> Als **Geräteverwalter** möchte ich den Zielkanal am Gerät auswählen,
> **damit** Fahrzeuge/Trupps einer Einsatzorganisation nur in ihrem
> Lagebild-Kanal funken.

**Akzeptanzkriterien**

- [ ] Ziel ist ein **existierender, konfigurierter** Gruppenkanal (Auswahl über
      Kanalindex oder -name – Festlegung in Artefakt 02, D6).
- [ ] Die Einstellung überlebt Neustarts (persistiert) und ist abfragbar („get“).
- [ ] Ist kein gültiger Kanal konfiguriert, **sendet das Gerät nicht** –
      kein stiller Fallback auf einen öffentlichen/default Kanal und kein
      Senden mit leerem/Null-Schlüssel.
- [ ] Eine ungültige Auswahl wird mit Fehlermeldung abgelehnt, statt sie
      kommentarlos zu übernehmen.
- [ ] Der Zielkanal wird bei der Provisionierung mit angelegt (Name +
      Zufalls-Secret, `CMD_SET_CHANNEL` im Companion-Protokoll, Artefakt 02
      §6.1) – auf Sendern *und* auf dem stationären Empfänger; der Tracker
      verweist per Slot-Index darauf. Ausgeschlossen: Hashtag-/
      Public-Kanäle sind dafür ungeeignet (bekannt/ableitbar, NFR-01).

### US-06 · Delta-Budget und Schwellen konfigurierbar

> Als **Geräteverwalter** möchte ich das Meldungs-Budget und die
> Delta-Schwellen je Gerät einstellen, **damit** Fußtrupp, Fahrzeug oder
> Wasserfahrzeug jeweils sinnvolle Werte erhalten – aus derselben
> Duty-Cycle-Rechnung (US-21).

**Akzeptanzkriterien**

- [ ] Zur **Laufzeit** (CLI/Companion, nicht nur per Rebuild) änderbar sind
      mindestens: die **Delta-Anker** (SOG → Delta, inkl. Deckel-Anker bei
      80 km/h), Mindest-Delta (Jitter-Boden), nutzbares Meldungs-Budget `N`
      (bzw. daraus `T_min` als Rate-Obergrenze, US-21) sowie Stillstands-
      Fenster und -Schwelle (Mittelungs-Delta < 100 m), `T_move_max`
      (Richtwert 15 min) und `T_stat` (Richtwert 30 min)
      (US-03/US-04). Konkrete CLI-Form gibt Artefakt 02 vor.
- [ ] Werte werden persistiert, beim Boot validiert; ungültige Werte
      (Anker nicht aufsteigend in SOG oder Delta, Budget ≤ 0, Mindest-Delta < 0,
      Intervalle/Fenster ≤ 0, ein `T_min` unter dem aus US-21 folgenden
      Floor) werden abgelehnt oder auf sichere Defaults gesetzt – nie
      stillschweigend Teil-aktiv.
- [ ] Ein „auf Defaults zurücksetzen“ ist möglich.
- [ ] Die jeweils aktiven Werte sind abfragbar (US-12).

### US-07 · Kein Fix – oder alter Fix – heißt: nicht senden

> Als **Lagezentrum** möchte ich keine falschen Positionen sehen, **damit**
> eine alte oder erfundene Koordinate keine Entscheidungen verfälscht.

**Akzeptanzkriterien**

- [ ] Ohne gültigen GPS-Fix wird **kein** Positions-Datagramm gesendet
      (insbesondere kein 0,0 und keine konfigurierte/default Koordinate).
- [ ] Ein Fix älter als das konfigurierte Maximalalter (z. B. 2× GPS-Periode bzw.
      fixer Schwellwert, D7) wird nicht als aktuelle Position versendet.
- [ ] Der Empfänger kann anhand des Fix-Zeitstempels (US-02) selbst bewerten,
      wie alt die Position ist.
- [ ] **Kein „Kein-Fix“-Status über Funk (entschieden, D8):** Ohne gültigen
      Fix wird **gar nichts** gesendet – auch kein Status-/Heartbeat-
      Datagramm ohne Position. Der Zustand ist nur lokal sichtbar (US-12);
      ein Empfänger erkennt „kein Fix“ am Ausbleiben von Meldungen über die
      Grace-Frist hinaus (US-04).

### US-08 · Einschalten/Ausschalten und erkennbarer Tracking-Status

> Als **Einsatznutzer/Geräteverwalter** möchte ich das Positions-Tracking
> bewusst ein- und ausschalten können, **damit** das Gerät z. B. außerhalb
> von Einsätzen keine Positionsdaten sendet.

**Akzeptanzkriterien**

- [ ] Tracking ist per Konfiguration ein-/ausschaltbar; ausgeschaltet
      bedeutet: keine Positionssendungen (und keine GPS-Dauerlaufzeit dafür).
- [ ] Am Gerät ist erkennbar, ob gerade getrackt/gesendet wird (Statusanzeige,
      LED oder CLI-Status – Festlegung Artefakt 03). Positions-Senden darf kein
      heimlicher Dauerzustand sein (Transparenz/Datenschutz).
- [ ] Verhalten des Features ist standardmäßig **aus** (wie `gps_enabled` im
      Companion-Radio) und wird vom Verwalter aktiviert.

### US-09 · Empfängerseite: auslesen, zuordnen, auf Web-Karte darstellen

> Als **Lagezentrum** möchte ich empfangene Positionen pro Einheit aktuell auf
> einer Karte sehen, **damit** aus dem Funkverkehr ein brauchbares Lagebild
> entsteht – aufbereitet durch den stationären Empfänger-Host (D2).

**Akzeptanzkriterien**

- [ ] Der **stationäre Empfänger-Node** hat denselben Kanal konfiguriert wie
      die Sender. In der Host-Variante leitet er eingehende Datagramme
      unverändert an den Host weiter (Companion-Frame `0x1B`: SNR,
      Kanal-Index, Pfad-Länge, Daten­typ, Payload); eine eigene
      Positionslogik/GPS braucht er nicht. In der integrierten
      ESP32-Variante dekodiert er selbst (US-19).
- [ ] Der **Empfänger** (Host oder ESP32) filtert auf unseren Daten­typ (D10)
      und dekodiert den Payload zu GeoJSON (US-18): Position/Kurs/SOG/
      Genauigkeit (+ Kennung/Zeit, US-02). Fremde Daten­typen und defekte
      Payloads werden ignoriert und geloggt, ohne den Empfang zu stören
      (NFR-03).
- [ ] **Seriell ist der v1-Testweg:** Aufgezeichnete `0x1B`-Frames lassen sich
      ohne Hardware in den Decoder einspeisen (Replay); Bluetooth und
      integrierter ESP32 nutzen denselben Decoder und liefern **identisches**
      GeoJSON wie der serielle Weg.
- [ ] Meldungen werden der Einheitkennung zugeordnet (Host-seitige
      Zuordnungstabelle Kennung → Anzeigename/Rufzeichen ist zulässig,
      ersetzt aber nicht die Kennung im Payload, D4); die neueste Meldung
      überschreibt die Kartenposition der Einheit (kein Stapeln alter Punkte
      als „aktuelle“ Position).
- [ ] Derselbe Datagramm-Inhalt, der über mehrere Routen mehrfach ankommt
      (Normalfall bei Flood-Routing), wird **nicht** mehrfach als neue
      Position/Trackpunkt gewertet (Deduplizierung z. B. über
      Kennung + Fix-Zeitstempel/Payload-Hash in einem Zeitfenster).
- [ ] Positionsmeldungen werden **nicht** als Chat-Nachrichten dargestellt;
      Chat bleibt Chat, Daten bleiben Daten.
- [ ] Die **Web-Karte** zeigt pro Einheit: aktuelle Position, Kursrichtung,
      SOG und Genauigkeit sowie das Alter der letzten Meldung („vor 3 min“).
      Einheiten ohne Meldung innerhalb der Grace-Frist (US-04) werden als
      veraltet/ausgefallen markiert, nicht als aktuell angezeigt.
- [ ] Die Karte ist im **lokalen Netz** des Lagezentrums/der Einsatzstelle
      erreichbar. Ihr Karten-Layer ist konfigurierbar (US-20) – online- oder
      offline betreibbar, je nach Konfiguration.
- [ ] Dieselben Positionen stehen zusätzlich als GeoJSON für andere
      Verbraucher bereit (Datei/HTTP und/oder MQTT, US-18/US-19) –
      die Webseite ist ein Verbraucher, nicht der einzige Abnehmer.

### US-10 · Sofortsendung bei Start/Bewegungsbeginn *(Should)*

> Als **Lagezentrum** möchte ich beim Losfahren und bei deutlicher
> Geschwindigkeitsänderung sofort eine neue Position erhalten, **damit** kein
> mehrere Minuten alter Punkt angezeigt wird.

**Akzeptanzkriterien**

- [ ] Beim Übergang vom Stillstand in Bewegung (US-04) sowie bei
      Feature-Aktivierung wird nach dem ersten gültigen Fix umgehend
      gesendet und Referenzposition/Timer neu gesetzt – statt auf das
      nächste Delta oder `T_stat` zu warten.
- [ ] Eine solche Sofortsendung darf das harte Mindestintervall `T_min`
      (US-03) nicht unterschreiten und es gibt **keinen Override** (D9).
      Einzige Ausnahme ist die *allererste* Sendung nach Aktivierung: Es
      gibt noch keine Vorgängersendung, deren Intervall sie verletzen
      könnte. Danach gilt `T_min` auch für Bewegungs- und manuelle
      Sofortsendungen.

### US-11 · „Position jetzt senden“ *(Should)*

> Als **Einsatznutzer** möchte ich auf Knopfdruck/Befehl sofort eine Position
> absetzen, **damit** ich z. B. an der Einsatzstelle ohne Warten sichtbar bin.

**Akzeptanzkriterien**

- [ ] Manueller Auslöser (CLI/Befehl) sendet einmalig sofort im konfigurierten
      Kanal – nur mit gültigem Fix (US-07), sonst Fehlermeldung lokal.
- [ ] **Kein Override (entschieden, D9):** Manuelles Senden respektiert das
      Mindestintervall `T_min` strikt (US-13). Ist es noch nicht abgelaufen,
      wird lokal mit Restzeit abgelehnt (keine versteckte Warteschlange, kein
      „trotzdem senden“ per Parameter/Bestätigung). Erfolgreiches manuelles
      Senden setzt den Intervall-Timer zurück.

### US-12 · Lokaler Status und Diagnose *(Should)*

> Als **Geräteverwalter/Einsatznutzer** möchte ich den Zustand des Trackings
> am Gerät prüfen, **damit** ich Fehler (kein Fix, kein Kanal, GPS aus)
> vor Ort erkenne.

**Akzeptanzkriterien**

- [ ] Abfragbar sind u. a.: aktiv ja/nein, Zielkanal, letzte Fix-Gültigkeit
      und -Alter, aktuelle (geglättete) SOG, wirksames Delta(v),
      Distanz seit letzter Meldung, verbrauchtes Budget/`T_min`,
      Betriebsart (Delta oder zeitgesteuert), letzte Sendezeit,
      nächster möglicher Sendezeitpunkt, letzter Fehlergrund.
- [ ] Fehlergründe werden als Klartext ausgegeben (z. B. `no fix`,
      `no channel`, `packet pool empty`), nicht nur als Code.

### US-13 · Funk-/Airtime-Schutz: Budget, node-individueller Offset, Jitter *(Must)*

> Als **Netzverantwortlicher** möchte ich bis zu ~50 sendende Geräte auf
> einem Kanal so betreiben, dass das LoRa-Netz nicht kollabiert **und**
> kein Gerät synchron mit den anderen sendet, **damit** auch im
> Großeinsatz noch Meldungen durchkommen.

**Akzeptanzkriterien**

- [ ] Das **Mindestintervall `T_min`** ist die harte Untergrenze zwischen
      zwei Meldungen desselben Geräts – unabhängig vom Delta-Profil ein
      eigenes, betreiberseitig festes Limit: `T_min = max(gesetzliches
      Minimum aus Preset/Paket/Duty Cycle, flottengeplantes Minimum)`
      (US-21; konfiguriert als `max_msgs_h`, Artefakt 02 §6.1). Es gilt für
      jeden Trigger (Delta, zeitgesteuert, manuell – Ausnahme nur die
      allererste Sendung ohne Vorgänger, US-10; kein Override, D9)
      und bildet mit `T_move_max`/`T_stat` ein Intervallband
      `[T_min … T_move_max]`; eine Konfiguration mit höherem Budget als dem
      gesetzlichen/technischen Maximum wird abgelehnt (US-06). Bei der
      Budgetfestlegung zählt die **Flotte**:
      50 Nodes × Profilrate × Flood-Weiterleitungen sind gegen Kanal- und
      Repeater-Budget zu rechnen (US-21/§7), nicht nur das Einzelgerät.
- [ ] **Node-individueller Offset (initial):** Jedes Gerät legt bei der
      Erstaktivierung einen eigenen Zeit-Offset fest, der seine
      Sendephasen gegenüber allen anderen Geräten verschiebt. Der Offset
      ist **stabil** (aus der Geräteidentität abgeleitet, Vorschlag:
      Hash aus PubKey/Kennung, oder einmalig gewürfelt und persistiert –
      Entscheidung Artefakt 03), überlebt Neustarts und ist erst mit
      Identitätswechsel neu zu vergeben. Er gilt ab der **ersten** Sendung
      (kein synchroner „alle um 12:00“-Start bei gemeinsamer Aktivierung
      oder Abfahrt) und verankert die Phase aller Folgesendungen
      (Stillstands-Takt US-04, Delta-Fälligkeit US-03).
- [ ] **Jitter nur als Verzögerung:** Zusätzlich streut ein
      (konfigurierbares) Zufallsfenster jede fällige Sendung nach hinten –
      **nie nach vorn** unter `T_min` (US-03). Die Fensterbreite begrenzt
      die zusätzliche Positionsalterung; ihr Default folgt aus der
      Flottenplanung (Artefakt 02, z. B. ein Bruchteil von `T_min` bzw.
      `T_stat`, nicht ein fester Sekundenwert für alles).
- [ ] Kein Trigger darf sich an absoluten Uhrzeit-Grenzen ausrichten
      (volle Stunde/Minute, GPS-Sekunden-PPS), an denen viele Geräte
      gleichzeitig fällig würden. GPS-getaktete Geräte sind per Konstruktion
      gleichphasig – Offset und Jitter sind das Gegenmittel, nicht optional.
- [ ] Packet-Pool-/Sende-Fehler blockieren die Main-Loop nicht; Wiederholung
      erfolgt im nächsten Intervall, nicht in einer Endlosschleife.

### US-14 · GPS-Energieverhalten *(Should)*

> Als **Einsatznutzer** möchte ich, dass das Gerät einen Einsatz mit dem Akku
> durchhält, **damit** Positionsmeldungen nicht wegen leerem Akku ausfallen.

**Akzeptanzkriterien**

- [ ] Das GPS-Verhalten (Dauerbetrieb vs. periodische Akquisition) folgt dem
      Tracking-Modus und kollidiert nicht mit der bestehenden
      `gps_interval`-Steuerung des Companion-Radios (Artefakt 03 klärt die
      Kopplung).
- [ ] Im Stillstand darf die GPS-Laufzeit deutlich geringer sein als in Fahrt,
      ohne dass der Start einer Fahrt (Delta-Auswertung, US-03) oder das
      Losbewegen aus dem Stillstand (US-04/US-10) unentdeckt bliebe.

### US-15 · Traces (Polyline) aus dem Positionsverlauf zur Auswertung *(Should)*

> Als **Lagezentrum/Auswerter** möchte ich den zurückgelegten Weg einer
> Einheit als zusammenhängende Linie (Trace) sehen und exportieren können,
> **damit** ich Bewegungen und Einsatzstellenverlauf nachträglich auswerten
> kann – nicht nur Einzelpunkte auf der Karte.

**Akzeptanzkriterien**

- [ ] Der Empfänger speichert jede Meldung als Punkt-Feature mit
      Fix-Zeitstempel (US-18) – das ist die Quelle der Wahrheit. Die
      Polyline wird **empfängerseitig** daraus abgeleitet; das Funk-Datagramm
      bleibt klein und unverändert (keine Trace-Daten im Sender nötig).
- [ ] Pro Einheit wird ein GeoJSON-Feature mit Geometrie **`LineString`**
      erzeugt („Polyline“): Koordinaten `[lon, lat]` **aufsteigend nach
      Fix-Zeit** geordnet – unabhängig von der Ankunftsreihenfolge
      (verspätete Punkte aus der Offline-Queue, US-17, werden korrekt
      einsortiert) und dedupliziert (US-09).
- [ ] **Zeitlücken werden nicht übersponnen:** Übersteigt der Abstand zweier
      aufeinanderfolgender Fixes eine konfigurierbare Schwelle (Default in
      Artefakt 02), endet das Segment; der Trace wird zu einem
      **`MultiLineString`**. Offline-Lücken (US-17) bleiben so als Lücken
      erkennbar statt als erfundene Strecke.
- [ ] Stillstand erzeugt keine Null-Längen-Segmente und kein
      GPS-Jitter-Gespinst: Punkte eines Stillstands-Clusters (gleiche
      Mittelungslogik wie US-04) werden in der Linie zu **einer**
      Schwerpunkt-Koordinate (Mittel über die Fenster-Fixes) zusammengefasst.
      Die Mittelung ist eine **abgeleitete, gekennzeichnete** Darstellung
      (Properties z. B. Fenster, Fix-Anzahl, Streuung); die Roh-Punkt-Features
      mit Zeitstempeln bleiben unverändert gespeichert, sodass Verweildauer
      und Rohverlauf auswertbar bleiben. Die Linie besteht nur aus
      tatsächlich empfangenen Punkten bzw. diesen Stillstands-Schwerpunkten –
      es werden keine Zwischenpunkte erfunden/interpoliert.
- [ ] Das Trace-Feature trägt in `properties` u. a. Einheitkennung/
      Anzeigename, Zeitraum (erster/letzter Fix), Punktanzahl und die
      näherungsweise gefahrene Strecke (Summe der Segmentlängen). Kurs/SOG
      je Punkt stehen weiterhin in den Punkt-Features (eine `LineString`-
      Geometrie hat keine Werte pro Stützpunkt).
- [ ] **Export für die Auswertung:** Traces pro Einheit und/oder
      Zeitbereich sind als GeoJSON herunterladbar (`LineString`/
      `MultiLineString` in einer `FeatureCollection`, z. B. für QGIS oder
      die Web-Karte). Die Web-Karte (US-20) zeichnet dieselben Traces als
      Polyline unter den aktuellen Markern.

### US-16 · Tankstand (Fahrzeuge und Generatoren) + Generatorleistung *(Could)*

> Als **Lagezentrum** möchte ich zusätzlich den **Tankinhalt (%)** von
> Fahrzeugen und Stromerzeugern sowie – nur bei Generatoren – die
> **abgegebene Leistung (kVA)** erhalten, **damit** ich Reichweiten,
> Nachbetankung und die Auslastung stationärer Generatoren an der
> Einsatzstelle planen kann. Höhe und Satellitenzahl sind für die primär
> bodengebundenen Nodes dagegen **nicht relevant** und nicht Teil von v1.

**Akzeptanzkriterien**

- [ ] Die 3 ohne Airtime-Kosten freien Payload-Bytes (26 → 29 Byte, D5)
      sind für Zusatzwerte reserviert, mit **unabhängiger Gültigkeit je
      Feld**: Tankinhalt 1 Byte (% oder ‰, 255 = unbekannt) gilt für
      **alle kraftstoffbetriebenen Einheiten** (Pkw/Lkw/Boot,
      Generator/Anhänger-Generator); abgegebene Leistung 2 Byte (z. B.
      0,1-kVA-Schritte, Sentinel = unbekannt) nur für **Generatoren**.
      Exakte Kodierung legt Artefakt 02 fest (feste Felder mit
      „unbekannt“-Sentinel für alle Geräte ist der einfachste Kandidat,
      weil Airtime bis 29 Byte ohnehin gleich ist).
- [ ] Jeder Zusatzwert wird nur geliefert, wenn das Gerät die Quelle
      tatsächlich hat (Tanksensor/Fahrzeugdaten bzw. Generator-Regler –
      Erfassung ist Artefakt 03/Hardware, nicht Teil dieser Story).
      Fehlt sie, steht im Payload „unbekannt“ – **niemals 0**: 0 kVA kann
      „Generator aus“ bedeuten, 0 % „Tank leer“; beides darf nicht mit
      „kein Sensor“ verwechselt werden. Im GeoJSON erscheinen sie dann als
      `null` (US-18). Tank einer Einheit ohne Tank (Fuß, reiner Anhänger,
      Elektrofahrzeug ohne Sensor) ist regelhaft „unbekannt“.
- [ ] Höhe und Satellitenzahl werden in v1 **nicht** übertragen (intern im
      Provider vorhanden, bleiben aber lokal). Eine Aufnahme wäre nur mit
      einem Layout-Wechsel über die 29-Byte-Grenze und neuer
      Budget-Rechnung (US-21) möglich.
- [ ] Der Zeitstempel bleibt Teil des Basis-Payloads (US-02/D5).

### US-17 · Empfänger-Host: unbeaufsichtigt und verbunden bleiben *(Should)*

> Als **Betreiber des Lagezentrums** möchte ich, dass der stationäre
> Empfänger-Host über die ganze Einsatzdauer ausliest, ohne dass jemand
> daneben sitzt, **damit** keine Position verloren geht, nur weil Bluetooth/
> Seriell kurz abgerissen ist. *(Im integrierten ESP32-Fall gilt dieselbe
> Forderung für dessen Netz-/Broker-Verbindung, US-19.)*

**Akzeptanzkriterien**

- [ ] Der Host verbindet sich beim Start automatisch mit dem stationären
      Node – **Seriell zuerst** (v1-Testweg), Bluetooth als gleichwertige
      Variante mit identischem Protokoll – und liest laufend aus
      (Push-Benachrichtigung + Queue auslesen); er läuft als Hintergrund-
      dienst, nicht nur bei geöffneter Webseite.
- [ ] Nach Verbindungsabriss stellt er die Verbindung automatisch wieder her
      und leert die Offline-Queue des Nodes, soweit vorhanden. Voll zulasten
      der Vergangenheit: Bei voller Queue verwirft die Firmware die ältesten
      Kanal-Frames – die **Karte** muss trotzdem die neueste Position zeigen;
      Lücken im Track (US-15) werden akzeptiert und kenntlich gemacht.
- [ ] Verbindungszustand (Host ↔ Empfänger-Node) und Empfangsqualität
      (z. B. SNR aus Frame 0x1B) sind auf der Webseite sichtbar, damit ein
      Ausfall von „kein Sender aktiv“ vs. „Empfänger tot“ unterscheidbar ist.
- [ ] Dekodierfehler/ungültige Frames werden gezählt und geloggt (Datei/Log),
      führen aber weder zum Absturz noch zum Blockieren des Auslesens.

### US-18 · Austauschformat GeoJSON

> Als **Integrator/Lagezentrum** möchte ich alle Positionen in einem
> Standardformat erhalten, **damit** Karte, Queue-Verbraucher und künftige
> Werkzeuge dieselben Daten ohne Spezialformat lesen können.

**Akzeptanzkriterien**

- [ ] Jede dekodierte Meldung wird ein GeoJSON-**Feature** (`Point`,
      Koordinaten in GeoJSON-Reihenfolge **[Länge, Breite]**, RFC 7946).
      Ungültige Positionen (US-07) erzeugen **kein** Feature.
- [ ] Zusätzlich wird ein **aktueller Stand** als `FeatureCollection`
      angeboten (genau ein Feature pro Einheit = deren neueste Meldung),
      z. B. als Datei und/oder HTTP, damit die Karte ohne eigenen Zustand
      starten/aktualisieren kann.
- [ ] Aus den Punkt-Features abgeleitete **Trace-Features**
      (`LineString`/`MultiLineString`, US-15) werden im selben Format
      angeboten. Die Linie ist eine reproduzierbare Ableitung derselben
      Daten – kein zweites, abweichendes Format.
- [ ] Die `properties` enthalten mindestens: Einheitkennung (US-02),
      Anzeigename, wenn zugeordnet, Fix-Zeitstempel und Empfangszeit
      (jeweils ISO 8601/RFC 3339 **in UTC**, z. B. `...Z`; Umrechnung aus
      der Unix-Zeit des Payloads, D5), Kurs (oder `null`, wenn
      unbekannt/Stillstand), Geschwindigkeit
      (Einheit im Schema festgelegt), Genauigkeit (HDOP, D3), Betriebsart
      (Delta-Modus oder zeitgesteuert, US-03/US-04), SNR/Kanal als
      Herkunfts-Metadaten sowie eine **Schema-Version**.
      Fehlende Werte sind `null` – nie eine erfundene `0`.
- [ ] Das Properties-Schema (Namen, Einheiten, `null`-Regeln) ist in Artefakt 02
      verbindlich dokumentiert und mit Replay-Testvektoren (US-09) abgedeckt:
      gleiches Radio-Framing → bytegleiches/äquivalentes GeoJSON auf allen
      Empfangswegen (Seriell, Bluetooth, integrierter ESP32).

### US-19 · Weiterleitung an MQTT *(Should; integrierter ESP32: Could)*

> Als **Betreiber** möchte ich Positionen in einen MQTT-Broker einspeisen,
> **damit** externe Systeme (Lagebild, Alarmierung, Archiv, Auswertung)
> sie abonnieren können – vom Host ebenso wie von einem integrierten
> ESP32-Empfänger. **MQTT ist als Protokoll entschieden** (AMQP ist nicht
> Teil von v1, D2c).

**Akzeptanzkriterien**

- [ ] Pro Meldung wird der **komplette Datensatz** (GeoJSON-Punkt-Feature,
      US-18) als eine MQTT-Nachricht auf das **Topic der Einheit**
      gesendet, abgeleitet aus der Kennung (D4): Vorschlag
      `position/<4 Buchstaben>/<4 Ziffern>` (z. B. `position/odue/2455`) –
      ein führendes `/` (leere erste Ebene) wird vermieden. Damit lässt sich
      gezielt abonnieren (`position/odue/#` = Serie, `position/#` = alle
      Einheiten) statt alles auf ein Sammeltopic zu werfen und dort zu
      filtern. Broker-Adresse, Topic-Präfix und Zugangsdaten sind
      konfigurierbar, **nie** im Code hartkodiert; TLS, wenn der Broker es
      verlangt. Das Topic-Schema ist reine **Empfänger-/Host-Konvention**
      (der Sender kennt kein MQTT; integrierter ESP32 publiziert dasselbe
      Schema, US-19 Gerätevarianten). QoS/Retain legt Artefakt 02 fest
      (Empfehlung: QoS 1, Ereignisse nicht retained – Duplikate fängt die
      Dedup-Logik über Kennung+Zeitstempel, US-09).
- [ ] Über MQTT laufen die **Ereignisse** (Punkt-Features). Traces
      (US-15) werden daraus beim Empfänger/Abonnenten bzw. im Host gebaut
      und per Datei/HTTP exportiert – nicht bei jeder Meldung als wachsende
      Gesamt-Linie über den Broker geschickt.
- [ ] Zweigleisig, gleiches Ausgabeformat: (a) **Host** (`tools/position_receiver/`,
      z. B. Python-Service) veröffentlicht für den seriellen/Bluetooth-Node;
      (b) **integrierter ESP32-Node** dekodiert selbst und veröffentlicht
      direkt – ohne Seriell-/Bluetooth-Umweg.
- [ ] Ist der Broker/WLAN-Verbund nicht erreichbar, puffert der Sender
      begrenzt (neueste Positionen zuerst / älteste verwerfen wie in US-17)
      und blockiert **nie** den Mesh-Empfang bzw. die Firmware-Loop.
      Wiederverbindung erfolgt automatisch.
- [ ] Protokoll ist **MQTT** (entschieden). AMQP wird in v1 nicht gebaut;
      falls später nötig, bleibt die GeoJSON-Nachricht (US-18) unverändert
      und nur der Transport käme hinzu.

### US-20 · Web-Karte mit konfigurierbarem Layer *(Should)*

> Als **Lagezentrum** möchte ich eine einfache Referenz-Karte, deren
> Hintergrund-Layer ich wechseln kann, **damit** die Anzeige im Einsatz
> (ggf. ohne Internet) mit lokalem Kartenmaterial läuft.
> **Phase 2:** umgesetzt erst, wenn das GeoJSON-Format (US-18, inkl.
> Decoder und MQTT) steht – die Webseite ist Verbraucher des GeoJSON,
> nicht dessen Voraussetzung.

**Akzeptanzkriterien**

- [ ] Die mitgelieferte Web-Ansicht (`tools/position_receiver/`, Referenz-
      darstellung – keine Voll-Lagezentrum-Software) rendert Einheiten aus
      dem GeoJSON-Stand (US-18): Marker mit Kursrichtung, Popup mit
      Kurs/SOG/Genauigkeit/Alter, veraltete Einheiten abgesetzter Markierung
      (US-04/US-09) sowie je Einheit ihren Trace als **Polyline**
      (`LineString`/`MultiLineString`, US-15) unter dem aktuellen Marker.
- [ ] Bibliothek **Leaflet oder OpenLayers** (Entscheidung D2c/Artefakt 03;
      Empfehlung für v1: Leaflet, klein und ohne Build-Schritt lauffähig).
- [ ] Der Basis-Layer ist **konfigurierbar** (Layer-URL/-Vorlage in einer
      Config-Datei): Online-Dienst im Bürotest ebenso wie lokaler/offline
      Tile-Server oder heruntergeladene Kacheln an der Einsatzstelle.
      Es sind keine Layer-URLs im Code hartkodiert.
- [ ] Verbindungsstatus des Empfängers (US-17) ist auf der Seite sichtbar.

### US-21 · Duty-Cycle-Budget aus der Paketgröße ableiten *(Must)*

> Als **Geräteverwalter/Netzverantwortlicher** möchte ich aus der Größe des
> Datenpakets und den Funkeinstellungen die maximal zulässige Zahl von
> Meldungen pro Stunde berechnen und davon einen Anteil als Nutzungsbudget
> festlegen, **damit** das Delta-Modell (US-03) auf einer rechtssicheren,
> nachvollziehbaren Raten-Obergrenze beruht statt auf geratenen Intervallen.

**Akzeptanzkriterien**

- [ ] Die Rechnung ist in Artefakt 02 dokumentiert und nachvollziehbar
      (Tabelle/Werkzeug). Eingaben: Paketgröße aus dem Payload-Layout
      (inkl. Kennung, z. B. 8 Zeichen wie `odue2455`, plus Mesh-/Kanal-Overhead),
      Funkparameter (z. B. SF/BW/CR – die Firmware schätzt die Sendezeit
      bereits, `getEstAirtimeFor`), anwendbarer Duty Cycle des Bandes
      (**869,6118 MHz / 62,5 kHz, 10-%-Subband = 360 s/h**, A5/D7; SF/CR
      des Presets noch offen). Band und Breite sind damit fixiert; die
      SF-Wahl verändert die Airtime um mehr als eine Größenordnung (§7).
      Eine vorläufige Durchrechnung steht in §7. Achtung Blockpadding:
      Payloads bis 29 Byte kosten gleich viel Airtime, das 30. Byte springt
      auf den nächsten 16-Byte-Block (§7).
- [ ] Ergebnis der Rechnung: **theoretisches Maximum** `N_max` =
      ⌊Duty-Cycle-Sekunden/h ÷ Airtime je Paket⌋ Meldungen/h **je Gerät**.
      Von diesem Maximum legt der Betreiber den **Nutzungsanteil** fest
      (z. B. 50 %); das nutzbare Budget `N` und `T_min = 3600 s / N`
      (US-03) folgen daraus. Zusätzlich muss das Delta-Profil (US-03) gegen
      `N` geprüft werden: Sein Maximum ist die kürzeste implizierte Zeit
      über alle Anker (Richtwerte §7: 50 km/h → 1 km = 72 s = 50/h); liegt
      sie über `N`, dominiert `T_min` und streckt die Abstände. Der
      Nutzungsanteil bleibt Reserve für Weiterleitungen/Fremdverkehr und
      dafür, dass viele Geräte denselben physischen Funkkanal teilen – das
      Budget je Gerät ist nicht die Kapazität des Funkkanals (Summe über
      alle Einheiten und sonstigen Verkehr auf dem Preset beachten; der
      logische Gruppenkanal ist dafür irrelevant, A5).
- [ ] **Flotten-Rechnung (bis ~50 Nodes in der Zielgruppe, A5):** Artefakt 02
      enthält eine Aggregatbetrachtung, nicht nur das Einzelgerät:
      Meldungen/h der Flotte im jeweiligen Betriebszustand (Stillstand
      30-min-Takt, Fuß, Stadt) × Airtime × mittlere Weiterleitungs-Hops,
      einmal als Belegung des **physischen Funkkanals** (Frequenz/Preset)
      im jeweiligen Hörbereich und einmal als Duty-Last **je physischem
      Sender** (v. a. eines Repeaters, der alle hört). Der logische
      MeshCore-Gruppenkanal ist dabei **keine** Kapazitätsgrenze: Aufteilung
      auf mehrere logische Kanäle bei gleichem Preset entlastet weder
      Medium noch Repeater (sie erreicht der Empfänger nur nicht – die
      Luftschnittstelle schon). Beispiel festes Preset SF8/CR8/10 %
      (360 s/h, ≈0,509 s/Paket): 50 Nodes zu Fuß × 12/h = 600 Meldungen/h;
      ein alles hörender Repeater könnte davon ≈707/h weiterleiten –
      allein der Tracker fräße ≈85 % seines Budgets, im Stadt-Profil
      (50/h je Node = 2.500/h) wäre
      er deutlich überlastet, lange bevor ein Einzelgerät legal am Limit ist.
      Ergebnis ist eine **Planungstabelle nach Flottengröße und Topologie**
      (z. B. 10/25/50 Nodes je Hörbereich → zulässiges
      `T_stat`/`T_min`/Profil-Skalierung), aus der der Verwalter die Werte
      je Einsatz konfiguriert (US-06). Verstreute Topologie (mehrere
      Repeater, Teilabdeckung) entspannt die Rechnung – sie bleibt
      Szenario, keine Garantie.
- [ ] Ändert sich Paketgröße oder Funkparameter, muss die Rechnung
      wiederholt bzw. aktualisiert werden; Artefakt 02 enthält daher die
      Formel, nicht nur eine Zahl. Ob das Gerät `N`/`T_min` zur Laufzeit
      selbst aus Airtime + Duty Cycle ableitet oder der Verwalter die
      Ergebniswerte konfiguriert (US-06), entscheidet Artefakt 03.
- [ ] Die Kennungslänge ist Teil der Paketgröße: Ändert sich das
      Kennungsformat (D4), ändert sich auch das Budget minimal mit – die
      Rechnung muss diese Abhängigkeit ausweisen.
- [ ] Der **firmwareinterne Airtime-Budget-Mechanismus ersetzt diese Rechnung
      nicht**: Der `Dispatcher`-Budget (Fenster 1 h, `duty = 1/(1+factor)`)
      steht im Companion-Default auf Faktor 1,0 (50 %) und kann kein
      1-%- oder 10-%-Limit erzwingen. Das Tracker-Feature muss sein
      `T_min` daher selbst durchsetzen (US-03/US-13). Ob zusätzlich
      `airtime_factor` passend gesetzt wird, entscheidet Artefakt 03.

## 6. Nicht-funktionale Anforderungen

| ID | Anforderung |
|---|---|
| NFR-01 | **Vertrauen:** Group-Data ist unverifiziert und vom Sender nicht signiert. Jeder Kanal­schlüssel-Inhaber kann Positionen fälschen. UI/Doku müssen Positionsdaten als unverifizierte Information kennzeichnen; keine sicherheitskritischen Entscheidungen allein darauf stützen. |
| NFR-02 | **Datenschutz/Transparenz:** Laufende Positionsmeldung ist am Gerät erkennbar (US-08) und standardmäßig aus. Es wird nur in den konfigurierten Zielkanal gesendet. Die beim Empfänger gespeicherte Positions-Historie (Traces, US-15) ist besonders schützenswert: Aufbewahrungs-/Löschfrist und Exportwege sind konfigurierbar, der Zugriff folgt dem lokalen Lagezentrum-Konzept (kein ungeplanter Versand ins Internet). |
| NFR-03 | **Kompatibilität:** Bestehender Chat-, Kontakt- und Room-Betrieb sowie andere Group-Data-Typen bleiben unverändert. Empfänger ignorieren fremde Daten­typen und fehlerhafte Payloads, ohne abzustürzen. |
| NFR-04 | **Robustheit:** Fehlerhafte Konfiguration, GPS-Ausfall oder voller Packet-Pool dürfen das Gerät nicht blockieren oder in einen Sende-Loop bringen (Fallbacks: US-07, US-13). |
| NFR-05 | **Wartbarkeit/Testbarkeit:** Delta-/Budget-Logik (US-03/US-04/US-21) ist isoliert testbar (Host-Unit-Tests im `test/`-Verzeichnis), ohne Hardware und ohne Funk. |

## 7. Modell: Delta-Profil mit Duty-Cycle-Obergrenze (Richtwerte D7)

Kein Zeitprofil mehr – das Positions-Delta trägt die Geschwindigkeitslogik:

```
Delta(v) = Profil(v)   Anker (SOG→Delta), dazwischen interpoliert, darüber gedeckelt
           Richtwerte: 6 km/h→500 m, 50 km/h→1.000 m (alt. 2.000 m), 80 km/h→5.000 m
Rate     = Delta(v)/v  implizite Zeit je Segment; Maximum über alle Anker ist die Profil-Rate
N_max    = ⌊ Duty-Cycle-Sekunden/h ÷ Airtime je Paket ⌋    (je Gerät, US-21)
T_min    = 3600 s / N  harte Rate-Obergrenze aus dem Budget (N ≤ N_max nach Nutzungsanteil)
Bewegung: spätestens alle T_move_max = 15 min melden (Heartbeat-Obergrenze, US-03)
Stillstand: Mittelungs-Fenster (15/30 min) Delta der Ø-Koordinate < 100 m →
            zeitgesteuert alle T_stat = 30 min (US-04)
Senden, wenn Delta(v) erreicht UND ≥ T_min vergangen (oder T_move_max-/T_stat-Fälligkeit)
```

**Abgleich Profil ↔ Duty Cycle** (Richtwerte, festes Preset SF8/CR8
≈509 ms):

| Anker | Delta | implizit | Meldungen/h | Airtime/h | Anteil am 360-s-Budget |
|---|---|---|---|---|---|
| 6 km/h (Fuß) | 500 m | alle 300 s | 12 | ≈6,1 s | ≈2 % |
| 50 km/h (Stadt) | 1.000 m | alle 72 s | 50 | ≈25,4 s | ≈7 % |
| 50 km/h (Alternative) | 2.000 m | alle 144 s | 25 | ≈12,7 s | ≈4 % |
| 80 km/h (Deckel) | 5.000 m | alle 225 s | 16 | ≈8,1 s | ≈2 % |

Das Profil kostet also selbst am „heißesten“ Anker (50/h) nur ≈7 % des
360-s-Budgets – das Duty-Cycle-Budget ist hier nicht der Engpass,
sondern die **Flottenlast** (Einheiten × Flood, s. u.). `T_min` wirkt
daher primär als Flotten-/Nutzungsbegrenzung, nicht als Legalitätsschutz.
Ob über den
Ankern linear interpoliert wird, entscheidet Artefakt 02 (Vorschlag linear;
Beispiel 30 km/h → ≈770 m, 65 km/h → ≈3.000 m).

**Vorläufige Rechnung (2026-12-10, vor Payload-Freeze in Artefakt 02):**

Vorgeschlagener Payload (26 Byte Basis, finales Layout in Artefakt 02): Kennung 8 +
Breite 4 + Länge 4 + Kurs 2 + SOG 2 + HDOP10 1 + Fix-Zeit (Unix s, UTC) 4 +
Flags 1, plus **3 Byte Gerätezusatz** (Tank % für Fahrzeuge/Generatoren +
Leistung kVA nur Generatoren, US-16) = 29 Byte, gleiche Funkgröße.
Funkgröße beim Sender (Flood, Pfad noch leer):

```
Daten 26 B + GroupData-Kopf 3 B = 29 B Klartext → AES-Blockpadding auf 32 B
+ Kanal-Hash 1 B + MAC 2 B = 35 B Payload → + Header 1 B + Pfad-Länge 1 B = 37 B roh
(optional +4 B Transport-Codes mit Region-Scope = 41 B; Repeater hängen je Hop
1 Pfad-Hash an und senden entsprechend länger)
```

> **Blockpadding ist der Hebel:** Jeder Payload bis 29 Byte kostet gleich viel
> Airtime (32-Byte-Chiffretext). Das 30. Byte springt auf 48 Byte Chiffretext
> (53 Byte roh; feste-Preset-Airtime 509 ms → 640 ms, ≈26 % mehr Airtime bzw. ≈707 → ≈562 Meldungen/h).
> **v1 bleibt daher ≤ 29 Byte.**

Airtime nach LoRa-Standardformel (expliziter Header, CRC an, MeshCore-Präambel
32 Symbole bei SF ≤ 8, sonst 16; am Gerät liefert `getTimeOnAir` den
maßgeblichen Wert). **Festgelegtes Preset: 869,6118 MHz / 62,5 kHz /
SF8 / CR8 (4/8) / 22 dBm** – im 869,4–869,65-MHz-Subband mit 10 %
Duty Cycle = **360 s/h je Sender** (ERP-Grenze des Subbands gegen
Sendeleistung + Antenne in Artefakt 03 prüfen):

| Paketgröße (festes Preset SF8/CR8) | Airtime | `N_max` @10 % (360 s/h) |
|---|---|---|
| **37 B (v1, 29 Byte Daten)** | **≈ 509 ms** | **≈ 707 /h** |
| 41 B (mit Transport-Codes) | ≈ 542 ms | ≈ 665 /h |
| 53 B (hypothetisch >29 Byte Daten) | ≈ 640 ms | ≈ 562 /h |

Das sind **theoretische Legal-Maxima je Gerät**, wenn es sonst nichts sendet
(Adverts, Chat, Weiterleitungen kosten ebenfalls Airtime – bei Repeatern
zusätzlich je Hop). Das Delta-Profil oben (max. ≈50/h am 50-km/h-Anker) bleibt
deutlich darunter; der Nutzungsanteil (US-21) begrenzt zusätzlich die
Rate-Obergrenze für Konfigurationen, in denen das Profil sie reißen würde.

**Flottenlast bei bis zu ~50 Nodes in einer Zielgruppe (festes Preset
SF8/CR8, 37 B ≈ 0,509 s):** Addiert man die Profilraten der Flotte, ist
nicht das Einzelgerät der Engpass, sondern der physische Funkkanal
(Frequenz/Preset) im Hörbereich und das Budget weiterleitender Sender.
Der logische MeshCore-Gruppenkanal begrenzt davon nichts – mehrere
logische Kanäle auf demselben Preset teilen sich Medium und Repeater:

| Zustand (alle 50 Nodes) | Meldungen/h gesamt | Erstsendungs-Airtime | Last eines Repeaters, der alle hört* |
|---|---|---|---|
| Stillstand (30-min-Takt) | 100 | ≈51 s/h | ≈100 Weiterleitungen ≈14 % seines 360-s-Budgets (60-min-Takt: ≈7 %) |
| Zu Fuß (12/h je Node) | 600 | ≈305 s/h | ≈85 % |
| Stadt 50 km/h (50/h je Node) | 2.500 | ≈1.272 s/h (≈35 % der Kanalzeit) | ≈353 % – praktisch unmöglich |

\* Oberes Szenario „ein Repeater hört alle 50“: verteilte Topologien
entspannen das, Konzentration an einer Einsatzstelle ist aber realistisch.
Der node-individuelle Offset (US-13) verhindert Gleichzeitigkeit, **nicht**
 diese Aggregatlast. Konsequenz für Artefakt 02: Planungstabelle
Flottengröße → zulässige Takte (US-21) – im Stillstand ist das Szenario
gut verträglich, zu Fuß bei Konzentration knapp (85 %), das Stadt-Profil
wäre zu skalieren. (Andere SF/CR-Werte sind mit dem festen Preset nicht
mehr vorgesehen.)

> Offen für D7: Stadt-Anker 1 km vs. 2 km bei 50 km/h; Interpolationsregel;
> Nutzungsanteil je nach Flottengröße; Mindest-Delta-Boden;
> Stillstands-Fenster 15 vs. 30 min (Schwelle 100 m, `T_move_max` 15 min und `T_stat` 30 min als
> Richtwerte); Maximal-Fix-Alter (US-07).

## 8. Offene Entscheidungen

| ID | Frage | Optionen / Empfehlung | Blocker für |
|---|---|---|---|
| D1 | Firmware-Basis **und** konkrete Hardware? | **Hardware-Seite beantwortet:** Sende-Nodes **nur mit GNSS-Chip**; Flotte = **T1000-E** (vorhanden), **T-Beam**, **Rak** (z. B. 4631) – alle drei mit GNSS und `companion_radio`-Envs im Repo. Provider-Lage: T1000-E/T-Beam = `MicroNMEALocationProvider` (D3-Erweiterung greift direkt), Rak4631 = `RakLocationProvider` (I2C-Pfad zunächst ohne Speed/Kurs/HDOP, serielle Module via MicroNMEA dagegen mit). **(a) Firmware-Basis: entschieden Companion-Radio** (`examples/companion_radio`) – alle drei Plattformen bringen dafür Envs mit; kein separates Tracker-Example. **(c) Empfänger-Hardware:** nur für die integrierte ESP32-Variante konkret zu wählen (D2c; ein T-Beam wäre als ESP32+LoRa-Kandidat denkbar). Testgeräte für Artefakt 04: T1000-E vorhanden, T-Beam/Rak in der Flotte. | Artefakt 03/04 |
| D2 | Wer empfängt/darstellt? | **Entschieden:** Stationärer MeshCore-Node (Empfänger) → Bluetooth/Seriell → Host-Gerät liest Datagramme aus, bereitet auf, Web-Karte. Umsetzung als US-09/US-15/US-17. | – |
| D2b | Host-Gerät/Transport, Ablageort, Karten-Layer, Zwischenformat? | **Entschieden:** (1) Host darf auch ein **ESP32** sein, der an einen **MQTT-Broker** weiterreicht – ggf. sogar als integrierter Empfänger-Node. (2) **Alle Varianten sollen möglich sein** (Seriell, Bluetooth, integriert); **Seriell zuerst**, weil für Tests am leichtesten (Replay). (3) Host-/Web-Code **in diesem Repo** (`tools/position_receiver/`). (4) Layer **konfigurierbar** (Leaflet/OpenLayers); primäres Zwischenformat ist **GeoJSON** (US-18), inkl. **Traces als Polyline** (`LineString`, US-15). | – |
| D2c | Details Empfänger-Stack? | **Entschieden:** Protokoll **MQTT** (AMQP nicht in v1); **Topic pro Einheit aus der Kennung** (`position/<Buchstaben>/<Ziffern>`, kompletter GeoJSON-Datensatz je Meldung, nur Empfängerkonvention, US-19); **Reihenfolge: GeoJSON (US-18) zuerst, Web-Karte (US-20) danach**. Stillstands-Mittelung als abgeleitete Schwerpunkt-Koordinate in Trace/Karte, Rohpunkte bleiben erhalten (US-15). Noch offen: QoS/Retain-Festlegung, welche ESP32-Variante (WLAN-fähig + LoRa)? Leaflet oder OpenLayers (Empfehlung v1: Leaflet)? Host-Implementierungssprache (Empfehlung: Python-Service ohne Build-Kette, läuft auf PC/RPi)? TLS/Zugangsdaten-Konzept für Broker? Trace-Details für Artefakt 02: Gap-Schwelle für den `MultiLineString`-Split und Exaktheit der Stillstands-Mittelung (Fenster/Properties). | Artefakt 02/03, US-15/18/19/20 |
| D3 | Woher kommen SOG/COG/Genauigkeit? | **Entschieden: bestehendes Interface erweitern** (vom Betreiber bestätigt). Es gibt bereits `LocationProvider` mit konsistentem Snapshot `LastFix` (`getLastFix()`, Felder für Lat/Lon/Höhe/Sats/Zeit/FixMode). `MicroNMEA` 2.0.6 (im Build) liefert zusätzlich `getSpeed()` (Knoten×1000, aus RMC), `getCourse()` (Milligrad) und `getHDOP()` (Zehntel, 255=unbekannt) – `saveFix()` kopiert davon aber nur HDOP in den Guard-Pfad, nicht in den Snapshot. **Vorschlag:** `LastFix` um `speedKn1000` (`LONG_MIN`=unbekannt), `courseMilliDeg` (0–359999, `LONG_MIN`=unbekannt) und `hdop10` (255=unbekannt) ergänzen und in `saveFix()` füllen; Bestandprovider (Rak-I2C-Pfad) lassen die Sentinels stehen, bis ihr Treiber sie liefert. Keine neue Interface-Hierarchie nötig. Caveats: Speed/Kurs kommen aus der letzten RMC-, HDOP/Sats aus der letzten GGA-Sentence (Parser hält Zustand, bei 1 Hz praktisch kohärent); Kurs wird bei Stillstand anwendungsseitig als ungültig markiert (US-02), weil Empfänger dann 0/letzten Kurs liefern. Umsetzung Artefakt 03. | US-02, US-14, Artefakt 03 |
| D4 | Senderkennung im Payload? | **Entschieden:** Stabile Kennung aus **4 Buchstaben + 4 Ziffern** (8 ASCII-Byte, z. B. `odue2455`, `ohaa8600`). Die Buchstaben sind ein **eindeutiger Index in einer Liste**, aus den **Ziffern werden weitere Informationen abgeleitet** – Auswertung/Listenpflege gehört zu Verwaltung/Empfänger (Artefakt 02 legt Bedeutung und Ablage der Liste fest), die Firmware konfiguriert/transportiert die Kennung nur als opake 8 Byte. Damit entfällt die PubKey-Präfix-Variante als Payload-ID (PubKey bleibt Geräteidentität der Firmware, ist aber nicht die Einheitenkennung im Datagramm). Der Empfänger-Host (US-09) darf zusätzlich eine Zuordnungstabelle Kennung → Anzeigename pflegen – der Kanal-Index im Companion-Frame ist dafür **keine** Senderkennung (er bezeichnet nur den Kanal am Empfänger-Node). | US-02/09, US-21 |
| D5 | Weitere Felder: Fix-Zeitstempel, Höhe, Akku, Satelliten/Fixmodus, Tank/Generatorwerte? | Zeitstempel: **entschieden Must, als Unix-Zeitstempel** (`uint32`, Sekunden seit Epoch, little-endian, **UTC**) im Funk-Payload – kompakt (4 Byte) und zeitzonenfrei eindeutig; `0` = unbekannt/ Uhr nicht gesetzt (Artefakt 02). **Kein Atom-/ISO-Text über Funk** (wäre ~20 Byte und sprengte das 29-Byte-Budget); die ISO-8601/RFC-3339-UTC-Darstellung (US-18, z. B. `2026-12-10T21:30:00Z`) erzeugt erst der Empfänger-Host, lokale Zeitzone ist reine Anzeige-Konvention dort. **Höhe/Satelliten: nicht in v1** (primär bodengebunden, Betreiber-Entscheid; Satelliten bleiben intern im Provider/Guard). **Stattdessen relevant:** Tankinhalt (%) für **alle Kraftstofffahrzeuge und Generatoren** sowie abgegebene Leistung (kVA) nur für Generatoren (US-16, je Feld unabhängig gültig/Sentinel). **Budget:** Datenpayloads bis 29 Byte kosten gleich viel Airtime (AES-Block 32 B); Basis 26 Byte lässt **3 Byte ohne Airtime-Kosten frei** – Referenzbelegung Tank 1 Byte + Leistung 2 Byte (Sentinel=unbekannt, niemals 0). Das 30. Byte springt auf den nächsten Block (+16 B roh, beim festen Preset SF8/CR8 ≈26 % mehr Airtime) und bleibt v1 tabu. | Payload-Design, US-16 |
| D6 | Kanal-Auswahl & Konfig-Weg? | **Weg entschieden:** Konfiguration über die bestehende Companion-CLI als **einzelne `set trk.<param> <wert>` / `get trk…`-Kommandos** (lokal seriell, Muster wie die vorhandenen `set …`-Kommandos in `MyMesh::handleCommand`); persistiert in den Companion-Prefs (internes JSON-ähnliches `ConfigSerializer`-Format). **Kein JSON-Blob auf das Gerät** (serielle CLI: 80-Zeichen-Zeilenpuffer) – JSON existiert nur hostseitig als Fleet-Konfiguration und wird per Provisioning-Schritt in `set`-Folgen übersetzt + per `get` verifiziert (Details Artefakt 02 §6.1 / 03). **Kanal wird mit-provisioniert:** erst `CMD_SET_CHANNEL` (Name + Zufalls-Secret, freier Slot via `CMD_GET_CHANNEL`-Enumeration) auf Sender *und* Empfänger, dann `channel_idx` darauf setzen; Firmware führt den Index, das Provisioning löst per Name auf. Offen bleibt nur: exakte Schlüssel, Remote-CLI erlaubt ja/nein. | US-05/06, Artefakt 03 |
| D7 | Konkrete Zahlen & Guards? | **Preset entschieden: 869,6118 MHz / 62,5 kHz / SF8 / CR8 / 22 dBm** (10-%-Subband, 360 s/h; ≈509 ms/Paket → ≈707/h Legal-Maximum, §7). **Flotte: bis ~50 Nodes in der Zielgruppe** als Planungsannahme (maßgeblich je Hörbereich/Repeater, A5); **node-individueller Initial-Offset ist Must** (US-13, Mechanismus Artefakt 03). **Richtwerte übernommen** (§7): Delta-Anker 6 km/h→500 m, 80 km/h→5 km; **Stadt-Anker offen: 1 km vs. 2 km bei 50 km/h**. Stillstand über Ø-Koordinaten-Fenster (15/30 min offen) mit <100 m als Richtwert, `T_move_max`-Richtwert 15 min in Bewegung, `T_stat`-Richtwert 30 min im Stillstand – bei 50 Nodes in einem Repeater-Bereich ggf. auf 60 min zu verlängern bzw. per `T_min` ein reines 10–15-min-Raster zu erzwingen (§7 Flottenlast, US-03). **Gerechnet (festes Preset)**: ≈707/h @10 % theoretisches Maximum je Gerät; Flottenaggregat (v. a. Stadt-Profil bei Konzentration) ist der Engpass. Offen: Nutzungsanteil & Profil-Skalierung nach Flottengröße, Interpolationsregel, Mindest-Delta-Boden, Maximal-Fix-Alter (US-07), Glättung (US-03). | Artefakt 02, US-03/04/07/13/21 |
| D8 | „Kein Fix“-Heartbeat senden? | **Entschieden: Ohne GPS-Fix wird gar nichts gesendet** – weder Position noch Status/Heartbeat-Datagramm (v1). Sichtbarkeit nur lokal (US-12); Empfänger erkennt Ausfall über Grace-Frist (US-04). | US-07/04 |
| D9 | Manuelles Senden vs. Mindestintervall? | **Entschieden: kein Override.** Manueller Trigger respektiert `T_min` strikt; vorher Ablehnung lokal mit Restzeit. Einzige Ausnahme: allererste Sendung nach Aktivierung (keine Vorgängersendung). | US-10/11/13 |
| D10 | Daten­typ (16 Bit)? | **Entschieden (Entwicklung): `0xFF01`.** Jedes `PAYLOAD_TYPE_GRP_DATA`-Datagramm trägt einen 16-Bit-`data_type` als **Anwendungs-Kennung** (Firmware transportiert ihn nur, der Empfänger-Host filtert danach – ohne ihn würden sich fremde GroupData-Anwendungen gegenseitig stören). **Entwicklung:** eigener Wert aus dem Dev-Bereich `FF00–FFFE`, festgesetzt auf **`0xFF01`** (nicht `0xFFFF` = generischer Dev-Namespace). Die Größe (2 Byte) ist in der 29-Byte-Rechnung (§7) bereits enthalten, der konkrete Wert kostet nichts. **Später:** offizieller Bereich `0100–FEFF` per PR in `docs/number_allocations.md` registrieren, sobald eine lauffähige Demo existiert (wie MeshTrax `0170`, meshseq `0180` u. a.). | Artefakt 02 |

## 9. Nächste Schritte

1. Annahmen A1–A5 und Entscheidungen D1–D10 im Review schließen (offen u. a. D2c-Reste, D6-Rest, D7). Entschieden: D1, D2, D2b, D3, D4, D5, D8, D9, D10 und MQTT (Teil von D2c).
2. Artefakt 02: **erstellt (Draft v0.1, [02-protocol-spec.md](./02-protocol-spec.md))** – Payload-Layout (`0xFF01`, 29 Byte), Konfigurationsmodell, GeoJSON-Schema, MQTT-Topics je Kennung, Host-Dekodierung inkl. Testvektoren. Duty-Cycle-Rechnung bleibt in §7/US-21 und wird mit Preset-Festlegung (D7) finalisiert. Nächster Schritt: Review von 02, dann Artefakt 03.
3. Artefakt 03: Integrationsdesign (Provider-Erweiterung, GPS-Betriebsart, Persistenz, CLI).
4. Umsetzung mit Tests gegen die Akzeptanzkriterien oben.
