# Lab 02 – Windows 11 User Account Management & File Permissions

## 1. Project Overview

This home lab focused on managing local user accounts and configuring NTFS file permissions in a Windows 11 Pro environment.

Using a Windows 11 virtual machine running in Hyper-V, I created two standard user accounts, configured separate departmental folders, and applied permissions to control access to files and folders.

I also tested the permissions by signing in as each user and verifying that they could access their own files but could not access the other user's folder.

## 2. Project Objectives

- Create and manage local Windows user accounts.
- Understand the difference between standard user and administrator accounts.
- Create and organise folders for individual users.
- Configure NTFS permissions.
- Understand permission inheritance.
- Test access restrictions using different user accounts.
- Verify administrator access using elevated PowerShell.

## 3. Environment & Tools

| Component | Details |
|---|---|
| Host machine | Dell OptiPlex 3060 |
| Processor | Intel Core i5-8500 |
| Host memory | 16GB DDR4 RAM |
| Operating system | Windows 11 Pro |
| Virtualisation | Hyper-V |
| Virtual machine | ITLAB-WIN11-01 |
| Main administrator account | LabUser |
| Standard accounts | Sarah and James |
| Tools | Computer Management, File Explorer, NTFS Security Properties, PowerShell |

## 4. Tasks & Procedures

### 4.1 Creating Local User Accounts

Created two local standard user accounts using Computer Management:

- Sarah Johnson (`Sarah`)
- James Smith (`James`)

Both accounts were verified as members of the standard Users group and were not members of the Administrators group.

The existing `LabUser` account retained administrator privileges.

### 4.2 Creating Departmental Folders

Created the following directory structure:

```text
C:\Lab02-DepartmentFiles
│
├── Sarah
│
└── James
```

Each folder was intended to contain files belonging to its respective user.

### 4.3 Configuring NTFS Permissions

Configured folder permissions so that each standard user had Modify access to their own folder.

The permissions were configured as follows:

- Sarah – Modify permission on the Sarah folder.
- James – Modify permission on the James folder.
- Administrators – Retained administrative access.
- SYSTEM – Retained system access.

### 4.4 Troubleshooting Permission Inheritance

During testing, I discovered that users could still access each other's folders because broader permissions were being inherited.

To correct this, I opened Advanced Security Settings and disabled inheritance on each individual folder.

I converted inherited permissions into explicit permissions, then removed the broad Users and Authenticated Users entries while retaining the appropriate user, Administrators and SYSTEM permissions.

### 4.5 Testing User Access

Signed in separately as Sarah and James to test the configured permissions.

Sarah could access her own folder and create and edit her work document, but could not access James's folder.

James could access his own folder and create and edit his work document, but could not access Sarah's folder.

### 4.6 Verifying Administrator Access

Used an elevated PowerShell session to verify that the administrator account could access both folders.

The following commands were used:

```powershell
Get-ChildItem "C:\Lab02-DepartmentFiles\Sarah"

Get-ChildItem "C:\Lab02-DepartmentFiles\James"
```

Both commands successfully displayed the files stored in their respective folders.

## 5. Evidence

Screenshots demonstrating the practical work will be included below.

### 5.1 Sarah – User Access Testing

- Sarah being denied access to James's folder.
  ![Sarah access denied](Screenshots/01-Sarah Acess Denied.png)
  
- Sarah successfully creating her own work document.
  ![Sarah successful file creation](Screenshots/02- Sarah-Work-Documents.png)
  
- Sarah successfully editing her work document.
  ![Sarah file editing](Screenshots/03- Sarah File Editing.png)

### 5.2 James – User Access Testing

- James being denied access to Sarah's folder.
  ![James access denied](Screenshots/04-  James Access Denied.png)
  
- James successfully creating his own work document.
  ![James successful file creation](Screenshots/05- James Successful File Creation.png)
  
- James successfully editing his work document.
  ![James file editing](Screenshots/06- James File Editing.png)
  

### 5.3 Administrator Verification

- Elevated PowerShell output confirming administrator access to both users' folders.
  ![Administrator access verification](Screenshots/07- Administrator Access Verification.png)
  

## 6. Simulated IT Support Tickets

### Ticket 001 – Unauthorised Folder Access

**Reported issue:** Sarah reports that she cannot access James's departmental folder.

**Investigation:** Tested the folder permissions and confirmed that Sarah was correctly restricted from accessing James's folder.

**Outcome:** No fault identified. The access restriction was working as intended. Access should not be granted without an appropriate business reason and authorisation.

### Ticket 002 – Unable to Modify Files

**Reported issue:** James reports that he may be unable to create or edit files in his departmental folder.

**Investigation:** Reviewed the folder's NTFS permissions and confirmed that James had Modify access. Testing also confirmed that he could successfully create and edit his work document.

**Outcome:** No fault reproduced during testing. The existing configuration was working correctly.

*Note: These were simulated support scenarios created for practice, rather than real support tickets.*

## 7. Problems & Solutions

**Problem:** Users could access folders belonging to other users.

**Cause:** Broad permissions were being inherited from the parent folder.

**Solution:** Disabled inheritance on the individual folders, converted inherited permissions into explicit permissions and removed unnecessary broad access entries.

**Problem:** The administrator account could not initially access a user's folder through File Explorer.

**Investigation:** Used an elevated PowerShell session to verify access.

**Outcome:** Confirmed that the administrator could access both folders through the elevated session.

## 8. What I Learned

- How to create and manage local Windows user accounts.
- The difference between standard user and administrator privileges.
- How NTFS permissions control access to files and folders.
- The importance of permission inheritance.
- How to troubleshoot and correct excessive folder access.
- How to test permissions using separate user accounts.
- How to use elevated PowerShell commands to verify access.
- Why users should only receive the permissions required to perform their tasks.

## 9. Skills Demonstrated

- Windows 11 administration
- Local user account management
- NTFS file and folder permissions
- Access control and permission inheritance
- Basic PowerShell
- Troubleshooting
- Testing and verification
- IT support fundamentals
- Documentation and evidence collection

## 10. Project Conclusion

This lab provided practical experience managing local Windows user accounts and controlling access to files and folders using NTFS permissions.

The testing demonstrated how permissions can be configured to separate user data, prevent unauthorised access and retain appropriate administrator access.

It also reinforced the importance of checking inherited permissions and applying the principle of least privilege when managing user access.
