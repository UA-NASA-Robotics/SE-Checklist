# Discrepancy, Waiver, and Rework Log Example

## Use
Track integration and test anomalies, waivers, and rework decisions so the team can see what changed, who approved it, and what still remains open.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Systems integration lead plus configuration owner |
| Later phases | Systems and PM with affected IPTs |

## NASA basis
- Handbook Section 3.7 requires verification and validation discrepancies to be resolved.
- Configuration management in Section 6.5 requires visibility into deviations and approved changes.

## 1. Priority and disposition rules
Safety-significant discrepancies block readiness until closed. Performance discrepancies may be accepted only if the operational constraint is explicit and approved by Systems, PM, and Safety. For this example, accepted waivers must still leave the rover credible for UCF and KSC operations.

## 2. Active log
| ID | Type | Condition | Impact | Disposition path | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- |
| DWR-07 | Discrepancy | Left-front wheel harness rubbed under full articulation | Could cause intermittent drive fault | Added abrasion guard and reran endurance test | Mobility Lead | Closed |
| DWR-11 | Waiver | Battery enclosure latch preload still varies slightly after rework | Could loosen inspection confidence | Added pre-run latch inspection rule | Electrical Lead | Open |
| DWR-14 | Waiver | Localization confidence drops in heavy BP-1 dust and flat lighting | Could degrade full autonomy | Limit autonomy and require manual handoff option | Autonomy Lead | Open |

## 3. Approved waivers and use-as-is decisions
| ID | Item affected | Approval authority | Operational constraint |
| --- | --- | --- | --- |
| DWR-11 | Battery enclosure latch | PM, Systems Lead, Safety Lead | Inspect before each run |
| DWR-14 | Autonomy mission thread | PM, Systems Lead, Autonomy Lead | Run supervised autonomy only during hands-free claims |

## 4. Rework actions and verification of fix
| ID | Rework action | Verification after rework | Closure evidence |
| --- | --- | --- | --- |
| DWR-07 | Added abrasion guard and revised routing clamp | Endurance test rerun with no repeat rub | D-TEST-09 |
| DWR-09 | Tightened hopper limit-switch mount and replaced connector pin | Ten-cycle dump test | D-TEST-10 |

## 5. Open items that block readiness decisions
| ID | Why it blocks readiness | Planned closure | Owner |
| --- | --- | --- | --- |
| None | No open discrepancy currently blocks ORR or FRR directly | Not applicable | Systems Lead |