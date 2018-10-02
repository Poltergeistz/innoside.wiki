## Problematique

Innoside souhaite dans le cadre du déploiement de son application hybride de réalité augmentée (iOS & Android) avec interface full web et backend en symphony effectuer une veille suivi d'un POC sur les plugin-apache-cordova compatibles avec la création de réseau BLE (Bluetooth Low Energy) et Wifi pour créer des réseaux Peer-2-Peer Mesh.

## Résumé 

L'application de réalité augmenté doit envoyer des données de l'application pour permetre aux utilisateurs d'utiliser la solution dans une situation où la 3G/4G, WiFi ne suffise plus à accueillir des milliers d'utilisateurs.

## Solution

Google propose plusieurs technologies natives : 
- Nearby Beacon
- Nearby Message
- Nearby Connection

Après plusieurs tests et recherches sur l'existance d'un plugin Cordova, nous nous sommes tournés vers React Native qui dispose d'un plugin Google Nearby Connection, nous pensons qu'il est possible de développer un plugin Cordova basé sur la technologie Google Nearby Connection.

## Détails de la solution

La technologie Nearby Connection établie un appareillage WiFi ou BLE il est possible de s'échanger trois types de fichiers : BYTES, FILE, Audio. 
La distance théorique pour le WiFi est d'environ 100m, 30m pour le BLE (Bluetooth Low Energy) et 1.5m en Ultrasons (Ne traverse pas les murs).

## Avantages de la solution

Pouvoir envoyer des données hors internet grâce à la technologie Nearby Connection qui permet un mesh réseau en P2P STAR ou en P2P CLUSTER.