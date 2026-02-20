---
description: Conduct a structured investigation of a cold chain temperature deviation — data collection, classification, root cause analysis, and documentation
argument-hint: "<temperature data, deviation description, or monitoring report>"
---

# /investigate-deviation — Deviation Investigation

Conduct a full structured investigation of a temperature deviation event. Guides through data collection, deviation classification, product impact assessment, root cause analysis, and investigation documentation.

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

### Step 3: Load QA Playbook

Check for the organization's QA playbook in local settings (e.g., `coldchain.local.md`).

If no playbook is configured:
- Inform the user
- Offer to proceed with general pharmaceutical standards
- Clearly note that the investigation is based on general standards, not organizational specifications
- Recommend the user configure a playbook for future investigations

### Step 4: Data Assessment

Before classifying, assess the quality of available data:

| Data Element | Available? | Quality |
|---|---|---|
| Continuous temperature-time profile | [Yes/No/Partial] | [Complete/Gaps noted] |
| Monitoring device calibration status | [Yes/No/Unknown] | |
| Chain of custody documentation | [Yes/No/Partial] | |
| Shipment/storage records | [Yes/No/Partial] | |
| Product stability data reference | [Yes/No/Unknown] | |

Flag any data gaps. Data gaps may escalate the investigation classification.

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
2. **Comparison to stability data**: Does available stability data cover the exposure conditions?
3. **Freeze assessment**: For 2-8°C products, explicitly assess freeze risk (was temperature below 0°C at ANY point?)
4. **MKT assessment**: For CRT products, is an MKT calculation appropriate?
5. **Visual inspection**: Are there visible changes (if product is available for inspection)?
6. **Patient safety consideration**: Could this exposure affect patient safety if product were used?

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

If CAPA is required, suggest the user run `/generate-capa` to create the CAPA documentation.

### Step 9: Generate Investigation Report

```
## Deviation Investigation Report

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

### 9. Attachments
[List of supporting documentation: temperature data, stability data references, photos, etc.]
```

## Notes

- Encourage the user to be specific and factual throughout the investigation
- If the investigation reveals the deviation is more severe than initially classified, update the classification
- If the root cause suggests other products or shipments may be affected, flag the need to expand the investigation scope
- Always remind the user that disposition decisions require authorized QA personnel with access to complete stability data
