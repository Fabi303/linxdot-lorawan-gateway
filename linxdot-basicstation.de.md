# Linxdot Miner als TTN Gateway — Basic Station

## Hardware

| Komponente | Details |
|---|---|
| Board | Linxdot Miner (Rockchip RK3328) |
| Concentrator | SX1302 über SPI |
| SPI Device | `/dev/spidev0.0` |
| GPIO Chip | `gpiochip0` |

## GPIO Mapping

| Funktion | GPIO | Bemerkung |
|---|---|---|
| Power Enable | 23 | GPIO0_RK_PC7 — muss HIGH vor SPI |
| SX1302 Reset | 15 | GPIO0_RK_PB7 |
| SX1261 Reset | 17 | GPIO0_RK_PC1 — LBT/Spectral Scan |

> **Warnung:** Die LoRaWAN-Antenne immer angeschlossen lassen, wenn das Gerät eingeschaltet ist. Senden ohne Antenne kann den SX1302 Concentrator beschädigen.

## Voraussetzungen

- Docker und docker-compose installiert (Beides bereits vorhanden im Linxdot openWRT Image)
- Linxdot Originalcontainer und Init-Scripts deaktiviert
- `/dev/spidev0.0` vorhanden
- Gateway in TTN Console registriert
- Internetverbindung vorhanden — Docker lädt das Image beim ersten Start von Docker Hub herunter

## Gateway EUI ermitteln

**Vor der Registrierung in der TTN Console durchführen.** Es gibt zwei Optionen — beide funktionieren, aber es muss dieselbe EUI in docker-compose.yml und in der TTN Console verwendet werden.

### Option 1 — SX1302 Chip-EUI (empfohlen)

Der SX1302 hat eine eigene Hardware-EUI, die concentratord direkt auslesen kann:

```bash
docker run --rm --privileged \
  --device /dev/spidev0.0 \
  --device /dev/gpiochip0 \
  -e MODEL=rak_2287 \
  xoseperez/chirpstack-concentratord:4 \
  gateway_eui
```

Das Ergebnis als `GATEWAY_EUI` in docker-compose.yml eintragen.

### Option 2 — MAC-basierte EUI (kein zusätzlicher Docker-Befehl nötig)

Ohne `GATEWAY_EUI` berechnet Basic Station eine EUI-64 aus der eth0-MAC-Adresse mit Standard-FF:FE-Padding. Diese lässt sich aus der MAC-Adresse auf dem Linxdot-Aufkleber selbst berechnen:

```
MAC-Adresse auf dem Aufkleber:  0C:86:29:E0:2E:9C
                                    ↓
FF:FE nach Byte 3 einfügen:     0C:86:29:FF:FE:E0:2E:9C
                                    ↓
EUI-64 (ohne Trennzeichen):     0C8629FFFEE02E9C
```

Basic Station einmal ohne `GATEWAY_EUI` starten und die EUI aus dem Log ablesen — oder direkt aus der Label-MAC wie oben berechnen. Danach `GATEWAY_EUI=0C8629FFFEE02E9C` (eigener Wert) explizit setzen, damit sie stabil bleibt.

> **Wichtig:** Welche EUI auch immer gewählt wird — genau diese EUI in der TTN Console registrieren und in docker-compose.yml setzen. Unterschiedliche EUIs führen dazu, dass das Gateway als nicht verbunden angezeigt wird.

**Warum nicht `GATEWAY_EUI_SOURCE=chip`?** Das xoseperez/basicstation-Image unterstützt diese Variable, damit Basic Station die Chip-EUI direkt vom SX1302 liest. Auf dem Linxdot hat das nicht zuverlässig funktioniert. `GATEWAY_EUI` hardcoden ist der sichere Weg.

## Gateway in TTN Console registrieren

1. [eu1.cloud.thethings.network](https://eu1.cloud.thethings.network) → **Gateways → Register gateway**
2. Gateway ID: frei wählbar (z.B. `mein-gateway`)
3. Gateway EUI: `0016C001FF14049A` (vom SX1302 Chip)
4. Frequency plan: `Europe 863-870 MHz (SF9 for RX2 - recommended)`
5. **Require authenticated connection** aktivieren
6. **Register Gateway** klicken
7. Die beim Anlegen generierten Keys sofort kopieren und sicher aufbewahren — sie sind nur einmalig sichtbar!

```
TC Key:   NNSXS.xxxx...  (für LNS Basic Station Verbindung)
CUPS Key: NNSXS.xxxx...  (für CUPS, optional)
```

> **Wichtig:** Die Keys werden nur beim initialen Anlegen des Gateways angezeigt. Danach können keine neuen LNS/CUPS Keys mehr generiert werden.

## Verzeichnisstruktur

```
/opt/basicstation/
├── docker-compose.yml
└── start_custom.sh        # gepatchtes Start-Script
```

## start_custom.sh erstellen

Das originale Start-Script aus dem Image holen und die `create_reset_file` Funktion anpassen:

```bash
mkdir -p /opt/basicstation
docker run --rm xoseperez/basicstation cat /app/start > /opt/basicstation/start_custom.sh
chmod +x /opt/basicstation/start_custom.sh
```

Dann in `start_custom.sh` die Funktion `create_reset_file` komplett ersetzen:

```bash
function create_reset_file {

    local RESET_FILE=/app/config/reset.sh

    cat > ${RESET_FILE} << 'RESETEOF'
#!/bin/bash
# Linxdot custom reset — alle drei GPIOs
POWER_EN=23
SX1302_RESET=15
SX1261_RESET=17

echo "Linxdot: Power Enable GPIO${POWER_EN} HIGH"
gpioset gpiochip0 ${POWER_EN}=1
sleep 1

echo "Linxdot: SX1302 Reset GPIO${SX1302_RESET}"
gpioset gpiochip0 ${SX1302_RESET}=1
sleep 1
gpioset gpiochip0 ${SX1302_RESET}=0
sleep 1

echo "Linxdot: SX1261 Reset GPIO${SX1261_RESET}"
gpioset gpiochip0 ${SX1261_RESET}=1
sleep 1
gpioset gpiochip0 ${SX1261_RESET}=0
sleep 1
RESETEOF

    chmod +x "${RESET_FILE}"
    ln -s "${RESET_FILE}" /app/config/reset_lgw.sh 2>/dev/null

}
```

> **Hintergrund:** Das originale Script kennt nur einen Reset-Pin. Der Linxdot hat aber drei relevante GPIOs. Das gepatchte Script setzt alle drei in der korrekten Reihenfolge.

## docker-compose.yml

```yaml
version: "3"

services:
  basicstation:
    image: xoseperez/basicstation
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /opt/basicstation/start_custom.sh:/app/start
    devices:
      - /dev/spidev0.0:/dev/spidev0.0
      - /dev/gpiochip0:/dev/gpiochip0
    environment:
      - MODEL=SX1302
      - INTERFACE=SPI
      - DEVICE=/dev/spidev0.0
      - RESET_GPIO=0          # wird durch start_custom.sh übernommen
      - POWER_EN_GPIO=0       # wird durch start_custom.sh übernommen
      - USE_LIBGPIOD=1
      - GPIO_CHIP=gpiochip0
      - CLKSRC=1              # wichtig! reduziert Clock Drift von ~1100ppm auf ±5–15ppm (oszillierend)
      - GATEWAY_EUI=0016C001FF14049A  # eigene SX1302 Chip-EUI eintragen — Pflicht, sonst nutzt das Image die eth0-MAC
      - TC_KEY=NNSXS.xxxx...  # TTN LNS Key hier eintragen
      - TTS_REGION=eu1          # eu1 / us1 / au1 — zum TTN Cluster passend wählen
      - TTS_TENANT=ttn
```

## Autostart

Basic Station läuft mit `privileged: true` als root — kein separates Init-Script für GPIO oder Berechtigungen nötig. Der Container verwaltet alles selbst.

Basic Station startet automatisch mit Docker durch `restart: unless-stopped`. Docker selbst muss beim Boot starten — `dockerd` ist auf OpenWrt bereits als `S99dockerd` aktiviert.

Startreihenfolge beim Boot:
1. `S99dockerd` — Docker Daemon
2. Basic Station Container — automatisch durch Docker

## Starten und Stoppen

```bash
cd /opt/basicstation

# Starten
docker-compose up -d

# Logs ansehen
docker-compose logs -f

# Stoppen
docker-compose down
```

## Erfolgreich gestarteter Container — erwartete Log-Ausgabe

```
Protocol: LNS
LNS Server: wss://eu1.cloud.thethings.network:8887
Gateway EUI: 0016C001FF14049A

Linxdot: Power Enable GPIO23 HIGH
Linxdot: SX1302 Reset GPIO15
Linxdot: SX1261 Reset GPIO17

chip version is 0x10 (v1.0)
Concentrator started (2s350ms)
Connected to MUXS.
```

## In der TTN Console prüfen

**TTN Console → Gateways → eigenes Gateway → Live Data** öffnen. Innerhalb einer Minute sollte das Gateway als verbunden angezeigt werden. Sobald ein LoRaWAN-Gerät in Reichweite ist, erscheinen Uplink-Frames im Live Data Tab.

## Troubleshooting

### chip version is 0x00
SX1302 antwortet nicht — Power Enable nicht gesetzt. Prüfen:
```bash
gpioinfo gpiochip0 | grep -E "15|17|23"
# Pins müssen input/unused sein, nicht durch anderen Prozess belegt
```

### Unauthorized beim Verbinden zu TTN
- Gateway ID und EUI in TTN Console prüfen
- TC_KEY korrekt? Muss mit `NNSXS.` beginnen
- `Require authenticated connection` in TTN Console aktiviert?

### Hoher Clock Drift (>100ppm)
`CLKSRC=1` in docker-compose.yml setzen. Reduziert den Drift auf dem Linxdot von ~1100ppm auf typisch ±5–15ppm.

### `[SYN:WARN] Repeated excessive clock drifts` in den Logs
Das ist auf dem Linxdot ohne GPS **normal**. Ohne PPS-Signal oszillieren SX1302-Quarz und RK3328-Systemtakt langsam gegeneinander. Basic Station verwendet eine adaptive Schwelle (~12–20 ppm) und loggt eine Warnung, wenn diese kurz überschritten wird. Der Gateway läuft dabei normal weiter — der Sync-Algorithmus kalibriert sich automatisch nach. Gelegentliche Spitzen bis ±30–50 ppm in den q90-Statistiken sind zu erwarten und harmlos.

### Permission denied auf /dev/gpiochip0 oder /dev/spidev0.0
Der Container läuft als root mit `privileged: true` — das sollte normalerweise nicht auftreten. Falls doch, Berechtigungen manuell setzen:
```bash
chmod 666 /dev/gpiochip0
chmod 666 /dev/spidev0.0
```
Diese Änderungen sind nach einem Reboot nicht mehr vorhanden. Für eine dauerhafte Lösung die beiden `chmod`-Zeilen in ein Boot-Init-Script eintragen (z.B. `/etc/init.d/leds` oder ein eigenes Script).

### Gateway EUI falsch (MAC-basiert statt Chip-EUI)
Ohne `GATEWAY_EUI` berechnet das Image eine EUI-64 aus der eth0-MAC-Adresse (z.B. `0C8629FFFEE02E9C`) statt die SX1302-Chip-EUI zu verwenden. Das Gateway verbindet sich mit TTN, aber unter der falschen EUI — es stimmt nicht mit dem registrierten Gateway überein.

`GATEWAY_EUI` explizit in docker-compose.yml setzen:
```yaml
- GATEWAY_EUI=0016C001FF14049A  # eigene SX1302 Chip-EUI eintragen
```

`GATEWAY_EUI_SOURCE=chip` wäre eine Alternative, hat auf dem Linxdot aber nicht zuverlässig funktioniert. Hardcoded-Wert verwenden.

## Architektur

```
SX1302 Hardware (SPI)
  ↓
xoseperez/basicstation Container
  ├── start_custom.sh (gepatchter Start)
  │     └── reset.sh (Power EN + SX1302 Reset + SX1261 Reset)
  └── Basic Station v2.0.6
        └── WebSocket TLS (wss://)
              ↓
        TTN eu1.cloud.thethings.network:8887
```
