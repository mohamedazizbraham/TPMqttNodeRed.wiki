Voici un récapitulatif pour ton GitHub Wiki :

```markdown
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
```ini
[env:firebeetle32]
platform = espressif32
board = firebeetle32
framework = arduino
monitor_speed = 115200

lib_deps = 
    adafruit/Adafruit MPU6050@^2.2.4
    adafruit/Adafruit Unified Sensor@^1.1.9
    adafruit/Adafruit BusIO@^1.14.5
```

### src/main.cpp
Le code complet est disponible dans le repository.

## 🚀 Utilisation

1. **Brancher le MPU6050** selon le tableau ci-dessus
2. **Compiler et uploader** le code avec PlatformIO
3. **Ouvrir le moniteur série** à 115200 bauds

## 📊 Sortie attendue

Le capteur affiche en continu :
- **Accélération** sur les 3 axes (m/s²)
- **Rotation** du gyroscope (rad/s)
- **Température** interne (°C)

## ✅ Test de fonctionnement

- Au repos, Z devrait afficher ~9.8 m/s² (gravité terrestre)
- Bouger le capteur modifie les valeurs d'accélération et de rotation
- La température reste stable autour de 25-30°C

## ⚙️ Configuration

Le code permet d'ajuster :
- **Plage accéléromètre** : 2G, 4G, 8G, 16G
- **Plage gyroscope** : 250°/s, 500°/s, 1000°/s, 2000°/s
- **Filtre passe-bas** : 5Hz à 260Hz
- **Fréquence d'affichage** : modifier `delay(500)` dans `loop()`

## 🔧 Dépannage

Si le capteur n'est pas détecté :
- Vérifier les connexions (surtout VCC et GND)
- S'assurer que le MPU6050 est alimenté en 3.3V
- Tester avec un scanner I2C (adresse par défaut : 0x68)
```

![WhatsApp Image 2025-10-14 à 11 13 46_77cb7825](https://github.com/user-attachments/assets/e9805248-71be-417d-b3ec-cc3bb02f120b)
