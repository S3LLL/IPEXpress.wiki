Page de manuel pour le script [mount](https://github.com/Ricain/ipexpress/blob/master/nfs/mount) alias `ipex-mount` situé dans le répertoire [nfs](https://github.com/Ricain/ipexpress/wiki/nfs).

## Usage

Ce script python sert à monter les différentes distributions disponibles dans le répertoire [distrib](https://github.com/Ricain/ipexpress/wiki/distrib) et à les rendre accessibles par NFS (Network File System).

Voir [umount](https://github.com/Ricain/ipexpress/wiki/umount) pour le résultat inverse.

## Syntaxe

Ce script ne prend aucun argument, simplement:

`# mount`

*Note: ce script a besoin d'avoir les privilèges root afin d'utiliser la commande `mount`, écrire dans le fichier `/etc/exports` et redémarrer le serveur NFS.*

## Résultat

Une fois cette commande exécutée, les images (iso) des différentes distributions situées dans [distrib](https://github.com/Ricain/ipexpress/wiki/distrib) seront montées dans le répertoire `nfs/mounted`. Chacun de ces répertoires sera configuré pour être accessible sur le réseau et le serveur NFS sera redémarré.

## Algorithme

Le script exécuté sans erreur va faire les étapes suivantes:

1. établir une liste des distributions dans le répertoire [distrib](https://github.com/Ricain/ipexpress/wiki/distrib)
2. établir une liste des fichiers à monter en lisant les fichiers `param.json` de chaque distribution
3. appeller la commande `mount -o loop` pour chaque distribution dans le répertoire [mounted](https://github.com/Ricain/ipexpress/tree/master/nfs/mounted)
4. inscrire le répertoire de chaque distribution dans le fichier `/etc/exports`
5. redémarrer le serveur NFS

## Erreurs

En cas d’erreurs et après avoir vérifié que le script possède bien les privilèges root ou **que le script n'a pas déjà été appelé** (dans ce cas, malgré les erreurs, rien ne se passe), vérifiez que l'attribut `image` dans les fichiers `param.json` dans `distrib` contienne le bon nom de l'image correspondante à la distribution. Il est donc fort probable que vous ayez mal installé une distribution ([installer une distribution](https://github.com/Ricain/ipexpress/wiki/Ajouter-supprimer-une-distribution)) ou que l'image soit corrompue.

*NOTE: en aucun cas une erreur sur le montage d'une distribution arrête le montage des autres.*


