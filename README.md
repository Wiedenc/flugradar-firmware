# Flugradar-Firmware

Fertige Firmware für ein kleines Tischgerät (ESP32-S3 mit rundem GC9A01-Display). Die Geräte holen sich neue Versionen von hier selbst.

- `version.txt`: Nummer, Größe, SHA-256 und Unterschrift (ECDSA P-256) der aktuellen Version
- `firmware-<Nummer>.bin`: die Firmware

Geräte installieren nur Versionen mit gültiger Unterschrift und höherer Nummer. Die Firmware enthält keine persönlichen Daten.

Enthaltene Software: [Arduino-ESP32](https://github.com/espressif/arduino-esp32) (LGPL 2.1), [ESP-IDF](https://github.com/espressif/esp-idf) (Apache 2.0), [LovyanGFX](https://github.com/lovyan03/LovyanGFX) (FreeBSD/MIT), [ArduinoJson](https://github.com/bblanchon/ArduinoJson) (MIT), [WiFiManager](https://github.com/tzapu/WiFiManager) (MIT), Schrift [DejaVu](https://dejavu-fonts.github.io/), Flughafendaten [OurAirports](https://ourairports.com/data/) (gemeinfrei), Städte ab Version 7 [GeoNames](https://www.geonames.org) ([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.de), bearbeitet) und [Natural Earth](https://www.naturalearthdata.com) (gemeinfrei).

Vollständige Liste mit allen Copyright-Hinweisen und Lizenztexten: [THIRD_PARTY_LICENSES.md](THIRD_PARTY_LICENSES.md).
