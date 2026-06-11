# Manufacturing and Assembly Procedure Package Example

## Use
Baseline the work instructions, tooling, hold points, and assembly flow needed to build the released product.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Owning IPT leads plus systems integration |
| Later phases | Owning IPTs and manufacturing leads |

## NASA basis
- Handbook Section 3.6 calls for manufacturing and assembly procedures and controls to be defined and valid.
- Phase C should leave the project with a product ready for integration.

## 1. Assembly strategy summary
The rover build sequence begins with the sheet-metal chassis, wheel-corner modules, and battery or power backbone, then adds excavation and hopper hardware, then embedded control nodes, then compute, autonomy hardware, and final routing. Every major stage has a hold point before the next subsystem is attached. The released assembly flow is intended to preserve the current class envelope, visible E-stop access, and the handling posture needed for guidebook-style field setup.

## 2. Procedure index
| Procedure ID | Procedure title | Owning team | Release status |
| --- | --- | --- | --- |
| PROC-01 | Chassis fit-up and inspection | Mobility | Released |
| PROC-02 | Wheel corner assembly and alignment | Mobility | Released |
| PROC-03 | Hopper and dump mechanism assembly | Excavation | Released |
| PROC-04 | Battery pack and distribution assembly | Electrical | Released with mentor sign-off requirement |
| PROC-05 | CH32V node installation and harness routing | Electrical | Released |
| PROC-06 | Compute and operator interface deployment | Autonomy | Released |

## 3. Tooling, fixtures, and special equipment
| Need | Why it is required | Availability | Owner |
| --- | --- | --- | --- |
| Wheel alignment fixture | Preserves module repeatability | Available | Mobility Lead |
| Hopper weld fixture | Controls dump geometry | Available | Excavation Lead |
| Battery-safe assembly station | Safe pack build and inspection | Available with mentor oversight | Electrical Lead |
| Harness continuity and logging bench | Confirms node and wiring quality before install | Available | Electrical Lead |

## 4. Inspection, hold points, and quality checks
| Step | Required check | Approval authority | Notes |
| --- | --- | --- | --- |
| Chassis complete | Geometry, mount alignment, edge finish | Systems Lead and Mobility Lead | Required before wheel-corner install |
| Wheel corner complete | Alignment, torque, free rotation | Mobility Lead | Required before full rolling chassis |
| Battery assembly complete | Insulation, connector torque, thermal sensor placement | Electrical Lead and Safety Lead | Required before rover power-up |
| Hopper and dump complete | Dump stop geometry and free movement | Excavation Lead | Required before payload test |
| Final field-handling markings | E-stop visibility and lifting-point markings | Systems Lead and Safety Lead | Required before external rehearsal |

## 5. Builder training or qualification needs
| Skill or qualification | Who needs it | Planned closure |
| --- | --- | --- |
| Battery pack assembly authorization | Electrical team members | Before pack assembly start |
| Sheet-metal fit and deburr standard | Mobility and excavation team | Before frame build |
| Harness routing and labeling standard | Electrical and systems team | Before node installation |

## 6. Open procedure issues
| Issue | Why it matters | Owner | Planned closure |
| --- | --- | --- | --- |
| Final enclosure seal application step | Affects environmental readiness | Electrical Lead | Before enclosure closeout |
| Final wheel abrasion guard install note | Affects serviceability and wire protection | Mobility Lead | Before final assembly release |