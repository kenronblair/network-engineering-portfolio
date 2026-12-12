# CHG-001: Add HSRP uplink tracking and a backup OSPF path between DSW1 and DSW2

| Field | Value |
|---|---|
| Requested by | Network Operations (follow-up to [INC-001](incident-report-uplink-blackhole.md)) |
| Implementer | Kenron Blair |
| Maintenance window | After hours, 15 minutes |
| Risk level | Low |

## Summary and Justification
INC-001 showed that if DSW1 loses its uplink to R1, it stays the HSRP Active gateway for VLAN 10 and 99 and drops traffic, causing a Sales outage. This change:
1. Adds **HSRP interface tracking** on DSW1, so the gateway role moves to DSW2 when DSW1's uplink fails.
2. Makes VLAN 99 **non-passive in OSPF** on both DSWs, so they become OSPF neighbors and have a backup path through each other.

## Risk and Impact
- **Low risk.** Neither change affects traffic while all links are up.
- If the tracking decrement is set wrong, HSRP could fail over when it shouldn't, causing a few seconds of packet loss. That's covered by the verification checks and the rollback plan below.
- Changing OSPF on VLAN 99 brings up a new neighbor between the DSWs. That isn't disruptive, but it does change routing during failures, which is the goal.

## Pre-Checks
```
DSW1#show standby brief          ! DSW1 Active for 10 and 99 at priority 110
DSW2#show standby brief          ! DSW2 Active for 20 at priority 110
DSW1#show ip ospf neighbor       ! R1 (1.1.1.1) FULL
DSW2#show ip ospf neighbor       ! R1 (1.1.1.1) FULL
PC1> ping 203.0.113.1            ! replies
```

## Implementation Steps
1. On DSW1, add tracking to the HSRP groups DSW1 is Active for:
```
conf t
interface vlan 10
 standby 10 track GigabitEthernet0/1 20
interface vlan 99
 standby 99 track GigabitEthernet0/1 20
end
```
2. On DSW1 and DSW2, enable OSPF on VLAN 99:
```
conf t
router ospf 1
 no passive-interface vlan 99
end
```
3. Save on both switches: `wr`

## Verification
| Check | Expected | Result |
|---|---|---|
| `show standby brief` on DSW1 (all links up) | Active for 10 and 99 at priority 110 | ✅ |
| `show ip ospf neighbor` on DSW1 | R1 (1.1.1.1) and DSW2 (3.3.3.3) | ✅ |
| Shut DSW1 Gi0/1, then `show standby brief` on DSW1 | Priority 90, state Standby | ✅ |
| PC1 ping 203.0.113.1 with Gi0/1 down | Replies, through DSW2 | ✅ |
| `no shutdown` DSW1 Gi0/1 | DSW1 returns to 110 and Active (preempt) | ✅ |

## Rollback Plan
If verification fails, remove the changes:
```
! DSW1
conf t
interface vlan 10
 no standby 10 track GigabitEthernet0/1 20
interface vlan 99
 no standby 99 track GigabitEthernet0/1 20
router ospf 1
 passive-interface vlan 99
end
wr

! DSW2
conf t
router ospf 1
 passive-interface vlan 99
end
wr
```

## Outcome
**Successful.** With DSW1's uplink down, DSW2 took over as the gateway for VLAN 10 and Sales kept internet access. When the uplink was restored, DSW1 took the gateway role back automatically.
