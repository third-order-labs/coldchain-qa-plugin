---
description: Generate QA briefings — daily operations summary, deviation trending analysis, or audit preparation
argument-hint: "daily | deviation-trend | audit-prep"
---

# /brief — QA Briefing

Generate contextual briefings for cold chain QA operations.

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

Look for this information in connected systems (quality management system, email, Slack, calendar). If no systems are connected, ask the user to provide the current open items or point to relevant files.

**Output format:**
```
## Daily QA Brief — [date]

### Requires Immediate Attention
[RED items — overdue, critical, or escalated]

### Open Investigations
| Deviation ID | Product | Classification | Days Open | Status | Due Date |
|---|---|---|---|---|---|

### CAPA Status
| CAPA ID | Related Deviation | Status | Due Date | Owner |
|---|---|---|---|---|

### Today's Priorities
1. [Most urgent item]
2. [Next priority]
3. [Next priority]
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
