# Firmware ESP32 LoRa Émetteur/Récepteur

<img src="https://upload.wikimedia.org/wikipedia/commons/7/7b/ESP32_Espressif_ESP-WROOM-32_Shielded.jpg" width="100" alt="ESP32 Logo">

Ce projet est conçu pour les cartes **ESP32** utilisant **LoRa** pour envoyer des données de capteurs à **Sensor Community** et les visualiser avec **Metabase**. Le firmware comprend un **Émetteur** et un **Récepteur**, où l’Émetteur envoie des données via **LoRa** et le Récepteur reçoit ces données pour les transmettre à **Sensor Community** pour stockage et visualisation.

## Fonctionnalités

- **Firmware Émetteur** : Lit les données des capteurs et les envoie via LoRa.
- **Firmware Récepteur** : Reçoit les données LoRa et les transmet à **Sensor Community**.
- **Communication LoRa** : Transmission de données sur de longues distances avec faible consommation d’énergie.
- **Intégration Sensor Community** : Envoi des données sur la plateforme pour stockage et analyse.
- **Intégration Metabase** : Visualisation des données collectées dans des tableaux de bord Metabase.

---

## Prérequis

Avant de compiler et exécuter le projet, installez les outils suivants et configurez votre environnement de développement.

### 1. **Installer ESP-IDF** (Espressif IoT Development Framework)

Le framework **ESP-IDF** est requis pour développer sur ESP32. Suivez le guide officiel selon votre système :

- **Linux/Mac** : [Guide ESP-IDF](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started/)  
- **Windows** : [Guide ESP-IDF Windows](https://docs.espressif.com/projects/esp-idf/en/latest/esp32/get-started-windows/)

Vérifiez que la variable d’environnement `IDF_PATH` est correctement configurée.

### 2. **Installer Make et les outils de compilation**

Le projet utilise `make` pour compiler le firmware.

#### **Linux/Mac** :
```bash
sudo apt-get install make
