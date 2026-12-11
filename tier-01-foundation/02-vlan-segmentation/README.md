# 02 — VLAN Segmentation Lab

## What I Built
A three-switch topology that segments one LAN into three departments, Sales (VLAN 10), IT (VLAN 20) and Management (VLAN 30), using VLANs and 802.1Q trunks. Two access switches carry the Sales and IT users, and a third switch connects them and hosts the Management VLAN. This lab focuses purely on Layer 2 segmentation: no routing is configured, so devices can only reach others in the same VLAN. Project 03 builds on this exact topology by adding inter-VLAN routing.

## Topology
![Topology](02-vlan-segmentation.png)

| Device | Role | Connections |
|---|---|---|
| SW1 | Access switch | Sales PCs on Fa0/2–Fa0/3, IT PCs on Fa0/4–Fa0/5, R1 on Fa0/1, trunk to SW3 on Gig0/1 |
| SW2 | Access switch | Sales PCs on Fa0/2–Fa0/3, IT PCs on Fa0/4–Fa0/5, R1 on Fa0/1, trunk to SW3 on Gig0/1 |
| SW3 | Central switch | Management PC on Fa0/1, trunk to SW1 on Gig0/1, trunk to SW2 on Gig0/2 |
| R1 | Carried over from Project 01 | Connected to SW1 and SW2 Fa0/1 (VLAN 1 access ports); not configured for inter-VLAN routing in this lab |

SW1 and SW2 are not directly connected. All traffic between them, including same-VLAN traffic, crosses the trunks through SW3.

## VLAN Design

| VLAN | Name | Switch Ports | Hosts |
|---|---|---|---|
| 10 | SALES | SW1 Fa0/2–Fa0/3, SW2 Fa0/2–Fa0/3 | PC0, PC1 (SW1), PC4, PC5 (SW2) |
| 20 | IT | SW1 Fa0/4–Fa0/5, SW2 Fa0/4–Fa0/5 | PC2, PC3 (SW1), PC6, PC7 (SW2) |
| 30 | MANAGEMENT | SW3 Fa0/1 | PC8 |

The Management VLAN uses its own separate subnet from the data VLANs, keeping administrative traffic segmented from user traffic.

## Key Configuration

**Create and name the VLANs (on every switch):**
```
vlan 10
 name SALES
vlan 20
 name IT
vlan 30
 name MANAGEMENT
```

**Access ports (SW1 and SW2):**
```
interface range FastEthernet0/2 - 3
 switchport mode access
 switchport access vlan 10
!
interface range FastEthernet0/4 - 5
 switchport mode access
 switchport access vlan 20
```

**Management access port (SW3):**
```
interface FastEthernet0/1
 switchport mode access
 switchport access vlan 30
```

**802.1Q trunks (SW1/SW2 Gig0/1, SW3 Gig0/1–Gig0/2):**
```
interface GigabitEthernet0/1
 switchport mode trunk
```

---

## Verification & Testing

### show vlan brief output confirmed:
- VLAN 10 SALES — active on Fa0/2, Fa0/3 (SW1) and Fa0/2, Fa0/3 (SW2)
- VLAN 20 IT — active on Fa0/4, Fa0/5 (SW1) and Fa0/4, Fa0/5 (SW2)
- VLAN 30 MANAGEMENT — active on Fa0/1 (SW3)

### show interfaces trunk confirmed:
- Gig0/1 on SW1, SW2, SW3 — trunking, 802.1Q, VLANs 1,10,20,30 active

### Ping Test Results

| Source | Destination | VLAN Relationship | Result |
|---|---|---|---|
| PC0 VLAN10 SW1 | PC1 VLAN10 SW1 | Same VLAN same switch | ✅ Success |
| PC0 VLAN10 SW1 | PC4 VLAN10 SW2 | Same VLAN different switch | ✅ Success |
| PC2 VLAN20 SW1 | PC6 VLAN20 SW2 | Same VLAN different switch | ✅ Success |
| PC0 VLAN10 SW1 | PC2 VLAN20 SW1 | Different VLAN same switch | ❌ Fail |
| PC0 VLAN10 SW1 | PC6 VLAN20 SW2 | Different VLAN different switch | ❌ Fail |
| PC0 VLAN10 SW1 | PC8 VLAN30 SW3 | Different VLAN different switch | ❌ Fail |
| PC8 VLAN30 SW3 | PC0 VLAN10 SW1 | Different VLAN | ❌ Fail |

---

## Why Inter-VLAN Pings Fail
VLANs are separate Layer 2 broadcast domains. Traffic cannot cross 
from one VLAN to another without a Layer 3 routing decision. No 
router or Layer 3 switch is configured for inter-VLAN routing in 
this lab. That is going to be implemented in Project 03. The failed pings are 
not a misconfiguration they prove the VLANs are working correctly.

---

## What I Learned
- VLANs logically segment a network at Layer 2 regardless of 
  physical switch location, a Sales PC on SW1 and a Sales PC on 
  SW2 are in the same broadcast domain through trunk links
- Trunk ports carry traffic for multiple VLANs simultaneously 
  using 802.1Q encapsulation and access ports carry traffic for 
  one VLAN only
- VLANs must be created on each switch independently, they do 
  not automatically propagate without VTP
- Inter-VLAN communication requires a Layer 3 device a such as a router 
  or Layer 3 switch in order to make routing decisions between VLANs
- The management VLAN should use a completely separate subnet 
  from data VLANs to ensure proper segmentation
- show vlan brief and show interfaces trunk are the primary 
  verification commands for VLAN and trunk configuration

---

## Troubleshooting Encountered
Initially assigned all four SW1 PCs to VLAN 10 using interface 
range. Used show vlan brief to identify the error and corrected 
by reassigning Fa0/4 and Fa0/5 to VLAN 20 using switchport 
access vlan 20. This reinforced the importance of verifying 
port assignments immediately after configuration.

---

## Files in This Directory
| File | Description |
|---|---|
| README.md | This documentation file |
| 02-vlan-segmentation.png | Network topology diagram |
| 02-vlan-segmentation.pkt | Cisco Packet Tracer lab file |
| SW1_running-config.txt | Switch 1 running configuration |
| SW2_running-config.txt | Switch 2 running configuration |
| SW3_running-config.txt | Switch 3 running configuration |

---

## Tools Used
- Cisco Packet Tracer 8.x
- GitHub for version control and documentation

## Next Project
[Project 03 — Inter-VLAN Routing](../03-intervlan-routing/) — 
Adding a router-on-a-stick configuration to enable routing 
between VLANs 10, 20, and 30.
