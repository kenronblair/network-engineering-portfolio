# INC-001: Sales VLAN lost internet access after DSW1 uplink failure

| Field | Value |
|---|---|
| Severity | P2 (partial outage: one department down, the rest of the office working) |
| Detected | T+0: continuous ping from a Sales PC (PC1) to the internet started failing |
| Resolved | About T+15 min, after HSRP tracking and a backup OSPF path were applied |
| Affected | VLAN 10 (Sales) and VLAN 99 (management). VLAN 20 (IT) was not affected |

## Symptoms
- Sales PCs couldn't reach the internet (203.0.113.1).
- PC1 got `Reply from 10.10.10.2: Destination host unreachable`.
- IT PCs (VLAN 20) were still working normally.

## Impact
All Sales users lost internet access. During the outage, 30 of 48 pings from PC1 failed. Management access to the access switches (VLAN 99) used the same gateway and was affected too. IT users weren't affected, because their gateway is DSW2.

## Triage
1. Traced the path from the affected PC. Traffic stopped at the Sales gateway (DSW1):
```
C:\>tracert 203.0.113.1
  1   0 ms   0 ms   0 ms   10.10.10.2
  2   0 ms   *      0 ms   10.10.10.2
```
2. Checked DSW1's routing table. There was no route to the internet (203.0.113.0):
```
DSW1#show ip route
```
3. Checked OSPF on DSW1. There were no neighbors, since R1 was its only one and that link was down:
```
DSW1#show ip ospf neighbor
```
4. Checked HSRP on DSW1. It was **still Active** for VLAN 10 at priority 110:
```
DSW1#show standby brief
Vl10   10   110 P Active   local   10.10.10.3   10.10.10.1
```
5. Confirmed that DSW1's uplink to R1 (Gi0/1) was down.

## Root Cause
DSW1's uplink to R1 failed, so it lost its OSPF neighbor and its only route to the internet. But DSW1 stayed the HSRP Active gateway for VLAN 10. HSRP only looks at hello messages between DSW1 and DSW2 and at priority. The hellos were still going through fine over the trunks, so DSW1 looked healthy, kept the gateway role at priority 110, and dropped Sales traffic it had no route for.

## Resolution
Applied two changes under [CHG-001](change-request-hsrp-tracking.md):

1. **HSRP interface tracking on DSW1:** if the uplink goes down, priority drops below DSW2's, and DSW2 takes over through preempt.
```
interface vlan 10
 standby 10 track GigabitEthernet0/1 20
interface vlan 99
 standby 99 track GigabitEthernet0/1 20
```
2. **Backup routing path:** the two DSWs now form an OSPF neighborship over VLAN 99, so DSW1 can still route through DSW2. Applied on both DSWs:
```
router ospf 1
 no passive-interface vlan 99
```

## Verification
- With Gi0/1 still down, DSW1's priority dropped from 110 to 90 and DSW2 became Active for VLAN 10.
- PC1 could reach 203.0.113.1 again, through DSW2.
- `show ip ospf neighbor` on DSW1 showed DSW2 (3.3.3.3) as a neighbor.
- After restoring Gi0/1, DSW1 went back to 110 and took the Active role back (preempt).

## Prevention
- Track the uplink on every HSRP group that depends on it.
- Keep a routed backup path between the two gateways.
- Add monitoring that alerts on HSRP state changes and on the uplink going down, so the NOC sees it before users report it.

## Lessons Learned
HSRP tells you the backup gateway is alive, not that it can actually get traffic out. Redundancy that hasn't been failure-tested can look fine on paper and still cause an outage.
