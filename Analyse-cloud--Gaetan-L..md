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
   - Hébergement mutualisé[1], partage le même serveur avec plusieurs entreprises.
      - Avantages:
        - Accessible a tout type d'entreprise.
        - Tarif accessible.
        - Bon niveau de sécurité.
      - Inconvénients:
        - Adapté aux petites et moyennes entreprises (généralement juste pour leurs sites vitrine).
        - Plafond des ressources partagées limité.
        - Performances du serveur.
    - Serveur dédié[2][3], est un serveur physique entièrement dédié à un seul client.
      - Avantages:
        - Mémoire peut être adapté aux performances requise.
        - Performance du serveur ajustable sans problème lors d'un projet web important.
        - Sécurité pour le locataire car aucun autre site avec une mauvaise sécurité n'affecte son site.
      - Inconvénients[3]:
        - Coût élevé
        - Administration très complexe: nécessite de bonne compétence pour la maintenance et la sécurisation du 
         serveur.
      - Il y a aussi le serveur dédié virtuel[4], qui est la même chose que le classique sauf qu'une machine physique est 
        partagé par plusieurs serveurs virtuel. Il porte comme inconvénients, des performances réduite dû aux nombres 
        de serveurs virtuel qui tourne sur une même machine. Le risque zero n'existe pas et est d'autant plus 
        important qu'il y a de serveurs virtuel.
    - Cloud
      - Avantages[5]:
        - Optimisation des coût (payer que ce que vous utilisez)
        - Amélioration de la sécurité (outil spécialisé dans la sécurité, cryptage des données)
        - Flexibilité et scalabilité :[5] La migration des installations physiques vers le cloud offre une plus grande 
          réactivité de la part des entreprises, leur permettant de rester compétitives grâce à des réponses agiles 
          aux demandes du marché.
        - Adaptation facile et synchronisation (connaissances technique non nécessaire)
        - Technologie toujours à jour
      - Inconvénients [6]:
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
    - Performence
    - Respect du développement durable
    - Sécurité
    - Flexibilité
    - Outils disponible
  - Identification des solutions possibles [8]:
    - AWS(Amazon Web Service)
    - GCP (Google Cloud Platform)
    - Azure
  - Classification des solutions identifiées en regard des critères, sur base d'éléments factuels référencés: 
    -
    -
    -
    -
  - Présentation du choix et justification de la solution sélectionnée:

## 6. Bibliographies:
 - [1] [Hébergement mutualisé : les avantages et les inconvénients](https://www.7-dragons.com/entreprenariat/hebergement-mutualise-les-avantages-et-les-inconvenients/#Quest-ce_quun_hebergement_mutualise%E2%80%89)
 - [2] [Serveur dédié](https://fr.ryte.com/wiki/Serveur_dédié#:~:text=Un%20serveur%20dédié%20offre%20généralement,disponibles%20uniquement%%2020pour%20le%20client)
 - [3] [L'hébergement dédié, un serveur tout a toi](https://www.gouyhost.sn/hebergement-web/serveur-dedie)
 - [4] [CONSEILS HEBERGEMENT & SCRIPTS WEBMASTER OPEN SOURCE](https://hebergement.blog/quels-sont-les-avantages-et-inconvenients-dun-serveur-dedie-virtuel/)
 - [5] [Les 5 avantages de la migration vers le cloud](https://www.mydral.com/les-5-avantages-de-la-migration-vers-le-cloud/#:~:text=Optimisation%20des%20coûts,de%20leur%20propre%20infrastructure%20technologique.)
 - [6] [Avantages de travailler avec des services gérés dans le cloud](https://appmaster.io/fr/blog/avantages-des-services-geres-dans-le-cloud)
 - [7] [Durabilité Azure](https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#overview)
 - [8] [8 meilleures plates-formes d'hébergement Docker pour vos conteneurs](https://geekflare.com/fr/docker-hosting-platforms/)