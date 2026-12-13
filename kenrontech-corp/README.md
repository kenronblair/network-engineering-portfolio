# Network Engineering Portfolio
### Kenron Blair | Queens, NY | [LinkedIn](https://linkedin.com/in/kenron-blair-b919591b3) | [GitHub](https://github.com/kenronblair)

B.S. Computer Science & Cybersecurity, Hofstra University  
**Cisco CCNA** | CompTIA Security+ | CompTIA Network+  
Seeking NOC, network support, and junior network engineering roles

---

## About This Portfolio
Hands-on network engineering projects documenting my progression from foundational LAN design to operating, securing and automating an enterprise network. Every completed project includes a topology diagram, the lab file, full device configurations, verification results, and the real troubleshooting I worked through. Projects are written the way the work is done on the job: scenarios, design decisions, break/fix testing, incident reports and change plans.

**Featured:** [EtherChannel + HSRP](tier-02-routing-redundancy/06-etherchannel-hsrp/) (5 failover tests, an outage root-caused and fixed with HSRP tracking) · [Inter-VLAN Routing](tier-01-foundation/03-intervlan-routing/) (root-cause analysis of a VLAN/subnet mismatch) · [STP & Redundant Switching](tier-02-routing-redundancy/05-stp-redundant-switching/) (root bridge control, failover and BPDU Guard)

---

## Projects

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

### 🏢 KenronTech Corp — One Enterprise Network, Built, Operated and Automated
> From Project 07 on, every project works on the same network: KenronTech Corp, a fictional company running on real Cisco IOS in Cisco Modeling Labs. It's designed and documented like production, changed through change requests, broken and fixed through incident tickets, monitored, and automated.

**Build it**
| # | Project | Topics Covered | Status |
|---|---|---|---|
| 07 | [Core Network Build](kenrontech-corp/) | HLD/LLD design docs, IP plan, VLANs, HSRP, OSPF, NAT to the internet | 🔨 In progress (design complete) |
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

---

## Skills

**Demonstrated in completed projects**
- **Routing:** IPv4 subnetting, inter-subnet routing, router-on-a-stick, OSPF, Layer 3 switching
- **Switching:** VLANs, 802.1Q trunking, Spanning Tree / Rapid PVST+ (root bridge election, PortFast, BPDU Guard), LACP EtherChannel
- **Redundancy:** HSRP (priority, preempt, interface tracking), failover testing
- **Troubleshooting:** `show` command verification, `tracert`, MAC address table analysis, root-cause analysis, incident reports and change requests
- **Tools:** Cisco Packet Tracer, Git/GitHub

**Covered by my CCNA, with projects in progress**
- ACLs, NAT, DHCP, device hardening (SSH, port security), NTP, Syslog, SNMP, IPv6, wireless (WLC)

**Currently learning**
- Python network automation (Netmiko), Ansible, Cisco Modeling Labs

---

## Documentation Standards
Templates used across this portfolio live in [`docs/templates/`](docs/templates/): project README, incident report, change request with rollback, and runbook.

---

## Certifications
| Certification | Issuer | Status |
|---|---|---|
| Cisco Certified Network Associate (CCNA) | Cisco | ✅ Certified (Dec 2026) |
| CompTIA Security+ | CompTIA | ✅ Certified |
| CompTIA Network+ | CompTIA | ✅ Certified |

---

## Connect
- 📧 kblair1111@gmail.com
- 💼 [LinkedIn](https://linkedin.com/in/kenron-blair-b919591b3)
- 🐙 [GitHub](https://github.com/kenronblair)
