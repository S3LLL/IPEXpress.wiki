Page de manuel pour le script [umount](https://github.com/Ricain/ipexpress/blob/master/nfs/umount) situé dans le répertoire [nfs](https://github.com/Ricain/ipexpress/wiki/nfs).

## Usage

Ce script sert uniquement à démonter les distributions se situant dans le répertoire `monted` et fait donc l'inverse de [mount](https://github.com/Ricain/ipexpress/wiki/mount).

## Syntaxe

Ce script ne prend aucun argument, simplement:

`# umount`

*NOTE: pour appeler la commande `umount` du système, le script a besoins des privilèges root.

## Résultat

Un fois la commande exécuté correctement, les les dossier des distributions dans `mounted` sont démonté et supprimé.

## Algorithme

Simplement parcoure le répertoire `mounted` et essaie de démonter tout les répertoires qu'il contient avant de les supprimer.