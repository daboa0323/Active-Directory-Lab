# Active Directory & Windows Server Home Lab

A hands-on Windows Server 2022 / Active Directory home lab built in Oracle VirtualBox to practice enterprise Windows administration, networking, virtualization, and common Help Desk / Desktop Support tasks.

**Author:** Aly Dabo

## Project Goal
This lab was built to gain practical, hands-on experience with Windows Server administration and Active Directory as preparation for entry-level IT Support, Help Desk, Desktop Support, and Data Center Technician roles.

## Environment

| Component | Details |
|---|---|
| Virtualization Platform | Oracle VirtualBox 7.2.14 |
| Domain Controller | Windows Server 2022 Evaluation (Desktop Experience) — `DC01` |
| Client | Windows 11 Enterprise Evaluation — `WIN11-01` |
| Domain | `corp.local` |

## Technologies Used
- Oracle VirtualBox
- Windows Server 2022
- Windows 11
- Active Directory Domain Services (AD DS)
- DNS
- Active Directory Users and Computers / Administrative Center
- Windows command-line networking tools (`ipconfig`, `ping`, `nslookup`, `route print`, `arp`, `netsh`)

## Project Structure

```
Active-Directory-Lab/
├── README.md
├── PROJECT-SUMMARY.md
├── docs/
│   ├── day-1-notes.md
│   ├── day-2-notes.md
│   ├── day-3-notes.md
│   ├── day-4-notes.md
│   └── day-5-notes.md
└── screenshots/
    ├── day-1-2/
    ├── day-3/
    ├── day-4/
    └── day-5/
```

## Day-by-Day Progress

| Day | Focus | Status |
|---|---|---|
| [Day 1](docs/day-1-notes.md) | VirtualBox setup, VM creation, OS installation | ✅ Completed |
| [Day 2](docs/day-2-notes.md) | Server verification, Desktop Experience reinstall | ✅ Completed |
| [Day 3](docs/day-3-notes.md) | AD DS install, domain controller promotion (`corp.local`) | ✅ Completed |
| [Day 4](docs/day-4-notes.md) | OUs, users, security groups, Help Desk tasks | ✅ Completed |
| [Day 5](docs/day-5-notes.md) | Client networking & domain-join troubleshooting | ⚠️ Partially completed |

See [PROJECT-SUMMARY.md](PROJECT-SUMMARY.md) for a consolidated overview of the whole project, including the full Active Directory configuration, networking layout, and troubleshooting summary.

## Active Directory Configuration

- **Domain:** corp.local
- **Domain Controller:** DC01
- **Organizational Units:** IT, HR, Finance, Sales, Management, Servers, Workstations
- **Security Groups:** IT_Users, HR_Users, Finance_Users, Sales_Users, Management_Users
- User accounts were created for each department, and common Help Desk tasks (password resets, enable/disable, rename, move between OUs) were practiced against them.

## Networking

| Machine | IP Address | Subnet Mask | DNS |
|---|---|---|---|
| DC01 | 192.168.10.10 | 255.255.255.0 | 192.168.10.10 |
| WIN11-01 | 192.168.10.20 | 255.255.255.0 | 192.168.10.10 |

NAT was used for internet connectivity, and a Host-Only network was configured for private communication between the domain controller and client. The Windows 11 client could not be joined to the domain due to a VirtualBox Host-Only networking issue — full troubleshooting steps are documented in [Day 5 notes](docs/day-5-notes.md).

## Skills Demonstrated
Windows Server administration · Active Directory administration · Virtualization (Oracle VirtualBox) · DNS configuration · IPv4/static IP configuration · Organizational Unit & security group management · User account lifecycle management · Network troubleshooting · Command-line diagnostics · Technical documentation

## What I Learned
This project provided hands-on experience building and administering an Active Directory environment end-to-end — from installing the hypervisor and OS, through promoting a domain controller, to organizing users with OUs and security groups and practicing routine Help Desk administration. It also gave me direct, practical experience diagnosing a real virtual networking failure using standard Windows command-line tools, rather than just reading about the process.

## Future Improvements
- Successfully join WIN11-01 to the corp.local domain
- Configure Group Policy Objects (GPOs)
- Create shared folders and NTFS/share permissions
- Automate administrative tasks with PowerShell
- Add additional Windows clients
- Practice more Help Desk troubleshooting scenarios
