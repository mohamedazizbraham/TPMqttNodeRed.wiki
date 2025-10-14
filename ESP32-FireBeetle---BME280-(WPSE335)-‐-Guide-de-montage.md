## 📋 Description

Le WPSE335 est un capteur environnemental BME280 qui mesure :
- 🌡️ **Température** : -40°C à +85°C
- 💧 **Humidité** : 0% à 100%
- 📊 **Pression atmosphérique** : 300 à 1100 hPa
- ⛰️ **Altitude** (calculée à partir de la pression)

## 🔌 Branchements

| BME280 (WPSE335) | FireBeetle ESP32 |
|------------------|------------------|
| VCC (ou VIN)     | 3V3              |
| GND              | GND              |
| SCL              | IO22             |
| SDA              | IO21             |

<img width="447" height="365" alt="image" src="https://github.com/user-attachments/assets/37beb89e-3298-48b7-8f82-cd5f87e4153f" />

> ⚠️ **Important** : Le capteur fonctionne en 3.3V, ne pas utiliser 5V !

## 📦 Configuration PlatformIO

### platformio.ini
```ini
[env:firebeetle32]
platform = espressif32
board = firebeetle32
framework = arduino
monitor_speed = 115200

lib_deps = 
    adafruit/Adafruit BME280 Library@^2.2.4
    adafruit/Adafruit Unified Sensor@^1.1.9
    adafruit/Adafruit BusIO@^1.14.5
```

### src/main.cpp
Le code complet est disponible dans le repository.

## 🚀 Utilisation

1. **Brancher le BME280** selon le tableau ci-dessus
2. **Compiler et uploader** le code avec PlatformIO
3. **Ouvrir le moniteur série** à 115200 bauds

## 📊 Sortie attendue

Le capteur affiche toutes les 2 secondes :
```
==============================
🌡️  Température: 22.45 °C
💧 Humidité: 45.30 %
📊 Pression: 1013.25 hPa
⛰️  Altitude: 120.5 m
==============================
```

## ✅ Test de fonctionnement

**Température :**
- Tenir le capteur dans la main → température augmente
- Valeurs normales en intérieur : 18-25°C

**Humidité :**
- Souffler sur le capteur → humidité augmente
- Valeurs normales en intérieur : 30-60%

**Pression :**
- Stable à l'intérieur : ~1013 hPa (au niveau de la mer)
- Varie avec l'altitude et la météo

**Altitude :**
- Calculée à partir de la pression atmosphérique
- Ajuster `SEALEVELPRESSURE_HPA` pour plus de précision




## 📚 Ressources

- [Datasheet BME280](https://www.bosch-sensortec.com/media/boschsensortec/downloads/datasheets/bst-bme280-ds002.pdf)
- [Adafruit BME280 Library](https://github.com/adafruit/Adafruit_BME280_Library)
- [Product page Whadda WPSE335](https://whadda.com/product/bme280-temperature-humidity-and-pressure-sensor-wpse335/)

