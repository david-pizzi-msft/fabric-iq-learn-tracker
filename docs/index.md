---
title: What's new
---

# Fabric IQ: What's new

Changes to the [Microsoft Fabric IQ documentation](https://learn.microsoft.com/en-us/fabric/iq/), detected from each page's *Last updated on* date. Use the search box to look through the documentation history. Earlier reports are in the [Archive](reports/index.md).

_Last checked: 2026-12-05. A new report appears only when something changed._

## Report: 2026-12-05


**2 updated · 0 new · 0 removed** (of 338 pages)

## Updated pages

### Ontology – [Consume ontology (preview) as an MCP server](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-mcp-server)
_Last updated 2026-11-17 → 2026-12-04_

- **Updated** [Introduction](https://learn.microsoft.com/en-us/fabric/iq/ontology/how-to-use-ontology-mcp-server) (+1/−0 lines): The Ontology MCP endpoint URL is subject to change in future releases.

### Planning – [Billing and usage for planning in Fabric](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan)
_Last updated 2026-09-11 → 2026-12-04_

- **Updated** [Introduction](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan) (+1/−7 lines): Planning in Fabric uses a rolling session-based pricing model where you pay for active 30-day user sessions rather than fixed per-user licenses.
- **New section** [User sessions in planning](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#user-sessions-in-planning): Planning in Fabric defines three types of sessions with different capabilities and capacity consumption.
- **New section** [Billing meters and rates](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#billing-meters-and-rates): Capacity consumption depends on the user's assigned session type over a 30-day period.
- **New section** [Billing impact when pausing or resuming a capacity](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#billing-impact-when-pausing-or-resuming-a-capacity): Pausing or deleting a capacity settles its remaining active-session consumption.
- **New section** [Billing for automation jobs and connected planning](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#billing-for-automation-jobs-and-connected-planning): PowerTable automations streamline workflows by automatically creating, updating, or deleting records in response to user actions, form submissions, and business events.
- **New section** [Capacity action session and billing impact](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#capacity-action-session-and-billing-impact): The following table lists the impact of capacity lifecycle actions on planning sessions: Capacity action Session impact --- --- Scale up or down in place Preserves active…
- **Updated** [How active sessions work](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#how-active-sessions-work) (+4/−4 lines): - Trigger: A Viewer session starts when a user opens, creates, or edits a planning item on a capacity that doesn't have any active sessions.
- **Updated** [Additional capacity usage](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#additional-capacity-usage) (+4/−1 lines): Microsoft Fabric services outside Fabric planning, such as Fabric SQL, OneLake, Power BI XMLA operations, and other native Fabric workloads, consume capacity separately.
- **New section** [Supported capacities and regions](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#supported-capacities-and-regions): Planning in Fabric is supported on Microsoft Fabric (F) SKUs and Power BI Premium (P) SKUs across all Fabric regions.
- **New section** [Billing on an F0 capacity SKU](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#billing-on-an-f0-capacity-sku): When using an F0 capacity, capacity consumption is billed at 1.5x the base CU-hours assigned to each session type (Planner, Stakeholder, or Viewer).
- **New section** [Capacity sizing for planning in Fabric](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#capacity-sizing-for-planning-in-fabric): To see how sizing works in practice, start with a team of 10 Planners and 90 Stakeholders running about 500 automation/connected planning jobs each month.
- **New section** [Understanding capacity-level billing reports](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#understanding-capacity-level-billing-reports): To understand planning consumption and charges, review the data at the capacity level, as this is the level at which billing is calculated and reported.
- **New section** [Best practices for capacity optimization](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#best-practices-for-capacity-optimization): Combining reserved capacity, pay-as-you-go scaling, and separate capacities for surges or pilots helps control costs while keeping planning sessions predictable.
- **Updated** [FAQs](https://learn.microsoft.com/en-us/fabric/iq/plan/resources/billing-fabric-plan#faqs) (+33/−0 lines): Why do sessions contribute to paid overage costs?
- **Removed section** “User roles in Fabric Planning”
- **Removed section** “Billing rates”
- **Removed section** “Automation jobs and connected planning”
- **Removed section** “Fabric workloads”
- **Removed section** “What triggers a billing session?”
- **Removed section** “How long does a session last?”
- **Removed section** “Can you stop a session before 30 days?”
- **Removed section** “What happens when a session ends?”
- **Removed section** “What if your role changes mid-session?”
- **Removed section** “What if I work across multiple capacities?”
- **Removed section** “What if multiple workspaces share the same capacity?”
- **Removed section** “Are automation jobs billed separately?”
- **Removed section** “What happens if the Fabric capacity is paused or deleted?”
- **Removed section** “What happens if a planning item is deleted mid-session?”
- **Removed section** “What if the capacity runs out of credits before the session ends?”
- **Removed section** “What if too many users are assigned to a small-capacity SKU?”
- **Removed section** “What happens when using an F0 capacity SKU?”

---
Source: [Microsoft Learn – Fabric IQ](https://learn.microsoft.com/en-us/fabric/iq/). Content © Microsoft, CC BY 4.0.

