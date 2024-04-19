# Analyse de Sécurité 

## Présentation du Groupe L2-1

|Prénom - Nom       |Pseudo     |
|-------------------|-----------|
|Hugo Neut          |hneut202216|
|Weili Zheng        |0ropo      |
|Sébastien Vleminckx|Sebiche09  |

## Schéma Réseaux

<img width="408" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/c32f2932-12b8-4efa-a0f3-2fe06d40693e">

***


## Identification des biens

### VPS 

Lors du Cours d'administration système et réseaux , nous avons reçu un VPS par étudiant.
Un VPS est un serveur privé virtuel , il permet d'hébergé différents service tel qu'un site web.
Le VPS utilisé proviens du fournisseur OVH.
Lors du déploiement des différents service nous utilisons un outils qui s'appel Docker. Il va permettre de conteneuriser les différents service.
* Propriétaire du VPS utilisé : Weili Zheng
* Adresse IP : 54.37.15.208
* Hostname du VPS : vps-a95e6d63


### Serveur DNS

Un serveur DNS aussi sous le nom de serveur nom de domaine est un serveur permettant l'utilisation de redirection des nom de domaine vers un IP ou un dossiers, fichiers se situant dans un système. Notre DNS permet de gérer le nom de domaine l2-1.ephec-ti.be , ce DNS est a son tour géré par le DNS supérieur dont le nom de domaine est ephec-ti.be.
Le serveur DNS est utiliser avec un Docker qui est ouvert sur le port 53 avec UDP/TCP (port du DNS par default). De plus il possède aussi le port 853 qui est le port sécurisé de DNS ,pour le sécurisé il faut l'encapsulée avec TLS. le TLS est possible grâce a un certificat qui est géré pour notre DNS par Certbot.

L'utilisation de Docker ici est important , il va permettre conteneuriser notre serveur DNS . De plus il va recevoir les données depuis le VPS ce qu'il va permettre de pour sélectionner les différentes fichiers que nous voulons utiliser. Par exemple notre certificat proviens de notre VPS et est envoyer sur le docker a l'emplacement /etc/letsencrypt. 

### Serveur Web

Nous avons lancé un serveur Web sur base du logiciel Nginx. Celui ci agit comme un serveur web ainsi que reverse proxy. On lui a lié une base de données MySQL. 

On utilise des conteneurs Docker pour les lancer. Le serveur web tourne sur le port 80 et 443 tandis que la base de données tourne sur le port 3306, cependant les requêtes HTTP sont redirigés vers le port 443.

### Service mail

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


***

## Vulnérabilités et menaces (DNS)

### DNS

| Menace                           | Probabilité | Impact | Estimation du risque | Contre-mesure                                           |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|  
|DDOS (Dénis de service)           |Faible       |Faible  |Faible                |Répartition des charges , Reverse Proxy                  |
|DNS Spoofing                      |Moyen        |Moyen   |Moyen                 |DNSEC , Reverse Proxy                                    |
|Cache Poisoning                   |Moyen        |Moyen   |Moyen                 |DNSEC , Reverse Proxy                                    |
|DNS Tunneling                     |Moyen        |Faible  |Moyen                 |DNSEC , Reverse Proxy                                    |

##  Analyse des vulnérabilités et menaces (DNS):

### DDOS (Dénis de service)

un ddos autrement dis un Dénis de service est une attaque dont le but va être de surcharger un service ou autre de requête pour le saturé (ou le rendre moins performant) donc le rendre inaccessible.

Les vulnérabilités possibles sont dus à :

*  Une mauvaise conception de l'architecture du système DNS
*  Limite de traitement des requêtes 

### DNS Spoofing 

Une attaque de ce genre a pour but de falsifier les réponse DNS pour redirigé les utilisateurs vers autre sites que celui demander .

Les vulnérabilités possibles sont dus à :

* Aucune validation pour les réponse DNS

### Cache Poisoning  

La cache poisoning est une attaque qui consiste a altéré la cache du serveur DNS qui est utiliser pour faire des réponse rapides car cette requête est souvent recommander ou récemment demander. (similaire au DNS Spoofing)

Les vulnérabilité possibles sont dus a : 
* Aucune validation pour les réponse 
* Aucune sécurisation de la cache DNS

### DNS Tunneling 

Une attaque DNS Tunneling a pour but de crée des message sur base du nom de domaine pour communiquer secrètement avec l'interne d'une entreprise ou activer des commandes  , etc...

Les vulnérabilité possibles sont dus a : 
* Aucun chiffrement des requête DNS
* Aucune surveillance sur le DNS serveur
* Aucune restriction / filtrage DNS 


***



## Vulnérabilités et menaces(Web)

| Menace                           | Probabilité | Impact | Estimation du risque | Contre-mesure                                           |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|                                   
| Faille cryptographique           | Haute       | Moyen  | Elevé                | Mise à jour et sécurisation avec HTTPS                  |
| Mauvais contrôle d'accès         | Moyenne     | Fort   | Elevé                | Filtrage d'accès et isolation des services              |
| Cross site scripting (XSS)       | Faible      | Faible | Faible               | Mise à jour, surveillance et pare-feu adéquat           |
| SQL injection                    | Faible      | Elevé  | Moyen                | Principe du privilège moindre, restreindre les inputs   |
| Server Side Request Forgery      | Faible      | Elevé  | Moyen                | Mettre en place une DMZ, firewall                       |
| Insecure Direct Object Reference | Faible      | Moyen  | Moyen                | Firewall, sécurisation API                              |            

##  Analyse des vulnérabilités et menaces (Web):

### Faille cryptographique

Selon l'OWASP, cette menace est responsable de l'exposition/la fuite de données sensibles à des personnes mal intentionnées. Elle compromet l'intégralité et l'authenticité des données si on suit le schéma CIA. 

Les vulnérabilités possibles sont dus à : 
* Un manque de mise à jour régulière des protocoles d'encryption(chiffrement) tel que TLS
* Un manque de vérification la présence du chiffrement bout en bout
* L'usage des clés cryptographiques faibles ou générées par défaut
* L'utilisation de fonctions de hashage dépassée tel que MD1 ou SHA1


### Mauvais contrôle d'accès  
Selon l'OWASP le mauvais contrôle d'accès ou Broken Access Control permet à un attaquant d'avoir accès à des fonctionnalités sans en avoir les privilèges. Cette menace laisse une opportunité pour les attaquants d'escalader les privilèges du serveur.

Les vulnérabilités possibles sont dus à : 
* Au non respect du principe de privilèges moindres pour un utilisateur
* La modification de l'URL permet de bypass certaines restrictions
* La Manipulation des metadatas, comme la falsification d'un JSON Web Token (JWT), ou un cookie ou un champ caché manipulé pour élever les privilèges ou abuser de l'invalidation du JWT. (Selon l'OWASP)
* De mauvaises configurations CORS qui permet d'accéder à l'API même si les sources ne sont pas vérifiées.

### Cross Site Scripting (XSS)

Le Cross-Site Scripting (XSS) est une vulnérabilité de sécurité qui permet à un attaquant d'exécuter des scripts du côté client. Selon l'OWASP, les attaquants exploitent souvent les XSS pour voler des informations sensibles, comme les cookies de session, ou pour effectuer des actions malveillantes au nom de l'utilisateur, comme le vol de sessions ou la redirection vers des sites malveillants.


Les vulnérabilités possibles sont dus à : 
* Manque de vérification des inputs de l'utilisateur


### SQL injection

Selon l'OWASP l'injection SQL consiste à insérer ou "injecter" du code SQL malveillant dans une entrée utilisateur non filtrée. L'injection SQL peut permettre à un attaquant de manipuler la base de données, d'accéder à des données sensibles, de modifier ou de supprimer des données, ou même d'exécuter des commandes système sur le serveur. Cette vulnérabilité est l'une des plus dangereuses, car elle peut entraîner des compromissions complètes de la sécurité des applications et des bases de données.

Les vulnérabilités possibles sont dus à : 

* Les données fournies par l'utilisateur ne sont pas validées, filtrées ou refusées par l'application.
* Des données malveillantes sont utilisées dans les paramètres de recherche de l'objet de mappage relationnel (ORM) pour extraire des enregistrements sensibles supplémentaires. (selon l'OWASP)
* Des données malveillantes sont utilisées directement ou concaténées. Le SQL ou la commande contient la structure et les données malveillantes dans des requêtes dynamiques, des commandes ou des procédures stockées. (selon l'OWASP)

### Server Side Request Forgery (SSRF)

Server Side Request Forgery (SSRF) est une vulnérabilité qui permet à un attaquant de forcer le serveur à effectuer des requêtes HTTP vers des ressources arbitraires, souvent à l'insu de l'utilisateur. Les attaquants exploitent généralement SSRF pour contourner les restrictions de réseau, accéder à des ressources internes, ou effectuer des attaques en utilisant l'identité du serveur vulnérable.

Les vulnérabilités possibles sont dus à : 
* Récupération d'une ressource distante sans valider l'URL utilisateur (selon l'OWASP)

## Choix et mise en œuvre des contre-mesures pour contrer les risques

### Faille cryptographique

Pour parer cette éventualité il est important de : 
* Ne pas utiliser de protocoles d'encryption obsolètes
* Chiffrer le contenu transitant par HTTP avec du TLS (HTTPS)

### Mauvais contrôle d'accès  

Pour parer cette éventualité il est important de : 
* Retirer les opérations CRUD des utilisateurs par défaut
* Bloquer l'accès aux routes (privatiser les routes) sauf celles des routes publiques
* Alerter les admins lorsqu'il y'a des tentatives suspectes dans les logs
* Invalider les identifiants de session côté serveur après la déconnexion.
* Utiliser des tokens JWT à durée de vie courte pour minimiser les risques.

### Cross Site Scripting (XSS)

Pour parer cette éventualité il est important de : 
* Vérifier les inputs des utilisateurs et ne pas accepter(filtrer) les balises HTML.


### SQL injection 

Pour parer cette éventualité il est important de : 
* Retirer les opérations CRUD des utilisateurs par défaut
* L'utilisation des Object Relational Mapping Tools (ORMs)

### Server Side Request Forgery (SSRF)

Pour parer cette éventualité il est important de : 
* Vérifier et sanitiser les inputs des utilisateurs.
* Désactiver les redirections (nous avons une SPA, le problème est réglé)

### Insecure Direct Object Reference

* Sécuriser les routes en les rendant privées par défaut
* Mise en place des firewalls

***


## Vulnérabilités et menaces (Mail)

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                               |
|-------------------------------|-------------|--------|----------------------|---------------------------------------------|
| DOS (Deni Of Service)   | Moyenne     | Fort   | Elevé                | mitigation des attaques                        |
| Spam | Fort     | Faible   | Moyen               | filtrage des mails                         |
| Phishing | Fort       | Moyen  | Elevé                | sensibilisation des utilisateurs            |
| Attaque force brute| Faible    | Fort  | Moyen                | Politiques de mot de passe forts          |
| Spoofing d'identité| Haute       | Fort   | Elevé                | SPF, DKIM, DMARC        |
| Fuites de données | Haute      | Fort   | Très élevé        | Chiffrement des données en transit et au repos|



###  Analyse des vulnérabilités et menaces (Mail):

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
- Utilisation de mots de passe faibles au sein du VPS 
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

***

## Choix et mise en œuvre des contre-mesures pour contrer les risques (DNS)


### DDOS (Déni de service) 

Pour parer cette éventualité il est important de : 
 
* Mise a jour régulière
* Filtrer et surveiller le DNS grâce a un Reverse Proxy (image docker existante)


### DNS Spoofing 

Pour parer cette éventualité il est important de : 
* Chiffrer les requête DNS grâce a DNSSEC 
* Utilisation de DNSRPZ
* Filtrer et surveiller le DNS grâce a un Reverse Proxy (image docker existante)

### Cache Poisoning  

Pour parer cette éventualité il est important de : 
* Chiffrer les requête DNS grâce a DNSSEC 
* Utilisation de DNSRPZ
* Filtrer et surveiller le DNS grâce a un Reverse Proxy (image docker existante)


### DNS Tunneling 

Pour parer cette éventualité il est important de : 
* Chiffrer les requête DNS grâce a DNSSEC 
* Filtrer et surveiller le DNS grâce a un Reverse Proxy (image docker existante)


## Explication détaillé 

### DNSSEC 

Le DNSSEC est une technologie de sécurité dont le but va être de sécuriser un noms de domaine (DNS). Il protège contre les attaques de détournement DNS en ajoutant des signatures aux requête , est utile pour l'authentification des requête DNS. En utilisant DNSSEC, nous pouvons réduire les usurpation d'identité.

### Reverse Proxy 

un reverse proxy est un serveur qui se situe dans l'entreprise et a comme but de recevoir tout les requête externe , il se situe donc entre le le serveur DNS et les clients. Son but va être de filtrer les requête , si les requête lui semble bien il peut les transmettre au DNS dans le cas ou il remarque un problème il ne l'envoie pas. Il permet donc d'améliorer les performance du serveur DNS

### Mise a jour régulière

une mise a jour permet de tenir un service a jour avec ses nouvelle fonctionnalité et permet aussi de corriger certain bug.

### DNSRPZ

le DNSRPZ est un mécanisme de sécurité utilisé pour filtrer et contrôler les réponse DNS. Il permet au administrateur de bloquer les réponse grâce au règles qu'ils ont mis en place.


***
## Choix et mise en œuvre des contre-mesures pour contrer les risques (Web)

### Faille cryptographique

Pour parer cette éventualité il est important de : 
* Ne pas utiliser de protocoles d'encryption obsolètes
* Chiffrer le contenu transitant par HTTP avec du TLS (HTTPS)

### Mauvais contrôle d'accès  

Pour parer cette éventualité il est important de : 
* Retirer les opérations CRUD des utilisateurs par défaut
* Bloquer l'accès aux routes (privatiser les routes) sauf celles des routes publiques
* Alerter les admins lorsqu'il y'a des tentatives suspectes dans les logs
* Invalider les identifiants de session côté serveur après la déconnexion.
* Utiliser des tokens JWT à durée de vie courte pour minimiser les risques.

### Cross Site Scripting (XSS)

Pour parer cette éventualité il est important de : 
* Vérifier les inputs des utilisateurs et ne pas accepter(filtrer) les balises HTML.


### SQL injection 

Pour parer cette éventualité il est important de : 
* Retirer les opérations CRUD des utilisateurs par défaut
* L'utilisation des Object Relational Mapping Tools (ORMs)

### Server Side Request Forgery (SSRF)

Pour parer cette éventualité il est important de : 
* Vérifier et sanitiser les inputs des utilisateurs.
* Désactiver les redirections (nous avons une SPA, le problème est réglé)

### Insecure Direct Object Reference

* Sécuriser les routes en les rendant privées par défaut
* Mise en place des firewalls

## Gestion des risques résiduels et procédures de détection/réaction/récupération


***

## Gestion des risques résiduels et procédures de détection/réaction/récupération

###  Recovery Point Objective 

Avec les ressources ainsi que l'expériences limitées que nous avons en notre possession, il est difficile d'estimer un Recovery Point Objective puisque nous ne savons nous même pas encore ce que représente la valeur des données perdues.

###  Recovery Time Objective 

Nous allons surement mettre en place un Recovery Time Objective de 12h, cela nous laissera le temps d'énumérer les vulnérabilités, de les analyser ainsi que d'agir en conséquence pour les corriger avec le peu de personnes que nous avons en effectifs.

 
### Détections

* Mettre en place une surveillance continue pour détecter les activité suspectes.(utilisation d'un proxy)
* Analyser régulièrement les logs pour détecter toutes activité suspectes

### Réactions

* Définir un plans d'interventions de tout les rôles et responsabilité des membres de l'équipe administration pour une réactivité beaucoup plus efficace 
* Formation des équipes pour que l'ensemble des membres ai les compétences optimal pour tout type d'attaque.
* Communication optimal dans l'équipe dans les mise à jour et requête suspects.

### Récupérations 

* Utilisation de Backup sur d'autre serveur 
* Utilisation d'outils tel que Ansible pour la récupérations . (ansible peut aussi être utile pour l'automatisations de déploiement)

## Amélioration continue 

* Mise en place d'un proxy 
* Mise en place de formation pour les administrateurs
* Mise en place de sensibilisation des utilisateurs 
* Mise en place de plusieurs VPS pour les différents service
* Demande de test a des entreprise tel que Approach qui test la sécurité des service , application
