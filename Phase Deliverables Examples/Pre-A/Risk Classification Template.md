# Risk Classification Example

## Use
Define the project criticality and documentation rigor the team should use for design, test, and review decisions.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Pre-A | Whole team led by PM and safety leads |
| Later phases | Systems and PM plus Test, Operations, and Safety |

## NASA basis
- Handbook Section 3.3 calls for identifying risk classification.
- Handbook Section 3.11 discusses tailoring and risk posture.

## Tailoring note for Lunabotics
NASA payload classes may not map directly to a student robot. Use this template to document an internal criticality scheme that drives the rigor of reviews, tests, and safety controls. For this example, the classification also has to respect guidebook realities such as the 80 kg class pressure, hands-free autonomy claims, Comm Check readiness, and the UCF-to-KSC event sequence.

## 1. Project criticality summary
| Area | Team-defined class | Rationale |
| --- | --- | --- |
| Safety criticality | High | Custom battery packs, moving excavation hardware, and wheel power require disciplined controls. |
| Mission or scoring criticality | High | A single major subsystem failure can zero a run. |
| Schedule criticality | High | One academic-season build window leaves little integration slack. |
| Cost exposure | Medium | The team can absorb some redesign, but not repeated subsystem rebuilds. |
| Single-point failure tolerance | Low | The architecture has several dominant single-point controllers and actuators. |

## 2. Drivers of classification
| Driver | Description of concern | Evidence or rule source |
| --- | --- | --- |
| Competition rules | Size, mass, communications, safety, and operations rules must be met exactly | Competition handbook |
| Safety hazard | Battery energy, sharp sheet metal, rotating wheels, linear actuators | Internal safety review history |
| Limited fabrication window | Late redesign would likely miss test time | PM schedule model |
| Novel technology | Custom Ethernet control and custom battery systems add development burden | Team architecture choice |

## 3. Tailoring decisions
| Decision area | Chosen rigor level | Why this level is appropriate |
| --- | --- | --- |
| Documentation depth | Moderate | Enough rigor to preserve decisions without drowning the team |
| Test evidence required before build | High for wheels, battery, and Ethernet control | These are architecture-killing risks if left vague |
| Review formality | Moderate-high | Pre-A and Phase A gate reviews should use defined entrance and exit criteria |
| Configuration control | Moderate | Baseline documents and interfaces need approval before change |
| Redundancy expectations | Selective | Full redundancy is unrealistic, but safe-state and rapid replacement are required |

## 4. Approval
| Name | Role | Approval or comments | Date |
| --- | --- | --- | --- |
| PM | Project manager | Approve | 2025-10-09 |
| Safety Lead | Safety lead | Approve; battery and E-stop reviews remain mandatory | 2025-10-09 |
| Faculty advisor | Technical advisor | Approve | 2025-10-09 |