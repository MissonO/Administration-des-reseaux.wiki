# Scripting 

### Script 1 :  Création automatique des comptes utilisateurs Active Directory.
Ce script permet de gérer la création des comptes utilisateurs dans un fichier CSV.<br>
La structure du fichier CSV est la suivante : Nom d'utilisateur, Prénom, Nom , Mot de passe <br>
Pour exécuter le script manuellement il faut taper ce chemin dans l'invit de commande Powershell :  ...
<details>
<summary>Script 1</summary>


```Shell
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\AD_USERS\Utilisateurs.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username
    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurPassword = $Utilisateur.Password

   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername})
   {
      # Affiche un message si l'utilisateur existe déjà
      Write-Warning "L'identifiant $UtilisateurUsername existe déjà dans l'AD"
   }
   else
   {
             # Création de l'utilisateur
             New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurUsername `
                    -Path "OU=utilisateurs,DC=L2-1,DC=lab" `
                    -AccountPassword(ConvertTo-SecureString $UtilisateurPassword -AsPlainText -Force) `
                    -ChangePasswordAtLogon $false `
                    -PasswordNeverExpires $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurUsername ($UtilisateurNom $UtilisateurPrenom)"
   }
}
```

</details>

### Script 2 :  Désactiver automatiquement des comptes utilisateurs AD.

 Ce Script permet de gérer la désactivation des comptes utilisateurs à partir  d'un fichier CSV. <br>
La structure du ficher CSV est la suivante : Nom d'utilisateur <br>
Pour exécuter le Script manuellement il faut taper ce chemin dans l'invit de commande Powershell : ... 

<details>
<summary>Script 2</summary>

```shell
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\DISABLE_AD_USERS\Utilisateurs.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username

   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-1,DC=lab")
   {
       # Compte désactivé + Message si l'utilisateur existe
       Disable-ADAccount $UtilisateurUsername
       Write-Output "L'utilisateur $UtilisateurUsername a été désactivé"
   }
   else
   {
        # Affichage d'un message si l'utilisateur n'existe pas
        Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
   }
}
```

</details>

### Script 3 : Débloquer le compte d’un utilisateur ayant dépassé le nombre de tentatives de login erroné.

Script 3 : Ce script permet de gérer le déverrouillage des comptes utilisateurs dans un fichier CSV. <br>
La structure du fichier CSV est la suivante : Nom d'utilisateur. <br>
Pour exécuter le script manuellement  il faut taper ce chemin dans l'invit de commande Powershell :...
<details>
<summary>Script 3</summary>


```shell
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$UtilisateurUsername = $args[0] 

if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-1,DC=lab")
{
    # Compte débloqué + Message si l'utilisateur existe
    Unlock-ADAccount $UtilisateurUsername
    Write-Output "L'utilisateur $UtilisateurUsername a été débloqué"
}
else
{
    # Affichage d'un message si l'utilisateur n'existe pas
    Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
}

```

</details>

### Script 4 : Modifier automatiquement des informations sur des comptes utilisateur.

Ce script est utilisé pour gérer les changements de compte d'utilisateur dans un fichier CSV. <br>
La structure du fichier CSV est la suivante. Nom d'utilisateur, Prénom, Nom , Mot de passe. <br>
Pour exécuter le script manuellement il faut taper ce chemin dans l'invit de commande Powershell
<details>
<summary>Script 4</summary>


```shell
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\MODIFY_AD_USERS\Utilisateurs.csv"

$users = Import-Csv -Path $CSVFile -Delimiter ";" -Header "Username", "NewFirstName", "NewLastName", "NewUsername"

Foreach($user in $users) {
    $Username= $user.Username
    $NewFirstName= $user.NewFirstName
    $NewLastName= $user.NewLastName
    $NewUsername= $user.NewUsername

    if (Get-ADUser -Filter {SamAccountName -eq $Username}) {
        try {
            Set-ADUser -Identity (Get-ADUser -Filter {SamAccountName -eq $Username}) -GivenName $NewFirstName -Surname $NewLastName -SamAccountName $NewUsername
            Write-Host "$Username a bien ete modifie"
        }
        catch {
            Write-Host "Une erreur s'est produite lors de la modification de $Username"
        }
    }
    else {
        Write-Host "Il n'y a pas d'utilisateur $Username"
    }
}
```
</details>

# Automatisation

C'est une tâche qui permet d'automatiser sur le serveur le script de création des utilisateurs pour qu'il tourne automatiquement toutes les heures. 
<details>
<summary> Allez dans le planificateur de tâches</summary>
<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211415409-2bfd78e4-f4e6-499e-b5c8-26b310125c13.PNG">
</details>

<details>
<summary>Dans 'Actions' allez sur 'créer une tâche...' </summary>
<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211415727-1e77b72a-f06b-46e7-9ff1-3d36a8578467.PNG">
</details>


<details>
<summary>Ensuite dans 'Général' donnez un nom à la tâche, de préférence un nom en rapport avec la tache et ajoutez une description si nécessaire et enfin sélectionnez 'Exécuter même si l'utilisateur n'est pas connecté'</summary>

<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211412867-44879a66-ca87-44b9-a244-b0548e06b149.png">

</details>

<details>
<summary>Mettez les paramètres pour votre tâche (dire ce qu'on a mit???) et cliquez sur 'ok'</summary>
<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211413420-a6d47b6a-ab27-4570-90f2-66112a36e111.png">

<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211414188-f91eb1fe-3391-4c63-99b6-386f7b1a6bd3.png">
</details>

<details>
<summary>Allez dans 'Actions' et cliquez sur 'Nouveau...', choisissez l'action à exécuter et ensuite ajoutez le chemin vers le bon script. Attention dans 'Programme/script' le chemin doit être celui du powershell et dans 'Ajouter des arguments (facultatifs)' : mettre le chemin absolu du script en question. Après tout cela cliquez sur 'Ok'</summary>


<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211417032-aac2418e-c710-4917-a94a-ecb1ef173a2c.PNG">
</details>




<details>
<summary>Allez dans 'Paramètres' et décochez 'Arrêter la tache si elle s'exécute plus' et cliquez sur 'Ok' si le reste convient</summary>

<img width="400" alt="etape1" src="https://user-images.githubusercontent.com/99193770/211413053-149ea474-9291-4814-ba55-928666c56fe7.png">

</details>


- il vous sera demandé d'entré votre identifiant admin et votre mot de passe
- Vérifiez dans le résumé du 'Planificateur de tâches' si votre tâche s'y trouve et est active. 


 

