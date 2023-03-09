## 1. Identification des fonctionnalités depuis le CdC.
 - Délocalisation des services dans le cloud de l'entreprise.
 - Mise en œuvre des services conteneurisés sur l'hébergement choisi.
 - Accès aux services interne à distance (adressage, sécurisation des accès VPN,...).

## 2. Identification des besoins techniques
 - Pour répondre au besoins cité si dessus il faudra mettre en place les éléments suivants: 
   - Choix d'un fournisseur de services cloud qui prend en charge les conteneurs tels que docker.
   - Choix d'une solution d'accès à distance telles que VPN,RDP,SSH...
   - Définir qui dans Woodytoys a accès aux services à distance en interne et en externe.
   - Choix de technologie qui respecte la contrainte du développement durable.
   - Configuration de protocoles de sécurité.
   - Configuration de compte utilisateur et de politique de sécurité.
   - Tester le système d'accès à distance.
   - Optimisation du système d'accès à distance pour maximiser les performances.

## 3. Identification des choix architecturaux à poser: 
 - Discussion des alternatives possibles:
   - Hébergement mutualisé[[1]](https://www.7-dragons.com/entreprenariat/hebergement-mutualise-les-avantages-et-les-inconvenients/#Quest-ce_quun_hebergement_mutualise%E2%80%89), partage le même serveur avec plusieurs entreprises.
      - Avantages:
        - Accessible a tout type d'entreprise.
        - Tarif accessible.
        - Bon niveau de sécurité.
      - Inconvénients:
        - Adapté aux petites et moyennes entreprises (généralement juste pour leurs sites vitrine).
        - Plafond des ressources partagées limité.
        - Performances du serveur.
    - Serveur dédié[[2]](https://fr.ryte.com/wiki/Serveur_dédié#:~:text=Un%20serveur%20dédié%20offre%20généralement,disponibles%20uniquement%%2020pour%20le%20client)[[3]](https://www.gouyhost.sn/hebergement-web/serveur-dedie), est un serveur physique entièrement dédié à un seul client.
      - Avantages:
        - Mémoire peut être adapté aux performances requise.
        - Performance du serveur ajustable sans problème lors d'un projet web important.
        - Sécurité pour le locataire car aucun autre site avec une mauvaise sécurité n'affecte son site.
      - Inconvénients[[3]](https://www.gouyhost.sn/hebergement-web/serveur-dedie):
        - Coût élevé
        - Administration très complexe: nécessite de bonne compétence pour la maintenance et la sécurisation du 
         serveur.
      - Il y a aussi le serveur dédié virtuel [[4]](https://hebergement.blog/quels-sont-les-avantages-et-inconvenients-dun-serveur-dedie-virtuel/), qui est la même chose que le classique sauf qu'une machine physique est 
        partagé par plusieurs serveurs virtuel. Il porte comme inconvénients, des performances réduite dû aux nombres 
        de serveurs virtuel qui tourne sur une même machine. Le risque zero n'existe pas et est d'autant plus 
        important qu'il y a de serveurs virtuel.
    - Cloud
      - Avantages[[5]](https://www.mydral.com/les-5-avantages-de-la-migration-vers-le-cloud/#:~:text=Optimisation%20des%20coûts,de%20leur%20propre%20infrastructure%20technologique.):
        - Optimisation des coût (payer que ce que vous utilisez)
        - Amélioration de la sécurité (outil spécialisé dans la sécurité, cryptage des données)
        - Flexibilité et scalabilité :[[5]](https://www.mydral.com/les-5-avantages-de-la-migration-vers-le-cloud/#:~:text=Optimisation%20des%20coûts,de%20leur%20propre%20infrastructure%20technologique.) La migration des installations physiques vers le cloud offre une plus grande 
          réactivité de la part des entreprises, leur permettant de rester compétitives grâce à des réponses agiles 
          aux demandes du marché.
        - Adaptation facile et synchronisation (connaissances technique non nécessaire)
        - Technologie toujours à jour
      - Inconvénients [[6]](https://appmaster.io/fr/blog/avantages-des-services-geres-dans-le-cloud):
        - Facteur de prix : 
        - Temps de sauvegarde
        - Dépendance à internet (impossible de pouvoir accéder à vos bases de données si la connexion internet n'est pas 
          fonctionnelle et robuste)
 - Justification du choix posé:
   - Nous avons choisi le cloud, car il est très performent et nous ne payons que ce que nous utilisons donc un coût réduit. Le cloud 
     offre une bonne sécurité , flexibilité et les technologies utilisées sont toujours mis à jour. Grâce a la scalabilité du cloud, 
     cela permet une grande réactivité des entreprises par rapport a l'évolution du commerce.
 - Traduction du choix d'architecture en schéma réseau:

## 4. Choix des solutions d'hébergement:
  - Détermination des critères de choix en regard des besoins:
    - Prix
    - Performances
    - Respect du développement durable
    - Sécurité
    - Flexibilité
    - Outils disponible
  - Identification des solutions possibles [[8]](https://geekflare.com/fr/docker-hosting-platforms/):
    - AWS (Amazon Web Service)
    - GCP (Google Cloud Platform)
    - Azure
  - Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés: 
    - AWS:[[9]](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.) protocole RDP utiliser, accès supplémentaire aux machines Windows via l'adresse ipv6, ECR Public(Amazon Elastic 
      Containers Registry Public) offre la capacité unique de stocker, gérer, partager et déployer des images de conteneurs pour que 
      chacun puisse les découvrir et les télécharger dans le monde entier. Il y a trois plans d'auto dimensionnement des instances de 
      machines virtuelles qui sont disponible, manuel, planifié et dynamique. Amazon Auto Scaling prend en charge les trois tandis 
      qu'Azure Autoscale ne prend en charge que les mises a l'échelle automatique dynamique et planifiée. Meilleur performance a 16 
      cœur.
    - Azure:[[9]](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.)[[10]](https://kinsta.com/fr/blog/google-cloud-vs-azure/) bcp de services gratuit, Protocole RDP utiliser, accès supplémentaire via Microsoft PowerShell (uniquement 
      Windows),mondiale 
      de centre de données
    - GCP:[[9]](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.)[[10]](https://kinsta.com/fr/blog/google-cloud-vs-azure/) meilleur performance mono-cœurs, accès ssh intégré (création de clé ssh lorsque besoins), protocole RDP,réseau 
      mondiale 
      de centre de données
  - Présentation du choix et justification de la solution sélectionnée:
    - Le fournisseur de cloud AWS est le plus adapté pour ce projet.[[11]](https://aws.amazon.com/fr/sustainability/) Il favorise le développement durable, est flexible, facile 
      d'adapté selon ses besoins et a une implantation réseau dans le monde entier. AWS propose des fonctions et des performances que 
      lui seul possède telles que l'ECR Public comme expliquer plutôt , ou encore la mise a l'échelle automatique des instances 
      de machines virtuelles qui utilise les trois plans (Manuel, Planifié, Dynamique) également expliqué.
## 5. Synthèse de la solution finale et de son architecture:
 - Description de l'ensemble et identification des éléments importants de l'infrastructure:
   - Les trois sites web seront hébergés sur un cloud. Le cloud choisis est AWS qui respecte une des principales et plus importante condition qu'est le 
     développement durable. AWS propose une connexion à distance avec le protocole RDP ou l'adresse ipv6 tout en étant bien sécurisé. Comme voulu, il 
     prend en charge la conteneurisation et offre même certaine fonctionnalité a ce sujet que d'autre fournisseur ne propose pas.

## 6. Bibliographies:
 - [1] Philippe, [Hébergement mutualisé : les avantages et les inconvénients](https://www.7-dragons.com/entreprenariat/hebergement-mutualise-les-avantages-et-les-inconvenients/#Quest-ce_quun_hebergement_mutualise%E2%80%89) ,19 novembre 2021, consulté le 5 mars 2023
 - [2] [Serveur dédié](https://fr.ryte.com/wiki/Serveur_dédié#:~:text=Un%20serveur%20dédié%20offre%20généralement,disponibles%20uniquement%%2020pour%20le%20client), consulté le 6 mars 2023
 - [3] GOUYHOST,[L'hébergement dédié, un serveur tout a toi](https://www.gouyhost.sn/hebergement-web/serveur-dedie) , 2021 consulté le 6 mars 2023
 - [4] S. Meriam, [CONSEILS HEBERGEMENT & SCRIPTS WEBMASTER OPEN SOURCE](https://hebergement.blog/quels-sont-les-avantages-et-inconvenients-dun-serveur-dedie-virtuel/) , 21 octobre 2018, consulté le 6 mars 2023
 - [5] Mydral, [Les 5 avantages de la migration vers le cloud](https://www.mydral.com/les-5-avantages-de-la-migration-vers-le-cloud/#:~:text=Optimisation%20des%20coûts,de%20leur%20propre%20infrastructure%20technologique.) , 8décembre 2022, consulté le 6 mars 2023
 - [6] AppMaster, [Avantages de travailler avec des services gérés dans le cloud](https://appmaster.io/fr/blog/avantages-des-services-geres-dans-le-cloud) , 8 septembre 2022, consulté le 6 mars 2023
 - [7] [Durabilité Azure](https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#overview)
 - [8] Avi, [8 meilleures plates-formes d'hébergement Docker pour vos conteneurs](https://geekflare.com/fr/docker-hosting-platforms/) , 15 février 2023, consulté le 6 mars 2023
 - [9] E. Jones, [AWS vs Azure : Comparaison des géants du cloud computing](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.) , 11 janvier 2023, consulté le 6 mars 2023
 - [10] E. Jones, [Google Cloud vs Azure en 2023 (comparaison des géants)](https://kinsta.com/fr/blog/google-cloud-vs-azure/) , 22 novembre 2022, consulté le 6 mars 2023
 - [11] AWS, [AWS favorise des solutions de développement durable](https://aws.amazon.com/fr/sustainability/) , consulté le 6 mars 2023