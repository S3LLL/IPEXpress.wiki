Le projet IPEXpress est organisé de la maniére suivante:

![arborescence](https://raw.githubusercontent.com/S3LLL/IPEXpress/master/dev/wikimg/structure.jpg)

## dev

Ce répertoire contient que des élément nécessaire à l'installation ou à la documentation. On y trouve surtout des fichiers de configuration d'exemple.

Pour plus d'information sur l'installation, voir [ce tutoriel](https://github.com/S3LLL/IPEXpress/wiki/Installation).

## bin

`bin` contient que des liens symbolique qui pointent vers différents scripts de l'application. Ainsi il es plus facile de rajouter ces script en temps que commande à la variable `$PATH` du système. Pour faire ça, se référer au [tutoriel d'installation](https://github.com/S3LLL/IPEXpress/wiki/Installation#6-ajouter-les-scripts-comme-commandes-optionnel)

## web

Le répertoire web contient deux répertoire: `dashboard` et `core`. On y trouve aussi quelque fichier PHP comment aux deux dossiers.

Le fichier `distrib.php` ([source](https://github.com/S3LLL/IPEXpress/blob/master/web/distrib.php)), situé dans ce répertoire, est le pivot de la partie web de l'application. En effet il contient une classe (programmation objet) qui définie une distribution et qui est utilisé à tout les niveau de l'application.

### dashboard

Dans ce répertoire on trouve les fichiers qui correspondent au tableau de bord. Ce dernier est essentiellement fait avec de l'AJAX (JavaScript). C'est également la seul interface dédié à l'administrateur que l'on trouve.

Ce dernier est accessible directement à l'adresse [http://localhost/ipexpress](http://localhost/ipexpress/dashboard) si l'[installation](https://github.com/S3LLL/IPEXpress/wiki/Installation) a été fait effectué correctement.

### core

Comme son nom l'indique, il s'agit du cœur du projet. Dans ce répertoire, on trouve les fichier PHP qui vont générer les scripts iPXE pour les envoyer à la machine client. Ainsi en fonction de la mention `boot_ordi` dans la [base de donnée](https://github.com/S3LLL/IPEXpress/wiki/Installation), le PHP va créer les instructions permettant d'afficher un menu au client, ou d’afficher un menu dans le tableau de bord à l'administrateur, ou encore de démarrer directement sur un système d'exploitation.

Si on machine démarre pour la première fois, le PHP va l'enregistrer dans la base de donnée et lui renvoyé l'action par défaut. Celle ci est définie dans le [fichier de configuration](https://github.com/S3LLL/IPEXpress/wiki/Installation#3-cr%C3%A9er-un-le-fichier-de-configuration) sous la mention `default-boot`. Pour plus d'information, sur les valeur possible pour cette mention voir la [base de donnée](https://github.com/S3LLL/IPEXpress/wiki/Mod%C3%A8le-de-donn%C3%A9es#base-de-donn%C3%A9e).

## boot

Le répertoire boot contient en module l'application iPXE. C'est dans ce répertoire que l'on va construire les images bootable et les mettre copier sur un disque amovible.

Pour plus d'information, voir la commande [build](https://github.com/S3LLL/IPEXpress/wiki/build) qui se situe dans ce répertoire.

## nfs

Le dossier nfs contient par défaut au sous répertoire vide nommé `mounted` ainsi que deux scripts [mount](https://github.com/S3LLL/IPEXpress/wiki/mount) (monter) et [umount](https://github.com/S3LLL/IPEXpress/wiki/umount) (démonter). Les noms de ces derniers fichiers rendent le fonctionnement trivial. En effet [mount](https://github.com/S3LLL/IPEXpress/wiki/mount) va monter les images des distribution situé dans `distrib` dans le répertoire `mounted` et [umount](https://github.com/S3LLL/IPEXpress/wiki/umount) les démonter. Les scripts éditent également le fichier `/etc/exports` afin de rendre `mounted` accessible par NFS. Pour plus de détails, ce référer à la documentation des deux commandes. 

## distrib

Ce répertoire contient des donnée de l'application, voir la page [modèle de donnée](https://github.com/S3LLL/IPEXpress/wiki/Mod%C3%A8le-de-donn%C3%A9es).