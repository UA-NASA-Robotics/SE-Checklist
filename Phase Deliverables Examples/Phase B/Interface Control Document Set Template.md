# Interface Control Document Set Example

## Use
Promote the critical subsystem seams from the Phase A interface register into a controlled Phase B ICD set.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase B | Systems and PM with interface owners |
| Later phases | Systems and PM plus affected IPT leads |

## NASA basis
- Handbook Section 3.5 calls for feasible preliminary designs with internal and external interfaces.
- Handbook configuration management guidance in Chapter 6 requires controlled baseline changes once interfaces matter to parallel design.

## 1. ICD set scope
This ICD set controls the seams that allow subsystem IPTs to design in parallel without breaking the integrated rover: operator station to compute, compute to CH32V node network, CH32V nodes to wheel controllers, CH32V nodes to excavation or dump actuators, power distribution to major loads, and excavation-to-hopper transfer geometry.

## 2. ICD index
| ICD ID | Interface name | Boundary | Primary owner | Status |
| --- | --- | --- | --- | --- |
| ICD-01 | Operator control and telemetry interface | Operator station to compute | Autonomy Lead | Baselined |
| ICD-02 | Supervisory control network interface | Compute to CH32V nodes | Electrical Lead | Baselined |
| ICD-03 | Wheel-side control interface | CH32V nodes to ODrive wheel controllers | Electrical Lead | Baselined |
| ICD-04 | Power distribution interface | Battery and distribution to major loads | Electrical Lead | Baselined |
| ICD-05 | Excavation mechanical interface | Chassis and excavator mount geometry | Excavation Lead | Baselined |
| ICD-06 | Payload transfer and dump interface | Excavation outlet, hopper, and dump path | Excavation Lead | Baselined |

## 3. ICD summary template
| Field | Value |
| --- | --- |
| ICD ID | ICD-02 |
| Boundary | ROS compute to CH32V supervisory control nodes |
| Purpose | Carry mission-state outputs and receive subsystem health and fault data |
| Controlling assumptions | Supervisory traffic only; no high-bandwidth sensing is carried here |
| Linked subsystem specs | Embedded Control Network, Autonomy and Compute |

## 4. Interface definition content
| Aspect | Definition | Notes |
| --- | --- | --- |
| Mechanical | N/A for ICD-02 | Physical mounting handled in enclosure and harness docs |
| Electrical or power | Shared low-voltage compute and node power environment with protected distribution | Sensitive to noise and grounding practices |
| Data or protocol | Command packets, heartbeat, fault state, subsystem status | Final packet field list is controlled in the message map |
| Timing or sequence | Heartbeat and command freshness monitored continuously | Timeout behavior linked to safe-state logic |
| Safety constraints | Loss of valid command authority must inhibit unsafe motion | Tied directly to safe-state requirement |

## 5. Pending interface changes
| ID | Change or issue | Impact | Approval authority | Planned closure |
| --- | --- | --- | --- | --- |
| IFC-1 | Final environmental sealing treatment for wheel-corner connectors is still open | Could affect harness routing and service access | Systems Lead and Electrical Lead | Before PDR |
| IFC-2 | Dump-angle stop reference may shift after final hopper wear plate update | Could affect payload discharge repeatability | Systems Lead and Excavation Lead | Before design freeze |