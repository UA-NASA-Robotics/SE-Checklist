# Updated Technical Risk Register Example

## Use
Update the technical risk baseline so it reflects the detailed design, released artifacts, fabrication readiness, and remaining integration uncertainty.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems and PM with IPT risk owners |
| Later phases | Owning IPTs with Systems oversight |

## NASA basis
- Handbook Section 3.6 calls for risks to be identified and updated during final design and fabrication.
- Detailed design and fabrication planning introduce new risks even when architecture-level uncertainty is lower.

## 1. Scoring rules
Red risks are issues that can still block CDR or create immediate build or integration failure. Yellow risks are important but bounded if release actions and procedures close on time. Green items remain visible but are not currently expected to disrupt the released product baseline.

## 2. Phase C risk register
| Risk ID | Condition | Consequence | Likelihood | Consequence rating | Exposure color | Trigger | Mitigation event | Backup path | Owner | Planned closure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-1 | Final wheel reinforcement note is not yet closed on the released wheel design | Fabrication could start on a wheel variant with inadequate endurance margin | Medium | High | Red | Endurance run shows unacceptable wear or note remains open at CDR | Close final endurance campaign and release note | Delay wheel fabrication start by one cycle | Mobility Lead | Before CDR |
| R-2 | Full harness stress and fault behavior on the released node network is not yet fully closed | Integration could reveal control instability after release | Medium | High | Red | Unexpected stale status, node reset, or timing fault | Run released-harness fault campaign | Reduce network scope for affected peripheral | Electrical Lead | Before SIR |
| R-3 | Battery enclosure and connector strain relief details are not yet fully signed off | Safety and thermal margin could be weaker than intended | Low | High | Yellow | Elevated temperature or fit issue during final bench check | Close enclosure fit and thermal sign-off | Restrict duty profile and rework enclosure detail | Electrical Lead | Before CDR |
| R-4 | Final localization fallback parameters depend on one more field rehearsal | Operator recovery burden may be higher than planned | Medium | Medium | Yellow | Repeated manual takeover in degraded scenario | Run final field rehearsal and freeze parameters | Narrow autonomy scope further | Autonomy Lead | Before SIR |
| R-5 | Procedure discipline may not match release discipline across the whole team | Integration or pit operations may use stale steps | Medium | Medium | Yellow | Procedure deviations or undocumented workarounds | Qualify core crew and require signed release pack usage | Freeze integration access to trained crew only | Test Lead | Before SIR |
| R-6 | Final operator-station configuration may drift away from the approved reduced-camera posture | Comm Check or field-readiness confidence could erode before integration closes | Medium | Medium | Yellow | Added cameras, unbudgeted telemetry, or unclear field procedures | Freeze the approved operator-station set and rehearse it explicitly | Remove nonessential operator aids before SIR | Systems Lead | Before SIR |

## 3. CDR and SIR watch-list summary
| Risk ID | Why it matters now | Evidence status | Review point |
| --- | --- | --- | --- |
| R-1 | It directly controls whether build starts on the right wheel design | Nearly closed, awaiting final wear run | CDR |
| R-2 | It is the last major controls-network confidence gap before integration | Bench evidence strong, full harness evidence still maturing | SIR |
| R-3 | It drives safety closure and release confidence | Mostly closed, final note open | CDR |
| R-6 | It controls whether the released field concept remains guidebook-compliant | Initial plan credible, explicit rehearsal still pending | SIR |

## 4. Recently retired, downgraded, or split risks
| Risk ID | Change made | Why it changed | Evidence |
| --- | --- | --- | --- |
| R-X5 | Generic hopper feasibility risk retired | Released geometry and dump tests closed the architecture question | Excavation build review |
| R-X6 | Broad autonomy feasibility risk downgraded to localization fallback watch item | Core mission thread is now stable on released software | Rehearsal set 4 |