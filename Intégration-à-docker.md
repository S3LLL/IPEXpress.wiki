#Dépendances

Vous devez bien sûr installer docker et faire tourner son daemon : 

    sudo apt-get install docker.io

ainsi que : 

    systemctl start docker

>Notons que nous utilisons l'init systemd et que certaines des commandes cités ne fonctionnerons pas avec upstart vous devez donc avoir une version d'ubuntu ou de debian compatible systemd telle que ubuntu 15.04 ou ultérieure.

Le projet peux être intégré avec docker de manière simple. Toute fois, il existe deux solutions possibles :

#L'installation automatique : 

Il suffit simplement de télécharger et de démarrer le conteneur docker : 

    docker pull kwidz/ipexpress

Une fois le téléchargement terminé, il vous faudra vérifier que l'image est bien présente sur votre serveur : 
    
    docker images 

Si l'image est là il vous faudra maintenant configurer les ports de nfs pour que ce soit des ports statiques et non des ports alloués aléatoirement pour que docker puisse correctement rediriger les requêtes NFS en NAT entre votre serveur et les conteneurs.

Sur votre serveur éditez les fichiers /etc/confd/nfs-common.conf

    STATD_OPTS="-p 4000 -o 4001 -T 4002"

Nous utiliserons donc les ports 4000, 4001, 4002 pour notre serveur NFS (vous pouvez utiliser d'autre ports si vous le souhaitez)

Maintenant il reste encore à définir le port de rpc.mountd. Éditez le ficher /etc/conf.d/nfs-server.conf : 

    MOUNTD_OPTS="-p 4003"

Vous pouvez là aussi mettre un autre numéro de port si vous le souhaitez.

Maintenant que vous avez édité les fichiers de configuration il vous faut redémarrer les services pour recharger les fichier de configuration: 

    systemctl restart nfs-config
    systemctl restart rpcbind
    systemctl restart rpc-statd 
    systemctl restart nfs-server

Ensuite on on arrête nfs et rpcbind car il seront démarés dans le conteneur : 

    systemctl stop rpcbind
    systemctl mask rpcbind
    systemctl stop nfs-server

Veuillez bien redémarrer ces services dans cet ordre précis.
Vous pouvez vérifier que tout fonctionne et que vous utilisez les bons ports avec la commande rpcinfo -p

Maintenant que c'est fait vous allez pouvoir démarrer votre conteneur grâce à commande : 

     docker run -it -p 80:80 -p 2049:2049 -p 2049:2049/udp -p 111:111 -p 111:111/udp p 4000:4000 -p 4000:4000/udp -p 4001:4001/udp -p 4001:4001 -p 4002:4002/udp -p 4002:4002 -p 4003:4003/udp -p 4003:4003 --privileged kwidz/ipexpress bash

####Explications : 

les options -i, -t, --privileged, et -p servent respectivement à : 

* -i Entrer en mode interactif
* -t Obtenir un pseudo TTY 
* --privileged Donner plus de privilèges au conteneur (obligatoire pour l'accès au module nfs du kernel)
* -p Publier un port du conteneur (pour demander à docker de faire le lien NAT entre un port et la machine hôte)

une fois le conteneur démarré, il suffit d’exécuter les commandes suivantes pour lancer les serveurs web/mysql/nfs : 

    service apache2 start
    service mysql start
    service rpcbind start
    /opt/IPEXpress/bin/ipex-mount

De base, il y à déjà un live d'ubuntu 14.04 d'installé et de bootable en ipxe mais vous pouvez installer vous même d'autres systèmes d'exploitation en vous référant à la page [Installer une distribution](https://github.com/S3LLL/IPEXpress/wiki/Ajouter-une-distribution) de ce wiki.
Vous pouvez aussi désinstaller Ubuntu 14.04. Mais il faut penser à faire le commit de votre conteneur docker si vous voulez que vos changements soit effectifs : 

    docker commit idContainer kwidz/ipexpress

vous trouverez l'id du conteneur dans le prompt de ce conteneur ou encore en exécutant la commande : 
    
    docker ps

#La création manuelle du conteneur : 

Vous devez suivre toute la procédure précédente mais en démarrant une image minimale d'Ubuntu au lieu de l'image kwidz/ipexpress : 

    docker pull ubuntu

et

    docker run -it -p 80:80 -p 2049:2049 -p 2049:2049/udp -p 111:111 -p 111:111/udp p 4000:4000 -p 4000:4000/udp -p 4001:4001/udp -p 4001:4001 -p 4002:4002/udp -p 4002:4002 -p 4003:4003/udp -p 4003:4003 --privileged ubuntu bash

Vous devrez ensuite suivre la procédure d'installation d'ipexpress classique ([installer ipexpress](https://github.com/S3LLL/IPEXpress/wiki/Installation)) et ensuite l'installer à l'intérieur de votre conteneur.