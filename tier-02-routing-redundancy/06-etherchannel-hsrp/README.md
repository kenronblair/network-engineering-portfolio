# 06 — EtherChannel + HSRP Gateway Redundancy

> **At a glance:** A two-tier campus network (distribution + access) in Packet Tracer, built so that one failed cable, one failed uplink or one failed gateway doesn't take users offline.
> **Tech:** LACP EtherChannel · HSRPv2 · Rapid PVST+ · OSPF · 802.1Q trunking · Layer 3 switching
> **Results:** I tested five failure scenarios. During the upstream outage, 30 of 48 pings from the Sales PC failed (62.5%). I restored connectivity with HSRP interface tracking and a backup OSPF path. Test 3 produced conflicting simulator results, detailed below.
>
> [Incident report](incident-report-uplink-blackhole.md) · [Change and rollback plan](change-request-hsrp-tracking.md)

## Scenario
A single uplink failure took the Sales department offline for 40 minutes. The office core needed to be redesigned so that losing one cable, one uplink or one gateway switch doesn't stop users from reaching the internet.

## Topology
![Topology](06-etherchannel-hsrp.png)

| Device | Model | Role |
|---|---|---|
| R1 | 2911 | Edge router. Loopback1 (203.0.113.1) simulates the internet |
| DSW1 | 3560-24PS | Distribution / gateway. STP root + HSRP Active for VLAN 10 and 99 |
| DSW2 | 3560-24PS | Distribution / gateway. STP root + HSRP Active for VLAN 20 |
| ASW1 | 2960-24TT | Access switch for PC1 (Sales) and PC2 (IT) |
| ASW2 | 2960-24TT | Access switch for PC3 (Sales) and PC4 (IT) |

### Cabling
Every access switch has a two-cable LACP bundle to **both** distribution switches, and the distribution switches are bundled to each other.

| Link | DSW side | Access / peer side | Type |
|---|---|---|---|
| DSW1 ↔ DSW2 | Po1 (Fa0/23–24) | Po1 (Fa0/23–24) | LACP trunk |
| DSW1 ↔ ASW1 | Po11 (Fa0/1–2) | Po1 (Fa0/21–22) | LACP trunk |
| DSW2 ↔ ASW1 | Po12 (Fa0/1–2) | Po2 (Fa0/23–24) | LACP trunk |
| DSW1 ↔ ASW2 | Po21 (Fa0/3–4) | Po1 (Fa0/21–22) | LACP trunk |
| DSW2 ↔ ASW2 | Po22 (Fa0/3–4) | Po2 (Fa0/23–24) | LACP trunk |
| DSW1 ↔ R1 | Gi0/1 | G0/0 | Routed /30 |
| DSW2 ↔ R1 | Gi0/1 | G0/1 | Routed /30 |

Port-channel numbers are local to each switch, so the two ends don't have to match. The access switches use Po1/Po2 because the 2960 in Packet Tracer only supports channel groups 1–6.

## Addressing
Every VLAN uses .1 as the HSRP virtual gateway, .2 for DSW1 and .3 for DSW2.

| Network | Subnet | Virtual gateway | DSW1 | DSW2 | Hosts |
|---|---|---|---|---|---|
| VLAN 10 SALES | 10.10.10.0/24 | 10.10.10.1 | .2 (Active) | .3 | PC1 .11, PC3 .12 |
| VLAN 20 IT | 10.10.20.0/24 | 10.10.20.1 | .2 | .3 (Active) | PC2 .11, PC4 .12 |
| VLAN 99 MGMT | 10.10.99.0/24 | 10.10.99.1 | .2 (Active) | .3 | ASW1 .11, ASW2 .12 |
| DSW1 – R1 | 10.0.1.0/30 | — | .2 | — | R1 .1 |
| DSW2 – R1 | 10.0.2.0/30 | — | — | .2 | R1 .1 |
| Internet (R1 Lo1) | 203.0.113.0/24 | — | — | — | 203.0.113.1 |

OSPF area 0 · Router IDs: R1 1.1.1.1, DSW1 2.2.2.2, DSW2 3.3.3.3

## Design Decisions
- **LACP instead of static EtherChannel.** LACP checks both ends before bundling, so a miscabled or misconfigured port gets left out instead of creating a loop.
- **HSRP Active matches the STP root for each VLAN.** If they didn't match, traffic would cross the DSW1–DSW2 link to reach its gateway. Lining them up gives every VLAN the shortest path, and splitting VLANs between the two switches spreads the load.
- **Preempt on every HSRP group.** When the preferred gateway comes back, it takes its role back, so the network returns to the documented design on its own.
- **Rapid PVST+.** Failover in seconds instead of the 30–50 seconds of classic STP.
- **VTP transparent.** VLANs are created on each switch, so a stray switch can't wipe out the VLAN database.
- **Pruned trunks.** Only VLANs 10, 20 and 99 are allowed.
- **Edge security.** PC ports use PortFast + BPDU Guard, and every unused port is shut down.

## Key Configuration
Full configs are in the `*_running-config.txt` files in this folder.

**EtherChannel (DSW1 to ASW1)**
```
interface range fa0/1 - 2
 switchport trunk encapsulation dot1q
 switchport mode trunk
 switchport trunk allowed vlan 10,20,99
 channel-group 11 mode active
```

**HSRP with uplink tracking (DSW1, VLAN 10)**
```
interface vlan 10
 ip address 10.10.10.2 255.255.255.0
 standby version 2
 standby 10 ip 10.10.10.1
 standby 10 priority 110
 standby 10 preempt
 standby 10 track GigabitEthernet0/1 20
```

**OSPF (DSW1)**
```
router ospf 1
 router-id 2.2.2.2
 network 10.0.1.0 0.0.0.3 area 0
 network 10.10.0.0 0.0.255.255 area 0
 passive-interface vlan 10
 passive-interface vlan 20
```
VLAN 99 is left non-passive on purpose, so the two DSWs form an OSPF neighborship over it as a backup path (see the Break/Fix section).

## Verification
**HSRP roles are split between the two gateways (DSW1):**
```
DSW1#show standby brief
Interface   Grp  Pri P State    Active          Standby         Virtual IP
Vl10        10   110 P Active   local           10.10.10.3      10.10.10.1
Vl20        20   100 P Standby  10.10.20.3      local           10.10.20.1
Vl99        99   110 P Active   local           10.10.99.3      10.10.99.1
```

**Load sharing: IT traffic leaves through DSW2 (PC2):**
```
C:\>tracert 203.0.113.1
  1   0 ms   0 ms   0 ms   10.10.20.3
  2   0 ms   0 ms   0 ms   203.0.113.1
```

| Check | Expected | Result |
|---|---|---|
| `show etherchannel summary` on all switches | Every Po (SU), every member (P) | ✅ |
| `show spanning-tree vlan 10` on DSW1 | This bridge is the root | ✅ |
| `show standby brief` on both DSWs | DSW1 Active for 10/99, DSW2 Active for 20 | ✅ |
| `show ip ospf neighbor` on R1 | DSW1 and DSW2 in FULL | ✅ |
| PC1 and PC2 ping 203.0.113.1 | Replies | ✅ |
| PC2 tracert first hop | 10.10.20.3 (DSW2) | ✅ |

## Failover Testing
Every test was run with a continuous ping (`ping -t 203.0.113.1`) from PC1.

| Test | Failure | Pings lost | Recovered by | Result |
|---|---|---|---|---|
| 1 | One EtherChannel member cable deleted (DSW1–ASW1) | 0 of 108 | LACP | ✅ Bundle stayed up on the remaining link, no STP change |
| 2 | Whole uplink shut (DSW1 Po11) | 1 of 37 | Rapid PVST+ | ✅ ASW1's root port moved to Po2 (via DSW2), root cost 12 → 24 |
| 3 | Gateway SVI shut (DSW1 VLAN 10) | 1 of 45 | HSRP | Inconclusive in Packet Tracer. DSW2 reported Active, but DSW1 also reported Active and PC1’s trace still used DSW1. |
| 4 | DSW1 uplink to R1 shut | 30 of 48 before the fix | HSRP tracking + OSPF | ❌ → ✅ Sales outage, root-caused and fixed (below) |
| 5 | Both ends of an LACP bundle set to passive | — | Config fix | ✅ Bundle never formed; diagnosed and fixed |

**Test 2 output (ASW1 during the uplink failure):** the root is still DSW1 (priority 24586), but the root port moved to Po2 through DSW2, at a cost of 24 instead of 12. That's the longer path the design accepts during a failure.
```
ASW1#show spanning-tree vlan 10
  Root ID    Priority    24586
             Cost        24
             Port        29(Port-channel2)
Interface    Role Sts Cost   Prio.Nbr Type
Po2          Root FWD 12     128.29   P2p
Fa0/1        Desg FWD 19     128.1    P2p
```

Packet Tracer's timing isn't realistic. On real Cisco gear, an EtherChannel member failure takes under a second, Rapid PVST+ takes 1–2 seconds, and HSRP takes about 10 seconds with default timers.

## Break/Fix Scenario: Uplink Black Hole (Test 4)
**What I broke:** I shut down DSW1's uplink to R1 (Gi0/1).

**Symptoms:** PC1 (Sales) got `Destination host unreachable` from 10.10.10.2, but PC2 (IT) still reached the internet. That's a partial outage, which is the hardest kind to spot.

**How I found it:**
1. PC1 `tracert`: stopped at 10.10.10.2 (DSW1)
2. DSW1 `show ip route`: no route to 203.0.113.0
3. DSW1 `show ip ospf neighbor`: empty, since the only OSPF neighbor was R1 through the failed link
4. DSW1 `show standby brief`: DSW1 was **still Active** for VLAN 10 at priority 110

**Root cause:** HSRP only looks at hello messages between the two gateways and their priority. The DSWs were still exchanging hellos over the trunks, so DSW1 looked healthy and kept the gateway role, even though it had no way to the internet.

**Fix:**
- **HSRP interface tracking** on DSW1: `standby 10 track GigabitEthernet0/1 20` (and the same on group 99). When the uplink goes down, priority drops from 110 to 90, below DSW2's 100, and DSW2 takes over through preempt.
- **Backup routing path**: removed `passive-interface vlan 99` on both DSWs, so they become OSPF neighbors and DSW1 can still route through DSW2.

**Lesson:** HSRP knows whether its peer is alive, not whether that peer can actually forward traffic. Without tracking, the redundancy looked fine on paper but failed in practice.

Full write-ups: [Incident report](incident-report-uplink-blackhole.md) · [Change request](change-request-hsrp-tracking.md)

## Troubleshooting During the Build
**HSRP defaulting to group 0.** DSW2's `show standby brief` came back empty. In `show run`, the standby lines showed up as `standby 0 preempt` with no virtual IP. When you leave out the group number, IOS uses group 0, and a group without a virtual IP never starts. I rebuilt groups 10, 20 and 99 with the group number on every line.

**Correct-looking output, wrong config.** DSW1 showed Active for VLANs 10 and 99, but its priority and preempt were sitting on group 0. It was only Active because it came up first. On a tie, the higher IP (DSW2) wins, and without preempt DSW1 would never take the role back after a reload. Lesson: verify the running config, not just the status summary.

**Platform limit on channel-group numbers.** After configuring the access switches, `show etherchannel summary` showed zero channel groups. The 2960 only accepts channel groups 1–6, while the 3560s had accepted 11, 12, 21 and 22. Port-channel numbers are only locally significant, so I used Po1 and Po2 on the access switches and kept the DSW numbering.

**Packet Tracer limitation in Test 3.** After shutting DSW1's VLAN 10 interface, DSW2 correctly went Active for group 10, but DSW1's HSRP table still showed Active and PC1's tracert still went through DSW1. On real Cisco IOS, a shut SVI moves the group to Init. Lesson: check both peers, and know where your lab tool behaves differently from production.

## What I'd Do in Production
- HSRP MD5 authentication and faster timers (`standby 10 timers 1 3`)
- Object tracking of the upstream route (IP SLA), not just the interface
- An unused native VLAN on trunks, and root guard on the DSW downlinks
- SSH-only management, with syslog/SNMP sending HSRP and EtherChannel alerts to monitoring

## Files in This Directory
| File | Description |
|---|---|
| README.md | This documentation |
| 06-etherchannel-hsrp.pkt | Packet Tracer lab file |
| 06-etherchannel-hsrp.png | Topology diagram |
| R1_running-config.txt | Edge router configuration |
| DSW1_running-config.txt | Distribution switch 1 configuration |
| DSW2_running-config.txt | Distribution switch 2 configuration |
| ASW1_running-config.txt | Access switch 1 configuration |
| ASW2_running-config.txt | Access switch 2 configuration |
| incident-report-uplink-blackhole.md | Incident report for the Test 4 outage |
| change-request-hsrp-tracking.md | Change request for the HSRP tracking fix |

## Tools Used
- Cisco Packet Tracer 8.x
- GitHub for version control and documentation

## Previous Project
[Project 05 — STP & Redundant Switching Lab](../05-stp-redundant-switching/)

## Next Project
[Project 07: KenronTech Corp Core Network Build](../../kenrontech-corp/07-core-network-build/)
