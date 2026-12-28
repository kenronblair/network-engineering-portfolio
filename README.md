# Network Engineering Portfolio

**Kenron Blair** · Queens, NY · Open to relocation · [LinkedIn](https://linkedin.com/in/kenron-blair-b919591b3)  
[Cisco CCNA](https://www.credly.com/badges/e18f4d80-1972-4159-b8fa-623b25a08762) · [CompTIA Security+](https://www.credly.com/badges/281b98b9-86cf-44bd-8f19-85575d82c9e9) · [CompTIA Network+](https://www.credly.com/badges/5ac81dd3-da33-4bed-a996-31e0608528a2) · B.S. Computer Science & Cybersecurity, Hofstra University

I'm seeking NOC, network support and junior network engineering roles. Six Packet Tracer labs and one Cisco Modeling Labs build document how I design networks, test failure scenarios and troubleshoot connectivity problems.

## Featured projects

| Project | What I tested |
| --- | --- |
| [KenronTech core network (CML)](kenrontech-corp/07-core-network-build/) | Ran seven failover tests on Cisco IOS in CML. Losing a whole core switch cost 11 pings, but one dead bundle member cost 82 because LACP held it until its 90 s timeout. A [retest with fast LACP](kenrontech-corp/07-core-network-build/lacp-rate-test.md) cut the loss from 80 of 150 pings to 2 of 150. |
| [NetOps Toolkit](https://github.com/kenronblair/netops-toolkit) | The Python CLI separates invalid inventory records from VLAN, SSH and Telnet policy violations. 39 pytest cases cover file loading, validation and compliance checks. |
| [EtherChannel and HSRP](tier-02-routing-redundancy/06-etherchannel-hsrp/) | Tested five failure scenarios. When Sales lost internet access but IT stayed online, I traced the outage to an active gateway that had lost its upstream route. |
| [OSPF routing](tier-02-routing-redundancy/04-ospf-multirouter/) | Verified two equal-cost paths across a four-router ring, then tested how routing changed when a link failed and recovered. |
| [Inter-VLAN routing](tier-01-foundation/03-intervlan-routing/) | Traced a connectivity problem to a mismatch between VLAN membership and IP subnet assignment. |

## Campus network design

![Project 06 campus topology with one edge router, two distribution switches and two access switches](tier-02-routing-redundancy/06-etherchannel-hsrp/06-etherchannel-hsrp.png)

**Sales outage during uplink failure.** When DSW1 lost its uplink, it continued serving as the active gateway for Sales. IT used DSW2 and remained connected. During the simulated outage, 30 of 48 pings from a Sales PC failed (62.5%). I added HSRP interface tracking and a backup OSPF path, then verified recovery.

[Incident report](tier-02-routing-redundancy/06-etherchannel-hsrp/incident-report-uplink-blackhole.md) · [Change and rollback plan](tier-02-routing-redundancy/06-etherchannel-hsrp/change-request-hsrp-tracking.md) · [Test results and simulator limitations](tier-02-routing-redundancy/06-etherchannel-hsrp/)

## Demonstrated skills

- **Routing:** IPv4 subnetting, inter-subnet routing, router-on-a-stick, OSPF (`default-information originate`), Layer 3 switching, NAT/PAT
- **Switching:** VLANs, 802.1Q trunking, Spanning Tree / Rapid PVST+ (root bridge election, PortFast, BPDU Guard), LACP EtherChannel
- **Redundancy:** HSRP (priority, preempt, interface tracking with object tracking), failover testing
- **Troubleshooting:** `show` command verification, `tracert`, MAC address table analysis, root-cause analysis, incident reports and change requests
- **Tools:** Cisco Packet Tracer, Cisco Modeling Labs (CML), Git/GitHub

## Completed labs

### 🟢 Tier 1 — Foundation
> Core networking: subnetting, routing, VLANs

| # | Project | Topics Covered | Status |
|---|---|---|---|
| 01 | [Basic LAN — Dual Subnet Routed Network](tier-01-foundation/01-basic-lan/) | Subnetting, router interfaces, inter-subnet routing | ✅ Complete |
| 02 | [VLAN Segmentation Lab](tier-01-foundation/02-vlan-segmentation/) | VLANs, 802.1Q trunking, access ports | ✅ Complete |
| 03 | [Inter-VLAN Routing Lab](tier-01-foundation/03-intervlan-routing/) | Router-on-a-stick, subinterfaces, Layer 3 routing | ✅ Complete |

### 🔵 Tier 2 — Routing & Redundancy
> Networks that route dynamically and survive failures

| # | Project | Topics Covered | Status |
|---|---|---|---|
| 04 | [OSPF Multi-Router Network](tier-02-routing-redundancy/04-ospf-multirouter/) | OSPF, neighbor adjacency, reconvergence | ✅ Complete |
| 05 | [STP & Redundant Switching Lab](tier-02-routing-redundancy/05-stp-redundant-switching/) | STP, root bridge election, PortFast, BPDU Guard | ✅ Complete |
| 06 | [EtherChannel + HSRP Gateway Redundancy](tier-02-routing-redundancy/06-etherchannel-hsrp/) | LACP, HSRP, Rapid PVST+, OSPF, failover testing, incident report | ✅ Complete |

## Current project · [KenronTech Corp](kenrontech-corp/)

**Project 07 complete · Project 12 in progress**

I built the core of a simulated enterprise network in Cisco Modeling Labs: two IOSvL2 core switches sharing HSRP gateways, OSPF, and internet access through PAT on one edge router. In [Project 07](kenrontech-corp/07-core-network-build/), all 20 reachability tests from five hosts in five VLANs passed, and gateway, uplink and whole-core failures cost 0 to 11 pings. The running configs and CML lab export are in the project folder. I'll use the same environment for change requests, incident response and automation.

## Project roadmap

[KenronTech roadmap and planned deliverables](kenrontech-corp/README.md#roadmap)

Project 12 now checks local inventories. Next I’ll compare the policy with live CML switch settings, then test guest isolation on VLAN 70 in Project 08.

<details>
<summary>Current and planned work</summary>

| ID | Project | Focus |
|---|---|---|
| 12 | [NetOps Toolkit](https://github.com/kenronblair/netops-toolkit) | Published inventory validation, policy checks, logging and automated tests. Live collection is planned. |
| 08 | Security Hardening | Access policy and rollback |
| 09 | Network Services and Linux Administration | Ubuntu operations and recovery |
| 11 | Network Monitoring Stack | Alert quality and recovery metrics |
| 15 | Network CI Pipeline | Automated pre-change validation |
| 16 | AWS VPC with Terraform | Cloud routing and infrastructure as code |
| 17 | AI-Assisted Incident Triage | Human-reviewed incident drafts |
| 10 | NOC Troubleshooting Casebook | Ten incidents and packet analysis |
| 13 | Dual-ISP BGP Edge | IPv4 and IPv6 routing policy |
| 14 | Firewall and Site-to-Site VPN | Branch connectivity |
| 18 | Data Center Leaf-Spine Architecture | Clos fabric and east-west traffic |
| 19 | Multi-Vendor Network Automation | Cross-platform validation |

</details>

## Documentation Standards
Templates used across this portfolio live in [`docs/templates/`](docs/templates/): project README, incident report, change request with rollback, and runbook.

---

## Certifications
| Certification | Issuer | Status |
|---|---|---|
| [Cisco Certified Network Associate (CCNA)](https://www.credly.com/badges/e18f4d80-1972-4159-b8fa-623b25a08762) | Cisco | ✅ Certified (Dec 2026) |
| [CompTIA Security+](https://www.credly.com/badges/281b98b9-86cf-44bd-8f19-85575d82c9e9) | CompTIA | ✅ Certified |
| [CompTIA Network+](https://www.credly.com/badges/5ac81dd3-da33-4bed-a996-31e0608528a2) | CompTIA | ✅ Certified |

---

## Connect
- 📧 kblair1111@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/kenron-blair-b919591b3)
- 🐙 [GitHub](https://github.com/kenronblair)
