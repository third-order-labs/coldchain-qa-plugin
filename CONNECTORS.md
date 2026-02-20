# Connectors

The Cold Chain QA plugin can connect to external tools via MCP (Model Context Protocol) servers. These connections enhance the plugin's capabilities by providing access to real-time data, documentation, and communication channels.

## Supported Connector Categories

| Category | Examples | Purpose |
|----------|---------|---------|
| **Chat** | Slack, Microsoft Teams | QA team communication, deviation notifications, escalation alerts |
| **Document Management** | SharePoint, Box, Google Drive | SOPs, stability data reports, investigation templates, playbooks |
| **Office Suite** | Microsoft 365, Google Workspace | Email (deviation notifications), calendar (audit dates, CAPA deadlines) |
| **Project Tracking** | Jira, Asana | Deviation tracking, CAPA task management, audit action items |

## Future Connector Opportunities

As MCP servers become available for these systems, the plugin would benefit from connections to:

| Category | Examples | Purpose |
|----------|---------|---------|
| **Temperature Monitoring** | Sensitech, Emerson, ELPRO, Controlant | Real-time temperature data, alarm feeds, shipment tracking |
| **Quality Management Systems** | Veeva Vault QMS, MasterControl, TrackWise | Deviation records, CAPA management, audit management |
| **LIMS** | LabWare, STARLIMS | Stability data, testing results, product specifications |
| **ERP** | SAP, Oracle | Batch records, inventory, distribution records |
| **Carrier/Logistics** | FedEx, UPS, World Courier | Shipment tracking, transit status, delivery confirmation |

## Configuration

Edit `.mcp.json` to configure connections for your specific tool stack. The plugin gracefully degrades when tools are unavailable — it will note gaps and suggest manual checks or data input.

## Note on Data Sensitivity

Temperature monitoring data, stability data, and deviation records may contain proprietary or regulated information. Ensure your MCP configurations comply with your organization's data governance policies and applicable regulations (21 CFR Part 11, EU Annex 11, etc.).
