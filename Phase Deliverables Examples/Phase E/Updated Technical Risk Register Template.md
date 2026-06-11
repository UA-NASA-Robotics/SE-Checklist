# Updated Technical Risk Register Example

## Use
Update the risk baseline to reflect active operations, sustainment posture, anomaly history, and bounded upgrade decisions.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase E | Systems and PM with IPT risk owners |
| Later phases | Systems and PM with affected IPTs |

## NASA basis
- Handbook Section 3.8 calls for risks to be identified and updated during operations.
- Active-season risks should reflect what the team is actually seeing in the field.

## 1. Scoring rules
Red risks would block continued operations. Yellow risks are bounded by explicit rules or sustainment actions. Green risks remain visible but are not currently expected to force a stop.

## 2. Phase E risk register
| Risk ID | Condition | Consequence | Likelihood | Consequence rating | Exposure color | Trigger | Mitigation event | Backup path | Owner | Planned closure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-E1 | Battery pack B remains unavailable | Lowers multi-event power margin | Medium | Medium | Yellow | Primary pack issue during travel event | Complete balance verification | Operate only one event at a time | Electrical Lead | Before next travel event |
| R-E2 | Heavy dust still degrades localization confidence | Could force frequent manual takeover | Medium | Medium | Yellow | Repeated low-confidence flags | Keep supervised-autonomy limit and hood inspection | Run fully manual thread | Autonomy Lead | Carried through season |
| R-E3 | Backup crew has limited full-queue experience | Could slow event response under pressure | Medium | Medium | Yellow | Primary crew unavailable or split | Run one more full-team scrimmage | Keep backup crew in secondary roles only | Operations Lead | Before next major event |
| R-E4 | Demo or handoff activities drift away from the approved reduced-camera posture | Could weaken Comm Check discipline and muddy the archived operating baseline | Low | Medium | Yellow | Added operator aids or undocumented configuration changes | Carry the finals configuration into every post-season event | Remove unapproved operator aids and update the log immediately | Systems Lead | Through closeout |

## 3. Operations and sustainment watch-list summary
| Risk ID | Why it matters now | Evidence status | Review point |
| --- | --- | --- | --- |
| R-E1 | It directly affects sustainment margin | Verification still open | CERR and extension decision |
| R-E2 | It defines the operational envelope | Stable with current constraints | All operations reviews |
| R-E3 | It affects continuity and handoff quality | Training partly complete | CERR and closeout prep |
| R-E4 | It protects the integrity of the archived KSC-ready configuration | Stable so far, but demo turnover can create drift | Extension decision and closeout prep |

## 4. Retired, escalated, or split risks
| Risk ID | Change made | Why it changed | Evidence |
| --- | --- | --- | --- |
| R-D3 | Reduced logistics risk after sponsor-demo prep | Spare node and trailer kits remained ready | Sustainment log |
| R-D2 | Reframed as sustained operational constraint | Dust hood improved behavior but did not remove the limit | Competition and demo data |