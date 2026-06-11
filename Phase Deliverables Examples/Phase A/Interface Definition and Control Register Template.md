# Interface Definition and Control Register Example

## Use
Capture the internal and external interfaces that must be placed under configuration control in Phase A.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM with interface owners |
| Later phases | Systems and PM plus affected IPT leads |

## NASA basis
- Handbook Section 3.4 calls for internal and external interfaces to be baselined in Phase A.
- Handbook Section 4.3 treats interfaces as part of the system architecture and allocation process.

## 1. Interface management rules
- Define each interface by boundary, content, owner, and controlling assumptions.
- Track interface changes formally once the Phase A baseline is approved.
- Split a detailed ICD only when this register is no longer enough.

## 2. Interface register
| Interface ID | Boundary | Interface type | Description | Key constraints or data items | Owner | Baseline status |
| --- | --- | --- | --- | --- | --- | --- |
| IF-01 | Operator station to onboard compute | Command and telemetry | Mission mode commands, override, status display | Human-readable status, fast override path | Autonomy Lead | Baselined |
| IF-02 | Onboard compute to CH32V node network | Supervisory command and status | Wheel, excavator, hopper, and health messages | Supervisory data only; not high-bandwidth sensing | Electrical Lead | Baselined |
| IF-03 | CH32V nodes to ODrive wheel controllers | Embedded control | Wheel-side command, enable, fault, and status exchange | Safe stop and fault propagation required | Electrical Lead | Baselined |
| IF-04 | CH32V nodes to linear actuators | Embedded control | Excavation and dump command plus position and health feedback | Current and travel limits required | Excavation Lead | Baselined |
| IF-05 | Battery pack to power distribution | Power | Main power feed, protection, service disconnect | Protected, inspectable, replaceable | Electrical Lead | Baselined |
| IF-06 | Power distribution to compute and node network | Power | Regulated power to compute, networking, and controls | Noise isolation and fuse coordination matter | Electrical Lead | Baselined |
| IF-07 | Excavation assembly to hopper inlet | Mechanical material transfer | Simulant transfer path from front loader to storage volume | Minimize spill and jam risk | Excavation Lead | Baselined |
| IF-08 | Hopper dump path to deposition region | Mechanical and operational | Controlled payload discharge into legal scoring area | Clearance, dump angle, emptying time | Excavation Lead | Baselined |

## 3. Interface issues and pending changes
| ID | Issue or change | Impact | Owner | Planned closure |
| --- | --- | --- | --- | --- |
| IF-ISS-1 | Final connector sealing standard for external-facing node wiring is not selected | May force harness and enclosure rework | Electrical Lead | Early Phase B |
| IF-ISS-2 | Final dump clearance margin to deposition geometry depends on updated field fixture data | Could change hopper stop position | Excavation Lead | Before build-release of dump linkage |

## 4. Supporting artifacts
| Artifact | Why it exists | Location or link |
| --- | --- | --- |
| Network message map | Defines message ownership and timing assumptions | Phase A controls package |
| Wheel-side controller harness sketch | Supports IF-03 and service access planning | Electrical integration notes |
| Hopper transfer path section view | Supports IF-07 and IF-08 | Excavation CAD review |
| Power distribution one-line diagram | Supports IF-05 and IF-06 | Electrical power review |