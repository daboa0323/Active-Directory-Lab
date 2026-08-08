# Day 2 — Server Verification & Edition Fix

**Date:** July 28, 2026
**Status:** ✅ Completed

## Objective
Verify the Windows Server 2022 installation and prepare the server environment for Active Directory by correcting the installed edition.

## Tasks Completed

### 1. Verified Windows Server Installation
- Successfully booted Windows Server 2022 Evaluation
- Confirmed the OS was installed correctly
- Logged in using the Administrator account

### 2. Identified Incorrect Server Edition
Observed the server booting directly into Command Prompt instead of the Windows desktop, and determined that Server Core had been installed instead of Desktop Experience.

### 3. Resolved the Issue
Reinstalled Windows Server 2022 using the Desktop Experience edition, since it provides the graphical interface needed for AD administration and is better suited for learning Windows Server.

### 4. Virtual Machine Configuration

| Setting | Value |
|---|---|
| Hypervisor | Oracle VirtualBox |
| VM Name | DC01 |
| Memory | 4096 MB |
| Processors | 2 |
| Virtual Disk | 60 GB (Dynamic) |
| OS | Windows Server 2022 Evaluation (Desktop Experience) |

## Issues Encountered

**Issue:** Server started in Command Prompt only.
**Cause:** Server Core edition was installed.
**Resolution:** Reinstalled Windows Server 2022 using the Desktop Experience edition.
**Outcome:** Obtained the graphical desktop environment required for the rest of the lab.

## Screenshots
Day 1 and Day 2 share a screenshot set — see [`screenshots/day-1-2/`](../screenshots/day-1-2/).
