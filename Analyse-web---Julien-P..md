# Analyse WEB

## 1. Identification des besoins fonctionnels depuis le CdC :

- Le site web doit permettre la vente de produits en B2B (uniquement aux revendeurs)
- Il y a trois sites web : un site vitrine, un site de vente en ligne réservé aux revendeurs, et un site de gestion interne (ERP)
- Les sites b2b et ERP sont dynamiques en PHP/MySQL et alimentés par une base de données commune
- Les contrôles d'accès aux sites web doivent être testés

## 2. Identification des besoins techniques :

Pour répondre aux besoins susmentionné, il faut que : 

- Le code source des trois sites soit préexistant
- Le site vitrine soit statique en HTML/CSS
- Les sites b2b et ERP soient dynamiques en PHP/MySQL et soient alimentés par une base de données commune
- Les sites soient hébergés en ligne

Il faut donc : 

- Avoir le code sources des trois sites
- Faire le site vitrine en HTML/CSS
- Faire les sites b2b et ERP en PHP/MySQL
- Faire une base de donnée
- Trouver comment héberger les sites et la base de données

## 3. Choix Architecturaux :
**Serveur web:**

* Apache est un serveur web open-source et gratuit, comptant parmi les plus populaires au monde. Grâce à des mises à jour régulières, il maintient sa position à l'avant-garde de la technologie. Reconnu pour sa modularité et sa simplicité d'utilisation, il offre la possibilité d'intégrer des fonctionnalités additionnelles. Sa large utilisation a engendré une documentation riche et exhaustive, rendant ainsi aisée la recherche d'exemples pratiques.
* NGINX est également un serveur web open-source, qui sert aussi de proxy inverse, et jouit d'une popularité croissante. Contrairement à Apache, NGINX est davantage optimisé pour gérer des performances élevées et traiter un volume de trafic important, même si ce n'est pas un critère primordial pour notre projet B2B. Il est compatible avec plusieurs systèmes d'exploitation, augmentant ainsi son accessibilité. Bien qu'initialement peu connu car d'origine russe, il a été traduit en anglais pour le rendre accessible à une audience mondiale.

**Serveur de base de données:**

Conformément aux exigences du client, notre choix pour le système de gestion de base de données se porte sur MySQL. Effectivement, MySQL est un système open-source largement adopté pour les applications web. Il est reconnu pour sa rapidité, sa fiabilité et sa facilité d'utilisation. Un autre avantage notable est sa compatibilité avec de nombreux langages de programmation, notamment le PHP – qui sera utilisé pour développer deux de nos sites web. De plus, il est fonctionnel sur divers systèmes d'exploitation.

## 4. Infrastructure réseau :

Pour l'infrastructure réseau de WoodyToys, il est important de déterminer les machines, les serveurs et les configurations nécessaires. La configuration réseau proposée est la suivante :


              +-------------------+
              | Serveur Web 1     |
              |                   |
              |  IP: xxx.xxx.xxx  |
              +-------------------+
                       |
                       |
                       |
              +-------------------+
              | Serveur Web 2     |
              |                   |
              |  IP: xxx.xxx.xxx  |
              +-------------------+
                       |
                       |
                       |
              +-------------------+
              | Serveur de Base   |
              | de Données        |
              |                   |
              |  IP: xxx.xxx.xxx  |
              +-------------------+

Dans cette configuration, WoodyToys utilisera deux serveurs web dédiés (Serveur Web 1 et Serveur Web 2) pour héberger les sites web, et un serveur de base de données dédié pour stocker les données utilisées par les sites. Chaque serveur aura une adresse IP unique pour faciliter la gestion et les communications.

Les détails spécifiques de configuration du réseau, tels que l'adressage IP, les sous-réseaux et les autres paramètres réseau, devront être définis en fonction des besoins et des exigences de l'entreprise.

## 5. Choix du serveur web :
### 5.1. Identification des critères de sélection :

Il est important d'identifier des critères de sélection objectifs et conformes aux besoins de WoodyToys. Voici quelques critères pertinents à considérer :

- Performance : évaluer la capacité du serveur web à gérer efficacement le trafic attendu et à fournir des temps de réponse rapides.
- Sécurité : évaluer les fonctionnalités de sécurité offertes par le serveur web, telles que le support SSL/TLS, la gestion des certificats et les pare-feu applicatifs.
- Fiabilité : prendre en compte la réputation et la stabilité du serveur web, en s'appuyant sur des retours d'expérience d'autres utilisateurs et des statistiques de disponibilité.
- Support des technologies nécessaires : vérifier si le serveur web prend en charge les technologies utilisées dans les sites web de WoodyToys, telles que PHP, MySQL, etc.
- Facilité de configuration et de gestion : évaluer la convivialité de l'interface d'administration et la facilité de configuration du serveur web.
- Évolutivité : évaluer la capacité du serveur web à s'adapter à une augmentation future des besoins de l'entreprise.



### 5.2. Collecte d'informations et analyse comparative :

Pour collecter des informations et effectuer une analyse comparative, il est recommandé de consulter des sources fiables telles que les sites web des fournisseurs, les évaluations d'experts et les retours d'expérience d'autres utilisateurs. Voici une liste de serveurs web populaires à considérer :

- Apache HTTP Server [2] : Un serveur web open source largement utilisé, offrant une grande flexibilité et une large communauté de soutien.
- Nginx [1]: Un serveur web léger et performant, adapté aux sites à fort trafic et aux architectures distribuées.
- Microsoft IIS [3] : Un serveur web développé par Microsoft, souvent utilisé avec des technologies Microsoft telles que ASP.NET.
- LiteSpeed [4] : Un serveur web haute performance, réputé pour sa rapidité et son efficacité énergétique.
En analysant ces options en fonction des critères identifiés, il est possible de créer un tableau comparatif pour faciliter la prise de décision :


| Serveur Web       | Performance | Sécurité | Fiabilité | Support des technologies | Facilité de gestion | Évolutivité | 
| ---               |     :-:     |   :-:    |    :-:    |           :-:            |          :-:        |      :-:    |
| Apache HTTP Server|     4/5	  |   3/5    |	  4/5	 |           5/5	    |          4/5	  |      4/5    |
| Nginx	            |     5/5	  |   4/5    |    4/5	 |           4/5	    |          4/5	  |      5/5    |
| Microsoft IIS	    |     3/5	  |   4/5    |    3/5	 |           3/5	    |          3/5	  |      3/5    |
| LiteSpeed	    |     5/5	  |   5/5    |    5/5	 |           4/5	    |          4/5	  |      5/5    |


### 5.3. Recommandation :

En fonction de l'analyse comparative, nous recommandons d'utiliser Nginx comme serveur web pour les sites web de WoodyToys. Nginx offre de bonnes performances, une sécurité solide, une fiabilité élevée, un bon support des technologies nécessaires, une facilité de gestion et une évolutivité élevée.


## 6. Configuration et administration :

La configuration et l'administration du serveur web Nginx peuvent être effectuées en suivant les bonnes pratiques recommandées par le fournisseur et en référençant la documentation officielle. 
Voici quelques éléments de configuration et d'administration à considérer :

- Installation et configuration de Nginx sur les serveurs web.
- Configuration des fichiers de virtual hosts pour chaque site web hébergé.
- Configuration des paramètres de sécurité, tels que l'utilisation de SSL/TLS, la gestion des certificats et la configuration des pare-feux applicatifs.
- Surveillance régulière des journaux d'accès et d'erreur pour détecter les problèmes potentiels.
- Mise à jour régulière de Nginx en installant les mises à jour de sécurité et les correctifs recommandés.
- Il est recommandé de se référer à la documentation officielle de Nginx et de consulter des ressources supplémentaires spécialisées pour obtenir des informations détaillées sur la configuration et l'administration spécifiques à Nginx.

Dans le cadre de l'administration et de la configuration des machines et des serveurs, il est important de prendre en compte les éléments suivants :
- Sélectionner des machines et des serveurs adaptés aux besoins de l'entreprise en termes de capacité, de performance et de sécurité.
- Définir les configurations matérielles telles que la quantité de mémoire RAM, la puissance du processeur, la capacité de stockage, etc.
- Mettre en place des sauvegardes régulières des données pour assurer la disponibilité et la protection des sites web.
- Prévoir un plan de reprise après sinistre pour minimiser les temps d'arrêt en cas de panne ou de catastrophe.



## 7. Bibliographie :

[1] "Nginx Documentation." Nginx, https://nginx.org/en/docs/, consulté le 25/05/2023.

[2] "Apache HTTP Server Documentation." Apache HTTP Server, https://httpd.apache.org/docs/, consulté le 25/05/2023.

[3] "Microsoft IIS Documentation." Microsoft, https://docs.microsoft.com/en-us/iis/, consulté le 25/05/2023.

[4] "LiteSpeed Web Server Documentation." LiteSpeed Technologies, https://www.litespeedtech.com/docs/, consulté le 25/05/2023.

[5] "Choosing the Right Web Server for Your Needs." DigitalOcean, https://www.digitalocean.com/community/tutorials/choosing-the-right-web-server-for-your-needs, consulté le 26/05/2023.





