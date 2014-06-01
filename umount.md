Page de manuel pour le script [umount](https://github.com/Ricain/ipexpress/blob/master/nfs/umount) alias `ipex-umount` situé dans le répertoire [nfs](https://github.com/Ricain/ipexpress/wiki/nfs).

## Usage

Ce script sert uniquement à démonter les distributions se situant dans le répertoire `monted` et fait donc l'inverse de [mount](https://github.com/Ricain/ipexpress/wiki/mount).

Voir [mount](https://github.com/Ricain/ipexpress/wiki/mount) pour le résultat inverse.

## Syntaxe

Ce script ne prend aucun argument, simplement:

`# umount`

*NOTE: ce script a besoin des privilèges root pour appeler la commande `mount`, éditer le ficher `/etc/exports` et pour redémarrer le serveur NFS.

## Résultat

Un fois la commande exécutée correctement, les dossiers des distributions dans `mounted` sont démontés et supprimés. Le fichier `/etc/exports` sera purgé des configurations concernant les distributions précédemment démontées et le serveur NFS sera redémarré.

## Algorithme

Le script va parcourir le dossier `nfs/mounted` et pour chaque répertoire trouvé, va:

1. appeler la commande `umount -l`
2. supprimer le répertoire
3. supprimer son inscription dans le fichier `/etc/exports`

Une fois ces étapes effectuées, le serveur NFS est redémarré.