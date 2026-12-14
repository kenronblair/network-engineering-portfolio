# IP Address Plan

One private block for the whole site, 10.10.0.0/16, carved with VLSM. Each subnet is sized for 25% growth, and the largest subnets are assigned first so they stay aligned.

## User and management subnets

| VLAN | Name | Hosts today | Hosts with 25% growth | Network | Usable range | VIP | CSW-01 | CSW-02 |
|---|---|---|---|---|---|---|---|---|
| 70 | Guest | 60 | 75 | 10.10.0.0/25 | 10.10.0.1 to 10.10.0.126 | 10.10.0.1 | 10.10.0.2 | 10.10.0.3 |
| 10 | Sales | 50 | 63 | 10.10.0.128/25 | 10.10.0.129 to 10.10.0.254 | 10.10.0.129 | 10.10.0.130 | 10.10.0.131 |
| 20 | Engineering | 40 | 50 | 10.10.1.0/26 | 10.10.1.1 to 10.10.1.62 | 10.10.1.1 | 10.10.1.2 | 10.10.1.3 |
| 30 | HR & Finance | 15 | 19 | 10.10.1.64/27 | 10.10.1.65 to 10.10.1.94 | 10.10.1.65 | 10.10.1.66 | 10.10.1.67 |
| 40 | Servers | 10 | 13 | 10.10.1.96/27 | 10.10.1.97 to 10.10.1.126 | 10.10.1.97 | 10.10.1.98 | 10.10.1.99 |
| 99 | Management | 10 | 13 | 10.10.1.128/27 | 10.10.1.129 to 10.10.1.158 | 10.10.1.129 | 10.10.1.130 | 10.10.1.131 |

All six subnets fit inside **10.10.0.0/23** (10.10.0.0 to 10.10.1.255), so one route can describe the whole office. The rest of 10.10.0.0/16 stays free for growth or a future branch.

**Addressing convention:** the first three usable addresses of each subnet are the VIP, CSW-01 and CSW-02. Hosts start at the 10th address of their subnet. The access switches are managed through VLAN 99: KT-HQ-ASW-01 is 10.10.1.132 and KT-HQ-ASW-02 is 10.10.1.133, with 10.10.1.129 as their default gateway.

## Point-to-point links

| Link | Subnet | Side A | Side B |
|---|---|---|---|
| EDGE-01 to CSW-01 | 10.10.255.0/30 | 10.10.255.1 | 10.10.255.2 |
| EDGE-01 to CSW-02 | 10.10.255.4/30 | 10.10.255.5 | 10.10.255.6 |
| EDGE-01 to internet | DHCP from the External Connector | DHCP address | N/A (ISP side) |

## Loopbacks

EDGE-01 and both IOSvL2 cores use Loopback0 for OSPF router IDs. Both IOL-L2 access switches use their VLAN 99 management addresses. Their /32 entries below are reservations only.

| Device | Loopback0 |
|---|---|
| KT-HQ-EDGE-01 | 10.10.254.1/32 |
| KT-HQ-CSW-01 | 10.10.254.11/32 |
| KT-HQ-CSW-02 | 10.10.254.12/32 |
| KT-HQ-ASW-01 | 10.10.254.21/32 (reserved) |
| KT-HQ-ASW-02 | 10.10.254.22/32 (reserved) |

**Loopback rule:** 10.10.254.0/24 is reserved for loopbacks. The last octet shows the role: 1 = edge, 1x = core switches, 2x = access switches.

Point-to-point links come from 10.10.255.0/24 in /30 blocks. I chose /30 over /31 because every platform supports it and it's easier to read in a ticket; with a whole /24 reserved for links, saving two addresses per link doesn't matter here.
