# Linxdot Miner — Deheliumize & OpenWrt Grundkonfiguration

## Übersicht

Der Linxdot Miner läuft ab Werk mit OpenWrt und einem Helium Mining Stack. Dieser Guide beschreibt wie man den Helium Stack deaktiviert und das Gerät als standard OpenWrt System betreibt — als Vorbereitung für den Einsatz als LoRaWAN Gateway.

## Serieller Zugang

Der Linxdot stellt eine serielle Konsole über eine **3,5-mm-TRS-Klinkenbuchse** auf dem Mainboard bereit — auf dem PCB-Siebdruck mit **UART** beschriftet. Zugänglich nach dem Öffnen des Gehäuses — Anleitung zum Öffnen: [linxdot-hardware.de.md § Gehäuse öffnen](linxdot-hardware.de.md#gehäuse-öffnen) (6 Schrauben + 3 Kunststoffclips). USB-Serielladapter vor dem Einschalten anschließen.

![UART-Buchse auf dem PCB](img/uart_connector.jpg)

> **Warnung:** Nur einen **3,3-V**-USB-Serielladapter verwenden. 5 V beschädigt den RK3328. Viele CH340/CH341-Adapter haben einen 3,3-V/5-V-Jumper — auf 3,3 V prüfen.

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

![Adapter mit 3,5-mm-Stecker verkabelt](img/uart_jack_adapter.jpg)

- **Baudrate:** 1.500.000 (1,5 Mbit)
- **Format:** 8N1
- **User:** root (kein Passwort)

Vollständige GPIO- und Anschlussreferenz: [linxdot-hardware.de.md](linxdot-hardware.de.md)

---

## Schritt 1 — Helium Docker Container deaktivieren

```bash
# Laufende Container anzeigen
docker ps

# Alle Container stoppen
docker stop $(docker ps -a -q)

# Autostart deaktivieren (Container nicht löschen — Platz ist ausreichend)
docker update --restart=no $(docker ps -a -q)

# Verifizieren
docker ps
# Erwartete Ausgabe: leer
```

---

## Schritt 2 — Linxdot Services deaktivieren

```bash
# Linxdot Manager (Hauptverwaltungsservice)
/etc/init.d/linxdot-mgr.procd stop
/etc/init.d/linxdot-mgr.procd disable

# Gateway Init
/etc/init.d/linxdot_gateway_init stop
/etc/init.d/linxdot_gateway_init disable

# Custom WiFi Management (für Standard OpenWrt WiFi deaktivieren)
/etc/init.d/linxdot_wifi stop
/etc/init.d/linxdot_wifi disable

# Phone-Home und Setup Services
/etc/init.d/linxdot_check disable
/etc/init.d/linxdot_setup disable
/etc/init.d/device-observatory disable

# Port 80 Management
/etc/init.d/linxdot_odd stop
/etc/init.d/linxdot_odd disable

# Logging Services
/etc/init.d/linxdot_log_set stop
/etc/init.d/linxdot_log_set disable

# Watchdog Reboot Service
/etc/init.d/watchcat stop
/etc/init.d/watchcat disable

# Optional: Watchdog Konfiguration leeren
uci set watchcat.@watchcat[0].disabled='1'
uci commit watchcat
```

---

## Schritt 3 — Root Passwort setzen

```bash
passwd
```

---

## Schritt 4 — WiFi einrichten

### Broadcom Firmware Symlink erstellen

Der Linxdot Broadcom WiFi Treiber erwartet einen gerätespezifischen Firmware-Namen der nicht im Standard OpenWrt vorhanden ist:

```bash
cd /lib/firmware/brcm/
ln -s brcmfmac43430-sdio.bin brcmfmac43430-sdio.linxdot,r01.bin

# Verifizieren
ls -la /lib/firmware/brcm/
# lrwxrwxrwx brcmfmac43430-sdio.linxdot,r01.bin -> brcmfmac43430-sdio.bin
```

### WiFi Client (Station Mode) konfigurieren

```bash
# Regulativer Bereich setzen (Deutschland)
uci set wireless.radio0.country='DE'

# Radio aktivieren
uci set wireless.radio0.disabled='0'

# WiFi Interface als Client definieren
uci set wireless.sta=wifi-iface
uci set wireless.sta.device='radio0'
uci set wireless.sta.mode='sta'
uci set wireless.sta.network='wwan'
uci set wireless.sta.ssid='SSID'           # SSID anpassen
uci set wireless.sta.encryption='psk2'
uci set wireless.sta.key='PASSWORD'        # Passwort anpassen

# Logisches Netzwerk 'wwan' anlegen
uci set network.wwan=interface
uci set network.wwan.proto='dhcp'

# Änderungen speichern
uci commit wireless
uci commit network

# Netzwerk neu starten
/etc/init.d/network restart wifi reload
```

> **Hinweis:** Falls das Interface bereits existiert, statt `wireless.sta` den Befehl `wireless.@wifi-iface[0]` verwenden.

---

## Schritt 5 — Hostname setzen

```bash
uci set system.@system[0].hostname='MyLinxdot'   # Name anpassen
uci commit system
/etc/init.d/system reload
```

---

## Ergebnis

Nach diesen Schritten ist der Linxdot ein standard OpenWrt System ohne Helium Abhängigkeiten:

- Helium Container läuft nicht mehr, bleibt aber auf der eMMC
- Alle Linxdot-spezifischen Services deaktiviert
- WiFi Client funktioniert mit Standard OpenWrt
- Root Passwort gesetzt
- Hostname konfiguriert

Das Gerät ist jetzt bereit für die Installation des LoRaWAN Gateway Stacks — entweder Basic Station oder concentratord.

---

## Nächste Schritte

- [Basic Station Stack](linxdot-basicstation.md) — empfohlen für TTN Community
- [concentratord Stack](linxdot-concentratord.md) — empfohlen für eigene Infrastruktur
