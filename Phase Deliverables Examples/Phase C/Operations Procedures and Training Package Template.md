# Operations Procedures and Training Package Example

## Use
Baseline the field operations procedures, maintenance procedures, staffing logic, and qualification expectations needed for the released product.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Test, Operations, and Safety |
| Later phases | Test, Operations, and Safety |

## NASA basis
- Handbook Section 3.6 states that training requirements and preliminary mission operations procedures are created and baselined in this phase.
- Human subjects and representative users should inform operations evaluations.

## 1. Procedure baseline summary
The package now controls startup, shutdown, battery handling, module replacement, anomaly logging, autonomy handoff, Comm Check posture, and field-ready checklists. These procedures are tied to the released rover configuration rather than earlier prototypes and are written around the guidebook's actual field flow: inspection, setup, hands-free autonomy callouts, run execution, and post-run cleanup.

## 2. Procedure index
| Procedure ID | Procedure title | Intended user | Release status |
| --- | --- | --- | --- |
| OPS-01 | Startup and arm procedure | Drive crew | Released |
| OPS-02 | Safe shutdown and battery isolation | Drive and safety crew | Released |
| OPS-03 | Wheel module replacement | Mobility and pit crew | Released |
| OPS-04 | Node board replacement and harness check | Electrical and pit crew | Released |
| OPS-05 | Autonomy-to-manual handoff | Driver and autonomy support | Released |
| OPS-06 | Post-run inspection and anomaly tag | Systems and test crew | Released |
| OPS-07 | Comm Check and wireless configuration verification | Systems and autonomy crew | Released |

## 3. Staffing and authority assignments
| Role | Responsibility | Qualification needed |
| --- | --- | --- |
| Driver | Mission authority during active run | Drive qualification and handoff drill |
| Safety operator | E-stop authority and pit safety | Safety qualification |
| Pit maintainer | Module swap and inspection support | Subsystem-specific procedure sign-off |
| Systems observer | Log and anomaly tracking | Procedure and config awareness |
| Communications observer | Bandwidth and camera configuration discipline | Comm Check walkthrough |

## 4. Training and qualification record
| Training item | Who needs it | Closure evidence |
| --- | --- | --- |
| Battery emergency response | Whole pit crew | Signed training sheet |
| Wheel and node swap drill | Mobility and electrical crew | Timed dry-run record |
| Autonomy handoff and UI state recognition | Driver and autonomy team | Rehearsal sign-off |
| Startup and shutdown checklist discipline | Drive and safety crew | Checklist walkthrough |
| Autonomy-attempt callout and Comm Check drill | Driver, systems observer, communications observer | Venue-style rehearsal sign-off |

## 5. Field support, spares, and readiness checks
| Item | Why it matters | Owner |
| --- | --- | --- |
| Spare wheel module | Protects mission continuity after corner damage | Mobility Lead |
| Spare CH32V nodes and harness sections | Protects control-system recovery | Electrical Lead |
| Charger and battery-safe station | Protects pit operations | Safety Lead |
| Printed readiness checklist | Standardizes field entry | Test Lead |
| PPE and dust-control kit | Supports BP-1 field handling and venue entry | Safety Lead |

## 6. Open operations issues
| Issue | Impact if unresolved | Owner | Planned closure |
| --- | --- | --- | --- |
| Final field cart and transport posture | Could complicate safe movement and staging | Operations Lead | Before first full external demo |
| Final UI color and fault wording review | Could slow recovery decisions | Autonomy Lead | Before SIR |
| Final venue-ready PPE and staffing roster | Could delay external event execution | Operations Lead | Before SIR |