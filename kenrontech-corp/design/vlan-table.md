# VLAN Table

| VLAN | Name | Subnet | Virtual gateway | STP root + HSRP Active | Notes |
|---|---|---|---|---|---|
| 10 | SALES | 10.10.0.128/25 | 10.10.0.129 | KT-HQ-CSW-01 | Internet, internal servers |
| 20 | ENGINEERING | 10.10.1.0/26 | 10.10.1.1 | KT-HQ-CSW-01 | Internet, internal servers |
| 30 | HR-FINANCE | 10.10.1.64/27 | 10.10.1.65 | KT-HQ-CSW-02 | Isolated from Guest (ACLs in Project 08) |
| 40 | SERVERS | 10.10.1.96/27 | 10.10.1.97 | KT-HQ-CSW-02 | DNS, DHCP, syslog later |
| 70 | GUEST | 10.10.0.0/25 | 10.10.0.1 | KT-HQ-CSW-02 | Internet only |
| 99 | MGMT | 10.10.1.128/27 | 10.10.1.129 | KT-HQ-CSW-01 | Device management |
| 998 | PARKING | None | None | N/A | Unused access ports, also shut down |
| 999 | NATIVE | None | None | N/A | Native VLAN on every trunk, carries no users |

The backup core is the secondary STP root and HSRP standby for each VLAN. Gateway load is split by expected traffic: CSW-01 carries Sales and Engineering (113 users with growth), CSW-02 carries HR & Finance, Servers and Guest (107).

HSRP runs version 2, and each group number matches its VLAN ID.
