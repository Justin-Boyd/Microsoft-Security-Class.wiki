# Users and Groups

    New-ADOrganizationalUnit IT
    New-ADUser –Name “Hero” –SamAccountName “hero” –path “OU=IT, DC=Cyber, DC=local”
    Set-ADAccountPassword Hero
    Enable-ADAccount Hero

    New-ADGroup “IT-GRP” –path “ou=IT, dc=Cyber, dc=local” –GroupScope Global –GroupCategory Security
    Add-ADGroupMember “IT-GRP” –Members Hero
    Set-ADUser Hero –Department “IT”

    Get-ADUser Hero –Properties *
    Get-ADGroupMember IT-GRP

# Add Bunch of Users

    $Users = Import-Csv -Path C:\Users\Administrator\Desktop\test\Userlist.csv         
    foreach ($User in $Users)            
    {            
        $Displayname = $User.'Firstname' + " " + $User.'Lastname'            
        $UserFirstname = $User.'Firstname'            
        $UserLastname = $User.'Lastname'            
        $OU = $User.'OU'            
        $SAM = $User.'SAM'            
        $UPN = $User.'Firstname' + "@" + $User.'Domain'            
        $Department = $User.'Department'            
        $Password = $User.'Password'            
        New-ADUser -Name "$Displayname" -DisplayName "$Displayname" -SamAccountName $SAM -UserPrincipalName $UPN -GivenName "$UserFirstname" -Surname "$UserLastname" -Department "$Department" -AccountPassword (ConvertTo-SecureString $Password -AsPlainText -Force) -Enabled $true -Path "$OU" -ChangePasswordAtLogon $false –PasswordNeverExpires $true 
    } 

# Test users

    Firstname,Lastname,Domain,SAM,OU,Password,Department
    hero1,Snow1,Cyber.local,hero1,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
    hero2,Snow2,Cyber.local,hero2,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
    hero3,Snow3,Cyber.local,hero3,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
    hero4,Snow4,Cyber.local,hero4,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
    hero5,Snow5,Cyber.local,hero5,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT

# Manual Tasks

    New-ADUser –Name Test1 –SamAccountName Test1 –path “OU=IT,DC=Cyber, DC=local”
    New-ADUser –Name Test2 –SamAccountName Test2 –path “OU=IT,DC=Cyber, DC=local”

    Get-ADUser –Filter * -SearchBase “OU=IT, DC=Cyber, DC=local” –SearchScope subtree
    
    # https://shellgeek.com/get-aduser-filter-examples/
    
    Get-ADUser -Filter "Department -like 'IT'"
    Get-ADUser -Filter {Name -like 'hero'}
    Get-ADUser -Filter {Department -like 'IT'}
    Get-ADUser -Filter {Department -notlike '*'} -SearchBase “OU=IT, DC=Cyber, DC=local” –SearchScope subtree
    Get-ADUser -Filter {Department -notlike '*'} –SearchBase “ou=IT, dc=Cyber, dc=local” | Set-ADUser –Department “IT”