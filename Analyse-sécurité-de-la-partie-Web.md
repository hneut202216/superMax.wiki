# Analyse sécurité du serveur Web

## Identification du bien 

Nous avons lancé un serveur Web sur base du logiciel Nginx. Celui ci agit comme un serveur web ainsi que reverse proxy. On lui a lié une base de données MySQL. 

On utilise des conteneurs docker pour les lancer. Le serveur web tourne sur le port 80 et 443 tandis que la base de données tourne sur le port 3306, cependant les requêtes HTTP sont redirigés vers le port 443.

## Vulnérabilités et menaces

| Menace                           | Probabilité | Impact | Estimation du risque | Contre-mesure                                           |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|                                   
| Faille cryptographique           | Haute       | Moyen  | Elevé                | Mise à jour et sécurisation avec HTTPS                  |
| Mauvais contrôle d'accès         | Moyenne     | Fort   | Elevé                | Filtrage d'accès et isolation des services              |
| Cross site scripting (XSS)       | Faible      | Faible | Faible               | Mise à jour, surveillance et pare-feu adéquat           |
| SQL injection                    | Faible      | Elevé  | Moyen                | Principe du privilège moindre, restreindre les inputs   |
| Server Side Request Forgery      | Faible      | Elevé  | Moyen                | Mettre en place une DMZ, firewall                       |
| Insecure Direct Object Reference | Faible      | Moyen  | Moyen                | Firewall, sécurisation API                              |            

## Analyse des vulnérabilités et menaces:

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

## Gestion des risques résiduels et procédures de détection/réaction/récupération

### Risques résiduels:

###  Recovery Point Objective 
Avec les ressources ainsi que l'expériences limitées que nous avons en notre possession il est difficile d'estimer un Recovery Point Objective puisque nous ne savons nous même pas encore ce que représente la valeur des données perdues.

###  Recovery Time Objective 
Nous allons surement mettre en place un Recovery Time Objective de 12h, cela nous laissera le temps d'énumérer les vulnérabilités ainsi que d'agir en conséquence pour les corriger.


## Amélioration continue