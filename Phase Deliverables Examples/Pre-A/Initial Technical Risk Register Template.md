# Initial Technical Risk Register Example

## Use
Capture the earliest technical risks in a form that is clear, fact-based, and actionable.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team |
| Later phases | Systems and PM with IPT risk owners |

## NASA basis
- Handbook Section 3.3 calls for identifying initial technical risks.
- Handbook technical risk management process in Chapter 6.

## Risk statement format
Given that condition, there is a possibility of departure adversely impacting asset, which can result in consequence.

## Risk table
| Risk ID | Risk statement | Likelihood | Impact | Primary asset affected | Trigger | Mitigation direction | Fallback or descope | Owner |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-1 | Given that the custom Ethernet node network has not yet been proven in a noisy integrated rover environment, there is a possibility of command or telemetry instability adversely impacting mobility and excavation control, which can result in loss of mission performance. | Medium | High | Mobility and controls | Lost heartbeats, stale commands, or bus resets during integrated tests | Bench EMI testing, heartbeat monitoring, timeout-safe interfaces | Replace custom switching elements with simpler commercial networking hardware | Electrical Lead |
| R-2 | Given that the spoke-and-grouser wheel is lightweight but lightly validated, there is a possibility of wheel structural degradation or soil packing adversely impacting mobility, which can result in immobilization or reduced haul capacity. | Medium | High | Mobility | Loose spokes, bent sheet rim, or severe slip in soil-box tests | Endurance testing, grouser geometry refinement, serviceable wheel modules | Switch to heavier but simpler solid wheel concept | Mobility Lead |
| R-3 | Given that excavation and dump motions depend on linear actuators near their load and duty-cycle limits, there is a possibility of stall or overheating adversely impacting the dig and dump cycle, which can result in reduced scoring throughput. | Medium | High | Excavation subsystem | Current spikes, slow cycle time, actuator thermal alarms | Duty-cycle testing, mechanical advantage changes, current limiting | Reduce bucket fill target or simplify dig sequence | Excavation Lead |
| R-4 | Given that the rover depends on custom battery packs and distribution hardware, there is a possibility of thermal, wiring, or protection faults adversely impacting safety and endurance, which can result in test stoppage or disqualification. | Low | High | Power system | Pack overtemperature, connector heating, or fuse nuisance trips | Thermal characterization, fuse coordination, service disconnect design | Reduce peak load profile or adopt simpler pack topology | Electrical Lead |
| R-5 | Given that autonomy scoring depends on repeatable localization and path execution, there is a possibility of state-estimation drift or perception loss adversely impacting autonomous mission completion, which can result in lost autonomy points and operator burden. | Medium | Medium | Autonomy stack | Divergent localization, repeated recovery requests, poor dump alignment | Mock-field testing, conservative autonomy scope, operator handoff plan | Reduce autonomy scope to outbound and return only | Autonomy Lead |
| R-6 | Given that the guidebook requires IEEE 802.11 communications, average bandwidth discipline, and a successful Comm Check, there is a possibility that the team will over-build the camera or operator-station concept, adversely impacting inspection closure and scoring readiness, which can result in a field-legal rover that is not competition-ready. | Medium | Medium | Operator interface and operations | Excessive bandwidth in rehearsal, unclear camera trade, or failed wireless setup | Early bandwidth accounting, reduced camera posture, Comm Check rehearsal | Freeze a minimal camera set and rely on stronger telemetry | Systems Lead |

## Supporting notes
| Risk ID | Evidence for condition | Key unknowns | When to review next |
| --- | --- | --- | --- |
| R-1 | Stable node-to-node bench control has been shown, but no full integrated noise test exists yet. | EMI sensitivity, harness grounding, node recovery logic | At first integrated electronics bench |
| R-2 | Small soil-box trials are promising, but no long-run durability data exists. | Wear-out rate, spoke retention, soil shedding | After 50 m endurance traverse test |
| R-3 | Linkage geometry is understood, but actuator temperature and stall margin are not. | Sustained load, debris ingestion, cycle time | After excavator bench rig test |
| R-4 | Pack topology and protection concept exist on paper only. | Cell thermal rise, current peaks, connector choices | After pack prototype bring-up |
| R-5 | ROS mission logic exists, but field-grade localization is still immature. | Sensor mix, lighting sensitivity, degraded-mode logic | After first half-field autonomy rehearsal |
| R-6 | Initial operator-station ideas still assume generous visibility aids. | Camera count, bandwidth margin, Comm Check readiness | After first communications dry run |

## Color logic for student-team use
| Color | Meaning |
| --- | --- |
| Red | Threatens mission success or safety unless actively retired |
| Yellow | Important but manageable with planned work |
| Green | Visible and tracked, but currently acceptable |