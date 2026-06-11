# Proposal Package Example

## Use
Assemble the decision package that argues the team should carry one preferred concept into Phase A.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team led by Systems and PM |
| Later phases | Systems and PM integrates IPT inputs |

## NASA basis
- Handbook Section 3.3 proposal bullet list.
- MCR purpose from Handbook Section 6.7.

## 1. Executive summary
The team requests approval to carry a 4-wheel front-loaded Lunabotics rover into Phase A. The concept combines a front excavation mechanism, an onboard dump-style hopper, sheet-metal structural construction, independently driven spoke-and-grouser wheels, a custom Ethernet embedded control architecture, and a ROS-based autonomy stack. This concept best balances guidebook-specific needs for Artemis-relevant berm construction, legal regolith transfer, hands-free autonomy scoring, inspection closure, manufacturability, and maintainability within a student-team season.

## 2. Mission need and objectives
The rover must move meaningful BP-1 simulant mass into the legal construction target area, score hands-free autonomy points, remain safe under battery and motion hazards, and stay within the team's fabrication and integration capacity. The primary objectives are at least 25 kg deposited per run, one autonomous scoring cycle per run, high traverse success in representative tests, fast field serviceability, and a submission plan strong enough to deliver the STEM Industry Plan, Systems Engineering Paper, Proof of Life Video, and Robot Data Specifications Report on time.

## 3. Preferred concept summary
| Area | Preferred approach | Why it was selected |
| --- | --- | --- |
| Mobility | 4 independently driven wheel modules with bike-spoke and sheet-metal-grouser wheels | Better balance of autonomy pathing, serviceability, and manufacturability than tracks or 6-wheel concepts under the 80 kg class pressure |
| Excavation | Front-loaded excavation path feeding an onboard dump-style hopper | Simple mission story with separated collect and deposit phases that fits the guidebook ban on bulldozing |
| Electrical | Custom CH32V Ethernet node boards, ODrive wheel control, custom power distribution, custom Li-ion battery packs | Supports modular distributed control and reuse of team expertise |
| Controls and autonomy | ROS mission stack with custom ROS-to-Ethernet low-level control package | Maintains prior software reuse and autonomy flexibility while leaving room for hands-free outbound and return scoring |

## 4. ConOps summary
The nominal mission is: pass safety and communications inspection, enter from a randomly assigned start pose, autonomously traverse through the Obstacle Zone to the Excavation Zone, execute a supervised dig sequence, autonomously return and align to the Construction Zone target area, perform a controlled dump, and either repeat or enter safe shutdown. Recovery paths include teleop intervention, degraded mode after node dropout, and immediate safe-state entry on E-stop or critical battery fault.

## 5. High-level WBS
| WBS element | Scope owner | Notes |
| --- | --- | --- |
| 1.0 System | Systems and PM | Integration, requirements, reviews |
| 1.1 Mobility | Mobility Lead | Chassis, wheels, drive packaging |
| 1.2 Excavation | Excavation Lead | Front loader, hopper, dump linkage |
| 1.3 Electrical and Avionics | Electrical Lead | Battery, power distribution, Ethernet nodes, wiring |
| 1.4 Autonomy and Controls | Autonomy Lead | ROS stack, mission logic, state estimation, interface layer |
| 1.5 Test, Operations, and Safety | Test Lead | Test planning, field operations, guidebook deliverable support, safety procedures |

## 6. ROM cost, schedule, and staffing
| Area | Estimate | Basis of estimate | Confidence |
| --- | --- | --- | --- |
| Cost | 11,500 USD | Prior season costs plus planned custom electronics and battery spend | Medium |
| Schedule | September through April with architecture freeze by late fall, systems engineering paper closure in early April, and proof-of-life readiness by end of April | Academic calendar, guidebook deadlines, and sponsor lead times | Medium |
| Team capacity | 14 active student contributors plus 4 recurring mentors | Current roster and expected retention | Medium |

## 7. Top risks and technology issues
Top technical risks are custom Ethernet reliability, wheel durability in loose simulant, excavation actuator margin, autonomy localization robustness under dust and random-start conditions, communications compliance, and custom battery pack safety and endurance. The initial TRA and Technology Development Plan show these are manageable only if the team executes targeted bench and field demonstrations before the architecture is treated as frozen.

## 8. Descope options
If time or maturity does not support the full concept, the team can reduce autonomy scope to supervised outbound and return navigation, reduce hopper capacity, simplify excavation sequencing, or swap part of the network hardware to a more conservative integration path while retaining the overall 4-wheel plus hopper architecture.

## 9. Decision request
Approve the team to enter Phase A with the 4-wheel front-loader plus dump-hopper concept, continue risk retirement on wheels, Ethernet control, communications compliance, autonomy sensing, and battery pack safety, and authorize detailed architecture, requirements, guidebook-deliverable planning, and review package development for SRR and MDR or SDR.