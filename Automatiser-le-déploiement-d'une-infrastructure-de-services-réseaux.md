Le tout à été déployé sur le VPS de Vleminckx Sébastien

#DEVOPS-1 : 
Deploiement sur le vps d'un script bash pour automatiser le déploiement d'un service réseau
![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/0242640c-adbd-40b4-95f5-3a25399faf35)

#DEVOPS-2 : 
1. Installation de terraform

`sudo apt install wget unzip -y`

`wget https://releases.hashicorp.com/terraform/1.0.9/terraform_1.0.9_linux_amd64.zip`

`unzip terraform_1.0.9_linux_amd64.zip`

`sudo mv terraform /usr/local/bin/`

2. Création du fichier de configuration nécessaire pour provisionner une instance sur un serveur cloud

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/b8a7404f-0ed3-4609-9d36-d74b9471a87a)

Attention, il faut spécifier le bon AMI, nous pouvons retrouver les AMIs disponible publiquement sur ce lien : 

https://eu-north-1.console.aws.amazon.com/ec2/home?region=eu-north-1#Images:visibility=public-images

3. Ajout des credentials du compte AWS au vps

`export AWS_ACCESS_KEY_ID="..."`
`export AWS_SECRET_ACCESS_KEY="..."`

4. Lancemement de terraform 

`terraform init`
`terraform apply`

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/f8aa8d7e-9cce-48f7-aaf7-561b79711fa7)

Notre service cloud à bien été déployé grâce à terraform !
![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/85b22321-446b-4102-a4a0-bb4f517e6838)

#DEVOPS-3 : 

1. Installation de ansible : 

`sudo apt install ansible -y`

2. Configuration d'un fichier playbook pour le vps 

![Sans titre](https://github.com/hneut202216/superMax/assets/149938750/c4016077-658b-4697-8abc-a769faaf43aa)


3. Lancement de la configuration mise dans le playbook grâce à Ansible : 

`ansible-playbook playbook.yml`

#DEVOPS-4 : 

Docker swarm a été fait sur le vps de WEILLI
