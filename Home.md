 ## ESP32 (1): MAC: EC:62:60:5A:86:40  IP: 172.18.32.106
 ## ESP32 (2): MAC: ec:62:60:5B:35:08  IP: 172.18.32.105
 ## ESP32 (3): MAC: EC:62:60:11:A2:3C  IP: 172.18.32.104

Réalisation des trois circuits décrits : 

LED : 
![WhatsApp Image 2025-09-29 à 12 34 18_4e4263bc](https://github.com/user-attachments/assets/92553b37-3695-4d48-9a5a-42c7388ecdab)
Button :
![WhatsApp Image 2025-09-29 à 12 34 18_2f0610eb](https://github.com/user-attachments/assets/9bf6b5bc-cb63-4068-bc74-44e13aaeb3ae)
DHT11 :
![WhatsApp Image 2025-09-29 à 12 34 18_dcddf084](https://github.com/user-attachments/assets/46aaa47a-d836-4700-8eb9-d3d7e7a3b949)

<html>
<body>
<!--StartFragment--><html><head></head><body>
Composant | Description | Broches | Connexions
-- | -- | -- | --
Bouton poussoir | Interrupteur simple permettant de contrôler la LED | Pin 2 (in) → D2/IO25 de l’ESP32Pin 3 (out) → GND de l’ESP32 | -
Résistance (220 Ω) | Limite le courant vers la LED | Pin 1 → GND de l’ESP32Pin 2 → Anode de la LED | -
LED rouge (2 broches) | Indicateur lumineux | Cathode → D2/IO25 de l’ESP32Anode → Pin 2 de la résistance | -
FireBeetle ESP32 | Microcontrôleur pour le traitement et le contrôle | D2/IO25 ↔ Pin 2 du bouton poussoir + Cathode LED + DOUT du DHT11GND ↔ Pin 3 du bouton poussoir + Pin 1 résistance + GND DHT113V3 ↔ VCC du DHT11 | -
Capteur DHT11 (Température & Humidité) | Mesure température et humidité | VCC → 3V3 de l’ESP32GND → GND de l’ESP32DOUT → D2/IO25 de l’ESP32 | -

</body></html><!--EndFragment-->
</body>
</html>

Pour chacun des circuits, uploader le code correspondant, après avoir mis a jour les données marquées par la balise TODO dans le code
