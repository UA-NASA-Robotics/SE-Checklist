# Baselined SEMP Example

## Use
Create the baselined Systems Engineering Management Plan for how the team will control technical work after Phase A.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.4 calls for plans, including the SEMP, to be baselined in Phase A.
- Handbook life-cycle maturity guidance shows the SEMP moving from preliminary to baselined in this phase.
- Handbook Chapter 6 provides the technical planning framework.

## 1. Project scope and success logic
The project is baselining a Lunabotics rover architecture that can be taken into preliminary design without reopening core mission decisions every week. This plan controls the top-level requirements, system architecture, interfaces, risk management, and review process so that Phase B work can focus on subsystem design depth rather than redefining the whole rover. For this example, success also means staying aligned with the guidebook submission chain and the eventual UCF-to-KSC event sequence.

## 2. Technical baselines and controlled artifacts
| Baseline or artifact | Planned owner | Approval authority | Review point |
| --- | --- | --- | --- |
| Top-level requirements | Systems Lead | PM and Systems Lead | SRR |
| System architecture | Systems Lead | PM and Systems Lead | MDR or SDR |
| Interface register | Systems Lead with interface owners | PM and Systems Lead | MDR or SDR |
| Risk baseline | Systems Lead with risk owners | PM | SRR and MDR or SDR |
| Verification and validation plan | Test Lead with Systems support | PM and Systems Lead | SRR |
| Guidebook compliance and submission plan | PM and Systems Lead | PM and Systems Lead | SRR and MDR or SDR |

## 3. Review plan
| Review | Purpose | Planned date | Entrance criteria | Exit criteria |
| --- | --- | --- | --- | --- |
| SRR equivalent | Validate clarity, traceability, and achievability of the system requirement baseline | 2025-12-05 | Baseline requirements, interfaces, risk register, and V and V plan are reviewable | Requirement baseline approved or approved with bounded actions |
| MDR or SDR equivalent | Confirm the system architecture and first allocation are ready for preliminary design | 2025-12-19 | Architecture baseline, allocation matrix, interface register, TRA update, and TDP update are reviewable | Architecture baseline approved for Phase B entry |

## 4. Requirements and interface management approach
Requirements and interfaces are stored in this repository and owned at the system level by Systems and PM. Proposed changes after baseline approval must identify the affected documents, impacted subsystem owners, verification consequences, and schedule effect. No subsystem may silently redefine a system requirement or interface in local notes.

## 5. Risk and issue management approach
Technical risks, architecture issues, and open actions are reviewed weekly at the systems meeting and explicitly at each gate review. Red risks require an owner, a retirement event, and a fallback path. Action items from SRR and MDR or SDR remain open until a responsible lead shows evidence-based closure.

## 6. Data and configuration management approach
Baselined system documents live in this repository. Working CAD, firmware, and ROS packages may live elsewhere during day-to-day design, but any change that affects the system baseline must be reflected here before it is considered approved. Systems and PM together hold change approval authority for system-level artifacts.

## 7. Models, tools, and technical performance measures
| Tool, model, or measure | Why it matters | Owner |
| --- | --- | --- |
| CAD master layout | Controls packaging, service access, and envelope growth | Systems Lead |
| Wheel and soil test data set | Tracks mobility maturity | Mobility Lead |
| Excavation cycle-time and load logs | Tracks excavation maturity | Excavation Lead |
| Ethernet timing bench | Tracks control-network maturity | Electrical Lead |
| Power budget and battery thermal model | Tracks endurance and safety margin | Electrical Lead |
| Autonomy route completion rate | Tracks mission automation maturity | Autonomy Lead |
| Average operator-station bandwidth posture | Tracks communications compliance readiness | Systems Lead |

## 8. Phase B entry actions
| Action | Why it is needed | Owner | Due date |
| --- | --- | --- | --- |
| Freeze subsystem packaging envelopes | Prevents uncontrolled geometry churn | Systems Lead | 2026-01-08 |
| Finalize first detailed interface control sheets for wheel and actuator nodes | Reduces embedded integration ambiguity | Electrical Lead | 2026-01-12 |
| Start repeatable wheel and hopper endurance campaigns | Converts architecture confidence into preliminary design evidence | Mobility Lead and Excavation Lead | 2026-01-15 |
| Close final localization sensor downselect | Enables compute and harness design maturity | Autonomy Lead | 2026-01-10 |
| Freeze the initial reduced-camera and Comm Check posture | Keeps Phase B planning aligned to guidebook communications limits | Systems Lead | 2026-01-12 |