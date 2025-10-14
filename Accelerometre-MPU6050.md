# ESP32 FireBeetle + MPU6050 - Guide de montage

## 🔌 Branchements

| MPU6050 | FireBeetle ESP32 |
|---------|------------------|
| VCC     | 3V3              |
| GND     | GND              |
| SCL     | IO22             |
| SDA     | IO21             |

## 📦 Configuration PlatformIO

### platformio.ini
[env:firebeetle32]
platform = espressif32
board = firebeetle32
framework = arduino
monitor_speed = 115200

lib_deps = 
    adafruit/Adafruit MPU6050@^2.2.4
    adafruit/Adafruit Unified Sensor@^1.1.9
    adafruit/Adafruit BusIO@^1.14.5

### src/main.cpp
Le code complet est disponible dans le repository. **_( accelerometer/main.cpp )_**

## 🚀 Utilisation

1. **Brancher le MPU6050** selon le tableau ci-dessus
2. **Compiler et uploader** le code avec PlatformIO
3. **Ouvrir le moniteur série** à 115200 bauds

## 📊 Sortie obtenue

Le capteur affiche en continu :
- **Accélération** sur les 3 axes (m/s²)
- **Rotation** du gyroscope (rad/s)
- **Température** interne (°C)

![WhatsApp Image 2025-10-14 à 11 13 46_77cb7825](https://github.com/user-attachments/assets/e9805248-71be-417d-b3ec-cc3bb02f120b)
