# Linxdot Miner als LoRaWAN Gateway

> **Disclaimer:** Linxdot Ltd. ist insolvent. Diese Dokumentation hat keine Verbindung zu Linxdot Ltd. und dient ausschließlich der Community zur Weiternutzung bereits gekaufter Hardware. Der Name "Linxdot" wird nur zur besseren Auffindbarkeit verwendet.

Dieses Repository dokumentiert die Umrüstung eines **Linxdot Helium Miners** (ca. 25€ gebraucht) zu einem vollwertigen LoRaWAN Gateway.

## Hardware

| Komponente | Details |
|---|---|
| Board | Rockchip RK3328 |
| Concentrator | Semtech SX1302 (SPI) |
| RAM | 2 GB |
| Storage | eMMC |
| OS | OpenWrt |
| Connectivity | Ethernet, WiFi (Broadcom BCM43430) |
| Gateway EUI | vom SX1302 Chip: `0016C001FF14049A` |

Der Linxdot ist damit eine der günstigsten Möglichkeiten einen vollwertigen 8-Kanal SX1302 LoRaWAN Gateway zu betreiben.

> **Warnung:** Die LoRaWAN-Antenne immer angeschlossen lassen, wenn das Gerät eingeschaltet ist. Senden ohne Antenne kann den SX1302 Concentrator beschädigen.

---

## Schritt-für-Schritt Übersicht

### 1. Vorbereitung — Helium deaktivieren
→ [linxdot-deheliumize.md](linxdot-deheliumize.md)

Der Linxdot läuft ab Werk mit einem Helium Mining Stack. Dieser muss deaktiviert werden bevor der LoRaWAN Gateway Stack installiert wird.

- Helium Docker Container deaktivieren
- Alle Linxdot-spezifischen Services abschalten
- Root Passwort setzen
- WiFi einrichten
- Hostname setzen

### 2. Gateway Stack wählen und installieren

Je nach Anwendungsfall gibt es zwei Optionen:

---

## Option A — Basic Station (empfohlen für TTN)
→ [linxdot-basicstation.md](linxdot-basicstation.md)

```
SX1302 → xoseperez/basicstation → WebSocket TLS → TTN:8887
```

**Vorteile:**
- Offiziell von TTN empfohlen
- Authentifizierte Verbindung (LNS Key)
- Ein einziger Container — kein lora_init nötig
- Basic Station verwaltet alle GPIOs selbst

**Besonderheiten auf dem Linxdot:**
- Gepatchtes `start_custom.sh` nötig da der Linxdot drei GPIO Pins hat (Power Enable GPIO23, SX1302 Reset GPIO15, SX1261 Reset GPIO17) aber Basic Station standardmäßig nur einen Reset-Pin kennt
- `CLKSRC=1` setzen — reduziert Clock Drift von ~1100ppm auf typisch ±5–15ppm (oszillierend, ohne GPS)

---

## Option B — ChirpStack concentratord (Proof of Concept für TTN)
→ [linxdot-concentratord.md](linxdot-concentratord.md)

```
SX1302 → concentratord (ZMQ) → Forwarder → TTN
```

**Vorteile:**
- Moderne modulare Architektur in Rust
- Mehrere Forwarder parallel möglich (UDP + MQTT gleichzeitig)

**Dokumentierte Forwarder-Varianten:**

| Variante | Stack | Ziel | Auth | Status |
|---|---|---|---|---|
| UDP | concentratord + udp-forwarder | TTN UDP:1700 | keine | ✅ bestätigt funktionierend |
| MQTT | concentratord + udp-forwarder + gateway-bridge v4 | TTN MQTT:1882 | API Key | ⚠️ Gateway verbindet, Packet-Events nicht bestätigt |

**Besonderheiten auf dem Linxdot:**
- `lora_init` Script nötig für Power Enable (GPIO23) und SX1302 Reset (GPIO15)
- GPIO17 (SX1261 Reset) muss für den concentratord Container frei bleiben
- `user: "0:0"` im Container nötig für gpiochip0 Zugriff
- `/tmp:/tmp` Volume Mount für ZMQ Socket Sharing zwischen Containern

---

## Vergleich der Optionen

| | Basic Station | concentratord |
|---|---|---|
| TTN Community | ✅ empfohlen | ⚠️ nur UDP (bestätigt) |
| Eigener NS | ❌ | noch nicht dokumentiert |
| Komplexität | gering | mittel |
| Container | 1 | 2–3 |
| lora_init nötig | ❌ | ✅ |
| Container-Neustart Reset | ✅ gehandhabt | ⚠️ erfordert Reboot |
| Auth zu TTN | LNS Key (WebSocket) | API Key (MQTT) oder keine (UDP) |
| Clock Drift Fix | `CLKSRC=1` | nicht relevant |

---

## GPIO Referenz

```
gpiochip0 (Rockchip RK3328 GPIO Bank 0)

Pin 15 — GPIO0_RK_PB7 — SX1302 Reset
Pin 17 — GPIO0_RK_PC1 — SX1261 Reset (LBT/Spectral Scan)
Pin 23 — GPIO0_RK_PC7 — Power Enable (SX1261 + SX1302)

Formel: Offset = Bank×32 + Port×8 + Pin  (A=0, B=1, C=2, D=3)
```

**Reset-Sequenz:**
1. Power Enable (GPIO23) → HIGH
2. SX1302 Reset (GPIO15) → HIGH → LOW
3. SX1261 Reset (GPIO17) → HIGH → LOW

---

## Bekannte Einschränkungen

**concentratord + Basic Station Protokoll:**
Es existiert aktuell kein Forwarder der ZMQ (concentratord Output) in Basic Station WebSocket (TTN Input) übersetzt. Wer concentratord mit TTN über Basic Station nutzen möchte müsste diese Middleware selbst implementieren.

**TTN Gateway MQTT:**
TTN Gateway MQTT läuft auf Port 1882 (nicht 8883). gateway-bridge v4 unterstützt `concentratord` als Backend nicht mehr — deshalb ist udp-forwarder als lokale Brücke nötig.

**concentratord Reset beim Container-Neustart:**
Das `lora_init` Init-Script übernimmt Power Enable (GPIO23) und SX1302 Reset (GPIO15) nur beim Systemstart. Wird der concentratord-Container ohne vollständigen Reboot neu gestartet, läuft die Reset-Sequenz nicht erneut — der SX1302 antwortet danach möglicherweise nicht. Basic Station hat dieses Problem nicht, da das gepatchte Reset-Script bei jedem Container-Start ausgeführt wird. Ein sauberer Fix würde das GPIO-Handling vollständig in den Container verlagern. Muss weiter untersucht werden.

**Clock Drift ohne GPS:**
Der SX1302 hat einen eigenen Oszillator der nicht mit dem Rockchip synchronisiert wird. Ohne GPS ist `CLKSRC=1` der wichtigste Fix (Basic Station). Der concentratord Stack ist davon nicht betroffen.

---

## Serielle Konsole

```
Baudrate: 1.500.000 (1,5 Mbit)
Format:   8N1
User:     root (kein Passwort ab Werk)
```

---

## Hardware Referenz
→ [linxdot-hardware.md](linxdot-hardware.md)

- GPIO Mapping (SX1302 Reset, Power Enable, LEDs)
- Status LEDs — work-led1/2 konfigurierbar, PHY LEDs automatisch bei LAN, LoRa LEDs hardwareseitig
- GNSS — Footprint vorhanden, PPS Leitungen vermutlich durchverbunden, Modul nachrüstbar
- I2C Devices, serielle Konsole, SPI

---

## Ressourcen

- [ChirpStack Concentratord](https://www.chirpstack.io/docs/chirpstack-concentratord/)
- [xoseperez Docker Images](https://hub.docker.com/u/xoseperez)
- [TTN Console](https://eu1.cloud.thethings.network)
- [Basic Station Dokumentation](https://doc.sm.tc/station/)

---

## Danksagung

Ohne die hervorragende Arbeit von **[Xose Pérez (@xoseperez)](https://github.com/xoseperez)** wäre dieses Projekt nicht möglich gewesen. Seine Docker Images machen den Betrieb auf ARM-Hardware wie dem Linxdot überhaupt erst praktikabel:

- [xoseperez/chirpstack-concentratord](https://hub.docker.com/r/xoseperez/chirpstack-concentratord) — Concentratord für ARM64
- [xoseperez/basicstation](https://hub.docker.com/r/xoseperez/basicstation) — Basic Station für ARM64
- [xoseperez/chirpstack-udp-forwarder](https://hub.docker.com/r/xoseperez/chirpstack-udp-forwarder) — UDP Forwarder für ARM64
- [xoseperez/chirpstack-mqtt-forwarder](https://hub.docker.com/r/xoseperez/chirpstack-mqtt-forwarder) — MQTT Forwarder für ARM64

---

## Contributing

Verbesserungen, Korrekturen und Ergänzungen sind willkommen — besonders für:

- **Board Revisionen** — Unterschiede zwischen integriertem und PCIe Concentrator
- **GNSS Nachrüstung** — wer das Abschirmblech abhebt und den Footprint analysiert
- **USB GPS Test** — NMEA und gpsd Integration
- **LED Mapping** — GPIO Pins der LoRa Status LEDs im Deckel (Version 1)
- **Eigener Chirpstack Stack** — vollständige NS + AS Dokumentation

Diese Dokumentation wurde durch praktisches Reverse Engineering eines Linxdot PCIe Miners erstellt. Andere Hardware-Revisionen können abweichen.

---

## Lizenz

MIT License — Copyright (c) 2026 Fabian Tietz. Siehe [LICENSE](LICENSE) für Details.
