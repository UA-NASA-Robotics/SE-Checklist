# Integration and Test Procedure Set Example

## Use
Baseline the staged integration and test procedures that will be executed when the released product enters Phase D.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems integration lead plus Test lead |
| Later phases | Systems integration and Test |

## NASA basis
- Handbook Section 3.6 calls for integration procedures to be refined.
- Phase C culminates in SIR, so integration entry logic must be visible before Phase D starts.

## 1. Integration strategy summary
Integration begins with released power, controls, and rolling hardware, then adds excavation and hopper, then autonomy and operator functions, and finally full mission rehearsals. Each stage uses released procedures and explicit anomaly closure rules so the team does not integrate from memory or stale notes. The final rehearsals are intended to represent UCF and KSC style operations, including legal dump placement and the approved communications posture.

## 2. Procedure set index
| Procedure ID | Integration stage | Entrance criteria | Exit criteria | Owner |
| --- | --- | --- | --- | --- |
| INT-01 | Power and controls bench | Released pack, node firmware, harness, and logs ready | Stable power and supervisory control verified | Electrical Lead |
| INT-02 | Rolling chassis integration | INT-01 closed, wheel modules released | Rover drives and safe-stops repeatably | Mobility Lead |
| INT-03 | Excavation and hopper integration | INT-02 closed, hopper assembly released | Payload path works on integrated rover | Excavation Lead |
| INT-04 | Compute and autonomy integration | INT-03 closed, released compute packages available | Mission thread and UI behavior verified | Autonomy Lead |
| INT-05 | Full mission rehearsal | INT-04 closed, procedures and training package released | End-to-end UCF-style and KSC-style mission rehearsals completed | Systems Lead |

## 3. Configuration and article control
| Article or configuration | Why it matters | Controlled by |
| --- | --- | --- |
| Released rolling chassis | Reference hardware for drive and service tests | Product baseline index |
| Released node firmware set | Protects behavior repeatability | Software release plan |
| Released operator UI and compute image | Needed for reproducible autonomy behavior | Software release plan |
| Released test procedure set | Prevents off-book integration drift | Test Lead |

## 4. Data capture and anomaly handling rules
Every integration stage requires telemetry capture, a named procedure execution record, and anomaly tags owned before the next stage starts. Safety-significant anomalies block progression automatically. Cross-subsystem anomalies are reviewed at the weekly systems integration board.

## 5. Integration blockers and prerequisites
| Blocker or prerequisite | Affected stage | Planned closure | Owner |
| --- | --- | --- | --- |
| Final connector strain relief sign-off | INT-01 and beyond | Before SIR | Electrical Lead |
| Final wheel endurance note | INT-02 and beyond | Before SIR | Mobility Lead |
| Final localization fallback configuration | INT-04 and beyond | Before SIR | Autonomy Lead |
| Final Comm Check procedure closeout | INT-05 and beyond | Before SIR | Systems Lead |