Sur cette page vous trouverez les instruction pour ajouter et supprimer une distribution de l'application.

# Ajouter une distribution

#### Pré-requis

1. avoir [installé l'application](https://github.com/S3LLL/IPEXpress/wiki/Installation).
2. posséder une image bootable de la distribution a ajouter.
3. le kernel de l'application doit supporter le NFS (Network File Protocol).

Le dernier point est le plus important. Une distribution qui peut démarrer sans disque ou qui supporte le PXE remplie la condition.

Pour ce tutoriel nous utiliserons une distribution d'exemple nommé **Tux Linux** avec son image **tuxl.iso**.

#### 1. copier la distribution

Créez un répertoire au nom de la distribution dans le répertoire `distrib`.

```
# mkdir /opt/IPEXpress/distrib/tuxl
```

Une fois le répertoire crée, copiez l'image dans ce répertoire.

```
# cp /chemmin/vers/tuxl.iso /opt/IPEXpress/distrib/tuxl/
```

Avant d’exécuter la ligne ci-dessus, pensez bien à mettre le bon chemin qui pointe vers le fichier `tuxl.iso`.

#### 2. extraire le noyau linux de l'image

Le fichier initrd est un fichier qui contient les driveurs et d'autre programmes qui sont indispensable au démarrage et à l’exécution du noyau Linux 

Pour extraire le noyau et son initrd, on va tout d'abord avoir besoin de monter l'image:

```
# mkdir ~/tuxl
# mount -o loop /opt/IPEXpress/distrib/tuxl/tuxl.iso ~/tuxl
# cd ~/tuxl
```

Un fois dans ce répertoire il s'agit de chercher les deux fichiers. Ces derniers sont habituellement citué dans le même répertoire `boot`. Le noyau est est souvent appelé `vmlinuz` ou porte le nom de la distribution. Le fichier initrd ne change pas de nom, il s'agit toujours d'une image, ainsi il faut regarder pour un fichier nommé `initrd.iso`, `initrd.img`... Pour aider à les localiser on égualement regarder dans les fichiers de configuration `grub.cfg` ou `isolinux.cfg`.

Après avoir trouvé ces fichiers, copiez les dans le répertoire au nom de la distribution à coté de l'image bootable:

```
# cp ~/tuxl/chemin/vers/noyau-linux /opt/IPEXpress/distrib/tuxl/
# cp ~/tuxl/chemin/vers/initrd /opt/IPEXpress/distrib/tuxl/
```

#### 3. créer le fichier de configuration

```
# touch /opt/IPEXpress/distrib/tuxl/param.json
```
Après avoir créé le fichier avec la commande ci-dessus et l'avoir ouvert, placez le contennu suivant:

```
{
   "name"   : "NOM DU SYSTEME",
   "image"  : "IMAGE_BOOTABLE.iso",
   "kernel" : "NOYEAU",
   "initrd" : "INITRD.img",
   "args"   : "ARGUMENT DE DEMARRAGE NOYAU"
}
```

- `name` correspond au nom que les utilisateur vont voir, dans le cas de notre exemple `Tux Linux`.
- `image` le nom du fichier correspondant à l’image bootable de la distribution, dans le cas de notre exemple `tuxl.iso`.
- `kernel` et `initrd` correspondent respectivement au noyau et au initrd.
- `args` correspond au arguments passé au noyau au moment de son démarrage, on peut les trouver dans les précédent fichier `isolinux.cfg` ou `grub.cfg`...   

Ainsi, on obtient l'architecture suivante pour notre exemple:
![architecture Tux Linux](https://raw.githubusercontent.com/S3LLL/IPEXpress/master/dev/wikimg/tuxl.jpg)

Après fini d'exploiter le contenu de l’image bootable, pensez bien à démonter le fichier:
```
# umount ~/tuxl
```

#### 4. monter la distribution

Après avoir effectué toute ces étape, exécutez la commande ci dessous:

```
# ipex-mount
```

[ipex-mount](https://github.com/S3LLL/IPEXpress/wiki/mount) va générer une erreure pour chaque distribution déjà monté, mais va faire le travail pour les distribution non monté. 

**Note:** le chemin de cet exécutable est `/opt/IPEXpress/bin/ipex-mount` dans la cas ou le chemin n'a pas été rajouté à la variable `$PATH`.

# Supprimer une distribution

Pour supprimer, il s'agit juste de supprimer et démonter le répertoire au nom de la distribution.

```
# ipex-umount
# rm -rf /opt/IPEXpress/distrib/NOM_DISTRIB
```
Voir [ipex-umount](https://github.com/S3LLL/IPEXpress/wiki/umount) pour plus de documentation.

Pour que les autres distributions reste accessible, pensez bien à les remonter:

```
# ipex-mount
```