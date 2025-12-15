## 📋 Description

Le **HM3301** est un capteur de **particules fines (PM)** utilisé pour la surveillance de la qualité de l’air. Il mesure :

- 🌫️ **PM1.0** : particules ≤ 1 µm  
- 🌫️ **PM2.5** : particules ≤ 2,5 µm  
- 🌫️ **PM10** : particules ≤ 10 µm  

- 📊 **Sortie des données** : concentrations massiques (µg/m³) via interface **I²C**  
- 🏠 **Applications** : qualité de l’air intérieur, pollution urbaine, IoT environnemental

## 🔌 Branchements

| Sensor HM3301 | FireBeetle ESP32 |
|------------------|------------------|
| VCC (ou VIN)     | 3V3              |
| GND              | GND              |
| SCL              | IO22             |
| SDA              | IO21             |
<img width="412" height="472" alt="HM3301" src="https://github.com/user-attachments/assets/955c3e3c-32cc-452f-8384-2b448240cb49" />


## 📦 Configuration PlatformIO

### platformio.ini
```ini
[env:firebeetle32]
platform = espressif32
board = firebeetle32
framework = arduino
monitor_speed = 115200

lib_deps = 
    knolleary/PubSubClient @ ^2.8
    https://github.com/Seeed-Studio/Seeed_PM2_5_sensor_HM3301.git
    adafruit/Adafruit BME280 Library @ ^2.2.4
    adafruit/Adafruit Unified Sensor @ ^1.1.9
```

### src/main.cpp
Le code complet est disponible dans le repository. (SENSOR-HM3301/main.cpp)

## 🚀 Utilisation

1. **Brancher le HM3301** selon le tableau ci-dessus
2. **Compiler et uploader** le code avec PlatformIO
3. **Ouvrir le moniteur série** à 115200 bauds

## 📊 Sorties attendues

<img width="800" height="365" alt="HM3301 sorties attendues" src="https://github.com/user-attachments/assets/8f8bfe17-24f6-4116-9c7a-9052cad5ae95" />

