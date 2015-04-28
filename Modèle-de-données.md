# Distributions

Les distributions disponibles sont considérées comme des données de l'application. En effet celles ci ne sont pas exécutées mais transmises aux clients.

Chaque système d'exploitation possède un répertoire dans le dossier `distrib`. Avoir isolé ce répertoire au même niveau que les répertoires `web` ou `nfs` permet de le rendre accessible par toute l'application. Cependant les noyaux Linux sont envoyés au client par HTTP mais ne sont pas présents dans le répertoire web. C'est pour cette raison, que dans ce dernier, on trouve un fichier `dump.php` qui permet de transférer uniquement les noyaux et les initrd de chaque distribution.

[Instruction d'ajout d'une distribution](https://github.com/S3LLL/IPEXpress/wiki/Ajouter-une-distribution)

## Initrd

Le fichier initrd est une image contenant un système minimal mais indispensable au démarrage du noyau. Il permet par la suite de charger le système central. De ce fait, il accompagne toujours le noyau. On peut trouver ces deux fichiers dans la racine du système ou dans le répertoire `/boot`. Contrairement au noyau, ce dernier change rarement de nom.

# Base de donnée

La base de donnée utilisée pour cette application est composée d'une seule table:

![MCD](https://raw.githubusercontent.com/S3LLL/IPEXpress/master/dev/wikimg/ordi.jpg)

Cette base de donnée permet de définir une action propre à chaque machine. Celle ci est mémorisée par son adresse MAC. Ainsi `boot_ordi` prend comme valeur le nom d'un système ou une des deux mentions `user` et `admin`:

- `admin`: au moment du démarrage de la machine, l'administrateur va choisir le système.
- `user`: au moment du démarrage de la machine, l'utilisateur va choisir le système.
- sinon la machine va démarrer sur le système correspondant au nom indiqué.

`os_ordi` contient le système courant de la machine sinon la mention `undefined`.

Il est important de noter que toutes les informations concernant une machine (son IP, masque réseau, OS...) sont vérifiées uniquement au moment indiqué par `last_update_ordi`.