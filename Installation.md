Sur cette page nous allons voir comment installer l'application.

# Dépendance

Avant de lancer l'installation, assurez vous de bien avoir les élément suivant installé:

- git (`# apt-get install git`)
- apache2 ([tutoriel](https://www.digitalocean.com/community/articles/how-to-install-linux-apache-mysql-php-lamp-stack-on-debian))
- nfs-kernel-server (`# apt-get install nfs-kernel-server`)

Une fois ces élément sur votre ordinateur, on peut se lancer dans la procédure d'installation.

Il es possible d'installer l'application avec des serveurs web et NFS différent, mais dans ce cas, toute les configuration se font manuellement.

# Installation automatique

**1. cloner le projet:**

Ouvrir un terminal et entrer les commandes suivante:
```
# cd /opt
# git clone --recursive https://github.com/S3LLL/IPEXpress
```

Si le répertoire `/opt` n'existe pas, veillez le créer.

**2. lancer le script d'installation:**

```
# /opt/IPEXpress/install
```
et suivre les instructions à l'écran.

**Note:** il est important d’exécuter le script avec les privilèges administrateur.

Dans un premier temps le script va vérifier la présence de `nfs-kernel-server` et de `apache2`. Si ce n'est pas le cas et après vous être assurez de bien avoir installé les dépendances (voir ci dessus), arrêtez le script avec `crtl+c` suivre les instruction pour une installation manuelle.


# Installation manuelle