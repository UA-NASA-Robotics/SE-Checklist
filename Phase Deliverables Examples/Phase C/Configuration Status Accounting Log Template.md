# Configuration Status Accounting Log Example

## Use
Track the release status of controlled items, approved changes, deviations, and unresolved configuration actions in the Phase C product baseline.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems and PM with configuration owner |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.6 states that configuration management continues as detailed interfaces and product releases are defined.
- Chapter 6 configuration management guidance requires visibility into what is approved, changed, or deferred.

## 1. Baseline summary
The controlled Phase C baseline includes released mechanical drawings, electrical schematics, CH32V board and firmware revisions, ROS package tags, procedure packs, and interface documents. Systems and PM approve system-level changes, while subsystem leads may propose changes through the change log. The released baseline is specifically intended to support guidebook-compliant field use, including the reduced-camera posture, legal target-area execution, and UCF-to-KSC readiness flow.

## 2. Controlled item status
| Item ID | Item | Current released version | Status owner | Current status |
| --- | --- | --- | --- | --- |
| CSA-01 | Chassis drawing package | Rev B | Mobility Lead | Released |
| CSA-02 | Hopper assembly package | Rev A | Excavation Lead | Released |
| CSA-03 | Power distribution package | Rev B | Electrical Lead | Released |
| CSA-04 | CH32V node firmware | v0.9.2 | Electrical Lead | Released candidate |
| CSA-05 | ROS mission stack | v1.0.0-rc1 | Autonomy Lead | Released candidate |
| CSA-06 | Procedure pack C-01 | Rev A | Test Lead | Released |

## 3. Approved change log
| Change ID | Change summary | Approval date | Approval authority | Implemented? |
| --- | --- | --- | --- | --- |
| CHG-21 | Added explicit battery connector temperature telemetry | 2026-02-02 | Systems Lead and Electrical Lead | Yes |
| CHG-22 | Updated operator UI mode-state naming and reduced-camera configuration note | 2026-02-03 | Systems Lead and Autonomy Lead | Yes |
| CHG-23 | Updated hopper dump stop geometry note | 2026-02-04 | Systems Lead and Excavation Lead | Yes |

## 4. Pending changes, waivers, or deviations
| ID | Item affected | Why it remains open | Planned closure |
| --- | --- | --- | --- |
| P-01 | Battery enclosure release note | Awaiting final fit check | Before SIR |
| P-02 | Wheel release note | Awaiting final endurance summary | Before SIR |

## 5. Audit readiness and record gaps
| Gap | Why it matters | Owner | Planned closure |
| --- | --- | --- | --- |
| Final release tag note for operator UI package | Product baseline needs exact release trace | Autonomy Lead | Before CDR close |
| Final sign-off record for battery builder qualification | Safety package expects explicit evidence | Safety Lead | Before SIR |