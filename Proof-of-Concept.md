## [Documentation]
Proof of concept :
Jeudi 27 Septembre
- Les tests effectués avec le plugin Cordova google-nearby-message nous ont permis de valider que l'on peut s'envoyer des messages via le reseau WiFi uniquement.
Nous cherchons une solution pour implémenter la technologie de Google : Nearby Connections, en faire un plugin Cordova semble être la solution pour s'envoyer des fichiers grâce à un mesh P2P.

Vendredi 28 Septembre :
- Cordova ne nous a pas permis de réaliser un mesh P2P car le plugin utilise la technologie Nearby Messages et ne dispose pas de fonctions liés à Nearby Connection, nous sommes donc partis sur React Native qui semble disposer d'un plugin Nearby Connection, nous pouvons continuer les tests et réaliser le POC.

Samedi 29 Septembre :
- Tests sur deux appareils Android, la technologie Nearby Connection fonctionne, elle établie un appareillage WiFi en P2P CLUSTER et en P2P STAR et il est possible de s'échanger trois types de fichiers : BYTES, FILE, Audio.

Lundi 1 Octobre :
- Tests sur trois appareils, nous pouvons connecter plusieurs appareils ensemble, en P2P STAR, un appareil est considéré comme "serveur", les autres appareils peuvent se connecter à lui et récuperer des messages, images, sons.
Il est aussi possible de se connecter en P2P CLUSTER.
Nous essayons maintenant de comprendre le code afin de mieux adapter la technologie aux besoins réels.