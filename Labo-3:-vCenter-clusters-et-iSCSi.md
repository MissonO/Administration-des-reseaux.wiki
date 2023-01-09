# Informations 

Ce labo consiste à créer une mémoire partagée grâce à TrueNAS et d'y donner l'accès aux deux hôtes créés dans les labos précédents via des adaptateurs iSCSI. Ensuite il faut tester cette mémoire en créant une machine virtuelle sur un de nos hôtes et de migrer celle-ci sur l'autre hôte de notre cluster.

Attention, pour que les manipulations se passent sans problèmes, il faut d'abord désactiver le [DRS](https://github.com/MissonO/Administration-des-reseaux/wiki/Labo-02---ESXi-et-vCenter#drs-) et le [HA](https://github.com/MissonO/Administration-des-reseaux/wiki/Labo-02---ESXi-et-vCenter#ha-) de nos hôtes car ceux-ci peuvent engendrer des problèmes.

# Désactivation DRS et HA

Commencer par désactiver le DRS et HA afin que les étapes suivantes fonctionnent sans soucis.

<details>
<summary>1: Sélectionner le cluster sur lequel vous souhaitez désactiver DRS et HA</summary>

![image](https://user-images.githubusercontent.com/75579209/197810602-3b8859ee-d3f5-411f-9dd3-dc62accb0f2f.png)

</details>

<details>
<summary>2: Se rendre dans le menu configuration, vShphere DRS de ce cluster</summary>

![image](https://user-images.githubusercontent.com/75579209/197810995-d944b013-7641-47a8-a77b-29ea15d99584.png)

</details>

<details>
<summary>3: Cliquer sur le bouton "Modifier" en haut à droite et décocher vSphere DRS puis cliquer sur "OK"</summary>

![image](https://user-images.githubusercontent.com/75579209/197811089-b7af2af4-02fe-43f5-aadd-eef58ca4eb94.png)

</details>

<details>
<summary>4: Vérifier que vSphere DRS est correctement désactivé</summary>

![image](https://user-images.githubusercontent.com/75579209/197811690-cda75f93-594f-4eaf-8cc7-175ef5534712.png)

</details>

<details>
<summary>5: Se rendre dans la section Disponibilité vSphere et cliquer sur modifier en haut à droite</summary>

![image](https://user-images.githubusercontent.com/75579209/197811748-43d87d3c-597e-4f20-b88c-d5cb7d6a5a9d.png)

</details>

<details>
<summary>6 : Décocher vSphere HA puis cliquer sur "OK"</summary>

![image](https://user-images.githubusercontent.com/75579209/197811804-5342cd99-ec29-439d-8e2f-761b5d38eacf.png)

</details>

<details>
<summary>7: Vérifier que vSphere HA est correctement désactivé</summary>

![image](https://user-images.githubusercontent.com/75579209/197811886-2b36d97e-e6b9-4bb0-a4fd-55d2608aeca6.png)

</details>


# TrueNAS

Création d'un Zvol afin d'avoir une mémoire partagée avec TrueNAS. Ajout d'adaptateurs iSCSI sur les hôtes afin d'utilise la mémoire partagée et ensuite création d'une machine virtuelle sur un hôte et migration de celle-ci sur un autre hôte

<details>
<summary>1.  Se connecter sur l'interface web de TrueNAS avec ses logins. </summary>

![image](https://user-images.githubusercontent.com/75579209/197812509-36426e40-7607-49a3-9c7f-d92902f97b49.png)

</details>

<details>
<summary>2.  Pour creer du volume -> Aller dans l'onglet Storage  </summary>

![image](https://user-images.githubusercontent.com/75579209/197806083-2c20f5ce-f904-483b-aea4-867646f9f655.png)

</details>

<details>
<summary>3.  Storage/Pools </summary>

![image](https://user-images.githubusercontent.com/75579209/197806429-8a2d2e52-b8f4-41d8-9c5a-13f0b144b805.png)

</details>

<details>
<summary>4.  créez un nouveau Zvol dans le pool ‘SAN Students’. Utiliser la convention de nommage et 250 GiB comme taille. Laissez les autres parametres par défaut.</summary>

![image](https://user-images.githubusercontent.com/75579209/197812713-89b2068a-e4b6-4be0-93aa-fb69693c2760.png)

</details>

<details>
<summary>5. Se rendre dans la section Block Shares.</summary>

![image](https://user-images.githubusercontent.com/75579209/197813011-449aa521-788e-4077-9cb7-6f470f676fb3.png)

</details>

<details>
<summary>6. Se rendre dans le sous-menu Authorized Access et cliquer sur ADD pour ajouter un nouvel utilisateur.</summary>

![image](https://user-images.githubusercontent.com/75579209/197813085-4ef97ab5-c34d-44f2-b016-ba13a396719c.png)

</details>

<details>
<summary>7. Compléter les champs Group ID, User, Password comme indiquer dans les conventions de nommages puis valider avec Submit.</summary>

![image](https://user-images.githubusercontent.com/75579209/197813645-b3a1927b-ad09-4416-841b-0d1e3052ff79.png)

</details>

<details>
<summary>8. Se rendre dans le sous-menu Targets et cliquer sur ADD.</summary>

![image](https://user-images.githubusercontent.com/75579209/197813885-ef3d648a-d4bd-4af9-9ab4-81b3f7e297a5.png)
</details>

<details>
<summary>9. Compléter le formulaire comme indiquer dans la convention de nommage puis valider avec Submit.</summary>

![image](https://user-images.githubusercontent.com/75579209/197814274-109b5f3d-9148-4cfa-9f86-b3750a1fc4d5.png)
</details>

<details>
<summary>10. Se rendre dans le sous-menu Extents et cliquer sur ADD.</summary>

![image](https://user-images.githubusercontent.com/75579209/197814387-05e9723d-258f-4286-aaae-258ba0740232.png)
</details>

<details>
<summary>11. Compléter le formulaire comme indiquer dans la convention de nommage, laisser les autres options par défaut puis valider avec Submit.</summary>

![image](https://user-images.githubusercontent.com/75579209/197814642-bb474a65-337c-4402-bc1c-f331811712a3.png)
</details>

<details>
<summary>12. Vérifier que notre extents a bien été créé et ajouté.</summary>

![image](https://user-images.githubusercontent.com/75579209/197814709-7b3a68ee-7267-434e-8916-61e0d518749d.png)
</details>

<details>
<summary>13. Se rendre dans le sous-menu Associated Targets et cliquer sur ADD.</summary>

![image](https://user-images.githubusercontent.com/75579209/197814786-8ce194c5-5ea8-430a-8e88-474cd10dd681.png)
</details>

<details>
<summary>14. Compléter le formulaire en fonctions des noms données aux étapes ci-dessus puis valider avec Submit.</summary>

![image](https://user-images.githubusercontent.com/75579209/197815001-d060f59e-4ea5-45b8-91a3-65ceed01ca6f.png)
</details>

<details>
<summary>15. (A répéter autant de fois qu'il y a de machine. Dans notre cas, x2) Revenir sur VSphere Client. Sélectionner une machine se trouvant dans le cluster, Se rendre dans les paramètres, Adaptateurs de stockage.</summary>

![image](https://user-images.githubusercontent.com/75579209/197816021-c3e6e2c0-9475-45e2-a8a1-83ad2aafab12.png)
</details>

<details>
<summary>16. Cliquer sur Ajouter un adaptateur logiciel, Ajouter un adaptateur ASCSI.</summary>

![image](https://user-images.githubusercontent.com/75579209/197816100-dffaa32b-b800-4e84-b01c-86ee1a1d35d1.png)
</details>

<details>
<summary>17. Valider en cliquant sur OK.</summary>

![image](https://user-images.githubusercontent.com/75579209/197816143-365eb4e5-5e5a-4762-881e-6c1521a2b804.png)
</details>

<details>
<summary>18. Varifier que l'adaptateur ASCSI que l'on vient de créer est bien sélectionné. Cliquer sur modifier la méthode d'authentification en bas à droite.</summary>

![image](https://user-images.githubusercontent.com/75579209/197816325-b276a722-d0b0-44bf-89b6-3dc28d14b723.png)
</details>

<details>
<summary>19. Compléter les champs Nom et Password en utilisant ceux créé sur TruNas puis valider avec OK.</summary>

![image](https://user-images.githubusercontent.com/75579209/197816759-445a8b29-a38b-40e0-8fa9-f13ec6c43687.png)
</details>

<details>
<summary>19. Cliquer sur le sous-menu Découverte dynamique, ajouter.</summary>

![image](https://user-images.githubusercontent.com/75579209/197817317-5facdf8c-a2eb-4f16-bab2-7ca11697737d.png)
</details>

<details>
<summary>20. Compléter le formulaire en utilisant les données provenant de TruNas puis valider avec OK.</summary>

![image](https://user-images.githubusercontent.com/75579209/197817613-18dc29a0-2259-4745-92f5-6e711407179f.png)
</details>


<details>
<summary>21. Dans le sous-menu Périphérique, vérifier que le nouvel espace de stockage TruNas est visible.</summary>

![image](https://user-images.githubusercontent.com/75579209/197818932-b6f3015b-1ecf-466a-a60b-83bf6c6d9ebc.png)
</details>

<details>
<summary>22. Cliquer droit sur la machine se trouvant dans le cluster, Stockage, Nouvelle banque de données.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819092-eb13289e-22bc-4d0f-9ab7-5e691044cce8.png)
</details>

<details>
<summary>23. Sélectionner l'option VMFS puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819174-1457521a-51a5-4c29-ab03-80730fe0d22a.png)
</details>

<details>
<summary>24. Sélectionner le nouveau stockage "TrueNas ISCSI Disk" puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819263-45788613-15af-4789-ba06-b81e82aa15d4.png)
</details>

<details>
<summary>25. Cocher VMFS 6 puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819318-5ecf8371-a3d7-4a4e-a78b-d789b1bcf8f9.png)
</details>

<details>
<summary>26. Laisser par défaut puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819372-315559cf-0744-4e7c-97fa-1dc21befa467.png)
</details>

<details>
<summary>27. Revenir dans la partie configuration de la machine se trouvant dans le cluster, Adaptateurs VMKernel. Cliquer sur Ajouter une mise en réseau.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819685-14d1031f-071b-444e-9358-aff49ddadb11.png)
</details>


<details>
<summary>28. Vérifier que la valeur de MTU vaut 1500 puis cocher les cases vMotion et Gestion puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/197819846-f40fcbc9-56ac-446d-a0ce-3047fa7f1fe0.png)
</details>

<details>
<summary>29. Clique droit sur la machine 10.128.2.128 afin de créer une nouvelle machine virtuel. 
</summary>

![image](https://user-images.githubusercontent.com/75579209/197822810-3260fd81-1307-4f13-a9a7-99ec78b0de1f.png)
</details>

<details>
<summary>30. Ajouter une machine virtuelle en cliquant sur "Créer une machine virtuelle"</summary>

![image](https://user-images.githubusercontent.com/75579209/197822858-7cca5b8f-2f91-42fb-9c26-23d2012ec213.png)
</details>

<details>
<summary>31. Sélectionner un nom avec la norme "VM+numéro du groupe" et l'emplacement "DC-stu"</summary>

![image](https://user-images.githubusercontent.com/75579209/197823496-1f446ed1-d37c-4401-a578-13f44657c662.png)
</details>

<details>
<summary>32. Sélectionner comme ressource de calcul un des deux hôtes du cluster</summary>

![image](https://user-images.githubusercontent.com/75579209/197823539-de385476-8b27-45de-9d8d-36e2e13d037c.png)
</details>

<details>
<summary>33. Sélectionner un stockage. Choisir "datastorage"</summary>

![image](https://user-images.githubusercontent.com/75579209/197823645-12e963b3-706d-4a1c-9e20-f3ca7f67e7fc.png)
</details>

<details>
<summary>34. Sélectionner une compatibilité ( choisir la dernière version de ESXi) </summary>

![image](https://user-images.githubusercontent.com/75579209/197823714-6569330d-65ed-42a1-a6ef-2a921f31710a.png)
</details>

<details>
<summary>35. Sélectionner le système d'exploitation invité "Linux" avec la version "CentOS 8"</summary>

![image](https://user-images.githubusercontent.com/75579209/197823942-2b997c22-7d80-4af3-8139-45492fe677e2.png)
</details>

<details>
<summary>36. Dans "personnaliser le matériel", entrer les mêmes paramètres que présentés sur la capture d'écran et pour "Nouveau réseau*", sélectionner "VM Network"
</summary>

![image](https://user-images.githubusercontent.com/75579209/197824270-4e56aa3b-3c29-48f5-be9a-0d6f78cf8e7c.png)
</details>

<details>
<summary>37. Garder la même configuration que sur l'image et choisir le fichier ISO de la machine comme disque</summary>

![image](https://user-images.githubusercontent.com/75579209/197824302-4800b78f-ad04-4ad0-b42f-47e05b8e2654.png)
</details>

<details>
<summary>38. Prêt à terminer. Appuyer sur finish</summary>

![image](https://user-images.githubusercontent.com/75579209/197824345-6aa8266d-9121-4820-a7ba-594305b19fec.png)
</details>

<details>
<summary>39. Faire un clic droit sur la machine et cliquer sur "Migrer"</summary>

![image](https://user-images.githubusercontent.com/75579209/197824456-d5bef545-a3ed-40c6-8ced-bfcb2d73148c.png)
</details>

<details>
<summary>40. Sélectionner "Modifier uniquement la ressource de calcul" afin de migrer la machine</summary>

![image](https://user-images.githubusercontent.com/75579209/197824522-cff5616d-b1b5-4bdb-88de-156c08aae7aa.png)
</details>

<details>
<summary>41. Sélectionner l'hôte vers lequel on veut migrer la machine, ici le second hôte de notre cluster (10.128.2.129)</summary>

![image](https://user-images.githubusercontent.com/75579209/197824569-1f815c39-f20d-4a32-8fd7-9b35a294c1b0.png)
</details>

<details>
<summary>42. Ne rien changer pour les paramètres réseau</summary>

![image](https://user-images.githubusercontent.com/75579209/197824619-a6c363d6-5a9c-465a-b07f-c2a165e84894.png)
</details>

<details>
<summary>43. Vérifier que l'hôte sélectionné soit correct</summary>

![image](https://user-images.githubusercontent.com/75579209/197824670-12049284-bb81-4533-88d5-582aa4a6fc64.png)
</details>

<details>
<summary>44. Cliquer sur le second hôte du cluster pour vérifier que la machine à bien été migrée</summary>

![image](https://user-images.githubusercontent.com/75579209/197824722-84839e16-7428-4a1e-a940-54613d93f59f.png)
</details>













