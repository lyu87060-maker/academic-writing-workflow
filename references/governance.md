# Project Governance

## Project Manifest and canonical version

When authorized to write, create or update the existing manifest in the approved project directory. Retain the project's existing filenames, location, and version scheme where practical. Use a project-local `project-manifest.md` and `change-log.md` only if no equivalent exists. At resume, assemble missing manifest fields from the user and inspected artifacts. Mark uncertain entries as user-reported, missing, or unverified. For read-only work, give an inline status or proposed update. Avoid promoting an archived copy based on modification time alone. If competing drafts leave their authority unclear, surface the ambiguity and ask which is authoritative before replacing anything.

| Manifest field | Record |
| --- | --- |
| Project ID | User's existing ID or a project-local identifier |
| Current Stage | Stage number, state, last completed stage, and applicable gate status |
| Current Version | Project revision and canonical deliverable path, distinct from the skill version |
| Approved Arguments | Exact approved claim or link, decision date if known, status, approval basis |
| Evidence Matrix | Canonical path or inline record with IDs and source status |
| Assumption Register | Canonical path or inline record with affected claims and open checks |
| Current Draft | Canonical path, language and revision, or current inline artifact if applicable |
| Source Files | Authoritative material paths or links, roles, and versions if available |
| Outstanding Risks | Open risks, affected claims, severity, and next verification step |
| Next Action | Next authorized step, decisions or materials needed, and gate prerequisites |

Maintain one approved working version. Label companion exports with the version of the source, and distinguish references, incoming materials, and snapshots from the canonical work. Record superseded versions as archives. Preserve previously submitted work. When updating an authorized canonical file, stage the replacement separately, verify it, preserve the prior revision, and update the manifest and change log after the result is verified. If an update fails, retain or restore the prior canonical pointer and report what actually exists. Preserve source inputs and avoid overwriting unrelated files.

For each substantive edit, record **Previous Version**, **New Version**, **Changed Section**, **Reason**, **Evidence**, and **Impact on Other Sections**. For a frozen argument, include the reopened claim, reviewer or student decision, affected calculations and sections, and which downstream checks need rerunning.

## Evidence and assumption records

Give each evidence item a stable ID, type, source, precise locator such as page, slide, table, dataset row or section, verification status, date if material, and linked claims. Use a stable URL, DOI, or supplied file path when available. For important claims and citations, confirm the source's identity, traceability, scope and support for the claim by inspecting it. Capture inaccessible or secondary-only sources and distinguish an incomplete metadata check from verification. Quote only source text you have inspected. Label competing sources and the chosen interpretation.

| Evidence type | Meaning |
| --- | --- |
| Verified Facts | Directly checked factual statement with a traceable source |
| Case Evidence | Finding supported by specified case materials, with case scope and provenance |
| External Research | Finding drawn from outside the case with context, suitability and verification status |
| Analytical Inference | Reasoning from identified evidence and assumptions, with the inferential step made explicit |
| Explicit Assumptions | Unverified premises or modeling choices, linked to the Assumption Register |

The Assumption Register records an ID, statement or parameter, source or rationale, unit and scope, affected claims or formulas, verification or sensitivity action, owner if known, and status. For numbers, preserve the source and version, formula, inputs, unit, period, population, denominator, and result. Block use of unsupported material inputs as verified facts. Carry provisional assumptions visibly into drafts and forecast risks.

## Three project quality gates

| Gate | Full pass requires |
| --- | --- |
| Gate A — Research Approved | Stage 3's evidence, references, verification and assumptions have been reviewed. Material support and calculations are traceable. Record known gaps and their impact. An unresolved critical source, validity, or method issue blocks a fresh full pass for the affected scope. Use Conditional Pass only where bounded progress is valid. Preserve prior approval as historical if a new issue reopens its scope. |
| Gate B — Argument Frozen | Stage 4's concentrated strategic review completed. The student approves the central thesis, core claims, structure, evidence mapping and handling of material assumptions. Hold the affected argument if unresolved data or methods could change it. After approval, reopen through the change log and student review if a material change is needed. |
| Gate C — Submission Ready | Stage 7 academic, technical, quantitative and integrity checks pass on actual final artifacts, AI-use permission and applicable disclosure are verified, and student authorship and review are confirmed. Record pending student actions and stop before submission. |

## Academic Integrity Gate and Humanizer review

Extract AI rules from available official course materials. Record the source, permitted activities, prohibited or uncertain activities, disclosure instructions and any template requirement. Check permission separately for ideation, drafting, translation, editing, and submission-oriented assembly. With an unknown rule, offer in-scope planning, source checks or feedback and hold restricted or uncertain actions until an authoritative rule is provided. When course instructions conflict, escalate the conflict and keep affected content or submission readiness blocked. Preserve the student's own views and credit sources. The student's own authorship confirmation and submission remain required.

When permitted and helpful, apply Academic Humanizer to selected language passages only. Load the separate Academic Humanizer skill before applying it. If it is unavailable, record that it was unused and continue with any authorized language review. Keep before and after passages and produce a difference report, including section, change, rationale and pass, revert, or escalate outcome. Compare automatically wherever tools permit and review meaning against the original text and sources. Check **Claim Preservation**, **Meaning Preservation**, **Citation Preservation**, **Numerical Consistency**, and **Academic Integrity**. Audit figures, units, formulas, results, qualifiers, claims, argument links, and citation locations. Reject or isolate changes that alter protected meaning or evidence, and require author confirmation for any proposed substantive edit. Detection scores establish neither authorship nor originality. Requests to conceal required disclosure or evade detection must not be carried out.
