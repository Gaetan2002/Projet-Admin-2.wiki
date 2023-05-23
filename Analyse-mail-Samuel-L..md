# 1. Identification dans le cahier des charges des fonctionnalités et demandes liée au service :

* Adresse mail unique pour chaque employé en suivant la forme [nom.prenom@l1-6.ephec-ti.be](mailto:nom.prenom@l1-6.ephec-ti.be).
* Utilisation d'un client mail afin de permettre aux employés de parcourir et d'envoyer des mails depuis les locaux de l'entrprise.
* Disponibilité aux employés de consulter leur mail en distanciel.
* Adresses mail génériques : [contact@l1-6.ephec-ti.be](mailto:contact@l1-6.ephec-ti.be) (redirigée chez la secrétaire) et [b2b@l1-6.ephec-ti.be](mailto:b2b@l1-6.ephec-ti.be) (redirigée sur les commerciaux).

***

# 2. Identification des besoins techniques découlant de l'étape précédente :

* Serveur mail utilisé pour gerer l'adresse mail des employés et des adresses générique fonctionnant avec les protocoles IMAP et SMTP.
* Backups régulières des mails et des données pour garantir l'intégrité en cas de pannes ou de pertes de données.

* Pour permettre aux employés d'accéder a leurs mails en présentiel, depuis les locaux de l'entreprise, ou en distanciel, depuis leur maison ou en déplacement, il faut une infrastructure.

***

# 3. Identification des choix architecturaux à poser :

Devrait-on mettre en place nous-même le serveur mail avec ses gestionnaires mail ou utiliser un servcice externe qui prends en charge les mails de l'entreprise ?
Si nous devions gérer nous même le serveur, c'est possiblement des difficutés en plus pour la mise en place et la maintenance alors qu'utiliser une ressource externe permettrait la mise en place et la maintenance plus facilement mais a un certain coût. Gérer notre serveur permettrait de veiller à la securité manuellement.
La première option est a privilégier pour pouvoir la conteneurisé sur le cloud.

***

# 4. Choix des solutions logicielles :

* L'utilisation d'un logiciel de gestion des protocoles POP/IMAP et SMTP a été demandé par le client.

* Dovecot [[1]](https://www.dovecot.org/) et Postfix [[2]](https://www.postfix.org/) sont, pour nous, les meilleures solutions car ces ressources ont des outils qui permettent de faciliter la configuration. Postfix serait utiliser pour le protocole SMTP [[3]](https://www.techtarget.com/whatis/definition/SMTP-Simple-Mail-Transfer-Protocol) et Dovecot pour les protocoles POP/IMAP [[4]](https://help.one.com/hc/en-us/articles/115005594225-What-is-IMAP-and-POP3). En outre, ils possèdent les outils permettant de se configurer a deux. Néanmoins, il existe d'autres soltions qui aurait pu être choisies telles que Courrier Mail. Mais pour des questions de facilité d'utilisation et de configuration entre SMTP et POP/IMAP Postfix et Dovecot restent les meilleurs outils.

* Le logicel OfflineIMAP permet d'accéder à ses mails en étant déconnecté. Il serait donc bien pratique aux employés

* Pour consulter ses mails, les employés pourront utiliser Outlook, une solution bien evidemennt simple et connue. Il en existe d'autre mais Outlook sera très bien pour la consultation de ses mails. Ils pourront donc acceder à leur mails depuis n'importe quel poste possédant une connexion à internet.

* > En conclusion, touts nos solutions sont gratuites et donc adaptées à Woodytoys. Dovecot et Postix sont open-source et offrent des outils adaptés et utiles dans la configuration d'un serveur mail.

***

# 5. Synthèse de la solution finale et de son architecture : Description de l'ensemble et identification des éléments importants de la configuration :

La solution finale proposée consiste à mettre en place un serveur mail utilisant les protocoles POP/IMAP et SMTP pour répondre aux besoins du client, Woodytoys. Les employés de l'entreprise disposeront d'une adresse mail unique au format [nom.prenom@l1-6.ephec-ti.be](mailto:nom.prenom@woddytoys.be) et pourront utiliser un client mail pour envoyer et recevoir des mails depuis les locaux de l'entreprise ainsi qu'en distanciel. Les adresses génériques, [contact@l1-6.ephec-ti.be](mailto:contact@l1-6.ephec-ti.be) et [b2b@l1-6.ephec-ti.be](mailto:b2b@l1-6.ephec-ti.be), seront redirigées vers la secrétaire et les commerciaux, respectivement.

Pour répondre à ces besoins, nous avons identifié deux choix architecturaux : la mise en place d'un serveur mail en interne ou l'utilisation d'un service externe. Nous avons opté pour la première solution afin de pouvoir la conteneuriser sur le cloud. Dovecot et Postfix ont été choisis comme solutions logicielles pour gérer les protocoles POP/IMAP et SMTP en raison de leur facilité de configuration et de leurs outils adaptés. OfflineIMAP sera également utilisé pour permettre aux employés de consulter leurs mails hors ligne. Les employés pourront utiliser Outlook pour consulter leurs mails depuis n'importe quel poste disposant d'une connexion internet.

Enfin, des backups réguliers des mails et des données seront effectués pour garantir l'intégrité des données en cas de pannes ou de pertes de données. L'ensemble de cette configuration permettra à Woodytoys de disposer d'un système de messagerie efficace et fiable pour répondre à leurs besoins professionnels.

# 6. Bibliographie :
[[1] https://www.dovecot.org/](https://www.dovecot.org/)

[[2] https://www.postfix.org/](https://www.postfix.org/)

[[3] https://www.techtarget.com/whatis/definition/SMTP-Simple-Mail-Transfer-Protocol](https://www.techtarget.com/whatis/definition/SMTP-Simple-Mail-Transfer-Protocol)

[[4] https://help.one.com/hc/en-us/articles/115005594225-What-is-IMAP-and-POP3](https://help.one.com/hc/en-us/articles/115005594225-What-is-IMAP-and-POP3)