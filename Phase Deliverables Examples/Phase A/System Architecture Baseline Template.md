# System Architecture Baseline Example

## Use
Document the baseline system architecture that the team intends to carry into preliminary design.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase A | Systems and PM with all IPT leads |
| Later phases | Systems and PM controls system architecture; IPTs mature subsystem designs |

## NASA basis
- Handbook Section 3.4 calls for the mission or system architecture to be developed and baselined in Phase A.
- Handbook Section 4.3 describes logical decomposition, allocation, and architecture definition.
- Handbook trade-study guidance in Section 6.8 supports archiving the decisions behind the baseline.

## 1. Architecture overview
The baselined architecture is a 4-wheel rover with independent wheel drives, a front excavation assembly, an onboard dump-style hopper, a sheet-metal structural frame, an onboard Linux compute platform running ROS, a custom Ethernet supervisory control network built around CH32V interface boards, ODrive wheel motor controllers, linear-actuated excavation and dump motions, and custom Li-ion battery packs feeding custom power distribution. The architecture was chosen because it keeps the mission flow simple, supports scoreable hands-free autonomy, preserves legal regolith transfer into the guidebook construction target area, and remains buildable and serviceable by a student team operating under mass, dust, and communications pressure.

## 2. Architecture drivers
| Driver | Why it matters | Where it came from | Resulting architecture implication |
| --- | --- | --- | --- |
| Autonomy scoring | The team wants visible autonomous mission value | Stakeholder goals and AoA | Path-based mission flow with repeatable poses |
| Loose simulant mobility | The field punishes weak traction and wheel clogging | ConOps and mobility studies | Independent wheel modules and serviceable wheel concept |
| Dust tolerance | BP-1 dust can degrade mechanisms and sensors while also affecting score | Guidebook scoring and field environment | Enclosures, shields, and clean transfer path are treated as architecture drivers |
| Student manufacturability | Fabrication must match sponsor and campus capabilities | Team roles and facilities review | Sheet-metal dominant chassis and wheel rims |
| Maintainability | Pit turnaround and debug speed matter | Prior-season lessons learned | Modular wheel-side controllers and accessible harnessing |
| Communications limit | The average bandwidth cap constrains camera strategy and operator station design | Guidebook communications model | Architecture favors sparse camera use and readable telemetry over surveillance-heavy teleop |
| Low-latency distributed control | Wheels and actuators need predictable supervision | Custom electronics direction | CH32V Ethernet node network as the control seam |
| Safe onboard energy | The robot must run one mission safely on battery | Stakeholder and safety needs | Custom protected Li-ion pack and distribution system |

## 3. Major elements and roles
| Element | Type | Primary function | Key dependencies | Phase A owner |
| --- | --- | --- | --- | --- |
| Sheet-metal chassis | Structure | Carry loads, provide mounts, preserve geometry | Wheel modules, hopper, battery pack | Mobility Lead |
| Wheel drive modules | Hardware | Generate traction and steering through differential drive behavior | ODrive controllers, chassis, tires or grousers | Mobility Lead |
| Front excavation assembly | Hardware | Acquire simulant and transfer it into hopper | Linear actuators, chassis, hopper inlet | Excavation Lead |
| Hopper and dump assembly | Hardware | Store and discharge collected material | Excavation assembly, dump actuator, frame | Excavation Lead |
| Battery pack and distribution | Hardware | Supply protected electrical power | Chassis, harnessing, controllers, compute | Electrical Lead |
| CH32V node network | Embedded hardware and firmware | Bridge compute commands to subsystems and return health status | Compute, harnessing, ODrives, actuators | Electrical Lead |
| ROS compute and autonomy stack | Software | Mission control, localization, operator interface, state management | Sensors, operator station, CH32V nodes | Autonomy Lead |
| Operator station | External support element | Supervision, manual override, telemetry display, comm-check compliance | Compute, comm link, procedures | Test and Operations Lead |

## 4. Functional partitioning and allocation summary
| Function or capability | Primary element | Supporting elements | Notes |
| --- | --- | --- | --- |
| Traverse and turning | Wheel drive modules | CH32V nodes, ODrives, chassis | Independent drive supports autonomy and recovery |
| Excavation and loading | Front excavation assembly | Chassis, hopper, actuators | Operator-supervised in first baseline |
| Payload storage | Hopper and dump assembly | Chassis, excavation assembly | Keeps material off wheel path |
| Dump sequence | Hopper and dump assembly | CH32V nodes, operator station | Single controlled discharge motion |
| Mission state management | ROS compute and autonomy stack | Operator station, sensors | Owns mode transitions |
| Health monitoring | CH32V nodes and compute | Power system, ODrives, actuators | Feeds operator telemetry |
| Safe-state response | Compute, network, and power system | Operator station, E-stop hardware | Removes or inhibits motion authority |

## 5. Key interfaces and seams
| Interface or seam | Why it is critical | Controlling assumptions or constraints | Owner |
| --- | --- | --- | --- |
| Operator station to onboard compute | Human authority and recovery path | Must support rapid override, readable status, and compliant wireless operation | Autonomy Lead |
| Compute to CH32V node network | Main control seam between high-level software and hardware | Limited to supervisory command and telemetry | Electrical Lead |
| CH32V nodes to ODrive controllers | Mobility depends on this timing and reliability | Interface must support wheel status and safe stop | Electrical Lead |
| CH32V nodes to linear actuators | Excavation and dump sequence safety depend on it | Current and position monitoring required | Excavation Lead |
| Hopper inlet from excavation assembly | Transfer efficiency drives throughput and legal berm placement | Geometry must minimize spill and jamming | Excavation Lead |
| Battery pack to power distribution | Safety and endurance gate every function | Protection, disconnect, and service access required | Electrical Lead |
| Electronics enclosures to chassis | Environmental survival depends on mounting and sealing | Dust and service access are unresolved follow-ons | Electrical Lead |

## 6. Major design decisions and archived trades
| Decision | Alternatives considered | Why this baseline won | Reference to trade record |
| --- | --- | --- | --- |
| Four wheels instead of tracks or six wheels | Tracked rover, 6-wheel skid-steer | Lower build complexity with still-credible mobility and autonomy | Pre-A AoA |
| Front loader plus hopper instead of trencher or bucket drum | Conveyor or trencher, bucket drum | Simpler mission sequencing and packaging | Pre-A AoA |
| Custom Ethernet supervisory network instead of purely commercial control bus | CAN-first or USB-heavy integration | Better match to team electronics direction and software architecture | Pre-A AoA |
| Spoke-and-grouser wheel instead of solid wheel | Solid wheel or simpler wheel shell | Better mass efficiency and traction target if durability closes | Mobility trade notes |
| Sheet-metal dominant chassis instead of tube frame | Tube frame and plate panels | Better sponsor fit and more predictable packaging surfaces inside the stowed envelope | Manufacturing review |

## 7. Architecture views and artifacts
- System block diagram showing compute, network nodes, power, mobility, excavation, and operator station
- Packaging layout with hopper, battery, and electronics envelopes
- Control/data flow sketch for ROS to Ethernet nodes to controllers
- Service access sketch for wheel, battery, and electronics replacement

## 8. Open architecture issues for Phase B
| Issue | Why it remains open | Risk if delayed | Owner |
| --- | --- | --- | --- |
| Final electronics enclosure sealing standard | Needs build-representative enclosure hardware | Late rework of mounting and cooling | Electrical Lead |
| Final localization sensor redundancy | Needs more field data to justify added complexity | Autonomy instability or compute growth | Autonomy Lead |
| Hopper anti-bridging feature | Depends on longer-duration dump tests | Reduced payload delivery consistency | Excavation Lead |
| Final communications and camera budget | Depends on operator station readability studies and bandwidth accounting | Late teleop or scoring trade churn | Systems Lead |