# Operations Handbook Example

## Use
Baseline the field execution handbook for crew flow, contingencies, operational constraints, and data handling.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Test, Operations, and Safety with Systems |
| Later phases | Operations crew with Systems support |

## NASA basis
- Handbook Section 3.7 calls for an operations handbook to be prepared and baselined.
- Phase D also includes contingency planning, data validation, and confirmation that support elements are ready.

## 1. Mission or competition timeline
| Time block | Activity | Lead |
| --- | --- | --- |
| T-60 to T-30 | Pit setup, charger check, rover walkdown | Operations Lead |
| T-30 to T-10 | Startup, telemetry validation, Comm Check posture confirmation, final briefing | Systems Lead |
| T-10 to T+0 | Field transfer, PPE confirmation, and final go decision | PM |
| Run window | Mission execution and anomaly logging | Driver and Systems observer |
| Post-run | Safeing, cooldown, maintenance checks | Safety Lead |

## 2. Crew assignments and authority
| Role | Responsibility | Backup |
| --- | --- | --- |
| Driver | Motion and excavation command | Mobility Lead |
| Safety operator | Stop authority and crew safety | Test Lead |
| Systems observer | Telemetry and anomaly logging | Autonomy Lead |
| Pit maintainer | Service and quick-turn repairs | Electrical Lead |
| Communications observer | Camera configuration and bandwidth discipline | Systems Lead |

## 3. Field, pit, and support flow
The rover moves from trailer to pit, completes its walkdown and startup checklist, transitions to field staging only after telemetry, safety, and communications checks pass, then returns to pit for safeing, cooldown, and inspection before any maintenance begins. The field flow assumes the guidebook's actual sequence: queue entry, hands-free autonomy callout if claimed, execution through the Obstacle and Excavation Zones, legal dump placement in the Construction Zone, and immediate post-run cleanup.

## 4. Contingency playbooks
| Contingency | Immediate action | Decision authority |
| --- | --- | --- |
| Autonomy drift or lost confidence | Hand over to manual control | Driver |
| Power-system caution | End run and return to pit | Safety operator |
| Wheel-corner fault | Safe rover and assess pit repair | PM with Systems Lead |
| 5-minute inactivity threat | Force immediate recovery or abort decision | PM with Driver |

## 5. Data, logging, and report flow
| Data product | Why it matters | Responsible role |
| --- | --- | --- |
| Telemetry log | Supports anomaly triage | Systems observer |
| Driver debrief note | Captures operator perspective | Driver |
| Post-run maintenance record | Preserves readiness evidence | Pit maintainer |
| Judge-readback and run-result note | Preserves volumetric berm and run outcome context | Systems observer |