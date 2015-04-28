##Qu'es que Docker ?

Docker est une plateforme pour les développeurs et les administrateurs à mis chemin entre l'automatisation et la virtualisation système permettant de créer, exécuter et partager des applications déployables. Cette solution est en quelque sorte une forme de virtualisation mais en beaucoup plus légère car elle fonctionne sous forme de container qui utilisent le système d'exploitation de la machine hôte ![](http://www.virtu-desk.fr/medias/images/dock3.jpg) 
en effet comme nous pouvons le voir sur le schémas ci-dessus, Docker est beaucoup plus léger car il n'a pas besoin de systèmes d'exploitations pour faire tourner chaque applications. 

Une machine virtuelle pèse en moyenne 4 à 5 Go pour les machines plus légères alors qu'un container docker ne pèseras qu'environ 200Mo ou au plus lourd (c'est très rare) 2Go.

Le conteneur (container dans le langage technique de docker) est donc géré à 100% par la docker engine. En effet Docker fonctionne sous forme de daemon qui crée une interface réseau virtuelle avec tout un sous réseau à l'intérieur de votre serveur. Cette interface est généralement nommée Docker0 (tout le temps même).
La façon de gérer les connexion réseau est aussi très simple, il vous suffit d'indiquer que vous voulez publier votre port (on verra cela un peu plus tard).
Docker permet aussi de faire de l'automatisation de tâches notamment grâce au DOCKERFILE qui permet de lancer des commandes et de créer une image. Ce qui permet de publier un conteneur qui installera automatiquement la dernière version d'apache et mysql par exemple. 
##Comment ça fonctionne ?
#Le Docker file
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
12. WORKDIR

Qui permettent toute de déclarer un type d'instructions.
La commande ADD prends deux arguments (une source et une destination) elle copie le fichier de la source dans la destination (pour copier une image de base en ligne sur votre ordinateur local par exemple)

ADD ubuntu MaNouvelleImage

Cette commande copiera ubuntu (qui est une image de base très légère) sur la nouvelle image "MaNouvelleImage"

>Notons que lorsque docker ne trouve pas une image il vas essayer de la chercher dans le docker hub donc dans notre cas ubuntu seras téléchargé depuis docker hub.

