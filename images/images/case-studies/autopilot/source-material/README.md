# Autopilot source material

Raw reference screenshots for the Autopilot case study — not published assets, just source to draw from when writing/building the case study.

All screenshots are now dark-mode (the light-mode batch was replaced). Names and object UUIDs visible in the raw captures have been blurred before committing.

## dark-mode/
1. **01-automation-events-manufacturing.png** — Automation events log for the Manufacturing Workbench. UUIDs in the "Triggered by objects" column are blurred.
2. **02-process-graph-manufacturing.png** — Process graph for the Manufacturing Workbench work-order flow (new work orders → BOM match → reserve parts → RFQs → quotes).
3. **03-agentic-coverage-manufacturing.png** — Manufacturing process graph color-coded by agentic vs. human-operated resources/actions.
4. **04-process-graph-product-campaign.png** — Process graph for the Product Campaign Autopilot (email drafting, reviewer loop, approve/reject, archiving).
5. **05-automation-events-patient-discharge.png** — Automation events log for the Patient Discharge Autopilot Workbench.
6. **06-trace-ai-agent-patient-discharge.png** — Telemetry navigation agent trace view, showing a span breakdown and AI-generated execution summary.
7. **07-object-timeline-patient-discharge.png** — Object timeline for a Patient Discharge encounter (chest pain case), showing automation and human editor activity on the same time axis. Editor name blurred.
8. **08-kanban-manufacturing.png** — Kanban board for the Manufacturing Workbench (Unmapped objects → New work orders → Work Orders with BOM → Open RFQs). A test work order name and three request-for-quote object UUIDs are blurred.
