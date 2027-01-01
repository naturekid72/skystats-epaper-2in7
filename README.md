# SkyStats ADS-B e-Paper Dashboard (Waveshare 2.7")

Autonomes ADS-B Status- und Telemetrie-Display für den **Raspberry Pi Zero 2 W** mit **Waveshare 2.7" e-Paper HAT** (264x176 Pixel).

## Features
- **Seite 0:** Startseite (Uhrzeit, Datum, Gesamtzahlen & Status)
- **Seite 1:** Intercept ADS-B Ticker (Callsign, FL, Speed, Track, V-Rate & Höhenbalken bis FL450)
- **Seite 2:** FR24 Feeder Dashboard (Kompakte Stationswerte, Msg/s, Nearest Flight mit Distanz & Himmelsrichtung)
- **Seite 3:** Nächste Überflüge (SkyStats API `/api/stats/above`)
- **Seite 4:** Special & Militär-Watch (SkyStats API `/api/stats/interesting/military`)
- **Seite 5:** Tages- und Allzeitstatistiken
- **Seite 6:** System & Vitalwerte (CPU-Temp, RAM, WLAN-Pegel, SDR-Drops)
- **Seite 7:** Mini-PPI-Radar (Echte Koordinatenprojektion, umschaltbar: 25 km / 10 km / 5 km)

## Tastensteuerung (Waveshare Onboard Buttons)
- **Key 1 (GPIO 5):** Nächste Seite
- **Key 2 (GPIO 6):** Vorherige Seite
- **Key 3 (GPIO 13):** Radar-Zoom (auf Seite 7: 25 -> 10 -> 5 km) / Sofortiger Refresh
- **Key 4 (GPIO 19):** Display ausschalten (Standby / Deep Sleep)

## Auto-Refresh
Jede aktive Seite aktualisiert sich alle 60 Sekunden eigenständig im Hintergrund, ohne auf die Startseite zurückzuspringen.

## Installation

Voraussetzungen: Raspberry Pi OS mit aktiviertem SPI, ein Empfänger mit readsb/tar1090 und [SkyStats](https://github.com/tomcarman/skystats) im Netzwerk. Der Python-Treiber `waveshare_epd` von Waveshare muss installiert sein.

```bash
sudo apt install python3-pil python3-requests python3-rpi.gpio fonts-dejavu-core
git clone https://github.com/naturekid72/skystats-epaper-2in7.git
cd skystats-epaper-2in7
cp config.example.json config.json
nano config.json
```

In `config.json` die eigenen Koordinaten und die Adressen von readsb und SkyStats eintragen. Die Datei ist per `.gitignore` ausgeschlossen, damit der Standort nicht im Repository landet.

Für den Autostart in `skystats-display.service` Benutzer und Pfade anpassen, dann:

```bash
sudo cp skystats-display.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now skystats-display
```

## Lizenz
MIT, siehe [LICENSE](LICENSE)
