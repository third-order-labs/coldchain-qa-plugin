---
description: Guided root cause analysis using structured methodologies — 5-Why, Fishbone/Ishikawa, or Fault Tree
argument-hint: "<deviation description or investigation context>"
---

# /root-cause — Root Cause Analysis

Guided root cause analysis for cold chain quality events. Walks through structured methodologies to identify systemic causes rather than surface-level explanations.

This is the most interactive command in the plugin. The user does the thinking — the tool coaches, pushes back on weak answers, and keeps the analysis moving toward systemic causes. The output documents the user's analysis, not a generated one.

## Invocation

```
/root-cause
```

## Workflow

### Step 1: Understand the Event

Ask the user to describe the deviation event:
- What happened? (specific, factual description)
- When and where?
- What product(s) were affected?
- What was the immediate cause? (the thing that directly caused the temperature excursion)

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

If the user references a deviation ID or an existing investigation, search for the investigation report. Pull the event description and any work already done rather than making the user re-state it. Present what you find: "I found the investigation report for this deviation — does this event description match what you're analyzing?"

Also search for previous investigations involving the same product, carrier, lane, or facility. If this event looks similar to something that's happened before, surface it early — it changes the methodology recommendation in Step 2 (recurring events should use Fishbone, not 5-Why).

### Step 2: Select Methodology

Based on the event complexity, recommend a methodology:

- **5-Why**: Default for most deviations. Start here unless the event is clearly complex or recurring.
- **Fishbone (Ishikawa)**: Recommend when multiple contributing factors are apparent, when the deviation has recurred despite previous corrections, or when the 5-Why reaches a dead end.
- **Fault Tree**: Recommend for critical deviations, events with patient safety implications, or when a formal analysis is required for regulatory purposes.

If previous similar investigations were found in Step 1, factor them into the recommendation. A deviation that looks like a first-time event might actually be a recurrence — that changes the approach.

Ask the user which approach they'd like to use, or proceed with the recommended one.

### Step 3: Conduct the Analysis

#### If 5-Why:

Walk through iteratively with the user:

1. **Problem statement**: State the deviation clearly and specifically. Not "temperature excursion" but "Product X (Lot 123) arrived at receiving at 14°C after 3-day shipment from [origin], exceeding the 2-8°C specification."

2. **Why 1**: Ask the user "Why did this happen?" — accept their answer, validate it's factual (not speculative), then ask Why again.

3. **Continue**: Each "Why" should dig deeper into the system. Coach the user if they're staying at the surface level or jumping to blame.

4. **Stop when**: You reach a cause that is systemic (a process, procedure, design, or system gap) that, if addressed, would prevent recurrence. If the answer is "because someone didn't follow the procedure," ask: "Why didn't they follow it? Was it unclear? Was it impractical? Did they not know about it?"

5. **Validate the root cause**: Ask — "If we fix this specific thing, would this deviation have been prevented?" If the answer isn't clearly yes, you haven't reached root cause yet.

#### If Fishbone:

Guide the user through each category:

| Category | Prompt |
|---|---|
| **Equipment** | "Was any equipment involved? Refrigerators, shippers, monitoring devices, vehicles? Did anything malfunction or perform outside specification?" |
| **Process** | "What procedures govern this activity? Were they followed? Were they adequate? Are there gaps?" |
| **People** | "Who was involved? Were they trained? Was the task clear? Was workload a factor? Were there handoff points between people or shifts?" |
| **Materials** | "What packaging materials were used? Gel packs, dry ice, insulation? Were they within specification? Were they conditioned correctly?" |
| **Environment** | "What were the ambient conditions? Season, weather, facility temperature? Was there dock exposure? Tarmac time?" |
| **Measurement** | "How was temperature monitored? Where was the sensor placed? Was the device calibrated? Were alarm thresholds set correctly?" |

After mapping all contributing factors, ask: "Which of these factors, if they had been different, would have prevented the event?" Focus the root cause on the most impactful and addressable factors.

#### If Fault Tree:

1. Define the top event (the deviation)
2. Identify immediate causes — connect with AND/OR logic gates
3. Break each cause into contributing factors
4. Continue decomposition until reaching basic events
5. Identify the critical path — which branch of failures actually led to the event?

#### Document search during analysis (if ~~Office Suite~~ or ~~Document Management~~ connected)

As the analysis progresses and a direction emerges, search for supporting evidence:

- **Relevant SOPs**: If the analysis is pointing toward a procedure gap, find the actual SOP. The user saying "the procedure doesn't cover this" is stronger when you can show the procedure and confirm the gap exists. It also catches the opposite case — sometimes the procedure does cover it and the issue is compliance, not documentation. Those are different root causes with different CAPAs.
- **Equipment records**: If the analysis is pointing toward equipment, search for maintenance logs, calibration records, or qualification documents for the specific equipment involved.
- **Previous root cause analyses**: If a similar root cause was identified before, surface the previous analysis. "This is the third time 'gel pack conditioning' has come up as a root cause — the previous CAPAs may not have been effective" is exactly the kind of pattern recognition a senior does from memory.

Present findings as they become relevant to the conversation — don't dump everything at once. The goal is to support the user's thinking in real time, not front-load information.

### Step 4: Validate the Root Cause

Before finalizing, test the root cause:

- **Prevention test**: If this root cause had been addressed before the event, would the deviation have been prevented?
- **Recurrence test**: If we don't address this root cause, would a similar deviation likely recur?
- **Scope test**: Could this root cause be causing problems in other areas we haven't identified?
- **Specificity test**: Is the root cause specific enough to design an actionable CAPA? ("Inadequate procedures" is too vague. "Shipping procedure does not specify carrier service level for cold chain products" is actionable.)

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

The scope test benefits most from document access. Search for other processes, products, or locations where the identified root cause could be creating the same vulnerability. If the root cause is "shipping procedure doesn't specify carrier service level," search for other shipping or logistics procedures with the same gap. Surface what you find so the user can assess scope realistically rather than guessing.

### Step 5: Document and Recommend

Output the root cause analysis as a working document. This captures the analysis the user walked through — it should reflect their reasoning, not a generated summary.

```
## Root Cause Analysis

**Event**: [deviation description]
**Methodology**: [5-Why / Fishbone / Fault Tree]
**Date of Analysis**: [date]

### Analysis

[Full analysis documentation — 5-Why chain, Fishbone diagram description, or Fault Tree]

### Root Cause

[Specific, actionable root cause statement]

### Contributing Factors

[Any additional factors that contributed but are not the primary root cause]

### Validation

- Prevention test: [Would fixing this have prevented the event? Yes/No + rationale]
- Recurrence test: [Will similar events recur if not addressed? Yes/No + rationale]
- Scope test: [Could this affect other products/processes? Assessment]

### Supporting Documents Referenced

[Documents found and used during the analysis, with source locations]
- [document name] — [where found] — [how it informed the analysis]

### Recommended CAPA Focus

**Corrective**: [What should be done to address the root cause for this specific event]
**Preventive**: [What should be done to prevent similar events across the broader operation]

### Next Steps

[Recommend running /generate-capa if CAPA is warranted]
```

## Notes

- All document searches are assistive — surface what you find during the conversation, let the user confirm relevance. Never silently incorporate a document into the analysis.
- Present documents as they become relevant to the user's line of thinking, not all at once at the start. This command is a conversation, not a report.
- When no connected systems are available, the workflow functions identically to the non-connected version.
