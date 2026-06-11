# Detailed Design Description Example

## Use
Document the integrated detailed design and show how the final subsystem designs satisfy the allocated requirements and fit together into one released product baseline.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems and PM with all IPT leads |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.6 calls for the detailed design to be completed and documented.
- The detailed design must be mature enough to support CDR, fabrication, coding, and downstream integration.

## 1. Design summary
The detailed design preserves the baseline rover architecture selected earlier: a 4-wheel independent-drive mobility base, front excavation system, onboard dump-style hopper, custom Li-ion battery packs and distribution, CH32V-based Ethernet control nodes, and a ROS mission stack on onboard compute. Phase C closed the major preliminary-design ambiguities by releasing the sheet-metal frame and wheel-corner geometry, the hopper and dump actuation details, the pack and power-distribution layout, the node-to-controller message set, and the bounded autonomy plus operator-interface logic. The released design is now explicitly shaped around guidebook realities such as the 80 kg class envelope, legal target-area dumping, and the reduced-camera posture needed for Comm Check confidence.

## 2. Detailed budgets and margins
| Driver or budget | Current value | Margin or confidence | Owner |
| --- | --- | --- | --- |
| Mass | Current build estimate remains within the current 80 kg class competition envelope | Medium | Systems Lead |
| Power | Mission-load testing shows the nominal run plus shutdown reserve is credible | Medium | Electrical Lead |
| Thermal | Battery and controller temperatures are bounded in current representative tests | Medium | Electrical Lead |
| Schedule | Fabrication and assembly can proceed if long-lead items close on time | Medium | PM |

## 3. Subsystem detailed-design status
| Subsystem | Detailed design status | Released artifacts available | Open issue count |
| --- | --- | --- | --- |
| Mobility and Structures | Near release | Chassis drawings, wheel-corner CAD, service access notes | 2 |
| Excavation and Hopper | Near release | Loader linkage drawings, hopper assembly, dump stop geometry | 2 |
| Power System | Near release | Pack wiring, distribution block layout, disconnect mounting | 2 |
| Embedded Control Network | Near release | CH32V node board rev, message map, harness map | 2 |
| Autonomy and Compute | Near release | ROS package release, UI logic, deployment configuration | 2 |

## 4. Cross-subsystem compatibility and specialty analysis
| Topic | Current result | Reference |
| --- | --- | --- |
| Structural compatibility | Frame, hopper, and wheel-corner interfaces are compatible in current CAD | Integrated CAD review 5 |
| Power compatibility | Current mission loads are acceptable for pack and distribution concept | Power test batch 3 |
| Interface timing | Supervisory network timing remains credible with current release set | Electrical integration log 6 |
| Maintainability or human factors | Wheel and node access supports the serviceability target | Pit drill review 2 |
| Communications posture | Current operator-station release is credible with the reduced camera set | Comm rehearsal 1 |

## 5. Released design rationale and residual trades
| Decision | Why it stands in the detailed design | Residual watch item |
| --- | --- | --- |
| Keep sheet-metal dominant frame | Best fit for sponsor build capability and modular access | Final edge-treatment standard |
| Keep CH32V Ethernet supervisory network | Integration evidence is now strong enough to justify staying the course | Full harness stress margin |
| Keep supervised excavation rather than full excavation autonomy | Field reliability and schedule discipline still dominate | None beyond UI clarity |

## 6. Open items before full integration
| Item | Why it remains open | Risk if delayed | Owner |
| --- | --- | --- | --- |
| Final wheel reinforcement release note | Awaiting last endurance data set | Could delay wheel build release | Mobility Lead |
| Final enclosure sealing detail | Dependent on enclosure prototype fit check | Could create rework during integration | Electrical Lead |
| Final fallback localization parameter set | Waiting on last full-field rehearsal | Could slow SIR readiness | Autonomy Lead |