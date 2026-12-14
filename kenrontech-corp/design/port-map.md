# Port Map (Low-Level Design)

## Port standard

- Both IOSvL2 cores use GigabitEthernet (Gi). Gi0/0 connects to EDGE-01, Gi0/1 and Gi0/2 form the inter-core bundle, and Gi1/0 through Gi1/3 connect to the access switches. Gi0/3 is spare.
- The IOL edge router and IOL-L2 access switches use Ethernet (E). Access uplinks use E0/x and host ports use E1/x.
- Port-channels: Po1 is core to core, Po2 is each core to ASW-01, Po3 is each core to ASW-02. Access switches use Po1 toward CSW-01 and Po2 toward CSW-02.
- Interface descriptions follow `TO-<remote device>-<remote interface>`, for example `TO-KT-HQ-CSW-02-Gi0/1`.
- Trunks: 802.1Q, LACP active, native VLAN 999, DTP off (`switchport nonegotiate`). Access ports: PortFast and BPDU Guard. Unused ports: shut down in VLAN 998.

## Cable schedule

One row per physical cable. The A end is the upstream device.

| Cable | A device | A int | Z device | Z int | Link | Po (A / Z) | VLANs or addressing |
|---|---|---|---|---|---|---|---|
| C01 | KT-HQ-EDGE-01 | E0/0 | KT-HQ-CSW-01 | Gi0/0 | Routed | N/A | 10.10.255.0/30 (.1 / .2) |
| C02 | KT-HQ-EDGE-01 | E0/1 | KT-HQ-CSW-02 | Gi0/0 | Routed | N/A | 10.10.255.4/30 (.5 / .6) |
| C03 | KT-HQ-EDGE-01 | E0/2 | External Connector | N/A | Internet | N/A | DHCP from ISP, NAT outside |
| C04 | KT-HQ-CSW-01 | Gi0/1 | KT-HQ-CSW-02 | Gi0/1 | Trunk | Po1 / Po1 | 10, 20, 30, 40, 70, 99 |
| C05 | KT-HQ-CSW-01 | Gi0/2 | KT-HQ-CSW-02 | Gi0/2 | Trunk | Po1 / Po1 | 10, 20, 30, 40, 70, 99 |
| C06 | KT-HQ-CSW-01 | Gi1/0 | KT-HQ-ASW-01 | E0/0 | Trunk | Po2 / Po1 | 10, 20, 99 |
| C07 | KT-HQ-CSW-01 | Gi1/1 | KT-HQ-ASW-01 | E0/1 | Trunk | Po2 / Po1 | 10, 20, 99 |
| C08 | KT-HQ-CSW-01 | Gi1/2 | KT-HQ-ASW-02 | E0/0 | Trunk | Po3 / Po1 | 30, 40, 70, 99 |
| C09 | KT-HQ-CSW-01 | Gi1/3 | KT-HQ-ASW-02 | E0/1 | Trunk | Po3 / Po1 | 30, 40, 70, 99 |
| C10 | KT-HQ-CSW-02 | Gi1/0 | KT-HQ-ASW-01 | E0/2 | Trunk | Po2 / Po2 | 10, 20, 99 |
| C11 | KT-HQ-CSW-02 | Gi1/1 | KT-HQ-ASW-01 | E0/3 | Trunk | Po2 / Po2 | 10, 20, 99 |
| C12 | KT-HQ-CSW-02 | Gi1/2 | KT-HQ-ASW-02 | E0/2 | Trunk | Po3 / Po2 | 30, 40, 70, 99 |
| C13 | KT-HQ-CSW-02 | Gi1/3 | KT-HQ-ASW-02 | E0/3 | Trunk | Po3 / Po2 | 30, 40, 70, 99 |
| C14 | KT-HQ-ASW-01 | E1/0 | SALES-PC-01 | eth0 | Access | N/A | VLAN 10, 10.10.0.138 |
| C15 | KT-HQ-ASW-01 | E1/1 | ENG-PC-01 | eth0 | Access | N/A | VLAN 20, 10.10.1.10 |
| C16 | KT-HQ-ASW-02 | E1/0 | HR-PC-01 | eth0 | Access | N/A | VLAN 30, 10.10.1.74 |
| C17 | KT-HQ-ASW-02 | E1/1 | SRV-01 | eth0 | Access | N/A | VLAN 40, 10.10.1.106 |
| C18 | KT-HQ-ASW-02 | E1/2 | GUEST-PC-01 | eth0 | Access | N/A | VLAN 70, 10.10.0.10 |

## Port utilization

| Device | Ethernet ports used | Spare Ethernet ports |
|---|---|---|
| KT-HQ-EDGE-01 | 3 of 4 | E0/3 |
| KT-HQ-CSW-01 | 7 of 8 | Gi0/3 |
| KT-HQ-CSW-02 | 7 of 8 | Gi0/3 |
| KT-HQ-ASW-01 | 6 of 8 | E1/2, E1/3 |
| KT-HQ-ASW-02 | 7 of 8 | E1/3 |

Counts include the planned Phase E host connections. EDGE-01 uses three of four Ethernet ports. Serial interfaces are excluded. Shut down spare ports and park unused Layer 2 switch ports in VLAN 998.

The five hosts fill all 5 auxiliary node slots in CML-Free. They use static IPs until DHCP is added in Project 09.
