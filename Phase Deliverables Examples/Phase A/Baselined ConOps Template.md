# Baselined ConOps Example

## Use
Mature the Pre-A concept of operations into a baselined Phase A operational concept for the selected robot architecture.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM plus Test, Operations, and Safety |
| Later phases | Operations lead with Systems and PM control of the baseline |

## NASA basis
- Handbook Section 3.4 calls for a baseline mission concept in Phase A.
- Handbook Section 4.1 uses the ConOps to shape requirements and architecture.
- Handbook life-cycle maturity tables show the concept definition becoming baselined in Phase A.

## 1. Document info
| Field | Value |
| --- | --- |
| Project | LunaMiner 2025 Example Rover |
| Version | 1.0 |
| Date | 2025-11-22 |
| Owner | Systems Lead |

## 2. Operational phases and modes
| Phase or mode | Trigger | What happens | Primary operators or automated agents | Success criteria |
| --- | --- | --- | --- | --- |
| Startup and inspection mode | Power-on and field inspection | Robot performs startup checks, reports health, remains motion-inhibited until armed, and supports safety and communications inspection closure | Operator and systems software | All critical health and inspection checks pass |
| Autonomous outbound mode | Mission start after arming | Rover drives from the randomly assigned start pose through the Obstacle Zone to the Excavation Zone using stored mission path and localization aids | Autonomy stack | Reaches dig pose without manual driving |
| Excavation mode | Rover is in valid mining pose and operator arms dig cycle | Front loader acquires simulant and transfers it into onboard hopper | Excavation sequence with operator supervision | Hopper reaches target fill or timeout ends safely |
| Autonomous return mode | Hopper is filled or mission timer demands return | Rover exits the Excavation Zone and returns to Construction Zone dump alignment pose | Autonomy stack | Reaches dump alignment repeatably |
| Dump mode | Operator approves dump in valid pose | Hopper tips and returns to travel position | Excavation and controls stack | Material is deposited into the legal target area and mechanism re-homes |
| Recovery mode | Fault, localization loss, or mission interruption | Robot enters safe or degraded state and accepts teleop or shutdown | Operator and safe-state logic | Robot stops or recovers without unsafe motion |

## 3. Nominal end-to-end scenarios
| Scenario ID | Scenario summary | Major steps | Required interfaces | Evidence or source |
| --- | --- | --- | --- | --- |
| NOM-1 | Autonomous outbound and alignment | Arm mission, leave the randomly assigned start pose, follow path through the Obstacle Zone, settle at dig pose | Operator station, localization sensors, compute, wheel network | Mock-field autonomy test |
| NOM-2 | Supervised dig and load | Operator arms dig cycle, loader engages, hopper fills, actuator limits monitored | Excavator actuators, wheel control, hopper sensors or estimates | Dig rig and integrated test |
| NOM-3 | Autonomous return and dump alignment | Exit mining pose, return on planned route, align to Construction Zone target geometry | Compute, localization, wheel network | Integrated mission rehearsal |
| NOM-4 | Controlled dump and clear | Dump command, hopper tip, clear target zone, re-home for travel | Hopper actuator, frame, operator oversight | Dump fixture test |

## 4. Off-nominal and contingency scenarios
| Scenario ID | Trigger or failure | Expected response | Human role | Recovery or safe-state logic |
| --- | --- | --- | --- | --- |
| OFF-1 | Loss of Ethernet node heartbeat | Inhibit affected subsystem and stop if safe motion cannot be guaranteed | Operator decides recovery or shutdown | Timeout to safe-state within command-loss window |
| OFF-2 | Excavator jam or overload | Stop actuator motion and hold position | Operator reverses or aborts cycle | Current and position limits prevent damage |
| OFF-3 | Localization degradation during autonomous mode | Pause autonomous advance and request operator action | Operator takes supervised control | Mode handoff to teleop or simplified retreat |
| OFF-4 | Battery or power protection fault | Remove motion power and preserve critical telemetry if possible | Operator shuts down and safes robot | Safe-state and isolation procedures executed |
| OFF-5 | Average bandwidth or comm-check noncompliance | Disable nonessential camera use and fall back to the approved communications posture | Operator and systems lead adjust settings | Mission proceeds only inside the compliant comms configuration |

## 5. Human roles, staffing, and training assumptions
| Role | Responsibility in operations | Training or certification need | Notes |
| --- | --- | --- | --- |
| Field operator | Arm mission, supervise autonomy, command recovery | Internal drive team qualification | Maintains final authority over mission mode changes |
| Safety operator | E-stop access and inspection compliance | Safety drill completion | Must always have clear access to controls |
| Pit maintainer | Quick service on wheel, node, actuator, and power modules | Module swap practice | Supports turnaround between tests |
| Autonomy support | Log review, route updates, sensor checks, autonomy-attempt callouts | ROS deployment and log training | Not required on field if mission is stable |

## 6. Command, data, and support environment
The command path runs from the operator station to the onboard ROS compute stack and then across the custom Ethernet node network to wheel and actuator controllers. Health and state telemetry flows back over the same network and is displayed to the operator at the station. The support environment includes a charger and battery-safe pit area, spare wheel modules, spare CH32V node boards, actuator spares, and a repeatable test field with marked obstacle, excavation, and construction-zone target poses. The guidebook communications model is assumed from this phase onward, so the team intentionally limits situational-awareness cameras and treats IEEE 802.11 bandwidth discipline as part of the baselined concept.

## 7. Baseline changes from Pre-A
| Change | Why it changed | Impact on requirements or architecture |
| --- | --- | --- |
| Excavation remained supervised rather than fully autonomous | Risk reduction for first scoring baseline | Keeps autonomy scope credible and lowers perception burden |
| Dump sequence was frozen as a controlled single motion rather than adaptive discharge | Simpler mechanism and clearer verification path | Simplifies hopper and actuator interfaces |
| Custom Ethernet network was retained only for low-level supervisory control, not high-bandwidth sensing | Better separation of timing-critical and non-critical data | Clarifies architecture seams and interface register |

## 8. Open follow-ons for Phase B
| Item | Why it can wait | Owner | Planned closure |
| --- | --- | --- | --- |
| Full dust-sealing validation for electronics enclosures | Needs build-representative hardware | Electrical Lead | Early Phase B |
| Final localization sensor redundancy decision | Depends on field data from baseline sensor set | Autonomy Lead | Early Phase B |
| Hopper bridging mitigation refinement | Needs longer-duration integrated dig testing | Excavation Lead | Mid Phase B |
| Final UCF versus KSC target-area geometry assumptions | Needs latest venue drawings and guidebook updates | Systems Lead | Early Phase B |