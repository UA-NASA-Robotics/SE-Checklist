# Phase B SEMP Update Example

## Use
Update the Systems Engineering Management Plan for formal subsystem ownership, configuration control, and preliminary design execution.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Systems and PM |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.5 updates planning baselines as preliminary design matures.
- Handbook Section 6.1 covers technical planning and Section 6.5 covers configuration management expectations once baselines are active.

## 1. Phase B planning objectives
This update formalizes subsystem ownership, configures the interface and requirements baselines for parallel preliminary design work, and sets the review logic for PDR. The main difference from Phase A is that IPTs now own lower-level design closure and analysis packages while Systems and PM protect the system baseline and cross-subsystem seams. For this example, the planning baseline also keeps the team aligned to guidebook-driven deliverables and field-readiness work such as the Systems Engineering Paper, Proof of Life evidence, Robot Data Specifications inputs, Comm Check readiness, and inspection closure.

## 2. Controlled baseline set
| Artifact | Current control authority | Change approval path | Notes |
| --- | --- | --- | --- |
| System requirements baseline | Systems Lead and PM | Systems board approval | Parent baseline inherited from Phase A |
| Allocated requirements baseline | Systems Lead with IPT leads | Systems board approval | Controlled subsystem flowdown |
| ICD set | Systems Lead and interface owners | Interface board approval | Critical seams only |
| Preliminary design description | Systems Lead | PM and systems approval | Main integrated design record |
| Subsystem design specifications | Owning IPT leads under systems control | IPT lead plus systems approval for seam-affecting changes | Lower-level design authority now formal |
| Verification cross-reference matrix | Test Lead and Systems Lead | Test and systems approval | Couples requirements to evidence |

## 3. Review and decision plan
| Review or board | Purpose | Cadence or date | Decision authority |
| --- | --- | --- | --- |
| Weekly systems board | Review cross-subsystem changes and open actions | Weekly | Systems Lead |
| Interface control board | Approve or reject ICD changes | Biweekly or as needed | Systems Lead and affected IPT leads |
| Risk review | Update top technical and safety risks | Weekly | PM and Systems Lead |
| PDR rehearsal | Dry run review content and actions | Two weeks before PDR | PM |
| PDR equivalent | Approve preliminary design baseline | 2026-01-28 | PM with advisor concurrence |

## 4. Subsystem ownership and systems integration rules
Mobility, excavation, electrical, autonomy, and test or operations each own their subsystem specifications, analyses, and local open issues. Systems owns the integrated requirement set, cross-subsystem traceability, ICD coherence, and the system-level PDR package. Any subsystem change that alters an allocated requirement, interface, safety control, or system-level performance assumption must go through systems review before it is treated as approved.

## 5. Technical performance and design-maturity measures
| Measure | Why it matters | Owner | Review cadence |
| --- | --- | --- | --- |
| Autonomous mission-thread completion rate | Tracks whether autonomy scope remains credible | Autonomy Lead | Weekly |
| Wheel wear and service time | Tracks mobility durability and maintainability | Mobility Lead | Weekly |
| Excavation cycle time and residual hopper material | Tracks payload-path performance | Excavation Lead | Weekly |
| Battery temperature rise under mission load | Tracks endurance and safety margin | Electrical Lead | Weekly |
| Timeout-safe response latency | Tracks motion safety | Electrical Lead | Weekly |
| Average bandwidth during representative operator use | Tracks communications compliance readiness | Systems Lead | Weekly |

## 6. Phase C entry actions
| Action | Why it is needed | Owner | Planned closure |
| --- | --- | --- | --- |
| Release stable subsystem interface drawings and message maps | Detailed design cannot proceed on ambiguous seams | Systems Lead | At PDR close |
| Close wheel and network watch-item tests | Detailed design should not carry major architecture doubt | Mobility Lead and Electrical Lead | Before Phase C start |
| Freeze pit, shutdown, and Comm Check procedures that affect access and packaging | Serviceability, communications, and safety affect detailed layout | Test Lead | Before detailed release |