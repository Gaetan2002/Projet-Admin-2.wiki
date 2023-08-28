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
La solution finale consiste à mettre en place un serveur mail interne utilisant Dovecot et Postfix pour gérer les protocoles de messagerie. Les employés pourront accéder à leurs mails via Outlook, que ce soit sur site ou à distance. Des sauvegardes régulières seront mises en place pour garantir l'intégrité des données. Cette solution offre un bon équilibre entre le contrôle, la flexibilité et le coût.

Dans le choix de l'architecture, nous avons décidé de mettre en place notre propre serveur mail, notamment pour des raisons de contrôle de la sécurité et de gestion personnalisée des utilisateurs et des boîtes mail. Cette décision a été prise après avoir considéré les avantages et inconvénients de chaque option et en se basant sur des critères clairement identifiés comme la facilité d'administration, le coût, le contrôle sur la sécurité et l'évolutivité.

# 6. Bibliographie :
1. Dovecot. Disponible à : https://www.dovecot.org/. Consulté le 3 juin 2023.
2. Postfix. Disponible à : https://www.postfix.org/. Consulté le 3 juin 2023.
3. TechTarget, Definition of SMTP. Disponible à : https://www.techtarget.com/whatis/definition/SMTP-Simple-Mail-Transfer-Protocol. Consulté le 3 juin 2023.
4. One.com, Definition of IMAP and POP3. Disponible à : https://help.one.com/hc/en-us/articles/115005594225-What-is-IMAP-and-POP3. Consulté le 3 juin 2023.