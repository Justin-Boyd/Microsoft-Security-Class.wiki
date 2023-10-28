    `# Bypassing execution policy`
    `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Unrestricted -Force`

    `# Define user details`
    `$users = @(`
        `@{FirstName="John"; LastName="Doe"; UserName="johnd"; Password="P@ssw0rd1"},`
        `@{FirstName="Jane"; LastName="Smith"; UserName="janes"; Password="P@ssw0rd2"},`
        `@{FirstName="Zak"; LastName="Johnson"; UserName="zakj"; Password="P@ssw0rd3"},`
        `@{FirstName="Joshua"; LastName="Williams"; UserName="joshuaw"; Password="P@ssw0rd4"},`
        `@{FirstName="Tom"; LastName="Brown"; UserName="tomb"; Password="P@ssw0rd5"}`
    `)`

    `# Set domain name`
    `$domain = "cyber.local"`

    `# Loop through users and add them to Active Directory`
    `foreach ($user in $users) {`
        `$userPrincipal = $user.UserName + "@" + $domain`
        `New-ADUser -SamAccountName $user.UserName -UserPrincipalName $userPrincipal -Name ($user.FirstName + " " + $user.LastName) -GivenName $user.FirstName -Surname $user.LastName -AccountPassword (ConvertTo-SecureString $user.Password -AsPlainText -Force) -Enabled $true -PassThru`
    `}`

    `# Reset execution policy to its original state`
    `Set-ExecutionPolicy -Scope CurrentUser -ExecutionPolicy Restricted -Force`