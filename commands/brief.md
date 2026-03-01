---
description: Generate QA briefings — daily operations summary, deviation trending analysis, or audit preparation
argument-hint: "daily | deviation-trend | audit-prep"
---

# /brief — QA Briefing

Generate contextual briefings for cold chain QA operations. This command is most useful with connected systems — without them, the user has to supply the data manually, which limits the value.

Briefings are informational summaries, not regulatory documents. They help the user see what needs attention and prepare for what's coming.

## Invocation

```
/brief daily              # Morning operations brief
/brief deviation-trend    # Deviation trending analysis
/brief audit-prep         # Audit preparation brief
```

## Workflow

### Daily Brief

Generate a morning operations summary covering:

1. **Open Deviations**: List all open deviation investigations with status, classification, and days open
2. **Pending CAPAs**: CAPAs approaching or past due dates
3. **Upcoming Deadlines**: Investigation due dates, effectiveness check dates, audit dates
4. **Recent Events**: Any excursion events from the last 24 hours requiring triage
5. **Action Items**: Priority tasks for today based on due dates and severity

#### Document search (if ~~Office Suite~~, ~~Document Management~~, ~~Chat~~, or ~~Project Tracking~~ connected)

This mode is where connectors make the biggest difference. Search across connected systems to build the picture:

- **~~Document Management~~**: Search for open deviation reports, CAPA records with approaching due dates, investigation documents marked as in-progress
- **~~Office Suite~~**: Check email for deviation notifications, excursion alerts, or QA-related messages from the last 24 hours. Check calendar for audit dates, CAPA review meetings, or regulatory deadlines.
- **~~Chat~~**: Search for recent excursion alerts, escalation messages, or QA team communications
- **~~Project Tracking~~**: Search for open QA tasks, overdue items, or approaching deadlines

Present what you find organized by urgency, not by source system. The user doesn't care which system the information came from — they care what needs attention.

If no systems are connected, ask the user to provide their current open items or point to relevant files. Be direct about the limitation: "This briefing is most useful when I can pull from your document and communication systems. Without that, I need you to tell me what's open."

**Output format:**
```
## Daily QA Brief — [date]

### Requires Immediate Attention
[RED items — overdue, critical, or escalated]

### Open Investigations
| Deviation ID | Product | Classification | Days Open | Status | Due Date | Source |
|---|---|---|---|---|---|---|

### CAPA Status
| CAPA ID | Related Deviation | Status | Due Date | Owner | Source |
|---|---|---|---|---|---|

### Today's Priorities
1. [Most urgent item]
2. [Next priority]
3. [Next priority]

### Information Gaps
[Note any areas where data couldn't be found — "No access to QMS, CAPA status may be incomplete"]
```

### Deviation Trend Brief

Analyze deviation patterns over a defined period:

1. Ask the user for the timeframe (default: last 90 days) and data source
2. Analyze patterns by:
   - **Root cause category**: Equipment, procedure, people, materials, environment, measurement
   - **Product/product line**: Which products are generating the most deviations?
   - **Location/carrier/lane**: Is one route, carrier, or facility driving events?
   - **Season**: Are there seasonal patterns?
   - **Classification**: What's the distribution of critical/major/minor?
   - **Recurrence**: Are the same root causes appearing repeatedly?
3. Identify the top 3 systemic issues that, if addressed, would have the largest impact on deviation reduction
4. Recommend targeted actions

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Search for deviation investigation reports and CAPA records within the specified timeframe. The more records found, the stronger the trending analysis. For each record, extract:

- Product affected
- Root cause category
- Classification (critical/major/minor)
- Carrier, lane, or facility involved
- Whether a CAPA was opened and its current status

If the search returns a limited dataset, note it — "I found 12 deviation reports in SharePoint for the last 90 days. If your organization tracks deviations elsewhere (QMS, spreadsheet), the trends below may be incomplete."

Also search for previous trend reports or management review presentations — they provide a baseline to compare against. Is the situation improving or getting worse?

### Audit Preparation Brief

Prepare for an upcoming regulatory or client audit:

1. Ask the user: What type of audit? (FDA, client, EU GDP, internal) When is it?
2. Generate:
   - **Deviation summary**: Number and classification of deviations in the audit period, trending data
   - **CAPA status**: Open, overdue, and recently closed CAPAs with effectiveness results
   - **Common findings risk areas**: Based on the audit type, flag areas that are commonly cited (e.g., FDA 483 observations related to cold chain)
   - **Documentation gaps**: Identify any incomplete investigations, missing effectiveness checks, or overdue items
   - **Strengths to highlight**: Well-investigated deviations, effective CAPAs, trend improvements
3. Recommend specific preparation actions with priority and timeline

#### Document search (if ~~Office Suite~~ or ~~Document Management~~ connected)

Audit prep is where document access is most valuable. Search for:

- **Previous audit reports**: Search for prior inspection reports, 483 responses, audit findings, or corrective action commitments from the same audit type. If the FDA cited you for inadequate root cause analysis last time, that area needs extra attention this time. A junior prepping for their first FDA inspection wouldn't know to look for this — a senior would pull it immediately.
- **Open and recently closed CAPAs**: Search for all CAPAs in the audit period. Overdue CAPAs are audit liabilities. Recently closed CAPAs with strong effectiveness evidence are audit strengths. Surface both.
- **Deviation investigation reports**: Search for completed investigations in the audit period. Flag any with incomplete documentation, missing root cause analyses, or dispositions without stability data references — these are the records an auditor will pull.
- **Regulatory commitments**: Search for any commitment letters, response documents, or action plans from previous inspections. Unfulfilled commitments from prior audits are among the highest-risk findings.

Present findings organized by risk level. The user needs to know what's most likely to get flagged, not a comprehensive list of everything that exists.

## Notes

- All document searches surface information for the user to review — the briefing reflects what was found, not conclusions drawn from it.
- When no connected systems are available, be honest about what the briefing can and can't cover. A daily brief built from the user's memory is better than nothing, but note the gaps.
- The "Source" column in output tables helps the user verify information and know where to go for the full record.
