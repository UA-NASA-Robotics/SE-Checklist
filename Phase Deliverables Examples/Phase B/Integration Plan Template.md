# Integration Plan Example

## Use
Define how subsystem elements will be brought together, in what order, and with what entrance and exit criteria.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Systems integration lead with IPTs |
| Later phases | Systems integration lead with Test, Operations, and Safety |

## NASA basis
- Handbook Section 3.5 increases fidelity of models and prototypes and prepares the project for downstream integration work.
- PDR should show that the preliminary designs can be integrated without hidden dependency shocks.

## 1. Integration strategy
The rover will be integrated from low-risk and high-observability elements upward: power and control bench first, then rolling chassis, then excavation and hopper hardware, then autonomy and operator interfaces, and finally full mission-thread rehearsals. This sequence isolates the biggest architecture risks early and avoids burying network or power faults inside a fully assembled rover. It also stages guidebook-critical closures in the right order: safe fieldable hardware first, then legal target-area dumping, then hands-free autonomy evidence, then Comm Check and venue-style operations.

## 2. Planned integration sequence
| Step | What is integrated | Entrance criteria | Exit criteria | Owner |
| --- | --- | --- | --- | --- |
| 1 | Battery pack, distribution, and bench loads | Pack protections reviewed and instrumentation ready | Stable power delivery and safe shutdown behavior verified | Electrical Lead |
| 2 | CH32V node network and representative wheel or actuator hardware | Step 1 complete and message map current | Stable command, telemetry, and timeout behavior | Electrical Lead |
| 3 | Rolling chassis with four wheel modules | Step 2 complete and frame corners released for test use | Rover can drive and stop repeatably under supervision | Mobility Lead |
| 4 | Excavation and hopper subsystem on chassis | Step 3 complete and actuator tests acceptable | Payload path and dump motion operate on integrated rover | Excavation Lead |
| 5 | Autonomy compute, sensors, and operator station | Step 4 complete and health telemetry visible | Autonomous outbound and return mission thread demonstrated | Autonomy Lead |
| 6 | Full mission rehearsal | Steps 1 through 5 complete with closed major anomalies | One end-to-end UCF-style and one KSC-style mission rehearsal with bounded recovery actions | Systems Lead |

## 3. Facilities, tools, and test articles
| Need | Why it matters | Availability | Owner |
| --- | --- | --- | --- |
| Power and battery bench | Safe bring-up of custom pack and distribution | Available | Electrical Lead |
| Network bench | Stable node and controller integration | Available | Electrical Lead |
| Simulant test box | Excavation and mobility integration proof | Available | Test Lead |
| Half-field mission layout | Autonomy integration and operations rehearsal | Available with setup effort | Test Lead |
| Pit service toolkit and spares | Serviceability and recovery validation | Available | Operations Lead |
| Mock Comm Check and inspection setup | Wireless and field-entry rehearsal | Available with setup effort | Systems Lead |

## 4. Data capture and anomaly handling
All integration steps require time-stamped logs, a written anomaly tag, and owner assignment before the next major test event. Safety-significant anomalies block progression until the safety lead and subsystem owner both agree on closure. Systems tracks unresolved cross-subsystem issues in the weekly integration meeting.

## 5. Integration risks and blockers
| Risk or blocker | Affected step | Mitigation | Owner |
| --- | --- | --- | --- |
| Node network instability under full harness load | Steps 2 through 6 | Keep network bench in the loop until stable, use staged fault injection | Electrical Lead |
| Wheel wear accelerates during repeated field testing | Steps 3 through 6 | Use spare modules and inspect after each endurance event | Mobility Lead |
| Excavation debris ingress fouls actuator motion | Steps 4 through 6 | Add cleaning and inspection gate after each dig campaign | Excavation Lead |
| Communications posture fails once full cameras and telemetry are enabled | Steps 5 and 6 | Freeze reduced camera set before final rehearsals and capture bandwidth evidence | Systems Lead |