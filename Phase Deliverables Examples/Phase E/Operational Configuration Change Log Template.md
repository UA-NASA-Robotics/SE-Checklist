# Operational Configuration Change Log Example

## Use
Track repairs, patches, and approved operational changes that alter the as-operated configuration without reopening the system architecture.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase E | Systems and PM with configuration owner |
| Later phases | Systems and PM |

## NASA basis
- Handbook Section 3.8 allows system maintenance and upgrade activity during operations.
- Configuration management still applies in operations when the fielded system changes.

## 1. Change control rules
Only bounded changes that preserve the current architecture are allowed in Phase E. Changes affecting core autonomy scope, chassis geometry, or battery architecture are deferred to the next design cycle.

## 2. Change log
| Change ID | Change summary | Why it was made | Approval authority | Current status |
| --- | --- | --- | --- | --- |
| OCC-03 | Added camera dust hood | Reduced field dust impact on localization camera | Systems Lead and Autonomy Lead | Closed |
| OCC-04 | Updated operator UI fault banner wording | Improved faster crew response under stress | Systems Lead and Operations Lead | Closed |
| OCC-05 | Installed thicker hopper wear strip | Increased life during demo cycle | Systems Lead and Excavation Lead | Closed |

## 3. Software, parameter, or procedure updates
| Item | Old state | New state | Verification after change |
| --- | --- | --- | --- |
| Operator UI wording | Legacy generic fault labels | Explicit motion, network, and thermal text | Dry-run briefing and field run |
| Pre-run inspection sheet | No hood retention check | Added hood retention and lens-clean check | Operations walkthrough |

## 4. Deferred or rejected changes
| Change | Why deferred or rejected | Owner |
| --- | --- | --- |
| Full localization hardware replacement | Too large for Phase E and not justified mid-season | Autonomy Lead |

## 5. Current as-operated configuration note
The current authoritative configuration is LM25-OPS-2, which adds the camera dust hood, updated UI wording, and the thicker hopper wear strip to the accepted LM25-AB1 baseline and was carried through the KSC finals plus the post-season demo extension.