# Requirements Allocation Matrix Example

## Use
Allocate baselined top-level requirements to the major hardware, software, and human elements of the architecture.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM with IPT leads |
| Later phases | IPT leads own lower-level decomposition within the system baseline |

## NASA basis
- Handbook Section 3.4 calls for system requirements to be allocated to functions and the next lower level in Phase A.
- Handbook Section 4.3 treats allocation as a central part of logical decomposition.

## 1. Allocation rules
The matrix covers the first allocation below the system level. Each top-level requirement must have one primary element that is accountable for closure, even if other elements support it. Shared requirements are allowed, but they still need a primary owner for verification planning and change control. The allocation must preserve guidebook-driven constraints such as legal target-area dumping, hands-free mission segments, and communications compliance.

## 2. Major architecture elements
| Element ID | Element name | Owner | Notes |
| --- | --- | --- | --- |
| EL-1 | Chassis and structure | Mobility Lead | Includes service access and mounts |
| EL-2 | Wheel drive modules | Mobility Lead | Includes wheel hardware and motors |
| EL-3 | Excavation assembly | Excavation Lead | Front-loaded collection system |
| EL-4 | Hopper and dump assembly | Excavation Lead | Payload storage and dump motion |
| EL-5 | Battery and power distribution | Electrical Lead | Pack, protections, power routing |
| EL-6 | CH32V node network and embedded control | Electrical Lead | Supervisory control bridge |
| EL-7 | ROS compute and autonomy | Autonomy Lead | Mission logic and operator interface |
| EL-8 | Test and operations procedures | Test Lead | Human-facing operating controls and drills |

## 3. Allocation matrix
| Top-level requirement ID | Allocated function or behavior | Primary element | Supporting element(s) | Verification owner | Notes |
| --- | --- | --- | --- | --- | --- |
| SYS-001 | Meet size, mass, communications, safety, and operations constraints | EL-1 | EL-4, EL-5, EL-7, EL-8 | Systems Lead | Cross-cutting guidebook compliance requirement |
| SYS-002 | Move 25 kg of BP-1 simulant into the legal construction target area in a nominal run | EL-4 | EL-3, EL-2 | Test Lead | Excavation and dump dominate outcome |
| SYS-003 | Complete one hands-free autonomous cycle | EL-7 | EL-2, EL-6, EL-8 | Autonomy Lead | First autonomy scope is bounded by scoring rules |
| SYS-004 | Meet terrain speed thresholds | EL-2 | EL-1, EL-5, EL-6 | Mobility Lead | Depends on wheel and power performance |
| SYS-005 | Enter safe state within timeout window | EL-6 | EL-5, EL-7, EL-8 | Electrical Lead | Network and compute must cooperate |
| SYS-006 | Excavate and store payload onboard | EL-3 | EL-4, EL-1 | Excavation Lead | Transfer path and hopper inlet are key |
| SYS-007 | Dump within 20 s | EL-4 | EL-3, EL-6 | Excavation Lead | Controlled actuator motion and geometry |
| SYS-008 | Operate for one full KSC-length run with reserve | EL-5 | EL-2, EL-3, EL-7 | Electrical Lead | Power budget spans all major loads |
| SYS-009 | Support wired onboard control network | EL-6 | EL-7 | Electrical Lead | Architecture-defining seam |
| SYS-010 | Publish operator-visible health telemetry | EL-7 | EL-6, EL-5 | Autonomy Lead | Operator station display depends on all sources |
| SYS-011 | Support 15 min wheel or controller swap | EL-2 | EL-1, EL-6, EL-8 | Mobility Lead | Packaging and procedures both matter |
| SYS-012 | Allow manual override without full power cycle | EL-7 | EL-6, EL-8 | Test Lead | Requires clear mode handoff logic |
| SYS-013 | Preserve IEEE 802.11 compatibility and average bandwidth closure | EL-7 | EL-6, EL-8 | Systems Lead | Operator-station and procedure seam |
| SYS-014 | Preserve visible E-stop access and safe lifting provisions | EL-1 | EL-8 | Safety Lead | Structures and operations share closure |

## 4. Unallocated or disputed items
| ID | Issue | Why it is unresolved | Owner | Planned closure |
| --- | --- | --- | --- | --- |
| GAP-1 | Final ownership of localization health telemetry between autonomy and embedded control | Sensor fault logic crosses both software and hardware layers | Systems Lead | Early Phase B interface refinement |
| GAP-2 | Exact owner of dust ingress monitoring | Depends on final enclosure and sensing design | Electrical Lead | After enclosure design review |

## 5. Phase B handoff checks
| Check | Result | Notes |
| --- | --- | --- |
| Every baselined top-level requirement has at least one primary owner | Yes | Primary ownership assigned for all current system requirements |
| Shared responsibilities are explicit | Yes | Supporting elements recorded in matrix |
| Open allocation gaps are bounded and tracked | Yes | Two known cross-seam issues remain visible |