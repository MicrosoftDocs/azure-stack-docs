---
author: scompton1045
ms.author: scompton
ms.service: azure-local
ms.topic: include
ms.date: 12/07/2026
ms.lastreviewed: 12/11/2024
ai-usage: ai-assisted
---

Readiness checks are essential to ensure that you apply updates smoothly, keep your systems up-to-date, and maintain correct system functionality. Readiness checks are performed and reported separately in two scenarios:

- System health checks that run once **every 24 hours**.

- Update readiness checks that run after downloading the update content and before beginning the installation.

::: moniker range="<azloc-2610"

It is common for the results of system health checks and update readiness checks to differ. This happens because update readiness checks use the latest validation logic from the solution update to be installed, while system health checks always use validation logic from the installed version.

::: moniker-end

::: moniker range=">=azloc-2610"

Starting with Azure Local release 2610, daily system health checks use the health-check packages from the prepared update when those packages are available. If no applicable prepared update is available, or preparation is cleared, daily checks use the installed health-check definitions. Preparing an update doesn't change the installed solution version.

Daily checks and update readiness checks still run at different times, so their results can differ as cluster conditions change. For details about shared definitions and result freshness, see [Daily checks after update preparation](../update/update-phases-23h2.md#daily-checks-after-update-preparation).

::: moniker-end

Both system and pre-update readiness checks perform similar validations and categorize three types of readiness checks: Critical, Warning, and Informational.

- **Critical**: Readiness checks that prevent you from applying the update. This status indicates issues that you must resolve before proceeding with the update.
- **Warning**: Readiness checks that also prevent you from applying the update, but you can bypass these. This status indicates potential issues that might not be severe enough to stop the update but should be addressed to ensure a smooth update process.
- **Informational**: Readiness checks that don't block the update. This status provides information about the system's state and any potential issues that shouldn't affect the update process directly. These checks are for your awareness and might not require immediate action.