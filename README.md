# Azure Windows Server VM Creation

A systems administration project demonstrating the end to end provisioning and configuration of a Windows Server 2025 Datacenter virtual machine on Microsoft Azure. The VM is promoted to a Domain Controller running Active Directory Domain Services (AD DS) and DNS, with a full organizational unit structure, user accounts, shared folder permissions, and Group Policy Objects (GPOs) configured to meet enterprise standards.

## Project Overview

This project was completed as part of the Information Technology program at Ensign College. It covers the complete process of deploying a production style Windows Server environment in the cloud, including user management, file sharing with NTFS permissions, and Group Policy configuration. The domain used is **ensignsuccess.corp**.

**VM Specifications:**

| Property | Value |
|---|---|
| VM Name | SSC-DC01 |
| Operating System | Windows Server 2025 Datacenter |
| Region | South Africa North (Zone 1) |
| Size | Standard B2ls v2 |
| vCPUs | 2 |
| Memory | 4 GiB |
| Resource Group | FinalProject-RG |
| Subscription | Azure for Students |

## Features

**Virtual Machine Provisioning**
- Created and deployed a Windows Server 2025 Datacenter VM using the Azure Portal
- Configured the VM with the Azure for Students subscription in a dedicated resource group (FinalProject-RG)
- Connected to the VM via Remote Desktop Protocol (RDP)

**Active Directory Domain Services (AD DS)**
- Installed AD DS and promoted the server to a Domain Controller
- Created the **ensignsuccess.corp** domain with a new Active Directory forest
- Configured organizational units (OUs) to separate users, computers, and admin accounts

**User Account Management**
- Created 7 user accounts: 1 Center Manager, 5 Student Advisors, and 1 backup Domain Administrator
- Created security groups (SSC_Manager, SSC_Advisors, SSC_AllStaff) for role based access control
- Added the backup admin account to the Domain Admins group

**Shared Folders and NTFS Permissions**
- Created "Advising Documents" and "Admin Reports" shared folders with text files
- Configured NTFS permissions so Advisors and the Manager can read and write to Advising Documents
- Restricted Admin Reports so only the Manager can read and write

**Group Policy Objects (GPOs)**
- Created "SSC Desktop and Browser Standardization" GPO linked to the Computers OU
- Set the desktop wallpaper to the Ensign College logo with loopback processing in Merge mode
- Configured Microsoft Edge homepage to https://www.ensign.edu/information-technology via registry policies
- Set password policy in the Default Domain Policy: minimum 12 characters with complexity enabled

## Architecture

```
Azure Cloud (South Africa North Region)
|
+-- Resource Group: FinalProject-RG
    |
    +-- Virtual Network (VNet)
    |   +-- Subnet
    |       +-- Network Interface (NIC)
    |
    +-- Network Security Group (NSG)
    |   +-- Inbound Rule: Allow RDP (3389)
    |
    +-- Public IP Address
    |
    +-- Virtual Machine: SSC-DC01
        +-- OS: Windows Server 2025 Datacenter
        +-- Size: Standard B2ls v2 (2 vCPUs, 4 GiB RAM)
        |
        +-- Roles and Features
        |   +-- Active Directory Domain Services (AD DS)
        |   +-- DNS Server
        |
        +-- Domain: ensignsuccess.corp
            |
            +-- Student Success Center (OU)
                +-- Users
                |   +-- Center Manager (Sarah Johnson)
                |   +-- Student Advisors (5 advisors)
                +-- Computers
                |   +-- Manager PCs
                |   +-- Advisor PCs
                +-- Admin Accounts (Backup Admin)
```

## Screenshots

### 1. Azure VM Creation

The Azure Portal during VM creation, showing the subscription, resource group, VM name, and region configuration.

![Azure VM Creation](screenshots/01-azure-vm-creation.png)

### 2. VM Running in Azure Portal

The Azure Portal overview page confirming SSC-DC01 is running with Windows Server 2025 Datacenter, Standard B2ls v2 size, and South Africa North location.

![Azure Portal VM Running](screenshots/02-azure-portal-vm-running.png)

### 3. Server Manager Dashboard

After connecting via RDP, the Server Manager dashboard confirms the server is operational with AD DS and DNS roles installed.

![Server Manager Dashboard](screenshots/03-server-manager-dashboard.png)

### 4. Active Directory Domain Verification

Active Directory Users and Computers showing the **ensignsuccess.corp** domain was created successfully.

![AD Domain Verification](screenshots/04-ad-domain-verification.png)

### 5. Organizational Unit (OU) Structure

The complete OU tree under Student Success Center, showing Users (Center Manager, Student Advisors), Computers (Manager PCs, Advisor PCs), and Admin Accounts.

![OU Structure](screenshots/05-ou-structure.png)

### 6. Shared Folders Overview

The Shares directory on the C: drive containing both the Advising Documents and Admin Reports folders with their text files.

![Shared Folders](screenshots/07-shared-folders-overview.png)

### 7. Advising Documents Folder Contents

The Advising Documents folder containing the Final Advising text file.

![Advising Documents Contents](screenshots/08-advising-documents-contents.png)

### 8. Admin Reports Folder Contents

The Admin Reports folder containing the Final Admin Report text file.

![Admin Reports Contents](screenshots/09-admin-reports-contents.png)

### 9. Advising Documents Share Permissions

The Advising Documents folder sharing properties, showing it is shared on the network.

![Advising Docs Sharing](screenshots/10-advising-docs-sharing.png)

### 10. Advising Documents NTFS Permissions

The Security tab showing SSC_AllStaff (Manager and all Advisors) has Modify permissions on the Advising Documents folder.

![Advising Docs NTFS Permissions](screenshots/11-advising-docs-ntfs-permissions.png)

### 11. Admin Reports Share Permissions

The Admin Reports folder sharing properties, showing it is shared on the network.

![Admin Reports Sharing](screenshots/12-admin-reports-sharing.png)

### 12. Admin Reports NTFS Permissions

The Security tab showing only SSC_Manager has Modify permissions on the Admin Reports folder. No other staff members have access.

![Admin Reports NTFS Permissions](screenshots/13-admin-reports-ntfs-permissions.png)

### 13. GPO Linked to Computers OU

The SSC Desktop and Browser Standardization GPO linked to the Computers OU under Student Success Center.

![GPO Linked to Computers OU](screenshots/14-gpo-linked-to-computers-ou.png)

### 14. Desktop Wallpaper GPO Setting

The Desktop Wallpaper policy enabled and pointing to the Ensign College logo at the UNC path on the server. Wallpaper style is set to Fill.

![Desktop Wallpaper GPO](screenshots/15-desktop-wallpaper-gpo.png)

### 15. Loopback Processing Mode

Loopback processing enabled in Merge mode, which allows the User Configuration wallpaper setting to apply through the Computer OU.

![Loopback Processing](screenshots/16-loopback-processing-mode.png)

### 16. Browser Homepage GPO (Edge Registry Settings)

The GPO Settings tab showing the Edge homepage registry values: HomepageLocation set to https://www.ensign.edu/information-technology, RestoreOnStartup set to open specific URLs.

![Edge Homepage Registry](screenshots/17-edge-homepage-registry.png)

### 17. Password Policy Settings

The Default Domain Policy password settings showing a minimum of 12 characters, complexity enabled, password history of 10, maximum age of 90 days, and minimum age of 1 day.

![Password Policy](screenshots/18-password-policy-settings.png)

## Technologies Used

- **Microsoft Azure** — Cloud platform for hosting and managing the virtual machine
- **Windows Server 2025 Datacenter** — Server operating system running AD DS, DNS, and file services
- **Azure Portal** — Web based interface for provisioning and managing Azure resources
- **PowerShell** — Scripting language used for creating OUs, users, security groups, shared folders, NTFS permissions, and GPO registry settings
- **Active Directory Domain Services** — Directory service for managing users, computers, groups, and policies
- **DNS Server** — Name resolution service for the ensignsuccess.corp domain
- **Group Policy Management** — Centralized configuration management for desktop wallpaper, browser homepage, and password policy
- **NTFS and Share Permissions** — File level and share level access control for the Advising Documents and Admin Reports folders

## Getting Started

### Prerequisites

- An Azure subscription (Azure for Students or Pay As You Go)
- Remote Desktop client for connecting to the VM
- Basic knowledge of Windows Server administration and Active Directory

### Step 1: Create the Virtual Machine

1. In the Azure Portal, click **Create a resource** and select **Windows Server 2025 Datacenter**
2. Configure the VM:
   - Resource group: `FinalProject-RG`
   - VM name: `SSC-DC01`
   - Region: Choose a region close to you
   - Size: `Standard_B2ls_v2` (2 vCPUs, 4 GiB RAM)
   - Allow RDP (3389) in inbound ports
3. Click **Review + Create** and then **Create**
4. Connect to the VM using RDP

### Step 2: Install AD DS and Promote to Domain Controller

```powershell
# Install Active Directory Domain Services
Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Promote to Domain Controller with a new forest
Install-ADDSForest `
  -DomainName "ensignsuccess.corp" `
  -DomainNetbiosName "ENSIGNSUCCESS" `
  -InstallDns:$true `
  -Force:$true
```

### Step 3: Create Organizational Units

```powershell
Import-Module ActiveDirectory
$domainDN = "DC=ensignsuccess,DC=corp"

# Create top level OU
New-ADOrganizationalUnit -Name "Student Success Center" -Path $domainDN
$sscOU = "OU=Student Success Center,$domainDN"

# Create sub OUs
New-ADOrganizationalUnit -Name "Users" -Path $sscOU
New-ADOrganizationalUnit -Name "Computers" -Path $sscOU
New-ADOrganizationalUnit -Name "Admin Accounts" -Path $sscOU
New-ADOrganizationalUnit -Name "Center Manager" -Path "OU=Users,$sscOU"
New-ADOrganizationalUnit -Name "Student Advisors" -Path "OU=Users,$sscOU"
New-ADOrganizationalUnit -Name "Manager PCs" -Path "OU=Computers,$sscOU"
New-ADOrganizationalUnit -Name "Advisor PCs" -Path "OU=Computers,$sscOU"
```

### Step 4: Create Security Groups and User Accounts

```powershell
$sscOU = "OU=Student Success Center,DC=ensignsuccess,DC=corp"
$password = ConvertTo-SecureString "YourStrongPassword!" -AsPlainText -Force

# Create security groups
New-ADGroup -Name "SSC_AllStaff" -GroupScope Global -GroupCategory Security -Path $sscOU
New-ADGroup -Name "SSC_Advisors" -GroupScope Global -GroupCategory Security -Path $sscOU
New-ADGroup -Name "SSC_Manager" -GroupScope Global -GroupCategory Security -Path $sscOU

# Create 1 Center Manager
New-ADUser -Name "Sarah Johnson" -SamAccountName "sjohnson" `
  -Path "OU=Center Manager,OU=Users,$sscOU" `
  -AccountPassword $password -Enabled $true

# Create 5 Student Advisors
New-ADUser -Name "David Lee" -SamAccountName "dlee" `
  -Path "OU=Student Advisors,OU=Users,$sscOU" `
  -AccountPassword $password -Enabled $true
# (Repeat for Maria Garcia, James Wilson, Emily Chen, Robert Taylor)

# Create 1 Backup Domain Administrator
New-ADUser -Name "Admin Backup" -SamAccountName "adminbackup" `
  -Path "OU=Admin Accounts,$sscOU" `
  -AccountPassword $password -Enabled $true

# Add users to groups
Add-ADGroupMember -Identity "SSC_Manager" -Members "sjohnson"
Add-ADGroupMember -Identity "SSC_AllStaff" -Members "sjohnson","dlee","mgarcia","jwilson","echen","rtaylor"
Add-ADGroupMember -Identity "SSC_Advisors" -Members "dlee","mgarcia","jwilson","echen","rtaylor"
Add-ADGroupMember -Identity "Domain Admins" -Members "adminbackup"
```

### Step 5: Create Shared Folders with Permissions

```powershell
# Create folders and files
New-Item -Path "C:\Shares\Advising Documents" -ItemType Directory -Force
New-Item -Path "C:\Shares\Admin Reports" -ItemType Directory -Force
New-Item -Path "C:\Shares\Advising Documents\Final Advising.txt" -ItemType File -Force
New-Item -Path "C:\Shares\Admin Reports\Final Admin Report.txt" -ItemType File -Force

# Share folders
New-SmbShare -Name "Advising Documents" -Path "C:\Shares\Advising Documents" `
  -FullAccess "ENSIGNSUCCESS\SSC_AllStaff"
New-SmbShare -Name "Admin Reports" -Path "C:\Shares\Admin Reports" `
  -FullAccess "ENSIGNSUCCESS\SSC_Manager"

# Set NTFS permissions (disable inheritance, add specific access)
# Advising Documents: SSC_AllStaff gets Modify
# Admin Reports: Only SSC_Manager gets Modify
```

### Step 6: Configure Group Policy Objects

```powershell
Import-Module GroupPolicy
$sscOU = "OU=Student Success Center,DC=ensignsuccess,DC=corp"

# Create and link Desktop/Browser GPO to Computers OU
$gpo = New-GPO -Name "SSC Desktop and Browser Standardization"
New-GPLink -Name $gpo.DisplayName -Target "OU=Computers,$sscOU"

# Set Edge homepage via registry
Set-GPRegistryValue -Name "SSC Desktop and Browser Standardization" `
  -Key "HKLM\SOFTWARE\Policies\Microsoft\Edge" `
  -ValueName "HomepageLocation" -Type String `
  -Value "https://www.ensign.edu/information-technology"

# Configure password policy in Default Domain Policy
Set-ADDefaultDomainPasswordPolicy -Identity "ensignsuccess.corp" `
  -MinPasswordLength 12 -ComplexityEnabled $true `
  -PasswordHistoryCount 10 -MaxPasswordAge "90.00:00:00"
```

## Lessons Learned

- Gained hands on experience provisioning cloud infrastructure using Microsoft Azure and managing resources within a student subscription budget
- Understood how Active Directory Domain Services, DNS, OUs, and security groups work together to create an organized and secure IT environment
- Learned the difference between User Configuration and Computer Configuration in Group Policy, and why loopback processing is needed when applying user settings through a Computer OU
- Discovered that password policies must be configured in the Default Domain Policy to be enforced correctly across the domain
- Practiced using PowerShell to automate user creation, OU setup, permission configuration, and GPO registry settings

## Future Improvements

- Configure DHCP for automatic IP address assignment within the domain
- Set up a secondary Domain Controller for redundancy and fault tolerance
- Implement Azure Backup for disaster recovery
- Add Fine Grained Password Policies for different user groups
- Automate the entire deployment using Terraform or ARM/Bicep templates

## Author

**Nkosinathi Nkosi**

- GitHub: [@Nattie-Nkosi](https://github.com/Nattie-Nkosi)

## License

This project is open source and available under the [MIT License](LICENSE).
