# Analyse WEB - Woodytoys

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


## 3. Identification des choix architecturaux à poser :

### 3.1. Discussion des alternatives possibles :

- Pour le site vitrine, il est possible d'utiliser un générateur de site statique pour améliorer les performances
- Pour les sites b2b et ERP, il est possible d'utiliser un CMS (Content Management System) pour faciliter la gestion du contenu
- Pour la base de données commune, il est possible d'utiliser un système de gestion de base de données différent de MySQL, tel que PostgreSQL ou Oracle

### 3.2. Justification du choix posé :

- Pour le site vitrine, nous recommandons d'utiliser un générateur de site statique car il améliore les performances, réduit les coûts d'hébergement et est plus facile à maintenir.
- Pour les sites b2b et ERP, nous recommandons d'utiliser un CMS car il facilite la gestion du contenu et permet une personnalisation plus facile du site.
- Pour la base de données commune, nous recommandons de rester sur MySQL car il est largement utilisé et dispose d'une communauté solide pour le support. Et que le client veut explicitement que les sites b2b et ERP soient dynamiques en PHP et MySQL.


### 3.3. Traduction du choix d'architecture en schéma réseau :

![Schéma Analyse Web-1](https://user-images.githubusercontent.com/101929037/223356555-ad152ab3-b7e3-4565-8f4c-e72e73e67a8a.jpg)
> Figure 1 : Schéma architecture service web pour l’entreprise Woodytoys

Le schéma du service Web de l’entreprise Woodytoys présenté à la figure 1, montre bien qu’il y aura 3 sites distincts. On peut voir sur le schéma que le site ERP et que le site b2b sont alimentés par la même base de données.

## 4. Choix des solutions d'hébergement :
### 4.1. Détermination des critères de choix en regard des besoins :
- Coût
- Disponibilité
- Performances
- Sécurité

### 4.2. Identification des solutions possibles pour l’hébergement :

- Hébergement partagé
- Serveur dédié
- Cloud

### 4.3. Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés :

- Hébergement partagé : coût abordable, performances limitées, sécurité partagée, disponibilité moyenne [1]
- Serveur dédié : coût élevé, performances élevées, sécurité dépendante de l'administrateur système, disponibilité élevée [1]
- Cloud : coût flexible, performances élevées, sécurité élevée, disponibilité élevée [1]
### 4.4. Présentation du choix et justification de la solution sélectionnée :

Nous recommandons d'utiliser une solution d'hébergement en cloud, car elle offre des performances élevées, une sécurité élevée, une disponibilité élevée et un coût flexible. De plus, le cloud offre une grande flexibilité en matière de redimensionnement et de gestion des ressources, ce qui peut être utile pour s'adapter aux variations de trafic sur les sites web.

### 4.5 Choix du serveur web a utilisé : 

#### 4.5.1 Comparatif des serveurs web sur le marché [2] [3]

- Apache HTTP Server : c'est le serveur web le plus utilisé sur internet. Il est open source, multi-plateforme et prend en charge de nombreux modules pour une grande flexibilité.
- Nginx : c'est un serveur web rapide et léger, idéal pour les sites à fort trafic. Il est souvent utilisé comme serveur proxy inverse pour accélérer les sites web et améliorer leur sécurité.
- Microsoft IIS : c'est un serveur web propriétaire de Microsoft qui est intégré à Windows Server. Il est facile à installer et à configurer pour les développeurs .NET, mais moins flexible que Apache.
- Lighttpd : c'est un serveur web open source et léger qui est souvent utilisé pour les sites web à forte demande de contenu statique. Il est compatible avec FastCGI, SCGI, CGI et plusieurs autres protocoles.
- Caddy : c'est un serveur web moderne et facile à utiliser qui est conçu pour simplifier la configuration des sites web. Il prend en charge le protocole HTTP/2 et le chiffrement SSL automatique, ainsi que d'autres fonctionnalités utiles pour les développeurs web.

#### 4.5.2 Choix final : 


Comme le cahier des charges mentionne que les sites web existants ont été développés en PHP et MySQL, il est probable que vous utilisiez Apache HTTP Server ou Nginx car ils sont largement utilisés pour héberger des sites web PHP.

En outre, Apache et Nginx offrent également une grande flexibilité et un large éventail de fonctionnalités, ce qui est utile si vous avez besoin de personnaliser ou de configurer les paramètres du serveur en fonction des besoins de votre application.

En fin de compte, le choix du serveur web dépendra de plusieurs facteurs tels que les exigences de l'application, les compétences techniques de l'équipe de développement et les préférences personnelles.

En tenant compte de tout cela, nous proposons au client d’utiliser apache comme serveur web.

## 5. Synthèse de la solution finale et de son architecture :
Description de l'ensemble et identification des éléments importants de l'infrastructure :

Les trois sites web (site vitrine, site b2b et ERP) seront hébergés sur une plateforme de cloud.
Le site vitrine sera généré statiquement en HTML/CSS pour améliorer les performances.
Les sites b2b et ERP seront basés sur un CMS pour faciliter la gestion du contenu.
Les sites b2b et ERP utiliseront une base de données MySQL commune pour stocker les données.
Les contrôles d'accès aux sites web seront testés pour garantir la sécurité.
La solution d'hébergement en cloud sera choisie en fonction de ses avantages en termes de performances, de sécurité, de disponibilité et de coût. Et le serveur web choisi sera apache car c’est un des serveur web les plus connu ce qui veut dire que la communauté est grande et que donc le support est grand et les aides seront nombreuses. De plus Apache est fortement utilisé pour les sites contenant du PHP.

En résumé, la solution proposée pour le service web de WoodyToys consiste à utiliser un site vitrine statique en HTML/CSS, des sites b2b et ERP dynamiques en PHP/MySQL basés sur un CMS, et une base de données MySQL commune pour stocker les données. Le tout sera hébergé sur une plateforme de cloud pour assurer des performances élevées, une sécurité élevée, une disponibilité élevée et un coût flexible. Les contrôles d'accès aux sites web seront testés pour garantir la sécurité. 

Bibliographie
[1] A. Reisacher, [Hébergement web partagé, dédié, VPS, cloud : avantages et inconvénients](https://www.blogdumoderateur.com/hebergement-web-partage-dedie-vps-cloud-avantages-inconvenients/), 11 avril 2022, consulté le 5/3/2023
[2] Wikipédia, [Serveur Web](https://fr.wikipedia.org/wiki/Serveur_web), création 2006, dernière modification le 12/02/2023, consulté le 6/03/2023
[3] T. Jankov, [Nginx vs Apache : La comparaison des serveurs Web](https://kinsta.com/fr/blog/nginx-vs-apache/), 22/11/2022, consulté le 6/03/2023
