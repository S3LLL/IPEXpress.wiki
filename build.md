# build

Page de manuel pour l’exécutable [build](https://github.com/Ricain/ipexpress/blob/master/boot/build)

## Usage

Ce script python sert a construire les images bootables et a les copier sur un média éjectable (ex: clé USB)

## Syntaxe

`$ build cd|usb [path]`

- Le premier argument est obligatoire et peut prendre que deux valeurs: `cd` ou `usb`. Il indique à la commande pour quelle type de support on crée l'image
- Le deuxième argument est le chemin du média dans le quel on veut copier l'image crée, exemple `/dev/sdb`. Cet argument est optionnelle: si il n'est pas précisé, le script ne copiera rien.

## Résultat

Une fois le script exécuté correctement, on trouvera dans son répertoire deux fichiers:

1. `embed.ipxe` correspond au script de démarrage iPXE propre à votre projet
2. `ipxe.*` correspond à l'image bootable propre à votre projet, ce fichier peut prendre les extensions `.iso` ou  `.usb` en fonction du premier argument fournit au script.

## Erreurs

Liste des erreurs possible par code d’erreurs

### 1

Arguments manquant, voir la rubrique syntaxe pour plus d'aide

### 2

La valeur du premier argument n'est pas bonne. Cet argument peut prendre que deux valeur:

- cd
- usb

Voir rubrique syntaxe pour plus d'aide.


## Algorithme

Le script se déroule en cinq étapes:

1. traitement des arguments
2. récupération des paramètres généraux
3. création du script `embed.ipxe`
4. compilation de l'image bootable
5. (optionnelle) copie de l'image dans un média

## Note

Pour rendre une clé USB bootable, il faut copier l'image vers elle même et non une de ses partition: `/dev/sdb` et non `/dev/sdb1`. Pour plus de documentation sur la compilation voir [compilation de iPXE](http://ipxe.org/download#choosing_what_to_build)