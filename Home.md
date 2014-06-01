Welcome to the IPEXpress wiki!

## Tutoriels 

[Instructions d'installation](https://github.com/Ricain/ipexpress/wiki/Installation)

[Ajouter/Supprimer une distribution](https://github.com/Ricain/ipexpress/wiki/Ajouter-supprimer-une-distribution)

## Structures

![arborescence](https://raw.githubusercontent.com/S3LLL/IPEXpress/master/dev/wikimg/structure.jpg)

La racines du projet est composé des répertoire suivant:
- [boot](https://github.com/Ricain/ipexpress/wiki/boot) répertoire réserve à la construction des images bootables.
- [distrib](https://github.com/Ricain/ipexpress/wiki/distrib) répertoire contenant les distribution disponible.
- [nfs](https://github.com/Ricain/ipexpress/tree/master/nfs) répertoire contenant les éléments du serveur NFS (Network File System).
- [web](https://github.com/Ricain/ipexpress/tree/master/web) répertoire contenant les élément du serveur web.

#### Données

Les données de l'application sont stocké à deux endroit, le premier est le répertoire `distrib` en effet, c'est le dossier dans le quelle l'administrateur va placer les différent système disponible. Pour plus de détail sur comment ajout un système, suivre [ce tutoriel](https://github.com/S3LLL/IPEXpress/wiki/Ajouter-supprimer-une-distribution). Il y a également une base de donnée, mais celle ci ne comporte qu'une seul table ordinateur. Elle permet de les mémoriser avec leur adresse MAC afin de pouvoir définir une action individuelle à chaque machine.

#### Tableau de bord

Le tableau de bord permet de 

#### Le coeur de l'application


## Scripts

- [build](https://github.com/Ricain/ipexpress/wiki/build) construction des images bootables
- [mount](https://github.com/Ricain/ipexpress/wiki/mount) monter les images des distributions
- [umount](https://github.com/Ricain/ipexpress/wiki/umount) démonter les images des distribution