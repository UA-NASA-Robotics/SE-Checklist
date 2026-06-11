# Concept of Operations Example

## Use
Describe how the robot will be used across nominal and off-nominal scenarios without locking the team into an implementation too early.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team |
| Later phases | Systems and PM plus Test, Operations, and Safety |

## NASA basis
- Handbook Section 3.3.
- Handbook Section 4.1.1.2.4.
- Handbook Appendix S is referenced by the handbook as a possible ConOps outline.

## Tailoring note for Lunabotics
Think in guidebook phases: safety and communications inspection, setup, start in a randomly assigned pose, traverse through the Obstacle Zone, excavate in the Excavation Zone, place material in the Construction Zone target area, recover from faults without violating autonomy rules, repair in the pits, and close out after UCF or KSC operations.

## Document info
| Field | Value |
| --- | --- |
| Project | LunaMiner 2025 Example Rover |
| Version | 0.6 |
| Date | 2025-10-10 |
| Owner | Systems Lead |

## 1. Mission summary
The robot starts from a randomly assigned starting position and heading, traverses through the Obstacle Zone to the Excavation Zone, collects BP-1 simulant with a front-loaded excavation mechanism, stores material in an onboard dump-style hopper, returns to the Construction Zone target area, and dumps material while maximizing autonomy points, preserving a supervised manual recovery path, and staying within guidebook rules on bandwidth, safety, and regolith transfer.

## 2. Operating phases
| Phase | Objective | Human role | Robot role | Entry and exit conditions |
| --- | --- | --- | --- | --- |
| Inspection and setup | Pass guidebook safety and communications checks and prepare for run | Present E-stop, lifting points, power meter, comm configuration, arm systems, select mission | Report health, remain safe and stationary | Entry: robot powered off in pit; Exit: cleared for run |
| Start and deploy | Begin mission cleanly from the assigned starting pose | Arm autonomy, supervise launch, hold manual override | Transition to start state, confirm ready status | Entry: field authority permits start; Exit: rover leaves Starting Zone |
| Traverse to Excavation Zone | Reach excavation area quickly and repeatably through the obstacle field | Supervise only unless recovery is needed | Navigate waypoint path through the Obstacle Zone and avoid penalties | Entry: start command; Exit: aligned at dig pose |
| Excavation and loading | Acquire simulant into hopper | Approve dig cycle or intervene if stuck | Drive excavation mechanism, monitor fill and traction | Entry: dig pose reached; Exit: hopper meets target load or timeout |
| Return and align to dump | Deliver payload to the legal construction target | Supervise and take over if localization degrades | Return to Construction Zone and align to deposition geometry | Entry: payload acquired; Exit: dump alignment reached |
| Dump and clear | Deposit material cleanly | Approve dump sequence and verify clear path | Tip hopper, confirm empty state, back clear | Entry: dump alignment valid; Exit: hopper down and rover clear |
| Recovery and shutdown | Safely stop or continue after anomaly without violating guidebook timing rules | Trigger E-stop, manual drive, or shutdown as needed | Enter safe state or accept teleop recovery | Entry: completion or anomaly; Exit: robot safe |

## 3. Nominal scenarios
| Scenario ID | Scenario description | Trigger | Expected behavior | Success indicators |
| --- | --- | --- | --- | --- |
| N-1 | Fully autonomous outbound traverse | Run starts and field pose is valid | Rover follows stored path from the Starting Zone through the Obstacle Zone to the Excavation Zone | Reaches dig pose with no manual driving |
| N-2 | Supervised excavation cycle | Operator arms dig sequence at mining pose | Front loader fills hopper while rover maintains traction | Material is transferred into hopper without stall |
| N-3 | Autonomous return and dump alignment | Hopper fill threshold reached | Rover returns to the Construction Zone and aligns to the legal target area | Arrives aligned and ready to dump |
| N-4 | Controlled dump cycle | Dump command issued in valid dump pose | Hopper tips, deposits material, returns to travel position | Material leaves hopper and rover clears bin safely |

## 4. Off-nominal scenarios
| Scenario ID | Failure or degraded mode | Trigger | Expected safe response | Recovery method |
| --- | --- | --- | --- | --- |
| O-1 | Wheel slip or partial sinkage | Rover fails to make path progress | Mobility commands back off and safe stop timer starts | Operator switches to teleop recovery or retry routine |
| O-2 | Ethernet peripheral node dropout | Compute loses heartbeat from a wheel or actuator node | Affected function is inhibited and rover enters safe or degraded mode | Reboot node or retreat under limited control |
| O-3 | Linear actuator jam or overload | Current or position threshold exceeded during excavation or dump | Stop actuator motion and hold safe pose | Reverse sequence or manual unload |
| O-4 | Localization confidence collapse | State estimate diverges or camera view is lost | Freeze autonomous advance and request operator action | Teleop handoff or simplified dead-reckon retreat |
| O-5 | Inactivity timeout threat | Rover is not making progress toward motion within the first five minutes | Trigger explicit recovery decision before the run is lost | Manual recovery, reboot, or safe termination |

## 5. Human and system function allocation
| Activity | Human does | Robot does | Notes |
| --- | --- | --- | --- |
| Mission selection | Select plan and arm autonomy | Report readiness state | Human remains authority at start |
| Nominal navigation | Supervise and monitor telemetry | Follow route and hold heading/speed targets | Autonomy focus area |
| Excavation | Approve dig cycle and intervene if needed | Coordinate motion of drive and excavator subsystems | Semi-autonomous in Pre-A concept |
| Safety response | Hit E-stop and command manual override | Enter safe state and remove motion power | Must work even under comm faults |
| Service and reset | Replace modules and re-arm | Run startup checks and publish faults | Maintainability is a design driver |

## 6. Command, data, and interface view
| Interface | Information exchanged | Rate or timing need | External dependency |
| --- | --- | --- | --- |
| Operator station to onboard compute | Mission commands, mode changes, status | Human-in-the-loop, low latency | IEEE 802.11 competition control setup with average bandwidth discipline |
| Onboard compute to Ethernet nodes | Velocity targets, actuator commands, health queries | Deterministic and repeatable | Custom network design |
| Ethernet nodes to ODrives and actuators | Low-level motion and feedback | Fast enough to support smooth mobility and sequencing | Peripheral compatibility |
| Robot to field geometry | Position, heading, excavation alignment, and berm-target alignment | Moderate timing, high repeatability | Localization and sensing in dust, obstacle, and random-start conditions |

## 7. Support strategies
| Area | Needed support |
| --- | --- |
| Fabrication | Sheet-metal bending, wheel spoke assembly, welded brackets, repeatable jigging |
| Test | Simulant box, half-field alignment fixtures, network bench, battery load test setup |
| Competition operations | Spare wheel module, spare controller node, charger, tools, printed procedures, PPE-ready arena kit |
| Maintenance | Fast access to wheel drives, actuator mounts, power distribution, and ethernet harnesses |
| Transport and storage | Secure frame tie-downs, removable battery packs, covered electronics during travel |

## 8. Critical events and staffing
| Event | Why it is critical | Required skill set | Facility or equipment need |
| --- | --- | --- | --- |
| Internal safety and communications inspection | Blocks all powered testing if not passed | Safety, electrical, PM | Inspection checklist, E-stop demo, comm-check setup |
| First integrated dig test | Earliest proof that architecture can move and acquire material | Mobility, excavation, electrical | Simulant test bed |
| First autonomous haul cycle | Main autonomy value proof point under hands-free scoring rules | Autonomy, systems, operations | Marked test field |
| Full mission rehearsal | Best predictor of UCF and KSC readiness | Whole team | Full system, spares, logging setup |

## 9. Assumptions, risks, and follow-on requirements
The scenarios assume the custom Ethernet control network can support reliable command and telemetry exchange within the guidebook communications model, that the wheel concept can generate traction without excessive spoke loosening, and that the dump-style hopper can empty consistently into the legal target area without bulldozing. These walkthroughs imply follow-on requirements for safe-state timing, telemetry visibility, service access, hopper sealing, autonomy attempt discipline, and explicit operator override behavior.