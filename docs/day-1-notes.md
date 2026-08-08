# Day 1 — Lab Environment Setup

**Date:** July 28, 2026
**Status:** ✅ Completed

## Objective
Build the foundation of the lab by installing a hypervisor and creating the two virtual machines that make up the environment: a Windows Server 2022 domain controller and a Windows 11 client.

## Lab Environment

| Component | Value |
|---|---|
| Hypervisor | Oracle VirtualBox |
| Host OS | Windows 11 |
| Guest OS #1 | Windows Server 2022 Evaluation |
| Guest OS #2 | Windows 11 Enterprise Evaluation |

### Domain Controller VM (DC01)
| Setting | Value |
|---|---|
| RAM | 4096 MB |
| CPU | 2 vCPUs |
| Storage | 60 GB Dynamic Disk |

### Client VM (WIN11-01)
| Setting | Value |
|---|---|
| RAM | 4096 MB |
| CPU | 2 vCPUs |
| Storage | 50 GB Dynamic Disk |

## Tasks Completed
- Installed Oracle VirtualBox
- Downloaded the Windows Server 2022 Evaluation ISO
- Created the Windows Server virtual machine
- Created the Windows 11 virtual machine
- Resolved an AMD-V virtualization error
- Successfully installed Windows Server 2022
- Successfully installed Windows 11
- Verified both virtual machines boot successfully

## Issues Encountered

### Issue 1 — AMD-V disabled in BIOS
**Error:** `VERR_SVM_DISABLED` — AMD-V is disabled in the BIOS.
**Resolution:** Entered the motherboard BIOS, enabled SVM Mode (AMD Virtualization), and restarted the host. VirtualBox then launched the VMs successfully.

### Issue 2 — License terms not found during install
**Error:** "Windows cannot find the Microsoft Software License Terms."
**Resolution:** Verified the ISO against the official Microsoft Windows Server 2022 Evaluation download, adjusted the VirtualBox VM configuration, and recreated the VM. The installation then completed successfully.

### Issue 3 — Wrong server edition installed
**Observation:** Installed the Server Core edition instead of Desktop Experience, so the VM booted to a command prompt instead of a desktop.
**Next step:** Reinstall using the Desktop Experience edition to align with GUI-based Active Directory administration.

## Skills Practiced
- Virtualization fundamentals
- BIOS configuration
- AMD-V (SVM) virtualization
- Virtual machine creation and sizing
- Windows Server / Windows 11 installation
- Troubleshooting installation errors

## Screenshots
See [`screenshots/day-1-2/`](../screenshots/day-1-2/):
- `01-virtualbox-manager-vms-created.png` — VirtualBox Manager showing both VMs created
- `02-server-manager-dc01-local-server.png` — Server Manager Local Server view on DC01
- `03-ad-ds-role.png` — AD DS role reference
- `04-installation-complete.png` — Windows Server installation complete
- `05-dc-first-logon-password-change.png` — First logon password change prompt on the server
- `06-windows11-client-desktop.png` — Windows 11 client desktop running
