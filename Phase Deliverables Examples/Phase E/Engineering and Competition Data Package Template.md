# Engineering and Competition Data Package Example

## Use
Collect the engineering, telemetry, mission, and competition data needed to understand how the rover is actually performing in operations.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase E | Systems observer plus Operations |
| Later phases | Systems and Operations |

## NASA basis
- Handbook Section 3.8 calls for engineering and mission data to be collected, processed, and analyzed.
- Operational decisions should be grounded in captured data rather than recollection alone.

## 1. Data package scope
This package covers the campus scrimmage, the two UCF qualification runs, the two KSC finals runs, and the sponsor demo period from 2026-05-05 through 2026-05-29.

## 2. Data product index
| Data product | Source | Why it matters | Owner |
| --- | --- | --- | --- |
| Telemetry logs | Onboard compute and UI recorder | Supports anomaly review and performance trends | Systems observer |
| Power and thermal logs | Battery and connector sensing | Supports cooldown rule and sustainment decisions | Electrical Lead |
| Payload result sheets and berm scan summaries | Field measurement team and judge readback | Measures mission effectiveness in the legal target area | Operations Lead |
| Bandwidth and camera-configuration logs | Operator station and network monitor | Confirms average-bandwidth compliance | Systems Lead |
| Driver debrief notes | Crew debriefs | Captures human factors and workload trends | PM |

## 3. Key performance trend summary
| Metric | Current trend | Implication |
| --- | --- | --- |
| Payload cycle completion rate | Improving after dust hood and wear strip updates | Supports continued supervised operations |
| Manual takeover frequency | Down after hood installation | Confirms bounded improvement |
| Battery thermal margin | Stable if cooldown rule is followed | Rule should remain active |
| Average bandwidth margin | Stable with reduced camera set | Camera posture should remain frozen |

## 4. Notable anomalies or outliers in the data
| Event | Observation | Follow-up needed |
| --- | --- | --- |
| Qualifier run 1 | Localization confidence dropped sharply in dust plume | Captured in upgrade review and risk register |
| KSC finals run 1 | One autonomy pause still occurred under arena conditions | Confirms the supervised-autonomy limit remains justified |
| Sponsor demo | Lower payload rate but cleaner telemetry and shorter downtime | Useful for training and sponsor messaging |

## 5. Decisions supported by this data package
| Decision | Why this data matters |
| --- | --- |
| Keep supervised-autonomy-only constraint | Data shows the rover is reliable inside that envelope |
| Approve simple dust hood upgrade | Data shows dust exposure was the main trigger in the observed degradation |
| Keep the reduced camera set through season close | Data shows the team stayed inside the intended bandwidth posture |