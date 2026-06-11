# Preliminary Design Analysis and Trade Log Example

## Use
Archive the analyses, residual trades, and design-selection logic that justify the preliminary design.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Owning IPT leads with Systems and PM |
| Later phases | Owning IPTs |

## NASA basis
- Handbook Section 3.5 calls for analyses of candidate preliminary designs and reporting of results.
- Handbook Section 6.8 still applies during residual design trades, not just early concept selection.

## 1. Analysis and trade scope
Phase B analysis work focuses on residual preliminary-design questions, not re-running the original concept selection. The main areas are wheel reinforcement, excavation actuator thermal margin, network fault recovery behavior, battery thermal performance, localization sensor fallback, and the operator-station posture needed for guidebook-compliant hands-free runs.

## 2. Analysis log
| Analysis ID | Topic | Method | Owner | Key result | Confidence |
| --- | --- | --- | --- | --- | --- |
| A-1 | Wheel corner load and wear trend | Test plus analysis | Mobility Lead | Current concept is credible but reinforcement is still justified | Medium |
| A-2 | Excavation actuator duty cycle | Test plus thermal logging | Excavation Lead | Current actuator choice is acceptable if cycle limits are respected | Medium |
| A-3 | Node network timeout and watchdog behavior | Bench test and fault injection | Electrical Lead | Safe-state path is credible, but full harness coverage is still limited | Medium |
| A-4 | Battery mission load and connector temperature | Analysis plus load test | Electrical Lead | Pack concept meets mission need with watch items on connector heating | Medium |
| A-5 | Localization sensor fallback trade | Replay plus field rehearsal | Autonomy Lead | Current primary sensor path is acceptable, fallback is still open | Medium |
| A-6 | Camera and telemetry budget trade | Analysis plus communications rehearsal | Systems Lead | Reduced camera posture is favored for Comm Check confidence | Medium |

## 3. Residual trade log
| Trade ID | Decision still under evaluation | Options | Decision driver | Planned close date |
| --- | --- | --- | --- | --- |
| T-1 | Final wheel reinforcement pattern | Current spoke-grouser layout vs reinforced rim edge | Durability without mass growth | Before PDR |
| T-2 | Secondary localization aid | Keep current baseline only vs add backup ranging aid | Autonomy robustness vs integration burden | Before PDR rehearsal |
| T-3 | Electronics enclosure cooling approach | Passive venting vs more sealed enclosure with controlled heat path | Reliability vs contamination exposure | Before enclosure release |
| T-4 | Operator-station camera budget | Wider visibility vs reduced camera posture | Comm Check confidence vs situational awareness | Before PDR rehearsal |

## 4. Decision record
| Decision | Why it was made | Evidence references | Downstream impact |
| --- | --- | --- | --- |
| Keep the custom Ethernet supervisory architecture | It still offers better team fit than a late bus swap and now has credible bench evidence | A-3 and prior electrical bench logs | Preserves software and embedded roadmap |
| Keep supervised excavation instead of full excavation autonomy | It protects schedule and keeps PDR focused on a credible system | A-2 and operations rehearsals | Limits autonomy scope but improves field reliability |
| Keep modular wheel-corner packaging | Serviceability evidence remains strong | A-1 and pit swap drill | Supports maintainability requirement |
| Keep a reduced camera posture for the field concept | It best protects bandwidth margin and Comm Check closure | A-6 and communications rehearsal | Constrains operator station growth before PDR |

## 5. Open analytical gaps
| Gap | Why it remains open | Owner | Planned closure |
| --- | --- | --- | --- |
| Long-duration abrasive wheel wear trend | Test hours are not yet complete | Mobility Lead | Before final PDR package |
| Full dust and lighting envelope for localization | Field conditions are still narrow | Autonomy Lead | During expanded rehearsal campaign |