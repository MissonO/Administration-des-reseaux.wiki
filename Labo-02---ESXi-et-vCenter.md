Quelle est la différence entre le clone de machines et les templates dans vcenter?
Pourquoi les templates n'ont pas été utilisé dans ce cas

https://vmarena.com/difference-clone-template-vmware/

#  Creer une machine virtuelle

1. Créer la machine virtuelle : 

<img width="741" alt="etape1" src="https://user-images.githubusercontent.com/99193770/195354480-d7127e45-4484-4e4f-ae45-a98df3b8de2c.png">

2. Lui donner un nom "ESX-...-..." et choisir le dossier "Students" où elle sera créée : 

<img width="701" alt="etape2" src="https://user-images.githubusercontent.com/99193770/195354523-68c8cb4f-4907-4137-9436-6c5365d6d740.png">

3. Sélectionner la ressource de calcul à utiliser, pour notre cas c'est "Infra-Stu" qui se situe dans "Labo-Stu": 

<img width="704" alt="etape3" src="https://user-images.githubusercontent.com/99193770/195354550-edbcef79-4eb8-4b04-a301-c7a73c9fdece.png">

4. Sélectionner le stockage, prendre le "vsanDataStore" : 

<img width="696" alt="etape4" src="https://user-images.githubusercontent.com/99193770/195354592-18d30981-83d3-41a2-a584-badec4be0844.png">

5. Sélectionner la comptabilité, choisir la "ESXI 7.0 U2 ou version ultérieure" : 

<img width="695" alt="etape5" src="https://user-images.githubusercontent.com/99193770/195354631-6c1c538d-f2aa-42d3-a46f-2e9cbb864d7d.png">

6. Sélectionner le système d'exploitation "VMware 7.0 ou version ultérieure" : 

<img width="694" alt="etape6" src="https://user-images.githubusercontent.com/99193770/195354664-ecc3a1b8-a694-4db4-8cba-51ae7528048d.png">

7. Personnaliser le matériel, les paramètres à changer sont la mémoire (4Go) et le lecteur CD/DVD avec le fichier ISO de notre OS : <img width="690" alt="etape7 1" src="https://user-images.githubusercontent.com/99193770/195354699-ee09feef-f196-4f1a-9ed9-216bdb921513.png">
<img width="691" alt="etape7 2" src="https://user-images.githubusercontent.com/99193770/195354741-3f0f0498-75d2-4aa9-982c-aefc7c278767.png">

8. Finaliser la création de la machine et vérifier les paramètres configurés 









# Cluster

1. Faire clic droit dans la liste de clusters et cliquer sur "Ajouter des hôtes" : 

<img width="349" alt="cluster1" src="https://user-images.githubusercontent.com/99193770/195353633-2ade2d70-486f-4bd0-bd19-dadcd9c09ab2.png">

2. Mettre l'adresse IP donnée dans la liste et leur donner le nom "root" avec le mot de passe donné : 

<img width="893" alt="cluster2" src="https://user-images.githubusercontent.com/99193770/195353875-543af8b1-b159-4350-9dc2-dec7c114f508.png">

3. Cliquer sur "OK" pour l'alerte de sécurité : 

 <img width="700" alt="cluster3" src="https://user-images.githubusercontent.com/99193770/195353919-9c70cac5-35a1-4e02-a736-d9a508075951.png">

4. Sur la page résumé de l'hôte, vérifier les paramètres : 

 <img width="902" alt="cluster4" src="https://user-images.githubusercontent.com/99193770/195353973-c2402dc4-2266-45a4-aa86-6c8f194d8450.png">
5. Terminer la création : 

<img width="883" alt="cluster5" src="https://user-images.githubusercontent.com/99193770/195354016-1f6a0aae-1168-42fa-a09d-c9eb52837d08.png">

# DNS

1 ) <img width="467" alt="dns1" src="https://user-images.githubusercontent.com/99193770/195354172-25287b8b-deda-4146-a027-662b2218d6bc.png">

2) <img width="377" alt="dns2" src="https://user-images.githubusercontent.com/99193770/195354272-ca293c69-7415-457d-bd70-d3a5a936f271.png">

# IP

1 ) <img width="520" alt="ip1" src="https://user-images.githubusercontent.com/99193770/195355063-c29bcacb-9cb4-4504-8b0b-be0ef8653626.png">

2 ) <img width="451" alt="ip2" src="https://user-images.githubusercontent.com/99193770/195355090-21496e97-ac13-43a8-9731-0c3ba58b2fde.png">

3 )<img width="446" alt="ip3" src="https://user-images.githubusercontent.com/99193770/195355124-dbf80da3-4f6f-42a9-b2b5-9c0f54c968c4.png">




