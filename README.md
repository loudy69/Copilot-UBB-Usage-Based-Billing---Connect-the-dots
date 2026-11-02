# UBB – Connect the dots

**Make one decision about Microsoft 365 Copilot usage-based billing, then implement it across the Microsoft 365 admin center, Power Platform admin center and Azure portal from a single screen.**

[![Release](https://img.shields.io/github/v/release/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots?include_prereleases&label=release&color=0078D4)](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases)
![Status](https://img.shields.io/badge/status-beta-orange)
![Platform](https://img.shields.io/badge/Windows-x64%20%7C%20Arm64-0078D4?logo=windows)
[![License](https://img.shields.io/github/license/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots?color=lightgrey)](LICENSE)

### ⬇️ Download v1.3.0 (beta)

| Your PC | Download |
|---|---|
| Intel or AMD (x64) | [**UBB-Connect-the-dots-1.3.0-win-x64.zip**](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases/download/v1.3.0/UBB-Connect-the-dots-1.3.0-win-x64.zip) |
| Windows on Arm (Arm64), e.g. Snapdragon and Copilot+ PCs | [**UBB-Connect-the-dots-1.3.0-win-arm64.zip**](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases/download/v1.3.0/UBB-Connect-the-dots-1.3.0-win-arm64.zip) |

To check which you need, open **Settings › System › About** and look at **System type**. Checksums and release notes are on the [release page](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/releases/tag/v1.3.0).

---

## Why it exists

Copilot Credits and pay-as-you-go billing are configured in three different places:

- spending policies in Microsoft 365;
- Copilot Credit capacity and billing policies in Power Platform;
- subscriptions, budgets and cost exports in Azure.

Without a shared view, administrators switch between portals and reconcile settings by hand. **UBB – Connect the dots** brings the three together in one portable desktop app and shows how they relate. It then turns a single funding decision into a reviewed, ordered plan and applies that plan for you.

```mermaid
flowchart LR
    E["Estimate demand<br/>Copilot Credit rates"] --> D["Make one decision<br/>funding · budget · policy · governance"]
    D --> P["Plan<br/>only the differences from the live tenant"]
    P --> M["Microsoft 365 admin center<br/>spending policies · limits · alerts"]
    P --> W["Power Platform admin center<br/>billing policies · Copilot Credit allocations"]
    P --> A["Azure portal<br/>subscription · budgets · FOCUS cost exports"]
```

## Highlights

- **One sign-in, every admin centre.** The Microsoft 365 admin center, Power Platform admin center and Azure portal open as tabs beside the command centre, all signed in as you. By default that's your Windows work account; use **Switch account** for any other work account.
- **See the whole estate, joined up.** A live map shows spending policies, Copilot Credit capacity, pay-as-you-go billing policies, Azure subscriptions and budgets, and checks that the three admin centres agree.
- **Estimate demand.** Model Copilot Credit consumption at the published rates and compare prepaid capacity packs, pre-purchase plans (P3) and pay-as-you-go, including the break-even point.
- **Decide once.** One guided form covers:
  - funding strategy and monthly credit budget;
  - Azure foundation;
  - Microsoft 365 spending policy;
  - Power Platform allocations;
  - governance: budgets, FOCUS cost exports and FinOps hubs.
- **Plan and apply.** The app compares your decision with the live tenant and applies only the differences, in dependency order, through Microsoft Graph, the Power Platform API and Azure Resource Manager. Settings with no API open as deep links to the right page in the matching portal tab.
- **Export for change control.** Choose a PowerShell script (with `-WhatIf`), the JSON desired state or a Markdown runbook.
- **Grounded in Microsoft Learn.** Rates, limits, endpoints and sequencing rules come from 71 Microsoft Learn articles, all linked in the app.

## Safe by design

- **Confirmation first.** Nothing changes until you review the plan and confirm **Apply**. The confirmation names the tenant and account it will act as.
- **Predictable changes.** Each run starts from a fresh read of the tenant, and changes are skipped or rejected if someone else has edited the same item. Changes follow the documented order, and destructive steps run only if you opt in.
- **Tokens stay local.** Access tokens never leave the app, and its API calls go only to `graph.microsoft.com`, `api.powerplatform.com`, `api.bap.microsoft.com` and `management.azure.com`.
- **Full audit trail.** Every API call is recorded in the in-app Activity log.

## Get started

1. Download the zip for your PC and extract it. No installation or admin rights are needed.
2. Run `UBB-Connect-the-dots-x64.exe` or `UBB-Connect-the-dots-arm64.exe`. The app isn't code-signed, so if SmartScreen appears, choose **More info › Run anyway**.
3. The app signs in as your Windows work account and opens the three admin centres. The first time, the Microsoft 365 admin center tab may ask you to pick an account; choose the one marked *Connected to Windows*.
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

## Known limitations

- The Microsoft Graph Copilot cost-management APIs are in **beta** and may change.
- A few settings have no public API, for example binding the billing-method subscription, choosing the Power Platform meter, and agent-level limits. The plan opens these as guided deep links in the right portal tab.
- The executables aren't code-signed.

## Data and privacy

The app keeps its runtime files, sign-in session and saved decision in `%LOCALAPPDATA%\UBBCommandCentre`. **Sign out** restarts the app with a new, empty session; delete that folder to remove all traces. The app itself collects no telemetry.

## Feedback

Feedback and issues are welcome; please [open an issue](https://github.com/loudy69/Copilot-UBB-Usage-Based-Billing---Connect-the-dots/issues).

## Disclaimer

**BETA VERSION.** Please note that the software is provided without warranties or guarantees. While every effort is made to ensure its quality and reliability, we cannot guarantee that it will operate without interruption, errors or defects.

## Licence

Released under the [MIT License](LICENSE).
