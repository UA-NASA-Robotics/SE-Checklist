# Software and Firmware Detailed Design and Release Plan Example

## Use
Capture the detailed design, release control, and deployment logic for code-bearing products in the Phase C product baseline.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Autonomy and Electrical leads |
| Later phases | Owning software and firmware IPTs |

## NASA basis
- Handbook Section 3.6 calls for software to be fully designed, coded, and documented as part of the final design effort.
- Code products should be released and controlled just like hardware artifacts.

## 1. Product scope
| Product | Role in the rover | Owner |
| --- | --- | --- |
| ROS mission manager | Controls mission states and autonomy flow | Autonomy Lead |
| ROS-to-Ethernet bridge | Converts high-level commands into node network messages | Autonomy Lead |
| Operator UI package | Displays health, command authority states, and approved operator-station posture | Autonomy Lead |
| CH32V node firmware | Handles supervisory control and telemetry at embedded nodes | Electrical Lead |

## 2. Detailed architecture and module status
| Module or package | Function | Dependency | Current release status |
| --- | --- | --- | --- |
| `lunaminer_mission` | Mission sequencing and recovery logic | Localization and operator modes | Released candidate |
| `lunaminer_eth_bridge` | Network command and telemetry bridge | Message map MM-C-03 | Released candidate |
| `lunaminer_ops_ui` | UI display and mode control | Telemetry sources and operator workflows | Released candidate |
| `ch32v_node_fw` | Node heartbeat, fault, command handling | Hardware rev 3 board set | Released candidate |

## 3. Build, branch, and release strategy
Source control uses protected release branches for the mission stack, bridge, UI, and node firmware. Tagged releases map to the product baseline index. Deployment packages are tied to specific hardware revision assumptions, and only release-tagged binaries may be used in formal integration procedures.

## 4. Code-level verification gates
| Gate | Why it exists | Owner | Pass criteria |
| --- | --- | --- | --- |
| Static build and dependency check | Prevent broken releases from entering integration | Autonomy Lead | Clean build on controlled environment |
| Message compatibility bench | Confirms bridge and node compatibility | Electrical Lead | No field mismatch against released message map |
| Safe-state timeout test | Protects motion safety | Electrical Lead | Verified timeout response on bench |
| Mission-thread rehearsal | Confirms intended field behavior | Autonomy Lead | One repeatable hands-free outbound and return thread with legal dump alignment |

## 5. Hardware and interface dependencies
| Dependency | Why it matters | Risk if unstable |
| --- | --- | --- |
| Message map MM-C-03 | Bridge and node releases depend on frozen fields | Software and firmware mismatch |
| Onboard compute image | Required for reproducible deployment | Hidden environment drift |
| CH32V rev 3 boards | Firmware timing and pin map assume this hardware | Deployment mismatch |
| Approved camera and telemetry set | UI and operator procedures assume this posture | Comm Check drift |

## 6. Open software or firmware release actions
| Action | Why it remains open | Owner | Planned closure |
| --- | --- | --- | --- |
| Finalize fallback localization parameter file | Needs last full-field rehearsal data | Autonomy Lead | Before CDR close |
| Complete final node fault-injection regression on released harness | Protects SIR confidence | Electrical Lead | Before SIR |