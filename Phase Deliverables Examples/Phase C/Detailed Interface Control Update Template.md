# Detailed Interface Control Update Example

## Use
Refine and baseline the detailed interface definitions that now control fabrication, coding, and integration success.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase C | Systems and PM with interface owners |
| Later phases | Systems and PM plus affected IPT leads |

## NASA basis
- Handbook Section 3.6 calls for interface definitions to be developed, refined, and baselined.
- Configuration management continues as detailed interfaces are defined.

## 1. Interface update scope
Phase C refined the most integration-sensitive interfaces from the Phase B ICD set: compute-to-node message definitions, power-distribution connectoring, wheel-corner mounting geometry, excavator-to-hopper transfer path, and operator UI mode-state visibility. The biggest change is that signal and timing details are now locked to released artifacts instead of design intent tables. This update also captures the reduced-camera and command-authority behavior needed for guidebook-compliant hands-free operations.

## 2. Detailed interface status
| Interface ID | Boundary | Current release status | Owner | Notes |
| --- | --- | --- | --- | --- |
| IF-01 | Operator station to compute | Released | Autonomy Lead | Final UI mode-state set and reduced-camera posture defined |
| IF-02 | Compute to CH32V nodes | Released | Electrical Lead | Message map frozen for CDR |
| IF-03 | CH32V nodes to wheel controllers | Released with watch item | Electrical Lead | Harness stress testing still open |
| IF-04 | Battery to power distribution | Released with watch item | Electrical Lead | Final connector strain relief note pending |
| IF-05 | Excavator outlet to hopper inlet | Released | Excavation Lead | Geometry fixed for build |

## 3. Detailed definitions
| Aspect | Definition | Reference artifact |
| --- | --- | --- |
| Mechanical boundary | Wheel-corner bolt pattern and alignment features fixed at current chassis release | MECH-C-001 Rev B |
| Electrical or power | Main battery connector, service disconnect, and fused branch paths locked | ELEC-C-006 Rev B |
| Data or protocol | Supervisory command, heartbeat, fault, and telemetry fields frozen for this release | Message map MM-C-03 |
| Timing or sequence | Timeout, heartbeat, and mode-transition timing fixed for CDR release | Control timing spec CTS-02 |
| Safety constraint | Motion authority removal and E-stop paths remain hard constraints on all updates | Safety package SP-C-01 |

## 4. Command, telemetry, or data item changes
| Item | What changed | Why it changed | Approval status |
| --- | --- | --- | --- |
| Node heartbeat payload | Added explicit fault-code field | Improved operator diagnosis and safeing | Approved |
| Operator UI mode indicator | Split armed, autonomy, and manual authority states | Prevented ambiguous field transitions | Approved |
| Battery telemetry set | Added connector temperature reporting | Supports safety closure and test decisions | Approved |

## 5. Interface change log
| Change ID | Change | Impacted artifacts | Approval authority | Status |
| --- | --- | --- | --- | --- |
| IFC-11 | Finalized mode-state UI mapping | UI package, operations procedure | Systems Lead and Autonomy Lead | Closed |
| IFC-12 | Finalized node heartbeat field list | Firmware, bridge package, telemetry display | Systems Lead and Electrical Lead | Closed |
| IFC-13 | Deferred final connector strain relief geometry note | Power interface release note | Systems Lead and Electrical Lead | Open |

## 6. Remaining interface actions
| Action | Why it remains open | Owner | Planned closure |
| --- | --- | --- | --- |
| Final connector strain relief confirmation | Needs physical enclosure fit check | Electrical Lead | Before SIR |
| Final wheel-harness abrasion guard note | Depends on last corner endurance run | Mobility Lead | Before SIR |