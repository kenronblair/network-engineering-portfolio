# VLAN Table

| VLAN | Name | Subnet | Virtual gateway | STP root + HSRP Active | Notes |
|---|---|---|---|---|---|
| 10 | SALES | 10.10.0.128/25 | 10.10.0.129 | KT-HQ-CSW-01 | Internet, internal servers |
| 20 | ENGINEERING | 10.10.1.0/26 | 10.10.1.1 | KT-HQ-CSW-01 | Internet, internal servers |
| 30 | HR-FINANCE | 10.10.1.64/27 | 10.10.1.65 | KT-HQ-CSW-02 | Isolated from Guest (ACLs in Project 08) |
| 40 | SERVERS | 10.10.1.96/27 | 10.10.1.97 | KT-HQ-CSW-02 | DNS, DHCP, syslog later |
| 70 | GUEST | 10.10.0.0/25 | 10.10.0.1 | KT-HQ-CSW-02 | Internet-only policy planned for Project 08 |
| 99 | MGMT | 10.10.1.128/27 | 10.10.1.129 | KT-HQ-CSW-01 | Device management and inter-core OSPF adjacency over Po1 |
| 998 | PARKING | None | None | N/A | Unused access ports, also shut down |
| 999 | NATIVE | None | None | N/A | Native VLAN on every trunk, carries no users |

The backup core is the secondary STP root and HSRP standby for each VLAN. The IOSvL2 cores split gateway duties. CSW-01 is preferred for Sales, Engineering and Management. CSW-02 is preferred for HR & Finance, Servers and Guest. The [IP plan](ip-plan.md) projects 113 and 107 endpoints respectively before counting management devices. These are sizing estimates, not measured traffic loads.

HSRP runs version 2, and each group number matches its VLAN ID.
