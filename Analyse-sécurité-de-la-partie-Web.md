# Analyse sécurité du serveur Web

## Explications:

Nous avons lancé un serveur Web sur base du logiciel Nginx. Celui ci agit comme un serveur web ainsi que reverse proxy. On lui a lié une base de données MySQL. 

On utilise des conteneurs docker pour les lancer. Le serveur web tourne sur le port 80 et 443 tandis que la base de données tourne sur le port 3306.

| Menace                           | Probabilité | Impact | Estimation du risque | Contre-mesure                                           |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|                                   
| Faille cryptographique           | Haute       | Moyen  | Elevé                | Mise à jour et sécurisation avec HTTPS                  |
| Mauvais contrôle d'accès         | Moyenne     | Fort   | Elevé                | Filtrage d'accès et isolation des services              |
| Cross site scripting (XSS)       | Faible      | Moyen  | Faible               | Mise à jour, surveillance et pare-feu adéquat           |
| Mauvaises configuration de       | Haute       | Fort   | Elevé                | Patch de sécurité, pare-feu, désactivation de service   |
| sécurité                         |             |        |                      | non utilisé                                             |
| SQL injection                    | Faible      | Moyen  | Faible               | Principe du privilège moindre, restreindre les inputs   |
|----------------------------------|-------------|--------|----------------------|---------------------------------------------------------|