# Technology Readiness Assessment Example

## Use
Assess the maturity of critical technologies, including modified heritage components used in a new context.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team |
| Later phases | Systems and PM with relevant IPTs |

## NASA basis
- Handbook Appendix G.
- Table G.1-1 requires an initial TRA to support transition out of Pre-A.

## Tailoring note for Lunabotics
Count a part as a technology concern if the team is using it outside its proven environment, duty cycle, integration context, or control strategy. The guidebook also matters here because modified heritage hardware has to survive BP-1 dust, operate without GPS-style shortcuts, and support a legal hands-free autonomy claim plus compliant communications.

## 1. Assessment context
| Field | Value |
| --- | --- |
| Project | LunaMiner 2025 Example Rover |
| Date | 2025-10-18 |
| Assessors | Systems Lead, Electrical Lead, Autonomy Lead |
| Reviewers | PM, Safety Lead, faculty advisor |

## 2. Critical technology list
| Tech ID | System or subsystem | Technology or heritage item | Why it is critical |
| --- | --- | --- | --- |
| T-1 | Controls network | Custom CH32V Ethernet interface board | Core command and telemetry path |
| T-2 | Low-level software | Custom ROS-to-Ethernet controller package | Needed to bridge autonomy stack to rover hardware for hands-free mission segments |
| T-3 | Mobility | Bike-spoke sheet-metal-grouser wheel module | Defines traction, mass, and serviceability |
| T-4 | Excavation and dump | Linear actuator based loader and hopper tip system | Directly controls throughput and dump success |
| T-5 | Power | Custom Li-ion battery pack and distribution block | Enables endurance and safe electrical operation for a full official run |

## 3. Current maturity assessment
| Tech ID | Current evidence | Environment demonstrated in | Current TRL estimate | Confidence | Gap to needed maturity |
| --- | --- | --- | --- | --- | --- |
| T-1 | Stable lab command and telemetry loop | Electronics bench only | 4 | Medium | Needs integrated EMI and fault recovery evidence |
| T-2 | Partial ROS integration with bench devices | Software bench and replay only | 3 | Medium | Needs closed-loop rover hardware demonstration |
| T-3 | Short soil-box traction tests and prototype assembly | Small-scale soil box | 4 | Medium | Needs endurance and wear data |
| T-4 | Linkage sizing and unloaded motion tests | Bench prototype | 4 | Medium | Needs loaded cycle and dump repeatability evidence |
| T-5 | Pack concept, cell trade, protection sketch | Paper design and parts review | 3 | Low-medium | Needs prototype thermal and protection test data |

## 4. Advancement degree of difficulty notes
| Tech ID | Main challenge to mature | Integration difficulty | Test difficulty | Schedule risk |
| --- | --- | --- | --- | --- |
| T-1 | Noise tolerance and deterministic recovery | Medium | Medium | Medium |
| T-2 | Stable timing between ROS and custom hardware | High | Medium | Medium-high |
| T-3 | Durability in abrasive simulant | Medium | Medium | Medium |
| T-4 | Force margin and thermal behavior | Medium | Medium | Medium |
| T-5 | Safe assembly, thermal rise, and protection tuning | High | High | High |

## 5. Evidence log
| Tech ID | Test, prototype, paper, or operational evidence | Link or reference | Owner |
| --- | --- | --- | --- |
| T-1 | Node-to-node Ethernet heartbeat and command log | Bench test log set A | Electrical Lead |
| T-2 | ROS topic bridge prototype and replay notes | Autonomy integration notebook | Autonomy Lead |
| T-3 | Soil-box traverse video and wheel inspection photos | Mobility test batch 1 | Mobility Lead |
| T-4 | Excavation CAD, actuator sizing sheet, linkage mock-up | Excavation concept packet | Excavation Lead |
| T-5 | Cell trade matrix and pack protection sketch | Power concept review | Electrical Lead |

## 6. Recommendations
| Tech ID | Recommendation | Go or watch item | Required follow-on |
| --- | --- | --- | --- |
| T-1 | Carry into Phase A with explicit integration test plan | Watch item | Perform integrated network fault testing |
| T-2 | Carry into Phase A with narrowed autonomy scope | Watch item | Demonstrate one full mission thread on hardware |
| T-3 | Carry into Phase A if endurance test passes | Watch item | Run durability and serviceability drill |
| T-4 | Carry into Phase A with actuator duty-cycle closure | Watch item | Loaded cycle and dump tests |
| T-5 | Carry into Phase A only with strong safety review attention | Go with actions | Prototype pack thermal and protection tests plus representative run-length proof |