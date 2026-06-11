# Preliminary Requirements Example

## Use
Capture the draft top-level requirements set that emerges from stakeholder expectations and the ConOps during Pre-A.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team led by Systems and PM |
| Later phases | Systems and PM owns system-level requirements; IPTs derive lower-level requirements |

## NASA basis
- Handbook life-cycle maturity figure for preliminary requirements in Pre-A.
- Handbook Section 3.3 purpose statement.
- Handbook Sections 4.1 and 4.2 relationship between expectations and requirements.

## Document info
| Field | Value |
| --- | --- |
| Project | LunaMiner 2025 Example Rover |
| Version | 0.6 |
| Date | 2025-10-14 |
| Owner | Systems Lead |

## 1. Requirement writing rules for this set
- Use one requirement per line.
- Prefer measurable shall statements.
- Keep design details out unless they are true constraints.
- Tag anything uncertain as TBD with an owner and closure date.

## 2. Top-level requirements
| ID | Shall statement | Rationale | Verification idea | Source or parent expectation | Status |
| --- | --- | --- | --- | --- | --- |
| SYS-001 | The robot shall comply with current Lunabotics competition size, mass, communications, safety, and operational constraints. | Rule compliance is a non-negotiable mission gate. | Inspection | A-1, O-5 | Draft |
| SYS-002 | The robot shall excavate, transport, and deposit at least 25 kg of BP-1 simulant into the legal construction target area during one nominal run. | Payload moved into the scoring zone remains the main mission value measure. | Integrated field test | O-1, MOE-1 | Draft |
| SYS-003 | The robot shall complete at least one hands-free autonomous outbound, return, and dump alignment sequence per run. | Autonomy is a primary strategic differentiator only if it satisfies guidebook scoring rules. | Demonstration | O-2, MOE-2 | Draft |
| SYS-004 | The robot shall traverse loose simulant and field obstacles without immobilization in representative testing. | Mobility failure kills both throughput and autonomy value. | Test | O-3, MOE-3 | Draft |
| SYS-005 | The robot shall collect material at the front of the rover and store it onboard until a commanded dump event rather than relying on bulldozing or pushing regolith. | The selected concept depends on separated acquire and deposit functions and guidebook legality. | Test | G-1, ConOps N-2 | Draft |
| SYS-006 | The robot shall provide an operator interface that supports mode selection, health monitoring, manual override, and emergency stop. | The system must remain recoverable and inspectable. | Demonstration | Stakeholder: drive team, safety reviewers | Draft |
| SYS-007 | The robot shall operate from onboard rechargeable battery power for a full nominal run with reserve margin. | A full run should not require battery change or unsafe depletion. | Analysis and test | O-5, A-6 | Draft |
| SYS-008 | The robot shall provide health telemetry for propulsion, excavation, power, and network status to the operator station. | Fast diagnosis and safe recovery require observability. | Demonstration | O-4, operator needs | Draft |
| SYS-009 | The robot shall transition to a safe state on E-stop or loss of supervisory control. | Safety response must dominate scoring concerns. | Test | O-5, safety reviewer need | Draft |
| SYS-010 | The robot shall use IEEE 802.11 wireless communications in a configuration compatible with the guidebook communications check and average bandwidth limit. | Communications noncompliance can block operations and scoring credit. | Demonstration and inspection | O-5, stakeholder: judges | Draft |
| SYS-011 | The robot shall fit within the current Lunabotics stowed envelope and remain below the current maximum competition mass. | Packaging and mass directly affect fieldability and scoring. | Inspection | A-1, G-3 | Draft |
| SYS-012 | The robot shall provide a visible, unobstructed, manually resettable E-stop and human-safe lifting provisions. | Inspection and safe field handling depend on these features. | Inspection and demonstration | O-5, stakeholder: safety reviewers | Draft |

## 3. External interfaces
| Interface ID | External system or actor | Key interaction | Constraint or standard | Notes |
| --- | --- | --- | --- | --- |
| IF-1 | Competition field | Traverse, dig, and dump within field geometry | Current Lunabotics rules | Includes Starting Zone, Obstacle Zone, Excavation Zone, and Construction Zone |
| IF-2 | Operator station | Commands, telemetry, mode control | Team operations procedure | Human remains supervisory authority |
| IF-3 | Safety inspection team | Physical inspection, E-stop, battery access | Inspection criteria | Must support easy demonstration of safe behavior |
| IF-4 | Battery charger and pit equipment | Charge, transport, swap, and store packs safely | Team battery procedure | Supports pit operations and charging workflow |
| IF-5 | Deposition target | Material transfer into scoring region | Dump geometry and access limits | Affects hopper and dump kinematics and target-area alignment |

## 4. Design constraints
| Constraint ID | Constraint | Source | Notes |
| --- | --- | --- | --- |
| C-1 | The baseline concept assumes 4 independently driven wheels. | AoA recommendation | Drives layout and control structure |
| C-2 | The primary structure should be sheet metal unless testing shows it is insufficient. | Manufacturability review | Supports sponsor fabrication and modular panels |
| C-3 | Low-level actuation and telemetry should use the custom Ethernet node concept unless retired by risk evidence. | Architecture assumption | Enables a common network interface |
| C-4 | The autonomy stack should remain ROS-based. | Software strategy | Preserves team tooling and prior code reuse |
| C-5 | Energy storage will use rechargeable lithium-ion packs with explicit protections. | Safety and power planning | Requires rigorous pack and charging process |
| C-6 | The robot must remain within the current 80 kg class mass limit and the published stowed size limit. | Guidebook rule | Drives structure, hopper, and battery packaging |
| C-7 | The design shall not rely on GPS or atmosphere-dependent pneumatic systems. | Off-world plausibility rule | Bounds sensing and actuation concept choices |

## 5. TBDs and open issues
| ID | TBD or issue | Impact if unresolved | Owner | Planned closure |
| --- | --- | --- | --- | --- |
| TBD-1 | Final hopper payload target beyond the minimum threshold | Affects frame, traction, and actuator sizing | Systems Lead | Before Phase A baseline |
| TBD-2 | Final localization sensor suite | Affects autonomy robustness and power budget | Autonomy Lead | Before architecture freeze |
| TBD-3 | Linear actuator life and thermal margin | Affects excavation concept viability | Excavation Lead | Before MCR |
| TBD-4 | Final battery pack module count and voltage configuration | Affects power electronics and endurance | Electrical Lead | Before pack prototype |

## 6. Traceability summary
| Requirement ID | Linked need, goal, objective, or MOE | Linked ConOps scenario |
| --- | --- | --- |
| SYS-001 | O-5, MOE-5 | Inspection and setup |
| SYS-002 | O-1, MOE-1 | N-2, N-3, N-4 |
| SYS-003 | O-2, MOE-2 | N-1, N-3 |
| SYS-004 | O-3, MOE-3 | N-1, O-1 |
| SYS-005 | G-1 | N-2, N-4 |
| SYS-006 | O-4, O-5 | All phases, O-4 |
| SYS-007 | O-5 | Full nominal run |
| SYS-008 | O-4 | Setup, recovery, maintenance |
| SYS-009 | O-5 | O-2, O-3, O-4 |
| SYS-010 | O-5, MOE-6 | Inspection and setup |
| SYS-011 | G-3 | Inspection and setup |
| SYS-012 | O-5, MOE-5 | Inspection and setup |