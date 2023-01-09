# 1. Prérequis
- Avoir une infrastructure ESXi fonctionnelle.
- Un cluster de deux hôtes ESXi où il est possible de déployer des serveurs virtuels qui ont une connectivité internet.

# 2. SNMP

Protocole de communication qui permet aux administrateurs réseau de gérer les administrateurs réseau et de surveiller et de diagnostiquer à distance les problèmes de réseau et de matériel. à distance.

- Dans l'invit de commande **Linux**, entrez la commande suivant : 
```sudo apt update``` <br>
- Ensuite : ```sudo apt-get install snmpd -y ```
- Grâce aux commandes **snmpwalk** et **snmpget** on peut récupérer ou déduire les informations suivant sur l'hôte 10.0.0.201. Pour ca il faut taper ```snmpwalk -v 2c -c public 10.0.0.201```
- Cibler l'OID qui est recherché (se sont des identifiants universels, représentés sous la forme d'une suite d'entiers. Ils sont organisés sous forme hiérarchique avec des nœuds ) en tapant la commande suivante : ```snmptranslate -On SNMPv2-MIB::sysDescr```
- On peut obtenir l'OID en utilisant la commande grâce à **snmpwalk**. Tapez la commande suivant : ```snmpwalk -v 2c -c public 10.0.0.201 .1.3.6.1.2.1.1.1```

# 3. LibreNMS

C'est un système de surveillance de réseau complet qui offre une multitude de fonctionnalités et de prise en charge d'appareils.<br>
<br>
**Quelques caractéristiques :**
- Alerte personnalisable
- Accès API
- Le système de facturation
- Mise à jour automatiques
- ...

L'installation se met en place grâce à **docker** (c'est une plateforme permettant de lancer certaines application)

- Grâce à la commande suivant mettez à jour les packages : ```sudo apt update```
- Installez les packages pré-requis :  ```sudo apt install apt-transport-https ca-certificates curl software-properties-common ```
- Ajouter les dépôts Docker <br>
En premier lieu, ajoutez la clé GPG avec la commande suivante dans la ligne de commande : ```curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo apt-key add -```<br>
Ensuite, ajoutez le dépôt : ```sudo add-apt-repository "deb [arch=amd64] https://download.docker.com/linux/ubuntu focal stable"```<br>
Après cela, mettre à jour les informations du dépôt : ```sudo apt update```<br>
- Installer Docker sur Ubuntu : ```sudo apt install docker-ce```<br>
- Vérifier le l'état du service : ```sudo systemctl status docker```<br>

Si vous avez des problèmes avec l'installation de docker : utiliser ces deux commandes la : <br>
- ```curl -fsSL https://get.docker.com/ -o get-docker.sh```<br>
- ```sudo sh get-docker.sh```<br>

### Docker Compose

C'est un outil destiné à définir et exécuter des applications Docker à plusieurs conteneurs. 

- Il faut avoir la dernière version la 1.26.0. Grâce à la commande ```sudo curl -L "https://github.com/docker/compose/releases/download/1.26.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose``` cela permet de la télécharger et d'enregistrer le fichier exécutable dans '/usr/local/bin/docker-compose' qui rendra ce logiciel accessible dans le monde entier sous la forme d’un docker-compose <br>
- Ensuite, définissez les autorisations correctes de sorte que le docker-compose soit exécutable : ```sudo chmod +x /usr/local/bin/docker-compose```<br>
- Pour vérifier l'installation à réussi : ```docker-compose --version```<br>
- La message de sortie est semblable à 'docker-compose version 1.26.0, build 8a1c60f6'<br>

### Installer LibreNMS
- Ouvrez un cmd sur votre machine ubuntu et créez un nouveau dossier nommé librenms : ```mkdir librenms```

- Allez ensuite dans ce dossier : ```cd librenms``` et récupérez le docker librenms sur le github de librenms: ```sudo cdwget https://github.com/librenms/docker/archive/refs/heads/master.zip```
- Le fichier est un fichier .zip il faut donc d'abord installer unzip : ```sudo apt install unzip``` et ensuite dézippez le fichier en tapant : ```sudo unzip master.zip```

- Allez dans le répertoire de docker-compose : ```cd docker-master/examples/compose``` et définissez un nouveau mot de passe MySql dans .env : ```sudo nano .env```

- Et enfin lancez docker-compose en tapant: ```sudo docker-compose up -d```
- Pour accéder à l'application tapez l'ip de la machine ubuntu suivit de :8000 dans votre navigateur préféré. 
- Il est demandé de créer un compte et l'adresse mail vous permettra de recevoir les alertes. 


