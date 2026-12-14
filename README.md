# Network Engineering Portfolio

**Kenron Blair** · Queens, NY · Open to relocation · [LinkedIn](https://linkedin.com/in/kenron-blair-b919591b3)  
[Cisco CCNA](https://www.credly.com/badges/e18f4d80-1972-4159-b8fa-623b25a08762) · [CompTIA Security+](https://www.credly.com/badges/281b98b9-86cf-44bd-8f19-85575d82c9e9) · [CompTIA Network+](https://www.credly.com/badges/5ac81dd3-da33-4bed-a996-31e0608528a2) · B.S. Computer Science & Cybersecurity, Hofstra University

I'm seeking NOC, network support and junior network engineering roles. These six Packet Tracer labs document how I design networks, test failure scenarios and troubleshoot connectivity problems.

## Featured projects

| Project | What I tested |
| --- | --- |
| [EtherChannel and HSRP](tier-02-routing-redundancy/06-etherchannel-hsrp/) | Tested five failure scenarios. When Sales lost internet access but IT stayed online, I traced the outage to an active gateway that had lost its upstream route. |
| [OSPF routing](tier-02-routing-redundancy/04-ospf-multirouter/) | Verified two equal-cost paths across a four-router ring, then tested how routing changed when a link failed and recovered. |
| [Inter-VLAN routing](tier-01-foundation/03-intervlan-routing/) | Traced a connectivity problem to a mismatch between VLAN membership and IP subnet assignment. |

## Campus network design

![Project 06 campus topology with one edge router, two distribution switches and two access switches](tier-02-routing-redundancy/06-etherchannel-hsrp/06-etherchannel-hsrp.png)

**Why did Sales lose connectivity while IT stayed online?** When DSW1 lost its uplink, it continued serving as the active gateway for Sales. IT used DSW2 and remained connected. During the simulated outage, 30 of 48 pings from a Sales PC failed (62.5%). I added HSRP interface tracking and a backup OSPF path, then verified recovery.

[Incident report](tier-02-routing-redundancy/06-etherchannel-hsrp/incident-report-uplink-blackhole.md) · [Change and rollback plan](tier-02-routing-redundancy/06-etherchannel-hsrp/change-request-hsrp-tracking.md) · [Test results and simulator limitations](tier-02-routing-redundancy/06-etherchannel-hsrp/)

## Demonstrated skills

- **Routing:** IPv4 subnetting, inter-subnet routing, router-on-a-stick, OSPF, Layer 3 switching
- **Switching:** VLANs, 802.1Q trunking, Spanning Tree / Rapid PVST+ (root bridge election, PortFast, BPDU Guard), LACP EtherChannel
- **Redundancy:** HSRP (priority, preempt, interface tracking), failover testing
- **Troubleshooting:** `show` command verification, `tracert`, MAC address table analysis, root-cause analysis, incident reports and change requests
- **Tools:** Cisco Packet Tracer, Git/GitHub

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

**Design complete · Core implementation in progress**

I'm building a simulated enterprise network in Cisco Modeling Labs. Project 07 covers the high-level and detailed designs, IP plan, VLANs, HSRP, OSPF and internet access through NAT. I'll use the same environment for change requests, incident response and automation.

<details>
<summary>Planned work · Projects 08–17</summary>

**Build it**
| # | Project | Topics Covered | Status |
|---|---|---|---|
| 08 | Security Hardening | Extended ACLs, SSH-only access, local AAA, port security, DHCP snooping (via change requests) | ⏳ Upcoming |
| 09 | Network Services | DHCP, DNS, NTP, Syslog, SNMP (via change requests) | ⏳ Upcoming |

**Operate it**
| # | Project | Topics Covered | Status |
|---|---|---|---|
| 10 | NOC Troubleshooting Casebook | 10 incidents with tickets, structured troubleshooting, root cause and prevention | ⏳ Upcoming |
| 11 | `noc-monitoring-stack` | Zabbix/LibreNMS, Grafana dashboards, SNMP, syslog, alerting | ⏳ Upcoming |

**Automate it**
| # | Project | Topics Covered | Status |
|---|---|---|---|
| 12 | `netops-toolkit` | Python (Netmiko), config backups to Git, compliance checks, Ansible deployments | ⏳ Upcoming |

### 🚀 Expansion
| # | Project | Topics Covered | Status |
|---|---|---|---|
| 13 | Dual-ISP BGP Edge | eBGP, internet failover, default-route origination | ⏳ Upcoming |
| 14 | Firewall + Site-to-Site VPN | ASAv policy, NAT, IPsec | ⏳ Upcoming |
| 15 | `network-ci-pipeline` | GitHub Actions, Batfish pre-change validation | ⏳ Upcoming |
| 16 | AWS VPC with Terraform | VPC design, routing, security groups, infrastructure as code | ⏳ Upcoming |
| 17 | AI-Assisted Incident Triage | Draft tickets from show output and syslog, with redaction and human review | ⏳ Upcoming |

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
