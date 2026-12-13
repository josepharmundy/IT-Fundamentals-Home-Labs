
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
