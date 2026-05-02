# Linxdot Miner — Hardware Referenz

## Gehäuse öffnen

**Werkzeug:** Kreuzschraubendreher, Gitarren-Plektrum (oder ähnliches Hebelwerkzeug), Klebeband (optional, schützt die Oberfläche).

1. **6 Kreuzschrauben** auf der Unterseite des Geräts entfernen
2. Gerät auf den Kopf stellen — der Deckel liegt nun oben
3. An der **Antennen-/Anschlussseite** (kurze Kante mit SMA- und RJ45-Aussparungen) mit dem Hebeln beginnen — der Spalt ist dort etwas leichter zugänglich
4. Spitze des Plektrums optional mit Klebeband umwickeln, um Kratzer zu vermeiden
5. Plektrum entlang jeder langen Seite schieben, um die **3 Kunststoffclips** zu lösen (je einer pro Seite, gleichmäßig verteilt)
6. **Achtung: Vor dem vollständigen Abheben des Deckels** — ein Flachbandkabel verbindet das LED-Board im Deckel mit dem Mainboard. Deckel nur wenige Zentimeter anheben, dann zuerst das Kabel lösen.

> **Optionen für das Kabel:**
> - Flachbandkabel auf der **Deckelseite** abstecken (einfachste Methode)
> - Oder das kleine LED-PCB vollständig aus dem Deckel ausclipsen — praktisch, wenn die LEDs bei geöffnetem Gehäuse sichtbar bleiben sollen

Die Clips haken nach innen — das Plektrum entlang der Naht schieben drückt sie nach innen und löst sie. Nicht mit Kraft nach oben hebeln, bevor alle Clips frei sind.

| | |
|---|---|
| ![Seitenclips entlang der Gehäusekante](img/case_hook1.jpg) | ![Clip-Mechanismus von der Unterkante](img/case_hook2.jpg) |

---

## Board Revisionen

Es gibt mindestens zwei Hardware-Revisionen des Linxdot Miners. Diese Dokumentation bezieht sich auf **Version 2** — wenn das geöffnete Gerät wie auf dem Foto unten aussieht, treffen die Anleitungen zu.

![Mainboard mit PCIe-Concentrator-Modul](img/mainboard.jpg)

Das PCIe-Concentrator-Modul ist am Aufkleber eindeutig erkennbar: **„SX1302 Inside — Model: M-GW1302S — HF: 868MHz"**. Der große Kühlkörper sitzt obendrauf.

| | Version 1 | Version 2 (diese Doku) |
|---|---|---|
| Concentrator | Integriert auf Mainboard | PCIe Karte (M-GW1302S) |
| LoRa LEDs Deckel | Vermutlich verdrahtet | Nicht verdrahtet |
| GNSS | Möglicherweise bestückt | Unbestückt |

---

## GPIO Referenz

Rockchip RK3328 — 5 GPIO Banks, je 32 Pins.

**Formel:** `Absolut = Bank × 32 + Offset` (Bank A=0, B=1, C=2, D=3)

| Funktion | GPIO absolut | gpiochip | Offset | Zugriff |
|---|---|---|---|---|
| SX1302 Reset | 15 | gpiochip0 | 15 | sysfs / libgpiod |
| SX1261 Reset | 17 | gpiochip0 | 17 | libgpiod (Basic Station) |
| Power Enable | 23 | gpiochip0 | 23 | sysfs |
| WORKING_LED1 | 18 | gpiochip0 | 18 | `/sys/class/leds/work-led1` |
| WORKING_LED2 | 19 | gpiochip0 | 19 | `/sys/class/leds/work-led2` |
| vcc3v3-hd8020 | 105 | gpiochip3 | 9 | Kernel (belegt) |
| PHY Reset | 114 | gpiochip3 | 18 | Kernel (belegt) |
| USB 5V Host | 149 | gpiochip4 | 21 | Kernel (belegt) |

> **Achtung:** GPIO74 (gpiochip2 offset 10) ist WiFi Enable — nicht anfassen!

---

## Status LEDs

### LED Board (im Deckel)

```
POWER_LED  WORKING_LED1  WORKING_LED2  PHY_LED0  PHY_LED1  PHY_LED2  LORA_TX  LORA_CONFIG  LORA_RX
```

| LED | Steuerung | Software-Zugriff |
|---|---|---|
| POWER_LED | Hardwired 3.3V | keine |
| WORKING_LED1 | GPIO18 | `/sys/class/leds/work-led1` |
| WORKING_LED2 | GPIO19 | `/sys/class/leds/work-led2` |
| PHY_LED0/1/2 | Ethernet PHY Chip direkt | keine (automatisch bei LAN Link/Activity) |
| LORA_TX_ON_LED | SX1302 Hardware direkt | keine |
| LORA_CONFIG_LED | SX1302 Hardware direkt | keine |
| LORA_RX_ON_LED | SX1302 Hardware direkt | keine |

Die LoRa Status LEDs werden direkt vom SX1302 Chip gesteuert — nicht vom Rockchip. Laut Linxdot Discord FAQ: *"Diese LED wird nicht von unserer Software gesteuert. Wenn die 8. LED blinkt/fest leuchtet, bedeutet dies, dass Ihr LoRa-Konzentrator Konfigurationen durchführt."*

Bei der PCIe Version (Version 2) sind die LoRa LED Leitungen im Flachbandkabel nicht zum SX1302 durchverbunden — die LEDs leuchten nie (Vermutung, jedenfalls sind im device tree keine passenden GPIOs vorhanden und sie leuchten auch nicht zusammen mit den RX/TX LEDs auf dem SX1302 Concentrator).

### Nutzbare LEDs für Gateway-Status

```
work-led1 → heartbeat (System läuft)
work-led2 → wlan0 link/activity (WiFi verbunden und aktiv)
```

> **Hinweis:** Der OpenWrt UCI `led` Init-Script setzt `link`, `tx`, `rx` beim netdev Trigger nicht korrekt — daher eigenes Init-Script nötig.

### LED Init-Script

```bash
vi /etc/init.d/leds
```

```sh
#!/bin/sh /etc/rc.common

START=97
STOP=10

start() {
    echo "LEDs: Configuring"

    # work-led1 → heartbeat (System läuft)
    echo heartbeat > /sys/class/leds/work-led1/trigger

    # work-led2 → WiFi link/activity
    echo netdev > /sys/class/leds/work-led2/trigger
    echo wlan0  > /sys/class/leds/work-led2/device_name
    echo 1      > /sys/class/leds/work-led2/link
    echo 1      > /sys/class/leds/work-led2/tx
    echo 1      > /sys/class/leds/work-led2/rx

    echo "LEDs: Done"
}

stop() {
    echo none > /sys/class/leds/work-led1/trigger
    echo none > /sys/class/leds/work-led2/trigger
}
```

```bash
chmod +x /etc/init.d/leds
/etc/init.d/leds enable
/etc/init.d/leds start
```

Startreihenfolge: `S97leds` startet nach `S96led` (OpenWrt Standard LED Init) und überschreibt dessen Einstellungen.

### Blaue LEDs am Concentrator Modul

Direkt am SX1302 PCIe Modul sitzen zwei blaue LEDs die hardwareseitig vom Concentrator gesteuert werden — nicht per Software ansteuerbar. Sie leuchten wenn der SX1302 aktiv ist.

---

## GNSS / GPS

### Bestückung

Das Board hat einen **GNSS Bereich** auf dem Mainboard, abgedeckt durch ein EMV-Abschirmblech.

![Nicht bestückter GNSS-Anschluss und EMV-Abschirmblech](img/unpopulated_gnss_connector_and_shield.jpg)

- **SMA GNSS Connector:** 5-Pin Stecker — Footprint vorhanden, **nicht bestückt** (keine Pins eingelötet)
- **Antennenanpassnetzwerk:** Winziges BGA Bauteil — **nicht bestückt**
- **Unter dem EMV-Abschirmblech GNSS Modul:** HD8020 oder ähnlich — bei PCIe Version vermutlich **nicht bestückt**

Der Kernel hat den GNSS VCC Enable Pin (`gnss-vcc-en-h`) auf GPIO105 definiert und `vcc3v3-hd8020` ist als Label im Device Tree vorhanden — was eindeutig zeigt dass die industrielle Version des Linxdot mit einem HD8020 GNSS Modul bestückt ist. Das PCB wurde von Anfang an für GNSS designed.

### PPS Leitungen vermutlich bereits durchverbunden

Da Linxdot das Board professionell für eine industrielle GNSS-Version designed hat, sind die PPS Leitungen mit hoher Wahrscheinlichkeit bereits auf dem PCB durchverbunden:

```
HD8020 GNSS Modul Footprint
  ├── UART TX/RX → Rockchip UART (NMEA Daten)
  ├── VCC       → vcc3v3-hd8020 (GPIO105, bereits im Kernel)
  ├── PPS       → Rockchip GPIO (Kernel PPS Treiber)
  └── PPS       → SX1302 PPS Eingang (direkte Hardverdrahtung)
```

Das würde bedeuten: **Modul einlöten, Antenne anschließen, fertig** — kein Fädeldraht nötig.

### GNSS Modul nachrüsten (experimentell)

Der Footprint des GNSS moduls wäre erst nach dem Entfernen des Abschirmblechs erkennbar. Der 5-Pin-SMA-Footprint und das (unbestückte) Anpassnetzwerk sind gut erkennbar:

![Nicht bestückter GNSS-Anschluss und EMV-Abschirmblech](img/unpopulated_gnss_connector_and_shield.jpg)

**Vorgehen:**
1. Abschirmblech per Heißluft-Reworkstation abheben
2. Footprint fotografieren und mit bekannten GNSS Modulen vergleichen (HD8020, u-blox M8/M10, Quectel L76)
3. Passendes Modul einlöten
4. Antennenanpassnetzwerk auflöten (BGA — Reflow-Ofen oder Heißluft nötig)
5. Antenne anschließen
6. NMEA auf dem entsprechenden UART prüfen
7. PPS im Kernel aktivieren

**Wenn PPS funktioniert:**
- Clock Drift vollständig eliminiert
- TTN Beaconing aktivierbar
- Präzise Frame-Timestamps für TDOA Geolokalisierung

> **Hinweis:** BGA Löten erfordert Erfahrung und entsprechendes Equipment. Auf eigenes Risiko.

### Clock Drift ohne GPS

Ohne GPS mit `CLKSRC=1` bereits sehr gute Werte erreichbar:

| Einstellung | Clock Drift |
|---|---|
| `CLKSRC=0` (default) | ~1100 ppm — inakzeptabel |
| `CLKSRC=1` | typisch ±5–15 ppm (oszillierend), gelegentliche Spitzen bis ±30–50 ppm |

`CLKSRC=1` in der Basic Station Konfiguration setzen — siehe [linxdot-basicstation.de.md](linxdot-basicstation.de.md).

Der Drift mit `CLKSRC=1` ist kein fixer Wert — er oszilliert langsam um null, da der SX1302-Quarz und der RK3328-Systemtakt gegeneinander driften. Die `[SYN:WARN] Repeated excessive clock drifts`-Meldungen von Basic Station erscheinen gelegentlich, wenn der Drift die adaptive Schwelle (~12–20 ppm) kurz überschreitet. Das ist **normales Verhalten** und beeinträchtigt den Gateway-Betrieb nicht. Das System kalibriert sich automatisch nach.

### USB GPS

Ein USB GPS Modul ist einfach anzuschließen und liefert Standort und Zeit — aber **kein PPS** da USB-Latenz zu variabel ist.

```bash
# USB GPS anschließen, dann:
ls /dev/ttyUSB*   # GPS Device
cat /dev/ttyUSB0  # NMEA Ausgabe prüfen
```

Nützlich nur für automatischen Standort in TTN Console — kein Mehrwert für Zeitgenauigkeit.

---

## Netzwerk

| Interface | Konfiguration | DHCP Client |
|---|---|---|
| eth0 | Bridge Member (br-lan) | automatisch bei Link |
| wlan0 | Client (wwan) | läuft permanent |
| docker0 | Docker Bridge | keine |

Beide Interfaces sind gleichzeitig nutzbar — kein weiterer Konfigurationsaufwand nötig. Der DHCP Client für Ethernet startet automatisch sobald ein Kabel mit Link eingesteckt wird.

```bash
# Aktive DHCP Clients prüfen
ps | grep udhcpc

# IP Adressen anzeigen
ip addr show eth0
ip addr show wlan0
```

---

## I2C Devices

| Bus | Adresse | Gerät |
|---|---|---|
| i2c-0 | 0x12 | Thermal Sensor |
| i2c-0 | 0x20 | PMIC (RK808) |
| i2c-5 | 0x60 | ECC608 Crypto Chip (Helium Key) |

---

## Serielle Schnittstelle

- **Baudrate:** 1.500.000 (1,5 Mbit)
- **Format:** 8N1
- **Connector:** 3,5-mm-TRS-Klinkenbuchse auf dem Mainboard (zugänglich nach dem Öffnen des Gehäuses)
- **User:** root (kein Passwort ab Werk)
- **Device:** `/dev/ttyS0` (vom Kernel belegt — nicht für GNSS nutzbar)

### Verkabelung

Die Buchse ist auf dem PCB-Siebdruck mit **UART** beschriftet und zugänglich nach dem Öffnen des Gehäuses.

![UART-Buchse auf dem PCB](img/uart_connector.jpg)

> **Warnung:** Nur einen **3,3-V**-USB-Serieladapter verwenden — 5 V beschädigt den RK3328. Viele CH340/CH341-Adapter haben einen 3,3-V/5-V-Jumper — sicherstellen, dass er auf 3,3 V steht.

```
  3,5-mm-TRS-Stecker (Seitenansicht):

  ┌──────┬──────┬──────────────────────┐
  │ TIP  │ RING │       SLEEVE         │──► in PCB-Buchse stecken
  └──┬───┴──┬───┴──────────┬───────────┘
     │      │              │
    TX      RX            GND   ← Linxdot-Signale
     │      │              │
   RXD     TXD            GND   ← USB-Serieladapter
                                  ⚠ nur 3,3-V-Pegel — kein 5 V!
```

| Buchsenkontakt | Linxdot-Signal | USB-Adapter-Pin |
|---|---|---|
| Tip | TX (Ausgang) | RXD |
| Ring | RX (Eingang) | TXD |
| Sleeve | GND | GND |

![Adapter mit 3,5-mm-Stecker verkabelt](img/uart_jack_adapter.jpg)

---

## SPI

| Device | Funktion |
|---|---|
| `/dev/spidev0.0` | SX1302 Concentrator |
| `/dev/spidev0.1` | unbekannt / ungenutzt |
