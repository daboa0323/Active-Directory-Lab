# Day 5 — Client Networking & Domain Join Troubleshooting

**Date:** August 2026
**Status:** ⚠️ Partially completed

## Objective
Configure networking between the Windows Server 2022 domain controller and the Windows 11 client VM in preparation for joining the client to the Active Directory domain.

## Environment

| Item | Value |
|---|---|
| Domain | corp.local |
| Domain Controller | DC01 |
| Client | WIN11-01 |
| Server OS | Windows Server 2022 |
| Client OS | Windows 11 |
| Virtualization | Oracle VirtualBox 7.2.14 |

## Network Configuration

Two network adapters were configured on each VM:

- **Adapter 1 — NAT:** provides internet connectivity
- **Adapter 2 — Host-Only:** provides a private network between DC01 and WIN11-01

### DC01 (Host-Only)
- IP Address: `192.168.10.10`
- Subnet Mask: `255.255.255.0`
- Preferred DNS: `192.168.10.10` (itself)

### WIN11-01 (Host-Only)
- IP Address: `192.168.10.20`
- Subnet Mask: `255.255.255.0`
- Preferred DNS: `192.168.10.10` (DC01)

## Network Troubleshooting

Tested connectivity from WIN11-01 to DC01 with `ping 192.168.10.10`. The connection did not succeed — observed request timeouts, "destination host unreachable," and general/transmit failures.

### Troubleshooting Steps Performed
1. Verified both VMs were using NAT for internet connectivity
2. Added a second network adapter to both VMs
3. Configured Adapter 2 as a Host-Only Adapter on both VMs
4. Verified the Host-Only adapter was enabled
5. Verified the VirtualBox Host-Only adapter cable was connected
6. Verified both VMs were on the same Host-Only network
7. Changed the VirtualBox Host-Only network from `192.168.56.0/24` to `192.168.10.0/24`
8. Configured DC01 with `192.168.10.10`
9. Configured WIN11-01 with `192.168.10.20`
10. Verified the subnet mask `255.255.255.0`
11. Verified the Windows 11 DNS server was `192.168.10.10`
12. Used `ipconfig` to verify IP configuration
13. Used `route print` to inspect the Windows routing table
14. Used `nslookup` to test DNS resolution
15. Verified the VirtualBox network adapter was set to "Cable Connected"
16. Verified the Windows network adapter was enabled

### Commands Used
```
ipconfig
ipconfig /all
ping 192.168.10.10
nslookup corp.local
route print
arp -a
netsh interface show interface
```

## Result
WIN11-01 was successfully configured with an IP address on the intended lab subnet, but communication with DC01 could not be established. The domain join was not completed. The issue appears related to communication between the VirtualBox Host-Only network adapters rather than the Windows IP/DNS configuration itself.

## Important Lessons
- Configuring multiple virtual network adapters (NAT + Host-Only)
- Configuring static IPv4 addresses and DNS for an AD environment
- Differentiating VirtualBox network types
- Using `ipconfig`, `ping`, `nslookup`, and `route print` to troubleshoot connectivity
- Systematically isolating a networking problem in a virtualized environment

## Screenshots
See [`screenshots/day-5/`](../screenshots/day-5/):
- `01-both-vms-running.png` — Both VMs running
- `02-windows11-network-settings.png` — Windows 11 network settings
- `03-network-troubleshooting.png` — Network troubleshooting session

> Note: several screenshots referenced in the original working notes (domain-join attempt, Host-Only network configuration dialog, individual IP configuration screens, and the routing table) weren't saved during the session and aren't included here.

## Final Status
**Day 5: Partially completed**

Completed:
- VirtualBox network configuration (NAT + Host-Only)
- Static IP configuration on both VMs
- DNS configuration
- Network troubleshooting

Not completed:
- Windows 11 domain join
- Domain user login from WIN11-01

The domain join will be revisited using an alternative virtual networking configuration.
