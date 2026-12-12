# 05 — STP & Redundant Switching Lab

## What I Built
A 3-switch fully meshed triangle topology with redundant links between every switch pair, designed to demonstrate Spanning Tree Protocol (STP) behavior in a loop-prone network. This lab covers default root bridge election, forced root bridge manipulation via priority, STP reconvergence on both blocked and active link failures, PortFast on access ports, and BPDU Guard with err-disable demonstration.

## Topology
![Topology](05-stp-redundant-switching.png)

| Device | Role | Connected To |
|---|---|---|
| SW1 | Access switch | SW2 (Fa0/1, Fa0/2), SW3 (Fa0/3, Fa0/4), PC1 (Fa0/5) |
| SW2 | Root bridge (forced) | SW1 (Fa0/1, Fa0/2), SW3 (Fa0/3, Fa0/4), PC2 (Fa0/5) |
| SW3 | Access switch | SW1 (Fa0/1, Fa0/3), SW2 (Fa0/2, Fa0/4), PC3 (Fa0/5) |

Two links exist between every switch pair, creating multiple redundant paths and giving STP more blocking decisions to make than a single-link triangle would. All switches are Cisco 2960s running IEEE 802.1D STP.

## Step 1 — Default STP State (Before Any Changes)

With no manual configuration, STP elected **SW3 as the root bridge** based on lowest MAC address — all three switches had the same default priority (32768), so the tiebreaker was MAC address, and SW3's MAC (0001.4318.A372) was lowest.

**Port roles — default state:**

| Switch | Port | Role | State | Notes |
|---|---|---|---|---|
| SW3 | Fa0/1–Fa0/4 | Designated | FWD | Root bridge — all ports designated |
| SW2 | Fa0/3 | Root | FWD | Best path to SW3 (root) |
| SW2 | Fa0/4 | Alternate | BLK | Redundant path to SW3 — blocked |
| SW2 | Fa0/1, Fa0/2 | Designated | FWD | Toward SW1 |
| SW1 | Fa0/3 | Root | FWD | Best path to SW3 (root) |
| SW1 | Fa0/1, Fa0/2, Fa0/4 | Alternate | BLK | Redundant paths — blocked |

**Root bridge election explanation:** STP elects the root bridge using a two-step process — lowest Bridge ID wins, where Bridge ID = Priority + MAC address. Since all three switches had the same default priority (32768), the election fell to lowest MAC address. SW3 won with 0001.4318.A372, which is numerically lower than SW1's 0050.0F9D.9846 and SW2's 0030.A347.B00D.

## Step 2 — Forced Root Bridge (SW2)

SW2 was manually configured as the root bridge by lowering its STP priority below the default:

```
SW2(config)#spanning-tree vlan 1 priority 4096
```

Priority must be a multiple of 4096. Setting SW2 to 4096 (displayed as 4097 after sys-id-ext 1 is added for VLAN 1) guaranteed it would win the next election since no other switch had a priority below 32768.

**Port roles — after SW2 forced to root:**

| Switch | Port | Role | State | Change from default |
|---|---|---|---|---|
| SW2 | Fa0/1–Fa0/4 | Designated | FWD | Now root — all ports designated |
| SW3 | Fa0/3 | Root | FWD | Path toward SW2 (new root) |
| SW3 | Fa0/4 | Alternate | BLK | Redundant path to SW2 — blocked |
| SW3 | Fa0/1, Fa0/2 | Designated | FWD | Toward SW1 |
| SW1 | Fa0/1 | Root | FWD | Path toward SW2 (new root) |
| SW1 | Fa0/2, Fa0/3, Fa0/4 | Alternate | BLK | Redundant paths — blocked |

Every switch's Root port shifted to point toward SW2 instead of SW3. SW3 went from having no Root port (it was the root) to having Fa0/3 as its Root port. SW1's Root port moved from Fa0/3 (toward SW3) to Fa0/1 (toward SW2 directly).

## Step 3 — Link Failure: Blocked Port (Fa0/4 on SW2–SW3 link)

**First failure test:** Shut down Fa0/4 on SW2 — this was the link between SW2 and SW3 that STP had already placed in **Alternate/BLK** state.

**Result:** Minimal impact. Since the port was already blocked and carrying no traffic, shutting it down caused no reconvergence and no disruption. STP simply removed the port from its topology — no port state transitions occurred on any other port.

**Key takeaway:** A blocked link failing causes zero network disruption. STP's pre-blocking of redundant paths means the failure of a non-forwarding link is a non-event — traffic was never flowing through it anyway.

## Step 4 — Link Failure: Active Root Port (Fa0/3 on SW3)

**Second failure test:** Shut down Fa0/3 on SW3 — this was SW3's **Root port** (active, forwarding link toward SW2).

**Before (SW3):**
```
Fa0/2   Desg FWD   — toward SW1
Fa0/3   Root FWD   — toward SW2 (root)
Fa0/1   Desg FWD   — toward SW1
Fa0/4   Altn BLK   — redundant path to SW2, blocked
```

**After (SW3) — caught mid-reconvergence:**
```
Fa0/2   Desg FWD   — unchanged
Fa0/1   Desg FWD   — unchanged
Fa0/4   Root LIS   — previously blocked, now transitioning to Root port
```

Fa0/4 transitioned from **Alternate/BLK → Listening (LIS)**, beginning its path through the full STP state machine: Listening (15 sec) → Learning (15 sec) → Forwarding. SW3's path to the root was temporarily interrupted while the previously blocked port worked through its timer-based transition.

SW1 and SW2 were unaffected — SW1's Root port (Fa0/1 toward SW2) remained stable, and SW2 as root bridge continued forwarding normally.

**Key takeaway:** When an active Root port fails, STP must unblock an Alternate port and run it through the full Listening → Learning → Forwarding cycle. This timer-based transition (up to 30 seconds) is why STP convergence on a real active link failure takes significantly longer than on a blocked link failure — the port cannot immediately start forwarding without risking a temporary loop.

## Step 5 — PortFast

PortFast was enabled on the PC-facing access port (Fa0/5) on all three switches:

```
SW1(config)#interface fa0/5
SW1(config-if)#spanning-tree portfast
```

**Without PortFast:** when a device connects to an access port, the port goes through the full STP cycle — Blocking → Listening (15 sec) → Learning (15 sec) → Forwarding. The connected device cannot communicate for up to 30 seconds after link up.

**With PortFast:** the port skips the Listening and Learning states entirely and transitions directly to Forwarding the moment a link is detected. PC1, PC2, and PC3 all came up immediately upon connection with no delay.

PortFast is safe on access ports connected to end devices because end devices do not send BPDUs — there is no risk of creating a loop. It should **never** be configured on ports connected to other switches.

## Step 6 — BPDU Guard

BPDU Guard was configured on all three Fa0/5 access ports alongside PortFast:

```
SW1(config)#interface fa0/5
SW1(config-if)#spanning-tree bpduguard enable
```

**Demonstration:** A fifth switch (SW5) was connected to SW3's Fa0/5 port. When SW5 sent its first BPDU, BPDU Guard immediately placed the port into **err-disabled** state:

```
FastEthernet0/5 is down, line protocol is down (err-disabled)
```

The port disappeared entirely from SW3's `show spanning-tree` output — err-disabled ports are removed from STP participation. The rest of the topology was completely unaffected.

**Why BPDU Guard matters:** PortFast ports skip the normal STP transition states, which means if a switch were accidentally connected to one, it could immediately start forwarding and create a loop before STP had a chance to react. BPDU Guard prevents this by shutting down the port the instant any BPDU is received — protecting the STP topology from unauthorized switch connections.

**Recovery from err-disabled:**
```
SW3(config)#interface fa0/5
SW3(config-if)#shutdown
SW3(config-if)#no shutdown
```
Err-disabled ports do not self-recover — manual intervention is required, which is intentional behavior designed to force administrator awareness of the event.

---

## Files in This Directory
| File | Description |
|---|---|
| README.md | This documentation file |
| 05-stp-redundant-switching.png | Network topology diagram |
| 05-stp-redundant-switching.pkt | Cisco Packet Tracer lab file |
| SW1_running-config.txt | Switch 1 running configuration |
| SW2_running-config.txt | Switch 2 running configuration |
| SW3_running-config.txt | Switch 3 running configuration |

---

## Tools Used
- Cisco Packet Tracer 8.x
- GitHub for version control and documentation

## Previous Project
[Project 04 — OSPF Multi-Router Network](../04-ospf-multirouter/) — Dynamic routing with OSPF that this lab's redundancy concepts complement.

## Next Project
[Project 06 — EtherChannel + HSRP Gateway Redundancy](../06-etherchannel-hsrp/): builds on STP with bundled uplinks and gateway redundancy.
