# Project Summary — Active Directory & Windows Server Home Lab

- **Project:** Active Directory & Windows Server Home Lab
- **Virtualization Platform:** Oracle VirtualBox 7.2.14
- **Server:** Windows Server 2022
- **Client:** Windows 11
- **Domain:** corp.local

## Project Overview
This project was built to develop hands-on experience with Windows Server administration, Active Directory, DNS, user management, security groups, and network troubleshooting. The lab environment consists of a Windows Server 2022 domain controller and a Windows 11 client, both running as VirtualBox virtual machines.

## Project Objectives
- Build a Windows Server 2022 environment
- Configure Active Directory Domain Services
- Create an Active Directory domain
- Configure DNS
- Create Organizational Units
- Create and manage user accounts and security groups
- Practice common Help Desk administrative tasks
- Configure virtual networking
- Troubleshoot Windows network connectivity
- Prepare a Windows 11 client for domain membership

## Technologies Used
Windows Server 2022 · Windows 11 · Active Directory Domain Services (AD DS) · DNS · Active Directory Users and Computers · Server Manager · Oracle VirtualBox · IPv4 · NAT networking · Host-Only networking · Command Prompt (`ipconfig`, `ping`, `nslookup`, `route print`, `arp`, `netsh`)

## Active Directory Configuration

**Domain:** corp.local
**Domain Controller:** DC01

**Organizational Units:** IT · HR · Finance · Sales · Management · Servers · Workstations

**Security Groups:** IT_Users · HR_Users · Finance_Users · Sales_Users · Management_Users

User accounts were created for each department (see [Day 4 notes](docs/day-4-notes.md) for the full list).

## Help Desk Tasks Practiced
- Created user accounts
- Reset user passwords
- Disabled and enabled user accounts
- Renamed user accounts
- Moved users between Organizational Units
- Added users to security groups
- Created and removed a temporary test account

## Networking

Two network adapters were configured on each VM: NAT for internet access, and a Host-Only adapter for private communication between the domain controller and client.

| Machine | IP Address | Subnet Mask | DNS |
|---|---|---|---|
| DC01 | 192.168.10.10 | 255.255.255.0 | 192.168.10.10 |
| WIN11-01 | 192.168.10.20 | 255.255.255.0 | 192.168.10.10 |

## Troubleshooting Experience
During client configuration, WIN11-01 was unable to communicate with DC01. Troubleshooting included checking IP configuration (`ipconfig`), routing (`route print`), connectivity (`ping`), DNS resolution (`nslookup`), ARP entries, network adapter status, and VirtualBox Host-Only network settings. The domain join was not completed because of the underlying VirtualBox networking issue — full detail is in [Day 5 notes](docs/day-5-notes.md).

## Challenges
The primary challenge was establishing reliable communication between the Windows 11 client and the domain controller across a VirtualBox Host-Only network. The process gave practical experience diagnosing both network configuration and virtualization-level issues.

## Skills Developed
Windows Server administration · Active Directory administration · User account management · Organizational Unit management · Security group management · DNS configuration · IPv4 configuration · Virtual machine administration · Network troubleshooting · Windows troubleshooting · Help Desk administration · Command-line troubleshooting

## What I Learned
This project provided hands-on experience building and administering an Active Directory environment: organizing users with Organizational Units, managing user accounts and security group membership, performing common account administration tasks, and configuring DNS/IP settings. It also built practical experience troubleshooting network connectivity problems in a virtualized environment.

## Project Status

| Day | Status |
|---|---|
| Day 1 | Completed |
| Day 2 | Completed |
| Day 3 | Completed |
| Day 4 | Completed |
| Day 5 | Partially completed |

| Item | Status |
|---|---|
| Active Directory Domain | Configured |
| Users | Created |
| Organizational Units | Created |
| Security Groups | Created |
| DNS | Configured |
| Windows 11 Domain Join | Not completed |
| Network Troubleshooting | Completed |

## Future Improvements
- Successfully join WIN11-01 to the corp.local domain
- Configure Group Policy Objects (GPOs)
- Create shared folders and permissions
- Practice NTFS permissions
- Automate administrative tasks with PowerShell
- Add additional Windows clients
- Practice more Help Desk troubleshooting scenarios
