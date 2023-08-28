# 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service :

* Chaque employé a besoin d'une adresse mail unique suivant le format [nom.prenom@l1-6.ephec-ti.be](mailto:nom.prenom@l1-6.ephec-ti.be).
* Les employés doivent pouvoir utiliser un client mail pour lire et envoyer des mails depuis les locaux de l'entreprise.
* Il doit être possible pour les employés de consulter leur mail à distance.
* Il y a besoin de certaines adresses mail génériques telles que [contact@l1-6.ephec-ti.be](mailto:contact@l1-6.ephec-ti.be) (qui sera redirigée vers la secrétaire) et [b2b@l1-6.ephec-ti.be](mailto:b2b@l1-6.ephec-ti.be) (qui sera redirigée vers les commerciaux).

# 2. Identification des besoins techniques découlant de l'étape précédente :
* Un serveur mail capable de gérer les adresses mail des employés et les adresses génériques, supportant les protocoles IMAP et SMTP.
* Une infrastructure pour permettre aux employés d'accéder à leur mail depuis les postes de l'entreprise, ainsi qu'en déplacement ou à domicile (par exemple, un serveur de messagerie accessible via Internet), d’où le protocole IMAP et le protocole POP3
* Des sauvegardes régulières des mails et des données pour assurer l'intégrité des données en cas de panne ou de perte de données.
* Une infrastructure permettant aux employés d'accéder à leurs mails, que ce soit sur site ou à distance.

# 3. Identification des choix architecturaux à poser :
Le principal choix architectural concerne la gestion du serveur mail : devrions-nous mettre en place notre propre serveur mail ou utiliser un service externe ? La mise en place de notre propre serveur pourrait être plus complexe en termes de mise en place et de maintenance, mais nous donnerait un contrôle total sur la sécurité. Un service externe pourrait être plus facile à mettre en place et à maintenir, mais serait probablement plus coûteux. De plus, il y a des implications sur la manière dont on gère les utilisateurs (par exemple, via des utilisateurs Unix, une base de données, un fichier, etc.) et les boîtes mail.

# 4. Choix des solutions logicielles :
Conformément à la requête du client, nous avons besoin d'une solution logicielle gérant intégralement les protocoles SMTP ainsi que POP/IMAP.
Plusieurs options sont disponibles sur le marché, mais nous avons opté pour Postfix pour la gestion du protocole SMTP et Dovecot pour les protocoles POP3 et IMAP. En outre, la combinaison Dovecot-Postfix est avantageuse grâce aux outils natifs qui facilitent leur configuration conjointe.
Parmi les alternatives à Dovecot, nous aurions pu envisager Courier Mail Server ou Cyrus IMAP. Ces deux-là constituent les principaux rivaux de Dovecot. Cependant, ils occupent une faible part de marché face à la dominance de Dovecot. En matière d'interopérabilité et de simplicité d'usage, Dovecot demeure la référence en tant que solution serveur mail.
* Un logiciel de gestion des protocoles POP/IMAP et SMTP est nécessaire. Dovecot [1] et Postfix [2] sont d'excellentes solutions car elles sont dotées d'outils qui facilitent la configuration. Postfix gère le protocole SMTP [3] et Dovecot les protocoles POP/IMAP [4].
* En ce qui concerne la sauvegarde des données, une méthode efficace consiste à utiliser des outils comme OfflineIMAP, spécialisé dans la récupération de données. Il est possible de déployer ce logiciel dans un environnement cloud via Docker, ce qui garantit une meilleure isolation et renforce ainsi la sécurité.
* Pour consulter leurs mails, les employés peuvent utiliser Outlook, qui est une solution largement utilisée et reconnue.
* Il est important de noter que tous ces logiciels sont gratuits et open-source, ce qui est un critère important pour notre organisation.

# 5. Synthèse de la solution finale et de son architecture :
* Premièrement, procédez à l'installation d'un serveur mail dans des conteneurs sur le cloud, en l'occurrence Postfix. Celui-ci gérera l'envoi des mails via le protocole SMTP, tandis que Dovecot s'occupera de la gestion des boîtes aux lettres en utilisant les protocoles POP/IMAP. Ces deux outils jouissent d'une large popularité et sont disponibles en open source.
* Après avoir installé Postfix et Dovecot, procédez à leur configuration selon vos exigences. Dans Postfix, ajustez les paramètres fondamentaux tels que le nom de domaine, les restrictions liées à l'envoi, les configurations de sécurité, entre autres. Quant à Dovecot, configurez les paramètres liés au stockage, établissez les restrictions d'accès et définissez les protocoles à mettre en œuvre, etc.
* Une fois Postfix et Dovecot paramétrés, mettez en place des comptes de messagerie pour les membres de l'équipe WoodyToys en suivant le format [nom.prenom@woodytoys.be](mailto:nom.prenom@woodytoys.be). Avec Dovecot, établissez une boîte mail associée à chaque compte utilisateur. Pensez aussi à configurer des adresses électroniques génériques telles que [contact@woodytoys.be](mailto:contact@woodytoys.be) et [b2b@woodytoys.be](mailto:b2b@woodytoys.be).
* Après la configuration des comptes de messagerie, procédez à l'installation et la configuration d'un client mail sur les postes informatiques des employés. Pour notre situation, nous utiliserons Microsoft Outlook.
* Pour conclure, instaurez un système de sauvegarde périodique des serveurs mail et des boîtes mail des utilisateurs en utilisant OfflineIMAP. Ceci garantira que les informations ne soient pas perdues en cas d'incident.

# 6. Bibliographie :
1. Dovecot. Disponible à : https://www.dovecot.org/. Consulté le 3 juin 2023.
2. Postfix. Disponible à : https://www.postfix.org/. Consulté le 3 juin 2023.
3. TechTarget, Definition of SMTP. Disponible à : https://www.techtarget.com/whatis/definition/SMTP-Simple-Mail-Transfer-Protocol. Consulté le 3 juin 2023.
4. One.com, Definition of IMAP and POP3. Disponible à : https://help.one.com/hc/en-us/articles/115005594225-What-is-IMAP-and-POP3. Consulté le 3 juin 2023.