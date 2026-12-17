---
title: Update an Azure Local instance running on disconnected operations
description: Learn how to download and import solution update packages for an Azure Local instance running on disconnected operations.
author: scompton1045
ms.author: scompton
ms.topic: how-to
ms.reviewer: arduppal
ms.date: 12/17/2026
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Update an Azure Local instance running on disconnected operations

This article describes how to identify, download, import, and install an eligible solution update package for an Azure Local instance deployed with disconnected operations.

## Prerequisites

- Before you download an update package, choose an Azure Local solution version that your installed disconnected operations control-plane version supports. The two versions don't need to match. For more information, see [Recommended update sequence and version compatibility](./disconnected-operations-plan-updates.md#recommended-update-sequence-and-version-compatibility).
- You can't apply an Azure Local update with a higher major (monthly) version than the control plane version. For example, if you're on Azure Local disconnected operations version 2610.*, you can only apply platform expansion packs for 2610.* for your Azure Local clusters.
- Before you apply your first solution update, run the following command in an elevated PowerShell session on each node of the target Azure Local instance to set the machine-level environment variable:

   ```powershell
   [System.Environment]::SetEnvironmentVariable("NUGET_CERT_REVOCATION_MODE", "offline", "Machine")
   ```

::: moniker range="<=azloc-2604"

## Update an Azure Local instance running on disconnected operations (versions 2602, 2603, and 2604)

> [!IMPORTANT]
> **Azure Local, version 2603 only.** If your Azure Local system is on version 2603, complete steps 1 through 3 before running the update script to exclude a test that requires internet connectivity. If you're on version 2604 or later, skip this section and continue with the script.
>
> **Update from Azure Local, version 2602 to version 2604.** To update your Azure Local system on version 2602 to version 2604, you must first:
> 1. Update disconnected operations from version 2602 to version 2604.
> 1. Then, update Azure Local from version 2602 to version 2603.
> 1. Then, update Azure Local from version 2603 to version 2604.

1. Identify the Azure Local node running the orchestrator service.

   1. Sign in to any Azure Local node and run the following command:

      ```PowerShell
      Get-ClusterGroup
      ```

   1. From the output, identify the node that owns the **Azure Stack HCI Orchestrator Service Cluster Group**.

1. Exclude the internet-dependent test.

   1. Sign in to the node identified in the previous step.
   1. Go to `C:\Program Files\WindowsPowerShell\Modules\AzStackHci.EnvironmentChecker`.
   1. Create a new file named `ExcludeTests.txt`.
   1. Add the following line to the file and save it: ` Test-ARBStackBandwidth`

1. After saving the file, proceed to trigger the update on Azure Local.

Use the following PowerShell script to patch and update each Azure Local node in a disconnected environment.

```powershell
$applianceFQDN = 'aldo.cloud.private'
# Reboot the node for this to take effect
[System.Environment]::SetEnvironmentVariable("NUGET_CERT_REVOCATION_MODE", "offline", "Machine")

# Check latest "Check System Update readiness" daily runs
# Expect to see failed runs
$eceClient = Create-ECEClientSimple
$plans = $eceClient.GetActionPlanInstances().Result
$plans | Sort-Object -Property LastModifiedDateTime -Descending | ft InstanceID, ActionPlanName, ActionTypeName, Status, LastModifiedDateTime

# Host the OEM SBE manifest and overwrite location
$OEM = 'Replaceme'

$client = New-SolutionUpdateClient
$client.SetDynamicConfigurationValue("AutomaticOemUpdateUri", "https://edgeartifacts.blob.$($applianceFQDN)/clouddeployment/SBE_Discovery_$($OEM).xml").Wait()
$client.SetDynamicConfigurationValue("AutomaticUpdateUri", "https://fakehost").Wait()
$client.SetDynamicConfigurationValue("UpdateRingName", "Unknown").Wait()

# Re-run "Check System Update readiness"
Invoke-SolutionUpdatePrecheck

# Check "Check System Update readiness" health
Get-SolutionUpdateEnvironment

# Manually add solution update
Add-SolutionUpdate -SourceFolder C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\import\Solution

# Wait for this to return to make sure the update is ready
Get-SolutionUpdate
$SolutionVersion = 'Replaceme' # Use prior output to find the latest supported version

# Run the update
Get-SolutionUpdate -Id "redmond/Solution$($solutionVersion)" | Start-SolutionUpdate

# Run these to monitor
$actionPlanInstanceId = 'ReplaceMe' # Copy output from previous step
Start-MonitoringActionplanInstanceToComplete -EceClient $eceClient -actionPlanInstanceID $actionPlanInstanceID
```

::: moniker-end

::: moniker range=">=azloc-2605"

## Download, import, and install an update package

Microsoft might release fixes for Azure Local after the monthly control plane release. Before you deploy or update an Azure Local instance, check for newer compatible Azure Local platform expansion packs. If one is available, [download and install the expansion pack](#download-and-install-an-azure-local-platform-expansion-pack) before you download the solution update from the local control plane.

Follow these steps to download, import, and install a solution update package for your Azure Local instance running on disconnected operations.

1. To update your Azure Local instance to the same version as your installed disconnected operations control plane, download the script for that version from the local disconnected operations endpoint:

   ```https
   https://edgeartifacts.blob.<FQDN>/clouddeployment/Download-SolutionUpdate_<YYMM>.ps1
   ```

   Replace `<FQDN>` with your disconnected operations fully qualified domain name, and `<YYMM>` with your installed disconnected operations control-plane version. For example, if your control-plane version is 2607 and you want to update your Azure Local version to 2607, use the following URL:

   ```https
   https://edgeartifacts.blob.aldo.cloud.private/clouddeployment/Download-SolutionUpdate_2607.ps1
   ```

1. Run the script. It downloads the update bundle for Azure Local instance from disconnected operations storage.

1. Copy the downloaded solution update package to the cluster storage solution folder: `C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\import\Solution`.

1. Verify that the folder structure looks like this:

   ```text
   Solution/
   ├── SolutionUpdate.xml
   ├── SolutionUpdate.zip
   ├── Services/
   │   └── AS_Update.zip
   └── Platform/
       └── Platform.zip
   ```

1. Import the update package by running `Add-SolutionUpdate -SourceFolder C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\import\Solution`, and then verify that the update is discovered.

   For example, use the following PowerShell script to patch and update each Azure Local node in a disconnected environment.

   ```powershell
   $applianceFQDN = 'aldo.cloud.private'
   # Reboot the node for this to take effect
   [System.Environment]::SetEnvironmentVariable("NUGET_CERT_REVOCATION_MODE", "offline", "Machine")

   # Check latest "Check System Update readiness" daily runs
   # Expect to see failed runs
   $eceClient = Create-ECEClientSimple
   $plans = $eceClient.GetActionPlanInstances().Result
   $plans | Sort-Object -Property LastModifiedDateTime -Descending | ft InstanceID, ActionPlanName, ActionTypeName, Status, LastModifiedDateTime

   # Host the OEM SBE manifest and overwrite location
   $OEM = 'Replaceme'

   $client = New-SolutionUpdateClient
   $client.SetDynamicConfigurationValue("AutomaticOemUpdateUri", "https://edgeartifacts.blob.$($applianceFQDN)/clouddeployment/SBE_Discovery_$($OEM).xml").Wait()
   $client.SetDynamicConfigurationValue("AutomaticUpdateUri", "https://fakehost").Wait()
   $client.SetDynamicConfigurationValue("UpdateRingName", "Unknown").Wait()

   # Re-run "Check System Update readiness"
   Invoke-SolutionUpdatePrecheck

   # Check "Check System Update readiness" health
   Get-SolutionUpdateEnvironment

   # Manually add solution update
   Add-SolutionUpdate -SourceFolder C:\ClusterStorage\Infrastructure_1\Shares\SU1_Infrastructure_1\import\Solution

   # Wait for this to return to make sure the update is ready
   Get-SolutionUpdate
   $SolutionVersion = 'Replaceme' # Use prior output to find the latest supported version

   # Run the update
   Get-SolutionUpdate -Id "redmond/Solution$($solutionVersion)" | Start-SolutionUpdate

   # Run these to monitor
   $actionPlanInstanceId = 'ReplaceMe' # Copy output from previous step
   Start-MonitoringActionplanInstanceToComplete -EceClient $eceClient -actionPlanInstanceID $actionPlanInstanceID
   ```

## Download and install an Azure Local platform expansion pack

To update an Azure Local instance without updating the disconnected operations management cluster, download and install an Azure Local platform expansion pack through the local control plane. The expansion pack contains the artifacts required to update an Azure Local instance in a disconnected environment.

1. Sign in to the Azure portal.

1. Open your disconnected operations resource, and select **Expansion packs**.

1. Review [Plan updates for Azure Local disconnected operations](./disconnected-operations-plan-updates.md) to choose a compatible update for your Azure Local instance. Then, select the appropriate `azure-local-platform` package version and download it.

   :::image type="content" source="./media/disconnected-operations-update-azure-local-instance/expansion-packs-download-package.png" alt-text="Screenshot of the Azure portal Expansion packs page with an azure-local-platform package selected for download." lightbox="./media/disconnected-operations-update-azure-local-instance/expansion-packs-download-package.png":::

1. Install the expansion pack in your disconnected environment by following [Manage platform expansion packs for disconnected operations](./disconnected-operations-platform-expansion-packs.md).

1. Update your Azure Local instance by following [Download, import, and install an update package](#download-import-and-install-an-update-package).

::: moniker-end

## Related content

- [Plan updates for disconnected operations](./disconnected-operations-plan-updates.md)