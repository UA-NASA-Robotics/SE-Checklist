# Updated Technical Risk Register Example

## Use
Mature the early Pre-A technical risks into the Phase A risk baseline for the selected architecture.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM with risk owners |
| Later phases | Owning IPTs with Systems and PM oversight |

## NASA basis
- Handbook Section 3.4 calls for risks to be identified, analyzed, and updated in Phase A.
- Handbook Chapter 6 technical risk management guidance supports clear triggers, mitigations, and monitoring.

## 1. Scoring and color rules
Likelihood and consequence are rated Low, Medium, or High. Exposure color is red for any High-consequence item with Low or higher likelihood, yellow for Medium-consequence items with active mitigations, and green for items that are currently bounded and observed. Color is not static; it must move when evidence changes.

## 2. Phase A risk register
| Risk ID | Condition | Consequence | Likelihood | Consequence rating | Exposure color | Trigger | Mitigation | Backup or descope path | Owner | Status |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-1 | Integrated Ethernet control timing or recovery behavior is unstable under full rover wiring and EMI | Loss of control quality or safe-state nuisance trips during mission execution | Medium | High | Red | Missed heartbeats, stale data, unexplained resets | EMI bench test, wiring rules, watchdog and fault-handling review | Reduce network complexity or swap specific interfaces to a simpler link | Electrical Lead | Open |
| R-2 | Spoke-and-grouser wheels degrade under repeated simulant runs | Mobility loss, increased drag, or unplanned wheel replacement burden | Medium | High | Red | Bent rims, loose spokes, or excessive soil packing | Endurance testing, reinforcement updates, service tool refinement | Use heavier reinforced wheel concept | Mobility Lead | Open |
| R-3 | Excavation and dump actuators run near force or thermal limits | Reduced excavation throughput or dump failure | Medium | High | Red | Current saturation, slow cycle time, thermal derating | Force path refinement, cycle limit monitoring, alternative actuator review | Reduce bucket fill target or simplify dump sequence | Excavation Lead | Open |
| R-4 | Battery pack or distribution block thermal margin is weaker than expected | Unsafe operation or run truncation | Low | High | Yellow | Elevated connector temperature or pack temperature rise | Thermal instrumentation, fuse coordination, pack enclosure review | Reduce peak load demand and reconfigure pack wiring | Electrical Lead | Open |
| R-5 | Localization confidence drops in dusty or low-feature conditions | Autonomous cycle failure and higher operator burden | Medium | Medium | Yellow | Repeated lost pose events or poor dump alignment | Field dataset collection, conservative route design, fallback handoff logic | Reduce autonomy scope to outbound and return only | Autonomy Lead | Open |
| R-6 | Hopper bridging or retained simulant reduces dump completeness | Lower effective payload delivery and time loss | Medium | Medium | Yellow | Material remains after nominal dump motion | Internal geometry tuning, vibration or angle refinement, repeat dump tests | Lower payload target per pass | Excavation Lead | Open |
| R-7 | Wireless configuration, camera count, or telemetry volume exceed guidebook communications limits | Comm Check failure or reduced scoring confidence | Medium | Medium | Yellow | High measured average bandwidth or unstable operator visibility trade | Freeze reduced camera posture, run communications rehearsals, and budget traffic explicitly | Remove nonessential video and rely on simpler status displays | Systems Lead | Open |

## 3. Top risk summary for reviews
| Risk ID | Why it matters now | Evidence that supports the rating | Planned review point |
| --- | --- | --- | --- |
| R-1 | It crosses mobility, excavation, and operator recovery behavior | Good bench behavior exists, but integrated fault tests are incomplete | MDR or SDR |
| R-2 | It can stop the whole mission even if software is perfect | Early soil tests are positive, but endurance evidence is weak | MDR or SDR |
| R-3 | It directly controls payload throughput | Loaded cycle tests show promise but limited duration | SRR follow-up and MDR or SDR |
| R-5 | It determines whether the autonomy value proposition survives real field use | Mock-field demos succeed, but environmental coverage is thin | MDR or SDR |
| R-7 | It determines whether the operator-station concept is truly competition-ready | Initial camera and telemetry concept exists, but rehearsal evidence is thin | MDR or SDR |

## 4. Recently retired or downgraded risks
| Risk ID | What changed | Evidence | Notes |
| --- | --- | --- | --- |
| R-X1 | Risk that tracks might be required for traction was retired | AoA plus early wheel tests showed the 4-wheel concept is credible | Retired after architecture selection |
| R-X2 | Risk that the hopper concept could not physically dump into target geometry was downgraded | Mock dump fixture confirmed basic geometry works | Still tracked as bridging risk under R-6 |