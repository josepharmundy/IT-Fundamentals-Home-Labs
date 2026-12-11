# IT Home Lab 05 – Windows Networking Fundamentals & Troubleshooting

## Project Overview

This lab focused on developing practical Windows networking and troubleshooting skills within a Windows 11 Pro virtual machine. The exercises explored IPv4 network configuration, network adapters, DHCP, DNS, network connectivity, routing tables and TCP connectivity.

The lab also involved using Windows PowerShell and command-line networking utilities to investigate network settings, test external connectivity, examine network routes and troubleshoot simulated DNS resolution problems.

## Objective

To develop foundational networking knowledge and demonstrate how Windows command-line tools and PowerShell can be used to investigate network configuration, test connectivity and troubleshoot common networking issues encountered in IT support environments.

## Environment & Tools

Operating System: Windows 11 Pro  
Virtualisation Platform: Microsoft Hyper-V  
Shell: Windows PowerShell 5.1  
Virtual Machine: itlab-win11-01s  
User Account: labuser  

Tools and Commands:
- ipconfig
- Get-NetIPConfiguration
- Get-NetAdapter
- ping
- nslookup
- Resolve-DnsName
- tracert
- route print
- Test-NetConnection
- Get-NetIPInterface
- Get-DnsClientServerAddress
- Get-NetRoute

## Tasks & Procedures

### 1. Network Configuration & IP Address Investigation

Inspected the full network configuration using ipconfig /all.
Identified the assigned IPv4 address, subnet mask and default gateway.
Investigated DHCP configuration and the DNS server assigned to the Ethernet adapter.
Used Get-NetIPConfiguration to retrieve network interface and IP configuration information.

### 2. Network Adapter Identification

Identified the active network adapter using Get-NetAdapter.
Inspected the Microsoft Hyper-V Network Adapter.
Retrieved the adapter's MAC address, reported link speed and connection status.
Confirmed that the Ethernet adapter was reporting an Up status.

### 3. Network Connectivity Testing

Tested connectivity to the default gateway using ping.
Investigated external network connectivity by pinging 8.8.8.8.
Confirmed successful external connectivity with four packets received and 0% packet loss.
Compared the gateway and external connectivity results to investigate the difference in responses.

### 4. DNS Resolution Testing

Performed DNS lookups using nslookup.
Investigated the resolution of google.com and retrieved multiple associated IP addresses.
Used Resolve-DnsName to perform an additional DNS investigation through PowerShell.
Confirmed successful domain name resolution.

### 5. Network Route Investigation

Used tracert to investigate the network path to google.com.
Successfully completed the route investigation and identified eight network hops.
Examined how network traffic travels between the local virtual machine and an external destination.

### 6. Windows Routing Table Investigation

Inspected the Windows IPv4 routing table using route print.
Identified the default gateway, network interface and route metric.
Used Get-NetRoute to retrieve the active default route through PowerShell.
Confirmed the next hop was 192.168.208.1 with an interface metric of 15.

### 7. TCP Port Connectivity Testing

Used Test-NetConnection to investigate connectivity to google.com over TCP port 443.
Performed a detailed connectivity test to inspect the remote address, source address and network interface.
Confirmed successful TCP connectivity with TcpTestSucceeded returning True.

### 8. DHCP & DNS Configuration Investigation

Used Get-NetIPInterface to investigate the Ethernet interface's DHCP configuration.
Confirmed that DHCP was enabled and the interface was connected.
Used Get-DnsClientServerAddress to identify the configured IPv4 DNS server.
Confirmed that the configured DNS server was 192.168.208.1.

### 9. Final Network Connectivity Verification

Performed an additional connectivity test against microsoft.com using Test-NetConnection.
Tested the remote service over TCP port 443.
Successfully established the TCP connection, confirming that TcpTestSucceeded returned True.

### 10. Simulated DNS Troubleshooting Scenario

Simulated a DNS resolution failure by querying an intentionally invalid domain using nslookup.
Investigated the resulting Non-existent domain response.
Performed a second lookup against microsoft.com.
Confirmed successful DNS resolution for the valid domain, demonstrating how to distinguish an invalid domain from a wider DNS resolution problem.

## Evidence

Screenshots documenting the practical exercises are included below.

**Figure 1 – Network Configuration**

Demonstrates the virtual machine's IPv4 address, subnet mask, default gateway, DHCP status and configured DNS server using ipconfig /all.

![Figure 1 – Network Configuration](Screenshots/Lab05-01-Network-Configuration.png)

**Figure 2 – Network Adapter Identification**

Demonstrates identifying the Microsoft Hyper-V Network Adapter, including its MAC address, reported link speed and connection status.

![Figure 2 – Network Adapter Identification](Screenshots/Lab05-02-Network-Adapter-Identification.png)

**Figure 3 – Network Connectivity Testing**

Demonstrates testing connectivity to the default gateway and an external IP address using ping, including the successful external connectivity result.

![Figure 3 – Network Connectivity Testing](Screenshots/Lab05-03-Network-Connectivity-Testing.png)

**Figure 4 – DNS Resolution Testing**

Demonstrates successfully resolving google.com using nslookup and retrieving associated IP addresses.

![Figure 4 – DNS Resolution Testing](Screenshots/Lab05-04-DNS-Resolution-Testing.png)

**Figure 5 – PowerShell DNS Investigation**

Demonstrates using Resolve-DnsName to investigate DNS records and confirm successful domain resolution through PowerShell.

![Figure 5 – PowerShell DNS Investigation](Screenshots/Lab05-05-PowerShell-DNS-Investigation.png)

**Figure 6 – Network Route Investigation**

Shows the completed traceroute investigation to google.com, identifying eight network hops.

![Figure 6 – Network Route Investigation](Screenshots/Lab05-06-Network-Route-Investigation.png)

**Figure 7 – Windows Routing Table**

Demonstrates inspecting the Windows IPv4 routing table and identifying the default gateway, network interface and route metric.

![Figure 7 – Windows Routing Table](Screenshots/Lab05-07-Windows-Routing-Table.png)

**Figure 8 – TCP Port Connectivity Testing**

Shows the detailed Test-NetConnection investigation to google.com over TCP port 443, including the successful TCP connection result.

![Figure 8 – TCP Port Connectivity Testing](Screenshots/Lab05-08-TCP-Port-Connectivity-Testing.png)

**Figure 9 – DHCP and DNS Configuration**

Demonstrates checking DHCP status, Ethernet connection state and the configured DNS server using PowerShell.

![Figure 9 – DHCP and DNS Configuration](Screenshots/Lab05-09-DHCP-and-DNS-Configuration.png)

**Figure 10 – Final Network Connectivity Verification**

Shows the successful Test-NetConnection result when testing TCP port 443 against microsoft.com.

![Figure 10 – Final Network Connectivity Verification](Screenshots/Lab05-10-Final-Network-Connectivity-Verification.png)

**Figure 11 – DNS Troubleshooting Scenario**

Demonstrates the simulated DNS resolution failure for an invalid domain, followed by successful resolution of microsoft.com.

![Figure 11 – DNS Troubleshooting Scenario](Screenshots/Lab05-11-DNS-Troubleshooting-Scenario.png)

## Problems & Solutions

**Default Gateway Not Responding to Ping**

During the connectivity investigation, the default gateway at 192.168.208.1 did not respond to ICMP echo requests. An additional test against the external IP address 8.8.8.8 was successful, with all four packets received and 0% packet loss. This demonstrated that external connectivity was available despite the gateway not responding to ping. The gateway's ICMP response behaviour was recorded as an observation rather than a confirmed network failure.

**Initial TCP Connectivity Test Unsuccessful**

An initial Test-NetConnection test against google.com on port 443 returned an unsuccessful result. A detailed connectivity investigation was then performed, which successfully established the TCP connection. A separate test against microsoft.com on port 443 also returned a successful result.

**Simulated DNS Resolution Failure**

An intentionally invalid domain was queried using nslookup, returning a Non-existent domain response. A subsequent lookup against microsoft.com successfully returned IP addresses, confirming that DNS resolution was functioning for a valid domain.

**DNS Cache Investigation**

An initial PowerShell query of the DNS client cache returned no matching Google entries. A further DNS lookup was performed, but the filtered cache query still returned no results. As DNS resolution had already been successfully verified using nslookup and Resolve-DnsName, this did not prevent the completion of the networking exercises.

## What I Learned

How to investigate Windows IPv4 network configuration.  
How to identify network adapters and examine their connection status.  
How DHCP automatically assigns network configuration.  
How DNS servers resolve domain names into IP addresses.  
How to test network connectivity using ping.  
How to investigate network routes using tracert.  
How to examine Windows routing tables and default routes.  
How to test TCP connectivity to remote services using PowerShell.  
How to investigate DNS resolution failures.  
How to interpret network troubleshooting results and identify potential connectivity issues.  
How to apply structured troubleshooting methods when investigating networking problems.

## Skills Demonstrated

Windows network administration  
IPv4 addressing and configuration  
Network adapter identification  
DHCP configuration investigation  
DNS resolution and troubleshooting  
TCP/IP fundamentals  
Network connectivity testing  
Routing table investigation  
Windows PowerShell networking commands  
Command-line troubleshooting  
Technical documentation and evidence collection  
IT support troubleshooting and problem-solving
