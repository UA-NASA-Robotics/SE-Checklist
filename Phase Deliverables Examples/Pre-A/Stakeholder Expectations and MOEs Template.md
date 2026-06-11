# Stakeholder Expectations and MOEs Example

## Use
Capture the problem, stakeholders, goals, objectives, and measures of effectiveness before the team baselines its preferred concept.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team led by Systems and PM |
| Later phases | Systems and PM owns the baseline; each IPT owns supporting evidence |

## NASA basis
- Handbook Section 3.3.
- Handbook Section 4.1.1.2.3 through 4.1.1.2.10.

## Tailoring note for Lunabotics
Treat the guidebook, judges, NASA subject matter experts, operators, maintainers, faculty advisors, safety reviewers, sponsors, industry mentors, and shop mentors as stakeholders.

## Document info
| Field | Value |
| --- | --- |
| Project | LunaMiner 2025 Example Rover |
| Version | 0.7 |
| Date | 2025-10-08 |
| Owner | Systems Lead |
| Reviewers | PM, Mobility Lead, Excavation Lead, Electrical Lead, Autonomy Lead, Safety Lead |

## 1. Need statement
The team needs a student-built Lunabotics rover that can support simulated lunar construction operations by excavating BP-1 simulant, transporting it without bulldozing, and placing it into a legal berm target area at competitive levels while also scoring meaningful autonomy points and remaining manufacturable, maintainable, inspection-ready, and safe within one academic season.

## 2. Stakeholder list
| Stakeholder | What they need or care about | Life-cycle phase affected | Owner for follow-up |
| --- | --- | --- | --- |
| Competition judges and NASA reviewers | High scoring performance, visible systems engineering discipline, rule compliance | All phases | PM |
| Artemis mission stakeholders | Credible berm-building relevance for blast or ejecta protection, thermal shading, and radiation shielding | Pre-A through final reporting | Systems Lead |
| Drive team operators | Predictable behavior, low-latency overrides, readable telemetry | Pre-A through operations | Autonomy Lead |
| Safety reviewers and inspection leads | Safe battery system, compliant E-stop behavior, guarded mechanisms, inspectable wiring, clear lifting points | Pre-A through competition | Safety Lead |
| Faculty advisors | Credible technical process, educational value, controlled risk | Pre-A through review gates | Systems Lead |
| Industry mentors and community partners | Visible workforce development and credible STEM engagement | Pre-A through required deliverables | PM |
| Manufacturing mentors | Fabricable geometry, accessible tolerances, realistic material choices | Pre-A through build | Mobility Lead |
| Electrical team | Stable power architecture, manageable harnessing, testable interfaces | Pre-A through integration | Electrical Lead |
| Autonomy team | Clear sensing and command boundaries, reliable low-level control, repeatable test environment | Pre-A through field testing | Autonomy Lead |
| Maintainers | Fast wheel, actuator, and controller replacement between test runs | Phase A through operations | Test Lead |

## 3. Goals
| Goal ID | Goal statement | Linked need | Rationale |
| --- | --- | --- | --- |
| G-1 | Deliver a rover that can excavate and deposit enough simulant to remain competitive in berm-building scoring. | Need statement | Berm productivity is the primary mission outcome. |
| G-2 | Emphasize autonomy in a way that improves score without making the system too brittle to field. | Need statement | Autonomy is a differentiator, but only if it survives real field conditions. |
| G-3 | Use an architecture that can be built and debugged by a student team in one season. | Need statement | Overly complex concepts threaten schedule and integration success. |
| G-4 | Keep safety and maintainability visible design drivers, not cleanup tasks at the end. | Need statement | Unsafe or unmaintainable systems fail before they ever score. |
| G-5 | Keep the team on track to submit all required guidebook deliverables and qualify for onsite events. | Need statement | A technically strong rover still fails if the team misses required submissions. |

## 4. Objectives
| Objective ID | Objective statement | Linked goal | Measure or target | Source | Status |
| --- | --- | --- | --- | --- | --- |
| O-1 | Excavate, transport, and deposit meaningful BP-1 simulant mass into the legal construction target in a single run. | G-1 | At least 25 kg deposited in one nominal run | Team scoring study | Proposed |
| O-2 | Complete at least one full outbound, excavation-entry, return, and dump-alignment sequence with no manual driving input. | G-2 | One hands-free autonomous scoring cycle per run | Competition strategy workshop | Proposed |
| O-3 | Traverse loose simulant and field obstacles without immobilization in most test runs. | G-1 | More than 90 percent traverse success in representative tests | Mobility test goals | Proposed |
| O-4 | Replace a failed wheel-side controller or wheel module quickly in pit conditions. | G-3 | Under 15 minutes with standard pit tools | Pit operations lessons learned | Proposed |
| O-5 | Pass battery, communications, and electrical safety review without a major redesign late in the season. | G-4 | Zero major safety or comm-check findings at internal review | Safety lead guidance | Proposed |
| O-6 | Keep the baseline architecture within the team's expected fabrication and integration capacity. | G-3 | No subsystem requires unavailable tooling or external full redesign | PM planning basis | Proposed |
| O-7 | Submit all required guidebook deliverables in time to remain in the challenge and reach the onsite season. | G-5 | Required reports and videos delivered by the guidebook deadlines | PM planning basis | Proposed |

## 5. Measures of effectiveness
| MOE ID | Measure of success from stakeholder point of view | Linked objective | Success threshold | Evidence source |
| --- | --- | --- | --- | --- |
| MOE-1 | Deposited simulant mass per run | O-1 | At least 25 kg in a nominal scoring run | Integrated field test |
| MOE-2 | Autonomous mission completion | O-2 | One end-to-end autonomous cycle with only supervisory input | Full mission demo |
| MOE-3 | Mobility robustness | O-3 | No immobilization in 9 of 10 representative traverse tests | Mobility test log |
| MOE-4 | Serviceability | O-4 | Wheel or controller swap under 15 minutes | Pit drill demonstration |
| MOE-5 | Safety review readiness | O-5 | Internal safety review passes with only minor actions | Review record |
| MOE-6 | Program deliverable readiness | O-7 | STEM, systems engineering, proof-of-life, and robot data deliverables submitted on schedule | Submission tracker |

## 6. Assumptions and constraints
| ID | Assumption or constraint | Why it matters | Owner |
| --- | --- | --- | --- |
| A-1 | The rover must stay within current Lunabotics size, mass, communications, power, and safety constraints. | Rules drive volume, inspection, operations design, and scoring eligibility. | PM |
| A-2 | The team will use a 4-wheel independently driven mobility base in final comparison studies. | This bounds layout and traction options. | Systems Lead |
| A-3 | The team can fabricate sheet-metal structure and wheel hardware in-house or with sponsor support. | The concept depends on bent and welded sheet components. | Mobility Lead |
| A-4 | Custom Ethernet control hardware will be retained unless latency or reliability evidence is poor. | This affects electronics architecture and software integration. | Electrical Lead |
| A-5 | ROS will remain the mission and autonomy framework. | This shapes software integration and staffing. | Autonomy Lead |
| A-6 | Battery packs will be custom assembled and must support a full run plus margin. | Energy storage drives safety, packaging, and test burden. | Electrical Lead |
| A-7 | The team must operate through UCF qualification before any KSC finals run. | Event structure affects schedule, logistics, and test readiness. | PM |

## 7. Descope options
- Keep the 4-wheel mobility and hopper architecture but reduce autonomy to supervised outbound and return navigation only.
- Reduce hopper capacity if the full payload target causes structural or traction problems.
- Replace the custom excavation motion sequence with a simpler manually commanded cycle if linear actuator coordination is not mature enough.
- Retain the ROS autonomy stack but temporarily replace custom Ethernet switching hardware with a simpler commercial bridge if network robustness lags.

## 8. Stakeholder commitment record
| Reviewer | Decision | Comments | Date |
| --- | --- | --- | --- |
| PM | Approve | Mission need and success logic are clear enough for concept trades. | 2025-10-08 |
| Faculty advisor | Approve with comment | Keep battery safety visible in every follow-on package. | 2025-10-08 |
| Safety lead | Approve | Add explicit E-stop and charging assumptions to requirements. | 2025-10-08 |
| Mobility lead | Approve | Wheel durability needs direct test evidence before final commitment. | 2025-10-08 |

## 9. Decision log and lessons learned
| Date | Decision or lesson | Why it matters later |
| --- | --- | --- |
| 2025-09-14 | Berm-building scoring plus autonomy was selected as the dominant mission framing, not excavation throughput alone. | Architecture must support both payload delivery and reliable zone-to-zone navigation. |
| 2025-09-28 | Maintainability was elevated to a top-level objective after prior-season pit delays. | Wheel, controller, and actuator packaging must support fast service. |
| 2025-10-05 | Custom Ethernet control was kept in scope, but only with explicit fallback options and a clear path to Comm Check compliance. | Electronics and software plans must include a backup integration path. |