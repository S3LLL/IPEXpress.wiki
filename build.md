Page de manuel pour l’exécutable [build](https://github.com/Ricain/ipexpress/blob/master/boot/build) situé dans le répertoire [boot](https://github.com/Ricain/ipexpress/wiki/boot).

## Usage

Ce script python sert à construire les images bootables et à les copier sur un média éjectable (ex: clé USB)

## Syntaxe

`$ build cd|usb [path]`

- Le premier argument est obligatoire et peut prendre que deux valeurs: `cd` ou `usb`. Il indique à la commande pour quel type de support, on crée l'image
- Le deuxième argument est le chemin du média dans lequel on veut copier l'image créée, exemple `/dev/sdb`. Cet argument est optionnel: s'il n'est pas précisé, le script ne copiera rien.

## Résultat

Une fois le script exécuté correctement, on trouvera dans son répertoire deux fichiers:

1. `embed.ipxe` correspond au script de démarrage iPXE propre à votre projet
2. `ipxe.*` correspond à l'image bootable propre à votre projet, ce fichier peut prendre les extensions `.iso` ou  `.usb` en fonction du premier argument fournit au script.

## Algorithme

Le script se déroule en cinq étapes:

1. traitement des arguments
2. récupération des paramètres généraux
3. création du script `embed.ipxe`
4. compilation de l'image bootable
5. (optionnelle) copie de l'image dans un média avec la commande dd

## Erreurs

Liste des erreurs possibles par code d’erreurs

#### 1

Arguments manquants, voir la [rubrique syntaxe](https://github.com/Ricain/ipexpress/wiki/build#syntaxe) pour plus d'aide.

#### 2

La valeur du premier argument n'est pas bonne. Cet argument peut prendre que deux valeurs:

- cd
- usb

Voir la [rubrique syntaxe](https://github.com/Ricain/ipexpress/wiki/build#syntaxe) pour plus d'aide.

#### 3

Le fichier indiqué comme média dans le deuxième argument n'a pas été trouvé par le script. Vérifier le chemin du fichier et vérifier si le média est bien branché.

#### 4

Lecture du ficher [settings.json](https://github.com/Ricain/ipexpress/blob/master/settings.json) impossible. Vérifier les droits du fichier et vérifier si celui si est bien présent.

#### 5

Probleme lors de la création du fichier `embed.ipxe`. Cela peut être dû à des problème de droit ou tout simplement parce que le fichier [settings.json](https://github.com/Ricain/ipexpress/blob/master/settings.json) ne contient pas l’élément `web-server`.

#### 6 et 7

Problème lors de la compilation. 6 si la compilation renvoie un code d’erreur. 7 si l'erreur est renvoyée par une exception. Dans les deux cas l'image (si elle a été crée) est corrompue. 

#### 10

Simplement un `ctrl+c`.

## Note

Pour rendre une clé USB bootable, il faut copier l'image vers elle même et non vers une de ses partitions: `/dev/sdb` et non `/dev/sdb1`. Pour plus de documentation sur la compilation voir [compilation de iPXE](http://ipxe.org/download#choosing_what_to_build)