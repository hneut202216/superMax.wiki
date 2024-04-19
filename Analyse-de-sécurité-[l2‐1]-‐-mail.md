# Serveur mail

***
## identification des biens à protéger

Le serveur mail, de nom mail.l2-1.ephec-ti.be, héberge plusieurs adresses mails.

## Liste des vulnérabilités et menaces pesant sur ces biens

| Menace                        | Probabilité | Impact | Estimation du risque | Contre-mesure                               |
|-------------------------------|-------------|--------|----------------------|---------------------------------------------|
| DOS (Deni Of Service)   | Moyenne     | Fort   | Elevé                | mitigation des attaques                        |
| Spam | Fort     | Faible   | Moyen               | filtrage des mails                         |
| Phishing | Fort       | Moyen  | Elevé                | sensibilisation des utilisateurs            |
| Attaque force brute| Faible    | Fort  | Moyen                | Politiques de mot de passe forts          |
| Spoofing d'identité| Haute       | Fort   | Elevé                | SPF, DKIM, DMARC        |
| Fuites de données | Haute      | Fort   | Très élevé        | Chiffrement des données en transit et au repos|

**DOS (Deni of service)** : Vise à rendre un serveur de messagerie indisponible pour ses utilisateurs légitimes. L'attaquant peut procéder de différentes façon : 
- _Inondations de requêtes_ -> l'attaquant envoie une grande quantité de requêtes simultanément au serveur de messagerie pour empêcher le serveur de répondre aux requêtes légitimes.
- _Exploitation de vulnérabilités_ -> l'attaquant exploite des failles de sécurité dans le logiciel de messagerie pour causer un dysfonctionnement du serveur
- _Attaques par réflexion et amplification_ -> envoi de requêtes falsifiées qui apparaissent comme provenant de la cible réelle, réponses massives coté serveur ayant un grand impact sur celui-ci

Comment empêcher cela ? :
- installation de pare-feu
- système détection des intrusions
- Mitigation des attaques DoS
    
**Spam**

Le spam consiste à envoyer des messages en masse à un grand nombre de destinataires sans leur consentement.

Il y a différents type de spams , certain sont des escroqueries qui consiste a envoyer un mail contenant des liens ou fichiers qui pourrait permettent d'entrer dans un système (phishing). Par la suite il y a des publicité sans importances qui viennent en masse et donc non utile.      

Comment empêcher ca ? : 

* Filtres anti-spam 
* Préventions des utilisateurs des boites mail de l2-1.ephec-ti.be
* Utiliser des adresses e-mail temporaires pour certain site 


**Phishing** : Courriers électroniques fraudleux prétendant provenir d'organisations légitimes dans le but de tromper l'utilisateurs afin de récupérer des informations sensibles tel que les mots de passe, les comptes bancaires,...

Comment empêcher ca ? : 
- Filtrage des courriers
- Surveillance du trafic
- Sensibilisation des utilisateurs
- Utilisation de solutions de sécurité avancées
- Authentification des courriers en utilisant des méthodes telles que SPF, DKIM et DMARC pour vérifier l'authenticité des courriels entrants

**Attaque force brute**

Les attaques par force brute sont des tentatives répétées visant à deviner les identifiants de connexion d'un compte. Les attaquants utilisent des logiciels , programmes informatiques pour automatiser la recherche des mots de passes des utilisateurs.


Utilisation de mots de passe forts 
Authentification à deux facteurs (2FA) 
Surveillance des tentatives de connexion suspectes 
Mise à jour des logiciels et des paramètres de sécurité 
**Spoofing d'identité**

**Fuites de données**



