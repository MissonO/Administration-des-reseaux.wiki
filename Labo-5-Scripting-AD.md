# Scripting 

### Script 1 :  Création automatique des comptes utilisateurs Active Directory.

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
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurUsername `
                    -Path "OU=utilisateurs,DC=L2-2,DC=lab" `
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

<details>
<summary>Script 3</summary>


```shell
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$UtilisateurUsername = $args[0] 

if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-2,DC=lab")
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

<details>
<summary>Script 4</summary>


```shell
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\MODIFY_AD_USERS\Utilisateurs.csv"

$users = Import-Csv -Path $CSVFile -Header "Username", "NewFirstName", "NewLastName", "NewUsername"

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



