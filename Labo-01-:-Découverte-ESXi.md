# Ressources à télécharger : 

- ISO de l'hyperviseur ESXI 7
- ISO de centos 7

# Installation de l'hyperviseur ESXI 7 sur la machine virtuelle : 

1. 



# Installation des machines virtuelles centos 7 : 

1. Ouvrir sur son navigateur l'adresse IP affichée sur la vm ESXI, la page de connexion s'ouvre alors et il faut entrer ses identifiants créés lors de l'installation de ESXI.
2. Créer dans datastore 1, un nouveau repository pour une des vm centos (ici "centosServer")
3. Dans l'onglet "Machines virtuelles", cliquer sur "créer/enregistrer une machine virtuelle" et dans l'étape 1, sélectionner "Créer une machine virtuelle"

![image](https://user-images.githubusercontent.com/75579209/194834361-bc5a1979-3978-4e3c-99fa-c7ecd18c0ec9.png)

4. Dans l'étape 2, choisir un nom (ici "centosServer") et sélectionner : 
    * Comptabilité : Machine virtuelle ESXI 7.0 U2
    * Famille de systèmes d'exploitation invités : Linux
    * Version du SE invité : centOS 7 (64 bits)
   Puis cliquer sur "suivant"
5. Dans la sélection du stockage, choisir "datastore 1" et cliquer sur "suivant"
6. Pour l'étape 4 "Personnaliser les paramètres", sélectionner les paramètres voulus et changer "Lecteur CD/DVD 1" en indiquant "Fichier ISO banque de données" et choisir dans ses répertoires le fichier ISO de centOS que nous avons téléchargé.
7. Dans l'étape finale, cliquer sur "terminer"
8. Une fois fini, cliquez sur la machine virtuelle qui s'affiche dans la liste de vm affichées à droite de la page. Vous lancez la machine virtuelle et après installation, cette page devrait s'ouvrir. 
9. Configurez la "destination de l'installation" puis cliquez sur "démarrer l'installation"
10. Vous arriverez sur la page de création de mot de passe et d'utilisateur, configurez chaque avec vos données et cliquez sur "reboot".
11. Une fois relancée, la vm devrait afficher cette page, vous pourrez alors vous y connecter avec vos identifiants créez.