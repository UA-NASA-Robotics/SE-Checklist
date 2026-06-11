# Subsystem Design Specification Example

## Use
Capture the preliminary design specification for one subsystem or major end item.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Owning IPT lead |
| Later phases | Owning IPT |

## NASA basis
- Handbook Section 3.5 calls for system and subsystem design specifications in Phase B.
- Preliminary design must be specific enough to support firm schedule and cost estimates and downstream detailed design.

## 1. Document info
| Field | Value |
| --- | --- |
| Subsystem | Mobility and Structures |
| Version | 0.9 |
| Date | 2026-01-06 |
| Owner | Mobility Lead |

## 2. Scope and mission role
The mobility and structures subsystem provides the load-bearing frame, wheel modules, drive mounting geometry, and service access that allow the rover to traverse the Obstacle Zone, carry the excavation and hopper loads, stay inside the current class envelope, and support fast field maintenance.

## 3. Applicable allocated requirements
| Requirement ID | Requirement statement | Verification method | Status |
| --- | --- | --- | --- |
| ALLOC-004A | The mobility subsystem shall sustain representative loose-simulant traverse performance without immobilization in 9 of 10 test runs. | Test | Baselined |
| ALLOC-011A | The mobility and structures subsystem shall permit replacement of a wheel module or wheel-side controller within 15 min using standard pit tools. | Demonstration | Baselined |
| DER-SS1-01 | The wheel module shall be removable without disturbing the main battery pack installation. | Demonstration | Baselined |
| ALLOC-014A | The structures element shall preserve visible E-stop access and safe human handling provisions during setup and recovery. | Demonstration and inspection | Baselined |

## 4. Preliminary design description
| Area | Current design approach | Why it was selected | Key assumption |
| --- | --- | --- | --- |
| Structure or packaging | Sheet-metal chassis with corner module interfaces | Good sponsor fit and clear mounting surfaces | Bending and welding support remain available |
| Controls or logic | Independent wheel drive with networked supervisory control | Supports autonomy and recovery behavior | Low-level wheel control path remains stable |
| Power or thermal | Wheel-side hardware kept outside main battery enclosure and accessible for service | Improves maintainability and thermal exposure | Debris ingress can be managed with guards and routing |

## 5. Interfaces
| Interface ID | Boundary | What is exchanged | ICD reference | Notes |
| --- | --- | --- | --- | --- |
| ICD-03 | CH32V node to wheel controller | Supervisory command, status, faults | ICD-03 | Dominant mobility control seam |
| ICD-04 | Power distribution to wheel modules | Power and protection | ICD-04 | Fuse and current path coordination required |
| ICD-05 | Chassis mount to excavation frame | Structure and alignment constraints | ICD-05 | Must preserve excavation geometry |

## 6. Analyses, prototypes, and evidence
| Evidence item | What it showed | Remaining limitation |
| --- | --- | --- |
| Endurance wheel run set B | Current wheel concept is promising across repeated loose-simulant traverses | Longer abrasive life still unknown |
| Module swap drill | Wheel module serviceability target is achievable with current packaging | Controller-side cabling still needs cleaner routing |
| Frame stiffness review | Sheet-metal concept supports major loads in current layout | Needs final mass distribution update |

## 7. Open issues and risks
| ID | Issue or risk | Planned closure | Owner |
| --- | --- | --- | --- |
| MOB-1 | Final grouser reinforcement pattern is not frozen | Endurance test closeout before PDR | Mobility Lead |
| MOB-2 | Debris protection around harness near wheel corners needs refinement | Before detailed bracket release | Mobility Lead |

## 8. Inputs to Phase C
Phase C needs released wheel module drawings, final corner-mount geometry, service-tool list, validated inspection criteria for wheel wear and spoke retention, and the final lifting or handling notes needed for guidebook-style field setup.