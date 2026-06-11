# Preliminary Design Description Example

## Use
Describe the integrated preliminary design and show how the subsystem designs satisfy the allocated requirements and fit together into one rover.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Systems and PM with all IPT leads |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.5 calls for the preliminary design to be developed, analyzed, and selected.
- Phase B culminates in PDR, where the integrated preliminary design must be reviewable.

## 1. Design summary
The rover preliminary design keeps the 4-wheel front-loaded architecture but is now detailed far enough to support subsystem-level specifications and PDR. The structure is a sheet-metal frame with removable wheel-corner modules, the excavation system uses a front loader feeding a dump-style hopper, the power system uses a custom protected Li-ion pack, the low-level control seam is a CH32V Ethernet node network, and the onboard compute runs ROS mission software with a custom ROS-to-Ethernet interface layer. The design is being closed specifically against guidebook pressures such as the 80 kg class limit, legal target-area dumping, Comm Check compatibility, and a credible hands-free autonomy claim.

## 2. Design drivers and margins
| Driver or budget | Current value or approach | Margin or confidence | Owning lead |
| --- | --- | --- | --- |
| Mass | Current estimate supports mission intent with moderate remaining margin | Medium | Systems Lead |
| Power | Nominal mission plus shutdown reserve appears achievable with current pack concept | Medium | Electrical Lead |
| Communications | Current operator-station concept appears viable within the planned camera and telemetry budget | Medium | Systems Lead |
| Schedule | Preliminary design is on track if major watch items close before PDR | Medium | PM |
| Maintainability | Wheel and node module swaps are designed as pit-service actions | Medium-high | Mobility Lead |

## 3. Subsystem preliminary design summary
| Subsystem | Preliminary design concept | Key changes since Phase A | Open issues |
| --- | --- | --- | --- |
| Mobility and Structures | Sheet-metal chassis with four removable wheel-drive corners | Service access and module mounts are now explicit | Final wheel reinforcement details |
| Excavation and Hopper | Front excavation path with dedicated hopper and single controlled dump actuation | Hopper geometry and actuator mounting refined | Residual bridging risk |
| Power | Custom Li-ion pack, service disconnect, fused distribution | Protection and service access improved | Final enclosure and thermal margins |
| Embedded Control Network | CH32V nodes mediate wheel and actuator control | Node boundaries and message ownership clarified | Full harness fault evidence |
| Autonomy and Compute | ROS mission stack with bounded autonomy scope | Operator mode logic and autonomy-attempt discipline refined | Final localization backup strategy |

## 4. Cross-subsystem seams and dependencies
| Seam or dependency | Why it matters | Current maturity | Owner |
| --- | --- | --- | --- |
| Compute to CH32V nodes | Main system control seam | Medium-high | Electrical Lead |
| CH32V nodes to wheel controllers | Direct mobility authority path | Medium | Electrical Lead |
| Excavation to hopper transfer path | Dominates payload efficiency | Medium | Excavation Lead |
| Battery to distribution and service access | Dominates safety and turnaround | Medium-high | Electrical Lead |
| Wheel modules to chassis mounts | Affects maintainability and alignment | Medium-high | Mobility Lead |

## 5. Design analyses and prototypes referenced
| Analysis, prototype, or model | What it proved | Reference |
| --- | --- | --- |
| Wheel endurance rig | Current wheel concept is credible but still needs longer abrasive testing | Mobility test series B |
| Excavation load and cycle tests | Current actuator and linkage geometry can execute nominal cycles | Excavation bench campaign 2 |
| Network fault bench | Watchdog and heartbeat logic are directionally sound | Electrical integration log 4 |
| Half-field mission rehearsal | Current autonomy scope is realistic and compatible with hands-free claims | Autonomy rehearsal set 3 |
| Communications dry run | Operator station and wireless posture are credible | Comm-check rehearsal 1 |
| Battery mission load test | Pack concept is viable with remaining thermal watch items | Power test batch 2 |

## 6. Manufacturability, maintainability, and operations impacts
The preliminary design is manufacturable with sponsor sheet-metal support, moderate in-house machining, and in-lab electronics assembly. Maintainability has improved because wheel modules, CH32V nodes, and battery access are now treated as direct design drivers. Operations still push on enclosure sealing, UI clarity, hopper clean-out access, and the final camera-versus-bandwidth balance.

## 7. PDR open items
| Item | Why it remains open | Risk if delayed | Owner |
| --- | --- | --- | --- |
| Final wheel reinforcement pattern | Needs more endurance data | Rework of wheel manufacturing release | Mobility Lead |
| Final localization fallback strategy | Needs additional field data | Autonomy reliability risk | Autonomy Lead |
| Final electronics sealing concept | Depends on enclosure prototype | Integration and environmental risk | Electrical Lead |
| Final operator-station bandwidth budget | Depends on comm-check rehearsal evidence | Inspection and scoring risk | Systems Lead |