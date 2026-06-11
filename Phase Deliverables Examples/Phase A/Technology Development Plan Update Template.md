# Technology Development Plan Update Example

## Use
Focus technology maturation work on the remaining gaps that could block Phase B preliminary design.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM with provisional technology leads |
| Later phases | Owning IPTs |

## NASA basis
- Handbook Section 3.4 calls for the project to begin or assume responsibility for needed technology development in Phase A.
- Appendix G treats the maturation plan as distinct from the assessment of current readiness.

## 1. Objective and success thresholds
The team needs enough maturity by early Phase B to proceed with subsystem preliminary design without expecting a late architecture pivot. Success means the remaining watch-item technologies have clear evidence, explicit design margins, and credible fallback paths. For this example, maturity also has to be good enough to support the guidebook mission flow, communications posture, and the required submission set.

## 2. Development plan
| Technology | Current maturity | Target maturity | Planned work | Metric or evidence | Exit criteria | Fallback or descope path | Owner | Planned date |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CH32V Ethernet node network | Moderate bench maturity | Integrated subsystem-ready maturity | EMI-aware harness build, fault-injection testing, watchdog review | Stable integrated command and recovery logs | Pass integrated control bench with induced faults | Move selected peripherals to simpler interface path | Electrical Lead | 2026-01-20 |
| Spoke-and-grouser wheel module | Moderate | Preliminary design-ready | Abrasive endurance runs, spoke retention update, service drill | 100 m cumulative traverse and fast swap demo | No structural failure and acceptable wear trend | Reinforced wheel redesign | Mobility Lead | 2026-01-18 |
| Linear actuator dig and dump system | Moderate | Preliminary design-ready | Extended load-cycle testing and debris exposure | Stable cycle time and temperature margin | 50 loaded cycles without forced shutdown | Reduce bucket fill or redesign linkage | Excavation Lead | 2026-01-22 |
| Custom Li-ion pack and distribution | Moderate | Preliminary design-ready | Mixed-load power test, connector heating study, service disconnect drill | Thermal and current logs in representative mission profile | Full run plus reserve margin demonstrated safely | Lower peak draw or reconfigure pack topology | Electrical Lead | 2026-01-25 |
| ROS-to-Ethernet mission stack | Moderate | Mission-thread ready | Repeat half-field mission rehearsals and operator handoff drills | Repeatable autonomous cycle completion rate | 4 of 5 representative runs succeed with bounded recovery time | Reduce autonomy scope | Autonomy Lead | 2026-01-21 |

## 3. Dependencies and resources
| Dependency or resource | Why it matters | Owner | Risk if unavailable |
| --- | --- | --- | --- |
| Full harness prototype | Needed to close network and power realism | Electrical Lead | Control risk evidence stays artificial |
| Simulant endurance test area | Needed for wheel and excavation maturity | Test Lead | Mobility and dump risks remain weakly bounded |
| Spare actuators and wheel parts | Needed to test near-failure modes safely | PM | Schedule slips after first hardware failures |
| Battery-safe instrumentation | Needed for representative power proof | Electrical Lead | Safety case remains incomplete |
| Mock Comm Check and zone-marked rehearsal field | Needed to mature the operator station and field procedures | Systems Lead | Communications and legal-dump risks remain weakly bounded |

## 4. Stop or go decisions
| Decision point | What is reviewed | Decision authority | Notes |
| --- | --- | --- | --- |
| Controls network freeze | Integrated node network stability and recovery evidence | Systems Lead and Electrical Lead | If not passed, simplify selected interfaces |
| Wheel concept freeze | Endurance and swap evidence | Systems Lead and Mobility Lead | If not passed, reinforce or replace wheel concept |
| Autonomy scope freeze | Rehearsal success rate and recovery burden | PM and Autonomy Lead | Score ambition should not outrun field reliability |
| Operator-station communications freeze | Camera, telemetry, and wireless posture | PM and Systems Lead | If not passed, freeze a reduced camera set and simplify the field concept |