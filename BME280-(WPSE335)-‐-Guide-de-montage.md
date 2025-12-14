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
<img width="412" height="472" alt="image" src="https://github.com/user-attachments/assets/a1f270cd-9d24-4806-b613-9475fecb3231" />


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
Le code complet est disponible dans le repository. (WPSE335/main.cpp)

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
<img width="447" height="365" alt="image" src="https://github.com/user-attachments/assets/37beb89e-3298-48b7-8f82-cd5f87e4153f" />



