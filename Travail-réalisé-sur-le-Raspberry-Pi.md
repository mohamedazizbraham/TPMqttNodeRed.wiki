### Récupération de l’adresse IP
- Démarrer une session Linux sur le Raspberry Pi via clavier et écran.  
- Exécuter la commande :  

```bash
ip a
```

- Adresse IPv4 obtenue : **172.18.32.39/24**  
- Adresse MAC : **88:a2:9e:3d:81:8d**  

> 💡 Alternative : `hostname -I` pour récupérer l’adresse IPv4.

---

### Démarrage du service SSH
- Commande d’activation :

```bash
sudo service ssh start
```

- Vérification :

```bash
ps -ef | grep ssh
```

✅ Interprétation : le service SSH est bien lancé.

---

### Connexion à distance au Raspberry Pi
1. Tester la connectivité avec un **ping** :

```bash
ping 172.18.32.66
```

2. Démarrer une session SSH depuis un poste de TP :

```bash
ssh iot@172.18.32.66
```

> ⚠️ Le poste de TP doit être connecté au même réseau local (ISIS).  

✅ Interprétation : la session SSH distante fonctionne.  
➡️ À partir de maintenant, utilisation possible en mode **Headless** (sans écran ni clavier).
Remarque : Mot de passe SSH : ### iotisis ###

---

## Installation de Node-RED

### Étapes
1. Depuis la session SSH, lancer l’installation :

```bash
bash <(curl -sL https://raw.githubusercontent.com/node-red/linux-installers/master/deb/update-nodejs-and-nodered)
```

2. Initialiser Node-RED :

```bash
node-red admin init
```

3. Démarrer Node-RED :

```bash
node-red-start
```

4. Activer l’auto-démarrage :

```bash
sudo systemctl enable nodered.service
sudo reboot
```

5. Accéder à l’interface :  
👉 [http://172.18.32.66:1880](http://172.18.32.66:1880)

---

### Ajout de la palette FlowFuse Dashboard
- Menu → **Gérer la palette** → **Installer** → rechercher `fuse` et installer.  
- Importer le fichier **flowsTpMqttNodeRed.json** puis déployer le flux.  
- Lancer le dashboard pour visualiser les graphiques.

---

### Identifiants utilisés
- **username** : `iot`  
- **password** : `iot-nodered`  
- **passphrase** (chiffrement fichier credentials) :  
  `Violet$Nebula-92!tango^Orchid+Falcon77`

> ⚠️ Mettre à jour l’adresse IP du Raspberry Pi dans tous les nœuds MQTT de Node-RED.  

✅ Interprétation : Node-RED est correctement installé et testé.

---

## Installation de Mosquitto (MQTT Broker)

### Étapes
1. Mise à jour et installation :

```bash
sudo apt update && sudo apt upgrade
sudo apt install -y mosquitto mosquitto-clients
```

2. Activer Mosquitto au démarrage :

```bash
sudo systemctl enable mosquitto.service
```

3. Vérification du lancement :

```bash
mosquitto -v
```

4. Configuration (édition du fichier) :

```bash
sudo nano /etc/mosquitto/mosquitto.conf
```

Ajouter les lignes suivantes :

```
listener 1883
allow_anonymous true
```

5. Redémarrer le service :

```bash
sudo systemctl restart mosquitto
```

---

### Test MQTT/Node-RED
- Vérifier la communication avec les **3 circuits ESP32** connectés au Raspberry Pi.  
- Mettre à jour l’adresse IP dans les nœuds MQTT de Node-RED.

---

## Consignes pour le prochain TP
- Une fois le Raspberry Pi installé en salle **B104** (avec les 3 ESP32), visualiser les courbes des paramètres sur le **dashboard Node-RED**.  
- Rechercher sur les 3 thématiques proposées afin de choisir un projet concret lié au sujet.

---

Flux affiché : 
![flowbase dashboard](https://github.com/user-attachments/assets/d5354657-4d8f-4ab3-82f8-94e9972f754e)