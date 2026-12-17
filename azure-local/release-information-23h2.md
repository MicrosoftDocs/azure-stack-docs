---
title: Azure Local release information
description: Learn about Azure Local releases, including OS builds, supported update paths, and key considerations for staying in a supported state.
author: scompton1045
ms.author: scompton
ms.topic: release-notes
ms.service: azure-local
ms.date: 12/16/2026
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Azure Local release information

To enhance your Azure Local experience, Microsoft periodically releases feature updates that introduce new capabilities and improvements. Additionally, Azure Local provides cumulative updates that include monthly quality and security enhancements. This article lists these updates for each instance, ensuring your devices remain protected and productive.

This article provides the release information for Azure Local, including the release build and OS build information.

::: moniker range=">=azloc-2610"

## About Azure Local releases

Azure Local releases include the following types of builds:

- **Feature build**: The feature update build is the initial version of the software in a release train. Feature releases go beyond quality and security fixes, incorporating product enhancements, including updates for Azure Local services and agents.

- **Cumulative build**: A cumulative update build includes the incremental updates from the most recent feature build.

- **Security build**: A security update build is released the same week as Patch Tuesday, helping you address vulnerabilities sooner and maintain compliance without waiting for a broader cumulative or feature release.

The following diagram illustrates the feature builds, cumulative updates, security updates, and update paths.

:::image type="content" source="./media/release-information-23h2/release-trains-supported-update-paths.png" alt-text="Screenshot of Azure Local release trains with supported update paths." lightbox="./media/release-information-23h2/release-trains-supported-update-paths.png":::

## Key considerations

- Starting with Azure Local 2604, to stay compliant and remove partner dependencies, security updates are available before the cumulative update.

- You can discover and import update packages for Azure Local with limited connectivity to Azure. For more information about how to import and discover update packages with limited connectivity, see [Update via PowerShell with limited connectivity](./update/import-discover-updates-offline-23h2.md).

- To keep your Azure Local solution in a supported state, install updates within the N-6 released build window, where N is the latest released build. For example, when 2611 is the latest released build (N), 2605 is six releases behind (N-6) and is the oldest supported build.


- Azure Arc resource bridge requires solution updates to be applied within one year. This requirement is critical to keep certificates valid and the Azure Local VM functionality working.

- If the `AzureEdgeAlerts` extension is installed, update it to version 12.2607.5.0 or later before updating Azure Local to version 2610.

## End of support for Azure Local versions

> [!IMPORTANT]
> If your Azure Local solution falls outside the N-6 released build window, where N is the latest released build, it's no longer supported. Microsoft Support can only help you update the solution to a supported version.
> This limitation applies in all scenarios, including active outages and service-impacting incidents. Troubleshooting, root-cause analysis, and support for other incidents aren't available until you update the solution to a supported version. Planning an update or being in the process of updating doesn't make the solution supported.
> For supported versions, see the [release trains diagram](#about-azure-local-releases) or the [Supported versions](#supported-versions-of-azure-local) table.

### OS version 23H2

[!INCLUDE [end-of-service-23H2](./includes/azure-local-end-of-support-banner-23h2.md)]

## Feature release availability timing

Feature release availability dates depend on the model and stock-keeping unit (SKU) of the servers in your cluster.

If your cluster supports [Solution Builder Extension software updates](./update/solution-builder-extension.md), you receive feature release updates (for example, 2604 or 2610) after your hardware vendor completes their validation and confirms the release is ready. This process typically takes a few weeks following the Microsoft release and varies by hardware vendor.

> [!NOTE]
> The validation process ensures a reliable update experience for your cluster. It minimizes potential problems and reduces the overall number of updates you need to manage for Azure Local.

## Azure Local release information summary

### Supported versions of Azure Local

The following table summarizes supported Azure Local versions and includes each solution version's OS build, security update, what's new, known issues, and availability date. Dates use ISO 8601 format (*YYYY-MM-DD*). After you upgrade your solution, you might see 12.x versions, and these versions are supported. **Superseded by** indicates a newer build, but you only need to move to it if you need that build's fix or security update.

Before you apply an update, review that build's release notes, known issues, and security update details. You don't need to install every build in a release train, but you must follow supported update paths and stay within the N-6 support window.

> [!NOTE]
> Azure Local 2611 is the last release for calendar year 2026. The latest version of Azure Local 2611 includes the December 2026 security update. For more information, see [December OS out-of-band security update (KB5143580)](./security-update/security-update.md#december-os-security-out-of-band-oob-update-kb5143580-for-azure-local) and [December OS security update (KB5134635)](./security-update/security-update.md#december-os-security-update-kb5134635-for-azure-local).

| Release train | Solution version | OS build | Security update | What's new | Known issues |
| ------ | ------ | ------- | --------------- | ---------- | ------------ |
| 2611 | **12.2611.1004.13**<br>Availability date: 2026-12-17 | 26100.34034 | [December OS out-of-band security update](./security-update/security-update.md#december-os-security-out-of-band-oob-update-kb5143580-for-azure-local) | [Features and improvements](./whats-new.md#features-and-improvements-in-2611) | [Known issues](./known-issues.md?view=azloc-2611&preserve-view=true) |
|  | **12.2611.1004.12**<br>Availability date: 2026-12-10<br>Superseded by: 12.2611.1004.13| 26100.34029 | [December OS security update](./security-update/security-update.md#december-os-security-update-kb5134635-for-azure-local) | [Features and improvements](./whats-new.md#features-and-improvements-in-2611) | [Known issues](./known-issues.md?view=azloc-2611&preserve-view=true) |
|  | **12.2611.1004.10**<br>Availability date: 2026-12-02<br>Superseded by: 12.2611.1004.12 | 26100.33822 | [November OS security update](./security-update/security-update.md?view=azloc-2611&preserve-view=true#november-os-security-update-kb5131080-for-azure-local) | [Features and improvements](./whats-new.md#features-and-improvements-in-2611) | [Known issues](./known-issues.md?view=azloc-2611&preserve-view=true) |
|  | **12.2611.1004.9**<br>Availability date: 2026-11-20<br>Superseded by: 12.2611.1004.10 | 26100.33822 | [November OS security update](./security-update/security-update.md?view=azloc-2611&preserve-view=true#november-os-security-update-kb5131080-for-azure-local) | [Features and improvements](./whats-new.md#features-and-improvements-in-2611) | [Known issues](./known-issues.md?view=azloc-2611&preserve-view=true) |
| 2610 | **12.2610.1004.59**<br>Availability date: 2026-12-17 | 26100.33822 | [November OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true#november-os-security-update-kb5131080-for-azure-local) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
|  | **12.2610.1004.57**<br>Availability date: 2026-12-02<br>Superseded by: 12.2610.1004.59 | 26100.33822 | [November OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true#november-os-security-update-kb5131080-for-azure-local) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
|  | **12.2610.1004.55**<br>Availability date: 2026-11-20<br>Superseded by: 12.2610.1004.57 | 26100.33822 | [November OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true#november-os-security-update-kb5131080-for-azure-local) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
|  | **12.2610.1004.54**<br>Availability date: 2026-11-14<br>Superseded by: 12.2610.1004.55 | 26100.33822 | [November OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true#november-os-security-update-kb5131080-for-azure-local) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
|  | **12.2610.1004.50**<br>Availability date: 2026-11-02<br>Superseded by: 12.2610.1004.54 | 26100.33650 | [October OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
|  | **12.2610.1004.41**<br>Availability date: 2026-10-22<br>Superseded by: 12.2610.1004.50 | 26100.33650 | [October OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
| 2609 | **12.2609.1003.7**<br>Availability date: 2026-09-11 | 26100.33438 | [September OS security update](security-update/security-update.md?view=azloc-2609&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2609&preserve-view=true#features-and-improvements-in-2609) | [Known issues](./known-issues.md?view=azloc-2609&preserve-view=true) |
| 2608 | **12.2608.1003.9**<br>Availability date: 2026-09-01 | 26100.33296 | [August OS security update](security-update/security-update.md?view=azloc-2608&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2608&preserve-view=true#features-and-improvements-in-2608) | [Known issues](./known-issues.md?view=azloc-2608&preserve-view=true) |
|  | **12.2608.1003.8**<br>Availability date: 2026-08-18<br>Superseded by: 12.2608.1003.9 | 26100.33296 | [August OS security update](security-update/security-update.md?view=azloc-2608&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2608&preserve-view=true#features-and-improvements-in-2608) | [Known issues](./known-issues.md?view=azloc-2608&preserve-view=true) |
| 2607 | **12.2607.1003.73**<br>Availability date: 2026-08-07 | 26100.33158 | [July OS security update](security-update/security-update.md?view=azloc-2607&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2607&preserve-view=true#features-and-improvements-in-2607) | [Known issues](./known-issues.md?view=azloc-2607&preserve-view=true) |
|  | **12.2607.1003.71**<br>Availability date: 2026-07-29<br>Superseded by: 12.2607.1003.73 | 26100.33158 | [July OS security update](security-update/security-update.md?view=azloc-2607&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2607&preserve-view=true#features-and-improvements-in-2607) | [Known issues](./known-issues.md?view=azloc-2607&preserve-view=true) |
|  | **12.2607.1003.69**<br>Availability date: 2026-07-22<br>Superseded by: 12.2607.1003.71 | 26100.33158 | [July OS security update](security-update/security-update.md?view=azloc-2607&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2607&preserve-view=true#features-and-improvements-in-2607) | [Known issues](./known-issues.md?view=azloc-2607&preserve-view=true) |
| 2606 | **12.2606.1003.205**<br>Availability date: 2026-06-15 | 26100.32995 | [June OS security update](security-update/security-update.md?view=azloc-2606&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2606&preserve-view=true#features-and-improvements-in-2606) | [Known issues](./known-issues.md?view=azloc-2606&preserve-view=true) |
| 2605 | **12.2605.1003.1003**<br>Availability date: 2026-06-18 | 26100.32860 | [May OS security update](security-update/security-update.md?view=azloc-2605&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2605&preserve-view=true#features-and-improvements-in-2605) | [Known issues](./known-issues.md?view=azloc-2605&preserve-view=true) |
|  | **12.2605.1003.210**<br>Availability date: 2026-05-28<br>Superseded by: 12.2605.1003.1003 | 26100.32860 | [May OS security update](security-update/security-update.md?view=azloc-2605&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2605&preserve-view=true#features-and-improvements-in-2605) | [Known issues](./known-issues.md?view=azloc-2605&preserve-view=true) |

### Unsupported versions of Azure Local

The following table lists release information for unsupported versions of Azure Local.

> [!NOTE]
> The versions listed in this section are no longer supported. For details about support limitations, see [End of support for Azure Local versions](#end-of-support-for-azure-local-versions).

| Release train | Solution version | OS Build | Security update | What's new | Known issues |
| ------ | ------ | ------- | --------------- | ---------- | ------------ |
| 2604 | **12.2604.1003.1006**<br>Availability date: 2026-05-28 | 26100.32690 | [April OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2604) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2604.1003.1005**<br>Availability date: 2026-05-11<br>Superseded by: 12.2604.1003.1006 | 26100.32690 | [April OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2604) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2604.1003.1002**<br>Availability date: 2026-05-01<br>Superseded by: 12.2604.1003.1005 | 26100.32690 | [April OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2604) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2604.1003.209**<br>Availability date: 2026-04-22<br>Superseded by: 12.2604.1003.1002 | 26100.32690 | [April OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2604) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2603 | **12.2603.1002.502**<br>Availability date: 2026-05-28 | 26100.32522 | [March OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2603) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2603.1002.500**<br>Availability date: 2026-04-06<br>Superseded by: 12.2603.1002.502 | 26100.32522 | [March OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2603) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2603.1002.15**<br>Availability date: 2026-03-17<br>Superseded by: 12.2603.1002.500 | 26100.32522 | [March OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2603) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2602 | **12.2602.1002.501**<br>Availability date: 2026-03-02 | 26100.32370 | [February OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2602) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2602.1002.7**<br>Availability date: 2026-02-17<br>Superseded by: 12.2602.1002.501 | 26100.32370 | [February OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2602) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2601 | **12.2601.1002.503**<br>Availability date: 2026-02-02 | 26100.32230 | [January OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2601) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2601.1002.38**<br>Availability date: 2026-01-22<br>Superseded by: 12.2601.1002.503 | 26100.32230 | [January OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2601) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2512 | **12.2512.1002.16**<br>Availability date: 2025-12-16 | 26100.7462 | [December OS security update](security-update/security-update.md?view=azloc-2512&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2512&preserve-view=true#features-and-improvements-in-2512) | [Known issues](./known-issues.md?view=azloc-2512&preserve-view=true) |
| 2511 | **12.2511.1002.502**<br>Availability date: 2025-12-03 | 26100.7171 | [November OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2511) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2511.1002.5**<br>Availability date: 2025-11-18<br>Superseded by: 12.2511.1002.502 | 26100.7171 | [November OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2511) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2510 | **12.2510.1002.531**<br>Availability date: 2026-02-17 | 26100.6899 | [October OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2510) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2510.1002.529**<br>Availability date: 2026-01-08<br>Superseded by: 12.2510.1002.531 | 26100.6899 | [October OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2510) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
|  | **12.2510.1002.94**<br>Availability date: 2025-11-05<br>Superseded by: 12.2510.1002.529 | 26100.6899 | [October OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2510) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2509 | **12.2509.1001.22**<br>Availability date: 2025-09-22 | 26100.6584 | [September OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2509) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2508 | **12.2508.1001.52**<br>Availability date: 2025-08-29 | 26100.4946 | [August OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2508) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2507 | **12.2507.1001.10**<br>Availability date: 2025-07-24 | 26100.4652 | [July OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2507) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 2506 | **12.2506.1001.29**<br>Availability date: 2025-07-02 | 26100.4349 | [June OS security update](security-update/security-update.md?view=azloc-2506&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2506&preserve-view=true#features-and-improvements-in-2506) | [Known issues](./known-issues.md?view=azloc-2506&preserve-view=true) |
| 2505 | **12.2505.1001.23**<br>Availability date: 2025-05-28 | 26100.4061 | [May OS security update](security-update/security-update.md?view=azloc-2505&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2505&preserve-view=true#features-and-improvements-in-2505) | [Known issues](./known-issues.md?view=azloc-2505&preserve-view=true) |
| 2504 | **12.2504.1001.20**<br>Availability date: 2025-04-29 | 26100.3775 | [April OS security update](security-update/security-update.md?view=azloc-2504&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2504&preserve-view=true#features-and-improvements-in-2504) | [Known issues](./known-issues.md?view=azloc-2504&preserve-view=true) |

::: moniker-end

::: moniker range="<azloc-2610"

## About Azure Local releases

> [!NOTE]
> Azure Local previously followed an annual release cadence for OS and feature updates. The versioning model changed to align with a monthly release train, like 2507 and 2506. However, some documentation might still reference the older versioning.

Azure Local includes multiple release trains: 2411, 2503, 2504, 2505, and so forth. Each release train after 2411 is either a feature build or cumulative update.

- **Feature build**: The feature update build is the initial version of the software in a release train. Feature releases go beyond quality and security fixes, incorporating product enhancements, including updates for Azure Local services and agents.

- **Cumulative build**: A cumulative update build includes the incremental updates from the most recent feature build.

- **Quality build**: A quality update is optional; it only includes security updates and isn't cumulative. It doesn't replace a cumulative build which includes incremental updates.

The following diagram illustrates the feature builds, cumulative updates, quality updates, and update paths.

:::image type="content" source="./media/release-information-23h2/release-trains-supported-update-paths.png" alt-text="Screenshot of Azure Local release trains with supported update paths for Azure Local." lightbox="./media/release-information-23h2/release-trains-supported-update-paths.png":::

## Key considerations

- Starting with Azure Local 2604, to stay compliant and remove partner dependencies, quality updates are available before the cumulative update.

- Before the 2504 release, the solution only released one version each month, and it aligned with OS build 25398.xxxx.

- Starting with Azure Local 2503, you can discover and import update packages for Azure Local with limited connectivity to Azure. For more information on how to import and discover update packages with limited connectivity, see [Update via PowerShell with limited connectivity](./update/import-discover-updates-offline-23h2.md).

- Starting with release 2504, Microsoft released two Azure Local solution versions each month, each aligned to a specific OS build. All future updates for a solution version continue to use its associated OS build. The following table lists each solution version and its corresponding OS build.

  | Solution version | OS build | Update path | Use case |
  | --------------------- | ------------ | ------------------------- | ---------------- |
  | 10.2xxx or 11.25xx | 25398.xxxx | 2411 --> 2411.2 --> 2411.3 --> 2503 --> 2504 --> 2505 --> so forth. | Use this version to update your system through each feature and cumulative build. |
  | 12.25xx or 12.26xx | 26100.xxxx | 2504 --> 2505 or other. | After 2504, use this version to install any of the subsequent releases directly within a feature release train. |

- To keep your Azure Local solution in a supported state, you have up to six months to install updates. However, you must take 2603 update before applying 2604 update.

- Azure Arc resource bridge requires solution updates to be applied within one year. This requirement is critical to keep certificates valid and the Azure Local VM functionality working.

- Before you can update to the 2511 release, you must first apply the 12.2510 update. The 12.2510 (24H2) update becomes automatically available once you apply 11.2510. Apply the 12.2510 update to keep your Azure Local up-to-date.

- If the `AzureEdgeAlerts` extension is installed, update it to version 12.2607.5.0 or later before updating Azure Local to version 2610.

## End of support for Azure Local versions

> [!IMPORTANT]
> If you don't update your Azure Local solution within six months, it's no longer supported. Microsoft Support can only help you update the solution to a supported version.
> This limitation applies in all scenarios, including active outages and service-impacting incidents. Troubleshooting, root-cause analysis, and support for other incidents aren't available until you update the solution to a supported version. Planning an update or being in the process of updating doesn't make the solution supported.
> For supported versions, see the [release trains diagram](#about-azure-local-releases) or the [Supported versions](#supported-versions-of-azure-local) table.

### OS version 23H2

[!INCLUDE [end-of-service-23H2](./includes/azure-local-end-of-support-banner-23h2.md)]

## Feature release availability timing

Feature release availability dates depend on the model and stock-keeping unit (SKU) of the servers in your cluster.

If your cluster supports [Solution Builder Extension software updates](./update/solution-builder-extension.md), you receive feature release updates (for example, 2504 or 2510) after your hardware vendor completes their validation and confirms the release is ready. This process typically takes a few weeks following the Microsoft release and varies by hardware vendor.

> [!NOTE]
> The validation process ensures a reliable update experience for your cluster. It minimizes potential problems and reduces the overall number of updates you need to manage for Azure Local.

## Azure Local release information summary

### Supported versions of Azure Local

The following tables summarize the release information for Azure Local across all supported versions. All dates are listed in ISO 8601 format: *YYYY-MM-DD*. After you upgrade your solution, you might see 12.x versions. These versions are supported.

> [!IMPORTANT]
> New deployments of this software use the **12.2610.1004.50** build.

#### OS build 26100.xxxx

| Solution version | OS build | Security update | What's new | Known issues |
| ------ | ------- | --------------- | ---------- | ------------ |
|12.2610.1004.50 <br><br> Availability date: 2026-11-02 <br><br> Supersedes: 12.2610.1004.41 <br><br> Availability date: 2026-10-22 | 26100.33650 | [October OS security update](security-update/security-update.md?view=azloc-2610&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2610&preserve-view=true#features-and-improvements-in-2610) | [Known issues](./known-issues.md?view=azloc-2610&preserve-view=true) |
| 12.2609.1003.7 <br><br> Availability date: 2026-09-11 | 26100.33438 | [September OS security update](security-update/security-update.md?view=azloc-2609&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2609&preserve-view=true#features-and-improvements-in-2609) | [Known issues](./known-issues.md?view=azloc-2609&preserve-view=true) |
| 12.2608.1003.9 <br><br> Availability date: 2026-09-01 <br><br> Supersedes: 12.2608.1003.8 <br><br> Availability date: 2026-08-18 | 26100.33296 | [August OS security update](security-update/security-update.md?view=azloc-2608&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2608&preserve-view=true#features-and-improvements-in-2608) | [Known issues](./known-issues.md?view=azloc-2608&preserve-view=true) |
| 12.2607.1003.73 <br><br> Availability date: 2026-08-07 <br><br> Supersedes: 12.2607.1003.71 <br><br> Availability date: 2026-07-29 <br><br> Supersedes: 12.2607.1003.69 <br><br> Availability date: 2026-07-22 | 26100.33158 | [July OS security update](security-update/security-update.md?view=azloc-2607&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2607&preserve-view=true#features-and-improvements-in-2607) | [Known issues](./known-issues.md?view=azloc-2607&preserve-view=true) |
| 12.2606.1003.205 <br><br> Availability date: 2026-06-15 | 26100.32995 | [June OS security update](security-update/security-update.md?view=azloc-2606&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2606&preserve-view=true#features-and-improvements-in-2606) | [Known issues](./known-issues.md?view=azloc-2606&preserve-view=true) |
| 12.2605.1003.1003 <br><br> Availability date: 2026-06-18 <br><br> Supersedes 12.2605.1003.210 <br><br> Availability date: 2026-05-28 | 26100.32860 | [May OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2605) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |

### Unsupported versions of Azure Local

The following table lists release information for unsupported versions of Azure Local.

> [!NOTE]
> The versions listed in this section are no longer supported. For details about support limitations, see [End of support for Azure Local versions](#end-of-support-for-azure-local-versions-1).

#### [OS build 26100.xxx (12.xxxx)](#tab/OS-build-26100-xxx)

| Solution version | OS Build | Security update | What's new | Known issues |
| ------ | ------- | --------------- | ---------- | ------------ |
| 12.2604.1003.1006 <br><br> Availability date: 2026-05-28 <br><br> Supersedes 12.2604.1003.1005 <br><br> Availability date: 2026-05-11 <br><br> Supersedes: 12.2604.1003.1002 <br><br> Availability date: 2026-05-01 <br><br> Supersedes: 12.2604.1003.209 <br><br> Availability date: 2026-04-22 | 26100.32690 | [April OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2604) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2603.1002.502 <br><br> Availability date: 2026-05-28 <br><br> Supersedes: 12.2603.1002.500 <br><br> Availability date: 2026-04-06 <br><br> Supersedes: 12.2603.1002.15 <br><br> Availability date: 2026-03-17 | 26100.32522 | [March OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2603) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2602.1002.501 <br><br> Availability date: 2026-03-02 <br><br> Supersedes: 12.2602.1002.7 <br><br> Availability date: 2026-02-17 | 26100.32370 | [February OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2602) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2601.1002.503 <br><br> Availability date: 2026-02-02 <br><br> Supersedes: 12.2601.1002.38 <br><br> Availability date: 2026-01-22 | 26100.32230 | [January OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2601) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2512.1002.16 <br><br> Availability date: 2025-12-16 | 26100.7462 | [December OS security update](security-update/security-update.md?view=azloc-2512&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2512&preserve-view=true#features-and-improvements-in-2512) | [Known issues](./known-issues.md?view=azloc-2512&preserve-view=true) |
| 12.2511.1002.502 <br><br> Availability date: 2025-12-03 <br><br> Supersedes: 12.2511.1002.5 <br><br> Availability date: 2025-11-18 | 26100.7171 | [November OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2511) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2510.1002.531 <br><br> Availability date: 2026-02-17 <br><br> Supersedes: 12.2510.1002.529 <br><br> Availability date: 2026-01-08 <br><br> Supersedes: 12.2510.1002.94 <br><br> Availability date: 2025-11-05 | 26100.6899 | [October OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2510) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2509.1001.22 <br><br> Availability date: 2025-09-22 | 26100.6584 | [September OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2509) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2508.1001.52 <br><br> Availability date: 2025-08-29 | 26100.4946 | [August OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2508) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2507.1001.10 <br><br> Availability date: 2025-07-24 | 26100.4652 | [July OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2507) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 12.2506.1001.29 <br><br> Availability date: 2025-07-02 | 26100.4349 | [June OS security update](security-update/security-update.md?view=azloc-2506&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2506&preserve-view=true#features-and-improvements-in-2506) | [Known issues](./known-issues.md?view=azloc-2506&preserve-view=true) |
| 12.2505.1001.23 <br><br> Availability date: 2025-05-28 | 26100.4061 | [May OS security update](security-update/security-update.md?view=azloc-2505&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2505&preserve-view=true#features-and-improvements-in-2505) | [Known issues](./known-issues.md?view=azloc-2505&preserve-view=true) |
| 12.2504.1001.20 <br><br> Availability date: 2025-04-29 | 26100.3775 | [April OS security update](security-update/security-update.md?view=azloc-2504&preserve-view=true&tabs=new-deployments) | [Features and improvements](./whats-new.md?view=azloc-2504&preserve-view=true#features-and-improvements-in-2504) | [Known issues](./known-issues.md?view=azloc-2504&preserve-view=true) |

#### [OS build 25398.xxx (11.xxxx)](#tab/OS-build-25398-xxx)

| Solution version | OS Build | Security update | What's new | Known issues |
| ------ | ------- | --------------- | ---------- | ------------ |
| 11.2510.1002.93 <br><br> Availability date: 2025-01-05 <br><br> Supersedes: 11.2510.1002.87 <br><br> Availability date: 2025-10-24 | 25398.1913 | [October OS security update](security-update/security-update.md?view=azloc-25010&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2510) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 11.2509.1001.21 <br><br> Availability date: 2025-09-22 | 25398.1849 | [September OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2509) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 11.2508.1001.51 <br><br> Availability date: 2025-08-29 | 25398.1791 | [August OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2508) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 11.2507.1001.9 <br><br> Availability date: 2025-07-24 | 25398.1732 | [July OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2507) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 11.2506.1001.28 <br><br> Availability date: 2025-07-02 | 25398.1665 | [June OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2506) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 11.2505.1001.22 <br><br> Availability date: 2025-05-28 | 25398.1611 | [May OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2505) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 11.2504.1001.21 <br><br> Availability date: 2026-01-22 <br><br> Supersedes: 11.2504.1001.19 <br><br> Availability date: 2025-04-21 | 25398.1551 | [April OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2504) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |

#### [OS build 25398.xxx (10.xxxx)](#tab/OS-build-25398-xx)

| Solution version | OS Build | Security update | What's new | Known issues |
| ------ | ------- | --------------- | ---------- | ------------ |
| 10.2507.0.6 <br><br> Availability date: 2025-07-24 | 25398.1732 | [July OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2507) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2506.0.15 <br><br> Availability date: 2025-07-02 | 25398.1665 | [June OS security update](security-update/security-update.md?view=azloc-2506&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-2506&preserve-view=true#features-and-improvements-in-2506) | [Known issues](./known-issues.md?view=azloc-2506&preserve-view=true) |
| 10.2505.0.16 <br><br> Availability date: 2025-05-28 | 25398.1611 | [May OS security update](security-update/security-update.md?view=azloc-2505&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-2505&preserve-view=true#features-and-improvements-in-2505) | [Known issues](./known-issues.md?view=azloc-2505&preserve-view=true) |
| 10.2503.0.13 <br><br> Availability date: 2025-03-31 | 25398.1486 | [March OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./whats-new.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2503) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2411.3.2 <br><br> Availability date: 2025-02-20 | 25398.1425 | [February OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-24113) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2411.2.12 <br><br> Availability date: 2025-02-10 | 25398.1369 | [January OS security update](security-update/security-update.md?view=azloc-24112&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-24112) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2411.1.10 <br><br> Availability date: 2024-12-17 | 25398.1308 | [December OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-24111&preserve-view=true#features-and-improvements-in-24111) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2411.0.24 <br><br> Availability date: 2024-11-26 | 25398.1251 | [November OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2411) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2411.0.22 <br><br> Availability date: 2024-11-14 | 25398.1251 | [November OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2411) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2408.2.7 <br><br> Availability date: 2024-10-23 | 25398.1189 | [October OS Security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-24082) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2408.1.9 <br><br> Availability date: 2024-09-25 | 25398.1128 | [September OS Security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-24081) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2408.0.29 <br><br> Availability date: 2024-09-05 | 25398.1085 | [August OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true) | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-2408) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2405.3.7 <br><br> Availability date: 2024-08-20 | 25398.1085 | [August OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true)  | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-24053) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |
| 10.2405.2.7 <br><br> Availability date: 2024-07-16 | 25398.1009 | [July OS security update](security-update/security-update.md?view=azloc-previous&preserve-view=true)  | [Features and improvements](./previous-releases/whats-new-24.md?view=azloc-previous&preserve-view=true#features-and-improvements-in-24052) | [Known issues](./known-issues.md?view=azloc-previous&preserve-view=true) |

---

::: moniker-end


## Next steps

- [What's new for Azure Local?](./whats-new.md)