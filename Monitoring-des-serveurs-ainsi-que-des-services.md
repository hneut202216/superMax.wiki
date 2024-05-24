## Script de Monitoring : 

Pour le script monitoring des VPS nous avons utiliser Python et Flask.

Tout d'abord nous avons reçu un Json de tout les IP des VPS des TI. Nous avons testé les vps sur différents point , si ils sont réactif , les port ouvert , le DNS , le HTTP de www de chaque groupe et le HTTPS.

Pour ce faire nous avons exécuté différentes commandes dans notre python , tel que ping ,nmap , dig et curl  

### Commande utilisé 

* ping -W 1 <ip>
* nmap --host-timeout 1s -p 80,8080,443,53 <ip>
* dig +short +timeout=1 ns.<groupe>.ephec-ti.be
* curl -s -I -w "%{http_code}\n"  http(s)://www.<groupe>.ephec-ti.be


Pour chaque commande nous avons mis un timeout de 1 seconde pour éviter que le site ne prenne trop de temps a charger.
nous avons utiliser les commande les plus adapté pour ne récupéré que le nécessaire dont nous avons besoin pour le monitoring.

<img width="926" alt="image" src="https://github.com/hneut202216/superMax/assets/147071100/b192318d-7b07-4195-ba76-65aaf4aa1319">

liens vers le code :  
https://github.com/hneut202216/superMax/tree/master/monit1
 
## Monitoring des serveurs avec Nginx Amplify, cAdvisor, Prometheus et Grafana

### Nginx Amplify

Nginx Amplify est un outil de monitoring et d'analyse pour les serveurs Nginx. Il permet de surveiller les performances, détecter les anomalies et fournir des recommandations d'optimisation.

#### Installation

En nous inscrivant sur le site, on a suivi les étapes qu'ils nous proposaient:

### Télécharger le script d'installation sur notre vps 
curl -L -O https://github.com/nginxinc/nginx-amplify-agent/raw/master/packages/install.sh

### En tant que root on déclare la variable d'environnement et on exécute le script 
API_KEY='votre apikey' sh ./install.sh

### stub_status configuration

1. On change le répertoire de travail actuel pour `/etc/nginx` :
   ```bash
   cd /etc/nginx
   ```

2. On vérifie que les fichiers du répertoire `conf.d` sont automatiquement inclus dans la configuration de NGINX. Sinon, on ajoute la configuration du module `stub_status` directement dans `nginx.conf` :
   ```bash
   grep -i include\.*conf nginx.conf
   ```

3. On crée un nouveau fichier avec la configuration de `stub_status` :
   ```bash
   cat > conf.d/stub_status.conf
   ```
   Ensuite, on ajoute les lignes suivantes dans le fichier:
   ```nginx
   server {
       listen 127.0.0.1:80;
       server_name 127.0.0.1;
       location /nginx_status {
           stub_status on;
           allow 127.0.0.1;
           deny all;
       }
   }
   ```
   Ce fragment de configuration est également dispo sur GitHub.

4. On vérifie que le fichier de configuration `stub_status` a été créé avec succès :
   ```bash
   ls -la conf.d/stub_status.conf && cat conf.d/stub_status.conf
   ```

5. Redémarrage d'NGINX afin que la configuration du module `stub_status` devienne active :
   ```bash
   kill -HUP `cat /var/run/nginx.pid`
   ```

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-23%20a%CC%80%2015.14.56.png)

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-23%20a%CC%80%2015.14.47.png)

### cAdvisor

cAdvisor (Container Advisor) est un outil open-source pour le monitoring des conteneurs. Il collecte, agrège, traite et exporte les informations relatives aux conteneurs.

Vous pouvez accéder à notre page cAdvisor sur le vps avec ce lien : http://54.37.15.208:9323/containers/docker

Et celui ci pour les métriques de iziplan_app : [iziplan_app](http://54.37.15.208:9323/containers/docker/7c594bc7c4b5d45dcfc969e7422b6ed460b8887a85b7977fa03ab568fe12230d)

### Prometheus

Prometheus c'est un système de surveillance et de gestion des alertes open-source, optimisé pour le monitoring des services conteneurisés.

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2019.20.00.png)


Voici le fichier de configuration qu'on a utilisé pour prometheus:

global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'docker'
    static_configs:
      - targets: ['54.37.15.208:9323']

  - job_name: 'docker_metrics'
    static_configs:
      - targets: ['54.37.15.208:9323']
    metrics_path: '/containers/docker/7c594bc7c4b5d45dcfc969e7422b6ed460b8887a85b7977fa03ab568fe12230d'

### Grafana

Grafana est une plateforme d'analytique open-source qui permet de visualiser des métriques via des tableaux de bord personnalisables.

http://54.37.15.208:9091/d/adm3gdqd9a77kd/prometheus?orgId=1&from=now-5m&to=now&editPanel=1

Pour l'instant on a fait un query qui ramène toute les métriques en rapport avec iziplan_app qui est notre service principal déployé sur le vps.



### Assemblage des 3 dans un docker-compose

En gros résumé on utilise cAdvisor pour avoir les métriques sur chaque conteneurs, prometheus s'occuper d'envoyer ces métriques vers grafana qui s'occupera de l'affichage avec des graphiques.

**docker-compose.yml**:

services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports:
      - "9090:9090"

  grafana:
    image: grafana/grafana
    ports:
      - "9091:3000"
    volumes:
      - grafana-storage:/var/lib/grafana

  cadvisor:
    image: google/cadvisor
    ports:
      - "9323:8080"
    volumes:
#      - /var/run/docker.sock:/var/run/docker.sock
#      - /sys:/sys
#      - /var/lib/docker/:/var/lib/docker/
      - /:/rootfs:ro
      - /var/run:/var/run:ro
      - /sys:/sys:ro
      - /var/lib/docker/:/var/lib/docker:ro

volumes:
  grafana-storage:

Voici une image des métriques docker renvoyées sous leur forme en json:

![](https://github.com/hneut202216/superMax/blob/master/Capture%20d%E2%80%99e%CC%81cran%202024-05-18%20a%CC%80%2019.20.12.png)

