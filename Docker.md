##Qu'est-ce que Docker ?

Docker est une plateforme pour les développeurs et les administrateurs à mis chemin entre l'automatisation et la virtualisation système permettant de créer, exécuter et partager des applications déployables. Cette solution est en quelque sorte une forme de virtualisation mais en beaucoup plus légère car elle fonctionne sous forme de container qui utilisent le système d'exploitation de la machine hôte ![](http://www.virtu-desk.fr/medias/images/dock3.jpg) 
en effet comme nous pouvons le voir sur le schémas ci-dessus, Docker est beaucoup plus léger car il n'a pas besoin de systèmes d'exploitations pour faire tourner chaque applications. 

Une machine virtuelle pèse en moyenne 4 à 5 Go pour les machines plus légères alors qu'un container docker ne pèseras qu'environ 200Mo ou au plus lourd (c'est très rare) 2Go.

Le conteneur (container dans le langage technique de docker) est donc géré à 100% par la docker engine. En effet Docker fonctionne sous forme de daemon qui crée une interface réseau virtuelle avec tout un sous réseau à l'intérieur de votre serveur. Cette interface est généralement nommée Docker0 (tout le temps même).
La façon de gérer les connexion réseau est aussi très simple, il vous suffit d'indiquer que vous voulez publier votre port (on verra cela un peu plus tard).
Docker permet aussi de faire de l'automatisation de tâches notamment grâce au DOCKERFILE qui permet de lancer des commandes et de créer une image. Ce qui permet de publier un conteneur qui installera automatiquement la dernière version d'apache et mysql par exemple. 
##Comment ça fonctionne ?
###Le Docker file
_Il faut savoir qu'il n'est pas nécessaire d'avoir un dockerfile pour créer des conteneurs mais celui ci permet d'automatiser les tâches de manière efficace pour créer une image._
La syntaxe du Dockerfile est plutôt simple il suffit de mettre des sections : 

1. ADD
2. CMD
3. ENTRYPOINT
4. ENV
5. EXPOSE
6. FROM
7. MAINTAINER
8. RUN
9. USER
11. VOLUME

####ADD

Qui permettent toute de déclarer un type d'instructions.
La commande ADD prends deux arguments (une source et une destination) elle copie le fichier de la source dans la destination (pour copier une image de base en ligne sur votre ordinateur local par exemple)

    ADD ubuntu MaNouvelleImage

Cette commande copiera ubuntu (qui est une image de base très légère) sur la nouvelle image "MaNouvelleImage"

>Notons que lorsque docker ne trouve pas une image il vas essayer de la chercher dans le docker hub donc dans notre cas ubuntu seras téléchargé depuis docker hub.

####CMD

CMD est utilisée pour exécuter une commande au lancement de notre container une fois celui ci construit par exemple : 

    CMD echo "bonjour"

> Ce conteneur affichera bonjour à son lancement. 
> C'est donc la commande initiale

####ENTRYPOINT

C'est aussi une commande qui s'exécute au démarrage du conteneur. Par contre, il n'y a qu'une seule commande qui s'exécute.  

####ENV

ENV sert à déclarer des variables d’environnement sous forme clé=valeur : 
    
    ENV VAR 7

####EXPOSE

Cette section est importante si vous voulez déployer une application réseau avec docker. En effet la section EXPOSE permet de dire sur quels ports va écouter le conteneur.

    EXPOSE PORT

####FROM

Cette section définit l'image de base pour commencer le processus de création de votre image.

    FROM ubuntu 

>Prendra ubuntu pour image de base

####MAINTAINER

Simplement le nom de la personne qui à créé le conteneur

MAINTAINER NomDaLauteur

####RUN

Fonctionne sous la forme RUN commande 
La commande s’exécutera lors de la création de l'image. Il faut voir docker un peu comme un programme, run s'éxécute lors de la "compilation" (la création de l'image) et CMD et ENTRYPOINT s'éxécute au démarrage du conteneur (exécution).

    RUN apt-get update

####USER 

Simplement utilisée pour définir le nom d'utilisateur qui exécute le processus 

    USER [UID]

####VOLUME 

Commande utilisée pour donner l’accès à un répertoire de votre machine hôte à votre conteneur 

    VOLUME "dir1", "dir2", "dir3".....

###Exemple de docker file minimal pour le projet IPEXpress : 

    FROM kwidz/ipexpress
    ENTRYPOINT service apache2 start; service mysql start; service rpcbind start ; /opt/ipexpress/bin/ipex-mount ; bash

Maintenant on peux créer notre image en exécutant : 

    docker build -t ipexpress .

Le -t sert à donner un nom à notre image (tag)

Puis pour démarrer notre conteneur on fait docker run -it -p 80:80 -p 2049:2049 -p 111:111/udp -p 111:111 -p 2049:2049/udp -p 40002:40002 -p 40002:40002/udp -p 4002:4002 -p 4002:4002/udp --privileged ipexpress

Nous sommes dès à présent logué dans le container. On peux donc ajouter des distributions au projet IPEXpress ou en supprimer. Chaque option -p HostPort:ContainerPort veux dire que l'on redirige le port de la machine hôte vers le port du container. pour plus d'explications rendez vous ici : [intégration à docker](https://github.com/S3LLL/IPEXpress/wiki/Int%C3%A9gration-%C3%A0-docker)
Si vous ne voulez pas/plus faire de modification vous pouvez simplement faire un ctrl+p^q ou encore ajouter un -d dans la commande de démarrage pour que le conteneur se détache tout seul.

###Sauvegarde !

Attention, si vous faites plein de modifications dans un conteneur et que vous le relancez, vous perdrez vos modifications, il ne faut pas oublier de faire un docker commit !

####Commit

Pour faire un commit il vous suffit de quitter le conteneur ctrl+d pour quitter ou ctrl+p^q pour simplement détacher 
puis un 
    docker ps 
qui vous donnera l'id (qui est aussi dans le prompt de votre conteneur) et de faire : 

    docker commit id ipexpress 

bien sûr ipexpress peut être remplacé par le nom de votre image ou un autre nom si vous voulez faire une sauvegarde dans une autre image.

####Se connecter à un conteneur : 

Pour accéder au conteneur, il suffit de l'attacher avec 
    
    docker attach identifiant

et pour le détacher, il faut faire ctrl+p^q


 
