# Linxdot Miner als TTN Gateway — ChirpStack Concentratord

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
| SX1261 Reset | 17 | GPIO0_RK_PC1 — vom concentratord Container übernommen |

## Architektur Übersicht

Der concentratord Stack nutzt eine modulare Architektur — der Concentratord liest die Hardware und publiziert Frames über ZeroMQ. Verschiedene Forwarder können gleichzeitig auf dem ZMQ-Socket lauschen und Frames an verschiedene Network Server weiterleiten.

```
SX1302 Hardware (SPI)
  ↓
concentratord (ZMQ ipc:///tmp/concentratord_*)
  ├── udp-forwarder  → TTN UDP Port 1700       (veraltet, kein Auth)
  └── gateway-bridge → TTN MQTT Port 1882  (API Key)
```

> **Warnung:** Die LoRaWAN-Antenne immer angeschlossen lassen, wenn das Gerät eingeschaltet ist. Senden ohne Antenne kann den SX1302 Concentrator beschädigen.

## Voraussetzungen

- Docker und docker-compose installiert
- Linxdot Originalcontainer und Init-Scripts deaktiviert
- `/dev/spidev0.0` und `/dev/gpiochip0` vorhanden
- `lora_init` deaktiviert (concentratord übernimmt GPIO17, sysfs-Konflikte vermeiden)
- Internetverbindung vorhanden — Docker lädt die Images beim ersten Start von Docker Hub herunter

## GPIO Besonderheit auf dem Linxdot

Der concentratord Image (`xoseperez/chirpstack-concentratord:4`) übernimmt GPIO17 (SX1261 Reset) selbst über libgpiod. GPIO15 (SX1302 Reset) und GPIO23 (Power Enable) werden über das lora_init Script via sysfs gesetzt.

Da sysfs und libgpiod nicht gleichzeitig auf denselben Pin zugreifen können, muss GPIO17 beim Boot **frei** bleiben:

```bash
# lora_init Script — GPIO17 absichtlich nicht exportieren
# Nur GPIO15 (SX1302 Reset) und GPIO23 (Power Enable) setzen
```

Das sysfs-basierte lora_init Script ist nötig weil der Container als `nobody` startet und libgpiod ohne root keinen Zugriff auf gpiochip0 hat — außer wenn der Container mit `user: "0:0"` als root läuft.

## lora_init Script

Da concentratord GPIO23 (Power Enable) nicht selbst setzen kann (sysfs hält den Pin), wird lora_init für Power Enable und SX1302 Reset benötigt. GPIO17 bleibt frei für den Container.

```bash
vi /etc/init.d/lora_init
```

```sh
#!/bin/sh /etc/rc.common

START=99
STOP=10

SX1302_RESET_PIN=15
SX1261_POWER_EN_PIN=23
# GPIO17 (SX1261 Reset) absichtlich NICHT hier — wird vom concentratord Container übernommen

GPIO_BASE="/sys/class/gpio"

gpio_export() {
    if [ ! -d "${GPIO_BASE}/gpio$1" ]; then
        echo $1 > ${GPIO_BASE}/export
    fi
    echo out > ${GPIO_BASE}/gpio$1/direction
}

gpio_unexport() {
    if [ -d "${GPIO_BASE}/gpio$1" ]; then
        echo $1 > ${GPIO_BASE}/unexport
    fi
}

gpio_set() {
    echo $2 > ${GPIO_BASE}/gpio$1/value
}

gpio_get() {
    cat ${GPIO_BASE}/gpio$1/value
}

start() {
    echo "LoRa: Initializing GPIOs"

    # Berechtigungen für Docker Container
    chmod 666 /dev/gpiochip0
    chmod 666 /dev/spidev0.0

    gpio_export $SX1261_POWER_EN_PIN
    gpio_export $SX1302_RESET_PIN

    gpio_set $SX1261_POWER_EN_PIN 0
    gpio_set $SX1302_RESET_PIN    0
    sleep 1

    # Power Enable HIGH (bleibt durch sysfs gehalten)
    gpio_set $SX1261_POWER_EN_PIN 1
    sleep 1

    # SX1302 Reset Puls
    gpio_set $SX1302_RESET_PIN 1
    sleep 1
    gpio_set $SX1302_RESET_PIN 0
    sleep 1

    echo "LoRa: Init complete"
    echo "  Power EN (GPIO${SX1261_POWER_EN_PIN}) = $(gpio_get $SX1261_POWER_EN_PIN)"
    echo "  SX1302   (GPIO${SX1302_RESET_PIN})    = $(gpio_get $SX1302_RESET_PIN)"
}

stop() {
    gpio_set $SX1302_RESET_PIN 1
    sleep 1
    gpio_set $SX1261_POWER_EN_PIN 0
    gpio_unexport $SX1261_POWER_EN_PIN
    gpio_unexport $SX1302_RESET_PIN
    echo "LoRa: Powered down"
}

restart() {
    stop
    sleep 1
    start
}
```

```bash
chmod +x /etc/init.d/lora_init
/etc/init.d/lora_init enable
/etc/init.d/lora_init start   # sofort ausführen ohne Neustart
```

> **Hinweis:** OpenWrt unterstützt maximal START=99. `lora_init` und `dockerd` haben beide START=99 — alphabetisch startet `dockerd` vor `lora_init`, was korrekt ist.

> **Bekannte Einschränkung — Reset beim Container-Neustart:**
> `lora_init` läuft nur einmal beim Systemstart. Wenn der concentratord-Container neu gestartet wird (z.B. `docker-compose restart`, Absturz-Recovery oder manuelles Stop/Start), wird die GPIO23 Power Enable und GPIO15 SX1302 Reset-Sequenz **nicht wiederholt**. Der SX1302 antwortet nach einem Container-Neustart ohne vollständigen System-Reboot möglicherweise nicht korrekt.
>
> Basic Station hat dieses Problem nicht — das gepatchte `start_custom.sh` führt die vollständige GPIO-Sequenz bei jedem Container-Start durch.
>
> Ein sauberer Fix würde GPIO23 und GPIO15 ebenfalls in den Container verlagern (wie Basic Station es macht) und die Abhängigkeit von `lora_init` für den Reset eliminieren. Das ist noch nicht implementiert und muss weiter untersucht werden.

## Verzeichnisstruktur

```
/opt/concentratord/
├── docker-compose.yml
└── config/
    └── chirpstack-gateway-bridge.toml   # nur für MQTT Variante
```

```bash
mkdir -p /opt/concentratord/config
```

---

## Gateway EUI ermitteln

**Vor der Registrierung in der TTN Console durchführen.** Die EUI kommt direkt vom SX1302 Chip — jedes Board hat eine eigene. `0016C001FF14049A` in dieser Anleitung ist ein Beispiel; die eigene weicht ab.

concentratord liest die EUI automatisch aus der Hardware — kein `GATEWAY_EUI` in docker-compose nötig. Für die TTN-Console-Registrierung wird sie aber vorab benötigt.

EUI vom Chip auslesen (ohne den vollen Stack zu starten):

```bash
docker run --rm --privileged \
  --device /dev/spidev0.0 \
  --device /dev/gpiochip0 \
  -e MODEL=rak_2287 \
  xoseperez/chirpstack-concentratord:4 \
  gateway_eui
```

Oder aus dem concentratord-Log nach dem ersten Start:
```
Gateway ID retrieved, gateway_id: "0016c001ff14049a"
```

> **Hinweis:** `lora_init` vor dem Docker-Befehl ausführen, falls noch nicht geschehen — sonst ist Power Enable (GPIO23) LOW und der SX1302 antwortet nicht.

---

## Variante A — UDP Forwarder zu TTN

Die einfachste Variante. UDP ist das älteste Gateway-Protokoll — keine Authentifizierung, aber TTN unterstützt es noch.

> **Hinweis:** TTN hat UDP als veraltet markiert. Basic Station ist der empfohlene Weg. UDP funktioniert aber weiterhin.

### docker-compose.yml (UDP)

```yaml
version: "3"

services:
  concentratord:
    image: xoseperez/chirpstack-concentratord:4
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /tmp:/tmp
    devices:
      - /dev/spidev0.0:/dev/spidev0.0
      - /dev/gpiochip0:/dev/gpiochip0
    environment:
      - MODEL=rak_2287
      - REGION=eu868
      - INTERFACE=SPI
      - RESET_GPIO=17         # SX1261 Reset — concentratord übernimmt diesen Pin
      - POWER_EN_GPIO=0       # Power Enable durch lora_init gesetzt
      - USE_LIBGPIOD=1
      - GPIO_CHIP=gpiochip0
    user: "0:0"               # root nötig für gpiochip0 Zugriff

  udp-forwarder:
    image: xoseperez/chirpstack-udp-forwarder
    restart: unless-stopped
    network_mode: host
    user: "0:0"
    volumes:
      - /tmp:/tmp             # ZMQ Sockets teilen
    environment:
      - SERVER_HOST=eu1.cloud.thethings.network
      - SERVER_PORT=1700
      - SOCKET_NAME=concentratord
      - KEEPALIVE_INTERVAL=10
      - LOGGING_LEVEL=INFO
    depends_on:
      - concentratord
```

### Starten

```bash
cd /opt/concentratord
docker-compose up -d
docker-compose logs -f
```

### Erwartete Log-Ausgabe

```
concentratord: Gateway ID retrieved, gateway_id: "0016c001ff14049a"
concentratord: Starting ZeroMQ event socket
udp-forwarder: Received gateway ID from Concentratord, gateway_id: 0016c001ff14049a
udp-forwarder: Starting forwarder, server: eu1.cloud.thethings.network:1700
udp-forwarder: PULL_DATA acknowledged
udp-forwarder: Sending PUSH_DATA with rxpk to server
```

### In der TTN Console prüfen

**TTN Console → Gateways → eigenes Gateway → Live Data** öffnen. Das Gateway sollte als verbunden erscheinen. Uplink-Frames von LoRaWAN-Geräten in Reichweite erscheinen im Live Data Tab.

---

## Variante B — MQTT Forwarder zu TTN

> **Status: nicht bestätigt.** Die Gateway-Verbindung zu TTN via MQTT wurde erfolgreich aufgebaut, aber Packet-Events (Uplinks) kamen nicht an. Die Ursache wurde noch nicht identifiziert. Diese Variante ist zur Dokumentation und für zukünftige Untersuchungen festgehalten — **für ein funktionierendes Setup Variante A (UDP) verwenden.**

Authentifizierte MQTT Verbindung zu TTN. Erfordert einen API Key und nutzt gateway-bridge v4 im `semtech_udp` Modus als Zwischenschicht.

### Architektur

```
concentratord → ZMQ → udp-forwarder (lokal UDP:1700) → gateway-bridge v4 → MQTT → TTN:1882
```

> **Hintergrund:** gateway-bridge v4 unterstützt `concentratord` als Backend nicht mehr (nur noch `semtech_udp` und `basic_station`). gateway-bridge v3 unterstützt zwar `concentratord` als Backend, ist aber ZMQ-inkompatibel mit concentratord v4. Die Lösung: udp-forwarder als lokale Brücke zwischen concentratord ZMQ und gateway-bridge UDP.

> **TTN MQTT Port:** TTN Gateway MQTT läuft auf Port **1882** (unverschlüsselt), nicht 8883. Der Standard MQTT Port 8883 wird für Application MQTT genutzt, nicht für Gateway MQTT.

### API Key in TTN Console erstellen

1. Gateway → **API Keys** → **Add API Key**
2. Name: `gateway-bridge-mqtt`
3. Rights: **Link as Gateway to a Gateway Server** ✅
4. Key kopieren (beginnt mit `NNSXS.`)

### config/chirpstack-gateway-bridge.toml

```toml
[backend]
  type = "semtech_udp"

  [backend.semtech_udp]
    udp_bind = "0.0.0.0:1700"

[integration]
  marshaler = "protobuf"

  [integration.mqtt]
    event_topic_template   = "v3/linxdot-gw-01@ttn/up"
    state_topic_template   = "v3/linxdot-gw-01@ttn/state/{{ .StateType }}"
    command_topic_template = "v3/linxdot-gw-01@ttn/down"

    [integration.mqtt.auth]
      type = "generic"

      [integration.mqtt.auth.generic]
        servers       = ["tcp://eu1.cloud.thethings.network:1882"]
        username      = "linxdot-gw-01@ttn"
        password      = "NNSXS.xxxx..."   # API Key hier eintragen
        clean_session = true
```

> **Wichtig:** `event_topic_template` muss die **Gateway ID** (nicht die EUI) verwenden. Die Gateway ID ist der in TTN Console vergebene Name (z.B. `linxdot-gw-01`), nicht die Hardware EUI.

### docker-compose.yml (MQTT)

```yaml
version: "3"

services:
  concentratord:
    image: xoseperez/chirpstack-concentratord:4
    restart: unless-stopped
    privileged: true
    network_mode: host
    volumes:
      - /tmp:/tmp
    devices:
      - /dev/spidev0.0:/dev/spidev0.0
      - /dev/gpiochip0:/dev/gpiochip0
    environment:
      - MODEL=rak_2287
      - REGION=eu868
      - INTERFACE=SPI
      - RESET_GPIO=17
      - POWER_EN_GPIO=0
      - USE_LIBGPIOD=1
      - GPIO_CHIP=gpiochip0
    user: "0:0"

  udp-forwarder:
    image: xoseperez/chirpstack-udp-forwarder
    restart: unless-stopped
    network_mode: host
    user: "0:0"
    volumes:
      - /tmp:/tmp
    environment:
      - SERVER_HOST=127.0.0.1      # lokal zur gateway-bridge
      - SERVER_PORT=1700
      - SOCKET_NAME=concentratord
      - KEEPALIVE_INTERVAL=10
      - LOGGING_LEVEL=INFO
    depends_on:
      - concentratord

  gateway-bridge:
    image: chirpstack/chirpstack-gateway-bridge:4
    restart: unless-stopped
    network_mode: host
    volumes:
      - ./config/chirpstack-gateway-bridge.toml:/etc/chirpstack-gateway-bridge/chirpstack-gateway-bridge.toml
      - /tmp:/tmp
    depends_on:
      - udp-forwarder
```

### Erwartete Log-Ausgabe

```
gateway-bridge: integration/mqtt: connected to mqtt broker
gateway-bridge: integration/mqtt: subscribing to topic v3/linxdot-gw-01@ttn/down
gateway-bridge: integration/mqtt: publishing state ... conn
gateway-bridge: integration/mqtt: publishing event=up → v3/linxdot-gw-01@ttn/up
```

---

## Beide Forwarder parallel

Da concentratord auf ZMQ publiziert, können UDP-Forwarder und MQTT-Forwarder gleichzeitig laufen — jedes empfangene Frame wird an beide weitergeleitet:

```yaml
# Alle drei Services in einem docker-compose.yml
# udp-forwarder → TTN UDP (kein Auth, Fallback)
# gateway-bridge → TTN MQTT (authentifiziert)
```

---

## Forwarder Vergleich

| | UDP Forwarder | MQTT via gateway-bridge |
|---|---|---|
| Authentifizierung | keine | API Key |
| TTN Empfehlung | veraltet | akzeptiert |
| Komplexität | gering | mittel |
| Zuverlässigkeit | gut | gut |
| Protokoll | UDP 1700 | TCP MQTT 1882 |
| TTN Status-Anzeige | Connected | Connected (MQTT) |

---

## Warum nicht Basic Station?

Für TTN Community ist Basic Station der empfohlene Weg — TTN erwartet verwaltbare Gateways mit authentifizierten Verbindungen, und concentratord ist für feste/eigene ChirpStack-Installationen ausgelegt, nicht für TTNs Verwaltungsmodell.

Der concentratord Stack ist hier als funktionierender Proof of Concept (UDP bestätigt) und als Grundlage für zukünftigen Eigenbetrieb dokumentiert.

| Stack | Für TTN | Für eigenen NS |
|---|---|---|
| Basic Station | ✅ empfohlen | ❌ |
| concentratord + udp-forwarder | ✅ veraltet, bestätigt funktionierend | — |
| concentratord + gateway-bridge MQTT | ⚠️ verbindet, Events nicht bestätigt | — |
| concentratord + mqtt-forwarder | noch nicht dokumentiert | ✅ geplant |

---

## Troubleshooting

### lgw_start failed / chip version 0x00
SX1302 antwortet nicht. lora_init prüfen:
```bash
cat /sys/class/gpio/gpio23/value   # muss 1 sein (Power Enable)
cat /sys/class/gpio/gpio15/value   # muss 0 sein (Reset inaktiv)
ls /sys/class/gpio/ | grep gpio17  # darf NICHT da sein
```

### Permission denied auf /dev/gpiochip0
`user: "0:0"` ist bereits in docker-compose.yml gesetzt, aber concentratord wirft intern anscheinend die Rechte ab. Der dauerhafte Fix steckt bereits im `lora_init`-Script — es setzt `chmod 666 /dev/gpiochip0` und `chmod 666 /dev/spidev0.0` beim Boot, bevor der Container startet.

Tritt das Problem nach einem manuellen Container-Neustart ohne Reboot auf, lora_init manuell ausführen:
```bash
/etc/init.d/lora_init start
```

### udp-forwarder: could not read gateway_id
ZMQ Socket nicht erreichbar. `/tmp` Volume in beiden Containern prüfen:
```yaml
volumes:
  - /tmp:/tmp
```

Und Socket-Berechtigungen:
```bash
ls -la /tmp/concentratord*
# muss root:root sein, Container läuft als root → kein Problem
```

### gateway-bridge: unknown backend type: concentratord
gateway-bridge v4 unterstützt `concentratord` als Backend nicht mehr. Lösung: `semtech_udp` als Backend + udp-forwarder als lokale Brücke verwenden.

### MQTT: Connection Refused: not authorised
- Username muss **Gateway ID** sein, nicht EUI: `linxdot-gw-01@ttn`
- Port muss **1882** sein, nicht 8883
- API Key muss Recht **Link as Gateway to a Gateway Server** haben

### Frames empfangen aber nicht in TTN Live Data
MQTT Topic-Format prüfen — gateway-bridge muss die **Gateway ID** im Topic verwenden, nicht die EUI:
```toml
event_topic_template = "v3/linxdot-gw-01@ttn/up"  # Gateway ID
# NICHT:
event_topic_template = "v3/0016c001ff14049a@ttn/up"  # EUI funktioniert nicht
```

