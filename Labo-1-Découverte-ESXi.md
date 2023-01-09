Pauline Vanderhulst et Oscar Misson

# Ressources à télécharger : 

- ISO de l'hyperviseur ESXI 7
- ISO de centos 7 : 
1. Télécharger le fichier [CentOS-7-x86_64-DVD-2009.iso](http://centos.cu.be/7.9.2009/isos/x86_64/CentOS-7-x86_64-DVD-2009.iso)
2. Télécharger le fichier [sha256sum.txt](http://centos.cu.be/7.9.2009/isos/x86_64/sha256sum.txt)
3. Dans l'invite de commande, aller dans le répertoire du fichier iso téléchargé et utiliser la commande `certutil -hashfile CentOS-7-x86_64-DVD-1810.iso`

# Installation de l'hyperviseur ESXI 7 sur la machine virtuelle : 

1. Telecharger une machine virtuelle ( par exemple Vmware)(https://www.vmware.com/products/workstation-pro/workstation-pro-evaluation.html)
![image](https://user-images.githubusercontent.com/99193770/194865344-85fce060-f14a-442b-9c9c-45e276e2abb5.png)

2. Aller sur ce site https://www.vmware.com/products/esxi-and-esx.html
![image](https://user-images.githubusercontent.com/99193770/194865267-86c97453-18de-4247-8a39-8d9fc8a3d360.png)

3. Se créer une compte ou s'y connecter si vous en avez un deja existant
![image](https://user-images.githubusercontent.com/99193770/194865474-cd8e0ded-de21-4541-81d3-d3d5e51810fc.png)


4. Télécharger l'iso (récupéré via partage de clé usb)
![image](https://user-images.githubusercontent.com/99193770/194865544-ed9456d3-9c1a-4cb3-b1da-e1462b871f3e.png)


5. Une fois téléchargé aller sur Vmware et faire ajouter une machine virtuelle. 

![image](https://user-images.githubusercontent.com/99193770/194865612-52670d4c-031f-4f95-9789-03e7fda0b958.png)

- Sur la page qui s'ouvre, cliquer sur "typical" et puis sur le bouton next. Dans la page suivante, sélectionner le fichier iso téléchargé précédemment pour installer le fichier image disque.

![image](https://user-images.githubusercontent.com/99193770/194865768-74343d94-ad6f-49e6-a315-d3c9aeb2a788.png)

6. Dans l'étape suivante, choisir un nom et un emplacement pour la machine virtuelle et cliquer sur next.

![image](https://user-images.githubusercontent.com/75579209/195105021-d27f745d-2349-405b-89bb-795e3f7a1820.png)

7. Ensuite sélectionner la taille maximum de la mémoire disque, cliquer sur next.

![image](https://user-images.githubusercontent.com/75579209/195105298-2ab7611d-041b-4571-88ce-fe67ba1dd4d4.png)

8. Dans la dernière page, vérifier les paramètres de la machine et puis cliquer sur le bouton finish.

![image](https://user-images.githubusercontent.com/75579209/195105450-2e78c9a5-b3b4-48dd-8243-ffd82d497d2d.png)

9. Une fois la machine créée, la lancer en cliquant sur "Power on this virtual machine".

![image](https://user-images.githubusercontent.com/75579209/195105699-6080be2c-eec6-48c9-87ca-6403b0f3b596.png)

(Si la machine ne se lance pas, vérifier que l'hyperV est bien désactivé avec l'invite de commande en mode admin `bcdedit /enum {current}`. Si l'hyperviseur est en mode auto, utiliser `bcdedit /set hypervisorlaunchtype off` pour désactiver l'hyper v.)


# Installation des machines virtuelles centos 7 : 

1. Ouvrir sur son navigateur l'adresse IP affichée sur la vm ESXI, la page de connexion s'ouvre alors et il faut entrer ses identifiants créés lors de l'installation de ESXI.
2. Créer dans datastore 1, un nouveau repository pour une des vm centos (ici "centos7") et y télécharger l'iso de la vm centos.
3. Dans l'onglet "Machines virtuelles", cliquer sur "créer/enregistrer une machine virtuelle" et dans l'étape 1, sélectionner "Créer une machine virtuelle"

![image](https://user-images.githubusercontent.com/75579209/194834361-bc5a1979-3978-4e3c-99fa-c7ecd18c0ec9.png)

4. Dans l'étape 2, choisir un nom (ici "centosServer") et sélectionner : 
    * Comptabilité : Machine virtuelle ESXI 7.0 U2
    * Famille de systèmes d'exploitation invités : Linux
    * Version du SE invité : centOS 7 (64 bits)
   Puis cliquer sur "suivant"

![image](https://user-images.githubusercontent.com/75579209/194834457-34b05fdc-57e4-4388-9cef-50c299e33677.png)

5. Dans la sélection du stockage, choisir "datastore 1" et cliquer sur "suivant"

![image](https://user-images.githubusercontent.com/75579209/194834541-bcfeed26-2c35-40fb-a042-2ba5adc0218e.png)

6. Pour l'étape 4 "Personnaliser les paramètres", sélectionner les paramètres voulus et changer "Lecteur CD/DVD 1" en indiquant "Fichier ISO banque de données" et choisir dans ses répertoires le fichier ISO de centOS que vous avez téléchargé.

![image](https://user-images.githubusercontent.com/75579209/194834591-7d2221bb-0f73-4560-ba8f-12825b799992.png)

7. Dans l'étape finale, cliquer sur "terminer"

![image](https://user-images.githubusercontent.com/75579209/194834697-cc881efa-0173-400b-9b51-267c1365a027.png)

8. Une fois fini, cliquez sur la machine virtuelle qui s'affiche dans la liste de vm affichées à droite de la page. Vous lancez la machine virtuelle et après installation, cette page devrait s'ouvrir. 

![image](https://user-images.githubusercontent.com/75579209/194834772-5bcfe640-82c4-4bad-b90e-1e34ee3aad2d.png)

9. Configurez la "destination de l'installation" puis cliquez sur "démarrer l'installation"

10. Vous arriverez sur la page de création de mot de passe et d'utilisateur, configurez chaque avec vos données et cliquez sur "reboot".

![image](https://user-images.githubusercontent.com/75579209/194834797-cd727593-72c2-4dba-a8ff-bf4b6a26663d.png)

11. Une fois relancée, la vm devrait afficher une page de connexion, vous pourrez alors vous y connecter avec vos identifiants créez.

12. Refaire ces étapes une seconde fois pour installer la machine client.

# Installation des packages 

# Configuration du vswitch pour avoir deux ports groups

#Création d'une troisième machine virtuelle comme routeur