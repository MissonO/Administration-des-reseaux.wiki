Contributeurs : Pauline Vanderhulst, Oscar Misson, Saskia Libotte, Nathan Grégoire

# Procédure
<details>
<summary>1. Démarrer la machine esxi et appuyer sur F2</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200617772-9a16a1d8-bcfa-4d62-8d40-24e10b445244.png">


</details>


<details>
<summary>2. S'Identifier avec le d'utilisateur et le mot de passe</summary>

![image](https://user-images.githubusercontent.com/75579209/200617842-1e71da27-b3c2-45d9-80d8-b492457ff176.png)

</details>

<details>
<summary>3. Aller dans "Configure Management Network"</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200617909-33f109d5-43eb-459f-bcc6-6f65b3dc2567.png">



</details>
<details>
<summary>4. Il faut changer les paramètres du réseau de management des esx et le mettre dans le VLAN 101 </summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200617959-6bbd828c-2ee4-4ce1-b412-0da5f9c95349.png">


![image](https://user-images.githubusercontent.com/75579209/200618006-44a6f050-2084-4d7c-9a52-3e5d27f63c68.png)

</details>



<details>
<summary>6. Retourner sur VSphere et aller dans "Modifier les paramètres sur les machines ESX"</summary>

<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618115-5027cf8d-d696-4c0c-a22e-9e8ef3f5023d.png">



</details>

<details>
<summary>7. Aller sur "Adapteur réseau 1" puis sur le menu déroulant "Infrastructure" 
et choisir "Parcourir"</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618166-d08c60fa-c782-49ed-a169-6c38afec6db3.png">



</details>

<details>
<summary>8. Dans "Sélectionner un réseau", sélectionner "EsxStudents" et cliquer sur ok</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200618530-0d58d941-1480-46e7-ae65-416d2c4ff314.png">



</details>

<details>
<summary>9. Se rendre dans "Commutateurs virtuels" et cliquer sur "Ajouter une mise en réseau".</summary>

![image](https://user-images.githubusercontent.com/75579209/200623700-22168d79-90e7-4002-aa9f-ab662d63f0b7.png)

</details>

<details>
<summary>10. Aller sur la machine 10.128.2.128 puis dans "Ajouter la mise en réseau" et ensuite aller sur "Sélectionner un type de connexion", cocher "Groupe de ports de machine virtuelle pour un commutateur standard" et cliquer enfin sur next</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200623764-0c7e127a-f208-401a-aea5-54ba6a167bb1.png">



</details>

<details>
<summary>11. Aller sur "Sélectionner un périphérique cible" et vérifier que tout est identique à 
l'image avec vSwitch0 et MTU à 1500 (octets)</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200623849-6989f577-b276-4ef6-ba42-bd76691310e0.png">



</details>

<details>
<summary>12. Aller sur "Paramètres de connexion", mettre l'Etiquette réseau à "ServerStudent"
et ID du VLAN à "103" et cliquer sur next</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200624055-56bdc7e1-4b96-4d3d-994c-38ed0ed6a27f.png">



</details>

<details>
<summary>13. Aller sur "Prêt à terminer", vérifier que tout soit identique à l'image et cliquer sur
finish</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200624125-c0a70443-0daf-4f6f-b430-4071bb03df1f.png">



</details>

<details>
<summary>14. Aller ensuite sur le vSwithc0 et dans "Modifier les paramètres" puis dans "Sécurité", mettre tout à "Accepter" et cliquer sur next</summary>

<img width="500" alt="etape1" src="https://user-images.githubusercontent.com/75579209/200624310-5c9a28f2-ef52-4297-bc28-83511fe46ff6.png">



</details>


# On esx

<details>
<summary>1. Sur la machine ESX, créer une nouvelle machine virtuelle puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/200625787-74b43e2b-bbe7-4c6b-90d6-b70cacd34032.png)

</details>

<details>
<summary>2. Renommer la machine comme demandé et sélectionner une version "Microsoft Windows Server 2022" puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/200626381-41aff311-4822-4f4e-8cd0-4d5aff1e3216.png)

</details>

<details>
<summary>3. Sélectionner l'espace de stockage souhaité. Dans notre cas, nous prendrons "DataStore 1" puis cliquer sur suivant.</summary>

![image](https://user-images.githubusercontent.com/75579209/200626564-4c01ae07-8ed7-4421-b04a-7b2e51a6b7d6.png)

</details>

<details>
<summary>4. Modifier les valeurs CPU à 2, Mémoire à 2Go, Disque dur à 60Go et mettre l'adaptateur réseau sur "ServerStudent". Sélectionner également dans lecteur de CD/DVD l'ISO provenant d'un fichier ISO banque de données.</summary>

![image](https://user-images.githubusercontent.com/75579209/200626838-031852f9-5466-4d29-863a-e0f0c233d3fc.png)

</details>

<details>
<summary>5. Sélectionner l'ISO "SERVER_EVAL" qui se trouve dans ISO puis cliquer sur sélectionner. Il s'agit de votre ISO Windows Server 2022.</summary>

![image](https://user-images.githubusercontent.com/75579209/200626975-76233160-11d4-455c-8f2e-c118385a7608.png)

</details>

<details>
<summary>6. Une fois toutes les étapes effectuées, vérifier que toutes les informations sont correctes et cliquer sur Terminer.</summary>

![image](https://user-images.githubusercontent.com/75579209/200627026-98a41e95-efc7-4c09-825b-f98b84845d54.png)

</details>

<details>
<summary>7. Dans "Information générales", installer les VMwares Tools.</summary>

![image](https://user-images.githubusercontent.com/75579209/200627162-bca61d55-e494-49ea-b1d0-80da3ed6eb26.png)

</details>

<details>
<summary>8. Démarrer la machine virtuelle Windows Server.</summary>

![image](https://user-images.githubusercontent.com/75579209/200627286-38fc94fc-a694-4ebf-8bb8-6e99519320a5.png)

</details>

# Active directory

![Capture d’écran (25)](https://user-images.githubusercontent.com/64150556/207321930-3735a38d-ab2d-4d4e-b3f4-334463cf0f17.png)





