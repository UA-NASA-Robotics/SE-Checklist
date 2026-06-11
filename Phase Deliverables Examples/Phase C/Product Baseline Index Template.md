# Product Baseline Index Example

## Use
Index the released build-to artifacts that define the product baseline across hardware, software, firmware, interfaces, and procedures.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems and PM with configuration owner |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.6 calls for the final design and its data package to be fully documented.
- Configuration management continues in Phase C as detailed interfaces and released artifacts evolve.

## 1. Product baseline scope
The product baseline includes released CAD and drawing sets, controlled electrical schematics and harness maps, CH32V node hardware and firmware release identifiers, ROS package and deployment releases, controlled interface documents, manufacturing and assembly procedures, verification procedures, and field operations procedures. For this example, the baseline is the released set the team intends to carry into guidebook-compliant UCF and KSC operations.

## 2. Released artifact index
| Artifact ID | Artifact type | Product or subsystem | Release identifier | Owner | Status |
| --- | --- | --- | --- | --- | --- |
| PB-1 | Drawing package | Chassis and structure | MECH-C-001 Rev B | Mobility Lead | Released |
| PB-2 | Drawing package | Wheel corner module | MECH-C-014 Rev A | Mobility Lead | Released |
| PB-3 | Drawing package | Excavation and hopper assembly | EXC-C-008 Rev A | Excavation Lead | Released |
| PB-4 | Schematic and harness set | Power distribution and battery interface | ELEC-C-006 Rev B | Electrical Lead | Released |
| PB-5 | PCB and firmware release | CH32V node board and firmware | NODE-REV3 + FW v0.9.2 | Electrical Lead | Released |
| PB-6 | Software release | ROS mission stack and bridge package | SW-COMPUTE v1.0.0-rc1 | Autonomy Lead | Released |
| PB-7 | Procedure package | Assembly and integration procedures | PROC-PACK C-01 | Systems Lead | Released |

## 3. Hardware and manufacturing release set
| Item | Release status | Manufacturing or supplier reference | Notes |
| --- | --- | --- | --- |
| Sheet-metal frame set | Released | Sponsor shop quote package 4 | Ready for cut and bend |
| Wheel hardware set | Released with note | Internal fab and purchased spokes | Final reinforcement note pending |
| Hopper weldment set | Released | Internal weld fixture and sponsor brake | Ready for fabrication |
| Battery enclosure parts | Released with condition | Internal fab | Final seal detail pending |

## 4. Software and firmware release set
| Item | Repository or package | Release status | Deployment target |
| --- | --- | --- | --- |
| ROS mission manager | `lunaminer_mission` | Released candidate | Onboard compute |
| ROS-to-Ethernet bridge | `lunaminer_eth_bridge` | Released candidate | Onboard compute |
| Operator UI package | `lunaminer_ops_ui` | Released candidate | Operator station |
| CH32V node firmware | `ch32v_node_fw` | Released candidate | CH32V control nodes |

## 5. Procedure and training release set
| Item | Release status | Intended user |
| --- | --- | --- |
| Startup and safeing procedure | Released | Drive and safety crew |
| Wheel module replacement procedure | Released | Mobility and pit crew |
| Battery handling and charging procedure | Released | Electrical and safety crew |
| Integration log and anomaly tag procedure | Released | Systems and test team |
| Comm Check and field-entry procedure | Released | Systems and field crew |

## 6. Missing, conditional, or superseded artifacts
| Item | Why it is not yet released | Planned closure | Owner |
| --- | --- | --- | --- |
| Final localization backup parameter file | Waiting on full-field rehearsal data | Before CDR close | Autonomy Lead |
| Final wheel endurance release note | Dependent on last wear dataset | Before SIR | Mobility Lead |