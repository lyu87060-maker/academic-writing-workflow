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

## Decisions, understanding and provenance

Use the existing manifest or decision log. For a consequential question record its ID, author's initial position and reason (or undecided), available evidence and limit, origin of the idea, previous exposure, later alternatives, and the actual decision. Identify material from an original source, an author judgment, AI suggestion or inference, a shared development, a scenario assumption and an unknown as appropriate. Preserve mixed origins and the source locator. Record demonstrated understanding from the author's own explanation, the person who drafted the words, what was adopted or changed, and any required AI-use disclosure separately. A bare assent can authorize a narrowly stated action; it does not establish comprehension, authorship or course permission. When a brief assent follows several possible actions, leave the consequential choice open.

Reuse the author's answer and its locator on continuation. Reopen a frozen decision only when the author requests it or new evidence, a material requirement conflict or a failed calculation changes its basis. Record the trigger and downstream scope, preserve the old entry, and request only the decision that remains necessary. When resuming with conflicting draft names, use verified manifest authority over timestamps. If authority remains ambiguous, ask once and continue safe read-only work.

## Counter-review and revision

When a completed blind assessment is supplied for the current source revision, cite its actual document or returned message and the version it examined. Carry out one consolidated repair, then reopen the saved file and verify the changes as its editor. This completes the normal revision cycle. Start another independent review only on the author's request or a newly evidenced consequential conflict that the current review and targeted checks cannot settle. Record that trigger before opening it.

Use two rows in the repair log: (1) Original independent assessment — input revision, actual assessment file or returned response; (2) Saved revision checked by the editor — new revision, actual read-back/diff and affected dependencies. A hash ties a check to a file; it does not identify a reviewer. An independent assessment of the new revision can be added only with its triggering issue or author request and a separately retrievable completed response addressing that exact revision. If the response cannot be retrieved, record the claim as unverified. Keep parallel checks performed during the editor read-back in the editor row.

When conducting a first consequential content review, give a fresh reviewer the assessed question, rubric, exact draft revision, original sources and permitted scope. Withhold earlier recommendations, verdicts and old essays until the reviewer returns their own assessment. Request the strongest defensible counterargument or alternative interpretation, where it is supported, what it would change and when the original claim would still hold. The assigned reviewer returns their own findings directly. A reviewer session already separated from the drafting session is one independent review. Multiple checks by that reviewer are parts of the same review. Attribute any additional review only if its separate completed response and the input scope can be located. A requested, attempted, pending or failed review stays unverified. Record the observable reviewer, input version and completed response locator, or state that only a self-check is evidenced. Use a count only when each counted response has this evidence. If unavailable, label any self-check as such and carry unresolved material issues forward.

After the first judgment, compare past work only as needed. Distinguish common assignment constraints and sources from discretionary mechanisms, assumptions and argument order. Keep warranted similarities. Retain author-specific reasoning unless there is a documented problem. Style preference alone is optional and is not a repair trigger.

For each proposed repair record location, problem, supporting source or criterion, consequence and the smallest adequate change. Apply only authorized and supported fixes. Take a before snapshot, verify the new artifact, compare changed passages and explicitly check affected dependencies. Audit intended claim, limits and causal strength, attribution or quotes, citations and the exact proposition each supports, numbers, units, populations, formulas and reported results. Inspect protected neighboring text and version identifiers. Record observed differences and a **keep, revert or refer to author** result for each material change. Unapproved changes to a frozen judgment go to the author. When the evidence supports the current text, record that finding and keep it. Retain the old revision and canonical pointer until repair and verification succeed.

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

Extract AI rules from available official course materials. Check tutoring, research, feedback, intermediate drafts in any language, translation, editing and submission-oriented assembly individually. Bind each status to its actual source and conditions. Record the source, permitted activities, prohibited or uncertain activities, disclosure instructions and any template requirement. Check permission separately for ideation, drafting, translation, editing, and submission-oriented assembly. With an unknown rule, offer in-scope planning, source checks or feedback and hold restricted or uncertain actions until an authoritative rule is provided. When course instructions conflict, escalate the conflict and keep affected content or submission readiness blocked. Preserve the student's own views and credit sources. The student's own authorship confirmation and submission remain required.

When permitted and helpful, apply Academic Humanizer to selected language passages only. Load the separate Academic Humanizer skill before applying it. If it is unavailable, record that it was unused and continue with any authorized language review. Keep before and after passages and produce a difference report, including section, change, rationale and pass, revert, or escalate outcome. Compare automatically wherever tools permit and review meaning against the original text and sources. Check **Claim Preservation**, **Meaning Preservation**, **Citation Preservation**, **Numerical Consistency**, and **Academic Integrity**. Audit figures, units, formulas, results, qualifiers, claims, argument links, and citation locations. Reject or isolate changes that alter protected meaning or evidence, and require author confirmation for any proposed substantive edit. Detection scores establish neither authorship nor originality. Requests to conceal required disclosure or evade detection must not be carried out.
