# Day 3 — Active Directory Domain Services & Domain Controller Promotion

**Date:** July 29, 2026
**Status:** ✅ Completed

## Objective
Configure Windows Server 2022 as an Active Directory Domain Controller by installing AD DS and creating a new Active Directory forest.

## Tasks Completed

### 1. Renamed the Server
Changed the computer name to `DC01` and restarted the server to apply the change.

### 2. Configured Network Settings
- Configured a static IPv4 address for the server
- Verified the network configuration using `ipconfig`
- Set the server as its own preferred DNS server

### 3. Installed Active Directory Domain Services
- Opened Server Manager
- Used the Add Roles and Features Wizard
- Installed the AD DS role
- Confirmed the installation completed successfully

### 4. Promoted the Server to a Domain Controller
- Selected "Promote this server to a domain controller"
- Created a new Active Directory forest
- Configured the root domain name: **corp.local**
- Created the Directory Services Restore Mode (DSRM) password
- Accepted the default DNS configuration
- Completed the installation; the server restarted automatically

### 5. Verified Active Directory
- Logged in using the domain Administrator account
- Confirmed Active Directory tools were installed in Server Manager
- Opened Active Directory Users and Computers
- Confirmed the `corp.local` domain was created successfully

## Tools Verified
- Active Directory Users and Computers
- Active Directory Administrative Center
- DNS Manager
- Active Directory Sites and Services
- Group Policy Management

## Skills Practiced
- Windows Server administration
- Active Directory domain controller deployment
- AD DS configuration
- Static IP and DNS configuration
- Enterprise authentication concepts

## Knowledge Gained
Active Directory is Microsoft's directory service for centrally managing users, computers, groups, and security policies. A domain controller stores the AD database and authenticates users on the network. DNS is automatically integrated with AD and is required for domain services to function.

## Issues Encountered
No major issues during the promotion. A DNS delegation warning appeared during installation — this is expected in a lab environment with no parent DNS zone and does not affect functionality.

## Screenshots
See [`screenshots/day-3/`](../screenshots/day-3/):
- `01-server-renamed-dc01.png` — Server renamed to DC01
- `02-static-ip-configuration.png` — Static IPv4 configuration
- `03-ad-ds-installation-complete.png` — AD DS installation complete
- `04-promote-to-domain-controller-wizard.png` — Promote to Domain Controller wizard
- `05-new-forest-corp-local.png` — New forest configuration (corp.local)
- `06-server-manager-after-reboot.png` — Server Manager after reboot
- `07-active-directory-users-and-computers.png` — Active Directory Users and Computers
- `08-corp-local-domain-expanded.png` — corp.local domain expanded
- `09-dns-manager.png` — DNS Manager
- `10-successful-domain-login.png` — Successful domain login after promotion

## Next Steps (Day 4)
- Create Organizational Units (OUs)
- Create user accounts and security groups
- Practice password resets, account unlock, disable/enable
- Join the Windows 11 client to the domain
