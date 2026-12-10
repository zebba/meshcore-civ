# SDD – Positions-Tracker (Katastrophenschutz)

Spec-Driven Development für die automatische Positionsmeldung per MeshCore.
Erstellt als Arbeitsstand, noch kein implementiertes Feature.

## Artefakte

| # | Dokument | Status | Inhalt |
|---|----------|--------|--------|
| 01 | [01-user-stories.md](./01-user-stories.md) | Draft v0.1 | User Stories, Akzeptanzkriterien, offene Entscheidungen |
| 02 | [Protokollspezifikation](./02-protocol-spec.md) | Draft v0.1 | Payload-Layout (29 B, `0xFF01`), Sender-/Host-Konfiguration, GeoJSON-Schema inkl. Traces, MQTT-Topics je Kennung, Host-Dekodierung mit Testvektoren; Duty-Cycle-Rechnung in 01 §7/US-21 |
| 03 | Technisches Design (folgt) | offen | Integrationspunkt in der Firmware, GPS-Datenquelle, Persistenz |
| 04 | Implementierung + Tests (folgt) | offen | Code, Unit-/Integrationstests, manuelle Feldtests |

## Zielbild (eine Zeile)

Ein GPS-fähiges MeshCore-Gerät sendet ohne Nutzerinteraktion in einem
konfigurierbaren Gruppenkanal ein **Group-Data-Datagramm** (keine Chat‑Nachricht)
mit Breite, Länge, Kurs über Grund, Geschwindigkeit über Grund und
Genauigkeitsangabe. Gesendet wird, wenn sich die Position seit der letzten
Meldung um ein geschwindigkeitsabhängiges Delta verändert hat (höhere
Geschwindigkeit → größeres Delta, Richtwerte: 500 m bei 6 km/h, ~1 km bei
50 km/h, ~5 km bei 80 km/h); die Rate bleibt unter einem
Duty-Cycle-Meldungsbudget. Im Stillstand wird zeitgesteuert gemeldet.

```
GPS-Gerät (Fahrzeug/Trupp) ──LoRa/Flood──▶ stationärer Empfänger-Node
                                              │
              ┌───────────────────────────────┼───────────────────────────────┐
              │ Bluetooth / Seriell           │ integriert (ESP32-Node)     │
              ▼ Companion-Protokoll (0x1B)    ▼ dekodiert direkt (onChannelDataRecv)
        Host (PC/RPi/Tablet)           ESP32 publiziert direkt
              └───────────────┬───────────────┘
                              ▼  normalisiertes Format: GeoJSON
                   MQTT-Broker und/oder Web-Karte (Leaflet/OpenLayers,
                   Layer konfigurierbar, Lagebild)
```

Empfänger-Varianten (alle sollen möglich sein, Priorität *D2b*): **Seriell
zuerst** (einfachste zu testen: Frames aufzeichnen/wieder abspielen),
Bluetooth gleiches Protokoll, integrierter ESP32 als direkt publizierender
Empfänger. Host-/Web-Code liegt in diesem Repo (`tools/position_receiver/`, neu anzulegen).

## Technische Ausgangslage (im Repo geprüft)

- MeshCore hat **kein Laufzeit-Plugin-System**. „Plugin“ bedeutet hier eine
  Firmware-Erweiterung, z. B. in `examples/companion_radio` auf Basis von
  `BaseChatMesh` (`sendGroupData()` / `onChannelDataRecv()` in
  `src/helpers/BaseChatMesh.cpp`) – endgültig erst mit Artefakt 03.
- Datagramm-Versand: `Mesh::createGroupDatagram(PAYLOAD_TYPE_GRP_DATA, …)`
  (`src/Mesh.h`, `src/Mesh.cpp`); Payload-Aufbau
  `data_type (uint16 LE) + data_len (1) + data` gem. `docs/payloads.md`.
  Für Entwicklung ist der Daten­typ-Bereich `FF00–FFFF` vorgesehen
  (`docs/number_allocations.md`); eine offizielle Vergabe erfolgt erst später.
- Group-Data ist **unverifiziert** (kein Sender­nachweis): Wer den Kanal­schlüssel
  hat, kann beliebige Positionen behaupten. Das muss das Empfängersystem
  berücksichtigen (siehe NFR-01 in den User Stories).
- GPS: `LocationProvider` (`src/helpers/sensors/LocationProvider.h`) liefert
  als konsistenten Snapshot (`LastFix`, `getLastFix()`) heute Breite/Länge
  (×1e6), Höhe, Satellitenzahl, Zeitstempel und Fix-Modus – **nicht**
  Geschwindigkeit, Kurs oder HDOP. Der genutzte Parser (`MicroNMEA` 2.0.6)
  hat diese Werte aber bereits (`getSpeed()` Knoten×1000 aus RMC,
  `getCourse()` Milligrad, `getHDOP()` Zehntel/255=unbekannt; HDOP wird im
  `GPS_GUARD`-Pfad sogar schon gelesen, nur nicht gespeichert). **Lösungsrichtung
  D3:** `LastFix` um diese drei Felder erweitern (Sentinel = unbekannt) und in
  `MicroNMEALocationProvider::saveFix()` füllen – keine neue Interface-Hierarchie
  nötig. Details in den User Stories (D3).
- Beim Companion-Radio ist GPS standardmäßig aus (`gps_enabled=0`,
  `gps_interval=0` in `examples/companion_radio/MyMesh.cpp`). Das
  Positions-Tracking muss sich zu dieser GPS-Steuerung konsistent verhalten.
- **Empfangspfad existiert bereits:** `MyMesh::onChannelDataRecv()` erzeugt
  `RESP_CODE_CHANNEL_DATA_RECV (0x1B)`-Frames (SNR, Kanal-Index, Pfad-Länge,
  Daten­typ, Payload; `docs/companion_protocol.md`) und legt sie in die
  Offline-Queue; der Host liest sie per Push-Benachrichtigung/`CMD_SYNC_NEXT_MESSAGE`
  aus. Bei voller Queue wird das älteste Kanal-Frame verworfen
  (`addToOfflineQueue`) – der Empfänger-Host muss also laufend auslesen
  (US-17). Der stationäre Node braucht denselben Kanal konfiguriert wie die
  Sender; GPS ist für ihn nicht erforderlich.

## Arbeitsweise

1. User Stories besprechen und Entscheidungen D1–D10 schließen.
2. Dann Artefakt 02 (Payload + Konfiguration), danach Artefakt 03.
3. Implementierung strikt gegen die Akzeptanzkriterien der Stories testen.
