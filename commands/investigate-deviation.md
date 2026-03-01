---
description: Guide a structured investigation of a cold chain temperature deviation — data collection, classification, root cause analysis, and draft documentation
argument-hint: "<temperature data, deviation description, or monitoring report>"
---

# /investigate-deviation — Deviation Investigation

Guide the user through a structured investigation of a temperature deviation event. Walks through data collection, deviation classification, product impact assessment, root cause analysis, and produces a draft investigation report for review.

This is a collaborative investigation tool, not an automated report generator. The output is a working draft — it must be reviewed, refined, and approved by qualified QA personnel before it becomes an official record.

## Invocation

```
/investigate-deviation
```

## Workflow

### Step 1: Accept the Deviation Information

Accept deviation data in any format:
- **File upload**: Data logger export, monitoring report, alarm notification
- **URL**: Link to monitoring system dashboard or report
- **Pasted data**: Temperature readings, event timeline, alarm details
- **Verbal description**: User describes what happened

If no data is provided, prompt the user to describe the event.

### Step 2: Gather Investigation Context

Ask the user for context:

1. **Product(s) affected**: Name, formulation, lot/batch number, quantity
2. **Storage/transport requirement**: What temperature range should the product be in?
3. **Timeline**: When did the excursion start and end? When was it discovered?
4. **Location**: Where did this occur? (warehouse, in transit, receiving dock, pharmacy, etc.)
5. **Monitoring data**: Is continuous temperature-time data available?
6. **Prior events**: Has this product/location/carrier had previous deviations?
7. **Distribution status**: Has any affected product been distributed?

Proceed with available information. Note any gaps — they're relevant to the investigation.

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Once the product and location/carrier are identified, search connected systems for supporting context:

- **Product specifications**: Search for product storage requirements, handling procedures, or product-specific SOPs matching the product name
- **Previous deviations**: Search for prior deviation reports or investigation records involving the same product, carrier, shipping lane, or facility
- **Shipment records**: Search for shipping documentation, chain of custody records, or logistics paperwork for the affected shipment

Present any documents found to the user: "I found these — are any of them relevant to this investigation?" The user confirms relevance before the document informs any analysis.

If no connected systems are available, proceed as normal — ask the user for context and note any information they can't provide.

### Step 3: Load QA Playbook and Supporting SOPs

Check for the organization's QA playbook in local settings (e.g., `coldchain.local.md`).

If no playbook is configured:
- Inform the user
- Offer to proceed with general pharmaceutical standards
- Clearly note that the investigation is based on general standards, not organizational specifications
- Recommend the user configure a playbook for future investigations

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Search connected systems for organizational procedures that should inform this investigation:

- **Deviation SOP**: Search for the organization's deviation handling or investigation procedure
- **Product-specific procedures**: Search for handling, storage, or distribution procedures specific to the affected product
- **Investigation templates**: Search for the organization's investigation report template (if they have a required format, it should override the default template in Step 9)

Surface anything found: "I found your organization's deviation SOP — should I use this to guide the investigation?" This gives the user the procedures a senior would pull from memory, without assuming the documents are current or correct.

### Step 4: Data Assessment

Before classifying, assess the quality of available data:

| Data Element | Available? | Quality | Source |
|---|---|---|---|
| Continuous temperature-time profile | [Yes/No/Partial] | [Complete/Gaps noted] | [user-provided / found in connected system] |
| Monitoring device calibration status | [Yes/No/Unknown] | | |
| Chain of custody documentation | [Yes/No/Partial] | | |
| Shipment/storage records | [Yes/No/Partial] | | |
| Product stability data reference | [Yes/No/Unknown] | | |

Flag any data gaps. Data gaps may escalate the investigation classification.

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

For any row marked "No" or "Unknown," actively search connected systems before accepting the gap:

- **Stability data**: Search for stability summaries, certificates of analysis, shelf-life studies, or ICH stability reports for the affected product. This is the most critical document for disposition — a senior would never leave this row blank without exhausting every source.
- **Calibration records**: If the user provides a device ID or logger serial number, search for calibration certificates or qualification records
- **Shipment records**: Search for bills of lading, packing lists, or carrier documentation for the affected shipment

Update the table with anything found. If a search turns up nothing, note it — "Searched [system] for stability data for [product], no results found" is itself useful investigation documentation. It shows the work was done.

### Step 5: Deviation Classification

Classify the deviation against the playbook (or general standards):

**Critical**: Product likely compromised. Immediate quarantine and escalation required.
**Major**: Product may be affected. Investigation and stability data review required before disposition.
**Minor**: Product quality not affected. Documentation required.

For each classification, provide:
- **Rationale**: Why this classification was assigned
- **Key factors**: What drove the classification decision
- **Confidence**: How confident is the classification given available data?

### Step 6: Product Impact Assessment

Assess the impact on product quality:

1. **Temperature exposure characterization**: What temperatures, for how long, single or cumulative?
2. **Comparison to stability data**: Does available stability data cover the exposure conditions? If stability data was found in Step 4, actively compare the excursion conditions against it — state whether the exposure falls within or outside the studied conditions.
3. **Freeze assessment**: For 2-8°C products, explicitly assess freeze risk (was temperature below 0°C at ANY point?)
4. **MKT assessment**: For CRT products, is an MKT calculation appropriate?
5. **Visual inspection**: Are there visible changes (if product is available for inspection)?
6. **Patient safety consideration**: Could this exposure affect patient safety if product were used?

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Search for previous impact assessments on the same product under similar excursion conditions. If someone has already evaluated this product at this temperature range, that precedent is directly relevant — surface it. The user decides whether the prior assessment applies to this event.

### Step 7: Root Cause Analysis

Guide the user through structured root cause analysis:

**Start with 5-Why for most deviations:**
1. State the problem specifically
2. Ask "Why?" iteratively until reaching a systemic cause
3. Validate each step with the user — they know their operation

**Escalate to Fishbone if:**
- 5-Why reaches a dead end
- Multiple contributing factors are apparent
- The deviation has recurred despite previous corrections

**Common cold chain root cause categories:**
- Equipment failure or inadequacy
- Procedure gap or non-compliance
- Training deficiency
- Packaging or material inadequacy
- Environmental exposure (seasonal, facility)
- Carrier or logistics failure
- Monitoring system gap

**Watch for:**
- "Human error" as a root cause — push deeper. Why did the human err?
- Addressing the symptom instead of the cause
- Root causes that are too vague to act on ("communication breakdown")

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

As the root cause direction emerges, search for supporting evidence:

- **Previous investigations**: Search for past deviation reports with similar root cause categories. If the same carrier has shown up in three investigations this quarter, that's a pattern the user needs to see — even if they didn't know to ask.
- **Relevant SOPs**: If the root cause involves a procedure gap, search for the actual SOP governing that process. Comparing what happened against the documented procedure is how you distinguish "procedure not followed" from "procedure is inadequate" — two very different root causes with very different CAPAs.

### Step 8: CAPA Determination

Based on the root cause, determine if CAPA is required:

**CAPA Required:**
- Critical deviation
- Root cause is systemic (could affect other products, shipments, or processes)
- Recurring deviation (same type, same root cause)
- Regulatory or patient safety implications

**CAPA Recommended:**
- Major deviation with an identifiable process improvement opportunity
- Root cause reveals a vulnerability even if impact was limited this time

**CAPA Not Required:**
- Minor deviation with isolated, non-systemic cause
- One-time event with no process improvement opportunity
- Document rationale for not initiating CAPA

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Before recommending a new CAPA, search for existing open CAPAs with related root causes. If there's already a CAPA open addressing the same systemic issue, this deviation may belong under it rather than spawning a duplicate. Surface any matches: "There's an open CAPA for [related issue] — should this deviation be linked to it?"

If CAPA is required, suggest the user run `/generate-capa` to build a draft CAPA document.

### Step 9: Generate Draft Investigation Report

Generate a working draft of the investigation report. This is a starting point for the user to review, refine, and complete — not a finished document.

If an organization-specific investigation template was found in Step 3, use that format instead of the default below.

```
## DRAFT — Deviation Investigation Report
## Review all sections before finalizing. This draft was generated with AI assistance and must be verified by qualified QA personnel.

**Deviation ID**: [ID or "to be assigned"]
**Date of Event**: [date]
**Date Discovered**: [date]
**Date of Investigation**: [date]
**Investigator**: [name]
**Classification**: [Critical / Major / Minor]

### 1. Event Description
[Factual description of what happened, including timeline]

### 2. Product(s) Affected
| Product | Lot/Batch | Quantity | Storage Req | Current Status |
|---------|-----------|----------|-------------|----------------|
| [name] | [lot] | [qty] | [temp range] | [quarantined/released/distributed] |

### 3. Temperature Data Summary
[Summary of temperature exposure — peak high, peak low, duration outside specification]
[Note any data gaps and their significance]

### 4. Product Impact Assessment
**Stability data review**: [summary of relevant stability data and whether it covers the exposure]
**Freeze assessment**: [for 2-8°C products — was freeze event possible?]
**Patient safety assessment**: [is there a patient safety concern?]
**Impact conclusion**: [product quality impact determination]

### 5. Root Cause Analysis
**Methodology**: [5-Why / Fishbone / Fault Tree]
[Full root cause analysis]
**Root cause**: [specific systemic cause]

### 6. Disposition Recommendation
[Release / Release with restrictions / Reject / Quarantine pending further assessment]
**Rationale**: [supporting justification with stability data references]

### 7. CAPA Determination
[CAPA required / CAPA recommended / CAPA not required]
**Rationale**: [why]
[If CAPA required: CAPA ID reference]

### 8. Preventive Measures
[Immediate actions taken to prevent recurrence pending CAPA completion]

### 9. Supporting Documents Referenced
[List documents that were found and used during this investigation, with source locations]
- [document name] — [where it was found] — [how it was used in the investigation]

### 10. Attachments
[List of supporting documentation: temperature data, stability data references, photos, etc.]
```

After generating the draft, ask the user to review it specifically:
- Are there any factual errors in the event description or timeline?
- Does the classification feel right given what you know about this product?
- Is the root cause specific enough to act on?
- Is anything missing that your QA team would expect to see?

## Notes

- Encourage the user to be specific and factual throughout the investigation
- If the investigation reveals the deviation is more severe than initially classified, update the classification
- If the root cause suggests other products or shipments may be affected, flag the need to expand the investigation scope
- Always remind the user that disposition decisions require authorized QA personnel with access to complete stability data
- All document searches are assistive — surface what you find, let the user confirm relevance. Never silently incorporate a document into the analysis without showing the user what was found and where it came from
- When no connected systems are available, the workflow functions identically to the non-connected version. Note the absence naturally ("I don't have access to your document systems — do you have the stability data for this product?") rather than listing every search that wasn't performed
