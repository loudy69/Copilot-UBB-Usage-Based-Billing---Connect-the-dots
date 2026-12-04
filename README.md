# UBB – Connect the dots

**Make one decision about Microsoft 365 Copilot usage-based billing, implement it across the Microsoft 365 admin center, Power Platform admin center and Azure portal from a single screen, and now see who drives the spend and what it achieves with Agent 365 Business Analytics.**

[![Release](https://img.shields.io/github/v/release/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots?include_prereleases&label=release&color=0078D4)](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases)
![Status](https://img.shields.io/badge/status-beta-orange)
![Platform](https://img.shields.io/badge/Windows-x64%20%7C%20Arm64-0078D4?logo=windows)
[![License](https://img.shields.io/github/license/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots?color=lightgrey)](LICENSE)

### ⬇️ Download v2.0.0 (beta)

| Your PC | Download |
|---|---|
| Intel or AMD (x64) | [**UBB-Connect-the-dots-2.0.0-win-x64.zip**](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases/download/v2.0.0/UBB-Connect-the-dots-2.0.0-win-x64.zip) |
| Windows on Arm (Arm64), e.g. Snapdragon and Copilot+ PCs | [**UBB-Connect-the-dots-2.0.0-win-arm64.zip**](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases/download/v2.0.0/UBB-Connect-the-dots-2.0.0-win-arm64.zip) |

To check which you need, open **Settings › System › About** and look at **System type**. Checksums and release notes are on the [release page](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases/tag/v2.0.0).

---

## What's new in version 2: Agent 365 Business Analytics

Version 1 managed and monitored spend, but had no view of *who* drives it or *what it achieves*. Version 2 adds Microsoft's **Agent 365 Business Analytics** (announced at Ignite 2026, rolling out in Frontier) in two parts:

- **The real Business Analytics app as a fifth tab (Ctrl+5).** `a365analytics.cloud.microsoft` runs in its own WebView2 with the same single sign-in. Its Overview, Use cases, Cost & forecast, Users & groups, Services and Manage pages are all there. A *Jump to* menu opens its admin pages (access control, partitions, organizational data, business data, manager settings, privacy). Its data API is private, so the tool embeds the app instead of re-implementing it.
- **A native *Business Analytics* workspace (Operate › Business Analytics):**
  - a **readiness checklist** for Frontier, Copilot licences, spending policy, billing method, alerts, access and organizational data (policy, billing and alerts are read from your tenant);
  - a **cost forecast and what-if** built from your own credit balances, with sliders for growth, a spend cap and a cheaper-model shift;
  - an **insight-to-action map** that links each Business Analytics page and signal (users at limit, forecast above the cap, one model dominating cost) to the control in this tool that acts on it;
  - a **New at Ignite 2026** card with the announced capabilities and dates;
  - a Business Analytics finding in the estate overview, plus 14 new knowledge sources.

### New at Ignite 2026

Announced on 17 November 2026. Dates are Microsoft's stated availability.

| When | Capability |
|---|---|
| Nov 2026 (agents Dec) | **See what is driving cost**: dollars across services, models, agents and users |
| Nov 2026 | **Spend concentration** by manager hierarchy, department and job function |
| Nov 2026 | **Find barriers to adoption**: users at a limit, or without usage-based billing |
| Nov 2026 | **Pulse surveys** launched next to the usage data |
| Nov 2026 | **6,000+ business use cases** with cost, sessions, active users and assisted hours |
| Nov / Dec 2026 | **Value against investment**: dollar value, assisted hours, success rate, satisfaction (assisted hours are directional) |
| Nov 2026 | **Forecast and what-if scenarios** |
| Nov 2026 | **Plain-language questions** and a leadership pre-read |
| Nov 2026 | **Insight to action**: share through Outlook or Teams; exports, Fabric connections and MCP endpoints |
| Dec 2026 | **Leaders create or update spending policies, limits and alerts** within the access IT delegates |
| Mid-Dec 2026 | **Wider eligibility**: from 50+ Microsoft 365 Copilot licences to one or more |

**Licensing.** Analytics for Microsoft services need Microsoft 365 Copilot licences (at least 50 at launch, one or more from mid-December 2026). Analytics for non-Microsoft AI services need Agent 365 and/or ME7. The related **Agent 365 Cost Management** gives spend by user, service, agent and model, limits and alerts at user, group, organisation or resource level, model controls, delegated access, and Graph APIs, exports and Fabric connectors.

Sources: [Introducing Microsoft Agent 365 Business Analytics](https://techcommunity.microsoft.com/blog/ai-finops-blog/introducing-microsoft-agent-365-business-analytics-turn-ai-investment-into-busin/4574149) and [What's new in Microsoft Agent 365: Ignite 2026](https://techcommunity.microsoft.com/blog/agent-365-blog/whats-new-in-microsoft-agent-365-ignite-2026/4571753).

---

## Why it exists

Copilot Credits and pay-as-you-go billing are configured in three different places:

- spending policies in Microsoft 365;
- Copilot Credit capacity and billing policies in Power Platform;
- subscriptions, budgets and cost exports in Azure.

Without a shared view, administrators switch between portals and reconcile settings by hand. **UBB – Connect the dots** brings the three together in one portable desktop app, shows how they relate, and now adds Business Analytics to show what the spend delivers. It turns a single funding decision into a reviewed, ordered plan and applies that plan for you.

```mermaid
flowchart LR
    E["Estimate demand<br/>Copilot Credit rates"] --> D["Make one decision<br/>funding · budget · policy · governance"]
    D --> P["Plan<br/>only the differences from the live tenant"]
    P --> M["Microsoft 365 admin center<br/>spending policies · limits · alerts"]
    P --> W["Power Platform admin center<br/>billing policies · Copilot Credit allocations"]
    P --> A["Azure portal<br/>subscription · budgets · FOCUS cost exports"]
    BA["Agent 365 Business Analytics<br/>cost drivers · adoption · value · forecast"] -. insight to action .-> D
```

## Highlights

- **One sign-in, every admin centre.** The Microsoft 365 admin center, Power Platform admin center, Azure portal and Agent 365 Business Analytics open as tabs beside the command centre, all signed in as you. By default that's your Windows work account; use **Switch account** for any other work account.
- **See the whole estate, joined up.** A live map shows spending policies, Copilot Credit capacity, pay-as-you-go billing policies, Azure subscriptions and budgets, and checks that the three admin centres agree.
- **Business Analytics built in.** Cost drivers, adoption, use cases and value from Microsoft's Business Analytics, plus a native readiness checklist, forecast and what-if, and an insight-to-action map.
- **Estimate demand.** Model Copilot Credit consumption at the published rates and compare prepaid capacity packs, pre-purchase plans (P3) and pay-as-you-go, including the break-even point.
- **Decide once.** One guided form covers:
  - funding strategy and monthly credit budget;
  - Azure foundation;
  - Microsoft 365 spending policy;
  - Power Platform allocations;
  - governance: budgets, FOCUS cost exports and FinOps hubs.
- **Plan and apply.** The app compares your decision with the live tenant and applies only the differences, in dependency order, through Microsoft Graph, the Power Platform API and Azure Resource Manager. Settings with no API open as deep links to the right page in the matching portal tab.
- **Export for change control.** Choose a PowerShell script (with `-WhatIf`), the JSON desired state or a Markdown runbook.
- **Grounded in Microsoft documentation.** Rates, limits, endpoints and sequencing rules come from 85 sources (71 Microsoft Learn articles plus 14 on Business Analytics and Agent 365), all linked in the app.

## Safe by design

- **Confirmation first.** Nothing changes until you review the plan and confirm **Apply**. The confirmation names the tenant and account it will act as.
- **Predictable changes.** Each run starts from a fresh read of the tenant, and changes are skipped or rejected if someone else has edited the same item. Changes follow the documented order, and destructive steps run only if you opt in.
- **Tokens stay local.** Access tokens never leave the app, and its API calls go only to `graph.microsoft.com`, `api.powerplatform.com`, `api.bap.microsoft.com` and `management.azure.com`. The Business Analytics tab is the Microsoft-hosted site itself, signed in as you.
- **Full audit trail.** Every API call is recorded in the in-app Activity log.

## Get started

1. Download the zip for your PC and extract it. No installation or admin rights are needed.
2. Run `UBB-Connect-the-dots-2.0.0-x64.exe` or `UBB-Connect-the-dots-2.0.0-arm64.exe`. The app isn't code-signed, so if SmartScreen appears, choose **More info › Run anyway**.
3. The app signs in as your Windows work account and opens the admin centres. The first time, the Microsoft 365 admin center tab may ask you to pick an account; choose the one marked *Connected to Windows*.
4. The first time it reads Microsoft 365 data, Microsoft asks you to approve the Copilot cost-management permissions once. An administrator can approve them for the whole organisation.

## Requirements

| | x64 | Arm64 |
|---|---|---|
| Windows | Windows 10 or 11 | Windows 11 on Arm |
| .NET Framework | 4.8 | 4.8.1 (runs the app natively as Arm64) |
| Microsoft Edge WebView2 Runtime | Required | Required |

All of these are built into current versions of Windows.

**Admin roles**, depending on the changes you make:

| Area | Role | Needed for |
|---|---|---|
| Microsoft 365 | Global or Billing Administrator | Creating spending policies and setting billing methods |
| Microsoft 365 | AI or License Administrator | Editing limits and alerts |
| Power Platform | Power Platform Administrator | Billing policies and Copilot Credit allocations |
| Azure | Owner or Contributor on the subscription | Resource providers, resource group and pay-as-you-go |
| Azure | Cost Management Contributor | Budgets and cost exports |
| Business Analytics | Viva Insights roles (general managers and the top three organisation layers by default) | Seeing data in the Business Analytics tab |

**Business Analytics also needs** a Frontier-enrolled tenant and Microsoft 365 Copilot licences (50 or more at launch, one or more from mid-December 2026). Non-Microsoft AI analytics need Agent 365 and/or ME7. The *Business Analytics* page in the app lists what is missing.

## Known limitations

- The Microsoft Graph Copilot cost-management APIs are in **beta** and may change.
- A few settings have no public API, for example binding the billing-method subscription, choosing the Power Platform meter, and agent-level limits. The plan opens these as guided deep links in the right portal tab.
- Business Analytics has no public API. Its page-level routes aren't published, so inside the tab use the app's own navigation. Its Cost & forecast page covers usage-based services only, so Microsoft 365 Copilot licence cost reads "Included in license".
- Capability dates in the Ignite table are Microsoft's announcements; what you see depends on the staged rollout in your tenant.
- The executables aren't code-signed.

## Data and privacy

The app keeps its runtime files, sign-in session and saved decision in `%LOCALAPPDATA%\UBBCommandCentre`. **Sign out** restarts the app with a new, empty session; delete that folder to remove all traces. The app itself collects no telemetry.

## Feedback

Feedback and issues are welcome; please [open an issue](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/issues).

## Disclaimer

**BETA VERSION.** Please note that the software is provided without warranties or guarantees. While every effort is made to ensure its quality and reliability, we cannot guarantee that it will operate without interruption, errors or defects.

## Licence

Released under the [MIT License](LICENSE).
