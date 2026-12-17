# Project 07 build notes

These are my phase-by-phase notes for building the KenronTech Corp core network in Cisco Modeling Labs (CML-Free 2.11), from Dec 13 to Dec 17, 2026. The lab has five network nodes and five Alpine hosts. The network nodes are KT-HQ-EDGE-01 (IOL), the cores KT-HQ-CSW-01 and KT-HQ-CSW-02 (IOSvL2), and the access switches KT-HQ-ASW-01 and KT-HQ-ASW-02 (IOL-L2). After this I use EDGE-01, CSW-01, CSW-02, ASW-01 and ASW-02.

Each phase ends with a verification gate, and I don't move on until every check passes. The design is in [../design/](../design/), the overview is in the [README](README.md), and Phase F is in [Failover tests](failover-tests.md).

## Phase A: lab prep (Dec 13)

### What I built
I did these steps in Phase A:
- Ran the A2 feature test. It checks whether the core image can track its own uplink and lower its HSRP priority.
- Moved CSW-01 and CSW-02 from IOL-L2 to IOSvL2 after IOL-L2 failed that test. The access switches stayed on IOL-L2, which supports DHCP snooping and port security for Project 08.
- Cabled C01 to C13 from the [port map](../design/port-map.md).
- Applied a base config to all five devices: hostname, `no ip domain-lookup`, `cdp run`, `Loopback0` on EDGE-01 and the cores, and interface descriptions.
- On EDGE-01, turned CDP off on `Ethernet0/2` (the internet side) with `no cdp enable`. EDGE-01 has `E0/0` to `E0/3` plus a serial slot, `S1/0` to `S1/3`. Every unused port is shut.

### How I verified it

| Check | Command | Result |
|---|---|---|
| Tracking on IOL-L2 | `track` | Not available. The HSRP command accepted a track object number, but the image has no `track` command to create the object |
| Tracking on IOSvL2 (two-switch test on VLAN 99) | Unplug CSW-01 `Gi0/0` in CML | Track 1 went Down, CSW-01 dropped from 110 to 90, CSW-02 took Active by preempt |
| Cabling | `show cdp neighbors` on all five | Matched the cable schedule from both ends |

### What went wrong or surprised me
- **IOL-L2 has no object tracking.** `track` and `event manager` don't exist on the image. Requirement 4 needs the standby core to take over when the Active core loses its uplink, so the cores had to change images. The KenronTech Corp README has the full story in [Why I switched the core switches to IOSvL2](../README.md#why-i-switched-the-core-switches-to-iosvl2).
- **CDP is off by default in CML images.** `show cdp neighbors` returns nothing until `cdp run` is in the config, so I added it to the base config for every device.
- **Unplugged ports behave differently by image.** An unplugged IOL port stays up/up, while IOSvL2 ports go down/down like real hardware. The failover tests use `shutdown` instead of deleting links for that reason.

## Phase B: Layer 2 (Dec 13)

### What I built
I built the Layer 2 network in this order:
1. VLANs 10 SALES, 20 ENGINEERING, 30 HR-FINANCE, 40 SERVERS, 70 GUEST, 99 MGMT, 998 PARKING and 999 NATIVE.
2. Five LACP bundles. On the cores, `Po1` goes core to core (`Gi0/1` to `Gi0/2`), `Po2` to ASW-01 (`Gi1/0` to `Gi1/1`) and `Po3` to ASW-02 (`Gi1/2` to `Gi1/3`). On the access switches, `Po1` goes to CSW-01 and `Po2` to CSW-02.
3. 802.1Q trunks with LACP active, native VLAN 999, DTP off with `switchport nonegotiate`, and a pruned allowed list on each link. ASW-01's uplinks carry 10, 20 and 99. ASW-02's carry 30, 40, 70 and 99.
4. Spanning tree roots split across the cores: CSW-01 for 10, 20 and 99, CSW-02 for 30, 40 and 70.
5. Unused switch ports shut in VLAN 998.

### How I verified it

| Check | Command | Result |
|---|---|---|
| Bundles | `show etherchannel summary` | All five bundles (SU), both members (P) |
| Trunks | `show interfaces trunk` | Each trunk carries only its scheduled VLANs, native 999 |
| Root placement | `show spanning-tree vlan` per VLAN | Roots match the design |
| ASW-01 uplinks for VLAN 10 | `show spanning-tree vlan 10` on ASW-01 | `Po1` Root FWD, `Po2` Altn BLK, as predicted |
| ASW-02 load sharing | `show spanning-tree` on ASW-02 | `Po1` forwards VLAN 99, `Po2` forwards 30, 40 and 70, so both uplinks carry traffic |
| CSW-02 `Po3` (Dec 16) | `show etherchannel summary` | Predicted `Po3(SU)` with `Gi1/2(P)` and `Gi1/3(P)`. My check matched, but the show output was not saved |

### What went wrong or surprised me
I caught two mistakes in review:
- The allowed list was written as `10-40`. That's a range of 31 VLANs, not four. The fix is `10,20,30,40`.
- One IOL-L2 interface range was missing `switchport trunk encapsulation dot1q`.

`Po3` on CSW-02 also needed its own check. The core bundle summaries listed only `Po1` and `Po2`, so the overall result didn't prove `Po3` on CSW-02.

## Phase C: Layer 3 core (Dec 16 to Dec 17)

### The Dec 17 wipe and rebuild
On Dec 17 all five devices came up with blank configs. EDGE-01 had its default hostname and every port admin down. Before starting Phase C, I rebuilt Phases A and B from the base config and the Layer 2 configs. The rechecks gave these results:
- STP roots, trunks, EtherChannels and EDGE-01 CDP all matched the design.
- ASW-01 and ASW-02 showed `Po1` and `Po2` (SU) with the planned forwarding pattern.
- CSW-01 showed `Po3(SU)` with `Gi1/2(P)` and `Gi1/3(P)`. CSW-02's `Po3` passed on my report.

EDGE-01 rejected one line of the base config: `interface range Ethernet0/3, Serial1/0 - 3`. Because the range failed, the `description` and `shutdown` lines after it ran in global config instead of on the interfaces. I fixed it by configuring `Ethernet0/3` on its own and `interface range Serial1/0 - 3` separately.

### What I built
I built Phase C in these steps:
1. **C1, routed uplinks.** /30 links from EDGE-01 `E0/0` (10.10.255.1) to CSW-01 `Gi0/0` (.2) and from EDGE-01 `E0/1` (10.10.255.5) to CSW-02 `Gi0/0` (.6). On the cores `Gi0/0` needs `no switchport`. The CSW-01 side from the exported running config:

   ```
   interface GigabitEthernet0/0
    description TO-KT-HQ-EDGE-01-E0/0
    no switchport
    ip address 10.10.255.2 255.255.255.252
    negotiation auto
   ```

2. **C2, SVIs and HSRP.** SVIs for VLANs 10, 20, 30, 40, 70 and 99 on both cores. The first three usable addresses in each subnet are the VIP, CSW-01 and CSW-02. HSRPv2 uses the VLAN ID as the group number, preempt on every group and priority 110 on the Active core. Track 1 follows each core's own `Gi0/0` with a decrement of 20 on that core's Active groups. The standby groups keep the default 100.
3. **C3, OSPF.** Process 1, area 0, with `router-id` set to each `Loopback0` address (EDGE-01 10.10.254.1, CSW-01 .11, CSW-02 .12). OSPF uses `passive-interface default`, with hellos only on the routed uplinks and the `Vlan99` SVI between the cores. The plan used one `network 10.10.0.0 0.0.255.255 area 0` statement.
4. **C4, switch management.** `Vlan99` SVIs on ASW-01 (10.10.1.132) and ASW-02 (10.10.1.133), with 10.10.1.129 (the VLAN 99 VIP) as the gateway.

### How I verified it

| Check | Command | Result |
|---|---|---|
| C1 interfaces | `show ip interface brief` | EDGE-01 `Et0/0`, `Et0/1` and Lo0 up/up. Both cores' `Gi0/0`, Lo0 and every SVI up with the planned addresses |
| C1 routed port | `show interfaces g0/0 switchport` | Switchport: Disabled on both cores |
| C1 reachability | `ping 10.10.255.2`, `ping 10.10.255.6` from EDGE-01 | 5/5 each |
| C2 HSRP roles | `show standby brief` on both cores | CSW-01 Active 110 P for 10, 20, 99 and Standby 100 P for 30, 40, 70. CSW-02 the mirror. VIPs correct |
| C2 tracking | `show track 1` on both cores | Up, tracking the right groups |
| C2 core to core | `ping 10.10.1.131`, `ping 10.10.0.131` from CSW-01 | 5/5. VLAN 10 was 4/5 on the first try (ARP), then 5/5 |
| C3 neighbors | `show ip ospf neighbor` on all three | EDGE-01 FULL with both cores. Each core FULL with EDGE-01 on `Gi0/0` and with the other core on `Vlan99` |
| C3 routes on EDGE-01 | `show ip route ospf` | All six VLAN subnets with two equal-cost next hops at [110/11], plus 10.10.254.11/32 via .2 and 10.10.254.12/32 via .6 |
| C3 loopbacks | `ping 10.10.254.11` and `.12` from EDGE-01, sourced from Lo0 | Replies from both |
| C4 SVIs | `show ip interface brief \| include Vlan99` on each access switch | .132 and .133 up/up. Both ping 10.10.1.129 |
| C4 from EDGE-01 | `ping 10.10.1.132`, `ping 10.10.1.133` | 0/5 at first. After the fix, 4/5 each (first drop was ARP) |
| C5 passive interfaces | `show ip ospf interface brief` on CSW-01 | Only `Vl99` and `Gi0/0` have a neighbor (1/1). All others 0/0 |
| C5 access to core | `ping 10.10.254.1` from ASW-01 and ASW-02 | 5/5 each |

### What went wrong or surprised me
- **C4 had no return path.** The access switches could reach their own gateway, but EDGE-01's pings to .132 and .133 failed. The request arrived, but the reply had nowhere to go, because the access switch had only its connected route. IOS ignores `ip default-gateway` while IP routing is on. I turned off IP routing on both access switches with `no ip routing`, so `ip default-gateway 10.10.1.129` took effect, and EDGE-01 then reached both.
- **Two next hops is ECMP.** EDGE-01 installs both paths to each VLAN subnet at [110/11] and uses both. A floating static route is different. It is a backup with a higher AD that stays out of the table until it's needed.
- **The wipe cost a rebuild of two phases.** Every config had to go back on and pass its checks again before Phase C could start.

## Phase D: edge and internet (Dec 17)

### What I built
I built the internet edge in these steps:
1. **D1.** `ip address dhcp` on EDGE-01 `Et0/2`, facing the CML External Connector.
2. **D2.** PAT overload on `Et0/2`. `ip nat inside` on `Et0/0` and `Et0/1`, `ip nat outside` on `Et0/2`, and standard ACL `NAT-INSIDE` with `10 permit 10.10.0.0 0.0.255.255`.
3. **D3.** `default-information originate` under `router ospf 1`, without `always`.

### How I verified it

| Check | Command | Result |
|---|---|---|
| D1 lease | `show dhcp lease` | 192.168.255.4/24 from 192.168.255.1, Bound |
| D1 default route | `show ip route 0.0.0.0` | Static default from DHCP at AD 254, candidate default |
| D1 internet | `ping 8.8.8.8` from EDGE-01 | 5/5 |
| D2 NAT setup | NAT and ACL config on EDGE-01 | Inside `Et0/0` and `Et0/1`, outside `Et0/2`, ACL matches 10.10.0.0/16, overload on `Et0/2`. 0 translations before any traffic |
| D3 external LSA | OSPF database on EDGE-01 | EDGE-01 is the ASBR. Type-5 0.0.0.0/0 from 10.10.254.1, E2 metric 1 |
| D3 core defaults | `show ip route 0.0.0.0` on both cores | CSW-01 O*E2 via 10.10.255.1 `Gi0/0`, CSW-02 via 10.10.255.5 `Gi0/0`, forward metric 1 on both |
| D4 user traffic | `ping 8.8.8.8 source vlan 10` on CSW-01 | 5/5 from 10.10.0.130 |
| D4 translation | `show ip nat translations` on EDGE-01 | ICMP from 10.10.0.130 translated to 192.168.255.4 |
| D4 uplink down | `shutdown` on EDGE-01 `Et0/2`, then `show ip route 0.0.0.0` on both cores | `% Network not in table` on both |
| D4 uplink back | `no shutdown`, then `show ip route 0.0.0.0` on CSW-01 | O*E2 back via 10.10.255.1 `Gi0/0` once the lease returned |

### What went wrong or surprised me
- **AD 254 makes the DHCP default a fallback.** Any static default (AD 1) or routing protocol default beats it. The DHCP default only installs when nothing better is in the table.
- **Each core prefers its own uplink.** Both cores get the same E2 metric of 1. OSPF breaks the tie on the forward metric, the cost to the ASBR. The forward metric is 1 over the core's own `Gi0/0` and 2 through the other core over `Vlan99`.
- **No `always` means the default follows the uplink.** When `Et0/2` goes down, the DHCP default leaves EDGE-01's table. With no default to advertise, EDGE-01 withdraws the type-5 LSA and both cores drop their O*E2 route. With `always`, the cores would keep sending traffic to EDGE-01, which would drop it.

## Phase E: hosts (Dec 17)

### What I built
I added five Alpine nodes and cabled C14 to C18 (E1). Each host's static IP, default route and DNS (8.8.8.8) are set in its CML Config tab.

| Host | Address | Gateway (VIP) | Port | VLAN |
|---|---|---|---|---|
| SALES-PC-01 | 10.10.0.138/25 | 10.10.0.129 | ASW-01 `E1/0` | 10 |
| ENG-PC-01 | 10.10.1.10/26 | 10.10.1.1 | ASW-01 `E1/1` | 20 |
| HR-PC-01 | 10.10.1.74/27 | 10.10.1.65 | ASW-02 `E1/0` | 30 |
| SRV-01 | 10.10.1.106/27 | 10.10.1.97 | ASW-02 `E1/1` | 40 |
| GUEST-PC-01 | 10.10.0.10/25 | 10.10.0.1 | ASW-02 `E1/2` | 70 |

Host ports are access ports with PortFast, BPDU Guard and `TO-<host>-eth0` descriptions (E2). Spare ports (`E1/2` and `E1/3` on ASW-01, `E1/3` on ASW-02) stay shut in VLAN 998.

### How I verified it

| Check | Command | Result |
|---|---|---|
| E2 VLAN ports | VLAN and port status on both access switches | Host ports in 10, 20, 30, 40 and 70. Spare ports in 998, admin down |
| E2 edge ports | `show spanning-tree vlan 10 \| begin Interface` on ASW-01 | `Et1/0` Desg FWD P2p Edge. ASW-02 shows the same for `Et1/0` in VLAN 30 |
| E3 addressing | Address and route on each host | All five have the planned address, prefix and default route |
| E3 gateway | `ping` the VIP from each host | 4/4 on all five |
| E3 gateway MAC | `ip neigh` on each host | VIPs map to `0000.0c9f.f00a`, `f014`, `f01e`, `f028` and `f046` |
| E4 reachability | `ping -c 4` from each host to a host in another VLAN, 10.10.254.1, 8.8.8.8 and google.com | 4/4 for every test from all five hosts |
| E4 SALES path | `traceroute` from SALES-PC-01 | First hop 10.10.0.130 (CSW-01), then 10.10.255.1 (EDGE-01) |
| E4 HR path | `traceroute` from HR-PC-01 | First hop 10.10.1.67 (CSW-02), then 10.10.255.5 (EDGE-01) |

### What went wrong or surprised me
- **Placeholder hostnames.** All five hosts booted with the prompt `inserthostname-here` because the Config tab had no hostname line. I renamed all five by hand.
- **The virtual MAC carries the group number in hex.** HSRPv2 uses `0000.0c9f.fXXX`. Group 10 is `00a`, 20 is `014`, 30 is `01e`, 40 is `028` and 70 is `046`. When the standby core takes over, it answers for the same VIP and virtual MAC, so the hosts' ARP entries stay valid.
- **Traceroute shows the real SVI, never the VIP.** A router sends time exceeded from its real interface address. SALES-PC-01's first hop is CSW-01's VLAN 10 SVI, and HR-PC-01's is CSW-02's VLAN 30 SVI.
- **HSRP Active decides the gateway, not the STP root.** The design lines the two up per VLAN, so the first hop is on the root core for each VLAN.
- **Guest can reach the server.** GUEST-PC-01 reaching SRV-01 is the known gap. The guest ACL is part of Project 08.

## Lessons
These are the lessons from Phases A to E:
- Test the features the design depends on before building. IOL-L2's missing `track` command would have broken requirement 4.
- Put `cdp run` in the base config for CML images.
- When an `interface range` line fails, the lines after it land in global config.
- Read a trunk allowed list as the switch will. `10-40` is a range, not a list.
- IOS ignores `ip default-gateway` while IP routing is on. A Layer 2 switch needs `no ip routing` for its default gateway to work.
- AD 254 makes a DHCP default a fallback that any other default beats.
- Without `always`, losing the uplink pulls the default from the cores instead of black-holing traffic at EDGE-01.
- Unplugged IOL ports stay up/up, so failover tests use `shutdown`. See [Failover tests](failover-tests.md).

[README](README.md) · [Failover tests](failover-tests.md)
