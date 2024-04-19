
# Analyse de Sécurité 

## Présentation du Groupe L2-1

|Prénom - Nom       |Pseudo     |
|-------------------|-----------|
|Hugo Neut          |hneut202216|
|Weili Zheng        |0ropo      |
|Sébastien Vleminckx|Sebiche09  |

## Shéma Réseaux

<img width="408" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/c32f2932-12b8-4efa-a0f3-2fe06d40693e">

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
Le serveur DNS est utiliser avec un Docker qui est ouvert sur le port 53 avec UDP/TCP (port du DNS par default). De plus il posséde aussi le port 853 qui est le port sécurisé de DNS ,pour le sécurisé il faut l'encapsulée avec TLS. le TLS est possible grâce a un certificat qui est géré pour notre DNS par Certbot.

L'utilisation de Docker ici est important , il va permettre conteneuriser notre serveur DNS . De plus il va recevoir les donnée depuis le VPS ce qu'il va permettre de pour sélectionner les différentes fichiers que nous voulons utiliser. Par exemple notre certificat proviens de notre VPS et est envoyer sur le docker a l'emplacement /etc/letsencrypt. 

## Vulnérabilités et menaces

| Menace                           | Probabilité | Impact | Estimation du risque | Contre-mesure                                           |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|  
|DDOS (Dénis de service)           |Faible       |Faible  |Faible                |Répartition des charges , Reverse Proxy                  |
|DNS Spoofing                      |Moyen        |Moyen   |Moyen                 |DNSEC , Reverse Proxy                                    |
|Cache Poisoning                   |Moyen        |Moyen   |Moyen                 |DNSEC , Reverse Proxy                                    |
|DNS Tunneling                     |Moyen        |Faible  |Moyen                 |DNSEC , Reverse Proxy                                    |



## Explication détaillé 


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


## Contre Mesure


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




## Gestion des risques résiduels et procédures de détection/réaction/récupération

la gestion des risques résiduels est important car elle permet d'assurer une sécurité et une disponibilité des services.

 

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
