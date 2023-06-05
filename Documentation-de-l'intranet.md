# Mail intranet : 
Est disponible dans la sz.
Pour utiliser le service mail, il suffit d'utiliser la commande 'mutt' pour envoyer des mails. Il existe egalement le mail b2b and contact.

* Dockerfile : 

![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/46c7e749-14e3-47bb-bd02-512a2e2cedc8)


# MySQL : 
Est accédé par le serveur web qui se trouve dans la dmz.
* Dockerfile : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/82e281f4-0dd3-410a-b309-7598b6ca7c35)
* Initialisation de la db : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/c76eff06-7cef-4eca-9a45-2667259294ef)

# Résolveur et SOA : 
Connait toutes les machines de la secure zone et lorsqu'il ne connait pas un record, il envoit la requête au soa de la dmz. Il a donc accès a internet en passant par le soa de la dmz.
* Dockerfile : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/70346114-0db4-4099-828c-a1661450b6f6)
# Configuration : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/3246af89-a096-40b0-bb52-d6940b811aae)


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/426506af-a539-4b14-8812-4c56e0fe38b0)
* Configuration de zone : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/31adf08f-ffbe-4a53-b5c6-9ffafd323619)
