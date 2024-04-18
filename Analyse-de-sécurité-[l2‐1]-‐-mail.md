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

**DOS (Deni of service)** vise à rendre un serveur de messagerie indisponible pour ses utilisateurs légitimes. L'attaquant peut procéder de différentes façon : 
- _Inondations de requêtes_ -> l'attaquant envoie une grande quantité de requêtes simultanément au serveur de messagerie pour empêcher le serveur de répondre aux requêtes légitimes.
- _Exploitation de vulnérabilités_ -> l'attaquant exploite des failles de sécurité dans le logiciel de messagerie pour causer un dysfonctionnement du serveur
- _Attaques par réflexion et amplification_ -> envoi de requêtes falsifiées qui apparaissent comme provenant de la cible réelle, réponses massives coté serveur ayant un grand impact sur celui-ci

Comment empêcher cela ? :
- installation de pare-feu
- système détection des intrusions
- Mitigation des attaques DoS
    
**Spam**

**Phishing**

**Attaque force brute**

**Spoofing d'identité**

**Fuites de données**



