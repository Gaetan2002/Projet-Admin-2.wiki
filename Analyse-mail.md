# Identification des fonctionnalités et des demandes liées au service dans le cahier des charges :
> * Chaque employé doit disposer d'une adresse mail unique au format [nom.prenom@woodytoys.be](mailto:nom.prenom@woodytoys.be).
> * L'entreprise dispose déjà de deux adresses mail génériques redirigées vers la secrétaire et les commerciaux : contact@woodytoys.be et [b2b@woodytoys.be](mailto:b2b@woodytoys.be).
> * Les employés doivent pouvoir consulter et envoyer des mails à l'aide d'un client mail classique installé sur leur poste de travail, sans passer par un webmail.
> * Les employés doivent être en mesure d'accéder à leur adresse mail en déplacement ou à domicile.
# Identification des besoins techniques découlant de l'étape précédente :
> * Un serveur de messagerie utilisant les protocoles IMPA et SMTP sera nécessaire pour gérer les mails des employés.
ne infrastructure doit permettre aux employés de se connecter en local ou à l'extérieur au service mail.
> * Le cryptage (SASL) sera utilisé pour protéger les clients et les employés.
> * Des sauvegardes régulières seront mises en place.
> * Le logiciel Postfix sera utilisé pour gérer les mails des employés.
# Identification des choix architecturaux à poser :
> * L'utilisation d'un annuaire LDAP sera envisagée.
> * L'utilisation d'un serveur de messagerie dédié sera mise en place pour administrer de manière centralisée l'ensemble des boîtes mail stockées.
# Choix des solutions logicielles :
> * Microsoft Exchange Server, une solution complète et intégrée de messagerie et de collaboration conçue pour les entreprises, sera utilisée. Elle est compatible avec les protocoles IMAP et SMTP et offre de nombreuses fonctionnalités avancées telles que la gestion de calendrier, de tâches et de contacts.
> * Le client de messagerie Outlook sera installé sur les postes de travail de l'entreprise pour une utilisation avec Exchange Server. Il offre de nombreuses fonctionnalités avancées telles que la gestion de calendrier et de contacts et une intégration étroite avec les autres applications de la suite Office.
# Synthèse de la solution finale et de son architecture :
> * Installation d'Exchange Server : Exchange Server sera installé sur un serveur dédié, avec une configuration adaptée à la taille de l'entreprise. La configuration inclura également la mise en place des certificats SSL nécessaires pour sécuriser les connexions avec les clients de messagerie.
> * Configuration des comptes utilisateurs : chaque employé se verra attribuer un compte utilisateur, avec une adresse de messagerie unique au format nom.prenom@woodytoys.be. Les comptes utilisateurs seront gérés via un annuaire LDAP, qui permettra de centraliser les informations d'identification et de simplifier la gestion des utilisateurs.
> * Configuration du client Outlook : le client Outlook sera installé sur les postes de travail des employés et configuré pour se connecter au serveur Exchange Server. Les employés pourront ainsi accéder à leur messagerie électronique, à leur calendrier et à leurs contacts depuis leur poste de travail.
> * Configuration des clients de messagerie mobile : les employés pourront également accéder à leur messagerie électronique depuis des appareils mobiles, en utilisant des clients de messagerie compatibles avec les protocoles IMAP et SMTP. Des instructions seront fournies aux employés pour configurer leur client de messagerie mobile.
> * Politique de mot de passe : une politique de mot de passe stricte sera mise en place pour garantir la sécurité des comptes utilisateurs. Les employés seront tenus de créer des mots de passe robustes et de les changer régulièrement.
> * Politique de stockage : une politique de stockage sera définie pour éviter les problèmes de performance et de stockage. Des quotas de boîtes mails seront définis pour chaque employé, et des politiques d'archivage automatique seront mises en place pour déplacer les messages anciens vers des archives.
> * Politique de sauvegarde : une politique de sauvegarde régulière sera mise en place pour garantir la disponibilité des données en cas de sinistre. Les sauvegardes seront stockées sur un support externe et testées régulièrement pour s'assurer de leur intégrité.
> * En mettant en place un système de messagerie électronique basé sur Microsoft Exchange Server, l'entreprise Woody Toys pourra offrir à ses employés un service de messagerie performant, sécurisé et facile à utiliser. La configuration de ce système nécessitera l'installation d'un serveur dédié, la mise en place d'une infrastructure de messagerie compatible avec les protocoles IMAP et SMTP, et la définition de politiques de stockage et de sauvegarde adaptées à la taille de l'entreprise. Les employés pourront ainsi accéder à leur messagerie électronique depuis leur poste de travail, mais également depuis des appareils mobiles et à domicile. Cette solution offrira également des fonctionnalités avancées telles que la gestion de calendrier et de contacts, qui amélioreront la collaboration entre les employés et la productivité de l'entreprise.
***
ChatGPt a été utilisé dans la mise page de l'analyse.