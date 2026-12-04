# Stage Exit & Next-Stage Forecast

For an ordinary question or paragraph give the result, a material limit or open decision if any, and the next authorized action. Honor a narrower answer-only request. Keep durable records in the authorized manifest. At a formal stage exit, requested forecast or handoff, or a stage-level plan or block, use the seven numbered sections below. Distinguish author confirmation, academic and document readiness, and observed submission. Translate headings and field labels when appropriate. Keep section order and every field in the Deliverable Verification and Risk Forecast tables, even for an inline-only reply. If the user reports a stage as already complete, identify what is user-reported and what you checked. For a plan-only continuation, identify the last known stage and the stage being planned. Keep forecast artifacts separate from files already created.

## 1. Stage Summary

In plain language, explain what happened, why it mattered, what you found, and the impact on the paper. State the current stage and what remains provisional or outside scope.

## 2. Deliverable Verification

| Deliverable | Actual path or inline location | Version | Completion status | Evidence of verification |
| --- | --- | --- | --- | --- |

Inspect the file when possible. Record checks performed and results. Include a separate row for each output, including an inline audit or plan, and state when no files were created. Use pending for proposed files, user-reported or unverified for claimed artifacts you could not inspect, and inline when only chat content exists. A filename, request, plan, or user claim alone cannot establish file creation, approval, or correctness. Mark unknown or inapplicable revisions and paths explicitly. Record manifest or change log updates when made.

## 3. Quality Gate

Use **Pass**, **Conditional Pass**, or **Revision Required**. A **Pass** applies to the explicitly scoped work only when acceptance checks and any applicable gate are met. A **Conditional Pass** permits bounded progress with conditions and a named check. **Revision Required** blocks the affected work when a key prerequisite fails, evidence materially contradicts the result, or integrity requirements prohibit proceeding. Explain the evidence, open issues, gate A, B or C where applicable, and what can proceed. For each material open condition record its owner, closure test and checkpoint, affected work, safe independent work and fallback. Reuse an existing issue ID. Leave unavailable information marked unknown. If a plan passes as a plan, report the execution gate separately as pending, conditional, or blocked.

## 4. Next-Stage Planning

Give the English and Chinese names from [stages.md](stages.md), the core objective, inputs to prepare, concrete tasks in order, expected files or inline outputs, decisions that require the user or student, and any prerequisite to resolve first. For plan-only continuation, forecast the stage that the user asked to plan. If a blocker prevents entering the nominal next stage, give that stage and state the prerequisite for entering it.

After Stage 7, identify the terminal action as **Student Confirmation & Submission / 学生确认与提交**. No further writing stage is required after approval. When Stage 7 is incomplete, plan the remaining review work first. Student confirmation and submission stay with the student.

## 5. Model & Mode Recommendation

Begin this section with one filled-in routing line:

**Path (轻量／完整)** = Light (轻量) or Full (完整), choosing one for the next action and giving its trigger. **Environment** = Chat or Work. **Capability and effort** = recommended tier and effort. **Switch** = observed change or none.

Then use [routing.md](routing.md) to explain the recommendation as needed. Include the available model if evidenced, thinking effort or closest available tier, reason, and actual switch status. If the destination picker cannot be observed, give a capability tier and the manual action. State the purpose of any separate verification pass.

## 6. Risk Forecast

| Risk Description | Evidence | Severity | Confidence | Preventive Action |
| --- | --- | --- | --- | --- |

Report one explicit severity and one explicit confidence label for each risk. Use **P0** for an integrity, validity, or delivery blocker, **P1** for a material risk to a claim, score, or deliverable, and **P2** for a contained issue. Use **High**, **Medium**, or **Low** confidence, or their translations. In the evidence column, identify the observed fact, reported issue, missing input, or assumption supporting the rating. Connect the forecast to the next decision, with the first check that could resolve uncertainty and the person or source needed. Connect each material risk to a test, source check, scope guard or student decision. Do not invent probabilities. If no material risk is identifiable, state the inspection scope and what would change that assessment.

## 7. Next-Stage Execution Prompt

Write a single copyable prompt using actual project and status information. Include project context, confirmed decisions, next-stage objective and tasks, accessible inputs and missing inputs, expected deliverables, constraints, completion and verification criteria, and stop conditions. Include authorized read and write scope. In Work, specify operations on project files, verification and where outputs belong if known. In Chat, specify discussion, reasoning, student decisions, and expected review output. For the destination with the installed skill, start with `$academic-writing-workflow` and the stage number. For a different surface, provide enough context to run even if the skill is not installed there. Incorporate a prior unresolved risk and its first check when relevant. Request the seven-section handoff at completion. At the terminal action, make the prompt a student-owned confirmation and submission checklist or a prompt for the remaining bounded review.

Before sending, check the reply against all seven sections. Confirm that each deliverable has a location, version, status, and verification entry, and each identified risk has a distinct evidence entry, severity, confidence label, and preventive action.
