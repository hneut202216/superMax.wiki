# Identification des outils

## nmap 

La fonction principale d'Nmap est d'énumérer les ports ouverts sur un serveur distant afin d'identifier les services qui y sont associés. En examinant les ports ouverts, Nmap permet de découvrir les services réseau fonctionnant sur l'hôte cible, tels que les serveurs web, les serveurs de messagerie, les bases de données, ssh et j'en passe. Nous avons utiliser nmap de nombreuses fois étant donné que nous n'avons plus eu accès à notre VPS lors de certains moments, cela nous a permis de vérifier si le VPS était en up et si les firewalls étaient fonctionnelles.

Nmap propose une multitude d'options pour personnaliser nos scans. Ces options permettent de spécifier des paramètres tels que le type de scan à effectuer, la vitesse du scan, les ports à scanner, les techniques d'identification des services, le spoofing, et bien d'autres encore. 

## htop

Htop est un outil de surveillance du système en ligne de commande qui offre une vue plus détaillée que top sur l'utilisation des ressources système. Il permet de visualiser en temps réel les processus en cours d'exécution, l'utilisation du CPU, de mémoire vive et de swap, ainsi que d'autres informations sur les performances du système. htop a été réellement utile pour nous afin de localiser la source des problèmes de notre VPS.

## df

La commande df (Disk Free) est un outil en ligne de commande permettant d'afficher l'utilisation de l'espace disque sur les systèmes Unix . Elle présente les informations sur les systèmes de fichiers montés, dont l'espace utilisé et l'espace disponible. L'utilisation de df était parfois très pratique pour savoir l'espace disque qu'il restait sur notre VPS. Cela nous a permis de surveillé et de supprimé les ressources non necessaires.

## du
La commande du (Disk Usage) est un utilitaire en ligne de commande sur les systèmes Unix et Linux. Elle permet de vérifier l'espace disque utilisé par des fichiers et des répertoires.

## linpeas

Linpeas est un outil d'énumération pour les systèmes Linux, c'est un script qui automatise la recherche de vulnérabilités, de configurations incorrectes et de vecteur d'escalation de privilèges sur un système Linux. Il effectue une analyse complète du système, collectant des informations sur les utilisateurs, les processus, les fichiers, les services réseau, les autorisations sudo, les tâches planifiées, les fichiers de configuration sensibles, et d'autres. Linpeas génère un rapport détaillé qui résume les résultats de l'analyse et met en évidence les problèmes potentiels de sécurité. Linpeas aura été utile pour savoir les failles potentiellement présentes, c'est assez utile pour passer sur les faiblesses du VPS pour la première fois.

## docker (logs)

Bien entendu nous avons utiliser docker, plus précisément la commande qui nous intéresse est `docker logs`. Elle permet d'afficher les logs produits par un conteneur Docker en cours d'exécution. Lorsqu'un conteneur est lancé, on utilisait les logs pour monitorer et suivre ses activités. C'est vraiment utile pour comprendre 

Lorsque vous exécutez la commande `docker logs`, vous spécifiez le nom ou l'ID du conteneur dont vous souhaitez consulter les logs. Docker récupère alors les journaux de ce conteneur et les affiche dans la sortie standard de votre terminal.

## ps et kill

Ce sont respectivement des commandes linux qui permettent d'afficher les processus en cours d'execution(ps) et de tuer une tâche au choix (kill).


# Analyse des symptômes
Sur les vps "redbull","ferrari", nous avons identifier plusieurs problèmes:

* Le VPS écrivait super lentement et "freeze"
* Certains containers "crashaient"
* Il n'était pas possible de rajouter d'autres managers
* Les services swarm ne se lançaient pas

Le dernier VPS n'avait pas accès au groupe sudoers.

# Identification des problèmes

## Le VPS écrivait super lentement

En utilisant nmap on a effectué des scans pour savoir si le VPS était encore allumer. Un ping n'aurait pas marcher à cause du firewall. On a d'abord fait un nmap basique sur tous les ports, le résultat nous montre que les ports de nos containers web, dns et mail tournent toujours mais que celui du ssh a disparu. En étant sur qu'il était allumé, on a décidé tous de même de faire un reboot de la machine pour être sur que tout fonctionne. 

On a installé htop pour monitorer les performances de la machine, on pensait qu'il s'agissait d'un problème de mémoire vive mais htop nous montrait que sur les 2GB de mémoire vive, le VPS n'utilisait que 1.3GB. Cependant nous avons remarqué que le processeur était utilisé à 99%.

On a aussi profité de l'occasion pour regarder l'espace disque qu'il nous restait ainsi que de faire un tri de ce qui était utile.

Nous avons eu une piste qui montrait que le problème viendrait d'un processus en particulier grâce à ps.

## Crash des containers

Lorsque nous avons eu certains conteneurs qui ont crashés, nous avons d'abord été voir dans les logs et avons remarqué que le problème venait du fait que le VPS n'avait plus assez d'espace disque pour écrire. 

Avec la commande df, on savait voir les capacités de stockages disponibles sur les partitions de disques. En effet on observe qu'il a atteint les 100% pour notre machine.

![df résultats](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2018.59.35.png)

En utilisant la commande du on a pu localiser les fichiers qui prenaient tant de place. On a utilisé plusieurs fois la commande du pour limiter nos résultats et trouver la source du problème. Il s'agissait des node modules de notre projet en devWeb3. En effet à eux seuls ils suffisent à occuper entre 19 et 20 Gb de notre machine, ce qui représente la capacité de stockage max de notre vps.

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2019.03.44.png)
![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2019.04.28.png)
![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2019.06.53.png)



## Docker Swarm 

On a remarqué qu'il n'était pas possible de rajouter d'autres managers pour notre docker Swarm. Pour résoudre ceci nous avons du analyser le message d'erreur envoyé qui disait ceci : "Error response from daemon: manager stopped: can't initialize raft node: rpc error: code = DeadlineExceeded desc = could not connect to prospective new cluster member using its advertised address: rpc error: code = DeadlineExceeded desc = context deadline exceeded".

On a régénéré un join token en manager pour vérifier que ça marchait.

Ensuite par rapport aux services qui ne tournaient pas nous avions eu 2 symptômes. Le premier c'est que les services ne fonctionnaient pas. En faisant un docker service ls nous avions pu observer qu'un des 2 replicas était toujours en assigned, cependant celui qui était en statut running ne fonctionnait pas pour autant.

## Problème d'authentification sur le vps "mcclaren"

La personne possédant le 3ème vps avait oublié ses mots de passes pour les users root et debian. Il était impossible d'obtenir des privilèges de manières normales. On a essayé de voir ses droits d'exécution sudo mais malheureusement il a oublié de se rajouter sur le groupe sudoers.



# Explication des problèmes

## Le VPS écrivait super lentement

Pour expliquer comment on a réglé le problème il faut savoir que la cause du problème venait de VScode. Nous avons établi une connection ssh depuis vscode et notre VPS, cependant on ne savait pas que vscode installerait des fichiers avec une taille d'un peu moins de 20GB. Ce qui se passait c'est que notre disque était plein. L'autre problème c'est que ça prenait de la mémoire vive.

Pour régler ça, on a effacé ces fichiers de VScode de notre disque.

## Docker swarm 

En cherchant sur internet, on est miraculeusement tombé sur un post sur BufferOverflow d'une personne qui avait la même erreur que nous. Ensuite, nous avons vu  qu'il fallait laisser certains ports passer par notre pare-feu. Il s'agit des ports 2377(TCP), 7946(TCP/UDP), 4789(UDP). Le premier problème était réglé.

En analysant les symptômes avec le status assigned à l'infini et le service en status running qui ne se lance pas on en a conclut qu'il s'agissait de problèmes distincts. 

Dans un premier temps pour régler le problème status assigned, on a essayé de lire les logs du service. Ce n'était pas possible puisqu'il ne s'est pas encore lancé. Cependant on a remarqué en relançant plusieurs fois le service qu'il s'agissait toujours du même node celui de "redbull". On a essayé de lancer les replicas que sur lui en appliquant le flag constraint lors d'un docker service create. Grâce à l'output de cette commande on a pu confirmer que le problème venait du node manager "redbull". Pour régler ce problème, on a du redémarrer le vps en mettant à jour Docker afin d'avoir la même version sur les 2 vps qu'on avait à disposition.

## Problème d'acquisition des droits "root" sur le vps "mcclaren"

Pour régler ce problème, on a analysé les vulnérabilités sur le vps. Comme on a pu se connecter en ssh avec l'user qu'il s'est crée. On a d'abord vérifié les outils qui étaient à disposition. On a vite remarqué que curl et wget étaient installés. On en a profité pour installer un script d'énumération des vulnérabilités potentielles présentes sur l'appareil appelé LinPeas. En parallèle du scan linPEAS on a aussi chercher la version du kernel avec uname. On a essayé de collecter un max d'infos. Nous n'avons pas eu le temps de tester beaucoup de vecteurs d'escalation comme nous avions fait une demande pour réinitialiser le vps mais nous avons noter la possibilité d'exploiter pkexec pour lancer des processus avec l'équivalent des droits d'un sudo. C'est un risque qui est surement présent sur nos autres vps donc nous l'avons tenu en compte.

Un autre vecteur d'escalation que nous avons noté c'est le fait que certains services ont hérités du droit d'exécution "s", ce qui signifie qu'il est lancé avec l'autorisation de son user. On a trouvé certains fichiers bin qui permettaient de s'exécuter avec les droits roots temporairement mais encore une fois nous n'avions pas encore testé la piste en profondeur pour voir ou elle aboutit...

Je n'afficherai pas les résultats du scan car cela compromettrait la sécurité de nos vps mais je peux montrer le début de la sortie du script qui explique un peu comment lire les résultats obtenus.

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2022.18.22.png)

