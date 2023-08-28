## 1. Identification des fonctionnalités depuis le CdC.
 - Délocalisation des services dans le cloud de l'entreprise.
 - Mise en œuvre des services conteneurisés sur l'hébergement choisi.
 - Accès aux services interne à distance (adressage, sécurisation des accès VPN,...).
 - Plateforme en ligne d'exposition accessible depuis l'extérieur.
 - Plateforme numérique B2B destinée aux partenaires de Woodytoys.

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
 - Discussion des alternatives possibles pour les différents type de réseau Docker [[1]](https://docs.rocheralexandre.com/docker/reseauDocker/) [[2]](https://devopssec.fr/article/fonctionnement-manipulation-reseau-docker):
   - Le driver bridge:
     - Il est présent sur tous les hôtes Docker par défaut. Les conteneurs qui utilisent ce driver peuvent communiquer entre eux mais 
       ne sont pas accessible depuis l'extérieur sauf si un mappage de port est mis en place. Il est très utiliser poour les 
       application web.
   - Le driver none:
     - Il interdit toute communication interne et externe avec notre conteneur car notre conteneur ne possèdera pas d'interface 
       réseau a l'exception de l'interface loopback.
   - Le driver host:
     - Permet aux conteneurs d'utiliser la même interface que l'hôte et supprime l'isolation réseau entre les conteneurs. Il seront 
       par défaut accessible de l'extérieur et prendra donc l'IP de notre machine hôte.
   - Le driver overlay:
     - Permet une mise en réseau multi-hôte native en créant un réeseau distribué entre plusieurs hôtes possédant le moteur 
       Docker. Docker gère de manière transparente le routage de chaque paquet vers le bon hôte, depuis le bon hôte et le bon 
       conteneur.
   - Le driver mcvlan:
     - Utile si l'on veut que des applications soient directement connectées au réseau physique car il permet d'attribuer une adresse 
       MAC à un conteneur si qui le fait apparaitre comme périphérique physique sur notre réseau. Le moteur Docker route le trafic 
       vers les conteneurs en fonction de leurs adresses MAC.
  - Discussion des alternatives possibles pour les différents services cloud [[5]](https://www.bouyguestelecom-entreprises.fr/bblog/service-cloud-quels-sont-les-differents-services-cloud/):
     - Le services cloud IaaS (Infrastructure as a Service):
       - Il consiste pour le fournisseur à gérer l'ensemble de notre infrastructure cloud c'est a dire le réseau, les serveurs, la 
         virtualisation, le stockage des données ainsi que de la maintenance et de l’évolution des matériels et logiciels. 
         L'utilisateur peut y accéder via une API ou tableau de bord. C'est a l'utilisateur de gérer les applications du service 
         cloud et de la solution middleware. L'utilisateur peut avoir autant de stockage et de puissance de calcul qu'il le désire. 
     - Le services cloud PaaS (Plateform as a Service):
       - Il inclut l'ensemble des services du IaaS mais fournit également toutes les applications middleware. Presque tout est géré 
         par un prestataire de service externe: le matériel, le réseau, les disques durs, le serveur web et le système 
         d’exploitation. L'utilisateur doit seulement gérer les application exécutées sur la plateforme et les données liées aux 
         application.
     - Le services cloud SaaS (Software as a Service):
       - Solution simple et moins couteuse, il permet d'accéder aux logiciels et aux application via internet et offre a l'utilisateur 
         une application intégralement gérée par un prestataire de service cloud. Celui-ci assure la gestion des applications 
         (généralement web ou mobile). Il nécessite aucune installation, maintenance, gestion de matériel ou l'évolution des 
         versions.
     - Le services cloud CaaS [[3]](https://www.redhat.com/fr/topics/cloud-computing/what-is-caas):
       - Permet la gestion et le déploiement des applications basée sur les conteneurs. Le fournisseur met à disposition le 
         Framework, ou la plateforme d'orchestration, qui permet de déployer et gérer les conteneurs. C'est cette orchestration qui 
         permet l'automatisation des fonctions informatiques clés. Aide particulièrement les développeur à créer des application 
         conteneurisées plus sécurisées et évolutives. Possibilité d'acheter seulement les ressources nécessaire et donc économiser 
         et gagner en efficacité  
     - Le services cloud FaaS (Function-as-a-Service) [[4]](https://www.redhat.com/fr/topics/cloud-native-apps/what-is-faas):
       - Permet au développeur de créer, de calculer, d'exécuter et de gérer des packets d'application en tant que foncitons, sans 
         avoir a assurer la maintenance de leur propre infrastructure. Le FaaS est un modèle d'exécution basé 
         sur les événements qui s'exécute dans des conteneurs stateless [[6]](https://www.redhat.com/fr/topics/cloud-native-apps/stateful-vs-stateless). Les fonctions proposées « as-a-Service » gèrent les états et la 
         logique côté serveur grâce à des services assurés par un fournisseur.
 
 - Justification du choix posé:
   - Nous avons choisis différent type de réseau Docker. D'abord nous avons le driver bridge qui nous sera utile pour les différents 
     site web car les conteneurs d'un réseau de pont (bridge) sont capables de communiquer les uns avec les autres et avec l'hôte, ce 
     qui est idéal pour les applications web qui nécessitent une interaction avec l'utilisateur. 

     Comme second choix, nous avons le driver overlay qui est utilisé pour connecter des conteneurs qui s'exécutent sur différents 
     hôtes Docker. Dans notre cas cela sera utile pour séparé les différents accès aux différents services.

     Pour finir, nous allons utilisé Docker Nginx [[12]](https://www.data-transitionnumerique.com/docker-tuto-complet/)[[17]](https://www.nginx.com/solutions/cloud/) qui est un 
     logiciel qui peut prendre plusieurs rôles. il peut être un serveur proxy 
     inverse, un serveur web, un cache HTTP, un proxy de messagerie et un équilibreur de charge sur lequel plusieurs serveurs web 
     s’appuient. Il permet de développer des applications web et de les héberger, quel que soit le système d'exploitation utilisé. 
     Dans notre cas nous allons l'utiliser comme server proxy inverse pour les applications web, ce qui va améliorer les performances 
     et la sécurité du site. Vu que l'on peut spécifié que Nginx écoute les requêtes sur un port spécifique et qu'il redirige ces 
     requêtes cers le port correspondant du conteneur de l'application web, cela permet aux utilisateur d'accéder au site via un port 
     spécifique et de mieux contrôler l'accès.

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
    - AWS:[[9]](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.) 
       - protocole RDP utiliser, accès supplémentaire aux machines Windows via l'adresse ipv6, ECR Public(Amazon Elastic 
         Containers Registry Public) offre la capacité unique de stocker, gérer, partager et déployer des images de conteneurs pour 
         que chacun puisse les découvrir et les télécharger dans le monde entier. Il y a trois plans d'auto dimensionnement des 
         instances de machines virtuelles qui sont disponible, manuel, planifié et dynamique. Amazon Auto Scaling prend en charge les 
         trois tandis qu'Azure Autoscale ne prend en charge que les mises a l'échelle automatique dynamique et planifiée. Meilleur 
         performance a 16 cœur.
       - Amazon ECS (Amazon Elastic Container Service) [[13]](https://aws.amazon.com/fr/ecs/)[[16]](https://aws.amazon.com/fr/containers/) est un service d'orchestration de 
         conteneurs entièrement géré qui vous permet de déployer, de gérer et de mettre à l'échelle en toute simplicité des 
         applications conteneurisées. Il est profondément intégré au reste de la plateforme AWS afin de fournir une solution 
         sécurisée et simple d'utilisation pour l'exécution de charges de travail de conteneurs dans le cloud et désormais sur votre 
         infrastructure avec Amazon ECS Anywhere.

    - Azure:[[9]](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.)[[10]](https://kinsta.com/fr/blog/google-cloud-vs-azure/) 
       - bcp de services gratuit, Protocole RDP utiliser, accès supplémentaire via Microsoft PowerShell (uniquement Windows),mondiale 
         de centre de données.
       - AKS (Service Azure Kubernetes) [[14]](https://azure.microsoft.com/fr-ca/products/kubernetes-service/)  offre le moyen le 
         plus rapide de commencer à développer et à déployer des applications natives nuage dans Azure, dans les centres de données 
         ou à la périphérie, avec des pipelines et des protection code-à-cloud intégrés. Bénéficiez d’une gestion et d’une 
         gouvernance unifiées pour les clusters Kubernetes locaux, en périphérie et multiclouds. Interagissez avec les services Azure 
         de sécurité, d’identité, de gestion des coûts et de migration.
    - GCP:[[9]](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.)[[10]](https://kinsta.com/fr/blog/google-cloud-vs-azure/) 
       - meilleur performance mono-cœurs, accès ssh intégré (création de clé ssh lorsque besoins), protocole RDP,réseau mondiale 
         de centre de données.
       - GKE (Google Kubernetes Engine) [[15]](https://cloud.google.com/learn/what-is-kubernetes?hl=fr) s'inspirant du système de gestion de clusters interne de Google appelé [Borg] 
         (https://research.google.com/pubs/pub43438.html?hl=fr), Kubernetes simplifie tout ce qui est associé au déploiement et à la 
         gestion de votre application. Kubernetes permet l'automatisation de l'orchestration de conteneurs, qui améliore votre 
         fiabilité et réduit le temps de traitement ainsi que les ressources attribuées aux opérations quotidiennes.
  - Présentation du choix et justification de la solution sélectionnée:
    - Le fournisseur de cloud AWS est le plus adapté pour ce projet.[[11]](https://aws.amazon.com/fr/sustainability/) Il favorise le 
      développement durable [[19]](https://aws.amazon.com/fr/sustainability/), est flexible, facile d'adapté selon ses besoins et a une implantation réseau dans le monde entier. AWS 
      propose des fonctions et des performances que lui seul possède telles que l'ECR Public comme expliquer plutôt , ou encore la 
      mise a l'échelle automatique des instances de machines virtuelles qui utilise les trois plans (Manuel, Planifié, Dynamique) 
      également expliqué. En plus de cela AWS propose un service spéciale sur la conteneurisation qui est Amazon ECS qui permet la 
      gestion des conteneurs de façon personnalisable ce qui est important dans le cas de WoodyToys.
## 5. Synthèse de la solution finale et de son architecture:
 - Description de l'ensemble et identification des éléments importants de l'infrastructure:
   - Les trois sites web seront hébergés sur un cloud. Le cloud choisis est AWS qui respecte une des principales et plus importante 
     condition qu'est le développement durable. AWS propose une connexion à distance avec le protocole RDP ou l'adresse ipv6 tout en 
     étant bien sécurisé. Comme voulu, il prend en charge la conteneurisation avec Amazon ECS et offre même certaine fonctionnalité a 
     ce sujet que d'autre fournisseur ne propose pas. AWS est largement suffisant au niveau des performances même au dessus de ce qui 
     est nécessaire pour WoodyToys mais pas inutile car en cas d'évolution de la société celle-ci sera déjà préparé.

## 6. Bibliographies:
 - [1] [Reseau dans docker](https://docs.rocheralexandre.com/docker/reseauDocker/)
 - [2] [Fonctionnement et manipulation du réseau dans Docker](https://devopssec.fr/article/fonctionnement-manipulation-reseau-docker)
 - [3] [Le CaaS, qu'est-ce que c'est ?](https://www.redhat.com/fr/topics/cloud-computing/what-is-caas)
 - [4] [Le FaaS, qu'est-ce que c'est ?](https://www.redhat.com/fr/topics/cloud-native-apps/what-is-faas)
 - [5] [SERVICE CLOUD : QUELS SONT LES DIFFÉRENTS SERVICES CLOUD ?](https://www.bouyguestelecom-entreprises.fr/bblog/service-cloud-quels-sont-les-differents-services-cloud/)
 - [6] [Stateful et stateless : quelle est la différence ?](https://www.redhat.com/fr/topics/cloud-native-apps/stateful-vs-stateless)
 - [7] [Durabilité Azure](https://azure.microsoft.com/fr-fr/explore/global-infrastructure/sustainability/#overview)
 - [8] Avi, [8 meilleures plates-formes d'hébergement Docker pour vos conteneurs](https://geekflare.com/fr/docker-hosting-platforms/) , 15 février 2023, consulté le 6 mars 2023
 - [9] E. Jones, [AWS vs Azure : Comparaison des géants du cloud computing](https://kinsta.com/fr/blog/aws-vs-azure/#:~:text=Elles%20diffèrent%20légèrement%20en%20ce,et%20son%20gestionnaire%20de%20session.) , 11 janvier 2023, consulté le 6 mars 2023
 - [10] E. Jones, [Google Cloud vs Azure en 2023 (comparaison des géants)](https://kinsta.com/fr/blog/google-cloud-vs-azure/) , 22 novembre 2022, consulté le 6 mars 2023
 - [11] AWS, [AWS favorise des solutions de développement durable](https://aws.amazon.com/fr/sustainability/) , consulté le 6 mars 2023
 - [12] [Docker : Maîtrisez la conteneurisation applicative de A à Z [Guide ultime]](https://www.data-transitionnumerique.com/docker-tuto-complet/)
 - [13] [Amazon Elastic Container Service (Amazon ECS)](https://aws.amazon.com/fr/ecs/)
 - [14] [Service Azure Kubernetes (AKS)](https://azure.microsoft.com/fr-ca/products/kubernetes-service/)
 - [15] [Qu'est-ce que Kubernetes ?](https://cloud.google.com/learn/what-is-kubernetes?hl=fr)
 - [16] [Conteneurs chez AWS](https://aws.amazon.com/fr/containers/)
 - [17] [Multi-Cloud Application Delivery](https://www.nginx.com/solutions/cloud/)
 - [18] [NGINX on AWS](https://www.nginx.com/partners/amazon-web-services/)
 - [19] [AWS favorise des solutions de développement durable](https://aws.amazon.com/fr/sustainability/)