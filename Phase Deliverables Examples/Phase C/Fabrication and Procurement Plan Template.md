# Fabrication and Procurement Plan Example

## Use
Define how released designs will be made, bought, reused, inspected, and readied for build execution.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | PM plus owning IPT leads |
| Later phases | Owning IPTs with PM oversight |

## NASA basis
- Handbook Section 3.6 calls for implementation plans and fabrication of the product.
- Phase C includes PRR-style readiness when production or repeated fabrication controls matter.

## 1. Make, buy, and reuse strategy
| Item or subsystem | Make, buy, or reuse decision | Why | Owner |
| --- | --- | --- | --- |
| Chassis sheet-metal parts | Make with sponsor shop support | Team controls geometry and sponsor supports manufacturing | Mobility Lead |
| Wheel spoke hardware and fasteners | Buy | Commodity hardware with controlled inspection | Mobility Lead |
| Hopper weldment and panels | Make | Geometry is rover-specific | Excavation Lead |
| ODrives and BLDC motors | Buy and reuse where valid | Commercial hardware with known behavior | Electrical Lead |
| CH32V nodes | Make in-house from released PCB set | Custom control seam is architecture-specific | Electrical Lead |
| ROS mission stack | Reuse and update | Builds on existing team software base while preserving guidebook field logic | Autonomy Lead |

## 2. Long-lead and critical procurement list
| Item | Supplier or source | Need-by date | Risk if late | Owner |
| --- | --- | --- | --- | --- |
| Sheet-metal sponsor slot | Sponsor shop | 2026-02-05 | Chassis and hopper fabrication slips | PM |
| BLDC motor replacements | Vendor | 2026-02-07 | Wheel build and spare coverage reduced | Electrical Lead |
| Battery cell batch | Approved battery source | 2026-02-01 | Pack build and test schedule risk | Electrical Lead |
| Specialty bearings and linear actuator hardware | Vendor | 2026-02-06 | Excavation assembly slips | Excavation Lead |

## 3. Fabrication readiness and controls
| Area | Current readiness | Required control or inspection | Notes |
| --- | --- | --- | --- |
| Chassis | Ready | Bend and weld inspection checkpoints | Sponsor coordination locked |
| Wheel module | Ready with watch item | Endurance note and alignment inspection | Reinforcement note pending |
| Hopper and dump assembly | Ready | Weld alignment and dump stop verification | Controlled on fixture |
| Battery pack build | Ready with safety controls | Cell matching, insulation, torque, thermal check | Mentor oversight required |

## 4. PRR-if-needed readiness summary
This project is not running a high-volume production line, so a formal PRR is not required as a standalone review. However, PRR-style readiness evidence is still captured for repeat-built items such as wheel modules, CH32V nodes, harnesses, and battery packs through fabrication controls, procedure release, inspection points, and builder qualification sign-offs. That readiness evidence is also what lets the team argue the rover is ready for UCF and then KSC without ad hoc build changes.

## 5. Supplier, schedule, and material risks
| Risk | Why it matters | Mitigation | Owner |
| --- | --- | --- | --- |
| Sponsor shop delay | Could hold chassis and hopper start | Reserve internal rough-cut backup and prioritize release package early | PM |
| Battery cell delivery variability | Could delay safe pack assembly | Order earlier and retain approved backup vendor | Electrical Lead |
| Late wheel reinforcement change | Could invalidate wheel fabrication sequence | Close endurance note before fabrication start | Mobility Lead |

## 6. Spares and contingency approach
| Item | Planned spare or backup approach | Reason |
| --- | --- | --- |
| Wheel corner hardware | Build one extra corner set | Supports damage and service risk |
| CH32V node boards | Fabricate spare node set | Protects integration schedule |
| Battery harness consumables | Hold spare connectors and wire stock | Protects pack and distribution rework |
| Hopper wear items | Keep replaceable wear surfaces on hand | Reduces excavation downtime |
| Reduced-camera operator kit | Hold the approved camera and cabling set only | Protects Comm Check discipline |