# Naming Standard

**Format:** `COMPANY-SITE-ROLE-##`

| Code | Meaning |
|---|---|
| KT | KenronTech Corp |
| HQ | Queens headquarters |
| EDGE | Edge router |
| CSW | Core switch |
| ASW | Access switch |

## Devices

| Device | Hostname |
|---|---|
| Edge router | KT-HQ-EDGE-01 |
| Core switch 1 | KT-HQ-CSW-01 |
| Core switch 2 | KT-HQ-CSW-02 |
| Access switch 1 | KT-HQ-ASW-01 |
| Access switch 2 | KT-HQ-ASW-02 |

New devices take the next number for their role (KT-HQ-ASW-03). A future branch gets its own site code (KT-BR1-ASW-01).

Interface descriptions follow `TO-<remote device>-<remote interface>`, for example `TO-KT-HQ-CSW-02-E0/1`.
