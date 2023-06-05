# Serveur web : 
Pour accéder au serveur web, la machine virtuel doit envoyer tout les paquets ayant le port 80 en destination dans le container du server web.

* Dockerfile :


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/f19eeb92-1fda-4039-ab52-d3bf20ce9bfb)


* Configuration du site statique : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/b1396fe1-20ba-47f5-9806-319229f45a99)
> C'est la même configuration pour les autres site en changeant correctement le nom du site. (erp ou b2b)
# Serveur mail : 
Pour accéder au serveur mail publique, la machine envoit tous les paquets ayant le port 143 et 993 vers le bon container. Il existe également les comptes par défaut b2b et contact. 
* Dockerfile : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/2eaf6bce-b4af-465e-907e-f9a0b1ea43ac)

# SOA publique : 
Le SOA publique contient tous les records de la dmz et effectue toutes les requêtes nécessaires vers Internet.
* Dockerfile : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/bc7076fb-2bd8-43b2-a888-7e8b0d13f8ee)
![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/84322108-7be0-40e3-b15a-c722bcb44fb0)
* Configuration : 


![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/1d5caba5-a796-4452-8b41-f613465cdda1)
![image](https://github.com/Gaetan2002/Projet-Admin-2/assets/92597536/af0808b8-3203-47c3-b95c-f365b2286b9c)
