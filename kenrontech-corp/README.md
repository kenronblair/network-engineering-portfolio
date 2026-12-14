# KenronTech Corp

KenronTech Corp is a fictional 130-person IT services company with one headquarters office in Queens, NY. I'm its network engineer. Every project from 07 onward builds, changes, breaks, monitors or automates this same network, running on real Cisco IOS in Cisco Modeling Labs (CML).

![High-level design](design/hld-diagram.png)

## Projects

| # | Project | Status |
|---|---|---|
| 07 | Core Network Build | 🔨 In progress (design complete, Phase C underway) |
| 08 | Security Hardening | ⏳ Upcoming |
| 09 | Network Services | ⏳ Upcoming |
| 10 | NOC Troubleshooting Casebook | ⏳ Upcoming |
| 11 | Monitoring Stack | ⏳ Upcoming |
| 12 | Network Automation Toolkit | ⏳ Upcoming |

## Company brief

| Department | Staff | Needs |
|---|---|---|
| Sales | 50 | Internet, internal servers |
| Engineering | 40 | Internet, internal servers, management access to network devices later |
| HR & Finance | 15 | Internet, internal servers; must be isolated from Guest |
| Servers | 10 servers | DNS, DHCP, syslog and monitoring (added in later projects) |
| Guest Wi-Fi | up to 60 devices | Internet only, no access to anything internal |
| Network management | 1 subnet | Switch and router management, monitoring traffic |

**Capacity assumptions**

The three named departments account for 105 of 130 employees. The brief leaves 25 employees unassigned. The IP plan uses the listed department and guest counts with a 25% growth allowance over two years. Confirm where the remaining employees belong before validating production capacity.

The two access switches and sample hosts represent traffic paths in CML. A physical deployment would need a separate count of wired ports, wireless clients and uplink capacity.

## Requirements

**Availability**
1. With EDGE-01 and the ISP link available, internet access must recover after convergence if one bundle member, access uplink bundle, core-to-edge link or core switch fails.
2. Every user VLAN has a virtual default gateway shared by two core switches, with the STP root matching the active gateway.
3. Access switches connect to both core switches with LACP bundles.
4. When a core’s direct uplink to EDGE-01 goes down, the peer with a working uplink must take over its active gateway groups.

**Routing and internet**

5. The core switches and the edge router run OSPF in a single area.
6. The edge router gives the rest of the network a default route through OSPF, not static routes on every device.
7. All internal users reach the real internet through the edge router using NAT overload (PAT).

**Addressing and segmentation**

8. Each department and the guest network gets its own VLAN and subnet, sized for 25% growth with no wasted /24s.
9. All internal addressing comes from one summarizable block for the site.
10. EDGE-01 and both core switches use /32 loopbacks for OSPF router IDs. The Layer 2 access switches use VLAN 99 management SVIs. Their /32 addresses are reserved for future use.
11. Device names follow one documented naming standard.

**Operations**

12. Unused switch ports are shut down and trunks carry only the VLANs they need.
13. The design is documented before the build: diagram, IP plan, VLAN table and port map.
14. Every change after the initial build goes through a change request (starting in Project 08).

## Design documents

| Doc | Contents |
|---|---|
| [Naming standard](design/naming-standard.md) | Hostname format and device names |
| [IP plan](design/ip-plan.md) | VLSM subnets, gateway convention, point-to-point links, loopbacks |
| [VLAN table](design/vlan-table.md) | VLAN IDs, STP root and HSRP Active per VLAN, native and parking VLANs |
| [High-level diagram](design/hld-diagram.png) | Topology and VLAN placement ([draw.io source](design/hld-diagram.drawio)) |
| [Port map](design/port-map.md) | Port standard, cable schedule, port utilization |

## Design review

This review maps the 14 requirements to the planned design. Phase F will test recovery from campus failures. The edge router and ISP link remain single points of failure.

| # | Requirement | Design approach |
|---|---|---|
| 1 | Recovery after one redundant campus link or core failure | LACP bundles survive a cable loss, each access switch uplinks to both cores, and each core has its own routed link to EDGE-01 |
| 2 | Shared virtual gateway, STP root matches Active | HSRPv2 VIP per VLAN; root and Active aligned per VLAN |
| 3 | Access switches use LACP to both cores | Po1 to CSW-01 and Po2 to CSW-02 on each access switch |
| 4 | Gateway takeover on direct uplink loss | Uplink tracking, decrement 20, preempt, plus a VLAN 99 OSPF backup path |
| 5 | OSPF single area | Area 0 on EDGE-01, CSW-01 and CSW-02 |
| 6 | Default route through OSPF | `default-information originate` on EDGE-01 |
| 7 | Internet through PAT | NAT overload on EDGE-01: inside on E0/0 and E0/1, outside on E0/2, matching 10.10.0.0/16 |
| 8 | VLAN per department, sized for growth | Six VLANs from /25 to /27 |
| 9 | One summarizable block | 10.10.0.0/16 for the site; all user subnets fit in 10.10.0.0/23 |
| 10 | Routed loopbacks and Layer 2 management | 10.10.254.0/24. EDGE-01 and the cores use them as OSPF router IDs; the access switches are Layer 2 only, so theirs are reserved and they're managed on VLAN 99 |
| 11 | Naming standard | `COMPANY-SITE-ROLE-##` |
| 12 | Unused ports shut, trunks pruned | Unused ports shut in VLAN 998; each trunk carries only its VLANs |
| 13 | Design documented before the build | All design docs finished before CML |
| 14 | Change requests after the build | Starts in Project 08 |

**Fixed during review**
- Hosts had no addresses, since DHCP doesn't arrive until Project 09. They now have static IPs.
- The access switches had no management IPs. They now use 10.10.1.132 and 10.10.1.133 on VLAN 99.
- Gateway labels still used old CORE-01/CORE-02 names. Renamed to CSW-01/CSW-02.
- The /30 vs /31 choice wasn't written down. Added to the IP plan.

**Build standard carried from Project 06:** HSRP version 2 with the group number equal to the VLAN ID, so no command ever lands in group 0 by accident.

## Known Limitations and Future Improvements

| Current design | Limitation | Future improvement |
|---|---|---|
| VLAN 99 carries management traffic and the inter-core OSPF adjacency | A change to this VLAN can affect both functions. | Evaluate a dedicated inter-core transit VLAN. |
| HSRP tracks the direct uplink’s line protocol | An upstream failure can leave the interface up. A default route may also remain available through the other core. | Compare interface tracking with a reachability check specific to each direct path. |
| One edge router | An EDGE-01 outage interrupts internet access. All five CML network slots are allocated. | Evaluate a second edge router when lab capacity permits. |
| One ISP connection | Both cores depend on the same provider link. | Test a dual-ISP BGP design in Project 13. |
| Two representative access switches | The lab cannot establish physical capacity for the full staff. | Confirm endpoint distribution and size access ports, wireless coverage and uplinks for growth. |

These are candidates for future change requests. Project 07 retains the existing topology, VLANs and addressing.

## Lab platform

| Slot | Device | CML image |
|---|---|---|
| Network 1 | Edge router | IOL |
| Network 2 to 3 | Core switches (Layer 3) | IOSvL2 |
| Network 4 to 5 | Access switches | IOL-L2 |
| Auxiliary 1 to 4 | One user PC each for Sales, Engineering, HR & Finance and Guest | Alpine |
| Auxiliary 5 | Server for later projects | Alpine or Ubuntu |
| Free | Internet uplink | External Connector |

### Why I switched the core switches to IOSvL2

Requirement 4 calls for the standby gateway to take over when the active core loses its direct uplink to EDGE-01. During the Phase A2 feature test, the IOL-L2 image I tested accepted only a tracking object number in the HSRP command, but lacked the `track` command needed to create that object.

I moved CSW-01 and CSW-02 to IOSvL2 and repeated the two-switch test on VLAN 99. With CSW-01’s Gi0/0 disconnected, tracking object 1 reported Down. The 20-point decrement lowered CSW-01’s HSRP priority from 110 to 90. With preemption enabled, CSW-02 became Active at priority 100.

This confirmed direct uplink tracking in the two-switch test. Phase F will test recovery across the full topology. I kept both access switches on IOL-L2 because it uses less RAM and supports the access-layer features planned for Project 08.
