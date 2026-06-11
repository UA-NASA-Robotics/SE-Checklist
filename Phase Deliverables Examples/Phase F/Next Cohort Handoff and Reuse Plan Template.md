# Next Cohort Handoff and Reuse Plan Example

## Use
Describe what the next cohort receives, what may be reused safely, and what should only be referenced or retired.

## Ownership
| Phase | Primary owner |
| --- | --- |
| Phase F | PM plus Systems and subsystem leads |
| Later use | Next cohort leadership |

## NASA basis
- Handbook Section 3.9 allows disposal or reuse decisions to shape closeout.
- Student projects often end with handoff rather than true disposal, so reuse logic should be explicit.

## 1. Handoff summary
The next cohort receives a stored LM25-OPS-2 rover, the full technical archive, preserved pit and electrical kits, and a clear warning that the system is best treated as a reference and training asset until specific subsystems are requalified. The handoff also distinguishes clearly between reusable hardware and prior-year reports or presentations that may only be used as references because excessive reuse in future challenge years can cause disqualification. The preserved archive explicitly includes the UCF and KSC season record plus the required submission set.

## 2. Reuse decision matrix
| Item | Reuse as-is | Requalify before use | Retire | Notes |
| --- | --- | --- | --- | --- |
| Frame and hopper assembly |  | x |  | Inspect for fatigue and wear before powered use |
| Wheel corners |  | x |  | Mechanically reusable after inspection |
| Battery pack A |  | x |  | Requires health check and mentor approval |
| Battery pack B |  |  | x | Hold for teardown and retirement decision |
| CH32V node boards | x |  |  | Keep as lab spares |
| Telemetry, CAD, and code archive | x |  |  | Immediate reference value |
| Prior-year competition submissions |  | x |  | Reference only; rewrite the STEM Industry Plan, Systems Engineering Paper, Proof of Life Video, and Robot Data Specifications package for the next season |

## 3. Handoff events and obligations
| Event | Purpose | Owner | Status |
| --- | --- | --- | --- |
| Archive walkthrough with incoming leads | Show where the final records live | Systems Lead | Closed |
| Lab shelf and bin walkthrough | Show final asset locations | Operations Lead | Closed |
| Faculty closeout briefing | Confirm retention and battery constraints | PM | In work |

## 4. Known traps for the next cohort
| Trap or caveat | Why it matters | Recommended response |
| --- | --- | --- |
| LM25-OPS-2 was reliable only inside a supervised-autonomy envelope | Future team could over-trust the rover if this is forgotten | Preserve the constraint sheet with the rover |
| Pack B is not a casual spare | Unsafe assumptions could create electrical risk | Keep pack B in quarantine until mentor-guided resolution |
| The camera hood solved only one symptom of the dust problem | Future design work may under-scope the issue | Reopen the sensing trade earlier next cycle |
| Prior-year reports are not drop-in templates for a new submission | Excessive reuse risks challenge noncompliance and weak systems work | Use them only as reference material |