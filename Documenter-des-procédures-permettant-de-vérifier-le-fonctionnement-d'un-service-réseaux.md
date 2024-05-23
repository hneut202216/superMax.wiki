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
* Le "-c <nbr_req>" va permettre d'indiquer le nombre de requête que nous voulons envoyer.
* Le "-W <nbr_sec>" est le temps d'attente en seconde pour chaque réponse. 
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


#### Dig : 

Input : dig www.l2-1.ephec-ti.be

Output : 
<img width="557" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/82d36d9a-fc66-40d8-b212-bbbd34efbecc">


Explication : 

* C'est un outil de ligne de commande utilisé pour interroger les serveurs DNS afin de récupérer des informations sur les noms de domaine.
* Il permet de récupéré des données telles que les adresses IP et les enregistrements MX. 
* C'est un outil essentiel pour diagnostiquer les problèmes de résolution DNS et vérifier les configurations DNS.

Il existe différents paramètre supplémentaire a ajouter (si on le souhaite) comme par exemple :
* "+short" pour afficher un court résultat.
* "+trace" pour suivre le chemin de résolution DNS complet (même principe que traceroute).


#### Nmap 

Input : nmap 54.37.15.208

Output : 
<img width="499" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/e4702016-3829-4ca7-97a9-700d9b0c90be">

Explication : 

* C'est un outil puissant et polyvalent pour la découverte de réseaux. 
* Il permet de scanner des hôtes et des services sur un réseau, fournissant des informations détaillées sur les ports ouverts, les versions des services et les systèmes d'exploitation. 

Il existe différents paramètre supplémentaire a ajouter (si on le souhaite) comme par exemple :
* "-sS" pour effectuer un scan furtif TCP SYN.
* "-sV" pour détecter les versions des services.
* "-O" pour identifier le système d'exploitation. 
* "-p" permet de spécifier les ports à scanner.
* "-A" active la détection avancée des services, des versions, des systèmes d'exploitation et des scripts.


#### Netstat 


Input : netstat -nltpu


Output: 
<img width="683" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/f844022c-2a39-4031-93a5-332d8adccb23">


Explication : 
* C'est un outil de ligne de commande utilisé pour afficher des informations détaillées sur les connexions réseau, les interfaces et les ports d'écoute sur un système. 
* C'est un outil essentiel pour le diagnostic et le dépannage des problèmes réseau. 

Il existe différents paramètre supplémentaire a ajouter (si on le souhaite) comme par exemple : 
* "-a" pour afficher toutes les connexions et les ports d'écoute.
* "-p" pour afficher les PID et les noms des programmes qui utilisent les sockets.
* "-r" pour afficher la table de routage.

***


