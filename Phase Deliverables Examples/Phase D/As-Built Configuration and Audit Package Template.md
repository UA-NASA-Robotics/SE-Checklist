# As-Built Configuration and Audit Package Example

## Use
Capture the as-built rover configuration and the evidence for functional and physical configuration audits.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Systems and PM with configuration owner |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.7 identifies system functional and physical configuration audits as core Phase D reviews.
- The fielded rover should be traceable to the approved baseline and any accepted deviations.

## 1. As-built baseline summary
The authoritative as-built rover is LM25-AB1. It reflects the Phase C baseline plus the approved wheel-harness guard bracket update, the battery latch preload note, the released node firmware v1.0.1, and the approved reduced-camera operator posture carried into Comm Check and field operations.

## 2. Released-to-built delta log
| Item | Released baseline | As-built result | Why different | Approval status |
| --- | --- | --- | --- | --- |
| Wheel corner harness routing | Rev A | Rev A plus guard bracket | Eliminated abrasion seen in endurance test | Approved |
| Node firmware | v1.0.0-rc1 | v1.0.1 | Closed final fault-handling fixes | Approved |
| Battery enclosure latch note | Draft closeout note | Open inspection note retained | Residual variation under vibration | Approved waiver |

## 3. Functional configuration audit summary
| Function or requirement set | Evidence reviewed | Result | Follow-up action |
| --- | --- | --- | --- |
| Safe-state behavior | Timeout and E-stop tests | Pass | None |
| Payload cycle | Dig, retain, and dump tests | Pass | None |
| Mission-thread supervision | Full mission rehearsal | Pass with autonomy limitation | Carry hands-free operational constraint |

## 4. Physical configuration audit summary
| Assembly or item | Physical audit result | Record reference | Follow-up action |
| --- | --- | --- | --- |
| Chassis and wheel corners | Match LM25-AB1 build record | PCA-01 | None |
| Hopper and dump mechanism | Match build record with updated switch mount | PCA-02 | None |
| Battery and power distribution | Match build record with latch inspection note | PCA-03 | Carry inspection rule |

## 5. Approved deviations and remaining concerns
| ID | Deviation or concern | Why accepted or still open | Owner |
| --- | --- | --- | --- |
| DEV-02 | Battery latch inspection rule retained | Safer to carry the check than reopen enclosure design | Electrical Lead |
| DEV-03 | Supervised autonomy limit retained | Preserves mission reliability under dust and low contrast | Autonomy Lead |