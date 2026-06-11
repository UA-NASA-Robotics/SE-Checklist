# Allocated Requirements Baseline Example

## Use
Capture the formal flowdown of system-level requirements to subsystem requirements and preliminary design specifications.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Systems and PM with IPT leads |
| Later phases | Systems and PM controls the allocated baseline; IPTs own lower-level closure |

## NASA basis
- Handbook Section 3.5 calls for formal flowdown of project-level performance requirements to system and subsystem design specifications.
- Handbook Section 4.2 and Phase B maturity guidance place this work under configuration control.

## 1. Allocation rules and scope
This baseline inherits the Phase A system requirements set and flows it down to the first stable subsystem specification level: mobility and structures, excavation and hopper, power, embedded control network, autonomy and compute, and operations or safety support. Shared requirements remain allowed, but each requirement has one primary closure owner. For this guidebook-tailored baseline, the flowdown must also preserve communications compliance, target-area placement logic, and inspection-ready safety features.

## 2. Subsystem list
| Subsystem ID | Subsystem name | Primary IPT owner | Notes |
| --- | --- | --- | --- |
| SS-1 | Mobility and Structures | Mobility Lead | Chassis, wheel modules, external service access |
| SS-2 | Excavation and Hopper | Excavation Lead | Front excavation, payload transfer, dump actuation |
| SS-3 | Power System | Electrical Lead | Li-ion packs, distribution, protections |
| SS-4 | Embedded Control Network | Electrical Lead | CH32V nodes, ODrive interfaces, actuator control |
| SS-5 | Autonomy and Compute | Autonomy Lead | ROS mission stack, localization, operator UI |
| SS-6 | Operations and Safety Support | Test Lead | Procedures, interlocks, staffing, readiness |

## 3. Allocated requirement baseline
| System requirement ID | Allocated requirement ID | Allocated requirement statement | Target subsystem | Verification method | Parent rationale or source | Status |
| --- | --- | --- | --- | --- | --- | --- |
| SYS-002 | ALLOC-002A | The excavation and hopper subsystem shall transfer at least 25 kg of BP-1 simulant through the collection-to-storage-to-dump path and into the legal target area in one nominal mission run. | SS-2 | Test | Payload throughput goal | Baselined |
| SYS-003 | ALLOC-003A | The autonomy and compute subsystem shall execute one outbound and one return mission thread without manual steering input in the representative test field and within hands-free scoring rules. | SS-5 | Demonstration | Autonomy mission goal | Baselined |
| SYS-004 | ALLOC-004A | The mobility subsystem shall sustain representative loose-simulant traverse performance without immobilization in 9 of 10 test runs. | SS-1 | Test | Mobility robustness goal | Baselined |
| SYS-005 | ALLOC-005A | The embedded control network shall inhibit unsafe motion within 250 ms of command timeout or hard stop input. | SS-4 | Test | Safe-state requirement | Baselined |
| SYS-008 | ALLOC-008A | The power subsystem shall support the nominal run profile plus shutdown reserve without exceeding temperature or protection limits. | SS-3 | Analysis and test | Endurance and safety goal | Baselined |
| SYS-010 | ALLOC-010A | The autonomy and compute subsystem shall display subsystem health telemetry to the operator at no less than 5 Hz. | SS-5 | Test | Observability goal | Baselined |
| SYS-011 | ALLOC-011A | The mobility and structures subsystem shall permit replacement of a wheel module or wheel-side controller within 15 min using standard pit tools. | SS-1 | Demonstration | Maintainability goal | Baselined |
| SYS-012 | ALLOC-012A | The autonomy and compute subsystem shall support manual override without a full rover reboot. | SS-5 | Demonstration | Recovery goal | Baselined |
| SYS-013 | ALLOC-013A | The autonomy, compute, and operator-station elements shall operate through a compliant IEEE 802.11 configuration that preserves Comm Check and average bandwidth closure. | SS-5 | Demonstration | Communications compliance goal | Baselined |
| SYS-014 | ALLOC-014A | The structures and operations-support elements shall preserve visible E-stop access and safe human handling provisions during field setup and recovery. | SS-1, SS-6 | Demonstration and inspection | Inspection readiness goal | Baselined |

## 4. Derived subsystem requirements
| Derived requirement ID | Derived requirement statement | Why it was derived | Owning subsystem | Verification method |
| --- | --- | --- | --- | --- |
| DER-SS1-01 | The wheel module shall be removable without disturbing the main battery pack installation. | Supports serviceability and safe pit operations | SS-1 | Demonstration |
| DER-SS2-01 | The dump mechanism shall return to travel position without manual repositioning after one nominal discharge cycle. | Supports rapid repeatability and recovery | SS-2 | Test |
| DER-SS3-01 | The battery system shall provide an externally accessible service disconnect. | Safety and shutdown procedures require it | SS-3 | Inspection |
| DER-SS4-01 | Each CH32V node shall publish heartbeat and fault state to the operator telemetry path. | Required for safe recovery from distributed faults | SS-4 | Test |
| DER-SS5-01 | The operator UI shall indicate the current command authority mode at all times. | Avoids ambiguous autonomy-to-manual handoff | SS-5 | Demonstration |
| DER-SS5-02 | The operator station shall support the team's configured camera and telemetry set without exceeding the planned average bandwidth posture. | Protects scoring and Comm Check closure | SS-5 | Demonstration |
| DER-SS6-01 | The operations-support package shall include explicit autonomy-attempt callout and setup-checklist discipline. | Guidebook operations require unambiguous field behavior | SS-6 | Demonstration |

## 5. Allocation issues and change requests
| ID | Issue or proposed change | Impact if unresolved | Owner | Planned closure |
| --- | --- | --- | --- | --- |
| AR-1 | Final allocation of dust-sealing responsibilities between chassis and electronics enclosures is still split | Could leave no owner for ingress protection | Systems Lead | Before PDR |
| AR-2 | Final performance allocation between localization quality and route conservatism for autonomous return is still open | Could blur autonomy closure logic | Autonomy Lead | Before PDR rehearsal |
| AR-3 | Final bandwidth budget split between cameras and telemetry is still open | Could blur operator-station closure logic | Systems Lead | Before PDR rehearsal |

## 6. Traceability summary
| System requirement ID | Target subsystem(s) | Linked ICD or interface | Linked verification record |
| --- | --- | --- | --- |
| SYS-002 | SS-2 | ICD-05, ICD-06 | VCRM rows for excavation and dump |
| SYS-003 | SS-5, SS-4, SS-1 | ICD-01, ICD-02, ICD-03 | VCRM autonomy mission rows |
| SYS-004 | SS-1, SS-3 | ICD-03, ICD-04 | VCRM mobility rows |
| SYS-005 | SS-4, SS-3, SS-6 | ICD-02, ICD-04 | VCRM safe-state rows |
| SYS-008 | SS-3 | ICD-04 | VCRM power rows |
| SYS-013 | SS-5 | ICD-01 | VCRM communications rows |