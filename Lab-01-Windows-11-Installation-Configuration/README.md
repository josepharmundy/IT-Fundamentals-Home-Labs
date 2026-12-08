# Lab 01 – Windows 11 Installation & Configuration

## Project Overview

This project involved creating and configuring a Windows 11 Pro virtual machine using Microsoft Hyper-V on a physical Dell OptiPlex 3060 desktop computer.

The purpose of this lab was to develop practical experience in virtualisation, Windows operating system installation, initial system configuration and basic network troubleshooting.

## Objectives

- Understand the fundamentals of virtualisation and hypervisors.
- Create and configure a Generation 2 virtual machine.
- Allocate virtual hardware resources.
- Configure Secure Boot and Trusted Platform Module (TPM).
- Install and configure Windows 11 Pro.
- Create a local Windows user account.
- Install Windows updates.
- Verify system specifications and network connectivity.

## Environment & Tools

### Host System

| Component | Specification |
|---|---|
| Manufacturer | Dell |
| Model | OptiPlex 3060 SFF |
| Processor | Intel Core i5-8500 |
| Memory | 16GB DDR4 RAM |
| Operating System | Windows 11 Pro |

### Virtual Machine

| Component | Configuration |
|---|---|
| Name | Windows 11 - Lab 01 |
| Generation | Generation 2 |
| Operating System | Windows 11 Pro |
| Virtual Processors | 3 |
| Memory | 4096MB (4GB) |
| Dynamic Memory | Enabled |
| Virtual Hard Disk | 64GB |
| Network | Hyper-V Default Switch |
| Secure Boot | Enabled |
| TPM | Enabled |
| Local User | LabUser |

## Tasks & Procedures

1. Enabled Microsoft Hyper-V through Windows Features.
2. Created a Generation 2 virtual machine.
3. Configured memory, processors, virtual storage and networking.
4. Enabled Secure Boot and Trusted Platform Module (TPM).
5. Connected the Windows 11 installation ISO.
6. Installed Windows 11 Pro.
7. Configured regional settings and device name (`ITLAB-WIN11-01`).
8. Created a dedicated local user account (`LabUser`).
9. Installed available Windows updates.
10. Verified system specifications.
11. Tested network connectivity using PowerShell.

## Network Connectivity Test

The virtual machine's network connectivity was tested using:

```powershell
ping google.com
```

**Result:**
- Successful replies received.
- Packet loss: 0%.
- Average response time: 18ms.

## Problems & Solutions

### 1. Windows Installation ISO

The ISO file initially displayed a synchronisation error while stored in a OneDrive folder.

**Solution:** Moved the ISO file to a dedicated local folder on the host computer and updated the Hyper-V virtual DVD drive.

### 2. Virtual Machine Boot Troubleshooting

The virtual machine initially experienced difficulties booting from the installation media.

**Solution:** Reviewed the virtual DVD drive, boot order and Secure Boot configuration, then restarted the VM where necessary.

### 3. Windows Local Account Setup

The option to create a local account was not immediately visible during Windows setup.

**Solution:** Used `Shift + F10` to open Command Prompt and executed:

```cmd
start ms-cxh:localonly
```

This opened the local account creation window.

## What I Learned

- Creating and configuring virtual machines using Microsoft Hyper-V.
- Installing and configuring Windows 11 Pro.
- Understanding Secure Boot and TPM.
- Managing local Windows user accounts.
- Checking and installing Windows updates.
- Using PowerShell for basic network troubleshooting.
- Investigating and resolving installation and configuration issues.

## Skills Demonstrated

- Virtualisation and infrastructure fundamentals.
- Windows operating system administration.
- Basic system configuration and maintenance.
- Networking fundamentals.
- Technical troubleshooting and problem-solving.
- Technical documentation.

## Project Status

**Completed – 3 December 2026**

## Evidence

Screenshots documenting the installation, configuration, system verification and network testing will be stored in the `Screenshots` folder within this project.
