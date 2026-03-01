---
description: Build a draft CAPA document through guided analysis — root cause validation, corrective and preventive action design, effectiveness criteria, and timeline
argument-hint: "<deviation ID or investigation context>"
---

# /generate-capa — CAPA Draft Builder

Build a draft CAPA (Corrective Action / Preventive Action) document from deviation investigation findings through guided analysis. Walks the user through root cause validation, action design, and effectiveness planning.

The output is a working draft — a starting point that gets past the blank CAPA form. It must be reviewed, refined, and approved by qualified QA personnel through the organization's normal CAPA approval workflow.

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

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Search connected systems for context that should inform CAPA design:

- **The deviation investigation report**: Search for the investigation record associated with the deviation ID. If found, pull the root cause analysis and scope assessment rather than asking the user to re-state them.
- **Existing open CAPAs**: Search for CAPAs with related root causes, affected products, or the same carrier/lane/facility. If there's already an open CAPA addressing a similar systemic issue, surface it — this deviation may belong under it rather than spawning a duplicate. "I found an open CAPA for [related issue] — should this deviation be added to it, or does it need its own CAPA?"
- **Previous closed CAPAs**: Search for closed CAPAs with similar root causes. If this same root cause was addressed before and it's back, that's critical context — the previous CAPA may not have been effective, and the new one needs to account for why.

Present findings to the user for confirmation before proceeding.

### Step 2: Validate Root Cause

Before designing CAPA, confirm the root cause is:
- Specific enough to design actions against
- Systemic (not just the immediate cause)
- Validated (addressing it would have prevented the event)

If the root cause seems superficial (e.g., "human error," "communication breakdown"), push back and suggest deeper analysis before proceeding.

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

If pushing back on a weak root cause, search for the original investigation report to reference the full root cause analysis. This avoids re-doing work — the deeper analysis may already exist in the investigation but got summarized too aggressively when carried forward to the CAPA.

### Step 3: Design Corrective Actions

Corrective actions address the root cause of THIS specific event.

For each proposed action:
1. State the specific action clearly
2. Identify the responsible person/role
3. Propose a realistic due date
4. Assess where it falls on the effectiveness hierarchy:
   - Elimination > Substitution > Engineering control > Administrative control > Detection
5. Flag if the proposed action is only administrative (retraining, procedure update) — recommend supplementing with higher-level controls where feasible

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Search for the SOP or procedure that the corrective action will modify. If the action is "update shipping procedure to require priority service," find the current shipping procedure so the user can see exactly what needs to change. This turns a vague action into a specific one — "update Section 4.3 of SOP-SHIP-001 to add carrier service level requirements" is a better corrective action than "update the shipping procedure."

Also search for previous CAPAs with similar corrective actions. If the organization has tried "retrain warehouse staff" three times for similar issues and it keeps recurring, that's evidence the action isn't effective at this hierarchy level — surface it.

### Step 4: Design Preventive Actions

Preventive actions extend the fix to prevent the root cause from causing problems in OTHER areas.

Ask: "Where else in the operation could this same root cause create a problem?"

- Other products on the same shipping lane?
- Other carriers with the same qualification gap?
- Other facilities with similar equipment?
- Other processes with the same procedural gap?

Design actions that address the broader vulnerability, not just the specific instance.

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

This is where document access makes preventive actions concrete instead of theoretical. Search for:

- **Other SOPs with the same gap**: If the root cause was a missing requirement in a shipping procedure, search for other shipping or handling procedures that might have the same gap. A junior might fix one SOP — a senior thinks about all the related SOPs.
- **Carrier or facility qualification records**: If the root cause involves a carrier or facility, search for qualification documents to understand the scope of the vulnerability — how many products move through that lane or facility?

Surface findings so the user can assess the real scope: "I found 4 other procedures that reference carrier selection but don't specify service level requirements — should the preventive action cover all of them?"

### Step 5: Define Effectiveness Criteria

For each CAPA, define how you will KNOW it worked:

- **Metric**: What will you measure?
- **Method**: How will you measure it?
- **Threshold**: What does "effective" look like?
- **Period**: How long will you monitor? (minimum 90 days recommended)
- **Data source**: Where will the measurement data come from?

Effectiveness criteria must be defined NOW, not at closure. This is a common audit finding.

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Search for effectiveness criteria from previous CAPAs addressing similar root causes. Good effectiveness criteria are hard to write from scratch — seeing how the organization has measured similar things before gives the user a concrete reference point. If previous criteria were weak (e.g., "no recurrence" with no defined monitoring method), note that too — it's a chance to do it better this time.

### Step 6: Generate Draft CAPA Document

Generate a working draft. If an organization-specific CAPA template was found in connected systems, use that format instead of the default below.

```
## DRAFT — CAPA Record
## Review all sections before routing for approval. This draft was generated with AI assistance and must be verified by qualified QA personnel.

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

### 9. Related Documents Referenced
[Documents found and used during CAPA development, with source locations]
- [document name] — [where it was found] — [how it informed the CAPA]

### 10. Approvals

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
- If previous CAPAs for similar issues were found — does this draft account for why the earlier fix didn't hold?

## Notes

- If the root cause analysis is incomplete or superficial, do NOT proceed to CAPA design. Suggest the user run `/root-cause` first. A CAPA built on a weak root cause will fail.
- Encourage the user to aim for engineering controls or higher on the effectiveness hierarchy. Flag when all proposed actions are administrative only.
- Remind the user that CAPA closure requires evidence of effectiveness, not just completion of tasks.
- If the CAPA involves changes to validated processes or systems, flag the need for change control.
- All document searches are assistive — surface what you find, let the user confirm relevance. Never silently incorporate a document into the analysis without showing the user what was found and where it came from.
- When no connected systems are available, the workflow functions identically to the non-connected version. Note the absence naturally rather than listing every search that wasn't performed.
