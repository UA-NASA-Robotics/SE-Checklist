# CDR Readiness Package Example

## Use
Prepare the team's Critical Design Review equivalent at the point where the detailed design is ready for release and fabrication.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems and PM with all IPT leads |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.6 identifies CDR as the main detailed-design review in this phase.
- CDR should show that the design is mature enough for fabrication, coding, and downstream integration.

## 1. Review charter
| Field | Value |
| --- | --- |
| Review date | 2026-02-12 |
| Chair | Faculty advisor |
| Core reviewers | PM, Systems Lead, Mobility Lead, Excavation Lead, Electrical Lead, Autonomy Lead, Safety Lead, manufacturing mentor |
| Decision authority for the team | PM |

## 2. Required input set
| Input | Available | Notes |
| --- | --- | --- |
| Detailed Design Description | Yes | Version 1.0 draft ready |
| Product Baseline Index | Yes | Controlled baseline index assembled |
| Detailed Interface Control Update | Yes | Major seams released |
| Fabrication and Procurement Plan | Yes | Long-lead and build logic defined |
| Manufacturing and Assembly Procedure Package | Yes | Procedure pack released |
| Software and Firmware Detailed Design and Release Plan | Yes | Candidate releases prepared |
| Detailed Verification and Validation Plan | Yes | Released test procedure index available |
| Updated Technical Risk Register | Yes | CDR watch list identified |
| Final Safety Data Package | Yes | Draft package ready with bounded actions and external-event constraints visible |
| Configuration Status Accounting Log | Yes | Current release statuses visible |

## 3. Entrance questions
| Check | Question |
| --- | --- |
| [x] | Is the detailed design complete enough to release for fabrication and coding? |
| [x] | Are the released product artifacts, interfaces, and procedures under control? |
| [x] | Do the verification, fabrication, safety, and guidebook-compliance packages support the released design rather than an earlier baseline? |
| [x] | Are the remaining risks and open items bounded enough to proceed without a fundamental redesign? |

## 4. Briefing outline
| Slide or section | Content owner |
| --- | --- |
| Detailed design overview | Systems Lead |
| Product baseline and release status | Systems Lead |
| Fabrication, software, and procedure readiness | IPT leads |
| Verification, risk, and safety status | Test Lead and Safety Lead |
| Decision request | PM |

## 5. Review outcomes
| Outcome | Description |
| --- | --- |
| Approve detailed design baseline | Design is ready for controlled build or code release |
| Approve with actions | Build may proceed only with bounded closures |
| Rework before release | Detailed design is not yet stable enough |

## 6. Action closure log
| Action ID | Action | Owner | Due date | Status |
| --- | --- | --- | --- | --- |
| A-1 | Close final wheel endurance release note | Mobility Lead | 2026-02-16 | Open |
| A-2 | Close final connector strain-relief sign-off | Electrical Lead | 2026-02-15 | Open |
| A-3 | Freeze fallback localization parameter set and reduced-camera posture | Autonomy Lead | 2026-02-17 | Open |