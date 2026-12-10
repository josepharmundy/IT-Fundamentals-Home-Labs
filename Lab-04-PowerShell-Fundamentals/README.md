# IT Home Lab 04 – PowerShell Fundamentals & Basic Automation

## Project Overview

This lab focused on developing practical PowerShell skills within a Windows 11 Pro virtual machine. The exercises explored how PowerShell can be used to manage files, retrieve system information, investigate processes and services, manage local user accounts, troubleshoot network connectivity and automate routine IT administration tasks.

The lab also introduced the creation and execution of PowerShell scripts to automate basic system reporting and IT system checks.

## Objective

To develop foundational PowerShell knowledge and demonstrate how command-line tools and simple scripts can support everyday IT support and system administration tasks.

## Environment & Tools

- **Operating System:** Windows 11 Pro
- **Virtualisation Platform:** Microsoft Hyper-V
- **Shell:** Windows PowerShell 5.1
- **Virtual Machine:** `itlab-win11-01s`
- **User Account:** `labuser`

## Tasks & Procedures

### 1. PowerShell Environment & File Management

- Identified the PowerShell version and environment using `$PSVersionTable`.
- Confirmed the current user using `whoami`.
- Created directories and text files using `New-Item`.
- Added and retrieved file contents using `Set-Content` and `Get-Content`.
- Listed directory contents using `Get-ChildItem`.

### 2. System Information

- Retrieved Windows and computer information using `Get-ComputerInfo`.
- Identified the computer name using `$env:COMPUTERNAME`.
- Selected specific operating system properties for review.

### 3. Process Management

- Listed running processes using `Get-Process`.
- Investigated individual processes, including Windows Explorer.
- Filtered and sorted process information.
- Reviewed process names, IDs and CPU usage.

### 4. Windows Service Management

- Listed Windows services using `Get-Service`.
- Inspected the Print Spooler service.
- Used `Where-Object` to filter services by running or stopped status.
- Counted services based on their current status.

### 5. PowerShell Script Creation & Execution

- Created `SystemReport.ps1` to automate the collection and display of basic system information.
- Inspected the script contents using `Get-Content`.
- Investigated and resolved an execution policy restriction using a temporary process-level bypass.
- Successfully executed the script.

### 6. Automated Folder Reporting

- Created `FolderReport.ps1`.
- Automated the display of the computer name, current user, date and time, and Lab04 directory contents.
- Successfully executed the script.

### 7. Local User Management

- Listed local Windows user accounts using `Get-LocalUser`.
- Inspected the properties of the `labuser` account.
- Used PowerShell to retrieve account information.

### 8. Network Troubleshooting

- Inspected network configuration using `Get-NetIPConfiguration`.
- Checked network adapter information using `Get-NetAdapter`.
- Tested external connectivity using `Test-NetConnection`.
- Tested TCP connectivity to port 443 to verify HTTPS connectivity.

### 9. Automated IT System Check

- Created `ITSystemCheck.ps1` to automate a basic system health and connectivity check.
- Retrieved the computer name, current user and operating system information.
- Displayed network adapter status.
- Tested TCP connectivity to port 443.
- Successfully executed the completed script, confirming the Ethernet adapter was Up and the TCP connection test was successful.

## Evidence

Screenshots documenting the practical exercises are included below.

### Figure 1 – PowerShell File Management

Demonstrates creating directories and files, writing text, retrieving file contents and listing directory items.

![Figure 1 – PowerShell File Management](Screenshots/Lab04-01-PowerShell-File-Management.png)

### Figure 2 – PowerShell System Information

Demonstrates retrieving computer and Windows operating system information through PowerShell.

![Figure 2 – PowerShell System Information](Screenshots/Lab04-02-PowerShell-System-Information.png)

### Figure 3 – PowerShell Process Management

Demonstrates listing, inspecting, filtering and sorting running Windows processes.

![Figure 3 – PowerShell Process Management](Screenshots/Lab04-03-PowerShell-Process-Management.png)

### Figure 4 – PowerShell Service Management

Demonstrates inspecting Windows services and filtering services by their running or stopped status.

![Figure 4 – PowerShell Service Management](Screenshots/Lab04-04-PowerShell-Service-Management.png)

### Figure 5 – PowerShell Script Creation

Shows the creation of the `SystemReport.ps1` automation script.

![Figure 5 – PowerShell Script Creation](Screenshots/Lab04-05-PowerShell-Script-Creation.png)

### Figure 6 – PowerShell Execution Policy Troubleshooting

Shows the investigation of the execution policy restriction that initially prevented the script from running.

![Figure 6 – PowerShell Execution Policy Troubleshooting](Screenshots/Lab04-06-PowerShell-Execution-Policy-Troubleshooting.png)

### Figure 7 – PowerShell Script Execution

Demonstrates the successful execution of the system information reporting script.

![Figure 7 – PowerShell Script Execution](Screenshots/Lab04-07-PowerShell-Script-Execution.png)

### Figure 8 – PowerShell Automated Folder Report

Shows the successful execution of a script that automatically reports directory contents and system details.

![Figure 8 – PowerShell Automated Folder Report](Screenshots/Lab04-08-PowerShell-Automated-Folder-Report.png)

### Figure 9 – PowerShell Local User Management

Demonstrates listing local user accounts and inspecting the `labuser` account.

![Figure 9 – PowerShell Local User Management](Screenshots/Lab04-09-PowerShell-Local-User-Management.png)

### Figure 10 – PowerShell Network Troubleshooting

Demonstrates checking network adapters and testing external and TCP port 443 connectivity.

![Figure 10 – PowerShell Network Troubleshooting](Screenshots/Lab04-10-PowerShell-Network-Troubleshooting.png)

### Figure 11 – PowerShell Automated IT System Check

Shows the completed automated system check, including the Ethernet adapter status and successful TCP port 443 connectivity test.

![Figure 11 – PowerShell Automated IT System Check](Screenshots/Lab04-11-PowerShell-Automated-IT-System-Check.png)

## Problems & Solutions

**PowerShell Execution Policy Restriction**

An execution policy restriction initially prevented the PowerShell script from running. The restriction was investigated using `Get-ExecutionPolicy` and `Get-ExecutionPolicy -List`. A temporary bypass was applied at process scope, allowing the script to execute without permanently changing the system's execution policy.

**Script Output Formatting**

During development of the automated IT system check, some network information did not display as expected. The commands were adjusted to improve output formatting, and the individual network checks were tested separately to confirm the results.

## What I Learned

- How to navigate and use Windows PowerShell.
- How to manage files and directories through commands.
- How to retrieve and investigate Windows system information.
- How to inspect processes and Windows services.
- How to retrieve information about local user accounts.
- How to investigate basic network connectivity issues.
- How to create and execute PowerShell scripts.
- How to troubleshoot execution policy restrictions.
- How automation can support routine IT administration tasks.

## Skills Demonstrated

- Windows PowerShell fundamentals
- Windows system administration
- File and directory management
- Process and service management
- Local user account inspection
- Basic network troubleshooting
- PowerShell scripting and automation
- Technical troubleshooting and problem-solving
