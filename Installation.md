Sur cette page nous allons voir comment installer l'application.

# Dépendance

Avant de lancer l'installation, assurez vous de bien avoir les éléments suivant installé:

- git (`# apt-get install git`)
- apache2 avec MySQL (`# apt-get install apache2 mysql-server php5 php5-mysql`, pour plus d'info voir ce [tutoriel](https://www.digitalocean.com/community/articles/how-to-install-linux-apache-mysql-php-lamp-stack-on-debian))
- nfs-kernel-server (`# apt-get install nfs-kernel-server`)

Une fois ces élément sur votre ordinateur, on peut se lancer dans la procédure d'installation.

Il es possible d'installer l'application avec des serveurs web et NFS différent, mais dans ce cas, toute les configuration se font manuellement.

# Installation automatique

#### 1. cloner le projet:

Ouvrir un terminal et entrer les commandes suivante:
```
# cd /opt
# git clone --recursive https://github.com/S3LLL/IPEXpress
```

Si le répertoire `/opt` n'existe pas, veillez le créer.

#### 2. lancer le script d'installation:

```
# /opt/IPEXpress/install
```
et suivre les instructions à l'écran.

**Note:** il est important d’exécuter le script avec les privilèges administrateur.

Dans un premier temps le script va vérifier la présence de `nfs-kernel-server` et de `apache2`. Si ce n'est pas le cas et après vous être assurez de bien avoir installé les dépendances (voir ci dessus), arrêtez le script avec `crtl+c` suivre les instruction pour une installation manuelle.


# Installation manuelle

#### 1. cloner le projet:

Ouvrir un terminal et entrer les commandes suivante:
```
# cd /opt
# git clone --recursive https://github.com/S3LLL/IPEXpress
```

Si le répertoire `/opt` n'existe pas, veillez le créer.

#### 2. créer la base de donnée:

Tout d’abord créez un utilisateur MySQL puis importez le fichier SQL de l'application pour créer la base de donnée.
```
# mysql -u root -p -e "grant all on ipexpress.* to 'ipex'@localhost identified by 'MOT_DE_PASSE'"
# mysql -u root -p < /opt/IPEXpress/dev/db.sql
```
Remplacez `MOT_DE_PASSE` par votre propre mot de passe.

**Note:** ces commandes vont vous demander le mot de passe root MySQL et non du système.

#### 3. créer un le fichier de configuration:

Créer le répertoire `/etc/ipexpress` et y placer le fichier de configuration situé dans `dev`: 

```
# mkdir /etc/ipexpress
# cp /opt/IPEXpress/dev/settings.sample.json /etc/ipexpress/settings.json
```

Une fois ce fichier en place, éditer le avec votre éditeur de texte preféré. Par exemple Vim:

```
# vim /etc/ipexpress/settings.json
```

Copier coller le texte suivant en remplaçant les lettre capital par la bonne valeur:

```
{
    "web-server" : "NOM_DE_DOMAINE",
    "path" : "/opt/IPEXpress/",
    "nfs-server" : "NOM_DE_DOMAINE",
    "nfs-server-name" : "nfs-kernel-server",
    "default-boot" : "user",
    "db" : {
        "user"   : "ipex",
        "pass"   : "IPEX_MOT_DE_PASSE",
        "server" : "localhost",
        "port"   : 3306,
        "name"   : "ipexpress"
    }
}
```

`NOM_DE_DOMAINE` correspond à l'adresse sur le réseau de la machine, par exemple: `entreprise.org`. Si le serveur web n'est pas sur la même machine que le serveur NFS, mettre respectivement l’adresse des deux machines.

`IPEX_MOT_DE_PASSE` correspond au mot de passe de l'utilisateur de la base de donnée que l'on a crée précédemment à l'étape 2.

#### 4. crée un raccourci apache:

Copier le fichier de configuration d'apache situé dans le répertoire `dev` et le placer dans `/etc/ipexpress`. Créez un lin symbolique de ce fichier vers /etc/apache2/conf.d/ et ouvrez le:

```
# cp /opt/apache2.sample.conf /etc/ipexpress/apache2.conf
# ln -s  /etc/ipexpress/apache2.conf /etc/apache2/conf.d/ipexpress.conf
# vim /etc/ipexpress/apache2.conf
```
Remplacez chaque `##path##` par `/opt/IPEXpress` puis forcez apache2 à recharger les fichiers de configuration.
```
# service apache2 reload
```

#### 5. crée un utilisateur pour le tableau de bord:

Lancez la commande ci-dessous et entrez le mot de passe de votre choix:
```
# htpasswd -c /etc/ipexpress/admin.pass admin
```
Ainsi le l'utilisateur `admin` a été crée avec votre mot de passe.

#### 6. ajouter les scripts comme commandes (optionnel)

Exécuter la ligne suivante:
```
# echo "PATH=$PATH:/opt/IPEXpress/bin" >> ~/.bashrc
```
Les changements seront effectif à l'ouverture du prochain terminal.