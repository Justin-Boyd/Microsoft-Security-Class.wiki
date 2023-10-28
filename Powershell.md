# Task 1

    # Create OU
    New-ADOrganizationalUnit IT

    # Create a new user
    New-ADUser –Name 'Josep' –SamAccountName 'Josep' –path 'OU=IT, DC=Cyber, DC=local'
    Set-ADAccountPassword Josep
    Enable-ADAccount Josep

     # Create a group
     New-ADGroup 'IT-GRP' –path 'ou=IT, dc=Cyber, dc=local' –GroupScope Global –GroupCategory Security
     Add-ADGroupMember 'IT-GRP' –Members Josep
     Set-ADUser Josep –Department 'IT'
     Get-ADUser Josep –Properties department
     Get-ADUser Josep –Properties *
     Get-ADGroupMember IT-GRP

##  Disable Realtime Protection for Windows Defender

     Set-MpPreference -DisableRealtimeMonitoring $true

# Task 2 - content for C:\Userlist.csv

     Firstname,Lastname,Domain,SAM,OU,Password,Department
     John2,Snow2,Cyber.local,John2,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
     John3,Snow3,Cyber.local,John3,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
     John4,Snow4,Cyber.local,John4,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
     John5,Snow5,Cyber.local,John5,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT
     John6,Snow6,Cyber.local,John6,"OU=IT,DC=Cyber,DC=local",Pa$$w0rd,IT

# Task 2

    $Users = Import-Csv -Path "C:\Userlist.csv"            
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

# Task 3

    New-ADUser –Name Test1 –SamAccountName Test1 –path 'OU=IT, DC=Cyber, DC=local'
    New-ADUser –Name Test2 –SamAccountName Test2 –path 'OU=IT, DC=Cyber, DC=local'
    Get-ADUser –Filter * -SearchBase “OU=IT, DC=Cyber, DC=local” –SearchScope subtree
    Get-ADUser -Filter "Department -like 'IT'"
    Get-ADUser -Filter "Department -eq 'IT'"
    Get-ADUser -Filter {Department -eq 'IT'}
    Get-ADUser -Filter {Department -notlike '*'}
    Get-ADUser -Filter {Department -notlike '*'} –SearchBase 'ou=IT, dc=Cyber, dc=local' | Set-ADUser –Department 'IT'

# Remote Management

    Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {hostname}

    Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {net user invoke_user 'P@ssw.rd1234' /add}
    Invoke-Command -ComputerName Client10 -Credential Cyber\administrator -ScriptBlock {net user}

# Powershell

* Object Oriented
* Task Automation
* Rich scripting environment
* Built into many products, even in AWS!
* Case **INSENSITIVE! **
* Singular for the most part

# How to read - Get-Service

    Get-Service -name "*win*"
    Get-Service | Where-Object {$_.status -eq "stopped"}
    Get-Service | get-member 
    Get-Service | stop-service -whatif (DO NOT RUN WITHOUT -whatif)
    Get-Service | stop-service -confirm (DO NOT RUN WITHOUT -confirm)



    Status   Name               DisplayName
    ------   ----               -----------
    Running  WinDefend          Microsoft Defender Antivirus Service
    Running  WinHttpAutoProxyS… WinHTTP Web Proxy Auto-Discovery Serv…
    Running  Winmgmt            Windows Management Instrumentation
    Stopped  WinRM              Windows Remote Management (WS-Managem…

# Get-Help

    Get-Help Get-Service
    Get-Help Get-Service -Examples
    Get-Help Get-Process -examples

    REMARKS
        To see the examples, type: "Get-Help Get-Service -Examples"
        For more information, type: "Get-Help Get-Service -Detailed"
        For technical information, type: "Get-Help Get-Service -Full"
        For online help, type: "Get-Help Get-Service -Online"

# Get-Command

* Explore on your own

Update Update-Help -UICulture en-US

* Stay up to date

# More commands

    $PSTable
    ls
    Get-ChildItem
    dir
    Get-Host

## function
    
    function add_all
    { 
    $add = [int] (20+30)
    write-output "$add"
    }

    add_all

## Get-Service | stop-service (!! DO NOT RUN) -whatif

* run with the "whatif" or "confirm" flag to test

# Show Command Add-on

# New Remote Powershell Tab

![](https://github.com/Justin-Boyd/Microsoft-Security-Class/blob/main/PS%201.JPG)

# Formatting and Sorting

    get-service | Format-List DisplayName, Status, RequiredServices
    get-service | Format-List *
    get-service | Format-Table DisplayName, Status, RequiredServices 
    get-service | Sort-Object -property status | Format-List *
    get-service | Sort-Object -property status | Format-Table *

# Saving to a file

    get-service | Sort-Object -property status | Format-List * | out-file C:\Users\basua\Documents\ps.txt
    get-service | Sort-Object -property status | Format-Table * | out-file C:\Users\basua\Documents\pstable.txt

# Grid View

    get-service | Out-GridView
    get-service | Sort-Object -property status | Out-GridView
    get-service | select-Object DisplayName, Status, RequiredServices | Out-GridView
    get-service | select-Object * | Out-GridView

# Remote magaement! Run this within the DC

    Get-Service -ComputerName client7
    Get-Service -ComputerName client7 * | Out-GridView
    Get-Service -ComputerName client7 , server1
    Get-Service -ComputerName client7, server1 | format-table
    Get-Service -ComputerName client7, server1 | Sort-Object -property machinename | format-table machinename, name, status

# Execution Policy

    Get-ExecutionPolicy

# Variables

    #If we don't specify the variable type PowerShell will determine the best fit

    [int]$salary = 10
    $salary

    [decimal]$pi=3.17
    $pi* 100

    [single]$tax = 1000.77
    $tax
    [long]$distence_to_the_moon = 100000009.00012
    $distence_to_the_moon

    [string]$name = "student"
    $name

    [char]$letter = "A"
    $letter

    [bool]$is_friday = $false # note this!
    $is_friday

    [DateTime]$birthday = "August 15, 1900"  
    $birthday

    [array]$shoping_cart = "apple", "banana" 
    $shoping_cart

    [hashtable]$employee     = @{Name = "Student"; Age = 40; Height = 6.7 }  
    $employee

    Write-Host "Hello Employee" $employee.Name

    # Variables are scopes as - GLOBAL, LOCAL, SCRIPT and PRIVATE
    # By default, when a variable is created, its scope is set to local.

    $final_score = 100 # local

    $global:salary_increase = 5 #percent

# If conditions

    if (14 -eq 14) {

    Write-Host "all is well"

    }

    if ("14" -eq 14) {
 
    Write-Host "all is well for integers and string mix up!!"

    }


    $int_number = 151
    $string_number ="15"

    if ($int_number -eq $string_number) {
 
    Write-Host "Interesting!"

    } 
    else 
    {

    Write-Host "Super interesting!"

    }

# Getting user input

    $ageInput = Read-Host -Prompt "what is your age? "
    if ($ageInput -lt 16) {
      write-host "You are not allowed to drive"
    }
    else {
      write-host "Apply for a DL"
    }

    $ipAddress = Read-Host -Prompt "Enter an IP"
    if ($ipAddress -match "169.254")
    {
    write-host "APIPA"
    }
    else {

    write-host "Not APIPA"
    }

# Quering a list

    $portList = @(22, 80, 443, 445, 21)
    if ($portList -contains 22) {
        write-host "SSH service is available"
    }

    if (3389 -notin $portList) {
        write-host "RDP is not available"
    }

# Switch statement

    [int]$port = 80
    switch ($port) {
        80 { "HTTP" }
        22 { "SSH" }
        default { "Use secure ports" }
    }

# Loops

    # For Loop
    $port = 22

    for ($i=0; $i -lt $port; $i++)
    {
     Write-Host ($port + $i)
    }


    # While loop
    while ($port -lt 44)
    {
     Write-Host $port
     $port++
    }

    #DO - While - SKIP IT!

    #For Each Loop
    $message = "Powershell is great"

    foreach ($char in $message.ToCharArray()){
    write-host $char
    }

    $message.ToCharArray() | ForEach-Object { Write-Host "$_"}


    # Like Python. Like it!
    $ports = 80, 443, 22
    foreach ($port in $ports){
      Write-Host $port 
    }

# Arrays and Arraylist

    [Array]$myPorts = @(21, 22, 80, 443, 445)

    #[Array]$portsAndServices = @(21, "telnet", 22, "ssh", 80, "http", 443, "https",  445, "smb")
    [System.Collections.ArrayList]$portsAndServices = @(21, "telnet", 22, "ssh", 80, "http", 443, "https",  445, "smb")

    $myPorts.IsFixedSize # True 
    $portsAndServices.IsFixedSize # False

    # count the number of items
    Write-Host "Count:" $portsAndServices.Count

    # 0 based indexing
    Write-Host "SSH Port:" $portsAndServices[2]

    # Array or ArrayList -> they are iterable
    foreach ($item in $portsAndServices)
    {
     Write-Host $item
    }

    # regular for loop

    for ($i=0; $i -lt $portsAndServices.Count; $i++)
    {
    Write-Host $portsAndServices[$i]
    }

    # works for Arraylist
    $portsAndServices.RemoveAt(0)
    $portsAndServices.Remove(21)
    $portsAndServices.Contains(443)
    $portsAndServices.Clear()
    $portsAndServices

# Functions

    # Simple function with no parameter
    function copyRight
    {
        Write-Host "All codes in this series are developed by Mr. Ankan Basu, Cybersecurity Expert"

    }

    # call a function
    copyRight

 
    #function with a parameter, no return value
    function isAPIPA ($ip)
    {
     if ($ip -match "169.254")
    {
        Write-Host "APIPA"
     }
    }

    isAPIPA("169.254.3.4")


    # Function with a parameter and a return value
    function learnIsAPIPA ($ip)
    {
     if ($ip -match "169.254")
    {
        return $true
     }
    }

    learnIsAPIPA("169.254.3.4")

# Classes

    Class Computer {
        #properties
        $hostname
        $ip
        $subnet
        $mac

        #constructor 1
        Computer(){
        }

        # constructor 2
        Computer($hostname, $ip, $subnet, $mac){
            $this.hostname = $hostname
            $this.ip = $ip
            $this.subnet = $subnet
            $this.mac = $mac
        }

        # getter methods
        getHostName() {
            Write-Host $this.hostname
        }

        # setter methods
        setHostName($hostname) {
            $this.hostname = $hostname
        }
    }

    # Instantiate an object
    $com1 = New-Object Computer
    $com1.hostname = "test"
    write-host $com1.hostname
    $com1.getHostName()
    $com1.setHostName("Computer1")
    $com1.getHostName()


    # Instantiate another object
    $com2 = New-Object Computer ("com2", "192.168.1.1",  "255.255.255.0", "22-33-44-55-66-77")
    Write-Host $com2.subnet
    Write-Host $com2.hostname