# System Upgrade Review Package Example

## Use
Review a bounded operational upgrade, patch, or improvement before adopting it in the active season.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase E | Systems and PM with affected IPTs |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.8 identifies a system upgrade review during operations.
- Upgrades during Phase E should remain bounded and avoid reopening architecture-level decisions.

## 1. Proposed upgrade summary
The proposed upgrade adds a lightweight hood over the localization camera after UCF qualifier run 1 and updates the operator UI fault wording before the KSC finals. Both changes stay inside the current architecture and are intended only to improve operational robustness and crew response time.

## 2. Operational value and cost
| Topic | Expected effect | Notes |
| --- | --- | --- |
| Performance benefit | Reduce dust-related localization dropouts and operator hesitation | Expected moderate benefit |
| Schedule cost | One evening of fabrication and one field check | Low |
| Risk change | Slightly lower autonomy risk, minimal added hardware risk | Acceptable |
| Support burden | Adds simple inspection step | Small |

## 3. Verification and rollback plan
| Item | Planned check | Rollback path |
| --- | --- | --- |
| Dust hood | Field run after installation | Remove hood and revert inspection sheet |
| UI wording patch | Bench confirmation and crew walkthrough | Restore prior release tag |

## 4. Approval questions
| Check | Question |
| --- | --- |
| [x] | Does the upgrade stay within the current architecture and mission scope? |
| [x] | Is there enough operational value to justify the change now? |
| [x] | Is the rollback path credible if the change fails? |
| [x] | Are risk, safety, and schedule impacts acceptable? |

## 5. Decision and actions
| Action ID | Action | Owner | Due date | Status |
| --- | --- | --- | --- | --- |
| UPG-1 | Install dust hood and update inspection sheet | Autonomy Lead | 2026-05-14 | Closed |
| UPG-2 | Release updated UI wording package | Autonomy Lead | 2026-05-15 | Closed |