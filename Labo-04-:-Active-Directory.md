Contributeurs : Pauline Vanderhulst, Oscar Misson, Saskia Libotte, Nathan Grégoire
# Labo 4 - Active Directory
## 1-Introduction
Le but du labo consiste à créer une machine virtuelle Windows Server et y installer un Active Directory. 

L'Active Directory est une base de données qui regroupe des informations sur les  utilisateurs et les ressources du réseau Windows 
par exemple : (ordinateurs, partages, imprimantes, etc.). Il est au cœur de l'infrastructure réseau  Windows. Il est utilisé pour contrôler l'accès (sécurité) et localiser les ressources.

## 2-Prérequis
### Avoir réalisé les trois premiers labo
- labo 1 -  [Découverte Esxi](https://github.com/MissonO/Administration-des-reseaux/wiki/Labo-01-:-D%C3%A9couverte-ESXi)
- labo 2 - [Esxi et vCenter](https://github.com/MissonO/Administration-des-reseaux/wiki/Labo-02---ESXi-et-vCenter)
- labo 3 - [vCenter ckusters et clusters et iSCSi](https://github.com/MissonO/Administration-des-reseaux/wiki/Labo-03--vCenter-clusters-et-iSCSi) 

### Avant de continuer il faut faire des modifications réseau sur notre infrastructure.
<details>
<summary>1. Démarrez votre machine Esxi et appyer sur F2. Ensuite identifiez vous.</summary>

<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200617772-9a16a1d8-bcfa-4d62-8d40-24e10b445244.png">
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200617842-1e71da27-b3c2-45d9-80d8-b492457ff176.png">

</details>


<details>
<summary>2. Allez dans 'Configure Management Network'. <br>
</summary>
Changez les paramètres du réseau de managment des Esx,
le mettre dans le VLAN 101.<br>
<img width="600" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200617909-33f109d5-43eb-459f-bcc6-6f65b3dc2567.png">
<img width="600" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618006-44a6f050-2084-4d7c-9a52-3e5d27f63c68.png">

</details>


<details>
<summary>3. Retournez  sur VSphere et allez dans 'Modifier les paramètres sur les machines ESX'.<br>
</summary>

<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618115-5027cf8d-d696-4c0c-a22e-9e8ef3f5023d.png"><br>
Allez  sur 'Adapteur réseau 1' puis sur le menu déroulant 'Infrastructure' et choisissez 'Parcourir'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618166-d08c60fa-c782-49ed-a169-6c38afec6db3.png"><br>
Dans 'Sélectionner un réseau', sélectionnez 'EsxStudents' et cliquez sur 'ok'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618530-0d58d941-1480-46e7-ae65-416d2c4ff314.png"><br>
Se rendre dans 'Commutateurs virtuels' et cliquez sur 'Ajouter une mise en réseau'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200623700-22168d79-90e7-4002-aa9f-ab662d63f0b7.png"><br>



</details>


<details>
<summary>4. Allez sur la machine '10.128.2.128' puis dans 'Ajouter la mise en réseau'. 
</summary>
Ensuite allez sur 'Sélectionner un type de connexion', cochez 'Groupe de ports de machine virtuelle pour un commutateur standard' et cliquez enfin sur 'next'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200623764-0c7e127a-f208-401a-aea5-54ba6a167bb1.png"><br>
Après cela allez sur 'Sélectionner un périphérique cible' et vérifiez que tout soit comme sur l'image.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200623849-6989f577-b276-4ef6-ba42-bd76691310e0.png"><br>
Ensuite dans 'Paramètres de connexion' mettez 'Etiquette réseau' à ServerStudent et 'ID du VLAN' à 103.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200624055-56bdc7e1-4b96-4d3d-994c-38ed0ed6a27f.png"><br>
Allez sur 'Prêt à terminer', vérifiez que tout soit identique à l'image et cliquez sur 'finish'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200624125-c0a70443-0daf-4f6f-b430-4071bb03df1f.png"><br>
Allez enfin sur le vswitch0, dans 'Modifier les paramètres' puis dans 'Sécurité', mettez tout à 'Accepter' et cliquez sur 'next'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200624310-5c9a28f2-ef52-4297-bc28-83511fe46ff6.png"><br>
</details>



## 3-Création des machines virtuelles Windows Server

<details>
<summary>1. Sur la machine ESX, allez sur 'créez une nouvelle machine virtuelle' puis cliquez sur 'suivant'.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200625787-74b43e2b-bbe7-4c6b-90d6-b70cacd34032.png"><br>
</details>

<details>
<summary>2. Renommez la machine comme demandé (DC-X.Y: X.Y votre numéro de groupe) et sélectionnez une version 'Microsoft Windows Server 2022' puis cliquez sur 'suivant'.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200626381-41aff311-4822-4f4e-8cd0-4d5aff1e3216.png"><br>
</details>

<details>
<summary>3. Sélectionnez l'espace de stockage souhaité. Dans votre cas, prenez 'DataStore 1' puis cliquez sur 'suivant'.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200626564-4c01ae07-8ed7-4421-b04a-7b2e51a6b7d6.png"><br>
</details>

<details>
<summary>4. Modifiez les valeurs CPU à 2, Mémoire à 2Go, Disque dur à 60Go et mettrez l'adaptateur réseau sur 'ServerStudent'. Sélectionnez également dans lecteur de CD/DVD l'ISO provenant d'un fichier ISO banque de données.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200626838-031852f9-5466-4d29-863a-e0f0c233d3fc.png"><br>
</details>

<details>
<summary>5. Sélectionnez l'ISO 'SERVER_EVAL' qui se trouve dans ISO puis cliquer sur sélectionner. Il s'agit de votre ISO Windows Server 2022.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200626975-76233160-11d4-455c-8f2e-c118385a7608.png"><br>
</details>

<details>
<summary>6. Une fois toutes les étapes effectuées, vérifiez que toutes les informations sont correctes et cliquez sur 'Terminer'..</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200627026-98a41e95-efc7-4c09-825b-f98b84845d54.png"><br>
</details>

<details>
<summary>7. Dans 'Information générales', installez les VMwares Tools.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200627162-bca61d55-e494-49ea-b1d0-80da3ed6eb26.png"><br>
</details>

<details>
<summary>8. Démarrez la machine virtuelle Windows Server afin de passer à la partie suivante qui est l'Active Directory</summary>
<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200627286-38fc94fc-a694-4ebf-8bb8-6e99519320a5.png"><br>
</details>

## 4-Création de Active directory

<details>
<summary>1. Installez les VMWare Tools pour faciliter l’intégration</summary>
Allez dans le 'server Dashboard' et ensuite sur l'onglet 'Manage' sélectionnez 'Add Roles and Features'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207321930-3735a38d-ab2d-4d4e-b3f4-334463cf0f17.png">
Allez ensuite sur 'Installation Type' puis sélectionnez 'Role based or feature-based installation'
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322050-21aa55fe-a500-49d6-9b52-12855ba39bc4.png">
Après allez sur 'Server Selection' puis sur 'Select a server from the server pool' et là vous devriez voir s'afficher votre Widnows Server, appuyez sur 'next'.<br> 
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322062-153e2044-8e03-49e7-ae7d-bad27451b574.png">
Allez sur le 'Server Roles' pour définir les rôles du serveur, sélectionnez les même rôles que sur l'image et appuyez sur 'next'.<br> 
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322077-484d260c-2b69-4338-8833-db4d4b05f1fc.png">
Dans 'File and Storage Services (1 of 12 installed)' faites déroulé le menu et sélectionnez la même configuration que sur l'image.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322091-dcbbb551-cd4c-4151-866c-4637be32e311.png">
</details>


<details>
<summary>2. Changez le nom du serveur en DC-X.Y avec X.Y votre numéro de groupe ( Ici vous auriez une erreur car Windows serveur n'accepte pas le '.' dans un nom de machine, nous avons donc mit un '-') </summary>
Dans les 'System Properties' allez sur le bouton 'Change...' qui de renommer la machine ou de définir un domaine.<br>  
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322109-fd75d6ab-b852-496c-abf0-57a410d98103.png">
Sélectionnez 'Domain' et nommez le comme tel 'lX.Y.lab' (avec X.Y votre numéro de groupe). Une fois cela fait cliquez sur 'ok'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322129-55fa4017-f2a3-430d-9a5e-74be0d074225.png">
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322138-3963de31-580e-4182-8445-5a39fe43ed58.png">
</details>



<details>
<summary>3. Configurez les rôles que votre serveur va tenir en allant sur le 'flag' (vous verrez une petite icone 'attention'.</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322167-357e0fc0-1f47-4cba-86af-234a47d3438e.png"><br>
Allez dans le 'Deployement Configuration' et créez une nouvelle forêt. Mettez le nom de domaine du point précèdent.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322192-794ab405-61ce-4ef4-8ad6-06e236141edd.png"><br>
Choisissez un mot de passe pour L'active directory Restore mode et vérifiez bien que le DNS et le GC soient bien sélectionnez.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322205-1682550f-ee74-4596-9a55-834f2bf18193.png"><br>
Allez dans 'Dns Options'. Ne pas tenir compte du message d'erreur. Cliquez sur 'next'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322212-a24a2ab1-f04b-4e16-bb49-c8f1213c2a8d.png"><br>
Laissez le nom du NetBIOS par défaut.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322220-0f692f84-2cb5-4fbc-be1c-3ceedb5fdaaa.png"><br>
Laissez les chemins d'accès par défaut et appuyez sur 'next'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322488-c515d2d0-503c-4fc5-ac3b-f04b447deb4a.png"><br>
Vérifiez que votre config est bien réalisée et cliquez sur 'next' sinon retournez aux points précédents.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322507-8118fb3f-9896-4afa-9409-e6d922925a60.png"><br>
Cliquez sur installer.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322523-5f6de7b3-d26a-469f-93cd-460392be40a0.png"><br>
Ne tenez pas comptes des messages d'erreurs et cliquez sur 'close'.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322531-1b71cd77-7fb8-4985-845c-232f4d99f0bf.png"><br>
</details>

<details>
<summary>4. Testing du reseau local</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322538-6f763e07-ab7a-49b8-9fae-d1784b2d31e2.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322548-96a23603-cda4-4f50-8e73-31056e4dcfa7.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322671-9dd166cc-3494-4b6c-aa4b-2a648b01a1c1.png"><br>
</details>



## 5-Gestion de l’AD avec la console ADUC

<details>
<summary>1. Sur le 'Server Manager Dashboard' allez sur l'onglet 'Tools' et dans 'Active Directory Users and Computer'</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322678-319a6c40-521e-47d3-a011-2c2fa51de70a.png"><br>
</details>


<details>
<summary>2. Créez donc trois nouvelles OU :
- utilisateurs
- groupes
- ordinateurs
</summary>

Créez ensuite un groupe “étudiants” dans l’OU groupes. <br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322687-efb80fc9-f789-42df-9e5b-58f59ad9c38a.png"><br>
Créez un nouveau Organizational Unit <br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322694-a0431e80-c405-428a-9ee6-6a04f0b9dc54.png"><br>
Créez ensuite un utilisateur à votre nom dans l’OU utilisateurs<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322697-d75b34c9-8ccb-4422-b29d-5266ce5a2e1e.png"><br>
Créez un nouvel utilisateur<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322701-e8380c91-604b-4f42-9307-c70925be1171.png"><br>
Choisissez un nom ' Nathan ' par exemple<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322710-286764ce-99a8-4a58-8ab9-12792f5cac0a.png"><br>
Choisissez un mot de passe.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322719-858a5001-ac5c-4939-998b-d4e1d31b0d1f.png"><br>
Voici le recap de votre utilisateur.<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322730-4271171f-a455-4dbc-9f3b-f6e3bde6a957.png"><br>
Créez un nouveau groupe<br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322748-158d2095-79d7-4656-ba53-08749c9ac8dc.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322767-ebcd19d8-36cf-470f-8b16-b8a036d0e1ff.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322781-bef91929-1029-43e9-907b-0299b7962c85.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322810-88cb5fe3-62c0-47a6-9b16-78bf6bf7acf4.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322821-77ecd977-e0ad-443e-8273-952eb991f38f.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322836-4fe86bb0-11d3-49a4-b56b-2eab18d7e2b8.png"><br>
</details>

<details>
<summary>5. Création et modification du domain controller</summary>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322845-0fa436d7-e121-4629-bc69-6caedafcf40b.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322853-d9f8a4ce-eb88-4989-a139-dd3a517dbfda.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322864-8b620d3e-25c3-44ce-84da-91553e7eaa23.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322885-fe825f4b-9e16-4596-865a-75224653430f.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322895-3923c381-5d65-4641-8aaf-a5b35f1478fa.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322909-f3ca3582-7313-4dae-9f6c-0b67af33e48b.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322932-1079c91d-ff08-4018-8319-acb8b7cd95c0.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322940-de200915-68d0-4370-98f3-29e3a771a7ff.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322948-3daa2320-e2e6-4920-9be5-648dc1f71667.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322959-7dbd6e2f-93c5-469b-9b71-cccbd690a35b.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322966-fac9f074-324c-44db-a578-b4154173e0c6.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322973-243d8cda-654e-4628-9708-189139153da3.png"><br>
<img width="700" alt="etape1" src="https://user-images.githubusercontent.com/64150556/207322979-e9129ef2-48f1-4353-bd52-69e080f49a11.png"><br>
</details>















