# 07 — KenronTech Corp Core Network Build

> **At a glance:** The core network for KenronTech Corp, built on Cisco IOS images in Cisco Modeling Labs (CML-Free 2.11). Two Layer 3 core switches share every user gateway. Losing one cable, uplink bundle, core uplink or core switch doesn't cut users off from the internet.
> **Tech:** LACP EtherChannel · HSRPv2 with object tracking · Rapid PVST+ · OSPF area 0 · DHCP client and PAT on the edge · 802.1Q trunking · Alpine Linux hosts
> **Results:** Phases A to G passed between Dec 13 and Dec 17, 2026. All 20 reachability tests from five hosts in five VLANs got 4/4 replies. Gateway, uplink and whole-core failures cost 0 to 11 lost pings at about one ping per second. The worst result was 82 lost pings when one LACP member failed silently, explained below. A Dec 28 retest lost 80 of 150 with normal LACP and 2 of 150 with fast LACP.
>
> [Build notes](build-notes.md) · [Failover tests](failover-tests.md) · [LACP rate test](lacp-rate-test.md) · [HSRP timer test](hsrp-timer-test.md)

## Scenario
KenronTech Corp is a fictional 130-person IT services company with one office in Queens, NY. Project 07 builds its campus core from the design docs: five VLANs for users and servers, a management VLAN, redundant gateways, OSPF and internet access through one edge router.

## Topology
![KenronTech Corp high-level design](../design/hld-diagram.png)

The lab as built in CML:

![Project 07 topology in CML](topology.png)

| Device | Hostname | CML image | Role |
|---|---|---|---|
| EDGE-01 | KT-HQ-EDGE-01 | IOL | Edge router. DHCP client toward the internet, PAT, OSPF ASBR |
| CSW-01 | KT-HQ-CSW-01 | IOSvL2 | Layer 3 core. STP root and HSRP Active for VLANs 10, 20 and 99 |
| CSW-02 | KT-HQ-CSW-02 | IOSvL2 | Layer 3 core. STP root and HSRP Active for VLANs 30, 40 and 70 |
| ASW-01 | KT-HQ-ASW-01 | IOL-L2 | Access switch for Sales and Engineering |
| ASW-02 | KT-HQ-ASW-02 | IOL-L2 | Access switch for HR & Finance, Servers and Guest |
| Hosts | SALES-PC-01, ENG-PC-01, HR-PC-01, SRV-01, GUEST-PC-01 | Alpine | One host per user VLAN |
| Internet | External Connector | N/A | DHCP uplink for EDGE-01 `E0/2` |

The five network devices use all five network node slots in CML-Free, and the five hosts use all five auxiliary slots.

The links are cabled this way:
- EDGE-01 has a routed /30 to each core: `E0/0` to CSW-01 `Gi0/0` and `E0/1` to CSW-02 `Gi0/0`. `E0/2` goes to the internet.
- `Po1` joins the two cores over `Gi0/1` and `Gi0/2`. On each core, `Po2` goes to ASW-01 and `Po3` goes to ASW-02.
- Each access switch has `Po1` to CSW-01 and `Po2` to CSW-02.
- All bundles are LACP active trunks with native VLAN 999, DTP off and pruned VLAN lists.

The requirements are in the [KenronTech Corp README](../README.md). The full design is in [`../design/`](../design/): [IP plan](../design/ip-plan.md), [VLAN table](../design/vlan-table.md), [port map and cable schedule](../design/port-map.md) and [naming standard](../design/naming-standard.md).

## Addressing
The site uses 10.10.0.0/16. All user and management subnets fit in 10.10.0.0/23. In every VLAN, the first three usable addresses are the VIP, CSW-01 and CSW-02. Hosts start at the 10th address.

| VLAN | Name | Subnet | VIP | Active core |
|---|---|---|---|---|
| 10 | SALES | 10.10.0.128/25 | 10.10.0.129 | CSW-01 |
| 20 | ENGINEERING | 10.10.1.0/26 | 10.10.1.1 | CSW-01 |
| 30 | HR-FINANCE | 10.10.1.64/27 | 10.10.1.65 | CSW-02 |
| 40 | SERVERS | 10.10.1.96/27 | 10.10.1.97 | CSW-02 |
| 70 | GUEST | 10.10.0.0/25 | 10.10.0.1 | CSW-02 |
| 99 | MGMT | 10.10.1.128/27 | 10.10.1.129 | CSW-01 |

VLAN 998 (PARKING) holds unused access ports, and VLAN 999 (NATIVE) is the native VLAN on every trunk. The access switches are managed on VLAN 99: ASW-01 is 10.10.1.132 and ASW-02 is 10.10.1.133.

| Link or loopback | Address |
|---|---|
| EDGE-01 `E0/0` to CSW-01 `Gi0/0` | 10.10.255.0/30 (.1 and .2) |
| EDGE-01 `E0/1` to CSW-02 `Gi0/0` | 10.10.255.4/30 (.5 and .6) |
| EDGE-01 `E0/2` | DHCP from the External Connector (192.168.255.4/24 in this lab) |
| `Loopback0` | EDGE-01 10.10.254.1, CSW-01 10.10.254.11, CSW-02 10.10.254.12. ASW-01 has 10.10.254.21 and ASW-02 has 10.10.254.22, but they don't route |

| Host | Switch port | VLAN | Address | Gateway |
|---|---|---|---|---|
| SALES-PC-01 | ASW-01 `E1/0` | 10 | 10.10.0.138/25 | 10.10.0.129 |
| ENG-PC-01 | ASW-01 `E1/1` | 20 | 10.10.1.10/26 | 10.10.1.1 |
| HR-PC-01 | ASW-02 `E1/0` | 30 | 10.10.1.74/27 | 10.10.1.65 |
| SRV-01 | ASW-02 `E1/1` | 40 | 10.10.1.106/27 | 10.10.1.97 |
| GUEST-PC-01 | ASW-02 `E1/2` | 70 | 10.10.0.10/25 | 10.10.0.1 |

All hosts use static addresses and DNS server 8.8.8.8. DHCP comes in Project 09.

## Design decisions
1. **Gateway split.** Both cores carry traffic, and a single core failure only affects half the VLANs. For each VLAN, the STP root and the HSRP Active router are the same core. STP blocks the access switch uplink to the non-root core. The gateway sits at the end of the forwarding uplink instead of across the core-to-core link.
2. **Default route from the edge.** EDGE-01 learns its default by DHCP on `E0/2` and advertises it into OSPF with `default-information originate`. I left out `always`. EDGE-01 stops advertising the default when the ISP link goes down, so the cores never send traffic toward a dead path.
3. **Uplink failover.** Each core tracks its own `Gi0/0` uplink. If CSW-01 loses `Gi0/0`, its priority drops from 110 to 90 and CSW-02 (100, preempt) takes Active for VLANs 10, 20 and 99. The cores also form an OSPF adjacency over the VLAN 99 SVIs across `Po1`, so CSW-01 can still reach EDGE-01 through CSW-02.
4. **Passive interfaces.** OSPF uses `passive-interface default` and sends hellos only on each routed uplink and the VLAN 99 SVI. A device in a user VLAN can't form an OSPF neighbor and inject false routes, such as a fake default.
5. **Guest isolation.** Guest gets internet only. The design is an inbound extended ACL on the VLAN 70 SVI of both cores that permits DHCP, denies 10.10.0.0/16 and permits everything else. The ACL is deferred to Project 08, so in Project 07 GUEST-PC-01 can still reach SRV-01.

The accepted risk is one edge router and one ISP link. The CML-Free five-node limit leaves no room for a second edge router.

## Build summary
I built the lab in phases and verified each one before moving on. The dated details are in [build-notes.md](build-notes.md).

**Phase A, lab prep (Dec 13).** The A2 feature test showed IOL-L2 has no object tracking, so I moved both cores to IOSvL2. On IOSvL2, track 1 went down with `Gi0/0` unplugged, CSW-01 dropped from 110 to 90 and CSW-02 took Active by preempt. I cabled C01 to C13 and applied the base config on all five devices. `show cdp neighbors` matched the cable schedule from both ends.

**Phase B, Layer 2 (Dec 13).** All five bundles came up (SU) with both members (P). Every trunk carried only its scheduled VLANs with native VLAN 999, and the STP roots matched the design. On ASW-01, VLAN 10 used `Po1` as the root port with `Po2` as the blocked alternate. On ASW-02, `Po1` forwarded VLAN 99 and `Po2` forwarded 30, 40 and 70, so both uplinks carried traffic. A review caught two config mistakes (see Findings).

**Phase C, Layer 3 core (Dec 16 to 17).** On Dec 17 all five devices came up with blank configs. I rebuilt Phases A and B and rechecked them before starting C. Both routed uplinks and every `Loopback0` came up. HSRPv2 ran with preempt on all six groups. CSW-01 was Active at 110 for 10, 20 and 99, and CSW-02 for 30, 40 and 70. Track 1 was Up on both cores. OSPF went FULL from EDGE-01 to both cores and between the cores on `Vlan99`. The access switch management VLAN needed a fix before EDGE-01 could reach it (see Findings).

**Phase D, edge and internet (Dec 17).** `E0/2` took 192.168.255.4/24 by DHCP and installed the default at AD 254. PAT translated 10.10.0.0/16 to the `E0/2` address. `default-information originate` made EDGE-01 an ASBR, and both cores installed `O*E2` via their own `Gi0/0`. Shutting `E0/2` removed the default from both cores, and `no shutdown` brought it back.

**Phase E, hosts (Dec 17).** I added the five Alpine hosts on cables C14 to C18. Host ports are access ports with PortFast, BPDU Guard and `TO-<host>-eth0` descriptions. Spare ports stay shut in VLAN 998. Every host reached its VIP, a host in another VLAN, EDGE-01's loopback, 8.8.8.8 and google.com.

**Phase F, failover testing (Dec 17).** I ran seven tests. The results are in [Failover testing](#failover-testing) below.

## Key configuration
These blocks come from the running configs I exported from CML on Dec 17. The full configs for all five devices are in [`configs/`](configs/). I exported those again on Dec 28, so they also have `lacp rate fast` on the access switch uplinks and HSRP `timers 1 3` on both cores.

On CSW-01, priority 110 and the track decrement go only on the groups this core is Active for. On its standby groups (30, 40, 70), CSW-01 keeps the default priority of 100.
```
track 1 interface GigabitEthernet0/0 line-protocol
!
interface Vlan10
 ip address 10.10.0.130 255.255.255.128
 standby version 2
 standby 10 ip 10.10.0.129
 standby 10 priority 110
 standby 10 preempt
 standby 10 track 1 decrement 20
!
interface Vlan30
 ip address 10.10.1.66 255.255.255.224
 standby version 2
 standby 30 ip 10.10.1.65
 standby 30 preempt
```

On CSW-01, one `network` statement covers the site block. The router ID is set to the `Loopback0` address, and hellos go out only on the uplink and `Vlan99`.
```
router ospf 1
 router-id 10.10.254.11
 passive-interface default
 no passive-interface GigabitEthernet0/0
 no passive-interface Vlan99
 network 10.10.0.0 0.0.255.255 area 0
```

On EDGE-01, the outside interface uses DHCP, PAT covers the site block, and the default goes into OSPF without `always`. `E0/0` and `E0/1` both have `ip nat inside`.
```
interface Ethernet0/2
 description TO-INTERNET
 ip address dhcp
 ip nat outside
 no cdp enable
!
router ospf 1
 router-id 10.10.254.1
 passive-interface default
 no passive-interface Ethernet0/0
 no passive-interface Ethernet0/1
 network 10.10.0.0 0.0.255.255 area 0
 default-information originate
!
ip nat inside source list NAT-INSIDE interface Ethernet0/2 overload
!
ip access-list standard NAT-INSIDE
 10 permit 10.10.0.0 0.0.255.255
```

## Verification

### Layer 2 and Layer 3 core (Phases B and C)

| Check | What I saw | Result |
|---|---|---|
| `show etherchannel summary` | All five bundles (SU), every member (P) | ✅ |
| `show interfaces trunk` | Only scheduled VLANs on each trunk, native 999 | ✅ |
| `show spanning-tree vlan 10` on ASW-01 | `Po1` Root FWD, `Po2` Altn BLK | ✅ |
| `show standby brief` on both cores | CSW-01 Active 110 P for 10, 20, 99. CSW-02 Active 110 P for 30, 40, 70 | ✅ |
| `show track 1` on both cores | Up | ✅ |
| `show ip ospf neighbor` | EDGE-01 FULL with both cores. Cores FULL with each other on `Vlan99` | ✅ |
| `show ip route ospf` on EDGE-01 | All six user subnets with two equal-cost next hops ([110/11]), plus both core loopbacks | ✅ |
| `show ip ospf interface brief` on CSW-01 | Neighbors only on `Gi0/0` and `Vl99` | ✅ |
| EDGE-01 ping 10.10.1.132 and 10.10.1.133 | 4/5 each after the C4 fix. The first drop is ARP | ✅ |
| ASW-01 and ASW-02 ping 10.10.254.1 | 5/5 | ✅ |

### Edge and internet (Phase D)

| Check | What I saw | Result |
|---|---|---|
| `show dhcp lease` on EDGE-01 | Bound, 192.168.255.4/24, gateway 192.168.255.1 | ✅ |
| `show ip route 0.0.0.0` on EDGE-01 | DHCP default at AD 254 | ✅ |
| OSPF database on EDGE-01 | Type 5 0.0.0.0/0 from 10.10.254.1, E2 metric 1 | ✅ |
| `show ip route 0.0.0.0` on the cores | `O*E2` via own `Gi0/0`, forward metric 1 | ✅ |
| CSW-01 `ping 8.8.8.8 source vlan 10` | 5/5 | ✅ |
| `show ip nat translations` on EDGE-01 | 10.10.0.130 translated to 192.168.255.4 | ✅ |
| Shut EDGE-01 `E0/2`, then `show ip route 0.0.0.0` on the cores | `% Network not in table` on both. Default back after `no shutdown` | ✅ |

### Hosts (Phase E)
Each host pinged its own VIP 4/4 first. `ip neigh` on the hosts showed the HSRPv2 virtual MACs `0000.0c9f.f00a`, `f014`, `f01e`, `f028` and `f046`. Each MAC ends in the group number in hex. Then every host ran the reachability matrix with `ping -c 4`, and all 20 tests got 4/4 replies.

| From | Host in another VLAN | 10.10.254.1 | 8.8.8.8 | google.com |
|---|---|---|---|---|
| SALES-PC-01 | ✅ HR-PC-01 | ✅ | ✅ | ✅ |
| ENG-PC-01 | ✅ | ✅ | ✅ | ✅ |
| HR-PC-01 | ✅ | ✅ | ✅ | ✅ |
| SRV-01 | ✅ | ✅ | ✅ | ✅ |
| GUEST-PC-01 | ✅ SRV-01 (known gap, Project 08) | ✅ | ✅ | ✅ |

Internal round trips were about 2 to 5 ms and internet round trips about 13 to 20 ms.

Traceroute shows the gateway split. SALES-PC-01's first hop was 10.10.0.130 (CSW-01), then 10.10.255.1. HR-PC-01's first hop was 10.10.1.67 (CSW-02), then 10.10.255.5. Each first hop is the real SVI address of that VLAN's HSRP Active core. A router sends time exceeded from its own interface address, so traceroute never shows the VIP.

I exported the lab from CML as [kenrontech-core.yaml](kenrontech-core.yaml). I imported the Dec 17 version into a fresh CML lab, and it worked. The current file is from Dec 28, after the LACP rate and HSRP timer changes. I haven't tested an import of that version yet.

## Failover testing
During every test, SALES-PC-01 ran a continuous ping to 8.8.8.8 at about one ping per second, so lost pings roughly equal seconds of outage. I restored the baseline before each next test and ran them in the order T1, T2, T3, T4, T5, T7, T6.

"Matched?" compares each result with the expected result in my Phase F test plan. The tracker's shorter expected result is in the [failover tests summary](failover-tests.md#results-summary).

| Test | Failure | Pings lost | Matched? | What happened |
|---|---|---|---|---|
| T1 | Shut CSW-01 `Gi1/0`, one member of the bundle to ASW-01 | 82 of 173 | ❌ No | The dead member stayed in the bundle for about 90 s, then the root port moved to `Po2` |
| T2 | Shut ASW-01 `Po1`, the whole uplink to CSW-01 | 0 of 33 | ✅ Yes | `Po2` became Root FWD, HSRP stayed on CSW-01 |
| T3 | Shut CSW-01 `interface Vlan10` | 0 of 20 | ✅ Yes | CSW-01 resigned, CSW-02 took VLAN 10 at once, CSW-01 preempted back on restore |
| T4 | Shut CSW-01 `Gi0/0`, its uplink to EDGE-01 | 3 of 152, 0 of 124 on restore | Partly | CSW-02 took 10, 20 and 99, and the tracker's "a few lost" matched. The test plan's black hole of up to 40 s did not happen |
| T5 | Stopped the CSW-01 node | 11 of 227 | ✅ Yes | CSW-02 became STP root at once and HSRP Active for all six groups after the 10 s hold time |
| T7 | Started CSW-01 again | 0 of 255 | ✅ Yes | OSPF to EDGE-01 was FULL 11 s before CSW-01 preempted 10, 20 and 99 |
| T6 | Shut EDGE-01 `E0/2`, the ISP link | 36 of 44 during the outage, 16 of 329 on restore | ✅ Yes | Default withdrawn from both cores. Internet pings failed, internal pings still worked |

T3 ran while ASW-01 `Po1` was still down after the T2 restore, so traffic went from ASW-01 `Po2` straight to CSW-02. The HSRP result is valid, but the planned Layer 2 path through CSW-01 was not tested. In T6, all 8 replies came before the shut.

Per-test captures, expected results and what I'd change are in [failover-tests.md](failover-tests.md).

## Findings and troubleshooting

### IOL-L2 has no object tracking
In the Phase A2 feature test, IOL-L2 accepted a track object number in the HSRP command. It had no `track` command to create the object. Requirement 4 depends on uplink tracking, so I moved both cores to IOSvL2. The access switches stay on IOL-L2, which supports DHCP snooping and port security for Project 08.

### CML images ship with CDP off
CDP had to be on before I could check cabling with `show cdp neighbors`, so `cdp run` is in the base config. CDP stays off on EDGE-01 `E0/2`, the internet-facing port.

### IOL ports stay up/up
An unplugged IOL port stays up/up, where IOSvL2 shows down/down like real hardware. So every failover test uses `shutdown` instead of deleting a link. IOL ports also stay up when the far end shuts down, and that caused the T1 loss. ASW-01 never saw its `E0/0` go down, so LACP kept it in the bundle until the slow timeout (about 90 s). The flows hashed to that member lost 82 of 173 pings. After LACP suspended `E0/0`, `Po1` cost rose from 56 to 100. ASW-01's root port then moved to `Po2` (root cost 56 + 3 = 59). The tracker expected 0 lost and no STP change.

On Dec 28 I repeated the test with fast LACP on ASW-01 and lost 2 of 150 pings, against 80 of 150 with normal LACP. I then set `lacp rate fast` on every uplink of both access switches. The method, results and tradeoffs are in the [LACP rate test](lacp-rate-test.md).

### OSPF didn't wait for the dead timer in T4
EDGE-01 `E0/0` stayed up/up when CSW-01 shut `Gi0/0`. The test plan expected EDGE-01 to keep the path through 10.10.255.2 for up to 40 s. EDGE-01 dropped that path at once instead. CSW-01 flooded a new router LSA without the EDGE-01 link through CSW-02, and EDGE-01 ran SPF on it. The 3 lost pings came from the HSRP handover. CSW-02 preempts only after it hears a hello at priority 90, and hellos go out every 3 s.

### A silent core failure costs the HSRP hold time
A core that dies silently sends no resign, so in T5 CSW-02 waited out the 10 s hold time before it took Active. That matches the 11 lost pings. On my first T5 attempt the CSW-01 node wasn't actually stopped. Every dead timer kept refreshing and the ping lost nothing. The recorded result is the rerun with the node stopped.

### T2 restore checked too soon
Right after `no shutdown` on ASW-01 `Po1`, `show etherchannel summary` showed `Po1(SD)` with both members (D). A second check showed `Po1(SU)` with both members (P) and `Po1` back as Root FWD.

### Access switch management had no return path (C4)
Both access switches had `Vlan99` up and could ping the VIP, but EDGE-01 got 0/5 to 10.10.1.132 and 10.10.1.133. The request arrived, but the reply had no route back off the management subnet. IOS ignores `ip default-gateway` while IP routing is on. I turned off IP routing on both access switches with `no ip routing`, so `ip default-gateway 10.10.1.129` took effect, and EDGE-01 then pinged both.

### EDGE-01 rejected a mixed interface range
EDGE-01 rejected `interface range Ethernet0/3, Serial1/0 - 3`, so the `description` and `shutdown` lines after it ran in global config. I configured `Ethernet0/3` and `range Serial1/0 - 3` separately.

### Two mistakes caught in the Phase B review
The review found two config mistakes:
- One allowed list was written as `10-40`, a range of 31 VLANs, instead of `10,20,30,40`.
- One IOL-L2 interface range was missing `switchport trunk encapsulation dot1q`.

### All five devices wiped (Dec 17)
All five devices came up with blank configs. I rebuilt Phases A and B from the base config and Layer 2 answer keys and verified them again before Phase C. Saving each finished phase with CML's Extract Configs would let a future wipe restore the build instead of leaving blank devices.

## What I'd do in production
These are the changes I'd make outside the lab:
- `lacp rate fast` on both ends of every bundle, so a dead member leaves in about 3 s instead of 90 s. The lab has it on the access switches only, because the IOSvL2 core image didn't accept the command.
- Faster HSRP timers or BFD, so a silent core failure costs less than the 10 s hold time. I tested timers 1 and 3 on Dec 28 and lost 3 of 150 pings, against 9 of 150 with the defaults. Both cores now use them. See the [HSRP timer test](hsrp-timer-test.md). BFD is not tested.
- Track the default route instead of the `Gi0/0` interface, so an upstream failure that leaves the interface up still moves the gateway.
- The Guest ACL from decision 5, so VLAN 70 can't reach internal hosts. This is Project 08.

## Files in this directory
| File | Description |
|---|---|
| README.md | This documentation |
| build-notes.md | Dated build notes for Phases A to E |
| failover-tests.md | Phase F failover tests, expected results and findings |
| lacp-rate-test.md | Dec 28 retest of T1 with normal and fast LACP |
| lacp-rate-test/ | Screenshots from the LACP rate test |
| hsrp-timer-test.md | Dec 28 retest of T5 with default and fast HSRP timers |
| hsrp-timer-test/ | Screenshots from the HSRP timer test |
| configs/ | Running configs for EDGE-01, CSW-01, CSW-02, ASW-01 and ASW-02, exported Dec 28, after the LACP rate and HSRP timer changes |
| kenrontech-core.yaml | CML lab export with all 11 nodes, links and configs |
| topology.png | Screenshot of the lab in CML |

## Previous project
[Project 06: EtherChannel + HSRP Gateway Redundancy](../../tier-02-routing-redundancy/06-etherchannel-hsrp/)

## Next project
Project 08: Security Hardening (coming next)
