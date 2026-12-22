---
title: Release Notes for Disconnected Operations for Azure Local
description: Read about the known issues and fixed issues for disconnected operations for Azure Local.
author: scompton1045
ms.topic: concept-article
ms.date: 12/17/2026
ms.author: scompton
ms.reviewer: haraldfianbakken
ai-usage: ai-assisted
---

# Known issues in disconnected operations for Azure Local
This article identifies critical known issues and their workarounds in disconnected operations for Azure Local.

These release notes are updated continuously to include critical issues and required workarounds. Review this information carefully before you deploy disconnected operations for Azure Local.
::: moniker range="=azloc-2611"
## Known issues for version 2611
- In the 2611 release, the previous subscription ownership-recovery API is unavailable and its replacement elevation flow isn't enabled. If a subscription owner is no longer available and no remaining principal has permission to assign a new owner, you can't use the previous self-service recovery procedure. 

::: moniker-end


::: moniker range="=azloc-2609"
## Known issues for version 2609
### OperationsModule generating certificates causes issue when CA root contains space in CA common name
**Applies to**: Generating certificates with operations module and CA common name containing a space.

You see an error with the following message: ***Unable to locate a file named Root in the working directory, certreq.exe failed immediately with Windows Error Code 0x80070002 (ERROR_FILE_NOT_FOUND).***

**Mitigation**:
- Open a support case from the Azure portal to get a fix.

### Arc-enabled VM and network interface operations time out after an update

<!--41182756-->

**Applies to**: Disconnected operations for Azure Local after you update from version 2608 to 2609.

The update might not refresh existing provider authorizations. When you create or update an Azure Arc-enabled virtual machine (VM) or network interface (NIC), the operation might stay in the **Accepted** state in the local Azure portal and then time out. VM deployments can fail with `ResourceDeploymentFailure` and the message: `The resource provision operation did not complete within the allowed timeout period.`

**Mitigation**: Use the [Azure CLI for disconnected operations](./disconnected-operations-cli.md) to re-register the `Microsoft.KubernetesConfiguration` resource provider. Replace `<subscription-id>` with the subscription ID from the affected resource's custom location resource ID.

```azurecli
az provider register --subscription <subscription-id> --namespace Microsoft.KubernetesConfiguration --wait
```

::: moniker-end

::: moniker range="=azloc-2606"
## Known issues for version 2606

### AKS failed state after update 
**Applies to**: AKS on Azure Local (Preview) 2606 or earlier versions. 

Some rare conditions during update can cause AKS cluster to become unavailable and unable to communicate with the control plane. 

**Mitigation**:
 - Update Azure Local disconnected operations to 2609 and recreate your AKS cluster for AKS GA support.   
 - Or: Open a support ticket for mitigation steps for preview versions.

::: moniker-end

::: moniker range="=azloc-previous"

This feature is available only in Azure Local 2602 or later.

## Known issues for version 2605

### Workload clusters patch and update failing

**Applies to**: First time Azure Local patch and update for a data-cluster.

> [!NOTE]
> This fix is a one-time remediation. After the InfraLocal_1 volume is created, the same cluster doesn't require these steps for subsequent Azure Local updates.

**Mitigation**:

- Sign in to any Azure Local cluster node with administrative privileges.
- Run the following PowerShell command to create the InfraLocal_1 volume:

```powershell
New-Volume -FriendlyName "InfraLocal_1" -Size 10GB -ProvisioningType Thin
```

- Verify that the command completes successfully without errors.
- Proceed with the Azure Local patch and update.

### Missing signing certificate in air-gapped environments

Cloud deployment doesn't succeed in air-gapped environments for Azure Local disconnected operations release 2605, unless you take the following steps:

- From a machine with internet connectivity, download the [Microsoft Code Signing PCA 2011 certificate](https://www.microsoft.com/pkiops/certs/MicCodSigPCA2011_2011-07-08.crt).
- Copy the downloaded certificate file (MicCodSigPCA2011_2011-07-08.crt) to each Azure Local node.
- On each node, open an elevated PowerShell session and run:

```powershell
Import-Certificate -FilePath "<CertPath>\MicCodSigPCA2011_2011-07-08.crt" -CertStoreLocation "Cert:\LocalMachine\CA"
```

### Update package for 2605

There's a known issue with the BitLocker key protector in this release, and only the base deployment package is available. The 2605 update package ships separately from the deployment release. Release notes for the update package are added here when the update is available.

### Share credentials can be exposed in observability logs during indirect log collection

When you perform indirect log collection by running the `Invoke-AzureLocalDisconnectedLogCollection` cmdlet and include the `Observability` role in the roles that you collect, the observability component on the disconnected operations appliance for Azure Local captures the SMB share path, username, and password that you pass to the `-SaveToPath` and `-ShareCredential` parameters. If you later collect those observability logs and upload them to Microsoft as part of a diagnostic data submission, the share credentials are uploaded with them.

If you don't specify the `-CloudManagementFilterByRoles` parameter, you collect all cloud management roles by default, including `Observability`. The only way to exclude observability logs is to pass an explicit list of roles to `-CloudManagementFilterByRoles` that omits the observability roles.

**Mitigation**:

When you run `Invoke-AzureLocalDisconnectedLogCollection`, explicitly set `-CloudManagementFilterByRoles` to a list of roles that omits the observability role. Don't rely on the default behavior, because the default collects all roles, including observability. For example:

```powershell
$nodeCred = Get-Credential -Message "Enter Azure Local node credentials"

# Supported roles: Agents, ArcControlPlane, ArcADiagnostics, Containers, CosmosDB, MASLogs, Messaging, Observability, Oplets, ServiceFabric, Storage, WindowsEventLogs
# The Observability role can leak credentials. Don't include it in CloudManagementFilterByRoles.
Invoke-AzureLocalDisconnectedLogCollection -FromDate (Get-Date).AddHours(-6) `
    -ToDate (Get-Date) `
    -AzureLocalNodeNames @("ALNode01", "ALNode02", "ALNode03", "ALNode04") `
    -AzureLocalNodeCredential $nodeCred `
    -SaveToPath "\\fileserver\share\FilteredLogs" `
    -ShareCredential (Get-Credential) `
    -CloudManagementEndpoint "192.168.1.100" `
    -CloudManagementClientCertificatePath "C:\ManagementCert.pfx" `
    -CloudManagementClientCertificatePassword $pfxPassword `
    -AzureLocalFilterByRoles @("BareMetal", "ECE") `
    -CloudManagementFilterByRoles @("Agents", "ArcControlPlane", "ArcADiagnostics", "Containers", "CosmosDB", "MASLogs", "Messaging", "Oplets", "WindowsEventLogs") `
    -ForceRefreshCloudManagementPsModule
```

## Known issues for version 2604

### AKS Arc deployment fails via Azure portal and Azure CLI

Deployment fails with the following error: `invalid transformation contained in extension package`.

**Mitigation**: Redeploy the latest version or contact Microsoft Support for steps specific to the 2604 build.

### Azure Local Worker Cluster Failed Cloud Deployment at Deploy Arc Infrastructure Components

Workload clusters in air-gapped environments fail to deploy in rare conditions.

**Error message**: Worker Cluster Azure Local Cloud Deployment failed with "New-ArcHciApplianceConfigs failed with error MOC Role StorageContainerContributor is unavailable

**Mitigation**:

1. Connect to the first node of the Azure Local cluster.
1. Open an elevated PowerShell session (Run as Administrator).
1. Create the StorageContainerContributor role by running the following command:

   ```powershell
    New-MocRole -Name StorageContainerContributor `
            -actionProviders "StorageContainer" `
            -actionOperations "all"
   ```

1. Resume deployment by using the same method that you started with (for example, through the portal or ARM template deployment).

## Known issues for version 2602 and 2603

### Upgrading from 2602 to 2604 fails in air-gapped environments

**Symptom**: Upgrading from build 2602 in an air-gapped environment fails during package upload with an error similar to

```
ErrorReports    : {Update Download: Update package 'arca.update.package.2603.1.25553.zip' did not pass validation. Below is the summary of the validation error(s) encountered:
                   - ManifestSignatureInvalid: File signature on Manifest.xml is invalid or it is not signed. The package may be tampered with or corrupted.
                   }
```

This error occurs because the update package is signed with a different certificate than the one available in build 2602.

1. Download the following [zip](https://aka.ms/aldo-fix1/2602-update) and copy it to your seed node.
1. Modify and run this script:

**Mitigation**:

```powershell
    # Using the operations module:
    $targetFolder = 'C:\ALDO\2602'
    $targetFile = Join-Path $targetFolder "2602-update.zip"
    (New-Item -ItemType Directory $targetFolder -force)|Out-null
    
    Expand-Archive $targetFile -destinationPath $targetFolder
    Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force

    $managementEndpoint = "192.168.200.10" 
    $password = ConvertTo-SecureString 'RETRACTED' -AsPlainText -Force  
    $context = Set-DisconnectedOperationsClientContext -ManagementEndpointClientCertificatePath "${env:localappdata}\AzureLocalOpModuleDev\certs\ManagementEndpoint\ManagementEndpointClientAuth.pfx" -ManagementEndpointClientCertificatePassword $password -ManagementEndpointIpAddress $managementEndpoint  
    
    $recoveryKeys = (Get-ApplianceBitlockerRecoveryKeys).recoverykeyset
    # Run the script (This takes the control plane VM down and reboots it)
    & "$($targetFolder)\ImportCodeSignCertsOffline.ps1" -CertsFolder $targetFolder -BitLockerRecoveryKeys $recoveryKeys
```

- Wait 10 minutes or more.
- From the same PowerShell context, run:

   ```powershell
        Get-ApplianceUpdateHistory                   
   ```

- The update history after the appliance virtual machine (VM) restarts might show an error like this:

   ```
    Type             : UpdatePreparation
    TargetVersion    : 2603.1.25553
    StartTime        : 2026-04-25T04:31:41.627
    EndTime          : 2026-04-25T04:38:38.445
    CompletionStatus : Failed
    FailedTasks      : {Update Download}
    InProgressTasks  : {}
    CompletedTasks   : {}
    PendingTasks     : {}
    ErrorReports     : {}
   ```

- If the error *File signature on Manifest.xml is invalid* no longer appears, the issue is resolved and you can continue the update process.
- To continue the update process, modify and run this command:

    ```powershell
        $updateTargetVersion = ""
        Wait-AppliancePreUpdate -TargetVersion $updateTargetVersion
        Start-ApplianceUpdate -TargetVersion $updateTargetVersion -Wait
     ```

- The process takes about three hours to finish.

### Bootstrap or deployment fails due to invalid certificates (exception)

If the Certificate Revocation List (CRL) is empty or misconfigured, bootstrap validation fails.

**Error message**: Bootstrap reported error: ALDO services failed to come up after 00:45:00 minutes, failing Arc registration.

**Mitigation**:

Verify that your Certificate Authority is configured correctly and ensure that your certificates include a CRL endpoint that nodes can access.

**Alternative mitigation**:

If you can't reconfigure your Certificate Authority (Enterprise Public Key Infrastructure), you can bypass CRL checks during bootstrap. Run the following steps on each Azure Local node:

```powershell
Write-Host "Updating Windows MAE Config for the Bootsrap service"
$basePath = "C:\windows\system32\bootstrap"

Write-Host "Looking for config file under $basePath"
$contentDir = Get-ChildItem -Path $basePath -Filter "content_*" -Directory -ErrorAction SilentlyContinue | Sort-Object Name -Descending | Select-Object -First 1
if (-not $contentDir) {
    Write-Warning "Could not find content_* directory under $basePath"
    return
}
Write-Host "Found content directory: $($contentDir.FullName)"

$ConfigPath = Join-Path $contentDir.FullName "Microsoft.Azure.Edge.Bootstrap.ManagementService\windows.mae.config.json"
if (-not (Test-Path $ConfigPath)) {
    Write-Warning "Config file $ConfigPath not found"
    return
}
Write-Host "Config file found at $ConfigPath"

$configContent = Get-Content -Path $ConfigPath -Raw | ConvertFrom-Json
$configContent.ManagementSettings.CheckCertificateRevocationList = $false
Write-Host "Updated existing CheckCertificateRevocationList property to false"

Stop-Service -Name "BootstrapManagementService" -Force -ErrorAction Stop
Write-Host "BootstrapManagementService stopped successfully"

$configContent | ConvertTo-Json -Depth 10 | Set-Content -Path $ConfigPath -Force
Write-Host "Successfully saved modified config"

Write-Host "Starting BootstrapManagementService..."
Start-Service -Name "BootstrapManagementService"
Write-Host "Waiting 60 seconds for service to fully initialize..."
Start-Sleep -Seconds 60
Write-Host "Successfully started BootstrapManagementService"  
```

### Portal issues

#### Policy

There's a known issue with the Azure Policy portal interface in this release. As a workaround, use the Azure CLI or Azure PowerShell.

#### SSH keys

There's a known issue in the Azure portal that prevents creating SSH keys during the creation of Linux VMs or Azure Kubernetes Service (AKS) clusters.

**Mitigation**:

Use command-line tools to generate an SSH key and include the key during the VM or AKS creation process.

### Other cluster deployments fail - Host Guardian certificates aren't available

When you deploy more Azure Local clusters after successfully deploying the dedicated management cluster, the deployments fail.

**Mitigation**:

Copy the following certificates from the first node of the management cluster and paste them in all Azure Local nodes (workload clusters) at `C:\Users\Administrator\AppData\Roaming\AzureLocal\`.

Make sure that the following files are present on each Azure Local node before you deploy a new workload cluster:

- `C:\Users\Administrator\AppData\Roaming\AzureLocal\AzsVmHostGuardian-IRVM01-encryption.pfx`
- `C:\Users\Administrator\AppData\Roaming\AzureLocal\AzsVmHostGuardian-IRVM01-signing.pfx`

### Control plane deployment gets stuck and times out without completing

In rare cases, deployments might time out, and services might not reach 100% convergence, even after eight hours.

**Mitigation**:

Redeploy the disconnected operations appliance. If the issue persists after two or three clean redeployments, collect logs and open a support ticket.

### Generating certificates gets stuck

The certificate generation process might hang if you run it through a Remote Desktop session, whether you use the Operations module or a script-based approach.

**Mitigation**:

Make sure that the Remote Desktop session isn't mapping smart cards. If smart card mapping is enabled, running the scripts to generate certificates can cause `certreq` to hang.

### Set-MgmtClusterDenyPolicy.ps1 script is missing

**Mitigation**: Generate the file by using the following script:

```powershell
<#
.SYNOPSIS
    Denies resource creation on a management cluster Custom Location via Azure Policy.

.DESCRIPTION
    This script creates an Azure Policy definition with a deny effect targeting the management
    cluster's Custom Location and assigns it at subscription scope. It uses Azure PowerShell cmdlets
    to create both the policy definition and assignment.

    The policy blocks any resource creation where the extendedLocation targets the specified
    management cluster Custom Location. Due to the single-CL-per-subscription design constraint,
    the policy definition and assignment use hardcoded names. Re-running the script with a
    different Custom Location ID will overwrite the previous assignment.

.PARAMETER SubscriptionId
    The Azure subscription GUID where the policy definition and assignment will be created.
    If omitted (and -AllSubscriptions is not set), the script runs against the current
    Azure PowerShell subscription context.

.PARAMETER MgmtClusterCustomLocationId
    The fully-qualified ARM resource ID of the management cluster Custom Location to deny
    resource creation against.

.PARAMETER AllSubscriptions
    When set, the script applies the deny policy to every enabled subscription the caller
    has access to. If both -AllSubscriptions and -SubscriptionId are provided,
    -AllSubscriptions takes precedence and -SubscriptionId is ignored.

.EXAMPLE
    .\Set-MgmtClusterDenyPolicy.ps1 `
        -SubscriptionId "aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e" `
        -MgmtClusterCustomLocationId "/subscriptions/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e/resourceGroups/my-rg/providers/Microsoft.ExtendedLocation/customLocations/my-custom-location"

.EXAMPLE
    .\Set-MgmtClusterDenyPolicy.ps1 `
        -AllSubscriptions `
        -MgmtClusterCustomLocationId "/subscriptions/aaaa0a0a-bb1b-cc2c-dd3d-eeeeee4e4e4e/resourceGroups/my-rg/providers/Microsoft.ExtendedLocation/customLocations/my-custom-location"

.NOTES
    Rollback commands:
        Remove-AzPolicyAssignment -Name 'deny-resource-creation-on-mgmt-cluster-assignment' -Scope '/subscriptions/{subId}'
        Remove-AzPolicyDefinition -Name 'deny-resource-creation-on-mgmt-cluster' -SubscriptionId '{subId}' -Force

    Requires active Azure PowerShell session (Connect-AzAccount) and Resource Policy Contributor role.
#>
[CmdletBinding()]
param(
    [Parameter(Mandatory = $false)]
    [ValidatePattern('^[0-9a-fA-F]{8}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{4}-[0-9a-fA-F]{12}$')]
    [string]$SubscriptionId,

    [Parameter(Mandatory = $true)]
    [ValidatePattern('^/subscriptions/[0-9a-fA-F-]+/resourceGroups/[^/]+/providers/Microsoft\.ExtendedLocation/customLocations/[^/]+$')]
    [string]$MgmtClusterCustomLocationId,

    [Parameter(Mandatory = $false)]
    [switch]$AllSubscriptions
)

# Validate required Az modules
$modAccounts = Get-Module -ListAvailable -Name Az.Accounts | Sort-Object Version -Descending | Select-Object -First 1
if (-not $modAccounts -or $modAccounts.Version -lt [version]'2.13.0') {
    throw "Az.Accounts module >= 2.13.0 is required. Install via: Install-Module -Name Az.Accounts -MinimumVersion 2.13.0"
}

$modResources = Get-Module -ListAvailable -Name Az.Resources | Sort-Object Version -Descending | Select-Object -First 1
if (-not $modResources -or $modResources.Version -lt [version]'6.12.0') {
    throw "Az.Resources module >= 6.12.0 is required. Install via: Install-Module -Name Az.Resources -MinimumVersion 6.12.0"
}

# Check authentication
$azContext = Get-AzContext
if (-not $azContext) {
    throw "Not connected to Azure. Run 'Connect-AzAccount' first."
}

# ---------------------------------------------------------------------------
# Determine subscription list
# ---------------------------------------------------------------------------

$subscriptions = @()

if ($AllSubscriptions) {
    if (-not [string]::IsNullOrEmpty($SubscriptionId)) {
        Write-Warning "Both -AllSubscriptions and -SubscriptionId were provided. -AllSubscriptions takes precedence; -SubscriptionId will be ignored."
    }
    Write-Host "Retrieving all enabled subscriptions..."
    try {
        $subs = Get-AzSubscription -ErrorAction Stop | Where-Object { $_.State -eq 'Enabled' }
    } catch {
        throw "Failed to retrieve subscription list. $($_.Exception.Message)"
    }
    $subscriptions = @($subs)
    if ($subscriptions.Count -eq 0) {
        throw "No enabled subscriptions found for the current account."
    }
    Write-Host "Found $($subscriptions.Count) enabled subscription(s)." -ForegroundColor Cyan
} elseif ([string]::IsNullOrEmpty($SubscriptionId)) {
    # No SubscriptionId provided — resolve from current Azure PowerShell context
    $currentCtx = Get-AzContext
    if (-not $currentCtx -or [string]::IsNullOrEmpty($currentCtx.Subscription.Id)) {
        throw "Failed to determine the current subscription context. Provide -SubscriptionId or run 'Set-AzContext' first."
    }
    Write-Host "No SubscriptionId provided. Using current subscription context: $($currentCtx.Subscription.Name) ($($currentCtx.Subscription.Id))"
    $subscriptions = @([PSCustomObject]@{ Id = $currentCtx.Subscription.Id; Name = $currentCtx.Subscription.Name })
} else {
    $subscriptions = @([PSCustomObject]@{ Id = $SubscriptionId; Name = $SubscriptionId })
}

# ---------------------------------------------------------------------------
# Prepare policy JSON definitions (inline)
# ---------------------------------------------------------------------------

$policyRuleJson = @'
{
  "if": {
    "allOf": [
      {
        "field": "extendedLocation.name",
        "equals": "[parameters('customLocationId')]"
      },
      {
        "field": "extendedLocation.type",
        "equals": "CustomLocation"
      }
    ]
  },
  "then": {
    "effect": "deny"
  }
}
'@

$policyParamJson = @'
{
  "customLocationId": {
    "type": "String",
    "metadata": {
      "displayName": "Custom Location Resource ID",
      "description": "The full ARM resource ID of the Custom Location to deny resource creation against (e.g., /subscriptions/{subId}/resourceGroups/{rg}/providers/Microsoft.ExtendedLocation/customLocations/{name})"
    }
  }
}
'@

# ---------------------------------------------------------------------------
# Process each subscription
# ---------------------------------------------------------------------------

$results  = @()
$failures = @()

foreach ($sub in $subscriptions) {
    $currentSubId   = $sub.Id
    $currentSubName = $sub.Name

    Write-Host "`n===== Processing subscription: $currentSubName ($currentSubId) =====" -ForegroundColor Cyan

    # --- Set subscription context ---
    try {
        Set-AzContext -SubscriptionId $currentSubId -ErrorAction Stop | Out-Null
    } catch {
        $msg = "Failed to set subscription context to '$currentSubId'. $($_.Exception.Message)"
        Write-Error $msg
        $failures += [PSCustomObject]@{ SubscriptionId = $currentSubId; SubscriptionName = $currentSubName; Error = $msg }
        if (-not $AllSubscriptions) { throw $msg }
        continue
    }

    # --- Create policy definition ---
    Write-Host "  Creating policy definition 'deny-resource-creation-on-mgmt-cluster'..."
    try {
        $definition = New-AzPolicyDefinition `
            -Name 'deny-resource-creation-on-mgmt-cluster' `
            -DisplayName 'Deny resource creation on management cluster Custom Location' `
            -Description 'Blocks resource creation when extendedLocation targets the management cluster Custom Location' `
            -Policy $policyRuleJson `
            -Parameter $policyParamJson `
            -Mode 'All' `
            -Metadata '{"category":"Management Cluster"}' `
            -SubscriptionId $currentSubId `
            -ErrorAction Stop
    } catch {
        $msg = "Failed to create policy definition in subscription '$currentSubId'. $($_.Exception.Message)"
        Write-Error $msg
        $failures += [PSCustomObject]@{ SubscriptionId = $currentSubId; SubscriptionName = $currentSubName; Error = $msg }
        if (-not $AllSubscriptions) { throw $msg }
        continue
    }

    if ($null -eq $definition -or [string]::IsNullOrEmpty($definition.Id)) {
        $msg = "Policy definition was created in subscription '$currentSubId' but returned unexpected output."
        Write-Error $msg
        $failures += [PSCustomObject]@{ SubscriptionId = $currentSubId; SubscriptionName = $currentSubName; Error = $msg }
        if (-not $AllSubscriptions) { throw $msg }
        continue
    }

    # --- Create policy assignment ---
    $scope = "/subscriptions/$currentSubId"

    Write-Host "  Creating policy assignment 'deny-resource-creation-on-mgmt-cluster-assignment'..."
    try {
        $assignment = New-AzPolicyAssignment `
            -Name 'deny-resource-creation-on-mgmt-cluster-assignment' `
            -DisplayName 'Deny resource creation on management cluster Custom Location' `
            -PolicyDefinition $definition `
            -Scope $scope `
            -PolicyParameterObject @{ customLocationId = $MgmtClusterCustomLocationId } `
            -EnforcementMode 'Default' `
            -ErrorAction Stop
    } catch {
        $msg = "Failed to create policy assignment in subscription '$currentSubId'. $($_.Exception.Message)"
        Write-Error $msg
        $failures += [PSCustomObject]@{ SubscriptionId = $currentSubId; SubscriptionName = $currentSubName; Error = $msg }
        if (-not $AllSubscriptions) { throw $msg }
        continue
    }

    if ($null -eq $assignment) {
        $msg = "Policy assignment was created in subscription '$currentSubId' but returned unexpected output."
        Write-Error $msg
        $failures += [PSCustomObject]@{ SubscriptionId = $currentSubId; SubscriptionName = $currentSubName; Error = $msg }
        if (-not $AllSubscriptions) { throw $msg }
        continue
    }

    Write-Host "  Policy successfully created and assigned." -ForegroundColor Green

    $results += [PSCustomObject]@{
        SubscriptionName            = $currentSubName
        SubscriptionId              = $currentSubId
        DefinitionName              = $definition.Name
        DefinitionId                = $definition.PolicyDefinitionId
        AssignmentName              = $assignment.Name
        AssignmentId                = $assignment.PolicyAssignmentId
        Scope                       = $scope
        MgmtClusterCustomLocationId = $MgmtClusterCustomLocationId
    }
}

# ---------------------------------------------------------------------------
# Summary
# ---------------------------------------------------------------------------

Write-Host "`n===== Summary =====" -ForegroundColor Cyan
Write-Host "  Succeeded: $($results.Count) subscription(s)" -ForegroundColor Green
if ($failures.Count -gt 0) {
    Write-Host "  Failed:    $($failures.Count) subscription(s)" -ForegroundColor Red
    foreach ($f in $failures) {
        Write-Host "    - $($f.SubscriptionName) ($($f.SubscriptionId))" -ForegroundColor Red
    }
}

if ($results.Count -gt 0) {
    Write-Output $results
}

if ($failures.Count -gt 0 -and $results.Count -eq 0) {
    throw "All subscriptions failed. See errors above."
}

```

### SSL/TLS error when using management endpoint (OperationsModule)

When you use a cmdlet that uses the management endpoint (for example, `Get-ApplianceHealthState`), you receive an error "threw an exception: The request was aborted: Could not create SSL/TLS secure channel... Retrying."

**Mitigation**:

For 2511, don't use `Set-DisconnectedOperationsClientContext`. Instead, use `$context = New-DisconnectedOperationsClientContext` and pass the `$context` to the respective cmdlets.

### Arc bootstrap fails on node (Invoke-AzStackHCIArcInitialization) on Original Equipment Manufacturer (OEM) provided images

If you're running an OEM image, make sure you're on the correct OS baseline.

Follow these steps:

1. Make sure you're on the same supported version or an earlier version (for example, 2508 or earlier).
1. Disable zero-day update on each node.
  
   ```powershell
   Set-ItemProperty -Path "HKLM:\SYSTEM\CurrentControlSet\Control\Session Manager\Environment\EdgeArcBootstrapSetup" -Name "MicrosoftOSImage" -Value 1
   ```
  
1. Upgrade to the Microsoft-provided ISO for your disconnected operations version target. Choose upgrade and keep settings when reimaging the nodes by using this approach.
    - Alternatively, run the following command to get the correct update:

      ```powershell
      # Define the solution version and local package path - review the correct versions.
      # Only do this if your OEM image is on a earlier version than the target version.
      
      $TargetSolutionVersion = "12.2511.1002.5"
      $localPlatformVersion = "12.2511.0.3038"
      $DownloadUpdateZipUrl = "https://azurestackreleases.download.prss.microsoft.com/dbazure/AzureLocal/WindowsPlatform/$($localPlatformVersion)/Platform.$($localPlatformVersion).zip"
      $LocalPlatformPackagePath = "C:\Platform.$($localPlatformVersion).zip"

      # Download the DownloadUpdateZipUrl to LocalPlatformPackagePath (Alternative do this from browser and copy file over if you cannot run this on your nodes/disconnected scenarios)
      Invoke-WebRequest $DownloadUpdateZipUrl -Outfile $LocalPlatformPackagePath
      
      $updateConfig = @{
        "TargetSolutionVersion" = $TargetSolutionVersion
        "LocalPlatformPackagePath" = $LocalPlatformPackagePath
      }
      
      $configHash = @{
        "UpdateConfiguration" = $updateConfig
      }
      
      # Trigger zero-day update
      $tempConfigPath = "C:\temp.json"
      $configHash | ConvertTo-Json -Depth 3 | Out-File $tempConfigPath -Force
      Start-ArcBootstrap -ConfigFilePath $tempConfigPath
      
      # Continue with Invoke-AzStackHCIArcInitialization.
      ```

1. Review the [version compatibility](disconnected-operations-acquire.md#review-disconnected-operations-for-azure-local-compatible-versions) table.

### Cloud deployment validation fails during the portal experience

Solution Builder extension (SBE) validation fails when it tries to reach an aka.ms link to download.

**Workaround**:

1. Run the cloud deployment (portal) flow until the validation fails in the UX.
1. Download a patched version of [ExtractOEMContent.ps1](https://aka.ms/aldo-fix1/1).
1. Download a patched version of [EN-US\ExtractOEMContent.Strings.psd1](https://aka.ms/aldo-fix1/2).
1. Modify the following file using your favorite editor `ExtractOEMContent.ps1`.
1. Replace line 899 in this file with the following code snippet:

   ```powershell
   if (-not (Test-SBEXMLSignature -XmlPath $sbeDiscoveryManifestPath)) {
       throw ($localizedStrings.OEMManifestSignature -f $sbeDiscoveryManifestPath)
   }
   $packageHash = (Get-FileHash -Path $zipFile.FullName -Algorithm SHA256).Hash
   $manifestXML = New-Object -TypeName System.Xml.XmlDocument
   $manifestXML.PreserveWhitespace = $false
   $xmlTextReader = New-Object -TypeName System.Xml.XmlTextReader -ArgumentList $sbeDiscoveryManifestPath
   $manifestXML.Load($xmlTextReader)
   $xmlTextReader.Dispose()
   
   # Test that the zip file hash matches the package hash from the manifest
   $applicableUpdate = $manifestXML.SelectSingleNode("//ApplicableUpdate[UpdateInfo/PackageHash='$packageHash']")
   if ([System.String]::IsNullOrEmpty($applicableUpdate)) {
       throw "$($zipFile.FullName) hash of $packageHash does not match value in manifest at $sbeDiscoveryManifestPath"
   }
   $result = [PSCustomObject]@{
       Code = "Latest"
       Message = "Override for ALDO"
       Endpoint = "https://aka.ms/AzureStackSBEUpdate/Dell"
       ApplicableUpdate = $applicableUpdate.OuterXml
   }
   ```

1. Copy the newly modified file to `C:\CloudDeployment\Setup\Common\ExtractOEMContent.ps1` on the first machine.
1. Copy the downloaded, unmodified file to `C:\CloudDeployment\Setup\Common\En-US\ExtractOEMContent.Strings.psd1` on the first machine.
1. Resume cloud deployment.

### Cloud deployment (validation or deployment) gets stuck

During the validate or cloud deployment flow, the first machine (seed node) restarts, which causes the control plane appliance to restart. Sometimes this process takes longer than expected, causing Hybrid Instance Metadata Service (HIMDS) to stop because it can't connect to the HIS endpoint. This issue can cause the deployment flow to stop responding.

**Mitigation**:

1. Check if the HIMDS service is stopped.
  
   ```powershell
   Get-Service HIMDS
   ```

1. If the service is stopped, start it.

   ```powershell
   Start-Service HIMDS
   ```

1. Check the logs in the first node at `C:\CloudDeployment\Logs`.
1. Review the appropriate log file:
   - Validate stage: Check the latest file with a name starting with *EnvironmentValidator*.
   - Deploy stage: Check the latest file with a name starting with *CloudDeployment*.
   - If the status in the file is different from what appears in the portal, follow the next steps to resync the deployment status with the portal.

### Deployment status is out of sync from cluster to portal

The portal shows that cloud deployment is in progress even though it's completed, or the deployment is taking longer than expected. This issue occurs because the cloud deployment status isn't synced with the actual status.

If the portal and log file are out of sync, restart the LCM Controller service to reestablish the connection to relay by running `Restart-Service LCMController`.

**Mitigation on the first machine:**

1. Find the following files:
   - For the **Validate** stage: `C:\ECEStore\efb61d70-47ed-8f44-5d63-bed6adc0fb0f\559dd25c-9d86-dc72-4bea-b9f364d103f8`
   - For the **Deploy** stage: `C:\ECEStore\efb61d70-47ed-8f44-5d63-bed6adc0fb0f\086a22e3-ef1a-7b3a-dc9d-f407953b0f84`
1. Update the attribute **EndTimeUtc** located in the first line of the file to a future time based on the machine's current time. For example, \<Action Type="CloudDeployment" StartTimeUtc="2025-04-09T08:01:51.9513768Z" Status="Success" EndTimeUtc="2025-04-10T23:30:45.9821393Z">.
1. Save the file and close it.
1. LCM sends the notification to Hyper-Converged Infrastructure (HCI) Resource Provider (RP) within 5-10 minutes.
1. To view LCM Controller logs, use the following command:

   ```powershell
   Get-WinEvent -LogName "Microsoft.AzureStack.LCMController.EventSource/Admin" -MaxEvents 100 | Where-Object {$_.Message -like "*from edge common logger*"} | Select-Object TimeCreated, Message
   ```

> [!NOTE]
> This process works if HCI RP didn't fail the deployment status due to a timeout (approximately 48 hours from the start of cloud deployment).

### Failed to deploy disconnected operations Appliance (Appliance.Operations failure)

Some special characters in the management TLS cert password, external certs password, or observability configuration secrets from the OperationsModule can cause the deployment to fail with an error output: *Appliance.Operations operation [options]*

 **Mitigation**:

Don't use special characters like single or double quotes in the passwords.

### Resources disappear from portal

When you sign in to the portal with the same user account that worked before, resources are missing and don't appear.

**Mitigation**: Start your browser in incognito mode, or close your browser and clear all cookies. Then go back to your local portal and sign in again. Alternatively, restart IRVM01 on the seed node and wait until the services are back online and healthy.

### Memory consumption when there's less than 128 GB of memory per node

The disconnected operations appliance uses 78 GB of memory. If your node has less than 128 GB of memory, complete these steps after you deploy the appliance but before you deploy Azure Local instances.

**Mitigation**:

1. Shut down the IRVM01VM on the seed node.
1. Change the IRVM01 virtual machine memory setting to 64 GB.
1. Start the IRVM01 appliance.
1. Wait for convergence. Monitor `Get-ApplianceHealthState` until all services converge.
1. Deploy Azure Local instances.

### Deployment failure

In virtual environments, deployments can time out, and services might not reach 100% convergence, even after eight hours.

**Mitigation**:

Redeploy the disconnected operations appliance a few times. If you're using a physical environment and the problem continues, collect logs and open a support ticket.

### Azure Local deployment with Azure Key Vault

Role-Based Access Control (RBAC) permissions on a newly created Azure Key Vault can take up to 20 minutes to propagate. If you create the Key Vault in the local portal and quickly try to finish the cloud deployment, you might encounter permission problems during cluster validation.

**Mitigation**:

Wait 20 minutes after you create the Azure Key Vault to finish deploying the cluster, or create the Key Vault ahead of time.

If you create the Key Vault ahead of time, make sure you assign:

- Managed identity for each node
- The Key Vault admin
- The user deploying to the cloud explicit roles on the Key Vault:
  - **Key Vault Secrets Officer** and **Key Vault Data Access Administrator**.

Here's an example script. Modify and use this script to create the Key Vault ahead of time:

```powershell
param($resourceGroupName = "aldo-disconnected", $keyVaultName = "aldo-kv", $subscriptionName = "Starter Subscription")

$location = "autonomous"

Write-Verbose "Sign in interactive with the user who does cloud deployment"
# Sign in to Azure CLI (use the user you run the portal deployment flow with)"
az login 
az account set --subscription $subscriptionName
$accountInfo = (az account show)|convertfrom-json

# Create the Resource Group
$rg = (az group create --name $resourceGroupName --location $location)|Convertfrom-json

# Create a Key Vault
$kv = (az keyvault create --name $keyVaultName --resource-group $resourceGroupName --location $location --enable-rbac-authorization $true)|Convertfrom-json

Write-Verbose "Assigning permissions to $($accountInfo.user.name) on the Key Vault"
# Assign the secrets officer role to the resource group (you can use KV explicit).
az role assignment create --assignee $accountInfo.user.name --role "Key Vault Secrets Officer" --scope $kv.Id
az role assignment create --assignee $accountInfo.user.name --role "Key Vault Data Access Administrator" --scope $kv.Id

$machines = (az connectedmachine list -g $resourceGroupName)|ConvertFrom-Json

# For now, a minimum of 3 machines for Azure Local disconnected operations are supported.
if($machines.Count -lt 3){
    Write-Error "No machines found in the resource group $resourceGroupName. Please check the resource group and try again. Please use the same resource group as where your Azure Local nodes are"
    return 1
}

Write-Verbose "Assigning permissions to MSIs $($machines.count) on the Key Vault"

$apps =(az ad sp list)|ConvertFrom-Json
$managedIds=$machines.displayname | foreach-object {
    $name = $_
    $apps|Where-Object {$_.ServicePrincipalType -eq 'ManagedIdentity' -and $_.displayname -match $name}
}

# Assign role to each of the managed IDs (Arc-VMs) in the RG 
$managedIds|foreach-object {    
    az role assignment create --role "Key Vault Administrator" --assignee $_.Id --scope $kv.id
}

Write-Verbose "Wait 20 min before running cloud deployment from portal"
```

### Azure Local VMs

#### Azure Resource Graph add or edit tags error

After you start, restart, or stop an Azure Local VM, the power action buttons are disabled and the status doesn't update correctly.

**Mitigation**:

Use Azure Command-Line Interface (CLI) to add or edit tags for the resource.

#### Start, restart, or delete buttons disabled after stopping VM

After you stop an Azure Local VM, the start, restart, and delete buttons in the Azure portal are disabled.

**Mitigation**:

Refresh your browser and the page.

#### Delete a VM resource

When you delete a VM from the portal, you might see these messages ***Delete associated resource failed*** and ***Failed to delete the associated resource 'name' of type 'Network interface'***.

**Mitigation**:

After you delete the VM, use CLI to delete the associated network interface. Run this command:

```azurecli
az stack-hci-vm network nic delete
```

### Azure Kubernetes Service (AKS) on Azure Local

#### AKS deployment fails in fully air-gapped scenarios

AKS deployments fail in fully air-gapped scenarios. No mitigation is available for this issue in the current releases.

#### Use an existing public key when creating AKS cluster

In this release, you can only use an existing public key when creating an AKS cluster.

**Mitigation**:

To create an SSH key, use the following command-line tool and paste the public key in the UI:

```powershell
ssh-keygen -t rsa 
(cat ~\.ssh\id_rsa.pub)|set-clipboard
```

#### Update or scale a node pool from the portal is disabled

Updating or scaling a node pool from the portal is unsupported in this preview release.

**Mitigation**:

Use CLI to update or scale a node pool.

```azurecli
az aksarc nodepool update
az aksarc nodepool scale
```

#### Scale limitation

In the current Azure Local disconnected operations scale envelope, running more than 20 workload clusters can affect control plane stability. Under sustained load, the disconnected operations control plane might become less responsive over time, which can impact manageability and reliability at higher cluster counts.

**Mitigation**:

Until the supported scale range is expanded, limit the number of workload clusters to 20 or fewer to maintain stable and reliable disconnected operations.

#### Kubernetes cluster list empty under Azure Local (Kubernetes clusters)

When you navigate to Azure Local and click **Kubernetes clusters**, you might see an empty list of clusters.

**Mitigation**:

Go to **Kubernetes** > **Azure Arc** in the left menu or use the search bar. Your clusters should appear in the list.

#### Save Kubernetes service notification stuck

After you update to a newer version of Kubernetes, you might see a stuck notification that says, `Save Kubernetes service`.

**Mitigation**:

Go to the **Cluster View** page and refresh it. Check whether the state shows upgrading or completed. If the update completed successfully, you can ignore the notification.

#### Activity log shows authentication issue

Ignore the portal warning in this release.

#### Microsoft Entra authentication with Kubernetes RBAC fails

When attempting to create a Kubernetes cluster with Entra authentication, you encounter an error.

Only local accounts with Kubernetes RBAC are supported in this preview release.

#### Azure Arc extensions

When you go to extensions on an AKS cluster, the **Add** button is disabled and no extensions appear.

Azure Arc extensions aren't supported in this preview release.

#### AKS resource shows on portal after deletion

After you delete an AKS cluster from the portal, the resource keeps showing.

**Mitigation**:

Use CLI to delete and clean up the cluster. Run this command:

```azurecli
az aksarc delete
```

#### Restart a node or the control plane VM

After you restart a node or the control plane VM, the system might take up to an hour to become fully ready. If you notice issues with the local portal, missing resources, or failed deployments, check the appliance health by using the **OperationsModule** to confirm that all services are fully converged.

### Subscriptions

#### Operator creates subscription

After you create a new subscription as an operator, the subscription appears in the list as non-clickable and displays ***no access*** for the owner.

**Mitigation**:

Refresh your browser window.

#### Operator subscriptions view (timeout)

If you're signed in as an operator, you might see a timeout screen and be unable to view, list, or create subscriptions.

**Cause**:

This issue happens when a subscription owner is deleted or isn't synced from the source identity system to the local control plane. When you try to view subscriptions, the process fails because the owner's identity isn't available.

**Mitigation**:

If the portal doesn't work, use Azure CLI or REST API to create and list subscriptions. To assign a different owner, use the REST API and enter the `subscriptionOwnerId` parameter when you create the subscription.

### Azure CLI

#### Manage clouds

If you use uppercase letters in the cloud name when you use the `az cloud` commands, such as `az cloud register`, `az cloud show`, or `az cloud set`, you might encounter issues.

**Mitigation**:

Use only lowercase letters for cloud names in `az cloud` subcommands, such as `register`, `show`, or `set`.

#### Create subscriptions

Azure CLI doesn't support providing `subscriptionOwnerId` for new subscriptions. This limitation means the operator is the default owner of newly created subscriptions without a way to change the owner.

**Mitigation**:

Use `az rest` to create subscriptions with a different owner if you need to automate the process with a different owner.

### Azure portal

#### Sign out fails

When you select **Signout**, the request doesn't work.

**Mitigation**:

Close your browser, and then go to the portal URL.

### Azure Resource Manager

#### Template specs

Template specs aren't supported. Deployments that use ARM templates with template specs fail.

### Unsupported scenarios

The following scenarios aren't supported:

- non-Azure Local VMs
- non-AKS clusters

If you test these scenarios, these systems must trust your custom CA and you need to pass `-custom-ca-cert` when Arc-enabling them.

## Related content

- [Disconnected operations for Azure Local](./disconnected-operations-overview.md).

::: moniker-end
