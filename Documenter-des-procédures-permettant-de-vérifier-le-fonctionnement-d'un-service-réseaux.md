# Documentation des procédures réseau
## Vérification de l'accès au site web


### Commande : 

#### Ping :

Input : ping 54.37.15.208

Output : 
<img width="461" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/a678cf39-5e22-45d0-a8ae-d503249d443a">

Explications : 

* Cette commande permet de vérifier si un serveur ou autre machine est accessible depuis son adresse IP.
* la machine qui fait cette requête va envoyer des paquets ICMP a l'adresse IP indiqué.

Il existe différents paramètre supplémentaire a ajouter (si on le souhaite) comme par exemple : 
* Le "-c <nbr>" va permettre d'indiquer le nombre de requête que nous voulons envoyer.
* Le "-W <nbr>" est le temps d'attente en seconde pour chaque réponse. 
* Le "-q" indique un résumé de la commande.

#### Traceroute :

Input : traceroute 54.37.15.208

Output : 
<img width="842" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/b9c21b5d-319f-4275-b042-b7967aae1d93">
 


Explication : 

* La commande traceroute est un outil de diagnostic réseau utilisé pour déterminer le chemin emprunté par les paquets de données pour atteindre une destination spécifique sur un réseau. 
* Elle permet d'identifier chaque routeur intermédiaire (hop) entre la source et la destination, aidant ainsi à localiser les points de défaillance ou les retards dans le réseau. 

Il existe différents paramètre supplémentaire a ajouter (si on le souhaite) comme par exemple : 
* "-m" <max_ttl> pour définir le nombre maximum de sauts.
* "-q" <nqueries> pour spécifier le nombre de requêtes par saut.
* "-w" <waittime> pour définir le délai d'attente pour chaque réponse.

