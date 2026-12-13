
# IT Home Lab 06 – Windows Server 2022 & Active Directory Administration

## Project Overview

This lab focused on deploying and configuring a Windows Server 2022 virtual machine and developing practical skills in Windows Server administration and Active Directory management. The exercises explored server installation, network configuration, Active Directory Domain Services (AD DS), domain controller deployment, organisational units, domain user accounts and security group management.

The lab also involved configuring the `corp.example` domain, creating an IT and HR departmental structure, managing domain users and investigating DNS configuration issues affecting communication between the Windows Server and Windows 11 client virtual machines.

## Objective

To develop practical Windows Server administration skills and demonstrate how Active Directory can be used to manage domain environments, organise users and departments, create security groups and establish centralised user administration. The lab also aimed to develop an understanding of DNS configuration and domain connectivity troubleshooting within a virtualised Windows network environment.

## Environment & Tools

Operating System: Windows Server 2022 &#x20;  
Virtualisation Platform: Microsoft Hyper-V &#x20;  
Server Name: DC01 &#x20;  
Domain Name: corp.example &#x20;  
Server Role: Active Directory Domain Controller &#x20;  
Virtual Machine Memory: 4GB Dynamic RAM &#x20;  
Virtual Machine Storage: 50GB Virtual Hard Disk &#x20;  
Client Operating System: Windows 11 Pro &#x20;  

Tools and Technologies:

- Windows Server Manager
- Active Directory Domain Services (AD DS)
- Active Directory Users and Computers
- DNS Manager
- Microsoft Hyper-V
- IPv4 Network Configuration
- Windows Server 2022
- Windows 11 Pro
- Active Directory Organisational Units (OUs)
- Active Directory Security Groups

## Tasks & Procedures

### 1. Windows Server 2022 Installation & Configuration

- Deployed a Windows Server 2022 virtual machine using Microsoft Hyper-V.
- Configured the virtual machine with 2 virtual processors and 4GB of dynamic memory.
- Created and configured a 50GB dynamically expanding virtual hard disk.
- Connected the virtual machine to the AD-Lab-Internal virtual network.
- Installed Windows Server 2022 and accessed the initial Server Manager dashboard.

### 2. Server Configuration & Network Preparation

- Configured the Windows Server virtual machine for its role as an Active Directory domain controller.
- Established the server hostname as DC01.
- Investigated the network configuration required for the domain controller and its communication with the Windows 11 client machine.
- Prepared the server environment for Active Directory Domain Services installation.

### 3. Active Directory Domain Services Installation

- Accessed Server Manager to install the Active Directory Domain Services server role.
- Selected the required role services and completed the installation process.
- Investigated the post-deployment configuration requirements for Active Directory.
- Prepared the server for promotion to a domain controller.

### 4. Domain Controller Configuration

- Promoted the Windows Server 2022 machine to a domain controller.
- Configured a new Active Directory forest using the domain name `corp.example`.
- Completed the domain controller configuration and established the Active Directory domain environment.
- Verified the server configuration through Server Manager and the available Active Directory administration tools.

### 5. Active Directory Domain & Organisational Unit Creation

- Accessed Active Directory Users and Computers to investigate the newly created domain structure.
- Created the IT Department organisational unit.
- Created the HR Department organisational unit.
- Organised the Active Directory environment to reflect a basic departmental structure.
- Investigated how organisational units can be used to separate and manage domain objects within an organisation.

### 6. Domain User Account Creation

- Created a domain user account for James Carter.
- Created a domain user account for Sarah Thompson.
- Configured the accounts within the appropriate Active Directory organisational structure.
- Verified the creation of the domain user accounts through Active Directory Users and Computers.
- Investigated how centrally managed domain accounts can be used to administer users across an organisation.

### 7. Active Directory Security Group Management

- Created an Active Directory security group named IT Support Team.
- Added James Carter to the IT Support Team security group.
- Investigated how security groups can be used to organise users and manage access permissions.
- Verified the group membership through Active Directory Users and Computers.

### 8. DNS Configuration & Investigation

- Investigated the DNS configuration associated with the `corp.example` Active Directory domain.
- Accessed DNS Manager to inspect the available DNS zones.
- Identified that the expected `corp.example` DNS zone was missing.
- Attempted to create a new primary DNS zone to support domain name resolution.
- Investigated the resulting DNS configuration error and its effect on the domain environment.

### 9. Windows 11 Client & Domain Connectivity Investigation

- Used the existing Windows 11 Pro virtual machine to investigate communication with the Windows Server domain controller.
- Investigated the client-side DNS configuration required to locate the Active Directory domain.
- Attempted to establish the connection between the Windows 11 client and the `corp.example` domain.
- Identified that unsuccessful DNS resolution prevented the client from locating and joining the domain.
- Recorded the issue as an outstanding configuration problem rather than a successful domain join.

### 10. Final Active Directory Configuration Review

- Reviewed the Windows Server 2022 configuration and Active Directory environment.
- Verified the presence of the `corp.example` domain.
- Reviewed the IT Department and HR Department organisational units.
- Reviewed the James Carter and Sarah Thompson domain user accounts.
- Reviewed the IT Support Team security group and its membership.
- Recorded the outstanding DNS configuration issue affecting Windows 11 client domain connectivity.

## Evidence


Screenshots documenting the Windows Server 2022 installation, Active Directory configuration, organisational unit creation, domain user management, security group administration and DNS troubleshooting exercises are included below.

**Figure 1 – Windows Server 2022 Installation**

Demonstrates the Windows Server 2022 installation environment within Microsoft Hyper-V.

![Figure 1](Screenshots/01-Windows-Server-2022-Installation.png)

**Figure 2 – Active Directory Domain Services Role**

Demonstrates selecting the Active Directory Domain Services server role through Server Manager.

![Figure 2](Screenshots/02-Active-Directory-Domain-Services-Role.png)

**Figure 3 – AD DS Installation Confirmation**

Shows the confirmation stage of the Active Directory Domain Services installation process.

![Figure 3](Screenshots/03-AD-DS-Installation-Confirmation.png)

**Figure 4 – AD DS Installation Successful**

Demonstrates the successful installation of the Active Directory Domain Services server role.

![Figure 4](Screenshots/04-AD-DS-Installation-Successful.png)

**Figure 5 – New Active Directory Forest**

Shows the creation of a new Active Directory forest using the domain name `corp.example`.

![Figure 5](Screenshots/05-New-Active-Directory-Forest.png)

**Figure 6 – Domain Controller Options**

Demonstrates configuring the domain controller options during Active Directory deployment.

![Figure 6](Screenshots/06-Domain-Controller-Options.png)

**Figure 7 – NetBIOS Domain Configuration**

Shows the NetBIOS domain name configuration associated with the `corp.example` domain.

![Figure 7](Screenshots/07-NetBIOS-Domain-Configuration.png)

**Figure 8 – Domain Controller Review Options**

Demonstrates reviewing the selected Active Directory domain controller configuration.

![Figure 8](Screenshots/08-Domain-Controller-Review-Options.png)

**Figure 9 – Domain Controller Prerequisite Checks**

Shows the prerequisite checks performed before promoting the server to a domain controller.

![Figure 9](Screenshots/09-Domain-Controller-Prerequisite-Checks.png)

**Figure 10 – Domain Controller Configuration**

Demonstrates the domain controller configuration process for the new `corp.example` domain.

![Figure 10](Screenshots/10-Domain-Controller-Configuration.png)

**Figure 11 – Active Directory Domain Structure**

Shows the Active Directory domain structure following domain controller deployment.

![Figure 11](Screenshots/11-Active-Directory-Domain-Structure.png)

**Figure 12 – IT Department Organisational Unit**

Demonstrates the creation of the IT Department organisational unit within Active Directory.

![Figure 12](Screenshots/12-IT-Department-Organisational-Unit.png)

**Figure 13 – Department Organisational Units**

Shows the IT and HR departmental organisational units within Active Directory.

![Figure 13](Screenshots/13-Department-Organisational-Units.png)

**Figure 14 – IT Support Security Group**

Demonstrates the creation of the IT Support Team security group.

![Figure 14](Screenshots/14-IT-Support-Security-Group.png)

**Figure 15 – James Carter Domain User Creation**

Shows the creation of the James Carter domain user account.

![Figure 15](Screenshots/15-James-Carter-Domain-User-Creation.png)

**Figure 16 – IT Support Team Group Membership**

Demonstrates adding James Carter to the IT Support Team security group.

![Figure 16](Screenshots/16-IT-Support-Team-Group-Membership.png)

**Figure 17 – Sarah Thompson Domain User Creation**

Shows the creation of the Sarah Thompson domain user account.

![Figure 17](Screenshots/17-Sarah-Thompson-Domain-User-Creation.png)

**Figure 18 – HR Department User Account**

Demonstrates the HR Department user account within the Active Directory organisational structure.

![Figure 18](Screenshots/18-HR-Department-User-Account.png)

**Figure 19 – Active Directory Department Structure**

Shows the departmental structure within Active Directory, including the IT and HR organisational units.

![Figure 19](Screenshots/19-Active-Directory-Department-Structure.png)

**Figure 20 – Windows 11 Client Network Configuration**

Demonstrates the Windows 11 client network configuration used during the domain connectivity investigation.

![Figure 20](Screenshots/20-Windows-11-Client-Network-Configuration.png)

**Figure 21 – DC01 Static IP Configuration**

Shows the static IP configuration assigned to the Windows Server domain controller.

![Figure 21](Screenshots/21-DC01-Static-IP-Configuration.png)

**Figure 22 – DNS Server Service Status**

Demonstrates the DNS Server service status during the DNS configuration investigation.

![Figure 22](Screenshots/22-DNS-Server-Service-Status.png)


## Problems & Solutions

**Windows Server 2022 Virtual Machine Installation Issues**

- Encountered initial issues when configuring the virtual machine and installing Windows Server 2022.
- Investigated the virtual machine configuration and installation problems.
- Rebuilt the virtual machine using a new virtual hard disk and the Windows Server 2022 installation ISO.
- Successfully installed Windows Server 2022 within the rebuilt virtual machine.

**Active Directory DNS Zone Missing**

- Identified that the expected `corp.example` DNS zone was not available in DNS Manager.
- Attempted to create a new primary DNS zone to support domain name resolution.
- Encountered a configuration error during the DNS zone creation process.
- Investigated the error and recorded the DNS configuration issue as unresolved.

**Windows 11 Domain Connectivity Failure**

- Attempted to establish connectivity between the Windows 11 client and the `corp.example` domain.
- Investigated the client-side DNS configuration required to locate the domain controller.
- Identified unsuccessful DNS resolution as the obstacle preventing the client from locating the domain.
- Recorded the unsuccessful domain join attempt as an outstanding troubleshooting issue.

## What I Learned

- How to deploy and configure Windows Server 2022 using Microsoft Hyper-V.
- How to configure a Windows Server virtual machine for domain controller administration.
- How to install Active Directory Domain Services.
- How to promote a Windows Server machine to a domain controller.
- How to establish an Active Directory forest and domain.
- How to create and manage Active Directory organisational units.
- How to create and administer domain user accounts.
- How to create security groups and manage group membership.
- How to use Active Directory Users and Computers.
- How DNS supports Active Directory domain name resolution.
- How to investigate DNS configuration problems using DNS Manager.
- How Windows client machines locate and communicate with domain controllers.
- How to investigate domain connectivity issues between virtual machines.
- How to document unsuccessful configuration attempts and outstanding technical issues.

## Skills Demonstrated

- Windows Server 2022 administration
- Microsoft Hyper-V virtualisation
- Active Directory Domain Services administration
- Domain controller deployment
- Active Directory forest and domain configuration
- Organisational unit management
- Domain user account administration
- Security group management
- DNS configuration and troubleshooting
- Windows client and server connectivity investigation
- Server Manager administration
- Virtual machine deployment and configuration
- IT infrastructure troubleshooting
- Technical documentation and evidence collection
- Problem-solving and systematic investigation
