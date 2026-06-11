# Integration and Test Campaign Execution Package Example

## Use
Control the actual assembly, integration, and test campaign against approved configurations, procedures, and stage exit logic.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Systems integration lead plus Test lead |
| Later phases | Systems integration and Operations |

## NASA basis
- Handbook Section 3.7 calls for components to be integrated and assembled according to the integration plans.
- Phase D execution should preserve clear entrance criteria, exit criteria, and article control.

## 1. Campaign summary
The LunaMiner 2025 Example Rover campaign executed in five stages: power and controls bench closure, rolling chassis integration, excavation and hopper integration, compute and autonomy integration, and full mission rehearsals. All stages ran against released procedures and the as-built configuration LM25-AB1. The final rehearsal set was organized to represent UCF-style and KSC-style operations rather than a generic field demo.

## 2. Stage execution status
| Stage ID | Stage | Entrance criteria | Current status | Exit criteria | Owner |
| --- | --- | --- | --- | --- | --- |
| D-INT-1 | Power and controls bench | Released harnesses, node firmware, battery procedures | Closed | Stable bring-up and safe-state behavior demonstrated | Electrical Lead |
| D-INT-2 | Rolling chassis integration | D-INT-1 closed, wheel corners assembled | Closed | Repeatable drive, stop, and service checks complete | Mobility Lead |
| D-INT-3 | Excavation and hopper integration | D-INT-2 closed, hopper assembly installed | Closed | Dig, retain, and dump thread demonstrated | Excavation Lead |
| D-INT-4 | Compute and autonomy integration | D-INT-3 closed, released compute image available | Closed with constraints | Mission manager, UI, and supervised autonomy thread work on rover | Autonomy Lead |
| D-INT-5 | Full mission rehearsal | D-INT-4 closed, operator manuals and support gear ready | Closed with constraints | End-to-end UCF-style and KSC-style run, recovery, and post-run service completed | Systems Lead |

## 3. Article and configuration control
| Article or configuration | Why it matters | Current release status | Owner |
| --- | --- | --- | --- |
| LM25-AB1 as-built rover | Primary integrated article | Accepted for ORR and FRR prep | Systems Lead |
| Node firmware v1.0.1 | Safe-state and telemetry behavior depends on it | Released | Electrical Lead |
| Compute image C-OPS-2 | Operator UI and mission thread behavior depend on it | Released | Autonomy Lead |
| Procedure pack D-01 | Controls field execution, Comm Check, and logging | Released | Test Lead |

## 4. Active blockers, anomalies, and constraints
| Item | Impacted stage | Current disposition path | Owner |
| --- | --- | --- | --- |
| Battery temperature rise during repeated hot-lap digging | D-INT-5 | Managed through cooldown constraint and monitoring | Electrical Lead |
| Dust-induced localization drift in reduced contrast | D-INT-5 | Managed through manual handoff rule | Autonomy Lead |

## 5. Daily or weekly decision log
| Date | Decision or change | Why it was made | Approval authority |
| --- | --- | --- | --- |
| 2026-02-26 | Added wheel-harness abrasion guard bracket to all corners | Prevented repeat rubbing seen in endurance run | Systems Lead |
| 2026-02-28 | Froze node firmware at v1.0.1 for readiness reviews | Preserved test repeatability | Systems Lead and Electrical Lead |
| 2026-05-04 | Carried thermal cooldown rule into ORR package | Protected battery margin in hot conditions | PM and Safety Lead |

## 6. Remaining exit criteria before operational readiness
| Criterion | Why it remains open | Planned closure | Owner |
| --- | --- | --- | --- |
| Final UCF or KSC site radio noise check | Venue conditions not yet available on campus | At venue setup | Autonomy Lead |
| Final trailer tie-down walk-through | Depends on final transport loadout | Before departure | Operations Lead |