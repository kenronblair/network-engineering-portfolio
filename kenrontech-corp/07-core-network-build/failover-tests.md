# Project 07 failover tests

This is the Phase F report for Project 07, the KenronTech Corp core network build. I ran seven failure tests in Cisco Modeling Labs on Dec 17, 2026. The lab has five network devices: KT-HQ-EDGE-01 (IOL), the IOSvL2 cores KT-HQ-CSW-01 and KT-HQ-CSW-02, and the IOL-L2 access switches KT-HQ-ASW-01 and KT-HQ-ASW-02. After this I use EDGE-01, CSW-01, CSW-02, ASW-01 and ASW-02. The hosts are Alpine Linux nodes. Phase F passed, and three of the tests turned up findings, listed at the end.

The cores run HSRPv2 with `track 1` on their own `Gi0/0` uplink (decrement 20), Rapid PVST+, and OSPF area 0. Each access switch has an LACP bundle to each core: `Po1` to CSW-01 and `Po2` to CSW-02.

The [README](README.md) covers the design and the full project. The [build notes](build-notes.md) cover Phases A to E.

## Method
I ran every test the same way:
- A continuous ping ran from SALES-PC-01 (VLAN 10, 10.10.0.138) to 8.8.8.8 through every break. It sends about one ping per second, so lost pings roughly equal seconds of outage.
- Before and after each break I captured `show standby brief`, `show spanning-tree vlan 10` and `show ip route 0.0.0.0`. I added `show etherchannel summary`, `show ip ospf neighbor` or `traceroute` where the test needed them.
- I restored the baseline and checked it before the next test.
- The run order was T1, T2, T3, T4, T5, T7, T6. T7 starts the CSW-01 node stopped in T5, so it follows T5. T6 takes the internet down, so it ran last.
- Each test has a short expected result in my project tracker. My Phase F test plan has a more detailed expected result for each test, written before the break. I wrote the T1 prediction myself.

## Baseline
I captured this state (F0) before T1, and checked every restore against it.

| Item | State |
|---|---|
| HSRP | CSW-01 Active at 110 for VLANs 10, 20 and 99. CSW-02 Active for 30, 40 and 70 |
| STP root | CSW-01 for 10, 20 and 99. CSW-02 for 30, 40 and 70. Each core's root port to the other is its `Po1`, cost 3 |
| ASW-01, VLAN 10 | `Po1` Root FWD cost 56, `Po2` Altn BLK, `Et1/0` (SALES-PC-01) Desg FWD Edge |
| Default route | Both cores O*E2 via their own `Gi0/0` |
| OSPF on EDGE-01 | Both cores FULL |

The 56 is the cost of a two-member bundle of 10 Mbps IOL ports. One IOL port on its own costs 100, which matters in T1.

## Results summary
"Matched?" compares each result with the expected result in my Phase F test plan. The tracker column shows the shorter expected result from my project tracker.

| Test | Failure | Expected (tracker) | Pings lost | Matched? |
|---|---|---|---|---|
| T1 | CSW-01 `Gi1/0` shut (one member of the bundle to ASW-01) | Bundle stays up, no STP change, 0 lost | 82 of 173 | ❌ No. LACP kept the dead member for about 90 s, then the root port moved |
| T2 | ASW-01 `Po1` shut | RSTP moves VLAN 10 to `Po2`, 0 to 2 lost | 0 of 33 | ✅ Yes |
| T3 | CSW-01 `Vlan10` shut | CSW-02 Active for VLAN 10, up to about 10 lost | 0 of 20 | ✅ Yes. Run while ASW-01 `Po1` was still down |
| T4 | CSW-01 `Gi0/0` shut | Track down, CSW-01 to 90, CSW-02 Active for 10, 20, 99, a few lost | 3 of 152, 0 of 124 on restore | Partly. The tracker's "a few lost" matched. The test plan's black hole of up to 40 s did not happen |
| T5 | CSW-01 node stopped | CSW-02 root and Active for every VLAN, a few lost | 11 of 227 | ✅ Yes. About the 10 s HSRP hold time |
| T7 | CSW-01 node started again | CSW-01 preempts back to Active for 10, 20, 99 | 0 of 255 | ✅ Yes |
| T6 | EDGE-01 `Ethernet0/2` shut (ISP link) | Default leaves both cores | 36 of 44 during the outage, 16 of 329 on restore | ✅ Yes |

## T1: one member of the CSW-01 to ASW-01 bundle

### Break
On CSW-01, cable C06:
```
interface GigabitEthernet1/0
 shutdown
```

### Expected
I predicted the bundle would stay up, the root port would change, and maybe 1 ping would drop. The tracker expected no STP change and 0 lost.

### What happened
Right away CSW-01 showed `Po2(SU)` with `Gi1/0(D)` and `Gi1/1(P)`. On ASW-01 nothing changed. `Po1` still had `Et0/0(P)` and `Et0/1(P)` and was still Root FWD at cost 56. About two minutes later ASW-01 showed `Et0/0(s)` (suspended). `Po1` became Altn BLK at cost 100, and `Po2` became Root FWD with a root cost of 59. The ping lost 82 of 173 (47%), with a max RTT of 1077 ms.

### Why
IOL ports stay up when the far end is shut, so ASW-01 never saw `Et0/0` go down. ASW-01 kept the member in the bundle until LACP's slow timeout expired (LACPDUs every 30 s, 90 s timeout). Frames that hashed to `Et0/0` went into a dead link until then, and the SALES-PC-01 flow was one of them. Once the member was suspended, `Po1` had one 10 Mbps member and its cost rose from 56 to 100. The path through CSW-02 cost 59 (56 for `Po2` plus 3 for CSW-02's link to CSW-01), so RSTP moved the root port to `Po2`. See [finding 1](#1-iol-ports-stay-up-so-lacp-needs-fast-rate).

### Restore
`no shutdown` on `Gi1/0`. ASW-01 came back with both members (P), `Po1` Root FWD 56 and `Po2` Altn.

## T2: the whole ASW-01 uplink to CSW-01

### Break
On ASW-01:
```
interface Port-channel1
 shutdown
```

### Expected
The test plan expected RSTP to turn `Po2` from alternate to root at once, because ASW-01 knows its own port is down. HSRP doesn't change. Traffic goes up `Po2` to CSW-02, across the core `Po1` at Layer 2 to CSW-01, and out its `Gi0/0`. The first traceroute hop stays 10.10.0.130 (CSW-01). The plan expected 0 to 2 lost.

### What happened
0 of 33 lost. ASW-01 showed `Po2` Root FWD for VLAN 10, and CSW-01 stayed Active for VLAN 10. Traceroute from SALES-PC-01 went 10.10.0.130, then 10.10.255.1.

### Why
ASW-01 shut the port itself, so RSTP didn't have to wait for missed BPDUs and promoted the alternate port right away. Both cores still heard each other's HSRP hellos, so the gateway stayed on CSW-01.

### Restore
`no shutdown` on `Port-channel1`. My first check showed `Po1(SD)` with both members (D), because I checked too soon after the change. A second check showed `Po1(SU)`, `Et0/0(P)`, `Et0/1(P)`, `Po1` Root FWD 56 and `Po2` Altn. CSW-01 showed `Po2(SU)` with `Gi1/0(P)` and `Gi1/1(P)`. I had already run T3 before that second check.

## T3: the VLAN 10 gateway on CSW-01

### Break
On CSW-01:
```
interface Vlan10
 shutdown
```

### Expected
The test plan expected an HSRP resign from CSW-01, so CSW-02 takes VLAN 10 without waiting for the hold time. It expected 0 to 1 lost, a first traceroute hop of 10.10.0.131 (CSW-02), and a preempt back on restore.

### What happened
0 of 20 lost. CSW-02 showed Active for `Vl10` at priority 100. Traceroute went 10.10.0.131, then 10.10.255.5.

### Why
CSW-01 told CSW-02 it was leaving, so there was nothing to time out. The plan was to also test a Layer 2 path where frames still reach CSW-01 (the STP root) and cross the core `Po1` to CSW-02. That path wasn't tested. ASW-01 `Po1` was still down from T2, so frames went up `Po2` straight to CSW-02. The HSRP result is valid. The Layer 2 path is listed under [Not tested](#not-tested).

### Restore
`no shutdown` on `Vlan10`. CSW-01 went back to Active at 110 by preempt, with 10.10.0.131 as Standby.

## T4: the CSW-01 uplink to EDGE-01

### Break
On CSW-01:
```
interface GigabitEthernet0/0
 shutdown
```

### Expected
The test plan expected `track 1` to go down and CSW-01's priority to drop from 110 to 90 for groups 10, 20 and 99. CSW-02 (100, preempt) then takes them. CSW-01 keeps a default route through CSW-02 over the VLAN 99 OSPF adjacency. The plan also expected a black hole of up to 40 s. EDGE-01's IOL port would stay up, so EDGE-01 might keep routing return traffic to CSW-01 until the OSPF dead timer expired.

### What happened
3 of 152 lost. The captures showed these results:
- `track 1` went Down right away, and CSW-01's groups 10, 20 and 99 dropped to 90. My first check, taken right after the shut, still showed CSW-01 Active for them.
- On the next check CSW-02 was Active at 100 for 10, 20 and 99, and still Active at 110 for 30, 40 and 70.
- CSW-01's default moved to O*E2 via 10.10.1.131 on `Vlan99`, the path through CSW-02.
- On EDGE-01, `Et0/0` stayed up/up. `show ip ospf neighbor` listed only CSW-02, and 10.10.0.128/25 was only via 10.10.255.6.

### Why
The 40 s black hole did not happen. See [finding 2](#2-ospf-pulled-the-dead-path-before-the-dead-timer). The 3 lost pings came from the HSRP handover.

### Restore
`no shutdown` on `Gi0/0`. 0 of 124 lost. `track 1` came back Up, CSW-01 went back to Active at 110 for 10, 20 and 99, and its default returned to `Gi0/0`. EDGE-01 showed both cores FULL again and two equal-cost paths to 10.10.0.128/25, via .6 and .2.

## T5: the whole CSW-01 node

### Break
I stopped the CSW-01 node in CML. My first attempt didn't actually stop the node. Every timer kept refreshing and the ping got 125 of 125 replies. The result below is the rerun with the node stopped.

### Expected
The test plan expected a silent failure with no resign. CSW-02 takes the gateway for 10, 20 and 99 only after the 10 s HSRP hold time and becomes STP root for those VLANs. About 10 lost.

### What happened
11 of 227 lost (4%). The two snapshots showed these results:
- In the first snapshot CSW-02 was already STP root for VLAN 10 (Rapid PVST+). It was Active for 20 and 99, but VLAN 10 was still Standby because its hold time hadn't run out yet.
- ASW-01 had moved its root port to `Po2`. `Po1` still showed Desg LRN with both members (P), because the IOL ports stayed up.
- In the second snapshot, about 45 s later, CSW-02 was Active for all six groups. ASW-01 showed `Po1(SD)` with `Et0/0(s)` and `Et0/1(s)`, suspended after the LACP timeout, and `Po2` Root FWD.
- EDGE-01 kept only the neighbor at 10.10.254.12 (CSW-02).

### Why
A stopped node sends no resign, so CSW-02 had to wait out the HSRP hold time. That lines up with the 11 lost pings. See [finding 3](#3-a-silent-core-failure-costs-the-hsrp-hold-time). I didn't see a 40 s loss from EDGE-01's dead timer. Return traffic probably came back through CSW-02, but these captures don't prove it.

### Restore
T7 is the restore.

## T7: recovery

### Break
I started the CSW-01 node again with the ping running.

### Expected
The test plan expected CSW-01 to take back STP root and preempt back to Active for 10, 20 and 99. The risk was CSW-01 preempting before OSPF gave it a default route. That would cause a short black hole and call for `standby preempt delay minimum`.

### What happened
0 of 255 lost (max RTT 101 ms). CSW-01 was Active at 110 for 10, 20 and 99 and Standby for 30, 40 and 70. Its default was O*E2 via 10.10.255.1 on `Gi0/0`. ASW-01 was back to `Po1` Root FWD cost 56 and `Po2` Altn BLK, with both bundles (SU) and all members (P). EDGE-01 showed both cores FULL with two equal-cost paths.

The CSW-01 log showed this order:
1. OSPF to EDGE-01 went FULL.
2. About 11 s later HSRP groups 99, 10 and 20 went Active.
3. Then groups 30, 40 and 70 went to Standby.
4. The OSPF adjacency to CSW-02 on `Vlan99` went FULL about 31 s after the preempt.

### Why
CSW-01 had its default route through `Gi0/0` before it took the gateway back, so it could forward as soon as it took over. The late adjacency to CSW-02 didn't matter, since the default was via `Gi0/0` and the user SVIs were connected. This build needs no preempt delay.

## T6: the ISP link

### Break
On EDGE-01:
```
interface Ethernet0/2
 shutdown
```

### Expected
The test plan expected EDGE-01 to lose its DHCP default route. `default-information originate` has no `always`, so EDGE-01 withdraws the 0.0.0.0 type-5 LSA and both cores lose their default. Internet pings fail, internal pings still work.

### What happened
The checks after the shut showed these results:
- On EDGE-01, `show ip route 0.0.0.0` returned `% Network not in table`, and `show ip ospf database external` came back empty.
- `show ip route 0.0.0.0` on CSW-01 returned `% Network not in table`.
- The ping to 8.8.8.8 sent 44 and got 8 back, all 8 from before the shut. That is 36 lost during the outage.
- An internal ping to 10.10.1.97 (the VLAN 40 gateway) got 4 of 5. The first one was lost, probably to ARP.

### Why
A single edge router and ISP link is the accepted risk in the design. The goal was for the cores to drop the default instead of sending traffic to an edge router with no way out, and they did.

### Restore
`no shutdown` on `Ethernet0/2`. The lease came back as 192.168.255.4, the S* default returned via 192.168.255.1, the type-5 LSA came back, and CSW-01 had O*E2 via `Gi0/0` again. 16 of 329 lost, from waiting on the DHCP lease plus the new default LSA.

## Findings

### 1. IOL ports stay up, so LACP needs fast rate
T1 lost 82 of 173 pings for one member down in a two-member bundle.

When the IOSvL2 end shut `Gi1/0`, the IOL port on ASW-01 stayed up/up. ASW-01 kept `Et0/0` in the bundle until LACP's slow timeout (about 90 s), and every flow that hashed to it was dropped. Once `Et0/0` was suspended, `Po1` cost rose from 56 to 100 and the root port moved to `Po2` (root cost 59).

The fix is `lacp rate fast` on the bundle members, which drops a dead member in about 3 s instead of 90 s.

**Update, Dec 28:** I repeated T1 with 150 pings per run. Normal LACP lost 80 and fast LACP lost 2. Both access switches now use the fast rate. See the [LACP rate test](lacp-rate-test.md).

### 2. OSPF pulled the dead path before the dead timer
In T4 the test plan expected EDGE-01's IOL port to stay up. EDGE-01 would then keep the path through CSW-01 until the 40 s dead timer and lose return traffic hashed to it.

Only 3 of 152 were lost. CSW-01 could still reach the rest of OSPF through CSW-02 over `Vlan99`. CSW-01 flooded a new router LSA without the EDGE-01 link, and EDGE-01 dropped the path through 10.10.255.2 as soon as it ran SPF. My EDGE-01 checks were taken about two minutes after the shut, so the timing comes from the ping count, not from a snapshot.

The 3 pings went to the HSRP handover. CSW-02 preempts only after it hears a hello from CSW-01 at priority 90, and hellos go out every 3 s.

A router that can still flood an LSA through another path takes itself out of OSPF long before the dead timer.

### 3. A silent core failure costs the HSRP hold time
T5 lost 11 pings, against 0 for the admin shut in T3.

A stopped node sends no resign. CSW-02 only knows CSW-01 is gone when the 10 s HSRP hold time runs out with no hello. STP moved faster than HSRP here.

Faster HSRP timers (for example `standby 10 timers 1 3`) or BFD would shorten the gap.

**Update, Dec 28:** I repeated T5 with 150 pings per run. The default timers lost 9 and timers 1 and 3 lost 3. Both cores now use the fast timers. See the [HSRP timer test](hsrp-timer-test.md).

## Not tested
The optional rerun of T5 with HSRP timers 1 and 3 was done later, on Dec 28. One check from the plan was not run:
- T3's Layer 2 path through CSW-01. ASW-01 `Po1` was still down from T2, so frames went straight up `Po2` to CSW-02 and never crossed the core bundle.

[README](README.md) · [Build notes](build-notes.md) · [LACP rate test](lacp-rate-test.md) · [HSRP timer test](hsrp-timer-test.md)
