# Maintenance Manual Example

## Use
Provide the controlled guide for inspection, service, repair, and return-to-ready checks on the assembled rover.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Owning IPT leads plus Operations |
| Later phases | Owning IPTs and maintenance crew |

## NASA basis
- Handbook Section 3.7 calls for maintenance manuals to be prepared and baselined.
- Service procedures should protect the as-built configuration and the safety controls established during integration.

## 1. Maintenance philosophy and access rules
Only approved maintainers may service battery, control, or motion-critical hardware. Any change that alters the as-built configuration must be entered in the discrepancy or configuration log before the rover returns to ready status. Maintenance actions must preserve the guidebook-ready field configuration rather than creating ad hoc variants between UCF, KSC, or demo events.

## 2. Scheduled inspections
| Interval or trigger | Inspection | Owner | Record needed |
| --- | --- | --- | --- |
| Before each run | Battery latch, harness guards, dump linkage freedom, approved camera set | Safety and owning IPT lead | Pre-run sheet |
| After each run | Wheel-corner wear, connector temperature review, and BP-1 cleanup | Mobility and Electrical | Post-run sheet |
| Daily | Full fastener and cable walkdown | Systems Lead | Daily maintenance record |

## 3. Corrective maintenance procedure index
| Procedure ID | Procedure | Owning team | Release status |
| --- | --- | --- | --- |
| MNT-01 | Wheel corner swap | Mobility | Released |
| MNT-02 | Node board replacement and harness continuity | Electrical | Released |
| MNT-03 | Hopper switch and stop adjustment | Excavation | Released |

## 4. Tools, spares, and replaceable items
| Item | Why it is needed | Storage or control note |
| --- | --- | --- |
| Spare wheel corner | Restores mobility after corner failure | Pit crate A |
| Spare node board kit | Restores control network quickly | ESD box |
| Harness guard bracket set | Repairs abrasion-protection path | Hardware drawer D |

## 5. Post-maintenance return-to-ready checks
| Check | Why it matters | Approval authority |
| --- | --- | --- |
| Safe-state test | Confirms control integrity after service | Electrical Lead |
| Motion and alignment check | Confirms drivetrain and structure behavior | Mobility Lead |
| Configuration log update | Preserves as-built traceability | Systems Lead |