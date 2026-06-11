# Problem and Failure Report Log Example

## Use
Track problem and failure reports through triage, root cause, disposition, and closure during active operations.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase E | Systems lead plus affected IPTs |
| Later phases | Systems and affected IPTs |

## NASA basis
- Handbook Section 3.8 calls for problem and failure reports to be addressed.
- Operational anomalies should be traceable and dispositioned, not left as informal memory.

## 1. Reporting and disposition rules
Any issue that changes operating constraints, threatens safe use, or requires a repair beyond routine service gets a problem or failure report. Continued operation with a workaround requires PM, Systems, and Safety concurrence.

## 2. Active problem or failure reports
| ID | Condition | Impact on operations | Current disposition | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| PFR-03 | UCF qualifier run 1 showed heavy dust on localization camera lens | Reduced autonomy confidence | Added dust hood and retained supervised-autonomy limit | Autonomy Lead | Closed |
| PFR-05 | Hopper wear strip deformed after repeated dump cycles | Could affect payload release quality | Replaced wear strip and added inspection step | Excavation Lead | Closed |
| PFR-07 | Spare battery pack B has inconsistent balance check result | Reduces sustainment margin | Hold pack out of service pending verification | Electrical Lead | Open |

## 3. Root-cause and corrective-action summary
| ID | Suspected or confirmed cause | Corrective action | Evidence |
| --- | --- | --- | --- |
| PFR-03 | Field dust and lens exposure angle | Added simple dust hood and cleaning step | Post-change field run |
| PFR-05 | Wear surface thickness insufficient for repeated demo cycles | Installed thicker replacement strip | Ten-cycle dump test |

## 4. Accepted constraints or workarounds
| ID | Constraint or workaround | Approval authority |
| --- | --- | --- |
| PFR-03 | Supervised autonomy only in dusty conditions | PM, Systems Lead, Safety Lead |
| PFR-07 | Operate with one verified spare pack until verification closes | PM and Electrical Lead |

## 5. Open items that threaten continued operations
| ID | Why it matters | Planned closure |
| --- | --- | --- |
| PFR-07 | Weakens multi-event battery margin | Close before next travel event |