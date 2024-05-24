# Qu'est-ce que LinPeas ?

**LinPeas** c'est le détective privé sur les systèmes Linux. Si on veut savoir les failles de sécurité cachés sur une machine Linux, LinPeas est l'outil parfait pour ça. C'est un script qui s'exécute et qui donne un rapport détaillé de tout ce qui pourrait être utilisé pour obtenir des privilèges élevés.

## Comment ça marche ?

On télécharge le script LinPeas depuis le [github](https://github.com/peass-ng/PEASS-ng/tree/master/linPEAS) officiel , on le lance sur la machine, et le tour est joué. Il va scanner le système et sortir ules infos utiles, comme :

- **Configurations foireuses** : Les trucs mal configurés qui pourraient permettre à quelqu'un de rentrer dans ton système.
- **Droits d'accès** : Qui a accès à quoi sur le système, et s'il y a des accès trop permissifs.
- **Versions de logiciels** : Il dit si on utilise des versions de logiciels connues pour avoir des failles de sécurité.
- **Services en cours d'exécution** : Tout ce qui tourne sur la machine et qui pourrait être exploité.
- **Infos sensibles** : Les fichiers avec des infos sensibles, comme des clés SSH, des mots de passe stockés en clair, etc.

## Pourquoi l'utiliser ?

LinPeas est utile pour les administrateurs système, les pentesteurs, pour s'assurer que leur système est sécurisé. C'est rapide, efficace, et il donne une vision claire de ce qui se passe sur la machine. Tous ces avantages peuvent tout autant être utile pour une entreprise qu'un individu

## Comment l'utiliser ?

1. **Télécharger LinPeas** :
   ```bash
   curl -L https://github.com/carlospolop/PEASS-ng/releases/latest/download/linpeas.sh -o linpeas.sh
   ```

2. **Lui donner le droit d'être exécuter ** :
   ```bash
   chmod +x linpeas.sh
   ```

3. **Lancer le script** :
   ```bash
   ./linpeas.sh
   ```

4. **Analyse les résultats** :
   LinPeas va générer un rapport dans le terminal. On pourra lire et analyser ce rapport à notre aise.

5. **Exemple**:
   Encore une fois pour des raisons de sécurités, je n'afficherai pas le résultat que renvoie l'analyse fournie par LinPeas.

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2022.18.22.png)




## Conclusion

LinPeas c'est un script utiliser pour énumérer les vulnérabilités d'une machine Linux. Si on veut savoir ce qui se passe sur la machine et s'assurer qu'il n'y ait pas de failles, c'est l'outil parfait car il est simple à utiliser, et assez complet.

# enum4Linux

De nos jours je pense qu'smb est souvent utilisé en entreprise pour partager des dossiers en communs afin de collaborer sur divers projets. Il est important de protéger ces services, car comme tous en IT si quelque chose est mal configuré, il peut servir de vecteur d'attaque.

Enum4linux est un outil open-source conçu pour interroger et extraire des informations d'un serveur Windows via le protocole SMB (Server Message Block et marche aussi avec Samna). Cet outil permet de récupérer des informations sensibles qui peuvent aider à évaluer la sécurité d'un système.

### Fonctionnalités principales d'enum4linux :

1. **Énumération des utilisateurs** : Récupère la liste des utilisateurs présents sur le système.
2. **Énumération des groupes** : Récupère les groupes d'utilisateurs et leurs membres.
3. **Partages SMB** : Liste les partages de fichiers disponibles sur le réseau.
4. **Informations sur les hôtes** : Donne des détails sur le système d'exploitation, le nom de l'hôte, le domaine, etc.
5. **Mot de passe des comptes** : Tente de trouver des comptes avec des mots de passe faibles ou vides.
6. **Politique de mot de passe** : Récupère les informations sur la politique de mot de passe du système (complexité, durée de validité, etc.).
7. **Sessions ouvertes** : Identifie les sessions de connexion actives sur le serveur.

### Commande de base :

Pour utiliser enum4linux, la syntaxe de base est la suivante :
```
enum4linux [options] <IP_address>
```

### Exemple d'utilisation :

Pour exécuter une énumération complète sur un serveur avec l'adresse IP `192.168.1.10`, la commande serait :
```
enum4linux -a 192.168.1.10
```
L'option `-a` indique à enum4linux de réaliser toutes les étapes d'énumération disponibles.

Liste des usernames des users qui peuvent se connecter au service:
![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-20%20a%CC%80%2021.16.09.png)

Liste des noms de certains shares ainsi que les workgroups(je rappelle qu'ils ne devraient pas être visible):
![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-20%20a%CC%80%2021.18.31.png)

En résumé, enum4linux est un outil puissant pour la collecte d'informations sur les réseaux Windows(ou Windows hybride Linux), ce qui facilite l'identification des vulnérabilités potentielles dans le réseau d'une entreprise. 

