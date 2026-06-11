# Baselined Top-Level Requirements Example

## Use
Turn the draft Pre-A requirements into a controlled set of top-level system requirements for SRR and Phase A baseline control.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM |
| Later phases | Systems and PM owns system-level requirements; IPTs own lower-level flowdown |

## NASA basis
- Handbook Section 3.4 calls for top-level requirements and constraints to be developed and baselined in Phase A.
- Handbook Section 4.2 describes how good requirements are developed and validated.
- Handbook review guidance treats SRR as the point where the project gains agreement on the baseline set.

## 1. Document info
| Field | Value |
| --- | --- |
| Project | LunaMiner 2025 Example Rover |
| Version | 1.0 |
| Date | 2025-11-26 |
| Owner | Systems Lead |

## 2. Requirement writing rules for this set
- Use one requirement per line.
- Use measurable shall statements.
- Keep design details out unless they are real constraints.
- Record verification method and owning element for every requirement.
- Put any unresolved issue in the change or issue log rather than hiding it inside the requirement text.

## 3. Top-level requirements baseline
| ID | Shall statement | Type | Rationale | Verification method | Parent need, objective, or MOE | Owning element | Status |
| --- | --- | --- | --- | --- | --- | --- | --- |
| SYS-001 | The robot shall comply with current Lunabotics competition size, mass, communications, safety, and operational constraints. | Constraint | Rule compliance is mandatory to field the robot. | Inspection | O-5, MOE-5 | System | Baselined |
| SYS-002 | The robot shall excavate, transport, and deposit at least 25 kg of BP-1 simulant into the legal construction target area during one nominal competition run. | Performance | Deposited mass in the scoring zone is the main scoring output. | Test | O-1, MOE-1 | Excavation and hopper system | Baselined |
| SYS-003 | The robot shall complete at least one hands-free autonomous outbound traverse, return traverse, and dump alignment sequence per run without manual driving input. | Functional | The team's strategy depends on visible autonomy points that satisfy guidebook scoring rules. | Demonstration | O-2, MOE-2 | Autonomy and controls | Baselined |
| SYS-004 | The robot shall sustain at least 0.8 m/s on prepared flat terrain and at least 0.3 m/s in loose simulant during representative testing. | Performance | Traverse speed directly affects cycle count and recovery margin. | Test | O-3 | Mobility system | Baselined |
| SYS-005 | The robot shall remain controllable and safe under loss of supervisory command by entering a safe state within 250 ms of command timeout. | Safety | Safe response dominates all scoring considerations. | Test | O-5 | Controls network and safety logic | Baselined |
| SYS-006 | The robot shall excavate simulant at the front of the rover and store it in an onboard hopper isolated from the wheel path until commanded to dump. | Functional | This is the selected mission architecture. | Test and inspection | G-1 | Excavation and hopper system | Baselined |
| SYS-007 | The robot shall dump the onboard hopper in a controlled sequence that completes within 20 s in nominal conditions. | Performance | Dump delay erodes scoring time and creates recovery risk. | Test | G-1 | Hopper and dump actuation | Baselined |
| SYS-008 | The robot shall operate from onboard rechargeable lithium-ion battery power for at least one full KSC-length nominal run with reserve margin for safe shutdown. | Performance | One official run plus margin must fit onboard energy. | Analysis and test | O-5 | Power system | Baselined |
| SYS-009 | The robot shall distribute supervisory commands, actuator status, and health telemetry across a wired onboard control network. | Interface | The architecture depends on deterministic distributed control. | Test | A-4, G-2 | Controls network | Baselined |
| SYS-010 | The robot shall provide operator-visible health telemetry for mobility, excavation, power, and control-network status at not less than 5 Hz. | Interface | Serviceability and safety depend on observability. | Test | O-4 | Operator interface and compute | Baselined |
| SYS-011 | The robot shall support replacement of any single wheel module or wheel-side control module in 15 minutes or less using standard pit tools. | Maintainability | Prior-season downtime drove maintainability into the baseline. | Demonstration | O-4, MOE-4 | Mobility and electrical packaging | Baselined |
| SYS-012 | The robot shall support manual override of autonomous operation without requiring a full power cycle. | Functional | Recovery must be fast and field-friendly. | Demonstration | Drive team need | Baselined |
| SYS-013 | The robot shall use IEEE 802.11 communications in a configuration that remains compatible with Comm Check and the guidebook average bandwidth limit. | Interface | Communications noncompliance can block operations and scoring. | Demonstration and inspection | O-5, MOE-6 | Operator interface and compute | Baselined |
| SYS-014 | The robot shall provide a visible, unobstructed, manually resettable E-stop and marked human lifting provisions consistent with guidebook inspection practice. | Safety | Safe handling and field approval depend on these features. | Inspection and demonstration | O-5 | System and structures | Baselined |

## 4. External and internal interface requirements
| ID | Interface boundary | Requirement statement | Verification method | Linked interface record |
| --- | --- | --- | --- | --- |
| IFR-001 | Operator station to onboard compute | The system shall accept mission mode, start, stop, and manual override commands from the operator station. | Demonstration | IF-01 |
| IFR-002 | Compute to CH32V Ethernet nodes | The system shall transmit wheel, excavation, and dump supervisory commands over the onboard Ethernet control network. | Test | IF-02 |
| IFR-003 | CH32V nodes to ODrive wheel controllers | The system shall exchange command and status data with each wheel controller through a defined node-to-controller interface. | Test | IF-03 |
| IFR-004 | CH32V nodes to excavation and dump actuators | The system shall command and observe excavation and dump motion through controlled actuator interfaces. | Test | IF-04 |
| IFR-005 | Hopper to deposition target | The system shall discharge stored simulant into the valid deposition region while maintaining safe clearance. | Demonstration | IF-08 |
| IFR-006 | Operator station to competition communications environment | The system shall operate through the approved wireless configuration without requiring prohibited orientation or wall-sensing shortcuts during hands-free autonomy. | Demonstration | IF-01 |

## 5. Design constraints and assumptions under control
| ID | Constraint or assumption | Source | Affected elements | Notes |
| --- | --- | --- | --- | --- |
| C-1 | The baseline mobility architecture uses four independently driven wheels. | Phase A architecture decision | Mobility, controls, power | Controlled architectural constraint |
| C-2 | Primary structure and wheel rims use sheet-metal dominant construction. | Manufacturability decision | Mobility, excavation | Supports sponsor fabrication paths |
| C-3 | The low-level distributed control architecture uses custom CH32V Ethernet nodes. | Phase A architecture decision | Electrical, controls | Kept with explicit fallback and tests |
| C-4 | The mission and autonomy stack runs in ROS on an onboard Linux compute platform. | Software baseline decision | Autonomy, controls | Accepted implementation constraint |
| C-5 | Battery energy storage uses custom lithium-ion packs with explicit protection and service disconnects. | Power and safety baseline | Power system | Must remain reviewable and inspectable |
| C-6 | The robot remains inside the current stowed envelope and 80 kg class mass limit. | Guidebook rule | Mobility, excavation, power | Controlled physical constraint |

## 6. Requirement issues and change requests
| ID | Issue or proposed change | Impact if unresolved | Owner | Planned closure |
| --- | --- | --- | --- | --- |
| CR-1 | Final mass target may tighten after detailed packaging closes | Could affect hopper size and wheel loading | Systems Lead | Before Phase B kickoff |
| CR-2 | Final dust-sealing requirement for electronics boxes is not yet quantified | Could drive enclosure redesign | Electrical Lead | Early Phase B environmental test |
| CR-3 | Exact autonomy localization sensor redundancy level is still open | Could affect compute and power margins | Autonomy Lead | Before PDR preparation |
| CR-4 | Final communications camera budget and bandwidth margin are not yet frozen | Could affect operator visibility and scoring assumptions | Systems Lead | Before PDR preparation |

## 7. Traceability summary
| Requirement ID | Linked stakeholder expectation or MOE | Linked ConOps scenario | Linked architecture element |
| --- | --- | --- | --- |
| SYS-001 | Safety reviewers, MOE-5 | Startup and inspection | System |
| SYS-002 | MOE-1 | NOM-2, NOM-4 | Excavation and hopper |
| SYS-003 | MOE-2 | NOM-1, NOM-3 | Autonomy and controls |
| SYS-004 | MOE-3 | NOM-1 | Mobility system |
| SYS-005 | Safety reviewers | OFF-1, OFF-4 | Controls network |
| SYS-006 | G-1 | NOM-2 | Excavation assembly and hopper |
| SYS-007 | G-1 | NOM-4 | Hopper and dump actuation |
| SYS-008 | O-5 | Full nominal mission | Power system |
| SYS-009 | G-2 | All nominal modes | Controls network |
| SYS-010 | O-4 | Startup, recovery, maintenance | Operator interface |
| SYS-011 | MOE-4 | Recovery and service | Wheel module packaging |
| SYS-012 | Drive team need | Recovery mode | Operator interface and autonomy |
| SYS-013 | O-5, MOE-6 | Startup and inspection | Operator interface and compute |
| SYS-014 | Safety reviewers | Startup and inspection | System and structures |