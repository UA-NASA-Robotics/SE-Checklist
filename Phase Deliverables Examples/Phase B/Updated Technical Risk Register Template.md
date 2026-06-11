# Updated Technical Risk Register Example

## Use
Update the technical risk baseline so it reflects the actual preliminary designs, subsystem ownership, and PDR decision context.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Systems and PM with IPT risk owners |
| Later phases | Owning IPTs with Systems oversight |

## NASA basis
- Handbook Section 3.5 calls for risks to be identified and updated through preliminary design.
- Handbook Chapter 6 technical risk management guidance applies to the evolving subsystem designs.

## 1. Scoring rules
Likelihood and consequence continue to use Low, Medium, or High. Red risks are items that could block PDR confidence or make the detailed design unstable. Yellow risks are important but bounded if the planned closure events succeed. Green items remain tracked but do not currently threaten preliminary design credibility.

## 2. Phase B risk register
| Risk ID | Condition | Consequence | Likelihood | Consequence rating | Exposure color | Trigger | Mitigation event | Backup or descope path | Owner | Planned closure |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| R-1 | CH32V node network faults remain insufficiently characterized on full rover harnessing | Hidden control instability may appear late in integration | Medium | High | Red | Unexpected timeout or stale-status events in integrated tests | Full harness fault campaign | Simplify selected control seams | Electrical Lead | Before PDR |
| R-2 | Wheel durability margin remains uncertain for long abrasive runs | Field immobilization or heavy service burden could result | Medium | High | Red | Accelerated wear, spoke loosening, or rim deformation | Extended endurance campaign | Reinforced wheel variant | Mobility Lead | Before PDR |
| R-3 | Excavation and dump actuation still have limited debris and thermal margin evidence | Payload throughput may collapse under realistic repeated use | Medium | High | Red | Actuator overheating, jam, or slowed cycle | Extended loaded-cycle campaign | Reduce bucket fill or simplify sequencing | Excavation Lead | Before PDR |
| R-4 | Battery connector and enclosure thermal performance are not yet fully closed | Safety margin and mission endurance may be weaker than expected | Low | High | Yellow | Elevated connector or pack temperatures | Thermal instrumentation and enclosure review | Lower peak demand or revise pack layout | Electrical Lead | Before PDR |
| R-5 | Localization fallback logic is not yet fully proved in degraded field conditions | Autonomy mission thread may fail unpredictably | Medium | Medium | Yellow | Lost pose or repeated manual takeover | Expanded rehearsal campaign | Narrow autonomy scope further | Autonomy Lead | Before PDR |
| R-6 | Hopper residual retention remains sensitive to material condition | Effective deposited mass may underperform despite a successful dig | Medium | Medium | Yellow | Partial dump or repeated bridging | Hopper geometry refinement and repeat dump tests | Lower payload per cycle | Excavation Lead | Before PDR |
| R-7 | Operator-station camera and telemetry plan may not remain inside the guidebook average bandwidth limit | Comm Check or bandwidth scoring could fail despite a capable rover | Medium | Medium | Yellow | Over-limit bandwidth in rehearsal or unclear camera trade | Communications rehearsal and camera budget freeze | Remove nonessential cameras and rely on cleaner telemetry | Systems Lead | Before PDR |

## 3. PDR watch-list summary
| Risk ID | Why it matters for PDR | Evidence status | Review point |
| --- | --- | --- | --- |
| R-1 | It governs whether the architecture can be trusted in integrated form | Bench evidence good, integrated evidence still incomplete | PDR |
| R-2 | It affects both performance and field maintainability | Serviceability evidence exists, endurance still open | PDR |
| R-3 | It is central to mission throughput | Moderate bench evidence, longer tests underway | PDR |
| R-5 | It controls confidence in the chosen autonomy scope | Rehearsals promising but not broad enough | PDR |
| R-7 | It controls whether the operator-station concept is truly competition-ready | Initial concept acceptable, formal rehearsal not closed | PDR |

## 4. Recently retired, downgraded, or split risks
| Risk ID | Change made | Why it changed | Evidence |
| --- | --- | --- | --- |
| R-X3 | Pack architecture feasibility risk downgraded from red to yellow | Prototype pack and protection tests removed the basic feasibility doubt | Power test batch 2 |
| R-X4 | Generic autonomy feasibility risk split into localization and UI-specific risks | The design is now concrete enough for narrower ownership | Rehearsal logs and UI review |
| R-X5 | Generic communications risk was split into bandwidth and operator-station closure items | The guidebook communications model is now concrete enough for focused ownership | Comm strategy review |