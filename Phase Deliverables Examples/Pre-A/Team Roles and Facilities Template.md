# Team Roles and Facilities Example

## Use
Record the people, skill mix, tooling, labs, mentors, and training needed to execute the preferred concept.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team led by PM |
| Later phases | PM plus all IPT leads |

## NASA basis
- Handbook Section 3.3 identifies roles, responsibilities, training, technical team composition, and unique facility or personnel requirements.

## 1. Current team structure
| Person or role | Current responsibility | Hours or availability | Skill gaps |
| --- | --- | --- | --- |
| PM | Schedule, budget, sponsor coordination | 8 hrs/week | Needs deeper configuration-control discipline |
| Systems Lead | Requirements, ConOps, architecture, integration logic | 10 hrs/week | Needs more formal interface tracking tools |
| Mobility Lead | Chassis, wheels, drive packaging | 9 hrs/week | Limited wheel fatigue analysis experience |
| Excavation Lead | Front loader, hopper, dump mechanism | 8 hrs/week | Needs actuator duty-cycle test data |
| Electrical Lead | Battery, power distribution, Ethernet nodes, harnessing | 10 hrs/week | Needs more battery pack validation time |
| Autonomy Lead | ROS mission logic, localization, operator interface | 12 hrs/week | Needs more field testing and communications-budget discipline |
| Test and Safety Lead | Test plans, safety procedures, review checklists | 7 hrs/week | Needs stronger data logging discipline |
| Manufacturing mentor | Sheet-metal and jigging advice | 2 hrs/week | Not always available on short notice |

## 2. Planned IPT split for later phases
| IPT | Lead | Scope | Interfaces that need active systems coordination |
| --- | --- | --- | --- |
| Systems and PM | Systems Lead and PM | Baselines, integration, reviews, schedule | All subsystem seams |
| Mobility and Structures | Mobility Lead | Frame, wheel modules, packaging | Excavation mounts, power routing |
| Excavation and Material Handling | Excavation Lead | Front loader, hopper, dump hardware | Chassis structure, controls, power |
| Electrical and Avionics | Electrical Lead | Battery, power distribution, Ethernet nodes, wiring | All powered hardware and sensing |
| Autonomy and Controls | Autonomy Lead | ROS stack, state estimation, command layer | Operator station, Ethernet network |
| Test, Operations, and Safety | Test Lead | Test execution, pit readiness, procedures | All subsystems during integration |

## 3. Required skills by concept area
| Area | Needed skills | Do we have them now | If not, plan to close gap |
| --- | --- | --- | --- |
| Mobility | Sheet-metal design, traction testing, wheel assembly | Partially | Use mentor reviews and simple fatigue testing |
| Excavation | Linkage sizing, actuator integration, debris management | Partially | Build bench rig early |
| Electrical | Battery assembly, harnessing, protection design, embedded interfaces | Partially | Add design review with battery mentor |
| Autonomy | ROS integration, localization, mission logic, recovery behavior | Yes, but thinly staffed | Focus scope and automate replay testing |
| Test and safety | Test planning, logging, procedures, pit drills | Partially | Build repeatable checklists and dry runs |

## 4. Facilities, tooling, and special equipment
| Need | Why it is needed | Availability | Constraint or lead time | Owner |
| --- | --- | --- | --- | --- |
| Sheet-metal brake and shear | Frame and wheel fabrication | Sponsor shop | Requires scheduled access | Mobility Lead |
| Welding equipment | Brackets and reinforced frame joints | Campus shop | Limited evening access | Mobility Lead |
| Simulant test box | Mobility and excavation proof tests | Team-built | Must be refreshed and maintained | Test Lead |
| Battery build and load-test bench | Safe pack bring-up and verification | Electrical lab | Mentor oversight required | Electrical Lead |
| Network test bench | Ethernet node and ODrive integration | Electronics lab | Available | Electrical Lead |

## 5. Training needs
| Training topic | Who needs it | Required before which milestone |
| --- | --- | --- |
| Battery pack assembly and charging safety | Electrical team and PM | Before powered pack prototype |
| ODrive tuning and recovery | Electrical and mobility teams | Before integrated drive test |
| ROS deployment and log capture | Autonomy and systems teams | Before first full mission rehearsal |
| Shop safety for sheet metal and welding | Mobility and excavation teams | Before chassis fabrication |
| Field operating procedure and E-stop drills | Whole drive team | Before internal review rehearsal |
| Comm Check, PPE, and autonomy-attempt callout drill | Drive crew and systems observer | Before first external field rehearsal |

## 6. External support
| Mentor, lab, sponsor, or vendor | Support needed | Risk if unavailable |
| --- | --- | --- |
| Manufacturing sponsor | Sheet-metal fabrication support | Frame and wheel schedule slips |
| Faculty advisor | Technical review and escalation support | Weaker gate discipline |
| Battery safety mentor | Pack review and safe test oversight | Safety approval delays |
| ODrive vendor documentation and community | Motor-control setup guidance | Longer wheel integration debug time |
| Competition-operations volunteers and field mentors | External event rehearsal realism and rule interpretation | Weaker UCF or KSC readiness |