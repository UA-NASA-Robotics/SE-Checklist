# Verification Cross-Reference Matrix Example

## Use
Map allocated requirements to planned verification events, evidence sources, and responsible teams.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Test, Operations, and Safety plus Systems |
| Later phases | Test lead with each IPT |

## NASA basis
- Handbook Phase B maturity includes verification planning that can support PDR and downstream build and test.
- Phase B baselines should align requirements, designs, and verification intent before detailed design proceeds.

## 1. Verification method definitions
| Method | Project meaning |
| --- | --- |
| Test | Instrumented physical evaluation on representative hardware |
| Analysis | Engineering model, spreadsheet, or simulation with controlled assumptions |
| Demonstration | Observable function proof with limited instrumentation |
| Inspection | Visual or procedural compliance check |

## 2. Cross-reference matrix
| Requirement ID | Requirement statement summary | Verification method | Planned evidence | Responsible team | Planned review or milestone | Notes |
| --- | --- | --- | --- | --- | --- | --- |
| SYS-002 | Deposit at least 25 kg of BP-1 into the legal target area in a nominal run | Test | Measured full-mission payload run | Test and Excavation | Phase B integrated mission test |
| SYS-003 | Complete one hands-free autonomous cycle | Demonstration | Logged outbound and return mission rehearsal | Autonomy | PDR support demo |
| SYS-005 | Safe-state entry within 250 ms of command timeout | Test | Timeout injection log and stop behavior video | Electrical and Test | PDR support test |
| SYS-008 | Support one full KSC-length mission plus reserve on battery | Analysis and test | Mission power profile and battery thermal log | Electrical | PDR support test |
| ALLOC-011A | Wheel or wheel-side controller swap in 15 min | Demonstration | Timed pit-service drill | Mobility and Operations | PDR rehearsal |
| DER-SS5-01 | Operator UI shows command authority mode continuously | Demonstration | UI walkthrough and handoff drill | Autonomy | PDR rehearsal |
| SYS-013 | Preserve IEEE 802.11 compatibility and average bandwidth closure | Demonstration and inspection | Comm Check rehearsal record and network capture | Systems and Autonomy | PDR rehearsal |
| SYS-014 | Preserve visible E-stop access and safe lifting provisions | Inspection and demonstration | Handling walkthrough and inspection sheet | Safety and Operations | PDR rehearsal |

## 3. Verification article or configuration assumptions
| Item | Why it matters | Availability |
| --- | --- | --- |
| Rolling chassis with representative wheel modules | Required for mobility and safe-state tests | Available |
| Integrated compute and node network bench | Required for timeout and telemetry verification | Available |
| Excavation and hopper test article | Required for payload-path and dump verification | Available with minor setup |
| Representative battery pack and load instrumentation | Required for power evidence | Available |
| Mock Comm Check and zone-marked rehearsal field | Required for communications and legal-dump verification | Available with setup |

## 4. Verification gaps and planned closures
| Gap | Why it exists | Owner | Planned closure |
| --- | --- | --- | --- |
| Full-duration abrasive endurance evidence for wheels | Test hours not yet complete | Mobility Lead | Before final PDR package |
| Complete environment coverage for autonomy localization | Mock field conditions are still limited | Autonomy Lead | Before major integrated field rehearsal |
| Venue-ready Comm Check evidence for the operator station | Final camera and telemetry posture is not yet frozen | Systems Lead | Before major integrated field rehearsal |