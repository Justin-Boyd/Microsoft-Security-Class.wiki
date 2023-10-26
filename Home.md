# Configure VBox6 in Windows 11
C:\Windows\system32>bcdedit

    https://www.virtualbox.org/wiki/Download_Old_Builds_6_1 
    Download 6.1.40

    Typical use case: 
    windows 11 installed 
    Hyper-V NOT installed and NOT enabled (including the Hyper-V engine or process). 
    VB 6 will NOT have any issues

    If Hyper-V is installed and enabled, run the following code:
    C:\Windows\system32>bcdedit
    bcdedit /set hypervisorlaunchtype off
    immediately reboot! - (you will lose session. Just join back)

# Kahoots

* MS - Class 1 - Windows Client - Short Version - 
* MS - Class 2 - Windows Server -
* MS - CLASS 3 - DNS - 
* MS - Class 4 - Active Directory - 
* MS - Class 5 - GPO - 
* MS - Class 6 - DHCP - 
* MS - class 7 - Powershell - 
* MS - Class 8 - Files and Shares - 
* MS - Class 9 - EndPoint Security - 
* MS - Class 10 - Security policies - 
* MS - Final Exam Kahoot - 

# Important terms

* Domain: Collection of objects -> users, groups, computers
* Domain Controllers -> server with Active Directory
* Tree -> collection of domains (trees share the same namespace)
* Forest -> collection of trees
* Global Catalog -> an address book

# Changing Windows Server Admin Password

* Win + U : Utility Hack - http://www.zeigen.com/shortcuts/2007/07/23/utility-manager/#:~:text=The%20Windows%20key%20plus%20the%20letter%20U%20runs,Narrator%2C%20which%20can%20read%20aloud%20text%20on%20screen.

    ren Utilman.exe Utilman.exe.backup
    cmd cmd.exe Utilman.exe
    dir

    exit

    for server:
    net user administrator Pa$$w0rd

    for domain:
    net user administrator Pa$$w0rd /domain

## 32 bit issue

https://www.nextofwindows.com/why-virtualbox-only-show-32-bit-os-install-optionshow-to-fix-it#:~:text=Launch%20VirtualBox%2C%20and%20create%20a%20new%20virtual%20machine,the%20hardware%20to%20efficiently%20running%20those%20virtual%20machines.

## Work from Home

* https://www2.deloitte.com/uk/en/pages/press-releases/articles/home-sweet-home-almost-three-quarters-of-workers-in-financial-services-rate-their-working-from-home-experience-as-positive.html
* https://www.mckinsey.com/capabilities/strategy-and-corporate-finance/our-insights/how-covid-19-has-pushed-companies-over-the-technology-tipping-point-and-transformed-business-forever
* massive increase in data breaches in 2020
* cyber criminals are mainly after identities.
* Windows Active Directory was first released on February 17, 2000
* Identity is the new perimeter

# Cyber Security report for 2021

* https://content.fireeye.com/predictions/rpt-security-predictions-2021

# 300% Increase in Cybercrime in 2020 - FBI

* https://www.imcgrupo.com/covid-19-news-fbi-reports-300-increase-in-reported-cybercrimes/

# Solarwinds Attack

* https://www.mandiant.com/resources/blog/evasive-attacker-leverages-solarwinds-supply-chain-compromises-with-sunburst-backdoor

# Questions

* How to implement SSO?
* How to implement identity in a hybrid environment (Cloud / on - prem)
* How to maintain compliance?
* How to respond to a breach

## Directory services

    A directory to stores user identity data
    Tools to provision, modify, and delete users and privileges
    A service to regulate access and privileges
    Capability for auditing and reporting

# Nobelium attack

    https://bit.ly/3wl8fvx
    https://bit.ly/3BJfbDv
    https://bit.ly/3bI09Dx

## SSO Options

* Set up Active Directory Federation Service (ADFS) and configure SAML-based authentication to provide SSO. -- we need to maintain additional infrastructure
* Sync on-prem identities to Azure AD and integrate an SaaS application with Azure Active Directory. -- OAuth2, SAML, and WS-*. --Azure MFA, password-less authentication, Azure PIM, Azure Identity Governance, and Conditional Access

# Network config
Windows Servers, Windows 10, and Windows 7 : Internal Network = intnet

# Firewall

    Windows Firewall should be Turned off.
    For the Windows 2016, Windows 10, and Windows 7 computers:
    ● CMD prompt -> firewall.cpl
    ● Turn Windows Firewall on or off
    For the Windows 2016 Core (Non-GUI version) computer:
    ● CMD Prompt -> netsh advfirewall show allprofiles

# ntds.dit

* Multi master database
* Based on Joint Engine Technology (JET)
* Stores digital identities

# Replication of data

* outbound replication - A DC advertise the changes being made
* inbound replication - when a DC accepts changes advertised by neighboring DCs

# note

Microsoft publishes Active Directory Service Interfaces (ADSI) with a set of Component Object Model (COM) interfaces which can be used to access AD service features from different network providers.

# Active Directory Components
## Logical components

* container object ->
* leaf object -> no other child object

## Forest

* A security boundary
* A really large administrative boundary
* A complete AD instance
* May contain one or more than one domain / domain trees
* Domains in an AD will have two way trust relationship
* When we create the first domain in the AD, it creates the FOREST
* The first domain becomes the forest ROOT domain

```mermaid
graph TD;
  cloud.local<-->supportcloud.local;
  cloud.local<-->trainingcloud.local;
```

## New AD service version?

* new features are bound to the forest and domain functional levels
* prior to windows server 2012 R2, forest functional level upgrade was one way only. Today, rollback is possible (with exceptions)
* forest functional level is based on the oldest DC version in organizations network.

## Domain

* it is a security boundary
* also an administrative boundary
* a partition of AD

## Domain Tree

* collection of domains
* parent (root) - child (subdomain) relationship

## OU

* when we create a DC, some default OS are created : users, computers, and domain controllers
* An OU helps to apply group policies to a selected group of objects

```mermaid
graph TD;
  rootOU-->Georgia;
  Georgia-->Atlanta
  Georgia-->Cummings;
```

## Physical components
### Domain controller Server

* Domain controller - contains the AD partitions that needs to be replicated to other DCs in the same domain.
* Windows NT -> single master schema
* Windows serer 2000 onward -> supports multi master mode

### Global Catalog Sever

* holds the full writable copy of objects in its host domain
* also contains the partial copy of the objects in other domains in the same forest
* When we install the first domain controller, it becomes the global catalog server
* We can promote other domain controllers as global catalog servers

### Active Directory Sites

* defines the physical topology of the network.
* Example: separate building, city or country
* If a new subnet is added, this info must be updated in the AD DS site subnet section as well.

### Container Object

Container objects can store other objects in AD. The domain itself is an example of a container object.

## GUID and SID

* globally unique identifier (GUID) and a security identifier (SID).
* ObjectGUID is a 128-bit value and is applied to each and every object in AD.

    Get-ADUser username

* The SID value for an object is unique within its domain
* This ACL uses the SID values.

## Distinguished Names

There are three types of AD naming attributes needed to generate distinguishing names:

* organizationName (O) or organizationalUnitName (OU)
* domainComponent (DC): naming attribute for the domain and the DNS. If the DNS name for the domain is cloud.com, the domain components for it will be DC=cloud,DC=com.
* commonName (CN)

    CN=Robert Holmes,CN=Users,DC=cloud,DC=com

The relative distinguished name (RDN) is a unique value within its parent container. RDN for the object is CN=Robert Holmes

## AD Server Roles

* Active Directory Domain Services (AD DS)
* Active Directory Federation Services (AD FS)
* Active Directory Lightweight Directory Services (AD LDS)
* Active Directory Rights Management Services (AD RMS)
* Active Directory Certificate Services (AD CS)

    Get-WindowsFeature command will list all the roles and sub-features that are available,
    Install-WindowsFeature AD-Domain-Services
    Install-WindowsFeature AD FS-Federation
    Install-WindowsFeature ADLDS
    Install-WindowsFeature ADRMS
    Install-WindowsFeature AD-Certificate

# Note!!

Up to the Windows Server 2016 release, there have been new forest and domain functional levels. Windows Server 2019 and forward, there are no new forest or domain functional levels.

* AD has time-based group memberships, account delegation, Just-in-Time (JIT), and Just-Enough Administration (JEA) to enforce least-privilege access.
* Microsoft Identity Manager (for PAM)
* Microsoft Defender for Identity (for monitoring)
* Microsoft Defender for Endpoint

## Windows Server 2003 is no longer supported by Microsoft

## FRS was replaced by Distributed File System Replication (DFSR)

* DFSR has been the default method used for SYSVOL folder replication.
* SYSVOL contains public files from a domain that need to be replicated to other domain controllers in the domain such as files required for group policies and user login scripts.
* But if you're migrating from a Windows 2003 domain environment, FRS-to-DFSR migration is also required.

# LSASS

Local Security Authority Subsystem Service (LSASS) stores credentials in its memory for active Windows sessions.

## Time Based Group Membership

since, server 2016: A user is added to a group with a Time-to-Live (TTL) value and, once it expires, the user is removed from the group automatically

* expiring links feature.

    Get-ADForest | fl Name,ForestMode
    Enable-ADOptionalFeature 'Privileged Access Management Feature' -Scope ForestOrConfigurationSet -Target cloud.com
    Get-ADGroupMember "Robert Holmes"
    Add-ADGroupMember -Identity 'Domain Admins' -Members 'acurtiss' -MemberTimeToLive (New-TimeSpan -Minutes 60)

* Windows Server 2019 & 2022 support the leap second and comply with US and European Union accuracy and traceability regulatory requirements.
* Starting from Windows Server 2019, we have a new time provider called Precision Time Protocol (PTP)

## SLD

SLDs are domain names that don't have DNS suffixes such as .com, .org, or .net