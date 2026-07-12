---
description: Rapidly triage a temperature excursion event — classify as no impact (GREEN), investigation required (YELLOW), or critical/immediate action (RED)
argument-hint: "<temperature data, monitoring report, or event description>"
---

# /triage-excursion — Excursion Pre-Screening

Rapidly triage an incoming temperature excursion event. Classify the event for routing: document and close, investigate, or escalate immediately.

Speed matters here — a 5-minute triage that correctly routes is more valuable than a 2-hour analysis that delays response. Document searches in this command are quick lookups to inform the screen, not deep research.

## Invocation

```
/triage-excursion
```

## Workflow

### Step 1: Accept the Data

Accept excursion information in any format:
- **File upload**: Data logger export (CSV, PDF, proprietary format), monitoring system report
- **Pasted data**: Temperature readings, alarm notifications, event descriptions
- **Screenshot**: Dashboard alert, indicator photo, monitoring device display

If no data is provided, prompt the user to supply it.

### Step 2: Gather Minimum Triage Information

You need four things to triage. Ask for anything missing:

1. **Product**: What product was exposed? (name, type, storage requirement)
2. **Temperature**: What temperatures were recorded? (specifically ask for BOTH high AND low — freeze events are frequently missed)
3. **Duration**: How long was the product outside specification?
4. **Current status**: Where is the product now? (in transit, received, in storage, already distributed)

If the user provides partial information, proceed with what's available and note assumptions. Flag any critical unknowns.

#### Document search (if **Office Suite** or **Document Management** connected)

Once the product is identified, do a quick lookup — not a deep search:

- **Product specifications**: Search for storage requirements and freeze sensitivity for the named product. A junior may not know off the top of their head whether a biologic is freeze-sensitive — this is the kind of thing a senior just knows.
- **Previous excursions**: Quick search for recent excursion events involving the same product or shipment. This directly informs the "cumulative exposure" screening check in Step 4 — if there was an excursion on this same lot last week, the triage classification escalates.

Keep these searches fast. If they don't return results quickly, move on — the user can provide the information.

### Step 3: Load QA Playbook

Check for a configured playbook in local settings (e.g., `coldchain.local.md`).

The playbook should define:
- Product temperature specifications and acceptable temporary ranges
- Cumulative excursion time limits
- Freeze sensitivity flags for specific products
- Classification thresholds

**If no playbook is configured:**
- Proceed with conservative pharmaceutical industry defaults
- Note clearly that defaults are being used
- Be conservative — without product-specific data, err toward higher classification

### Step 4: Quick Screen

Evaluate the excursion against screening criteria:

| Check | Evaluation |
|-------|-----------|
| **Freeze event** | Did temperature drop below 0°C for a 2-8°C product? (Check the LOW readings, not just the HIGH) |
| **Exceeds stability limits** | Did temperature exceed the product's validated stability conditions? |
| **Within temporary range** | Is the excursion within the playbook's acceptable temporary range? |
| **Duration** | Is the duration within acceptable limits for the temperature reached? |
| **Data completeness** | Is continuous monitoring data available for the full event? |
| **Cumulative exposure** | Has this product/shipment had previous excursion events? (If previous events were found in Step 2, factor them in here) |
| **Distribution status** | Has the product been distributed to patients or healthcare facilities? |
| **Product type** | Is this a biologic, small molecule, or combination product? (affects sensitivity assessment) |

### Step 5: Classify

#### GREEN — No Impact / Document and Close
- All screening criteria passed
- Excursion within acceptable temporary range and duration
- No freeze event, no data gaps, no prior excursions
- **Route**: Document in quality system; screening outcome is no excursion-driven hold indicated, with disposition remaining with authorized personnel per site procedures; include in trending

#### YELLOW — Investigation Required
- One or more criteria flagged but exposure may be acceptable with assessment
- Stability data review needed before disposition
- **Route**: Quarantine product, assign to QA analyst, initiate investigation within 24-48 hours

#### RED — Critical / Immediate Action
- Exposure exceeds validated limits, freeze event for sensitive product, significant data loss, or product already distributed
- **Route**: Immediate quarantine, notify QA Manager, do NOT release until full investigation complete

### Step 6: Generate Triage Report

```
## Excursion Triage Report

**Classification**: [GREEN / YELLOW / RED]
**Product**: [product name, lot/batch if known]
**Storage Requirement**: [required temperature range]
**Excursion Observed**: [temperature reached, duration]
**Current Product Status**: [in transit / received / in storage / distributed]
**Review Basis**: [Playbook / Default Standards]

## Screening Results

| Check | Result | Notes |
|-------|--------|-------|
| Freeze Event | [PASS/FLAG/FAIL] | [details] |
| Stability Limits | [PASS/FLAG/FAIL] | [details] |
| Temporary Range | [PASS/FLAG/FAIL] | [details] |
| Duration | [PASS/FLAG/FAIL] | [details] |
| Data Completeness | [PASS/FLAG/FAIL] | [details] |
| Cumulative Exposure | [PASS/FLAG/FAIL] | [details — note any prior events found in connected systems] |
| Distribution Status | [PASS/FLAG/FAIL] | [details] |

## Issues Found

### [Issue — YELLOW/RED]
**What**: [description]
**Risk**: [what could go wrong]
**Recommended Action**: [specific next step]

## Recommendation

[Specific next step: document and close, initiate investigation, or escalate immediately]
[If YELLOW or RED: suggest running /investigate-deviation for full investigation]

## Next Steps

1. [Action item 1 — Owner — Timeline]
2. [Action item 2 — Owner — Timeline]
```

## Notes

- Always check for freeze events even when the reported excursion is a warm event — the full data profile may show cold exposure at a different point
- If the product is already distributed and the classification is YELLOW or RED, immediately flag the potential need for market action assessment
- If data is insufficient to classify with confidence, classify at the higher severity level
- This is a screening tool — always recommend full investigation for any event the user is uncertain about
- Document searches in this command are quick lookups only. If a search is slow or returns too many results, skip it and ask the user — don't let document access slow down triage
