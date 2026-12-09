# Lab 03 – Windows Troubleshooting & IT Support

**Project Status:** Completed  
**Date Completed:** 9 December 2026

## Technical Project Report

Prepared as part of an independent IT and Cybersecurity Home Lab Portfolio.

**Environment:** Windows 11 Pro / Microsoft Hyper-V  
**Project Type:** IT Fundamentals & Practical System Administration

---

## 1. Project Overview

This project involved investigating Windows 11 system performance, reviewing system events, checking Windows services and using built-in diagnostic tools to identify potential operating system issues.

The practical work was completed within a Windows 11 Pro virtual machine running on Microsoft Hyper-V.

The project focused on developing practical IT support and troubleshooting skills through system monitoring, event log investigation, Windows diagnostic commands and simulated IT support scenarios.

## 2. Project Objectives

- Investigate running applications and system resource usage.
- Monitor memory usage using Resource Monitor.
- Identify and interpret Windows application and system events.
- Investigate Windows activation status.
- Review applications configured to launch during startup.
- Inspect Windows services and their configurations.
- Check system file integrity using SFC.
- Check Windows component store health using DISM.
- Investigate system reliability using Reliability Monitor.
- Practise first-line IT support through simulated help desk tickets.

## 3. Environment & Tools

### Hardware and Virtualisation

- Host Computer: Dell OptiPlex 3060
- Processor: Intel Core i5-8500
- Installed RAM: 16GB DDR4
- Host Operating System: Windows 11 Pro
- Virtualisation Platform: Microsoft Hyper-V

### Virtual Machine

- Operating System: Windows 11 Pro 64-bit
- Computer Name: ITLAB-WIN11-01
- User Account: LabUser
- Virtual Machine Memory: 4096MB

### Tools Used

- Windows Task Manager
- Windows Resource Monitor
- Windows Event Viewer
- Windows Services Manager
- Windows Terminal (Administrator)
- System File Checker (SFC)
- Deployment Image Servicing and Management (DISM)
- Windows Reliability Monitor

## 4. Tasks & Procedures

### 4.1 Task Manager – Processes

Used Task Manager to inspect running applications and background processes.

Reviewed CPU, Memory and Disk usage and checked for applications displaying a Not responding status.

No applications were identified as Not responding during the initial inspection.

### 4.2 Resource Monitor – Memory

Opened Resource Monitor using `resmon`.

Reviewed the Memory tab, including In Use, Available and Hard Faults/sec.

This demonstrated how Resource Monitor can help investigate memory usage and potential performance issues.

### 4.3 Event Viewer – Application Logs

Navigated to Windows Logs → Application.

Identified a Security-SPP event:

- Source: Security-SPP
- Event ID: 8198
- Error Code: 0x803F7001

The event reported that Windows licence activation had failed.

### 4.4 Windows Activation Investigation

Checked Settings → System → Activation.

The activation state displayed Not Active, with Windows reporting that no product key was found on the device.

The finding was documented without attempting activation, as a valid Windows licence would be required.

### 4.5 Event Viewer – System Logs

Navigated to Windows Logs → System.

Identified a DistributedCOM event:

- Source: DistributedCOM
- Event ID: 10016
- Component: Windows.SecurityCenter.WscDataProtection

The event reported a Local Launch permission warning involving NT AUTHORITY\SYSTEM.

The event was investigated and documented. No permissions were modified.

### 4.6 Task Manager – Startup Applications

Reviewed the Startup apps tab in Task Manager.

Identified three enabled startup applications:

- Microsoft Edge (msedge)
- OneDrive
- SecurityHealthSystray

Reviewed their startup configuration and considered how unnecessary startup applications can affect system startup performance.

No applications were disabled.

### 4.7 Windows Services Investigation

Opened Services Manager using `services.msc`.

Inspected the Windows Update service.

Findings:

- Service Name: wuauserv
- Startup Type: Manual
- Service Status: Running

No service configuration changes were made.

### 4.8 System File Checker (SFC)

Opened Windows Terminal as Administrator and executed:

` sfc /scannow `

Result:

**Windows Resource Protection did not find any integrity violations.**

No protected Windows system file corruption was detected.

### 4.9 DISM – Windows Image Health Check

Executed:

` DISM /Online /Cleanup-Image /ScanHealth `

Result:

**No component store corruption detected.**

No component store corruption was detected by the scan.

### 4.10 Reliability Monitor

Opened Reliability Monitor using:

`perfmon /rel`

Reviewed the reliability history graph and identified a critical event:

**Windows was not properly shut down.**

Recorded date and time: 09/12/2026 at 00:03.

No further technical details explaining the cause were available.

### 4.11 Simulated IT Support Tickets

Four simulated support scenarios were completed:

**Ticket 001 – Slow Computer Startup**

Identified Task Manager's Startup apps tab as the appropriate tool for reviewing applications that launch automatically and assessing their startup impact.

**Ticket 002 – Windows Application Error**

Identified Event Viewer and Reliability Monitor as appropriate tools for investigating application errors and recorded failures.

**Ticket 003 – Possible Windows System File Corruption**

Used SFC and DISM to investigate Windows system integrity. Neither tool detected corruption, so no repairs were required.

**Ticket 004 – Windows Activation Warning**

Identified Security-SPP Event ID 8198 and confirmed through Windows Activation settings that no product key was found.

These scenarios were simulated for learning purposes and were not actual user support requests.

## 5. Evidence

The following screenshots demonstrate the practical activities and findings.

### 5.1 Task Manager and Resource Monitoring

**Figure 1 – Task Manager Processes**

<img src="Screenshots/01-Task-Manager-Processes.png" width="600">

**Figure 2 – Resource Monitor Memory**

<img src="Screenshots/02-Resource-Monitor-Memory.png" width="600">

### 5.2 Windows Activation and Event Viewer

**Figure 3 – Windows Activation Status**

<img src="Screenshots/03-Windows-Activation-Status.png" width="600">

**Figure 4 – Event Viewer DistributedCOM Event**

<img src="Screenshots/04-Event-Viewer-DistributedCOM-10016.png" width="600">

### Figure 5 – Task Manager Startup Applications

Shows the applications configured to launch when Windows starts, including their enabled status.

<img src="Screenshots/05-Task-Manager-Startup-Apps.png" width="600">

### Figure 6 – Windows Update Service

Shows the Windows Update service status and startup configuration in the Windows Services console.

<img src="Screenshots/06-Windows-Update-Service.png" width="600">

### Figure 7 – System File Checker (SFC) Results

Shows the results of running `sfc /scannow`. Windows Resource Protection did not find any integrity violations.

<img src="Screenshots/07-SFC-System-File-Check.png" width="600">

### Figure 8 – DISM System Health Check

Shows the results of running `DISM /Online /Cleanup-Image /ScanHealth`. No component store corruption was detected.

<img src="Screenshots/08-DISM-System-Health-Check.png" width="600">

### Figure 9 – Reliability Monitor Critical Event

Shows a critical event recorded in Reliability Monitor relating to Windows not being properly shut down.

<img src="Screenshots/09-Reliability-Monitor-Critical-Event.png" width="600">

---

## 6. Problems & Solutions

During the investigation, several Windows events and system statuses were identified:

- **Windows Activation:** Event ID 8198 was identified in the Application log. Windows Settings showed that Windows was not activated and no product key was found. No activation changes were made because a valid licence is required.
- **DistributedCOM Warning:** Event ID 10016 was identified in the System log. This was recorded as an observed Windows warning; no configuration changes were made.
- **System File Integrity:** SFC completed successfully and reported no integrity violations.
- **Component Store Health:** DISM reported no component store corruption.
- **Reliability Monitor:** A critical event relating to an improper shutdown was identified. No cause was assumed because the available details did not establish one.

The investigation focused on gathering evidence and understanding the reported conditions rather than making unnecessary system changes.

## 7. What I Learned

Through this lab, I developed practical experience in:

- Using Task Manager to investigate system performance and running processes.
- Using Resource Monitor to examine memory usage and system resource activity.
- Checking Windows activation status.
- Navigating Event Viewer and identifying relevant Windows events.
- Reviewing startup applications and Windows services.
- Running SFC and DISM to check Windows system integrity and component store health.
- Using Reliability Monitor to investigate system stability.
- Applying a structured troubleshooting approach to simulated IT support scenarios.

## 8. Skills Demonstrated

- Windows 11 troubleshooting and system administration.
- System performance monitoring.
- Event log investigation.
- Windows services and startup management.
- Command-line troubleshooting using PowerShell and Command Prompt.
- System integrity verification.
- Technical investigation and evidence gathering.
- IT support problem-solving and documentation.

## 9. Project Conclusion

This project provided practical experience investigating common Windows 11 system conditions using built-in troubleshooting and diagnostic tools.

I examined system performance, reviewed Windows event logs, checked activation and service configurations, and performed system integrity checks using SFC and DISM.

The lab also included simulated IT support scenarios to practise identifying symptoms, selecting appropriate diagnostic tools, interpreting results and documenting findings.

No system configuration changes were required during this investigation. The project strengthened my understanding of Windows troubleshooting and provided a foundation for further IT support and system administration labs.
