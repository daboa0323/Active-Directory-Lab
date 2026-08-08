# Day 4 — Organizational Units, Users, Groups & Help Desk Tasks

**Date:** July 30, 2026
**Status:** ✅ Completed

## Objective
Expand the Active Directory environment by creating Organizational Units (OUs), user accounts, and security groups, and practice common Help Desk administrative tasks.

## Tasks Completed

### 1. Created Organizational Units
Created the following OUs under the `corp.local` domain to organize users, computers, and resources by department:
- IT
- HR
- Finance
- Sales
- Management
- Servers
- Workstations

### 2. Created User Accounts
Created test user accounts for each department:

| Department | Users |
|---|---|
| IT | John Smith (jsmith), Emily Carter (ecarter), David Wilson (dwilson) |
| HR | Sarah Davis (sdavis), Jessica Brown (jbrown) |
| Finance | Michael Johnson (mjohnson), Kevin Thomas (kthomas) |
| Sales | Alex Miller (amiller), Olivia Moore (omoore) |
| Management | Robert White (rwhite) |

Assigned passwords to each account and verified successful creation.

### 3. Created Security Groups
Created the following Global Security Groups:
- IT_Users
- HR_Users
- Finance_Users
- Sales_Users
- Management_Users

These groups simplify permission assignment and user management.

### 4. Added Users to Security Groups
Added users to their departmental security groups — for example, IT_Users received John Smith, Emily Carter, and David Wilson. Verified membership through the Members tab in Active Directory Users and Computers.

### 5. Practiced Help Desk Tasks
- Reset a user's password
- Disabled a user account
- Enabled a user account
- Renamed a user account
- Moved a user to another Organizational Unit
- Created and deleted a temporary test user

These tasks simulate common Help Desk / Desktop Support responsibilities.

## Tools Used
- Server Manager
- Active Directory Users and Computers
- Active Directory Domain Services

## Skills Practiced
- Active Directory administration
- User account and OU management
- Security group management
- Password reset and account enable/disable procedures
- Moving objects within Active Directory

## Knowledge Gained
Organizational Units organize AD objects by department or function. Security groups let administrators assign permissions to many users at once instead of configuring each account individually. Centralized user management makes it easier to enforce policy and control access to network resources.

## Issues Encountered
No major issues. All OUs, user accounts, and security groups were verified successfully.

## Screenshots
See [`screenshots/day-4/`](../screenshots/day-4/):
- `01-active-directory-users-and-computers.png` — ADUC overview
- `02-organizational-units.png` — Organizational Units created
- `03-it-users.png` — IT department users
- `04-hr-users.png` — HR department users
- `05-finance-users.png` — Finance department users
- `06-sales-users.png` — Sales department users
- `07-group-membership.png` — Security group membership
- `08-password-reset.png` — Password reset
- `09-disabled-user.png` — Disabled user account
- `10-enabled-user.png` — Enabled user account
- `11-renamed-user.png` — Renamed user account
- `12-moved-user.png` — User moved to another OU
- `13-day4-completed.png` — Day 4 completed state
- `14-error-encountered.png` — An error encountered and resolved during the day's work

> Note: a couple of screenshots referenced in the original working notes (Management OU users, the security groups list, and the deleted test-user confirmation) weren't saved during the session and aren't included here.

## Next Steps (Day 5)
- Configure the Windows 11 client network settings
- Join WIN11-01 to the corp.local domain
- Log in using a domain user account and verify communication with the DC
