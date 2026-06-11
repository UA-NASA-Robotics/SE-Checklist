# Preliminary Verification and Validation Approach Example

## Use
Define how the team will prove that the concept is feasible during Pre-A and what evidence it expects to collect in Phase A.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team |
| Later phases | Test, Operations, and Safety plus Systems |

## NASA basis
- Handbook Section 3.3 calls for a preliminary verification and validation approach.
- Handbook early-phase validation discussion emphasizes using models, mock-ups, simulation, and other means in Pre-A and Phase A.

## 1. Purpose of early V and V
Before the team commits to the architecture, it must show that the 4-wheel front-loader can move and dig in loose BP-1-like simulant, that the dump-style hopper can discharge reliably into a legal construction target area, that the custom Ethernet control scheme is stable enough for integrated operation, and that the autonomy scope is achievable with the available sensing, field setup, and guidebook communications posture.

## 2. Verification and validation matrix
| Claim, requirement, or MOE | Phase product used | Method | Environment | Planned owner | Evidence expected |
| --- | --- | --- | --- | --- | --- |
| Front-loaded wheel concept can traverse loose simulant | AoA, ConOps | Test | Soil-box and half-field test area | Mobility Lead | Traverse completion, slip observations |
| Excavation concept can move material into hopper | ConOps, proposal | Demo and test | Bench dig rig and simulant box | Excavation Lead | Material transfer and cycle timing |
| Hopper can dump cleanly into scoring zone | ConOps, proposal | Demo | Mock deposition fixture | Excavation Lead | Controlled emptying with limited bridging |
| Custom Ethernet network can support integrated control | Risk register, TDP | Analysis and bench test | Electronics bench | Electrical Lead | Message timing, node recovery, heartbeat logs |
| ROS mission logic can support at least one autonomous scoring cycle | Stakeholder expectations, ConOps | Demo | Mock field with localization aids | Autonomy Lead | Completed route and alignment sequence |
| Battery system can support a nominal run safely | TRA, TDP | Analysis and test | Battery bench with representative loads | Electrical Lead | Thermal and current margin |
| Operator station can stay inside the expected Comm Check and bandwidth posture | Proposal, risk register | Demo and analysis | Bench wireless rehearsal | Systems Lead | Camera and telemetry budget evidence |

## 3. Early prototype and model set
| Item | Why it exists | What decision it informs | Exit condition |
| --- | --- | --- | --- |
| Wheel and soil-box rig | Evaluate traction and wheel durability | Keep or retire the spoke-grouser wheel concept | Repeated traverse without unacceptable damage |
| Excavation linkage rig | Measure actuator load and fill behavior | Confirm front-loader geometry is credible | Dig and unload cycle completes repeatedly |
| Ethernet bench loop | Exercise CH32V nodes and command traffic | Keep or fallback from custom network hardware | Stable command and telemetry under fault injection |
| Autonomy dry-run harness | Replay mission logic against a mock course | Set realistic autonomy scope | One repeatable outbound and return mission thread |
| Battery load model | Estimate energy and thermal needs | Size pack and protections | Pack concept supports nominal run with margin |

## 4. User and operator involvement
Operators, the safety lead, and the faculty advisor will participate in walkthroughs and demos that affect startup, autonomous mode transitions, E-stop behavior, service access, and dump alignment. Their participation is needed to validate that the team is building a robot that can actually be fielded, not just simulated.

## 5. Facilities and instrumentation
| Need | Why it matters | Availability |
| --- | --- | --- |
| Simulant test box | Mobility and excavation proof point | Available on campus |
| Battery bench with current logging | Safe power characterization | Available with mentor oversight |
| Network bench and logic capture | Control-system debugging | Available in electronics lab |
| Half-field alignment fixture | Autonomy route and dump validation | Must be assembled by team |
| Mock wireless and target-area layout | Early guidebook-compliance rehearsal | Must be assembled by team |

## 6. Known blind spots
Pre-A will not prove season-long endurance, dust sealing margin, full integrated autonomy under all lighting conditions, or long-term field maintainability. It also will not close full UCF-versus-KSC venue timing differences or final Comm Check readiness. Those gaps must close in Phase A through repeated integrated tests, better environmental coverage, and explicit service drills.