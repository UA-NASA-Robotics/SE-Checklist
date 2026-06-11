# Operator Manual Example

## Use
Provide operators with the current controlled guide for startup, nominal use, mode transitions, off-nominal response, and safeing.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase D | Test, Operations, and Safety |
| Later phases | Operations crew |

## NASA basis
- Handbook Section 3.7 calls for operator manuals to be prepared and baselined.
- Operator guidance should reflect the as-built rover, not the earlier design-only baseline.

## 1. Operator roles and authority
| Role | Responsibility | Authority limit |
| --- | --- | --- |
| Driver | Command rover motion and excavation actions | Must obey safety operator stop calls |
| Safety operator | Hold E-stop and safety authority | May terminate run at any time |
| Systems observer | Watch telemetry and log anomalies | May call pause but not command motion |

## 2. Pre-operation checklist
| Step | Why it matters | Required confirmation |
| --- | --- | --- |
| Confirm battery latch inspection | Carries approved safety constraint | Safety operator signs off |
| Confirm node firmware and compute image | Prevents configuration drift | Systems observer verifies |
| Confirm autonomy limitation setting | Preserves approved operating envelope | Driver and autonomy lead verify |
| Confirm reduced camera set and Comm Check posture | Preserves approved communications configuration | Systems observer verifies |

## 3. Nominal operating sequence
Start in safe state, bring up compute and node network, verify heartbeat and UI state, confirm the approved wireless posture, enable motion authority, announce any hands-free autonomy attempt, execute supervised traverse through the Obstacle Zone to the Excavation Zone, run the controlled excavation and dump sequence into the Construction Zone target area, then safe the rover and isolate batteries after the run.

## 4. Off-nominal response guide
| Condition | Immediate action | Escalation path |
| --- | --- | --- |
| Lost heartbeat | Drop to safe state | Electrical Lead investigates |
| Localization drift | Pause autonomy and hand over to manual | Autonomy Lead reviews log |
| Elevated battery connector temperature | End run and cooldown | Safety Lead and Electrical Lead review |

## 5. Telemetry, limits, and cautions
| Indicator or limit | Meaning | Operator response |
| --- | --- | --- |
| Battery connector temperature caution | Thermal margin decreasing | End digging and start cooldown |
| Node heartbeat fault | Supervisory control degraded | Safe rover immediately |
| Localization confidence low | Autonomy envelope no longer valid | Switch to manual control |
| Communications or bandwidth caution | Operator-station posture is outside the approved envelope | Disable nonessential video and return to the approved configuration |