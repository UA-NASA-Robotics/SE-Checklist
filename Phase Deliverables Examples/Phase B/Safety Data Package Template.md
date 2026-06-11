# Safety Data Package Example

## Use
Compile the safety evidence, hazards, controls, and open actions needed for Phase B design decisions and review readiness.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Test, Operations, and Safety plus Electrical |
| Later phases | Test, Operations, and Safety |

## NASA basis
- Handbook Section 3.5 calls for an appropriate level safety data package and a safety review in Phase B.
- Phase B should validate design decisions against safety, human factors, maintainability, and supportability.

## 1. Safety summary
The dominant safety drivers remain the custom Li-ion battery pack, motion-capable wheel modules, pinch and crush points in the excavation and dump hardware, BP-1 dust exposure during field handling, and student pit operations under time pressure. The current design has explicit safe-state logic, an accessible service disconnect, operator authority boundaries, and a growing evidence base, but enclosure sealing, battery connector thermal margin, final maintenance guard details, and field-ready PPE discipline remain open.

## 2. Hazard log
| Hazard ID | Hazard | Cause or exposure path | Current control | Residual concern | Owner |
| --- | --- | --- | --- | --- | --- |
| H-1 | Battery thermal event | Pack damage, overload, or charging error | Protected pack design, service disconnect, charge procedure | Connector heating margin still under review | Electrical Lead |
| H-2 | Uncontrolled rover motion | Lost command authority or software fault | Timeout-safe behavior, E-stop, supervised arming | Integrated timeout coverage still expanding | Electrical Lead |
| H-3 | Pinch or crush at excavation and dump linkage | Human contact during service or reset | Motion inhibit during service, guarded procedures, signage | Final access guard details still open | Excavation Lead |
| H-4 | Sharp-edge or cut hazard on sheet-metal structure | Service access around frame and wheel corners | Deburring standard and glove use | Final panel edge treatments still being finalized | Mobility Lead |
| H-5 | Unsafe battery handling in pit | Fast turnaround and student turnover | Printed battery procedure and trained pit crew | Training consistency must be maintained | Safety Lead |
| H-6 | Dust exposure or poor PPE discipline during field operations | BP-1 handling and cleanup under schedule pressure | PPE list, field cleanup procedure, and trained crew | External-event readiness still being matured | Operations Lead |

## 3. Safety evidence log
| Hazard ID | Evidence item | What it shows | Status |
| --- | --- | --- | --- |
| H-1 | Power test batch 2 | Pack and connector temperatures are trending within expected range | Open with actions |
| H-2 | Timeout injection test and E-stop demo | Motion authority can be removed quickly | Open with broader coverage needed |
| H-3 | Excavation service drill | Motion inhibit process is workable | Open |
| H-4 | Frame handling inspection | Most service edges are manageable after current finishing process | Open |
| H-5 | Battery training sign-off log | Core pit crew is trained on battery response procedure | Open |
| H-6 | PPE and cleanup rehearsal | Crew can handle dusty field turnover safely | Open |

## 4. Safety review inputs
| Input | Available | Notes |
| --- | --- | --- |
| Hazard log | Yes | Current as of Phase B risk review |
| E-stop behavior evidence | Yes | Timeout and hard-stop demo logged |
| Battery safety evidence | Yes | Thermal and protection evidence still growing |
| Procedure and training inputs | Yes | Draft pit, shutdown, and PPE procedures available |

## 5. Open actions and residual concerns
| ID | Action or concern | Impact if unresolved | Owner | Planned closure |
| --- | --- | --- | --- | --- |
| SAF-1 | Finalize connector strain relief and enclosure entry protection | Could weaken battery and power safety margin | Electrical Lead | Before PDR |
| SAF-2 | Freeze guarded service posture for excavation reset | Could expose unsafe manual interaction | Excavation Lead | Before PDR |
| SAF-3 | Re-run pit battery emergency drill with full crew | Could leave response uneven across operators | Safety Lead | Before external demo |
| SAF-4 | Freeze PPE and dust-cleanup kit for external events | Could weaken BP-1 field handling discipline | Operations Lead | Before PDR |