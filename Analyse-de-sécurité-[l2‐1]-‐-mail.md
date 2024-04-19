# Serveur mail

***
## identification du bien

Le serveur mail, de nom mail.l2-1.ephec-ti.be, héberge plusieurs adresses mails.

Voici la liste des ports ouverts du conteneur docker mail : 
- SMTP encapsulée TLS -> 25
- IMAP4 encapsulée TLS -> 143
- ESMTP -> 465
- ESMTP encapsulée TLS -> 587
- IMAP4 -> 993

Les ports ouverts sur le VPS sont identiques au docker.

Nous pouvons observer dans le compose.yaml un volume liant le répertoire /etc/letsencrypt du conteneur et /certificate du vps.
Nous avons également des volumes liant les données du conteneur au vps via le dossier docker-data

## Vulnérabilités et menaces

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                               |
|-------------------------------|-------------|--------|----------------------|---------------------------------------------|
| DOS (Deni Of Service)   | Moyenne     | Fort   | Elevé                | mitigation des attaques                        |
| Spam | Fort     | Faible   | Moyen               | filtrage des mails                         |
| Phishing | Fort       | Moyen  | Elevé                | sensibilisation des utilisateurs            |
| Attaque force brute| Faible    | Fort  | Moyen                | Politiques de mot de passe forts          |
| Spoofing d'identité| Haute       | Fort   | Elevé                | SPF, DKIM, DMARC        |
| Fuites de données | Haute      | Fort   | Très élevé        | Chiffrement des données en transit et au repos|

## Analyse des vulnérabilités et menaces:

**DOS (Deni of service)** : Vise à rendre un serveur de messagerie indisponible pour ses utilisateurs légitimes. L'attaquant peut procéder de différentes façon : 
- _Inondations de requêtes_ -> l'attaquant envoie une grande quantité de requêtes simultanément au serveur de messagerie pour empêcher le serveur de répondre aux requêtes légitimes.
- _Exploitation de vulnérabilités_ -> l'attaquant exploite des failles de sécurité dans le logiciel de messagerie pour causer un dysfonctionnement du serveur
- _Attaques par réflexion et amplification_ -> envoi de requêtes falsifiées qui apparaissent comme provenant de la cible réelle, réponses massives coté serveur ayant un grand impact sur celui-ci

Les vulnérabilités possibles sont dus à :
- La mise en place d'aucun pare-feu
- système détection des intrusions inexistant
    
**Spam**

Le spam consiste à envoyer des messages en masse à un grand nombre de destinataires sans leur consentement.

Il y a différents type de spams , certain sont des escroqueries qui consiste a envoyer un mail contenant des liens ou fichiers qui pourrait permettent d'entrer dans un système (phishing). Par la suite il y a des publicité sans importances qui viennent en masse et donc non utile.      

Les vulnérabilités possibles sont dus à :

* Filtres anti-spam inexistant
* aucune préventions des utilisateurs des boites mail de l2-1.ephec-ti.be
* Ne pas utiliser des adresses e-mail temporaires pour certain site 


**Phishing** : Courriers électroniques fraudleux prétendant provenir d'organisations légitimes dans le but de tromper l'utilisateurs afin de récupérer des informations sensibles tel que les mots de passe, les comptes bancaires,...

Les vulnérabilités possibles sont dus à : 
- Aucun filtrage des courriers
- Manque de surveillance du trafic
- peu voir aucune sensibilisation des utilisateurs


**Attaque force brute**

Les attaques par force brute sont des tentatives répétées visant à deviner les identifiants de connexion d'un compte. Les attaquants utilisent des logiciels , programmes informatiques pour automatiser la recherche des mots de passes des utilisateurs.

Les vulnérabilités possibles sont dus à :
- Utilisation de mots de passe faibles au sein du vps
- Pas d'authentification à deux facteurs (2FA) 
- Mauvaise surveillance des tentatives de connexion suspectes 
- Aucune mise à jour des logiciels et des paramètres de sécurité 

**Spoofing d'identité**

Falsification des adresses électronique de l'expéditeur pour faire croire à un courrier légitime. Souvent, le spoofing d'identité est utilisé pour par la suite faire du phishing* sur les utilisateurs.

Les vulnérabilités possibles sont dus à :
- Configuration DNS du VPS inadéquate
- Mauvaise formation des utilisateurs
- Utilisation de solution anti-spoofing peu avancé

**Fuites de données**

Si les serveurs de messagerie sont mal configurés, des vulnérabilités peuvent être exploitées par des attaquants et par conséquent, les informations sensibles du serveur mail.l2-1.ephec-ti.be peuvent divulguées.

Les vulnérabilités possibles sont dus à :
- Aucun chiffrement des données en transit
- Aucun chiffrement des données au repos

## Choix et mise en œuvre des contre-mesures pour contrer les risques


**DOS (Deni of service)** 
   
Pour parer cette éventualité il est important de :

- Utilisation de services de mitigation DoS
- Limiter le nombre de connexions simultanées

**Spam**

Pour parer cette éventualité il est important de :

- COnfiguration de filtres anti-spam
- Utilisation de listes noires (blacklists)

**Phishing** 

Pour parer cette éventualité il est important de :

- Sensibilisation des utilisateurs 
- Configuration de filtres anti-phishing

**Attaque force brute**

Pour parer cette éventualité il est important de :

- Politiques de mots de passes robustes
- Authentification à deux facteurs (2FA)

**Spoofing d'identité**

Pour parer cette éventualité il est important de :

- Utilisation de SPF, DKIM et DMARC pour authentifier les courriels
- COnfiguration enregistrements DNS appropriés

**Fuites de données**

Pour parer cette éventualité il est important de :

- Chiffrement des données en transit et au repos