# NASA Systems Engineering Workspace

This workspace turns the NASA systems engineering handbook guidance in this repo into a lightweight working set for a student project. The handbook source stays at the root, the Lunabotics guidebook source for competition-specific realism also stays at the root, distilled references live in `context/`, phase entry and exit checks live in `Checklists/`, and working templates live in `Phase Deliverables/`.

## Process References
1. Read [nasa_systems_engineering_handbook_0.md](nasa_systems_engineering_handbook_0.md) for the primary source material.
2. Use [context/nasa_se_phase_map.md](context/nasa_se_phase_map.md), [context/school_year_se_timeline.md](context/school_year_se_timeline.md), and [context/pre_a_deliverables_source_map.md](context/pre_a_deliverables_source_map.md) to understand how the handbook was mapped into this package and compressed into a student school year.
3. Work through [Checklists/Phase Pre-A Checklist.md](Checklists/Phase%20Pre-A%20Checklist.md) to assess whether the project is ready to leave Pre-A.
4. Draft artifacts from [Phase Deliverables/Pre-A/README.md](Phase%20Deliverables/Pre-A/README.md) and the linked templates in that folder.
5. Once the concept is selected and the Pre-A package is approved, move into [Checklists/Phase A Checklist.md](Checklists/Phase%20A%20Checklist.md) and the [Phase Deliverables/Phase A/README.md](Phase%20Deliverables/Phase%20A/README.md) package.
6. After the Phase A gate, use [Checklists/Phase B Checklist.md](Checklists/Phase%20B%20Checklist.md) and [Phase Deliverables/Phase B/README.md](Phase%20Deliverables/Phase%20B/README.md) to manage preliminary design and PDR readiness.
7. Use [Phase Deliverables Examples/README.md](Phase%20Deliverables%20Examples/README.md) when you want filled example documents that mirror the template structure and already carry the Lunabotics guidebook context.
8. After PDR, move into [Checklists/Phase C Checklist.md](Checklists/Phase%20C%20Checklist.md) and [Phase Deliverables/Phase C/README.md](Phase%20Deliverables/Phase%20C/README.md) to manage detailed design, fabrication readiness, CDR, PRR-if-needed evidence, and SIR entry.
9. After SIR, move into [Checklists/Phase D Checklist.md](Checklists/Phase%20D%20Checklist.md) and [Phase Deliverables/Phase D/README.md](Phase%20Deliverables/Phase%20D/README.md) to manage assembly, integration, test execution, and operational readiness.
10. After FRR or MRR style readiness, move into [Checklists/Phase E Checklist.md](Checklists/Phase%20E%20Checklist.md) and [Phase Deliverables/Phase E/README.md](Phase%20Deliverables/Phase%20E/README.md) to manage operations, sustainment, anomaly response, and bounded in-season upgrades.
11. After operations conclude, move into [Checklists/Phase F Checklist.md](Checklists/Phase%20F%20Checklist.md) and [Phase Deliverables/Phase F/README.md](Phase%20Deliverables/Phase%20F/README.md) to manage archival, storage or teardown, final reporting baseline, and closeout review readiness.

## School-year roadmap
Use this as the at-a-glance plan for an August to early May team year. It assumes Pre-A through Phase B are largely closed before winter break so spring can be used for build, integration, readiness, and operations. The fuller month-by-month version lives in [context/school_year_se_timeline.md](context/school_year_se_timeline.md).

```mermaid
gantt
	title Student Systems Engineering Roadmap
	dateFormat  YYYY-MM-DD
	axisFormat  %b

	section Fall
	Pre-A and MCR                :prea, 2026-08-17, 2026-09-04
	Phase A and SRR or MDR or SDR:pha, 2026-09-07, 2026-10-16
	Phase B and PDR              :phb, 2026-10-19, 2026-12-04

	section Spring
	Phase C with CDR and SIR     :phc, 2027-01-11, 2027-02-19
	Phase D with TRR ORR FRR/MRR :phd, 2027-02-22, 2027-04-16
	Phase E operations           :phe, 2027-04-19, 2027-05-07
	Phase F closeout overlap     :phf, 2027-04-26, 2027-05-07

	section Gates
	MCR                          :milestone, mcr, 2026-09-04, 1d
	SRR or MDR or SDR            :milestone, srr, 2026-10-16, 1d
	PDR                          :milestone, pdr, 2026-12-04, 1d
	CDR and SIR                  :milestone, cdr, 2027-02-19, 1d
	TRR                          :milestone, trr, 2027-03-05, 1d
	ORR                          :milestone, orr, 2027-03-26, 1d
	FRR or MRR                   :milestone, frr, 2027-04-16, 1d
	Ops complete and DRR-ready   :milestone, drr, 2027-05-07, 1d
```

## IPT ownership handoff
Use this to show when the team stops treating subsystem leads as provisional contributors and starts treating them as formal owners. Systems and PM keep baseline control the whole year, but the main handoff to IPT-led execution happens at the Phase A gate on entry to Phase B.

```mermaid
gantt
	title IPT Ownership Handoff Across the School Year
	dateFormat  YYYY-MM-DD
	axisFormat  %b

	section Systems and PM
	Whole-team concept leadership        :spm1, 2026-08-17, 2026-09-04
	Baseline control and integration     :spm2, 2026-09-07, 2027-05-07

	section Mobility and Structures
	Provisional lead and concept support :mob1, 2026-08-17, 2026-10-16
	Formal subsystem ownership           :mob2, 2026-10-19, 2027-05-07

	section Excavation and Material Handling
	Provisional lead and concept support :exc1, 2026-08-17, 2026-10-16
	Formal subsystem ownership           :exc2, 2026-10-19, 2027-05-07

	section Electrical and Avionics
	Provisional lead and concept support :ele1, 2026-08-17, 2026-10-16
	Formal subsystem ownership           :ele2, 2026-10-19, 2027-05-07

	section Autonomy and Controls
	Provisional lead and concept support :aut1, 2026-08-17, 2026-10-16
	Formal subsystem ownership           :aut2, 2026-10-19, 2027-05-07

	section Test Operations and Safety
	Shared readiness planning            :tos1, 2026-08-17, 2026-10-16
	Formal field and verification owner  :tos2, 2026-10-19, 2027-05-07
```

## Compact phase index
| Phase | Intent | Checklist | Context | Templates | Examples | Main review |
| --- | --- | --- | --- | --- | --- | --- |
| Pre-A | Feasible concepts and concept selection | [Phase Pre-A](Checklists/Phase%20Pre-A%20Checklist.md) | [Pre-A source map](context/pre_a_deliverables_source_map.md) | [Pre-A package](Phase%20Deliverables/Pre-A/README.md) | [Pre-A examples](Phase%20Deliverables%20Examples/Pre-A/README.md) | MCR |
| Phase A | Baselined ConOps, architecture, and top-level requirements | [Phase A](Checklists/Phase%20A%20Checklist.md) | [Phase A source map](context/phase_a_deliverables_source_map.md) | [Phase A package](Phase%20Deliverables/Phase%20A/README.md) | [Phase A examples](Phase%20Deliverables%20Examples/Phase%20A/README.md) | SRR, MDR or SDR |
| Phase B | Preliminary design and technology completion | [Phase B](Checklists/Phase%20B%20Checklist.md) | [Phase B source map](context/phase_b_deliverables_source_map.md) | [Phase B package](Phase%20Deliverables/Phase%20B/README.md) | [Phase B examples](Phase%20Deliverables%20Examples/Phase%20B/README.md) | PDR |
| Phase C | Detailed design, fabrication, and integration entry readiness | [Phase C](Checklists/Phase%20C%20Checklist.md) | [Phase C source map](context/phase_c_deliverables_source_map.md) | [Phase C package](Phase%20Deliverables/Phase%20C/README.md) | [Phase C examples](Phase%20Deliverables%20Examples/Phase%20C/README.md) | CDR, PRR if needed, SIR |
| Phase D | Assembly, integration, verification, validation, and field readiness | [Phase D](Checklists/Phase%20D%20Checklist.md) | [Phase D source map](context/phase_d_deliverables_source_map.md) | [Phase D package](Phase%20Deliverables/Phase%20D/README.md) | [Phase D examples](Phase%20Deliverables%20Examples/Phase%20D/README.md) | TRR, SAR, ORR, FRR or MRR |
| Phase E | Operations, sustainment, and bounded in-season evolution | [Phase E](Checklists/Phase%20E%20Checklist.md) | [Phase E source map](context/phase_e_deliverables_source_map.md) | [Phase E package](Phase%20Deliverables/Phase%20E/README.md) | [Phase E examples](Phase%20Deliverables%20Examples/Phase%20E/README.md) | PLAR-style assessment, CERR-style readiness, system upgrade review, safety review |
| Phase F | Closeout, archive, disposition, and cohort handoff | [Phase F](Checklists/Phase%20F%20Checklist.md) | [Phase F source map](context/phase_f_deliverables_source_map.md) | [Phase F package](Phase%20Deliverables/Phase%20F/README.md) | [Phase F examples](Phase%20Deliverables%20Examples/Phase%20F/README.md) | DRR |

## Folder structure and contents

### Root source
- [nasa_systems_engineering_handbook_0.md](nasa_systems_engineering_handbook_0.md): handbook-derived source content used to build the rest of this workspace.
- [draft-lunabotics-word-clean-versions-no-formatting-9-5-25.md](draft-lunabotics-word-clean-versions-no-formatting-9-5-25.md): competition-specific source used to tailor the example storyline, event cadence, deliverables, and operational constraints.

### Checklists
- [Checklists/Phase Pre-A Checklist.md](Checklists/Phase%20Pre-A%20Checklist.md): Pre-A exit checklist tied to the current deliverable templates.
- [Checklists/Phase A Checklist.md](Checklists/Phase%20A%20Checklist.md): Phase A checklist for baselining requirements, architecture, and review packages.
- [Checklists/Phase B Checklist.md](Checklists/Phase%20B%20Checklist.md): Phase B checklist for preliminary design, subsystem ownership, and PDR readiness.
- [Checklists/Phase C Checklist.md](Checklists/Phase%20C%20Checklist.md): Phase C checklist for detailed design, build-release artifacts, and CDR/SIR readiness, with PRR-if-needed evidence.
- [Checklists/Phase D Checklist.md](Checklists/Phase%20D%20Checklist.md): Phase D checklist for assembly, integration, test evidence, and ORR/FRR-style readiness.
- [Checklists/Phase E Checklist.md](Checklists/Phase%20E%20Checklist.md): Phase E checklist for operations, sustainment, anomaly response, and bounded in-season upgrades.
- [Checklists/Phase F Checklist.md](Checklists/Phase%20F%20Checklist.md): Phase F checklist for closeout execution, archival, disposition, and final handoff.

### Context
- [context/nasa_se_phase_map.md](context/nasa_se_phase_map.md): high-level mapping of NASA phase logic into this repo.
- [context/school_year_se_timeline.md](context/school_year_se_timeline.md): August-to-early-May planning overlay that compresses the NASA phase logic into a student academic year.
- [context/pre_a_deliverables_source_map.md](context/pre_a_deliverables_source_map.md): traceability between Pre-A deliverables and handbook source material.
- [context/phase_a_deliverables_source_map.md](context/phase_a_deliverables_source_map.md): traceability between Phase A deliverables and handbook source material.
- [context/phase_b_deliverables_source_map.md](context/phase_b_deliverables_source_map.md): traceability between Phase B deliverables and handbook source material.
- [context/phase_c_deliverables_source_map.md](context/phase_c_deliverables_source_map.md): traceability between Phase C deliverables and handbook source material.
- [context/phase_d_deliverables_source_map.md](context/phase_d_deliverables_source_map.md): traceability between Phase D deliverables and handbook source material.
- [context/phase_e_deliverables_source_map.md](context/phase_e_deliverables_source_map.md): traceability between Phase E deliverables and handbook source material.
- [context/phase_f_deliverables_source_map.md](context/phase_f_deliverables_source_map.md): traceability between Phase F deliverables and handbook source material.

### Pre-A deliverables
- [Phase Deliverables/Pre-A/README.md](Phase%20Deliverables/Pre-A/README.md): recommended fill order and usage notes.
- [Phase Deliverables/Pre-A/Stakeholder Expectations and MOEs Template.md](Phase%20Deliverables/Pre-A/Stakeholder%20Expectations%20and%20MOEs%20Template.md): mission need, stakeholders, objectives, and measures of effectiveness.
- [Phase Deliverables/Pre-A/Concept of Operations Template.md](Phase%20Deliverables/Pre-A/Concept%20of%20Operations%20Template.md): nominal and off-nominal operating concept.
- [Phase Deliverables/Pre-A/Analysis of Alternatives Template.md](Phase%20Deliverables/Pre-A/Analysis%20of%20Alternatives%20Template.md): comparison of candidate concepts and selection rationale.
- [Phase Deliverables/Pre-A/Preliminary Requirements Template.md](Phase%20Deliverables/Pre-A/Preliminary%20Requirements%20Template.md): draft top-level requirements and interface expectations.
- [Phase Deliverables/Pre-A/Risk Classification Template.md](Phase%20Deliverables/Pre-A/Risk%20Classification%20Template.md): project criticality and rigor tailoring.
- [Phase Deliverables/Pre-A/Initial Technical Risk Register Template.md](Phase%20Deliverables/Pre-A/Initial%20Technical%20Risk%20Register%20Template.md): early technical risks, owners, and mitigations.
- [Phase Deliverables/Pre-A/Team Roles and Facilities Template.md](Phase%20Deliverables/Pre-A/Team%20Roles%20and%20Facilities%20Template.md): staffing, skills, facilities, and support needs.
- [Phase Deliverables/Pre-A/Preliminary SEMP Template.md](Phase%20Deliverables/Pre-A/Preliminary%20SEMP%20Template.md): lightweight systems engineering management approach.
- [Phase Deliverables/Pre-A/Technology Readiness Assessment Template.md](Phase%20Deliverables/Pre-A/Technology%20Readiness%20Assessment%20Template.md): readiness snapshot for enabling technologies.
- [Phase Deliverables/Pre-A/Technology Development Plan Template.md](Phase%20Deliverables/Pre-A/Technology%20Development%20Plan%20Template.md): maturation plan for immature technologies.
- [Phase Deliverables/Pre-A/Preliminary Verification and Validation Approach Template.md](Phase%20Deliverables/Pre-A/Preliminary%20Verification%20and%20Validation%20Approach%20Template.md): early test, analysis, and demo strategy.
- [Phase Deliverables/Pre-A/Proposal Package Template.md](Phase%20Deliverables/Pre-A/Proposal%20Package%20Template.md): integrated request to proceed with the preferred concept.
- [Phase Deliverables/Pre-A/MCR Readiness Package Template.md](Phase%20Deliverables/Pre-A/MCR%20Readiness%20Package%20Template.md): concept review entry package.

### Phase A deliverables
- [Phase Deliverables/Phase A/README.md](Phase%20Deliverables/Phase%20A/README.md): recommended fill order and usage notes for the baselining slice.
- [Phase Deliverables/Phase A/Baselined ConOps Template.md](Phase%20Deliverables/Phase%20A/Baselined%20ConOps%20Template.md): mature operational concept for the selected architecture.
- [Phase Deliverables/Phase A/Baselined Top-Level Requirements Template.md](Phase%20Deliverables/Phase%20A/Baselined%20Top-Level%20Requirements%20Template.md): controlled top-level requirement set for SRR.
- [Phase Deliverables/Phase A/System Architecture Baseline Template.md](Phase%20Deliverables/Phase%20A/System%20Architecture%20Baseline%20Template.md): baseline architecture, major elements, and key design decisions.
- [Phase Deliverables/Phase A/Requirements Allocation Matrix Template.md](Phase%20Deliverables/Phase%20A/Requirements%20Allocation%20Matrix%20Template.md): flowdown of top-level requirements to major elements.
- [Phase Deliverables/Phase A/Interface Definition and Control Register Template.md](Phase%20Deliverables/Phase%20A/Interface%20Definition%20and%20Control%20Register%20Template.md): internal and external interface baseline.
- [Phase Deliverables/Phase A/Baselined SEMP Template.md](Phase%20Deliverables/Phase%20A/Baselined%20SEMP%20Template.md): baselined technical management approach.
- [Phase Deliverables/Phase A/Updated Technical Risk Register Template.md](Phase%20Deliverables/Phase%20A/Updated%20Technical%20Risk%20Register%20Template.md): Phase A technical risk baseline.
- [Phase Deliverables/Phase A/Updated Technology Readiness Assessment Template.md](Phase%20Deliverables/Phase%20A/Updated%20Technology%20Readiness%20Assessment%20Template.md): updated technology maturity evidence.
- [Phase Deliverables/Phase A/Technology Development Plan Update Template.md](Phase%20Deliverables/Phase%20A/Technology%20Development%20Plan%20Update%20Template.md): focused maturation plan for remaining gaps.
- [Phase Deliverables/Phase A/Verification and Validation Plan Template.md](Phase%20Deliverables/Phase%20A/Verification%20and%20Validation%20Plan%20Template.md): preliminary plan for verifying requirements and validating the design.
- [Phase Deliverables/Phase A/SRR Readiness Package Template.md](Phase%20Deliverables/Phase%20A/SRR%20Readiness%20Package%20Template.md): System Requirements Review entry package.
- [Phase Deliverables/Phase A/MDR or SDR Readiness Package Template.md](Phase%20Deliverables/Phase%20A/MDR%20or%20SDR%20Readiness%20Package%20Template.md): Mission Definition Review or System Definition Review entry package.

### Phase B deliverables
- [Phase Deliverables/Phase B/README.md](Phase%20Deliverables/Phase%20B/README.md): recommended fill order and usage notes for preliminary design.
- [Phase Deliverables/Phase B/Operations Plan Template.md](Phase%20Deliverables/Phase%20B/Operations%20Plan%20Template.md): executable operations planning derived from the mature ConOps.
- [Phase Deliverables/Phase B/Allocated Requirements Baseline Template.md](Phase%20Deliverables/Phase%20B/Allocated%20Requirements%20Baseline%20Template.md): formal flowdown of system requirements to subsystem specifications.
- [Phase Deliverables/Phase B/Preliminary Design Description Template.md](Phase%20Deliverables/Phase%20B/Preliminary%20Design%20Description%20Template.md): system-level preliminary design summary and key budgets.
- [Phase Deliverables/Phase B/Subsystem Design Specification Template.md](Phase%20Deliverables/Phase%20B/Subsystem%20Design%20Specification%20Template.md): reusable subsystem preliminary design specification format.
- [Phase Deliverables/Phase B/Interface Control Document Set Template.md](Phase%20Deliverables/Phase%20B/Interface%20Control%20Document%20Set%20Template.md): formal interface control package for subsystem seams.
- [Phase Deliverables/Phase B/Verification Cross-Reference Matrix Template.md](Phase%20Deliverables/Phase%20B/Verification%20Cross-Reference%20Matrix%20Template.md): requirement-to-verification mapping for preliminary design.
- [Phase Deliverables/Phase B/Integration Plan Template.md](Phase%20Deliverables/Phase%20B/Integration%20Plan%20Template.md): planned build and integration sequence with entrance and exit logic.
- [Phase Deliverables/Phase B/Preliminary Design Analysis and Trade Log Template.md](Phase%20Deliverables/Phase%20B/Preliminary%20Design%20Analysis%20and%20Trade%20Log%20Template.md): archived analyses and residual design trades.
- [Phase Deliverables/Phase B/Updated Technical Risk Register Template.md](Phase%20Deliverables/Phase%20B/Updated%20Technical%20Risk%20Register%20Template.md): Phase B risk baseline tied to subsystem design maturity.
- [Phase Deliverables/Phase B/Technology Completion and Heritage Assessment Template.md](Phase%20Deliverables/Phase%20B/Technology%20Completion%20and%20Heritage%20Assessment%20Template.md): technology maturation closure and heritage usage assessment.
- [Phase Deliverables/Phase B/Safety Data Package Template.md](Phase%20Deliverables/Phase%20B/Safety%20Data%20Package%20Template.md): safety evidence package for design and review decisions.
- [Phase Deliverables/Phase B/Phase B SEMP Update Template.md](Phase%20Deliverables/Phase%20B/Phase%20B%20SEMP%20Update%20Template.md): Phase B update to technical planning, control, and review management.
- [Phase Deliverables/Phase B/PDR Readiness Package Template.md](Phase%20Deliverables/Phase%20B/PDR%20Readiness%20Package%20Template.md): preliminary design review entry package.

### Phase C deliverables
- [Phase Deliverables/Phase C/README.md](Phase%20Deliverables/Phase%20C/README.md): recommended fill order and usage notes for detailed design and fabrication readiness.
- [Phase Deliverables/Phase C/Detailed Design Description Template.md](Phase%20Deliverables/Phase%20C/Detailed%20Design%20Description%20Template.md): system-level detailed design and product-baseline summary.
- [Phase Deliverables/Phase C/Product Baseline Index Template.md](Phase%20Deliverables/Phase%20C/Product%20Baseline%20Index%20Template.md): index of released build-to artifacts across hardware, software, and procedures.
- [Phase Deliverables/Phase C/Detailed Interface Control Update Template.md](Phase%20Deliverables/Phase%20C/Detailed%20Interface%20Control%20Update%20Template.md): final interface refinement and controlled interface changes.
- [Phase Deliverables/Phase C/Fabrication and Procurement Plan Template.md](Phase%20Deliverables/Phase%20C/Fabrication%20and%20Procurement%20Plan%20Template.md): make, buy, reuse, and readiness plan for fabrication or coding.
- [Phase Deliverables/Phase C/Manufacturing and Assembly Procedure Package Template.md](Phase%20Deliverables/Phase%20C/Manufacturing%20and%20Assembly%20Procedure%20Package%20Template.md): work instructions, tooling, and inspection points for build execution.
- [Phase Deliverables/Phase C/Software and Firmware Detailed Design and Release Plan Template.md](Phase%20Deliverables/Phase%20C/Software%20and%20Firmware%20Detailed%20Design%20and%20Release%20Plan%20Template.md): detailed design and release control for code-bearing products.
- [Phase Deliverables/Phase C/Detailed Verification and Validation Plan Template.md](Phase%20Deliverables/Phase%20C/Detailed%20Verification%20and%20Validation%20Plan%20Template.md): detailed verification procedures, validation events, and evidence planning.
- [Phase Deliverables/Phase C/Integration and Test Procedure Set Template.md](Phase%20Deliverables/Phase%20C/Integration%20and%20Test%20Procedure%20Set%20Template.md): staged integration procedures and anomaly-handling rules.
- [Phase Deliverables/Phase C/Operations Procedures and Training Package Template.md](Phase%20Deliverables/Phase%20C/Operations%20Procedures%20and%20Training%20Package%20Template.md): field procedures, staffing, qualification, and support package.
- [Phase Deliverables/Phase C/Configuration Status Accounting Log Template.md](Phase%20Deliverables/Phase%20C/Configuration%20Status%20Accounting%20Log%20Template.md): controlled release status and approved change record.
- [Phase Deliverables/Phase C/Updated Technical Risk Register Template.md](Phase%20Deliverables/Phase%20C/Updated%20Technical%20Risk%20Register%20Template.md): detailed-design and fabrication risk baseline.
- [Phase Deliverables/Phase C/Final Safety Data Package Template.md](Phase%20Deliverables/Phase%20C/Final%20Safety%20Data%20Package%20Template.md): final Phase C safety evidence and residual hazard package.
- [Phase Deliverables/Phase C/CDR Readiness Package Template.md](Phase%20Deliverables/Phase%20C/CDR%20Readiness%20Package%20Template.md): critical design review entry package.
- [Phase Deliverables/Phase C/SIR Readiness Package Template.md](Phase%20Deliverables/Phase%20C/SIR%20Readiness%20Package%20Template.md): system integration review entry package for Phase D handoff.

### Phase D deliverables
- [Phase Deliverables/Phase D/README.md](Phase%20Deliverables/Phase%20D/README.md): recommended fill order and usage notes for assembly, integration, and field-readiness work.
- [Phase Deliverables/Phase D/Integration and Test Campaign Execution Package Template.md](Phase%20Deliverables/Phase%20D/Integration%20and%20Test%20Campaign%20Execution%20Package%20Template.md): execution package for staged assembly, integration, and test work.
- [Phase Deliverables/Phase D/Test Readiness Review Package Template.md](Phase%20Deliverables/Phase%20D/Test%20Readiness%20Review%20Package%20Template.md): major integrated-test readiness package.
- [Phase Deliverables/Phase D/Verification and Validation Results Report Template.md](Phase%20Deliverables/Phase%20D/Verification%20and%20Validation%20Results%20Report%20Template.md): baselined qualification and acceptance evidence summary.
- [Phase Deliverables/Phase D/Discrepancy, Waiver, and Rework Log Template.md](Phase%20Deliverables/Phase%20D/Discrepancy,%20Waiver,%20and%20Rework%20Log%20Template.md): anomaly, waiver, and rework tracking ledger.
- [Phase Deliverables/Phase D/As-Built Configuration and Audit Package Template.md](Phase%20Deliverables/Phase%20D/As-Built%20Configuration%20and%20Audit%20Package%20Template.md): as-built baseline and functional or physical audit package.
- [Phase Deliverables/Phase D/Operator Manual Template.md](Phase%20Deliverables/Phase%20D/Operator%20Manual%20Template.md): operator reference for nominal and off-nominal use.
- [Phase Deliverables/Phase D/Maintenance Manual Template.md](Phase%20Deliverables/Phase%20D/Maintenance%20Manual%20Template.md): service and repair guidance for the assembled rover.
- [Phase Deliverables/Phase D/Operations Handbook Template.md](Phase%20Deliverables/Phase%20D/Operations%20Handbook%20Template.md): field execution handbook for crew flow, contingencies, and data handling.
- [Phase Deliverables/Phase D/Training and Qualification Record Template.md](Phase%20Deliverables/Phase%20D/Training%20and%20Qualification%20Record%20Template.md): operator and maintainer training closure record.
- [Phase Deliverables/Phase D/Logistics and Spares Plan Template.md](Phase%20Deliverables/Phase%20D/Logistics%20and%20Spares%20Plan%20Template.md): spares, support equipment, transport, and replenishment plan.
- [Phase Deliverables/Phase D/Updated Technical Risk Register Template.md](Phase%20Deliverables/Phase%20D/Updated%20Technical%20Risk%20Register%20Template.md): integration and field-readiness risk baseline.
- [Phase Deliverables/Phase D/Phase D Safety Review Package Template.md](Phase%20Deliverables/Phase%20D/Phase%20D%20Safety%20Review%20Package%20Template.md): Phase D safety evidence for integration, testing, and fielding.
- [Phase Deliverables/Phase D/System Acceptance Review Package Template.md](Phase%20Deliverables/Phase%20D/System%20Acceptance%20Review%20Package%20Template.md): system acceptance or release package after integrated build and test.
- [Phase Deliverables/Phase D/ORR Readiness Package Template.md](Phase%20Deliverables/Phase%20D/ORR%20Readiness%20Package%20Template.md): operational readiness review entry package.
- [Phase Deliverables/Phase D/FRR or MRR Readiness Package Template.md](Phase%20Deliverables/Phase%20D/FRR%20or%20MRR%20Readiness%20Package%20Template.md): final field-readiness package before competition operations.
- [Phase Deliverables/Phase D/Lessons Learned Log Template.md](Phase%20Deliverables/Phase%20D/Lessons%20Learned%20Log%20Template.md): capture of integration and fielding lessons.

### Phase E deliverables
- [Phase Deliverables/Phase E/README.md](Phase%20Deliverables/Phase%20E/README.md): recommended fill order and usage notes for operations and sustainment.
- [Phase Deliverables/Phase E/Operations Campaign Log Template.md](Phase%20Deliverables/Phase%20E/Operations%20Campaign%20Log%20Template.md): running log of competition or mission operations.
- [Phase Deliverables/Phase E/Operations and Maintenance Log Template.md](Phase%20Deliverables/Phase%20E/Operations%20and%20Maintenance%20Log%20Template.md): approved log of operations and maintenance actions.
- [Phase Deliverables/Phase E/Sustainment and Spares Status Log Template.md](Phase%20Deliverables/Phase%20E/Sustainment%20and%20Spares%20Status%20Log%20Template.md): status of support gear, spares, and sustainment posture.
- [Phase Deliverables/Phase E/Problem and Failure Report Log Template.md](Phase%20Deliverables/Phase%20E/Problem%20and%20Failure%20Report%20Log%20Template.md): problem or failure reports and resolution status.
- [Phase Deliverables/Phase E/Operational Configuration Change Log Template.md](Phase%20Deliverables/Phase%20E/Operational%20Configuration%20Change%20Log%20Template.md): controlled operational changes that do not reopen the architecture.
- [Phase Deliverables/Phase E/System Upgrade Review Package Template.md](Phase%20Deliverables/Phase%20E/System%20Upgrade%20Review%20Package%20Template.md): bounded upgrade or patch review package.
- [Phase Deliverables/Phase E/Replacement Operator and Maintainer Training Record Template.md](Phase%20Deliverables/Phase%20E/Replacement%20Operator%20and%20Maintainer%20Training%20Record%20Template.md): turnover and replacement-crew training record.
- [Phase Deliverables/Phase E/Engineering and Competition Data Package Template.md](Phase%20Deliverables/Phase%20E/Engineering%20and%20Competition%20Data%20Package%20Template.md): operational engineering and performance data package.
- [Phase Deliverables/Phase E/Operational Performance Assessment Report Template.md](Phase%20Deliverables/Phase%20E/Operational%20Performance%20Assessment%20Report%20Template.md): PLAR-style operational performance assessment.
- [Phase Deliverables/Phase E/Critical Event Readiness Review Package Template.md](Phase%20Deliverables/Phase%20E/Critical%20Event%20Readiness%20Review%20Package%20Template.md): CERR-style readiness package for major operational events.
- [Phase Deliverables/Phase E/Updated Technical Risk Register Template.md](Phase%20Deliverables/Phase%20E/Updated%20Technical%20Risk%20Register%20Template.md): operational and sustainment risk baseline.
- [Phase Deliverables/Phase E/Phase E Safety Review Package Template.md](Phase%20Deliverables/Phase%20E/Phase%20E%20Safety%20Review%20Package%20Template.md): safety evidence for active operations and sustainment.
- [Phase Deliverables/Phase E/Season Extension and Additional Objectives Package Template.md](Phase%20Deliverables/Phase%20E/Season%20Extension%20and%20Additional%20Objectives%20Package%20Template.md): request package for continued or expanded operations.
- [Phase Deliverables/Phase E/Phase F Closeout Preparation Plan Template.md](Phase%20Deliverables/Phase%20E/Phase%20F%20Closeout%20Preparation%20Plan%20Template.md): early closeout planning for the next phase.
- [Phase Deliverables/Phase E/Final Mission or Season Report Template.md](Phase%20Deliverables/Phase%20E/Final%20Mission%20or%20Season%20Report%20Template.md): final operational outcome report.
- [Phase Deliverables/Phase E/Phase E Lessons Learned Log Template.md](Phase%20Deliverables/Phase%20E/Phase%20E%20Lessons%20Learned%20Log%20Template.md): lessons learned captured during active operations.

### Phase F deliverables
- [Phase Deliverables/Phase F/README.md](Phase%20Deliverables/Phase%20F/README.md): recommended fill order and usage notes for closeout and archival work.
- [Phase Deliverables/Phase F/Closeout Action Tracker Template.md](Phase%20Deliverables/Phase%20F/Closeout%20Action%20Tracker%20Template.md): integrated status tracker for Phase F closure work.
- [Phase Deliverables/Phase F/Decommissioning, Disposal, and Storage Execution Record Template.md](Phase%20Deliverables/Phase%20F/Decommissioning,%20Disposal,%20and%20Storage%20Execution%20Record%20Template.md): actual execution record for hardware disposition or storage.
- [Phase Deliverables/Phase F/Supporting Process Closeout Record Template.md](Phase%20Deliverables/Phase%20F/Supporting%20Process%20Closeout%20Record%20Template.md): closeout record for support equipment, spaces, tools, and recurring processes.
- [Phase Deliverables/Phase F/Data Archive and Records Transfer Package Template.md](Phase%20Deliverables/Phase%20F/Data%20Archive%20and%20Records%20Transfer%20Package%20Template.md): archival and transfer package for data, code, and records.
- [Phase Deliverables/Phase F/Final Configuration and Asset Disposition Index Template.md](Phase%20Deliverables/Phase%20F/Final%20Configuration%20and%20Asset%20Disposition%20Index%20Template.md): authoritative final index of the as-closed system and its assets.
- [Phase Deliverables/Phase F/Final Mission or Season Report Baseline Template.md](Phase%20Deliverables/Phase%20F/Final%20Mission%20or%20Season%20Report%20Baseline%20Template.md): baselined final mission or season report for archive.
- [Phase Deliverables/Phase F/Lessons Learned Final Package Template.md](Phase%20Deliverables/Phase%20F/Lessons%20Learned%20Final%20Package%20Template.md): consolidated operational and project lessons for future teams.
- [Phase Deliverables/Phase F/Next Cohort Handoff and Reuse Plan Template.md](Phase%20Deliverables/Phase%20F/Next%20Cohort%20Handoff%20and%20Reuse%20Plan%20Template.md): formal handoff or reuse plan for the next team.
- [Phase Deliverables/Phase F/DRR Readiness Package Template.md](Phase%20Deliverables/Phase%20F/DRR%20Readiness%20Package%20Template.md): closeout review readiness package.

### Example packages
- [Phase Deliverables Examples/README.md](Phase%20Deliverables%20Examples/README.md): overview of the filled example deliverable sets.
- [Phase Deliverables Examples/Pre-A/README.md](Phase%20Deliverables%20Examples/Pre-A/README.md): example Pre-A concept-study package.
- [Phase Deliverables Examples/Phase A/README.md](Phase%20Deliverables%20Examples/Phase%20A/README.md): example Phase A baselining package.
- [Phase Deliverables Examples/Phase B/README.md](Phase%20Deliverables%20Examples/Phase%20B/README.md): example Phase B preliminary-design package.
- [Phase Deliverables Examples/Phase C/README.md](Phase%20Deliverables%20Examples/Phase%20C/README.md): example Phase C detailed-design and build-release package.
- [Phase Deliverables Examples/Phase D/README.md](Phase%20Deliverables%20Examples/Phase%20D/README.md): example Phase D assembly, integration, and field-readiness package.
- [Phase Deliverables Examples/Phase E/README.md](Phase%20Deliverables%20Examples/Phase%20E/README.md): example Phase E operations and sustainment package.
- [Phase Deliverables Examples/Phase F/README.md](Phase%20Deliverables%20Examples/Phase%20F/README.md): example Phase F closeout, archive, and handoff package.

### Archived reference material
- [old tempaltes/Engineering the Baseline Architecture for Custom Laser DSPs-- Example.md](old%20tempaltes/Engineering%20the%20Baseline%20Architecture%20for%20Custom%20Laser%20DSPs--%20Example.md): legacy example kept for reference.
- [old tempaltes/NASA AoA-- TEMPLATE.md](old%20tempaltes/NASA%20AoA--%20TEMPLATE.md): earlier analysis of alternatives template draft.
- [old tempaltes/NASA Phase A Systems Requirements Engineering Framework-- TEMPLATE.md](old%20tempaltes/NASA%20Phase%20A%20Systems%20Requirements%20Engineering%20Framework--%20TEMPLATE.md): earlier requirements framework draft.
- [old tempaltes/NASA Pre-Phase A- TEMPLATE.md](old%20tempaltes/NASA%20Pre-Phase%20A-%20TEMPLATE.md): earlier Pre-Phase A template draft.
- [old tempaltes/NASA Technology Readiness Assessment-- TEMPLATE.md](old%20tempaltes/NASA%20Technology%20Readiness%20Assessment--%20TEMPLATE.md): earlier TRA template draft.
- [old tempaltes/The NASA Risk Statement Protocol- TEMPLATE.md](old%20tempaltes/The%20NASA%20Risk%20Statement%20Protocol-%20TEMPLATE.md): earlier risk statement reference.