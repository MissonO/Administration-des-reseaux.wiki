# 1. Prérequis
- Avoir besoin d'une infrastructure ESXi fonctionnelle.
- Un cluster de deux hôtes ESXi ou il possible de déployer des serveurs virtuels qui ont une connectivité internet.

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

