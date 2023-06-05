
![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/8cdf4f83-9caf-4817-8f6e-5db254cd74e4)

# Mail intranet : 
Est disponible dans la sz.
Pour utiliser le service mail, il suffit d'utiliser la commande 'mutt' pour envoyer des mails. Il existe egalement le mail b2b and contact.
Dockerfile : 
![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/46c7e749-14e3-47bb-bd02-512a2e2cedc8)

# MySQL : 
Est accédé par le serveur web qui se trouve dans la dmz.
# Résolveur et SOA : 
Connait toutes les machines de la secure zone et lorsqu'il ne connait pas un record, il envoit la requête au soa de la dmz. Il a donc accès a internet en passant par le soa de la dmz.