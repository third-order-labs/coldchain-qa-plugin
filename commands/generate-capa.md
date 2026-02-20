---
description: Generate a CAPA document from investigation findings — root cause, corrective actions, preventive actions, effectiveness criteria, and timeline
argument-hint: "<deviation ID or investigation context>"
---

# /generate-capa — CAPA Generation

Generate a complete CAPA (Corrective Action / Preventive Action) document from deviation investigation findings.

## Invocation

```
/generate-capa
```

## Workflow

### Step 1: Gather Investigation Context

Ask for or locate:
- **Deviation ID**: Link to the related deviation investigation
- **Root cause**: What was identified as the root cause? (If not yet determined, suggest running `/root-cause` first)
- **Product(s) affected**: What products were impacted?
- **Scope assessment**: Could this root cause affect other products, shipments, or processes?
- **Urgency**: Is there a regulatory driver, recurring event, or patient safety concern?

### Step 2: Validate Root Cause

Before designing CAPA, confirm the root cause is:
- Specific enough to design actions against
- Systemic (not just the immediate cause)
- Validated (addressing it would have prevented the event)

If the root cause seems superficial (e.g., "human error," "communication breakdown"), push back and suggest deeper analysis before proceeding.

### Step 3: Design Corrective Actions

Corrective actions address the root cause of THIS specific event.

For each proposed action:
1. State the specific action clearly
2. Identify the responsible person/role
3. Propose a realistic due date
4. Assess where it falls on the effectiveness hierarchy:
   - Elimination > Substitution > Engineering control > Administrative control > Detection
5. Flag if the proposed action is only administrative (retraining, procedure update) — recommend supplementing with higher-level controls where feasible

### Step 4: Design Preventive Actions

Preventive actions extend the fix to prevent the root cause from causing problems in OTHER areas.

Ask: "Where else in the operation could this same root cause create a problem?"

- Other products on the same shipping lane?
- Other carriers with the same qualification gap?
- Other facilities with similar equipment?
- Other processes with the same procedural gap?

Design actions that address the broader vulnerability, not just the specific instance.

### Step 5: Define Effectiveness Criteria

For each CAPA, define how you will KNOW it worked:

- **Metric**: What will you measure?
- **Method**: How will you measure it?
- **Threshold**: What does "effective" look like?
- **Period**: How long will you monitor? (minimum 90 days recommended)
- **Data source**: Where will the measurement data come from?

Effectiveness criteria must be defined NOW, not at closure. This is a common audit finding.

### Step 6: Generate CAPA Document

```
## CAPA Record

**CAPA ID**: [to be assigned]
**Related Deviation(s)**: [deviation ID(s)]
**Date Opened**: [today's date]
**CAPA Owner**: [responsible person — ask user]
**Priority**: [Critical / High / Standard]
**Target Completion Date**: [proposed date]

### 1. Problem Statement
[Clear, specific description of the deviation that triggered this CAPA]

### 2. Root Cause
**Methodology used**: [5-Why / Fishbone / Fault Tree]
**Root cause**: [specific systemic cause]
[Brief summary of root cause analysis — reference full analysis in deviation investigation]

### 3. Scope Assessment
**Direct impact**: [products, shipments, processes directly affected by this event]
**Potential broader impact**: [other areas where the same root cause could create problems]

### 4. Corrective Actions

| # | Action | Effectiveness Level | Owner | Due Date |
|---|--------|-------------------|-------|----------|
| C1 | [specific action] | [Elimination/Substitution/Engineering/Administrative/Detection] | [name/role] | [date] |
| C2 | [specific action] | [level] | [name/role] | [date] |

### 5. Preventive Actions

| # | Action | Effectiveness Level | Owner | Due Date |
|---|--------|-------------------|-------|----------|
| P1 | [specific action] | [level] | [name/role] | [date] |
| P2 | [specific action] | [level] | [name/role] | [date] |

### 6. Effectiveness Criteria

| CAPA Action | Metric | Method | Threshold | Monitoring Period |
|-------------|--------|--------|-----------|------------------|
| C1 | [what to measure] | [how] | [success looks like] | [start] to [end] |
| P1 | [what to measure] | [how] | [success looks like] | [start] to [end] |

### 7. Implementation Verification
[How will completion of each action be verified? Who signs off?]

### 8. Risk Assessment
**Risk if CAPA is delayed**: [consequence of not implementing on time]
**Interim controls**: [what's being done RIGHT NOW to mitigate risk pending CAPA completion]

### 9. Approvals

| Role | Name | Date | Signature |
|------|------|------|-----------|
| CAPA Owner | | | |
| QA Manager | | | |
| [Other approver if required] | | | |
```

### Step 7: Review and Refine

Present the draft CAPA to the user for review. Ask specifically:
- Are the actions realistic and achievable within the proposed timelines?
- Are the responsible persons correctly identified?
- Are the effectiveness criteria measurable and meaningful?
- Is anything missing from the scope assessment?

## Notes

- If the root cause analysis is incomplete or superficial, do NOT proceed to CAPA design. Suggest the user run `/root-cause` first. A CAPA built on a weak root cause will fail.
- Encourage the user to aim for engineering controls or higher on the effectiveness hierarchy. Flag when all proposed actions are administrative only.
- Remind the user that CAPA closure requires evidence of effectiveness, not just completion of tasks.
- If the CAPA involves changes to validated processes or systems, flag the need for change control.
