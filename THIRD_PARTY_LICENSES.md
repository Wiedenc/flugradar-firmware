# Lizenzen der enthaltenen Software und Daten

Gilt für alle Dateien `firmware-<Nummer>.bin` in diesem Projekt und für die Anleitung `index.html`. Die vollständigen Lizenztexte liegen im Ordner [LICENSES](LICENSES).

## Hinweis zur LGPL

**Diese Firmware verwendet den Arduino-Kern für ESP32 (Arduino-ESP32 2.0.17). Er und seine Verwendung stehen unter der GNU Lesser General Public License, Version 2.1:** [LICENSES/LGPL-2.1.txt](LICENSES/LGPL-2.1.txt).

- Der Arduino-Kern wurde unverändert übernommen, Version 2.0.17 mit späteren Korrekturen aus dem Zweig `release/v2.x`. Genau dieser Quellcode: <https://github.com/espressif/arduino-esp32/tree/1f038677eb2eaf5e9ca6b6074486803c15468bed>
- Die Firmware darf für den eigenen Gebrauch verändert werden. Zur Fehlersuche bei solchen Änderungen ist auch Reverse Engineering (Zurückentwickeln) erlaubt.
- Copyright der LGPL-Teile: Hernando Barragan, David A. Mellis, Nicholas Zambetti, Adrian McEwen, Paul Stoffregen, Ivan Grokhotkov, Hristo Gochkov, Markus Sattler, Evandro Luis Copercini, Espressif Systems und weitere.

### Schriftliches Angebot nach Abschnitt 6c der LGPL 2.1

Wer eine Firmware aus diesem Projekt erhalten hat, bekommt auf Anfrage alles, was nötig ist, um sie mit einem geänderten Arduino-Kern neu zu bauen:

- den vollständigen Quellcode des verwendeten Arduino-Kerns
- den übrigen Teil der Firmware als Objektcode oder Quellcode
- die Bauanleitung dazu

Das Angebot gilt für jede Version drei Jahre ab ihrer Veröffentlichung, für alle bis zum 30.12.2026 veröffentlichten Versionen bis zum 30.12.2029. Berechnet werden höchstens die Kosten der Weitergabe.

Anfragen bitte als [Issue in diesem Projekt](https://github.com/Wiedenc/flugradar-firmware/issues), mit der Nummer der Version.

## Software in der Firmware

| Bestandteil | Copyright | Lizenz |
|---|---|---|
| [Arduino-ESP32](https://github.com/espressif/arduino-esp32) 2.0.17 | siehe oben | [LGPL 2.1](LICENSES/LGPL-2.1.txt), einzelne Dateien [Apache 2.0](LICENSES/Apache-2.0.txt) |
| ESPmDNS (Teil von Arduino-ESP32) | Tony DiCola, Ivan Grokhotkov, Hristo Gochkov, Lars Englund | [MIT](LICENSES/ESPmDNS.txt) |
| [ESP-IDF](https://github.com/espressif/esp-idf) 4.4.7 mit WLAN-Bibliotheken | 2015-2022 Espressif Systems | [Apache 2.0](LICENSES/Apache-2.0.txt) |
| [Mbed TLS](https://github.com/Mbed-TLS/mbedtls) | The Mbed TLS Contributors | [Apache 2.0](LICENSES/Apache-2.0.txt) |
| [FreeRTOS](https://www.freertos.org) | Amazon.com, Inc. | [MIT](LICENSES/FreeRTOS.txt) |
| [lwIP](https://savannah.nongnu.org/projects/lwip/) | Swedish Institute of Computer Science | [BSD](LICENSES/lwIP.txt) |
| [wpa_supplicant](https://w1.fi/wpa_supplicant/) | Jouni Malinen und weitere | [BSD](LICENSES/wpa_supplicant.txt) |
| FreeBSD net80211 | Atsushi Onoe, Sam Leffler | [BSD](LICENSES/net80211.txt) |
| [Newlib](https://sourceware.org/newlib/) | verschiedene | [BSD und ähnliche](LICENSES/newlib.txt) |
| TLSF-Speicherverwaltung | Matthew Conte | [BSD](LICENSES/TLSF.txt) |
| [cJSON](https://github.com/DaveGamble/cJSON) | Dave Gamble und weitere | [MIT](LICENSES/cJSON.txt) |
| Xtensa HAL | Tensilica Inc., Cadence Design Systems, Inc. | [MIT](LICENSES/Xtensa.txt) |
| fast-pbkdf2 | Joseph Birr-Pixton | [CC0](https://creativecommons.org/publicdomain/zero/1.0/) (gemeinfrei) |
| libb64 | Chris Venter | gemeinfrei |
| GCC-Laufzeit (libgcc, libstdc++) | Free Software Foundation, Inc. | GPL 3 mit [GCC Runtime Library Exception](https://www.gnu.org/licenses/gcc-exception-3.1.html) |
| [LovyanGFX](https://github.com/lovyan03/LovyanGFX) | lovyan03, Bodmer, Adafruit Industries | [BSD und MIT](LICENSES/LovyanGFX.txt) |
| QRCode (Teil von LovyanGFX) | Richard Moore, Project Nayuki | [MIT](LICENSES/QRCode.txt) |
| [ArduinoJson](https://github.com/bblanchon/ArduinoJson) | Benoit Blanchon | [MIT](LICENSES/ArduinoJson.txt) |
| [WiFiManager](https://github.com/tzapu/WiFiManager), Texte ins Deutsche übersetzt | tzapu | [MIT](LICENSES/WiFiManager.txt) |

## Schriften

| Schrift | Verwendet in | Lizenz |
|---|---|---|
| [DejaVu](https://dejavu-fonts.github.io/), in Bilddaten umgewandelt bzw. auf die nötigen Zeichen verkleinert | Firmware und Anleitung | [Bitstream Vera / Arev](LICENSES/DejaVu.txt) |
| [Hanken Grotesk](https://github.com/marcologous/hanken-grotesk), auf die nötigen Zeichen verkleinert. Copyright 2021 The Hanken Grotesk Project Authors | Anleitung | [SIL Open Font License 1.1](https://openfontlicense.org) |

## Daten in der Firmware

- **Städte (ab Version 7):** [GeoNames](https://www.geonames.org), Lizenz [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de). Die Daten wurden bearbeitet: nach Einwohnerzahl ausgewählt, Namen gekürzt und teils durch deutsche ersetzt, Koordinaten gerundet. GeoNames unterstützt dieses Projekt nicht und hat die Bearbeitung nicht geprüft.
- **Deutsche Städtenamen (ab Version 7):** [Natural Earth](https://www.naturalearthdata.com), gemeinfrei.
- **Flughäfen und Landebahnen:** [OurAirports](https://ourairports.com/data/), gemeinfrei.
