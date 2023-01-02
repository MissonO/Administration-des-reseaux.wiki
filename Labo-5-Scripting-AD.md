# Scripting 

## Script 1 :  Création automatique des comptes utilisateurs Active Directory.

<details>
<summary>Script 1</summary>

````
```
$CSVFile = "C:\Scripts\AD_USERS\Utilisateurs.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){

    $UtilisateurPrenom = $Utilisateur.Prenom
    $UtilisateurNom = $Utilisateur.Nom
    $UtilisateurLogin = ($UtilisateurPrenom).Substring(0,1) + "." + $UtilisateurNom
    $UtilisateurEmail = "$UtilisateurLogin@it-connect.fr"
    $UtilisateurMotDePasse = "IT-Connect@2020"
    $UtilisateurFonction = $Utilisateur.Fonction

    # Vérifier la présence de l'utilisateur dans l'AD
    if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurLogin})
    {
        Write-Warning "L'identifiant $UtilisateurLogin existe déjà dans l'AD"
    }
    else
    {
        New-ADUser -Name "$UtilisateurNom $UtilisateurPrenom" `
                    -DisplayName "$UtilisateurNom $UtilisateurPrenom" `
                    -GivenName $UtilisateurPrenom `
                    -Surname $UtilisateurNom `
                    -SamAccountName $UtilisateurLogin `
                    -UserPrincipalName "$UtilisateurLogin@it-connect.local" `
                    -EmailAddress $UtilisateurEmail `
                    -Title $UtilisateurFonction `
                    -Path "OU=Personnel,DC=IT-CONNECT,DC=LOCAL" `
                    -AccountPassword(ConvertTo-SecureString $UtilisateurMotDePasse -AsPlainText -Force) `
                    -ChangePasswordAtLogon $true `
                    -Enabled $true

        Write-Output "Création de l'utilisateur : $UtilisateurLogin ($UtilisateurNom $UtilisateurPrenom)"
    }
}
```
````
</details>

## Script 2 :  Désactiver automatiquement des comptes utilisateurs AD.

<details>
<summary>Script 2</summary>

````
```
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$CSVFile = "C:\Scripts\DISABLE_AD_USERS\Utilisateurs.csv"
$CSVData = Import-CSV -Path $CSVFile -Delimiter ";" -Encoding UTF8

Foreach($Utilisateur in $CSVData){
    $UtilisateurUsername = $Utilisateur.Username

   # On vérifie l'existence d'un utilisateur 
   if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-2,DC=lab")
   {
       # Si l'utilisateur existe
       Disable-ADAccount $UtilisateurUsername
       Write-Output "L'utilisateur $UtilisateurUsername a été désactivé"
   }
   else
   {
        # Si l'utilisateur n'existe pas
        Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
   }
}
```
````
</details>

## Script 3 : Débloquer le compte d’un utilisateur ayant dépassé le nombre de tentatives de login erroné.

<details>
<summary>Script 3</summary>

````
```
# Import du module ActiveDirectory 
# https://learn.microsoft.com/en-us/powershell/module/activedirectory/?view=windowsserver2022-ps
Import-Module ActiveDirectory

$UtilisateurUsername = $args[0] 

# On vérifie l'existence d'un utilisateur 
if (Get-ADUser -Filter {SamAccountName -eq $UtilisateurUsername} -SearchBase "OU=utilisateurs,DC=l2-2,DC=lab")
{
    # Si l'utilisateur existe
    Unlock-ADAccount $UtilisateurUsername
    Write-Output "L'utilisateur $UtilisateurUsername a été débloqué"
}
else
{
    # Si l'utilisateur n'existe pas
    Write-Warning "L'utilisateur $UtilisateurUsername n'existe pas"
}

```
````
</details>

## Script 4 : Modifier automatiquement des informations sur des comptes utilisateur.

<details>
<summary>Script 4</summary>

````
```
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
````


