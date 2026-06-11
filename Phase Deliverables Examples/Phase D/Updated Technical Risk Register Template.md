# Updated Technical Risk Register Example

## Use
Update the risk baseline to reflect the actual assembly, integration, test, and field-readiness posture of the rover.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Systems and PM with IPT risk owners |
| Later phases | Systems and PM with affected IPTs |

## NASA basis
- Handbook Section 3.7 calls for risks to be identified and updated during assembly, integration, test, and readiness work.
- Phase D risks should reflect real integrated behavior and operational support limits.

## 1. Scoring rules
Red risks can still block an ORR or FRR decision. Yellow risks are bounded by explicit operating rules or spare posture. Green risks remain visible but are not expected to drive a no-go decision.

## 2. Phase D risk register
| Risk ID | Condition | Consequence | Likelihood | Consequence rating | Exposure color | Trigger | Mitigation event | Backup path | Owner | Planned closure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-D1 | Battery connector temperature rises in repeated hot-lap digging | Could force early run termination | Medium | High | Yellow | Temperature exceeds caution limit | Carry cooldown rule and inspect after each run | Shorten dig window | Electrical Lead | Before first official run |
| R-D2 | Dust and low contrast reduce localization confidence | Could degrade autonomy thread | Medium | Medium | Yellow | Localization confidence flag drops repeatedly | Require supervised autonomy and manual handoff readiness | Run fully manual thread | Autonomy Lead | Fielded as operating constraint |
| R-D3 | Spare node inventory is lost or damaged in transit | Could weaken pit recovery margin | Low | Medium | Yellow | Spare kit unavailable at venue | Verify spare case and transport checklist | Use minimal sensor configuration | Electrical Lead | Before departure |
| R-D4 | Operator-station setup drifts away from the approved reduced-camera posture | Comm Check confidence or scoring posture could degrade | Medium | Medium | Yellow | Extra cameras, unbudgeted telemetry, or inconsistent field setup | Reconfirm approved operator kit before each official run | Remove nonessential operator aids and continue with the reduced set | Systems Lead | Before first official run |

## 3. ORR and FRR or MRR watch-list summary
| Risk ID | Why it matters now | Evidence status | Review point |
| --- | --- | --- | --- |
| R-D1 | Can still affect mission continuity | Bounded by monitoring rule | ORR and FRR |
| R-D2 | Defines the accepted autonomy envelope | Bounded by handoff procedure | ORR and FRR |
| R-D3 | Drives recovery margin in pit operations | Logistics closure pending | FRR |
| R-D4 | Protects the communications posture carried into UCF and KSC | Checklist evidence exists, final crew discipline still matters | ORR and FRR |

## 4. Retired, escalated, or split risks
| Risk ID | Change made | Why it changed | Evidence |
| --- | --- | --- | --- |
| R-C2 | Retired broad controls-network risk | Integrated testing closed core network behavior | D-TEST-04 and D-TEST-11 |
| R-C4 | Split autonomy feasibility risk into operational envelope constraint | Behavior is acceptable inside the approved envelope | Field rehearsal log 3 |