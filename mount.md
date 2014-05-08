Page de manuel pour le script [mount](https://github.com/Ricain/ipexpress/blob/master/nfs/mount) alias `ipex-mount` situé dans le répertoire [nfs](https://github.com/Ricain/ipexpress/wiki/nfs).

## Usage

Ce script python sert à monter les différentes distributions disponible dans le répertoire [distrib](https://github.com/Ricain/ipexpress/wiki/distrib) et à les rendre accessible par NFS (Network File System).

## Syntaxe

Ce script ne prend aucun argument, simplement:

`# mount`

*Note: ce script a besoin d'avoir les privilèges root afin d'utiliser la commande `mount`, écrire dans le fichier `/etc/exports` et redémarrer le serveur NFS.*

## Résultat

Une fois cette commande exécuté les images (iso) des différentes distributions situé dans [distrib](https://github.com/Ricain/ipexpress/wiki/distrib) seront monté dans le répertoire `nfs/mounted`. Chacun de ces répertoire sera configuré pour être accessible sur le réseau et le serveur NFS sera redémarré.

Voir [umount](https://github.com/Ricain/ipexpress/wiki/umount) pour le résultat inverse.

## Algorithme

Le script exécutè sans erreurs va faire les étapes suivantes:

1. établir une liste des distribution dans le répertoire [distrib](https://github.com/Ricain/ipexpress/wiki/distrib)
2. établir une liste des fichiers à monter en lisant les fichiers `param.json` de chaque distribution
3. appelle la commande `mount -o loop` pour chaque distribution dans le répertoire [mounted](https://github.com/Ricain/ipexpress/tree/master/nfs/mounted)
4. inscrit le répertoire e chaque distribution dans le fichier `/etc/exports`
5. redémarre le serveur NFS

## Erreurs

En cas d’erreurs et après avoir vérifié que le script avez bien les privilèges root ou **que le script n'a pas déjà été appelé** (dans ce cas, malgré les erreurs, rien ne se passe), vérifiez que l'attribue `image` dans les fichiers `param.json` dans `distrib` contiennent le bon nom de l'image correspondant à la distribution. Il est donc fort probable que vous ayez mal installé une distribution ([installer une distribution](https://github.com/Ricain/ipexpress/wiki/Ajouter-supprimer-une-distribution)) ou que l'image soit corrompue.

*NOTE: en aucun cas une erreur sur le montage d'une distribution arrête le montage des autres.*


