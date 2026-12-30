# LACP rate test: normal against fast

On Dec 28, 2026 I repeated failover test T1 with 150 pings per run, once with normal LACP and once with fast LACP on ASW-01. The normal run lost 80 pings. The fast run lost 2. I then set `lacp rate fast` on every uplink of both access switches.

![Each ping from both runs. Normal LACP lost seq 11 to 90, fast LACP lost seq 11 and 12](lacp-rate-test/lacp-comparison.png)

This follows [finding 1](failover-tests.md#1-iol-ports-stay-up-so-lacp-needs-fast-rate) from the Dec 17 failover tests.

## Why I tested it
In [T1](failover-tests.md#t1-one-member-of-the-csw-01-to-asw-01-bundle) I shut one of the two links between CSW-01 and ASW-01 and lost 82 of 173 pings. The IOL port on ASW-01 stays up when the far end shuts, so the switch had no link-down event to react to. It kept `Et0/0` in the bundle until LACP timed out.

I wrote then that `lacp rate fast` was the fix, but the report had no side-by-side test to support it.

| LACP rate | LACPDU interval | Timeout |
|---|---|---|
| Normal (slow) | 30 s | 90 s |
| Fast | 1 s | 3 s |

## Method
Both runs used the same steps:
1. Check the baseline. Both members (P), `Po1` Root FWD at cost 56 and `Po2` Altn BLK for VLAN 10.
2. Run `ping -c 150 8.8.8.8` from SALES-PC-01, at one ping per second.
3. Shut `Gi1/0` on CSW-01 after seq 10.
4. Capture `show etherchannel summary` and `show spanning-tree vlan 10` on ASW-01 during the failure.
5. Restore `Gi1/0` before the ping ends, then check the baseline again.

For the fast run I changed only the two `Po1` members on ASW-01:
```
interface range Ethernet0/0 - 1
 lacp rate fast
```

The IOSvL2 image on the cores didn't accept the fast rate command, so I set it on the access side only. That is the side that needs it here. A switch with fast rate asks its partner to send LACPDUs every second. After the change, `show lacp neighbor` on ASW-01 showed an age of 0 s for both members, so CSW-01 was sending at the fast rate.

## Results

| Measure | Normal LACP | Fast LACP |
|---|---|---|
| Pings lost | 80 of 150 (53%) | 2 of 150 (1%) |
| Missing sequence numbers | 11 to 90 | 11 and 12 |
| Time without replies | About 80 s | 2 to 3 s |
| Pings lost on restore | 0 | 0 |
| `Po1` during the failure | (SU) | (SU) |
| `Po1` cost for VLAN 10 | 56 to 100 | 56 to 100 |
| VLAN 10 root port | Moved to `Po2` | Moved to `Po2` |

The times come from one ping per second, so they are estimates.

ASW-01 during the fast run:
```
KT-HQ-ASW-01#show etherchannel summary | begin Group
Group  Port-channel  Protocol    Ports
------+-------------+-----------+-----------------------------------------------
1      Po1(SU)         LACP        Et0/0(s)        Et0/1(P)
2      Po2(SU)         LACP        Et0/2(P)        Et0/3(P)
```

The VLAN 10 rows from `show spanning-tree vlan 10` in the same capture:
```
Interface           Role Sts Cost      Prio.Nbr Type
------------------- ---- --- --------- -------- --------------------------------
Et1/0               Desg FWD 100       128.5    P2p Edge
Po1                 Altn BLK 100       128.65   P2p
Po2                 Root FWD 56        128.66   P2p
```

## Rerun
I ran both tests again later on Dec 28 while recording my screen. The failure was the same: shut `Gi1/0` on CSW-01 after seq 10 of a 150-ping run.

| Measure | Normal LACP | Fast LACP |
|---|---|---|
| First run | 80 of 150 lost (53%) | 2 of 150 lost (1%) |
| Rerun | 55 of 150 lost (36%) | 2 of 150 lost (1%) |
| Missing sequence numbers in the rerun | 11 to 64, and 66 | 11 and 12 |

The normal result changed by 25 pings between runs. The fast result stayed the same. Part of the normal result depends on when the last LACPDU arrived before the failure, because the 90 s timer starts there.

## Why fast LACP helped
VLAN 10 moved to `Po2` in both runs. The difference was how long ASW-01 took to suspend the dead member.

In the normal run, my first check after the shut still showed `Et0/0(P)` and `Po1` Root FWD at cost 56. Pings that hashed to `Et0/0` went into a dead link. Once LACP suspended the member, `Po1` had one 10 Mbps port left and its cost rose to 100. The path through CSW-02 cost 59, so RSTP moved the root port to `Po2` and replies came back.

An 80 s gap fits the 90 s timeout. The timer starts at the last LACPDU received, and I didn't record when that arrived.

## Change made
I set the fast rate on all four uplinks of ASW-01 and ASW-02:
```
interface range Ethernet0/0 - 3
 lacp rate fast
```

Afterward, `show lacp internal` showed flags `FA` and state `bndl` on all eight ports. Every member was (P), and VLAN 10 was back on `Po1`.

To roll back, use `no lacp rate fast` on the same range.

## Tradeoffs and limits
- **Two runs per setting.** This is a small lab comparison, not a benchmark.
- **One direction only.** The cores still use the slow timeout. If an access switch port fails and the core port stays up, the core can take up to 90 s to notice.
- **Fast rate is less forgiving.** A switch that is too busy to send LACPDUs for 3 s can lose a healthy member.
- **The lab makes this failure worse.** On physical links, losing the link normally takes both ends down, and the switch removes the member without waiting for LACP. Fast rate matters when a link dies but the port stays up, such as through a media converter.
- **Configs updated.** The files in [configs/](configs/) and the CML export are from Dec 28 and include this change. They also include the later [HSRP timer change](hsrp-timer-test.md).

## Captures
All screenshots are in [lacp-rate-test/](lacp-rate-test/). The file number shows the stage: 00 to 06 baseline, 10 to 17 normal run, 20 to 27 fast run, 30 to 34 final state.

[README](README.md) · [Failover tests](failover-tests.md)
