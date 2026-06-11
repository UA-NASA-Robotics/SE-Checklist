# Analysis of Alternatives Example

## Use
Compare major concept options before the team commits to one architecture.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team |
| Later phases | Systems and PM with affected IPTs |

## NASA basis
- Handbook Section 3.3 calls for trade-offs and analyses of alternatives.
- Handbook Section 6.8 defines the decision analysis report contents.
- Handbook design guidance emphasizes that trade studies should precede design commitments.

## Tailoring note for Lunabotics
Use this for decisions that change system architecture, not for ordinary part selection. Examples: drivetrain concept, excavation concept, autonomy approach, power architecture, sensor suite, and communication strategy. The guidebook matters here because the architecture must excavate and carry BP-1 simulant into a legal berm target area, survive dust, stay inside mass and volume limits, and preserve a credible path to hands-free autonomy points.

## Document info
| Field | Value |
| --- | --- |
| Decision title | Select baseline Lunabotics rover architecture |
| Date | 2025-10-12 |
| Decision owner | Systems Lead |
| Contributors | PM, Mobility Lead, Excavation Lead, Electrical Lead, Autonomy Lead, Safety Lead |

## 1. Decision statement
The team must choose one rover architecture to carry into Phase A. The decision is needed now because structure, controls, packaging, battery sizing, communications design, and autonomy development all depend on whether the rover is tracked, 4-wheel, or 6-wheel and whether it uses a front loader, trencher, or bucket-drum excavation concept. The selected architecture also has to satisfy guidebook realities such as regolith transfer instead of bulldozing, dust tolerance, inspection closure, and eventual qualification at UCF before KSC finals.

## 2. Alternatives considered
| Alternative ID | Description | Included in final comparison | Reason if screened out early |
| --- | --- | --- | --- |
| A | 4-wheel front loader with onboard dump-style hopper, custom Ethernet control, ROS autonomy | Yes |  |
| B | Tracked conveyor or trencher rover with rear bin and mostly commercial motor controls | Yes |  |
| C | 6-wheel skid-steer rover with bucket drum and mixed commercial control electronics | Yes |  |
| D | 4-wheel auger intake rover with passive storage bin | No | Early packaging study showed poor geometry and high clogging risk |

## 3. Evaluation criteria
| Criterion | Why it matters | Weight | How it will be judged |
| --- | --- | --- | --- |
| Scoring potential | Payload moved into the legal target area per run remains the core mission metric | 25 | Payload path, cycle time, expected berm throughput |
| Autonomy compatibility | Team wants to score hands-free autonomy without overreaching | 20 | Simplicity of navigation, repeatable dig and dump poses, recovery from random starts |
| Manufacturability | Student build limits must be respected | 15 | Required tooling, tolerance sensitivity, number of unique parts |
| Reliability and maintainability | Competition success depends on repeatable fielding | 15 | Ease of service, likely failure points, subsystem access |
| Power and packaging efficiency | Poor packaging or energy use will collapse the design | 15 | Volume claim, center of mass, expected power draw, mass efficiency |
| Schedule risk | The concept must close within one season | 10 | Novelty burden, integration complexity, supplier dependence |

## 4. Evidence base
| Evidence item | Method | Owner | Confidence level |
| --- | --- | --- | --- |
| 2D layout and packaging studies | CAD | Systems Lead | Medium |
| Mobility and traction spreadsheet | Analysis | Mobility Lead | Medium |
| Excavation mock-up and fill path sketch | Bench demo | Excavation Lead | Medium |
| Ethernet control bench loop | Prototype and logging | Electrical Lead | Medium |
| ROS mission flow dry run | Simulation and test scripts | Autonomy Lead | Medium |
| Guidebook compliance screen | Rule and scoring review | PM and Systems Lead | High |
| Mentor manufacturability review | Review meeting | Manufacturing mentor | High |

## 5. Comparison matrix
| Alternative | Technical performance | Cost | Schedule | Risk | Manufacturability | Operations impact | Total rationale |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | Strong expected traverse plus acceptable excavation throughput | Medium | Medium | Medium | Good for sheet-metal student build | Good service access, hopper containment, and autonomy-friendly pathing | Best balance across scoring, autonomy, and buildability |
| B | Strong continuous excavation potential but weak turning and dump simplicity | Medium-high | High | High | Harder track and conveyor build | Harder to recover and maintain in field; weaker legal regolith transfer story | Attractive throughput, but integration burden is too high |
| C | Good stability and traction but higher mass and packaging complexity | High | Medium-high | Medium-high | More parts and wheel modules | More difficult software and pit support under mass and bandwidth pressure | Viable, but more subsystem count than team needs |

## 6. Sensitivities and uncertainties
The ranking could change if the 4-wheel spoke-and-grouser wheel concept proves fragile in loose simulant, if the custom Ethernet control hardware cannot demonstrate reliable timing, or if the front-loader plus hopper arrangement shows poor fill efficiency or excessive spill outside the legal target area. The weakest evidence today is long-duration wheel durability, communications robustness, and the final excavation actuator duty cycle.

## 7. Recommended alternative
| Recommended option | Why it wins | Main disadvantages | Required follow-on actions |
| --- | --- | --- | --- |
| Alternative A | It gives the team a credible berm-building scoring path, a clean hands-free autonomy story, manageable student fabrication, and a serviceable integration surface. | It depends on custom electronics, wheel durability, communications discipline, and a hopper transfer path that has not yet been fully proven. | Retire wheel, Ethernet, comm-check, actuator duty-cycle, and hopper dump risks during Phase A entry work. |

## 8. Archive items
- Packaging sketches for alternatives A through D
- Wheel traction spreadsheet and soil-box notes
- Ethernet node bench logs
- Excavation linkage concept sketch and actuator sizing sheet
- Mentor review notes on manufacturability and pit service