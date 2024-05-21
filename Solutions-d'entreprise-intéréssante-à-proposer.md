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

En résumé, enum4linux est un outil puissant pour la collecte d'informations sur les réseaux Windows(ou Windows hybride Linux), ce qui facilite l'identification des vulnérabilités potentielles dans le réseau d'une entreprise. 

