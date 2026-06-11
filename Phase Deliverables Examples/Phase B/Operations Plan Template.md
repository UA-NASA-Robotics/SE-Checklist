# Operations Plan Example

## Use
Translate the mature ConOps into an executable Phase B operations plan that can inform subsystem design, staffing, training, and field-support decisions.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Test, Operations, and Safety plus Systems |
| Later phases | Test, Operations, and Safety |

## NASA basis
- Handbook Section 3.5 calls for operations plans based on the matured ConOps.
- Handbook validation guidance emphasizes checking that design decisions still support the way the system must actually be operated.

## 1. Operating concept summary
The nominal mission remains: arm the rover, perform an autonomous outbound traverse through the Obstacle Zone, execute a supervised excavation sequence in the Excavation Zone, perform an autonomous return and dump alignment in the Construction Zone, dump the payload into the legal target area, and either repeat or safe the robot. Compared with Phase A, this operations plan adds concrete staffing, pit flow, recovery authority, module-swap assumptions, and guidebook-specific event logic so that preliminary design decisions can support real UCF and KSC field execution.

## 2. Mission timeline and staffing
| Mission segment | Objective | Primary operator or automated function | Support roles | Timing or duration assumption |
| --- | --- | --- | --- | --- |
| Pit preparation | Charge, inspect, and stage rover | Pit crew | Safety lead, battery lead | 20 min before field access |
| Safety and communications check | Demonstrate inspection closure and compliant wireless setup | Driver and systems observer | Safety operator, electrical lead | Before field release |
| Field setup and arm | Complete checklist and arm mission | Driver and safety operator | Systems observer | 10 min setup window assumption |
| Autonomous outbound | Reach mining pose without manual drive | Autonomy stack | Driver supervises | 20 to 35 s |
| Excavation and loading | Acquire payload into hopper | Excavation sequence with operator supervision | Systems observer | 45 to 75 s |
| Autonomous return | Return to dump area | Autonomy stack | Driver supervises | 20 to 35 s |
| Dump and clear | Deposit payload and re-home | Dump mechanism and driver approval | Safety operator | 10 to 20 s |
| Recovery or shutdown | Safe, reset, or service robot | Driver and pit crew | Subsystem leads as needed | Variable, but must avoid the 5-minute inactivity loss condition |

## 3. Setup, arming, and shutdown procedures
| Procedure | Responsible role | Entrance conditions | Exit conditions | Notes |
| --- | --- | --- | --- | --- |
| Battery install and health check | Electrical lead | Pack is charged and inspected | Power path is closed and telemetry is nominal | Includes connector temperature spot-check |
| Network and actuator health check | Electrical and excavation leads | Rover powered and safe-motion inhibited | All nodes report ready or degraded state is understood | Uses startup health dashboard |
| Mission arm and start | Driver | Field authority granted and safety operator ready | Mission mode armed and start sequence confirmed | Manual override remains available |
| Guidebook autonomy-attempt announcement | Driver or systems observer | Team is about to claim a hands-free autonomy segment | Attempt is explicitly called before the segment begins | Needed to preserve autonomy scoring logic |
| End-of-run safe and shutdown | Driver and safety operator | Mission complete or aborted | Motion power removed and rover safe for handling | Battery disconnect logged |

## 4. Recovery and contingency operations
| Scenario | Trigger | Planned response | Authority to act | Required tools or support |
| --- | --- | --- | --- | --- |
| Localization loss | State estimate invalid or confidence falls below threshold | Autonomy pauses and driver takes manual control | Driver | Operator station and clear comms |
| CH32V node dropout | Node heartbeat loss or stale feedback | Motion or actuator safe-state, then selective reset if allowed | Driver with electrical lead support | Spare node board and diagnostic cable |
| Wheel module fault | Motor or encoder fault on one corner | Abort run or limp clear if safe, then swap module in pit | Driver and mobility lead | Spare wheel module and pit tools |
| Excavator or hopper jam | Actuator stall or current limit | Reverse sequence if safe, otherwise abort and clear manually in pit | Driver and excavation lead | Manual unload tools |
| Battery thermal concern | Pack temperature or connector heating alarm | Safe immediately and isolate battery | Safety operator and electrical lead | Thermal camera and insulated gloves |
| 5-minute inactivity threat | Rover has not made meaningful motion early in the run | Force immediate recovery or abort decision | Driver with systems observer input | Startup checklist and reboot logic |

## 5. Field-support and maintenance concept
The pit concept is built around modular service. The team carries one spare wheel module, one spare CH32V node board, one spare actuator set for the excavation linkage, battery-safe tools, pre-labeled harness spares, printed startup and shutdown checklists, and the communications-check configuration notes. Logs are downloaded after every serious test run. High-risk faults trigger a subsystem owner sign-off before the rover re-enters the field.

## 6. Training and qualification needs
| Skill or qualification | Who needs it | Why it matters | Planned closure |
| --- | --- | --- | --- |
| Autonomous-to-manual handoff drill | Driver and safety operator | Prevents hesitation during mission faults | Before PDR rehearsal |
| Autonomy-attempt callout discipline | Driver and systems observer | Protects guidebook autonomy scoring credit | Before PDR rehearsal |
| Wheel module swap drill | Mobility and pit crew | Validates serviceability target | Before first integrated endurance test |
| Battery emergency response | Whole pit crew | Battery packs are a dominant safety driver | Before external demonstrations |
| Log capture and anomaly tagging | Systems and autonomy teams | Keeps test evidence reviewable | Before weekly integrated test cadence |

## 7. Operations-driven design issues
| Issue | Why operations exposed it | Affected subsystem | Owner |
| --- | --- | --- | --- |
| Operator station needs clearer mode-state visibility | Recovery decisions happen too quickly for ambiguous UI states | Autonomy and controls | Autonomy Lead |
| Battery disconnect access is still tighter than desired | Fast safeing in the pit should not require panel removal | Power and chassis | Electrical Lead |
| Wheel-side harness access is good for swap time but still exposed to debris | Serviceability and environmental protection are in tension | Mobility and electrical | Mobility Lead |
| Camera and bandwidth budget is not yet frozen | Extra video feeds could hurt scoring and Comm Check confidence | Autonomy and operator station | Systems Lead |