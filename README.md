# 🏢 Enterprise Network Lab

A fully simulated enterprise network built in **Cisco Modeling Labs (CML)**, featuring multi-VLAN segmentation, HSRP redundancy, OSPF routing, Active Directory domain services, and centralized DHCP — all running on a single DNS-SVR VM.

---

## 📸 Lab Topology

![CML Topology](docs/images/topology.png)

*Figure 1 — Full lab topology as seen in Cisco Modeling Labs Workbench*

---

## 📋 Table of Contents

- [Overview](#overview)
- [Network Topology](#network-topology)
- [IP Addressing Scheme](#ip-addressing-scheme)
- [Device Inventory](#device-inventory)
- [Layer 2 — VLANs & Switching](#layer-2--vlans--switching)
- [Layer 3 — Routing & WAN](#layer-3--routing--wan)
- [High Availability — HSRP](#high-availability--hsrp)
- [Services — DNS-SVR](#services--dns-svr)
- [Security Features](#security-features)
- [VM Endpoints](#vm-endpoints)
- [Configuration Files](#configuration-files)
- [Lab Setup Guide](#lab-setup-guide)

---

## Overview

This lab simulates a small-to-medium enterprise network with:

- **5 VLANs** segmenting Guest, IT-Infrastructure, HR, Sales, and Finance traffic
- **Dual Distribution Layer Switches** (DSW1 + DSW2) with EtherChannel interconnect
- **Dual Access Layer Switches** (ASW1 + ASW2) with redundant uplinks to both DSWs
- **Core Router** with OSPF and NAT for internet connectivity via Primary ISP
- **Active Directory domain** (`omar.local`) with domain-joined clients
- **Centralized DHCP** serving all VLANs via IP Helper
- **DHCP Snooping**, **Port Security**, and **BPDUGuard** on access ports

---

## Network Topology

```
  [Primary ISP]
       |
  [Core-Router]  ← OSPF, NAT, ACL
   /          \
[DSW1]──EtherChannel──[DSW2]   ← Distribution (HSRP Active/Standby per VLAN)
  |  \          /  |
  |   \        /   |
[ASW1]        [ASW2]            ← Access (Port Security, DHCP Snooping)
  |              |
[VLAN 101]    [VLAN 100/102/103/104]
```

![Detailed Topology](docs/images/topology_detailed.png)

---

## IP Addressing Scheme

| VLAN ID | Name     | Subnet              | Gateway (HSRP VIP)  | DHCP Server       |
|---------|----------|---------------------|---------------------|-------------------|
| 100     | Guest    | 192.168.0.0/24      | 192.168.0.254       | 192.168.1.10      |
| 101     | IT-Infra | 192.168.1.0/26      | 192.168.1.62        | Static / Manual   |
| 102     | HR       | 192.168.1.64/26     | 192.168.1.126       | 192.168.1.10      |
| 103     | Sales    | 192.168.1.128/26    | 192.168.1.190       | 192.168.1.10      |
| 104     | Finance  | 192.168.1.192/27    | 192.168.1.222       | 192.168.1.10      |

### Point-to-Point Links (Infrastructure)

| Link                         | Subnet              | DSW1 IP          | DSW2 / Router IP  |
|------------------------------|---------------------|------------------|-------------------|
| Core-Router ↔ DSW1           | 192.168.1.224/30    | .226             | .225              |
| Core-Router ↔ DSW2           | 192.168.1.228/30    | .230             | .229              |
| DSW1 ↔ DSW2 (EtherChannel)   | 192.168.1.232/30    | .233             | .234              |

### Special Addresses

| Device      | IP                  | Notes                        |
|-------------|---------------------|------------------------------|
| DNS-SVR     | 192.168.1.10/26     | AD, DHCP, DNS, File Share    |
| Core-Router | Loopback0: 192.168.1.237/32 | OSPF Router ID       |
| DSW1        | Loopback0: 192.168.1.238/32 | OSPF Router ID       |
| DSW2        | Loopback0: 192.168.1.239/32 | OSPF Router ID       |

---

## Device Inventory

| Device       | Role              | Platform     | IOS Version |
|--------------|-------------------|--------------|-------------|
| Core-Router  | WAN / Edge Router | IOL-XE       | 17.16       |
| DSW1         | Distribution SW   | IOLL2-XE     | 17.16       |
| DSW2         | Distribution SW   | IOLL2-XE     | 17.16       |
| ASW1         | Access SW         | IOLL2-XE     | 17.16       |
| ASW2         | Access SW         | IOLL2-XE     | 17.16       |
| Primary ISP  | External Connector| CML External | —           |
| DNS-SVR      | Windows Server VM | VMware/CML   | —           |

---

## Layer 2 — VLANs & Switching

### VLAN Assignments

| VLAN | Name      | Purpose                             | Access Switch | Port(s)  |
|------|-----------|-------------------------------------|---------------|----------|
| 100  | Guest     | Untrusted guest devices             | ASW2          | E0/3     |
| 101  | IT-Infra  | Infrastructure servers (DNS-SVR)    | ASW1          | E0/2     |
| 102  | HR        | HR department workstations          | ASW2          | E1/0     |
| 103  | Sales     | Sales department workstations       | ASW2          | E1/1     |
| 104  | Finance   | Finance department workstations     | ASW2          | E0/2     |
| 105  | Native    | Native VLAN on all trunks (unused)  | —             | —        |

### Trunk Links

All trunk links carry VLANs 100–105 with VLAN 105 as the native VLAN:

```
DSW1 E0/3  ──── ASW1 E0/0   (Trunk)
DSW2 E0/3  ──── ASW2 E0/0   (Trunk)
DSW2 E1/0  ──── ASW1 E0/1   (Trunk — redundant uplink)
DSW1 E1/0  ──── ASW2 E0/1   (Trunk — redundant uplink)
```

### EtherChannel (DSW1 ↔ DSW2)

```
DSW1 E0/1 + E0/2  ──┐
                     ├── Port-channel1 (PAgP Desirable)
DSW2 E0/1 + E0/2  ──┘
```

![EtherChannel](docs/images/etherchannel_verify.png)

### Spanning Tree

- Mode: **Rapid-PVST+** on all switches
- PortFast + BPDUGuard enabled on all access ports
- Extends system-id enabled on DSW1, DSW2, ASW1, ASW2

---

## Layer 3 — Routing & WAN

### OSPF — Area 0

All routed interfaces participate in OSPF Area 0:

| Device      | Networks Advertised                                          |
|-------------|--------------------------------------------------------------|
| Core-Router | Default route (via `default-information originate`)         |
| DSW1        | 192.168.0.1, 192.168.1.1, .65, .129, .193 (SVI gateways)  |
| DSW2        | 192.168.0.2, 192.168.1.2, .66, .130, .194 (SVI gateways)  |

All P2P links use `ip ospf network point-to-point`.

### NAT (Core-Router)

PAT (overload) on `Ethernet0/0` (WAN):

```
access-list 1 permit 192.168.0.0 0.0.0.255
access-list 1 permit 192.168.1.0 0.0.0.255
ip nat inside source list 1 interface Ethernet0/0 overload
```

![Routing Table](docs/images/routing_table.png)

---

## High Availability — HSRP

HSRPv2 configured on all distribution SVIs. DSW2 is **Active** for most VLANs (higher priority 105), DSW1 is Active only for VLAN 101.

| VLAN | Group | VIP             | Active | Standby | Active Priority |
|------|-------|-----------------|--------|---------|-----------------|
| 100  | 2     | 192.168.0.254   | DSW2   | DSW1    | 105 (DSW2)      |
| 101  | 1     | 192.168.1.62    | DSW1   | DSW2    | 105 (DSW1)      |
| 102  | 3     | 192.168.1.126   | DSW2   | DSW1    | 105 (DSW2)      |
| 103  | 4     | 192.168.1.190   | DSW2   | DSW1    | 105 (DSW2)      |
| 104  | 5     | 192.168.1.222   | DSW2   | DSW1    | 105 (DSW2)      |

All groups use `standby preempt` on the active device.

![HSRP State](docs/images/hsrp_verify.png)

---

## Services — DNS-SVR

**IP:** `192.168.1.10/26` | **Domain:** `omar.local`

### Active Directory

- Domain: `omar.local`
- Users from HR, Sales, and Finance departments are domain-joined
- Guest VLAN clients are **not** domain-joined

![Active Directory](docs/images/ad_users.png)
![Active Directory-Computers](docs/images/ad_users_computers.png)

### DHCP Scopes

DHCP is hosted on DNS-SVR and distributed to VLANs via `ip helper-address 192.168.1.10` on each SVI.

| Scope Name | Subnet              | Served VLANs    |
|------------|---------------------|-----------------|
| Guest      | 192.168.0.0/24      | VLAN 100        |
| HR         | 192.168.1.64/26     | VLAN 102        |
| Sales      | 192.168.1.128/26    | VLAN 103        |
| Finance    | 192.168.1.192/27    | VLAN 104        |

> Note: VLAN 101 (IT-Infra) uses static addressing — DNS-SVR itself is statically assigned.

![DHCP Scopes](docs/images/dhcp_scopes.png)

### Shared Folder

A shared network folder is configured on DNS-SVR accessible to Finance VLAN users.

![Shared Folder](docs/images/shared_folder.png)

![Shared Folder Access Finance](docs/images/shared_folder_access_finance.png)

---

## Security Features

### Access Control List — `DENY_GUEST_DNS_SVR`

Applied **inbound** on Core-Router `E0/2` and `E0/3` to prevent Guest VLAN from directly accessing DNS-SVR, while still allowing DHCP:

```
ip access-list extended DENY_GUEST_DNS_SVR
 10 permit udp 192.168.0.0 0.0.0.255 host 192.168.1.10 eq bootps
 20 permit udp 192.168.0.0 0.0.0.255 host 192.168.1.10 eq bootpc
 30 deny   ip  192.168.0.0 0.0.0.255 host 192.168.1.10
 40 permit ip  any any
```

### DHCP Snooping

Enabled on ASW1 for VLANs 100, 102–104. Trusted ports face uplinks to distribution.

### Port Security (ASW1 & ASW2)

- Maximum 3 MAC addresses per access port
- Sticky MAC learning enabled
- Applied to all access-facing ports

### Login Security (All Devices)

```
login block-for 60 attempts 3 within 60
```

### SSH Only (VTY Lines)

```
line vty 0 4
 transport input ssh
 login local
```

---

## VM Endpoints

| VM          | VLAN | Domain Joined | Role                            |
|-------------|------|---------------|---------------------------------|
| dns-svr     | 101  | Yes (DC)      | AD DC, DNS, DHCP, File Share    |
| hr-pc       | 102  | Yes           | HR workstation                  |
| finance-pc  | 104  | Yes           | Finance workstation             |
| sales-pc    | 103  | Yes           | Sales workstation               |
| guest-pc    | 100  | No            | Guest / untrusted device        |

![VM Network Config](docs/images/vm_network_config.png)

![Domain Join Sales](docs/images/domain_join_sales.png)

![Domain Join Finance](docs/images/domain_join_finance.png)

![Domain Join HR](docs/images/domain_join_HR.png)

---

## Configuration Files

Device startup configurations extracted from the CML lab file:

| File | Device |
|------|--------|
| [`configs/core-router.txt`](docs/configs/core-router.txt) | Core-Router |
| [`configs/dsw1.txt`](docs/configs/dsw1.txt) | DSW1 |
| [`configs/dsw2.txt`](docs/configs/dsw2.txt) | DSW2 |
| [`configs/asw1.txt`](docs/configs/asw1.txt) | ASW1 |
| [`configs/asw2.txt`](docs/configs/asw2.txt) | ASW2 |
| [`Enterprise_Network_Lab.yaml`](Enterprise_Network_Lab.yaml) | Full CML Lab Export |

---

## Lab Setup Guide

### Prerequisites

- Cisco Modeling Labs (CML) 2.x or later (Free tier supported)
- VMware Workstation or compatible hypervisor for Windows VMs
- Windows Server ISO for DNS-SVR
- Windows 10/11 ISOs for endpoint VMs

### Import the Lab

1. Open CML and navigate to **Dashboard → Import**
2. Upload `Enterprise_Network_Lab.yaml`
3. Start all nodes

![Import Lab](docs/images/cml_import.png)

### Configure VM Bridges

Each VLAN has a corresponding bridge interface in CML:

| Bridge  | VLAN |
|---------|------|
| bridge1 | 101  |
| bridge2 | 100  |
| bridge3 | 102  |
| bridge4 | 103  |
| bridge5 | 104  |

Attach each VM's network adapter to the corresponding bridge in VMware.

### DNS-SVR Initial Setup

1. Assign static IP `192.168.1.10/26`, Gateway `192.168.1.62`
2. Install **Active Directory Domain Services** and promote to DC for `omar.local`
3. Configure **DNS** (installed automatically with AD)
4. Configure **DHCP Server** — create scopes for VLANs 100, 102, 103, 104
5. Create a **Shared Folder** accessible to Finance users
6. Create domain user accounts for HR, Sales, and Finance staff

### Join Endpoints to Domain

On each workstation (hr-pc, finance-pc, sales-pc):

```
Settings → System → About → Rename this PC (Advanced)
→ Change → Domain: omar.local
→ Enter domain admin credentials
→ Restart
```

---

## 📁 Repository Structure

```
enterprise-network-lab/
├── README.md                    ← This file
├── Enterprise_Network_Lab.yaml  ← CML lab export (import directly into CML)
└── docs/
    ├── images/                  ← Screenshots
    │   ├── topology.png
    │   ├── topology_detailed.png
    │   ├── etherchannel_verify.png
    │   ├── routing_table.png
    │   ├── hsrp_verify.png
    │   ├── ad_users_computers.png
    │   ├── ad_users.png
    │   ├── dhcp_scopes.png
    │   ├── shared_folder.png
    │   ├── shared_folder_access_finance.png
    │   ├── vm_network_config.png
    │   ├── domain_join_HR.png
    │   ├── domain_join_sales.png
    │   ├── domain_join_finance.png
    │   └── cml_import.png
    └── configs/
        ├── core-router.txt
        ├── dsw1.txt
        ├── dsw2.txt
        ├── asw1.txt
        └── asw2.txt

```
---
