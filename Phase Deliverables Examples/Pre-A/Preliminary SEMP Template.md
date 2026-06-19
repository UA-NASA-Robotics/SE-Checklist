# Preliminary SEMP Example

## Use
Create the Systems Engineering Management Plan that governs how the team manages technical work in Pre-A and Phase A. This document is the team's authority for technical planning, review strategy, configuration management approach, and risk handling. It must be written with enough specificity that a reviewer can determine whether the team is following it.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team led by Systems and PM |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.3 calls for a preliminary SEMP.
- Handbook life-cycle maturity figure shows SEMP preliminary in Pre-A and baselined in Phase A.
- Handbook Chapter 6 technical planning guidance.

## 1. Project scope and purpose
The project is developing a Lunabotics rover that combines a 4-wheel front-loaded excavation concept, an onboard dump hopper, and an autonomy-focused mission profile for Artemis-relevant berm building with BP-1 simulant. This preliminary SEMP controls how the team will compare architectures, document evidence, manage risks, prepare an MCR-equivalent decision package, and keep the early concept aligned with the guidebook's required submissions and UCF-to-KSC event flow.

## 2. Technical baselines and deliverables
| Baseline or deliverable | Planned owner | Planned review point |
| --- | --- | --- |
| Stakeholder expectations | Systems Lead and PM | Internal concept review |
| ConOps | Systems Lead and Operations Lead | Internal concept review |
| Preliminary requirements | Systems Lead | MCR-equivalent |
| Preferred architecture | Whole team led by Systems and PM | MCR-equivalent |
| Submission and competition evidence plan | PM and Systems Lead | MCR-equivalent |

## 3. Review plan
| Review | Purpose | Planned date | Entrance criteria | Exit criteria |
| --- | --- | --- | --- | --- |
| Architecture trade review | Narrow concept space and confirm comparison criteria | 2025-10-03 | Alternative concepts and criteria are documented | One preferred concept emerges with follow-on actions |
| Team concept review / MCR equivalent | Decide whether to enter Phase A with the selected concept | 2025-10-28 | Stakeholders, ConOps, risks, TRA, TDP, and proposal package are complete enough to review | Decision to proceed, proceed with actions, or rework |

## 4. Requirements and interface management approach
Requirements will be stored as markdown tables in this repository and numbered under a simple `SYS-`, `IF-`, and `C-` convention. Systems owns the top-level list. Any requirement change after the trade review must record the reason, affected subsystem, and linked evidence. Interfaces discovered during ConOps walkthroughs and bench testing will be captured in the preliminary requirements set and matured into a controlled register in Phase A. Particular attention is paid to guidebook-driven constraints such as stowed volume, 80 kg mass, legal target-area placement, hands-free autonomy rules, and IEEE 802.11 communications.

## 5. Technical risk management approach
The team will keep a single technical risk register reviewed weekly at the systems meeting. Risks will be colored red, yellow, or green using team-defined likelihood and impact logic. Red risks must have an owner, a retirement test or analysis, and a fallback or descope option before MCR.

## 6. Decision and trade-study approach
Formal AoA records are required for architecture-level choices: drivetrain concept, excavation concept, controls network concept, and autonomy scope. Smaller part decisions may be handled in subsystem notes unless they change mission-level behavior, packaging, or safety posture. Trade records will live in this repository under the active deliverables and related analysis notes.

## 7. Data and configuration approach
This repository is the baseline document store for stakeholder, requirements, ConOps, risk, and review materials. Systems and PM approve changes to baselined concept documents. Subsystem sketches and calculations may live in working folders, but the decision-driving summaries must be captured here before a gate review.

## 8. Models, tools, and measures
| Tool or model | Why it is needed | Owner |
| --- | --- | --- |
| CAD layout model | Confirms packaging, center of mass trends, and service access | Systems Lead |
| Soil-box and traction spreadsheet | Estimates mobility performance and wheel loads | Mobility Lead |
| Excavation linkage sizing sheet | Checks actuator force and cycle assumptions | Excavation Lead |
| Ethernet bench test harness | Measures message timing and fault behavior | Electrical Lead |
| ROS mission scripts and bag replay tools | Exercises autonomy logic and state estimation | Autonomy Lead |
| Power budget sheet | Tracks energy and peak current assumptions | Electrical Lead |
| Submission calendar and review tracker | Keeps STEM Industry Plan, Systems Engineering Paper, Proof of Life, and Robot Data Specifications aligned with design maturity | PM |

## 9. Phase A update list
- Freeze the top-level requirement set with explicit verification methods.
- Replace preliminary interface notes with a controlled interface register.
- Convert the preliminary risk and technology plans into baselined Phase A management products.
- Add explicit review entrance and exit criteria for SRR and MDR or SDR.
- Freeze the initial guidebook-compliance strategy for Comm Check, inspection closure, and official deliverables.