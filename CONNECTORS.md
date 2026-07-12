# Connectors

The Cold Chain QA plugin connects to external tools via MCP (Model Context Protocol) servers. These connections give the plugin access to organizational documents, communication channels, and operational data — turning it from a guided framework into a document-aware investigation assistant.

Every command works without connectors. When connected systems are available, commands automatically search for relevant documents (SOPs, stability data, previous investigations, CAPA records) and surface them for the user to confirm before incorporating into the analysis. Nothing is silently pulled or assumed.

## Supported Connector Categories

| Category | Examples | What the plugin searches for |
|----------|---------|------------------------------|
| **Document Management** | SharePoint, Box, Google Drive | SOPs, stability data summaries, product specifications, previous deviation reports, investigation templates, CAPA records, calibration certificates, carrier qualification documents, audit reports, regulatory commitment letters |
| **Office Suite** | Microsoft 365, Google Workspace | Email (deviation notifications, excursion alerts, escalation threads), calendar (audit dates, CAPA deadlines, review meetings), OneDrive/Google Drive documents |
| **Chat** | Slack, Microsoft Teams | Excursion alerts, QA team communications, escalation messages, recent deviation notifications |
| **Project Tracking** | Jira, Asana | Open QA tasks, CAPA action items, overdue items, investigation assignments |

## How Each Command Uses Connectors

| Command | Without connectors | With connectors |
|---------|-------------------|-----------------|
| `/triage-excursion` | Asks user for product specs and history | Quick lookup of product storage requirements and previous excursions on the same lot. Searches are fast — won't slow down triage. |
| `/investigate-deviation` | Asks user for context, stability data, prior events | Searches for product specs, previous deviations on the same lane/carrier, stability data summaries, relevant SOPs, previous impact assessments, and existing CAPAs. Presents findings at each step for user confirmation. |
| `/root-cause` | User provides all context | Pulls investigation reports, searches for previous events with similar patterns (informs methodology selection), finds relevant SOPs during analysis (confirms procedure gaps vs. compliance gaps), surfaces prior root cause analyses with the same category. |
| `/generate-capa` | User re-states investigation findings | Pulls the investigation report, searches for open and closed CAPAs with similar root causes (avoids duplicates, catches recurrence), finds the SOPs that corrective actions will modify, surfaces previous effectiveness criteria as reference. |
| `/brief daily` | User provides current open items | Searches across all connector categories for open deviations, pending CAPAs, recent alerts, approaching deadlines. Organized by urgency, not source system. Notes information gaps. |
| `/brief deviation-trend` | User provides deviation data | Searches for investigation reports and CAPA records in the timeframe. Notes dataset completeness. Searches for previous trend reports as baseline. |
| `/brief audit-prep` | User provides audit context | Searches for previous audit reports, open/closed CAPAs, investigation records with documentation gaps, regulatory commitment letters. Organized by risk level. |

## Future Connector Opportunities

As MCP servers become available for these systems, the plugin would benefit from connections to:

| Category | Examples | What it would enable |
|----------|---------|----------------------|
| **Temperature Monitoring** | Sensitech, Emerson, ELPRO, Controlant | Direct access to temperature data during triage and investigation instead of requiring file uploads. Real-time alarm feeds for daily briefs. |
| **Quality Management Systems** | Veeva Vault QMS, MasterControl, TrackWise | Structured deviation and CAPA records (currently searched as documents). Formal workflow integration for investigation routing. |
| **LIMS** | LabWare, STARLIMS | Direct stability data lookup by product (currently searched as document files). Testing results and product specifications. |
| **ERP** | SAP, Oracle | Batch records, inventory status, distribution records. Would make the "has this product been distributed?" check in triage automatic. |
| **Carrier/Logistics** | FedEx, UPS, World Courier | Shipment tracking, transit conditions, delivery confirmation. Would feed directly into investigation context gathering. |

## Configuration

Connectors are opt-in. The plugin ships with a `.mcp.json.example` template but no active `.mcp.json`, so a fresh install does not inherit any live servers. To enable connectors, copy the example to `.mcp.json` and edit it for your specific tool stack. Example:

```json
{
  "mcpServers": {
    "slack": {
      "type": "http",
      "url": "https://mcp.slack.com/mcp"
    },
    "ms365": {
      "type": "http",
      "url": "https://microsoft365.mcp.claude.com/mcp"
    }
  }
}
```

The plugin gracefully degrades when tools are unavailable — commands note the gap and ask the user for the information directly rather than listing every search that wasn't performed.

## Note on Data Sensitivity

Temperature monitoring data, stability data, and deviation records may contain proprietary or regulated information. Ensure your MCP configurations comply with your organization's data governance policies and applicable regulations (21 CFR Part 11, EU Annex 11, etc.).

All document searches surface results to the user for confirmation before they inform any analysis. The plugin does not make disposition, classification, or regulatory decisions based on documents it found without the user reviewing them first.
