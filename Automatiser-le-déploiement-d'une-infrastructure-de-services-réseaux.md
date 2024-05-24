Le tout à été déployé sur le VPS de Vleminckx Sébastien

#DEVOPS-1 : 
Pour commencer, nous avons crée un script .sh


![Sans titreafa](https://github.com/hneut202216/superMax/assets/149938750/fe1a053d-ad13-4090-a7b6-92fb3faa93e8)


la commande `./deploy_apache.sh `permet le deploiement sur le vps d'un script bash pour automatiser le déploiement d'un service réseau 
Nous faisons attention à bien mettre à jour le système avant de le déployer pour éviter les problèmes

Après avoir installer nginx, nous lancons et activons nginx grâce à la commande `systemctl start` et `systemctl enable`

Ensuite, Nous autorisons dans le pare-feu préalablement installé sur le vps (ufw) le trafic de nginx

Enfin, nous vérifions le status pour être sur que le serveur soit bien lancé.

Voici une image du résultat après le lancement de celui-ci : 

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/d1eb561a-c3b8-4ec3-8f67-cad4966eeb9b)

Nous pouvons facilement observer que le serveur s'est correctement lancé automatiquement


#DEVOPS-2 : 
1. Qu'est ce que terraform ?

Terraform est un outil d'infrastructure as code (IaC) qui permet dans des fichiers de configuration structurés de pouvoir manager automatiquement une infrastructure sans action manuelle.
Terraform opte pour la façon de faire dite déclarative. On déclare donc dans nos fichiers de configs l’état désiré de l'infrastructure et terraform ne va exécuter que le minimum pour arriver à l’état désiré.

![HLD](https://github.com/hneut202216/superMax/assets/149938750/cbf5c574-8b4f-48f8-92f4-0cfea2bb366a)

2. Installation de terraform

`sudo apt install wget unzip -y` intalle unzip qui permettra par la suite d'unzipper le fichier terraform

`wget https://releases.hashicorp.com/terraform/1.0.9/terraform_1.0.9_linux_amd64.zip` Nous allons rechercher le fichier terraform sur le web en format zip

`unzip terraform_1.0.9_linux_amd64.zip` Nous unzippons le fichier

`sudo mv terraform /usr/local/bin/` Nous déplacons ensuite le fichier terraform dans /usr/local/bin ce qui permet de rendre l'exécutable accessible globalement ainsi que pour mieux gérer les droits d'accès privilégiés

3. Création du fichier de configuration nécessaire pour provisionner une instance sur un serveur cloud

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/b8a7404f-0ed3-4609-9d36-d74b9471a87a)

* Provider permet de spécifier vers quelle société de cloud nous nous dirigons
* La région spécifie la région en lien avec l'AMI du cloud
* L'AMI représente l'image que le provider va utiliser 

      Attention, il faut spécifier le bon AMI, nous pouvons retrouver les AMIs disponible publiquement sur ce lien : 

      https://eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Images:visibility=public-images
* L'instance type permet de spécifier une instance de modèle avec certaines performances. 

      Ici, T3.micro est une instance qui offre un équilibre entre les ressources de calcul, de mémoire et de réseau.

* Le tag permet de spécifier le nom de notre image (AMI)

4. Ajout des credentials du compte AWS au vps

`export AWS_ACCESS_KEY_ID="..."`
`export AWS_SECRET_ACCESS_KEY="..."`

5. Lancemement de terraform 

`terraform init`
`terraform apply`

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/f8aa8d7e-9cce-48f7-aaf7-561b79711fa7)

Notre service cloud à bien été déployé grâce à terraform !
![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/85b22321-446b-4102-a4a0-bb4f517e6838)

#DEVOPS-3 : 
1. Ansible c'est quoi ? 
Ansible est une plateforme de gestion de la configuration qui automatise le stockage, les serveurs et la mise en réseau. Les tâches manuelles complexes deviennent reproductibles et sont moins vulnérables aux erreurs.
Dans le cadre de notre exemple d'utilisation d'Ansible dans le vps, nous allons simplement mettre en place un service apache2 tout en s'assurant que le service NGINX crée préalablement avec le script en devops 1 soit bien fermé 

![schema_methodePlaybook](https://github.com/hneut202216/superMax/assets/149938750/be84a470-1e17-4fca-8386-6f0b58add7dc)

Nous ne mettrons dans le cadre de cet exemple pas en place un inventaire.

2. Installation de ansible : 

`sudo apt install ansible -y`

3. Configuration d'un fichier playbook pour le vps 

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/c4016077-658b-4697-8abc-a769faaf43aa)

* `- hosts: localhost` définit les hôtes sur lesquels les tâches doivent être exécutées
* `become: yes` indique que les tâches doivent être exécutées avec des privilèges élevés (root)
* `tasks:` permet de lancer la liste des tâches qui seront exécutés
* `service:` Permet d'utiliser le module service pour gérer directement le service
* `state:` Permet de définir dans quel état nous souhaitons avoir le(s) service(s)
* `register: apache2_status` permet d'enregistrer la variable apache2_status pour l'utiliser par la suite et l'afficher
* `debug:` permet simplement d'afficher des informations

4. Lancement de la configuration mise dans le playbook grâce à Ansible : 

`ansible-playbook playbook.yml --ask-become-pass`

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/6650b223-ec21-4ec1-8dfe-9af1f7d019ab)

Nous pouvons observer sur cette image différentes couleur. En effet, ansible fonctionne d'une certaine manière, lors du passage du script, si la fonctionnalité est deja implémentée, ansible ne fera rien et passera simplement à la suite (affichera donc en vert l'état), si Ansible modifie alors quelques chose dans la fonctionnalité qu'il parcourt, alors il affichera en orange pour signaler le changement.

Nous pouvons vérifier le résultat en faisons simplement `curl localhost` 

Effectivement pour la démonstration, nous avons déployer apache2 en localhost donc nous n'avons pas accès directement en ligne .
Voici une image du résultat : 

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/ff798cf4-b5e5-40e2-9c92-1dc4b3b59b45)

#DEVOPS-4 : 

Docker swarm a été fait sur le vps de WEILI
