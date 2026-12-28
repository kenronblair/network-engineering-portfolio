# HSRP timer test: 3/10 against 1/3

On Dec 28, 2026 I stopped core switch CSW-01 twice with a 150-ping test running, once with the default HSRP timers and once with faster ones. The default run lost 9 pings. The fast run lost 3. Both cores now use the fast timers.

This follows [finding 3](failover-tests.md#3-a-silent-core-failure-costs-the-hsrp-hold-time) from the Dec 17 failover tests.

## Why I tested it
In [T5](failover-tests.md#t5-the-whole-csw-01-node) I stopped the whole CSW-01 node and lost 11 of 227 pings. A stopped switch can't tell its partner it is leaving. CSW-02 takes over only after it has heard no HSRP hello for the full hold time.

I listed faster timers as a fix, but the rerun was still under "Not tested".

| HSRP timers | Hello | Hold |
|---|---|---|
| Default | 3 s | 10 s |
| Fast | 1 s | 3 s |

## Method
Both runs used the same steps:
1. Check the baseline. CSW-01 is Active for VLANs 10, 20 and 99, and CSW-02 is Active for 30, 40 and 70.
2. Run `ping -c 150 8.8.8.8` from SALES-PC-01 in VLAN 10, at one ping per second.
3. Stop the CSW-01 node in CML after about 10 pings.
4. Run `show standby brief` on CSW-02 soon after the stop, and again later.
5. Confirm in CML that the node really stopped. In my first try at T5 on Dec 17 it hadn't, and the ping looked perfect.

For the fast run I changed the timers for all six groups on both cores. This is the VLAN 10 part:
```
interface Vlan10
 standby 10 timers 1 3
```

`show standby vlan 10 | include time` then showed `Hello time 1 sec, hold time 3 sec` on both cores.

## Results

| Measure | Default timers | Fast timers |
|---|---|---|
| Pings lost | 9 of 150 (6%) | 3 of 150 (2%) |
| Missing sequence numbers | 11 to 19 | 11 to 13 |
| CSW-02, first check after the stop | Still Standby for 10, 20 and 99 | Already Active for all six groups |
| CSW-02, second check | Active for all six groups | Active for all six groups |

Between the two runs I started CSW-01 again with a ping running. It lost 0 of 181 while CSW-01 took VLANs 10, 20 and 99 back. That recovery used the default timers.

CSW-02 during the default run, after CSW-01 had stopped:
```
Interface   Grp  Pri P State   Active          Standby         Virtual IP
Vl10        10   100 P Standby 10.10.0.130     local           10.10.0.129
Vl20        20   100 P Standby 10.10.1.2       local           10.10.1.1
```

CSW-02 still listed 10.10.0.130, the stopped switch, as the active gateway. Its hold time hadn't run out yet.

## Why the count changes
The hold time restarts with every hello. With default timers, the last hello can be up to 3 s old when the switch dies, so the wait is about 7 to 10 s. With fast timers it is about 2 to 3 s. Losing 9 and 3 pings fits both ranges. So does the difference between 9 today and 11 on Dec 17, allowing for the time the node takes to stop.

## Change made
Both cores now use `timers 1 3` on groups 10, 20, 30, 40, 70 and 99, and the change is saved. After CSW-01 restarted it was Active at 110 for 10, 20 and 99 with the new timers.

To roll back one group, use `no standby 10 timers` on its VLAN interface.

## Tradeoffs and limits
- **One run per setting.** This is a small lab comparison, not a benchmark.
- **Fast timers are less forgiving.** If a busy switch misses hellos for 3 s, the backup takes over when nothing is wrong.
- **Recovery with fast timers wasn't measured.** The 0 of 181 result used the default timers.
- **VLAN 10 only.** The ping came from SALES-PC-01. I didn't run one from the other VLANs.
- **Configs updated.** The files in [configs/](configs/) and the CML export are from Dec 28 and include this change.

## Captures
Screenshots are in [hsrp-timer-test/](hsrp-timer-test/): 00 to 02 baseline, 10 to 12 default timers and recovery, 18 to 21 fast timers, 30 final state.

[README](README.md) · [Failover tests](failover-tests.md) · [LACP rate test](lacp-rate-test.md)
