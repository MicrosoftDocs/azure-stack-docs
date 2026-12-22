---
title: Deploy Disconnected Operations for Azure Local 
description: Learn how to deploy disconnected operations for Azure Local in your datacenter 
ms.topic: how-to
author: scompton1045
ms.author: scompton
ms.date: 12/16/2026
ms.reviewer: haraldfianbakken
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Deploy disconnected operations for Azure Local and the management cluster

::: moniker range=">=azloc-2602"

This article explains how to deploy disconnected operations for Azure Local in your datacenter. This step is key to deploy and operate Azure Local without any outbound network connection. After you deploy the management cluster (control plane), you deploy your first Azure Local instance.

## Key considerations

When deploying disconnected operations and creating your management instance, consider the following key points:

- The network configuration and names you enter in the portal should be consistent with your setup and the previously created switches.
- Virtual deployments aren't supported. You must have physical machines.
- If you require VLAN on the control plane appliance you need to make sure to set that up using Set-VMNetworkAdapterIsolation -ManagementOS .
- You need at least three machines to support disconnected operations. You can use up to 16 machines for the management instance.
- The deployment of the Azure Local cluster can take several hours.
- The local control plane can experience periods of downtime during node reboots and updates.
- During the creation of the cluster, the process creates a thinly provisioned 2-TB infrastructure volume for disconnected operations. Don't tamper with or delete the infrastructure volumes created during the deployment process.
- When you create the Azure Local instance, the process moves the disconnected operations VM appliance to cluster storage and converts it to a clustered VM.

## Prerequisites

| Requirements | Details |
| ---------------------------- | -------------- |
| Hardware | [Plan and understand the hardware](disconnected-operations-overview.md#eligibility-criteria) |
| Identity | [Plan and understand the identity](disconnected-operations-identity.md) |
| Networking | [Plan and understand the networking](disconnected-operations-network.md) |
| Public key infrastructure | [Plan and understand the public key infrastructure (PKI)](disconnected-operations-pki.md) |
| Prepare Azure Local nodes | [Prepare Azure Local for disconnected operations](disconnected-operations-prepare.md) |
| Acquire disconnected operations | [Acquire disconnected operations for Azure Local](disconnected-operations-acquire.md) |

For more information, see [Azure Local disconnected operations overview](disconnected-operations-overview.md).

For information on known issues with disconnected operations for Azure Local, see [Known issues for disconnected operations](disconnected-operations-known-issues.md).

## Checklist for deploying disconnected operations

Before you deploy Azure Local with disconnected operations, you need the following:

- Network plan:
  - IP pool, ingress IP, fully qualified domain name (FQDN), domain name system (DNS), and gateway (GW).
- DNS server to resolve IP to FQDN names.
- Local credentials for Azure Local machines.
- Active directory credentials for Azure Local deployment.
- [Active directory OU and networking requirements](../deploy/deployment-prerequisites.md).
- [Local credentials and AD credentials to meet minimum password complexity](../deploy/deployment-prerequisites.md).
- [Active directory prepared for Azure Local deployment](../deploy/deployment-prep-active-directory.md).
- Certificates to secure ingress endpoints (23 certificates) and the public key (root) used to create these certificates.
- Certificates to secure the management endpoint (two certificates).
- Credentials and parameters to integrate with identity provider:
  - Active Directory Federations Services (ADFS) application, credentials, server details, and certificate chain details for certificates used in identity configuration.
- Disconnected operations deployment files (manifest and appliance).
- The Azure Local composite ISO.
- Firmware/device drivers from OEM.

## Deployment sequence  

Deploy Azure Local with disconnected operations on premier hardware stock keeping units (SKUs). For more information, see [Azure Local Catalog](https://azurelocalsolutions.azure.microsoft.com/).

You deploy and configure Azure Local with disconnected operations in multiple steps. The following image shows the overall journey, including post-deployment.

:::image type="content" source="./media/disconnected-operations/deployment/deployment-journey.png" alt-text="Screenshot of the deployment flow for disconnected operations in Azure Local." lightbox=" ./media/disconnected-operations/deployment/deployment-journey.png":::

Here's a brief overview of the tools and processes you use during the deployment. You'll need access to Azure Local nodes (OS or host) for the first phases of the deployment.

1. Use the existing tools and processes to install and configure the OS. You need local admin access on all Azure Local nodes.
1. Run PowerShell and the Operations module on the first machine (sorted by node name like `seed node`). You must have local admin access.
1. Use the local Azure portal, Azure PowerShell, or Azure CLI. You don't need physical node access, but you do need Azure Role-Based Access Control (RBAC) with the **Owner role**.
1. Use the local Azure portal, Azure PowerShell, or Azure CLI. You don't need physical node access, but you do need Azure RBAC with the **Operator role**.

## Deploy disconnected operations (control plane)

Deploy disconnected operations on the first machine (seed node). Before deploying the control plane, complete the following steps on every node in your management cluster. For more information, see [Prepare Azure Local machines](./disconnected-operations-prepare.md#prepare-azure-local-machines).

To prepare the first machine for the disconnected operations appliance, follow these steps:

1. Modify your path to correct location. If you initialized a data disk or are using a different path than C: modify the `$applianceConfigBasePath`.

    Here's an example:

    ```powershell
    $applianceConfigBasePath = 'C:\AzureLocalDisconnectedOperations'
    ```

1. Copy the disconnected operations installation files (appliance zip, vhdx, and manifest) to the first machine. Save these files into the base folder you created earlier. 

    ```powershell  
    Copy-Item \\fileserver\share\azurelocalfiles\* $applianceConfigBasePath    
    ```  

1. Verify that you have these files in your base folder using the following command:

    - AzureLocal.DisconnectedOperations.zip
    - AzureLocal.DisconnectedOperations.manifest
    - ArcA_LocalData_A.vhdx
    - ArcA_SharedData_A.vhdx
    - OSAndDocker_A.vhdx
    - ArcA_SharedData_ACSTable_A.vhdx
    - ArcA_SharedData_ACSBlob_A.vhdx
    - ThirdPartyNotices.txt

   ```powershell  
   Get-ChildItem $applianceConfigBasePath  
   ```  

1. Extract the zip file in the same folder:  

    ```powershell  
    Expand-Archive "$($applianceConfigBasePath)\AzureLocal.DisconnectedOperations.zip" -DestinationPath $applianceConfigBasePath  
    ```  

1. Verify that you have these files using the following command:

    - OperationsModule (PowerShell module for installation)
    - AzureLocal.DisconnectedOperations.manifest
    - AzureLocal.DisconnectedOperations.zip 
    - manifest.xml
    - IRVM.zip
    - ArcA_LocalData_A.vhdx
    - ArcA_SharedData_A.vhdx
    - ArcA_SharedData_ACSBlob_A.vhdx
    - ArcA_SharedData_ACSTable_A.vhdx
    - OSAndDocker_A.vhdx
    - Storage.json

   ```powershell  
   Get-ChildItem $applianceConfigBasePath   
   ```  

   > [!NOTE]  
   > At this point, remove the `AzureLocal.DisconnectedOperations.zip` file to save some space.

1. Copy the certificates root directory. Save these files into the base folder you created earlier.  

    ```powershell  
    $certsPath = "$($applianceConfigBasePath)\certs"  
    Copy-Item \\fileserver\share\azurelocalcerts $certspath -recurse  
    ```

1. Verify the certificates, public key, and management endpoint. You should have two folders: `ManagementEndpointsCerts` and `IngressEndpointsCerts` and at least 24 certificates.

    ```powershell  
    Get-ChildItem $certsPath 
    Get-ChildItem $certsPath -recurse -filter *.pfx  
    ```  

1. Import the **Operations module**. Run the command as an administrator using PowerShell. Modify the path to match your folder structure.

    ```powershell  
    Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force    

    $mgmntCertFolderPath = "$certspath\ManagementEndpointsCerts"  
    $ingressCertFolderPath = "$certspath\IngressEndpointsCerts"  
    ```

## Initialize the parameters

Populate the required parameters based on your deployment planning. Modify the examples to match your configuration.

1. Populate the management network configuration object.

    ```powershell  
    $CertPassword = "retracted"|ConvertTo-Securestring -AsPlainText -Force  
    $ManagementIngressIpAddress = "192.168.50.100"  
    $ManagementNICPrefixLength = 24  
    $mgmtNetworkConfigParams = @{  
        ManagementIpAddress = $ManagementIngressIpAddress  
        ManagementIpv4PrefixLength = $ManagementNICPrefixLength  
        TlsCertificatePath = "$mgmntCertFolderPath\ManagementEndpointSsl.pfx"  
        TlsCertificatePassword = $CertPassword  
        ClientCertificatePath = "$mgmntCertFolderPath\ManagementEndpointClientAuth.pfx"  
        ClientCertificatePassword = $CertPassword  
    }  
    $managementNetworkConfiguration = New-ApplianceManagementNetworkConfiguration @mgmtNetworkConfigParams  
    ```  

    > [!NOTE]  
    > The password for the certificates must be in the secure string format. For certificates pertaining to the management endpoint, see [PKI for disconnected operations](disconnected-operations-pki.md).

1. Populate the ingress network configuration object.

    ```powershell  
    $azureLocalDns = "192.168.200.150"  
    $NodeGw = "192.168.200.1"  
    $IngressIpAddress = "192.168.200.115"  
    $NICPrefixLength= 24  
    $ingressNetworkConfigurationParams = @{  
        DnsServer = $azureLocalDns  
        IngressNetworkGateway = $NodeGw  
        IngressIpAddress = $IngressIpAddress  
        IngressNetworkPrefixLength = $NICPrefixLength  
        ExternalDomainSuffix = "aldo.cloud.private"
    }  
    $ingressNetworkConfiguration = New-ApplianceIngressNetworkConfiguration @ingressNetworkConfigurationParams  
    ```  

    For network configuration details, see [Networking for disconnected operations](disconnected-operations-network.md).

1. Populate the identity configuration object.

    ```powershell  
    $oidcCertChain = Get-CertificateChainFromEndpoint -requestUri 'https://adfs.azurestack.local/adfs'        
    # Omitted this step if you don't have LDAPS.

    $ldapsCertChain = Get-CertificateChainFromEndpoint -requestUri 'https://dc01.azurestack.local'
    
    # LDAPS default port (Non secure default = 3268)
    $ldapPort = 3269
    $ldapPassword = 'RETRACTED'|ConvertTo-SecureString -AsPlainText -Force
    
    # Populate params with LDAPS enabled.
    $identityParams = @{  
        Authority = "https://adfs.azurestack.local/adfs"  
        ClientId = "<ClientId>"  
        RootOperatorUserPrincipalName = "operator@azurestack.local"  
        LdapServer = "adfs.azurestack.local"  
        LdapPort = $ldapPort 
        LdapCredential = New-Object PSCredential -ArgumentList @("ldap", $ldapPassword)  
        SyncGroupIdentifier = "<SynGroupIdentifier>"     
        OidcCertChainInfo = $oidcCertChain
        LdapsCertChainInfo = $ldapsCertChain             
    }  
    $identityConfiguration = New-ApplianceExternalIdentityConfiguration @identityParams  
    ```  

    > [!NOTE]  
    > - `LdapsCertChainInfo` and `OidcCertChain` can be omitted completely for debugging or demo purposes. For information on how to get LdapsCertChainInfo and OidcCertChainInfo, see [PKI for disconnected operations](disconnected-operations-pki.md).
    >
    > There's an issue with the `Get-CertificateChainFromEndpoint` not being exported as intended. Use the steps in [Known issues for disconnected operations for Azure Local](disconnected-operations-known-issues.md) to mitigate this issue.

    For more information, see [Identity for disconnected operations](disconnected-operations-identity.md).  

1. Populate the external certificates configuration object.

    ```powershell  
    $ingressCertPassword = "retracted"|ConvertTo-Securestring -AsPlainText -Force  
    $certsParams = @{  
        certificatesFolder = $ingressCertFolderPath  
        certificatePassword = $ingressCertPassword  
    }  
    $CertificatesConfiguration = New-ApplianceCertificatesConfiguration @certsParams  
    ```  

    For more information, see [PKI for disconnected operations](disconnected-operations-pki.md).

## Install and configure the appliance  

To install and configure the appliance on the first machine, use the following command. Point the `AzureLocalInstallationFile` to a path that contains the **IRVM01.zip**.

```powershell
# If you want to fully automate the install - you can bypass the bitlocker prompt by updating this to true
$env:BypassBitlockerRecoveryKeysPrompt = $false; 
$networkIntentName = 'ManagementComputeStorage'
$TimeServers = "Your reliable NTP source" 
$azureLocalInstallationFile = "$($applianceConfigBasePath)"  
$applianceManifestJsonPath = Join-Path $applianceConfigBasePath AzureLocal.DisconnectedOperations.manifest.json

$installAzureLocalParams = @{  
    Path = $azureLocalInstallationFile  
    IngressNetworkConfiguration = $ingressNetworkConfiguration  
    ManagementNetworkConfiguration = $managementNetworkConfiguration  
    IngressSwitchName = "ConvergedSwitch($networkIntentName)"  
    ManagementSwitchName = "ConvergedSwitch($networkIntentName)"  
    ApplianceManifestFile = $applianceManifestJsonPath  
    IdentityConfiguration = $identityConfiguration  
    CertificatesConfiguration = $CertificatesConfiguration 
    ExternalTimeServers = $TimeServers  
}  

Install-Appliance @installAzureLocalParams -disconnectMachineDeploy -Verbose  

# Note: If you're deploying the appliance with limited connectivity, you can omit the flag -disconnectMachineDeploy.
```

> [!NOTE]
> Install the appliance on the first machine to ensure Azure Local deploys correctly. The setup takes a few hours and must finish successfully before you move on. Once it’s complete, you have a local control plane running in your datacenter.
>
> If the installation fails because of incorrect network, identity, or observability settings, update the configuration object and run the `Install-appliance` command again.
>
> You can also specify the -clean switch to start installation from scratch. This switch resets any existing installation state and starts from the beginning
>


## Configure observability for diagnostics and support

We recommend that you configure observability to get system-generated logs for your first deployment. This doesn't apply if you're planning to run air-gapped, as system-generated logs and diagnostics require connectivity.

The Azure resources needed:

- A resource group in Azure used for the appliance.
- A Service Principal Name (SPN) with contributor rights on the resource group.

To configure observability, follow these steps:

1. On a computer with Azure CLI (or using the Azure Cloud Shell in Azure portal) create the SPN. Run the following script:

    ```azurecli
    $resourcegroup = 'azure-disconnectedoperations'
    $appname = 'azlocalobsapp'
    az login
    $g = (az group create -n $resourcegroup -l eastus)|ConvertFrom-Json
    az ad sp create-for-rbac -n $appname --role Owner --scopes $g.id
    
    # Get the Subscription ID
    $j = (az account list | ConvertFrom-Json) | Where-object {$_.IsDefault}
    
    # SubscriptionID:
    $j.id
    ```

    Here's an example output:

    ```json
    {
      "appId": "<AppId>",
      "displayName": "azlocalobsapp",
      "password": "<RETRACTED>",
      "tenant": "<RETRACTED>"
    }
    <subscriptionID>
    ```

1. Set the observability configuration. Modify to match your environment details:

    ```powershell
    $observabilityConfiguration = New-ApplianceObservabilityConfiguration -ResourceGroupName "azure-disconnectedoperations" `
      -TenantId "<TenantID>" `
      -Location "<Location>" `
      -SubscriptionId "<SubscriptionId>" `
      -ServicePrincipalId "<AppId>" `
      -ServicePrincipalSecret ("<Password>" | ConvertTo-SecureString -AsPlainText -Force)

    Set-ApplianceObservabilityConfiguration -ObservabilityConfiguration $observabilityConfiguration
    ```

1. Verify that observability is configured:

    ```powershell
    Get-ApplianceObservabilityConfiguration
    ```

## Add the Azure Local disconnected operations environment to the nodes

In order for the nodes to understand your private cloud environment, you must add the local environment. This is required for bootstrapping the Azure Local nodes later to the control plane.

On each node, run the following from PowerShell:
 
1. `Add-AzLocalEnvironment -ArmEndpoint "https://armmanagement.$($applianceFQDN)"`
1. Use `Get-AzEnvironment` to verify that the cloud endpoint was added. Check for a row labeled **Azure.local**.

> [!NOTE]
> This defaults to the built-in directoryTenantId and endpoints. For more information, use  `Get-Help Add-AzLocalEnvironment`

For environments prior to version 2607, use the legacy `Add-AzEnvironment` approach described in the following section.

```powershell
# Legacy approach from prior to 2607 adding a private cloud environment
$applianceCloudName = "azure.local"
$applianceFQDN = "aldo.cloud.private"

$AdminManagementEndPointUri = "https://armmanagement.$($applianceFQDN)/"
$DirectoryTenantId = "98b8267d-e97f-426e-8b3f-7956511fd63f"

#Retrieve disconnected operations endpoints

$armMetadataEndpoint = $AdminManagementEndPointUri.ToString().TrimEnd('/') + "/metadata/endpoints?api-version=2015-01-01"

$endpoints = Invoke-RestMethod -Method Get -Uri $armMetadataEndpoint -ErrorAction Stop

$azEnvironment = Add-AzEnvironment `
-Name $applianceCloudName `
-ActiveDirectoryEndpoint ($endpoints.authentication.loginEndpoint.TrimEnd('/') + "/") `
-ActiveDirectoryServiceEndpointResourceId $endpoints.authentication.audiences[0] `
-ResourceManagerEndpoint $AdminManagementEndPointUri.ToString() `
-GalleryEndpoint $endpoints.galleryEndpoint `
-MicrosoftGraphEndpointResourceId $endpoints.graphEndpoint `
-MicrosoftGraphUrl $endpoints.graphEndpoint `
-AdTenant $DirectoryTenantId `
-GraphEndpoint $endpoints.graphEndpoint `
-GraphAudience $endpoints.graphEndpoint `
-EnableAdfsAuthentication:($endpoints.authentication.loginEndpoint.TrimEnd("/").EndsWith("/adfs",[System.StringComparison]::OrdinalIgnoreCase)) 


# Verify that you can connect to the ARM endpoint (example showing device authentication)
Connect-AzAccount -EnvironmentName $applianceCloudName -UseDeviceAuthentication
```

## Subscription placement for the dedicated management cluster

We require deploying a fully dedicated management cluster. The recommended practice is to place your management cluster in the operator subscription. This will help you restrict and isolate the control plane from workloads and you can restrict workloads from being created on the same cluster as other tenants. 

Keeping the control plane separated from the workloads provides a clear separation of concerns. 

Ensure you limit access to the operator subscription to only required personnel.

## Register required resource providers

Make sure you register the required resource providers before deployment. 

Here's an example of how to automate the resource providers registration from Azure PowerShell. 


> [!NOTE]
> **Run this script on a client machine, not on the Azure Local nodes**. If you run it on an Azure Local node, verify the `Az.Resources` version to avoid deployment conflicts.

```powershell
$applianceCloudName = "azure.local"
$subscriptionName = "Operator subscription"

<# Use this block only when running this script from an Azure Local node. Check whether Az.Resources 8.1.1 is installed and install it if needed (2603).
$requiredModule = "Az.Resources"
$requiredVersion = "8.1.1"
$installedModule = Get-InstalledModule -Name $requiredModule -ErrorAction SilentlyContinue

# If operating air-gaped, you need to download and copy this module manually
if (-not $installedModule -or $installedModule.Version -lt $requiredVersion) {
     Write-Host "Installing $requiredModule version $requiredVersion..."
     Install-Module -Name $requiredModule -RequiredVersion $requiredVersion -Force
     Write-Information "Make sure Az.Resources is the correct version if you are running this script on an Azure Local node rather than a client"
}#>

# Register resource providers
# Connect to the ARM endpointusing device authentication
Connect-AzAccount -EnvironmentName $applianceCloudName -UseDeviceAuthentication
Write-Host "Selecting a different subscription than the operator subscription.."
$subscription = Get-AzSubscription -SubscriptionName $subscriptionName

# Set the context to that subscription
Set-AzContext -SubscriptionId $subscription.Id

Register-AzResourceProvider -ProviderNamespace  "Microsoft.EdgeArtifact"
Register-AzResourceProvider -ProviderNamespace "Microsoft.HybridCompute" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.GuestConfiguration" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.HybridConnectivity" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.AzureStackHCI" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.Kubernetes" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.KubernetesConfiguration" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.ExtendedLocation" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.ResourceConnector" 
Register-AzResourceProvider -ProviderNamespace "Microsoft.HybridContainerService"

# Not required on disconnected operations
# Register-AzResourceProvider -ProviderNamespace "Microsoft.Attestation"
# Register-AzResourceProvider -ProviderNamespace "Microsoft.Storage"
# Register-AzResourceProvider -ProviderNamespace "Microsoft.Insights"

# Required for automating Key Vault creation, not for Azure Local.
Register-AzResourceProvider -ProviderNamespace "Microsoft.KeyVault"

```

Wait until all resource providers are in the state **Registered**.

To list all resource providers and their statuses, run the following command.

```powershell  
Get-AzResourceProvider | Format-Table
```

> [!NOTE]
> To register or view resource provider statuses in the local portal, go to your Subscription, expand Settings, and select Resource providers.

## Deploy Azure Local to form the management cluster

You now have a control plane deployed and configured, a subscription and resource group created for your Azure Local deployment, and (optionally) an SPN created to use for deployment automation.

Verify the deployment before creating local Azure resources.

1. Sign in with the root operator you defined during the deployment, or use a subscription owner account.
1. From a client with network access to your Ingress IP, open your browser and go to `https://portal.<FQDN>`. Replace `<FQDN>` with your domain name.
    - You're redirected to your identity provider to sign in.
1. Sign in to your identity provider with the credentials you configured during deployment.
    - You should see Azure portal running in your network.
1. Check that a subscription exists for your Azure Local infrastructure (for example, Operator subscription).
1. Check that required resource providers are registered in the subscription.
1. Check that a resource group exists for your Azure Local infrastructure (for example, azurelocal-disconnected-operations).

> [!NOTE]  
> The management cluster doesn't support AD-less deployments. 

### Initialize each Azure Local node

To initialize each node, run this PowerShell script. Modify the variables necessary to match your environment details:

| Azure Local disconnected operations | Target solution version |
| --- | --- |
| 2611 | 12.2611.1004.10 |
| 2610 | 12.2610.1004.41 |
| 2609 | 12.2609.1003.7 |
| 2608 | 12.2608.1003.9 |
| 2607 | 12.2607.1003.73 |
| 2606 | 12.2606.1003.205 |
| 2605 | 12.2605.1003.1003 |
| 2604 | 12.2604.1003.1005 |

::: moniker-end

::: moniker range=">=azloc-2602"

> [!NOTE]
> If your machines come preinstalled with an OEM image, follow the steps in [updating the azure local image during bootstrap](#updating-the-azure-local-image-during-bootstrap).

::: moniker-end

::: moniker range=">=azloc-2602"

```powershell
$resourcegroup = 'azurelocal-management-cluster' 
$applianceCloudName = "azure.local"
$applianceConfigBasePath = "C:\AzureLocalDisconnectedOperations\"
$applianceFQDN = "aldo.cloud.private"
$subscriptionName = "Operator subscription"
$targetSolutionVersion = '12.2604.1003.1005' 

Connect-AzAccount -EnvironmentName $applianceCloudName -UseDeviceAuthentication
Write-Host "Ensuring you are using operator subscription for the management cluster.."
$subscription = Get-AzSubscription -SubscriptionName $subscriptionName

# Set the context to that subscription
Set-AzContext -SubscriptionId $subscription.Id

$armTokenResponse = Get-AzAccessToken -ResourceUrl "https://armmanagement.$($applianceFQDN)"

# $ArmAccessToken = $armTokenResponse.Token
# Convert token to string for use in initialization
# Workaround needed for Az.Accounts 5.0.4
$ArmAccessToken = [System.Net.NetworkCredential]::new("", $armTokenResponse.Token).Password

# Bootstrap each node
Invoke-AzStackHciArcInitialization -SubscriptionID $subscription.Id -TenantID $subscription.TenantId -ResourceGroup $resourceGroup -Cloud $applianceCloudName -Region "Autonomous" -CloudFqdn $applianceFQDN -ArmAccessToken $ArmAccessToken -TargetSolutionVersion $targetSolutionVersion
# If bootstrap fails or timesouts after 45:00:00 - see known-issues with CRL. 
```

> [!NOTE]
> Ensure that you run initialization on the first machine before moving on to other nodes. 
>
> Nodes appear in the local portal shortly after you run the steps, and the extensions appear on the nodes a few minutes after installation.  
>
> You can also use the [Configurator App](../deploy/deployment-without-azure-arc-gateway.md?tabs=app&pivots=register-proxy) to initialize each node.
>  Ensure that the `TargetSolutionVersion` parameter is set to the correct solution version used for the deployment.

::: moniker-end

::: moniker range=">=azloc-2602"

## Updating the Azure Local image during bootstrap

### Prerequisites
- Install the latest supported platform extension pack for the Azure Local platform on disconnected operations.
- Download the platform package by using the following script or by downloading the correct **CombinedSolutionBundle** through [offline update](../update/import-discover-updates-offline-23h2.md) and extracting the platform package.
- Use the following URL to download the Solution Update bundle directly from the disconnected operations endpoint.

    ```powershell
    $release = '2611' # Replace this with latest version you are looking for.
    $fqdn = 'aldo.cloud.private'
    $workingDir = 'C:\zerodayupdate'   # change to your preferred folder

    $uri = "https://edgeartifacts.blob.$($fqdn)/clouddeployment/Download-SolutionUpdate_$release.ps1"
    # Make sure the working directory exists
    New-Item -Path $workingDir -ItemType Directory -Force | Out-Null
    # --- Download the script locally ---
    $scriptPath = Join-Path $env:TEMP "Download-SolutionUpdate_$release.ps1"
    Invoke-WebRequest -Uri $uri -OutFile $scriptPath -UseBasicParsing

    # --- Remove the "downloaded from internet" block ---
    Unblock-File -Path $scriptPath

    # run script to download 
    & $scriptPath -ALDO_FQDN $fqdn -WorkingDirectory $workingDir
    ```

- *Alternatively, copy the platform ZIP from the download Solution Update folder to a local directory on every Azure Local cluster node.

### Update the bootstrap service

If you're using an OEM image prior to 2610, update the bootstrap service. ***Skip this section if you're using an image build with 2610 or newer.***

1. [Download the bootstrap package](https://aka.ms/BootstrapBundle) on a connected machine.

1. Copy and extract the **BootstrapBundle.zip** file. This bundle includes:

    - **Update-BootstrapService.ps1**. Signed update script.

    - **Microsoft.Azure.Edge.Bootstrap.Setup.Official.release.10.3342.1.3008.nupkg**. Bootstrap NuGet package.

1. Copy both files to each Azure Local node. For example, copy them to **C:\packages**.

1. On each node, run the bootstrap update script and verify that the bootstrap service updated successfully.

    ```powershell
    # Run the bootstrap update script on the node
    C:\packages\Update-BootstrapService.ps1 -NugetPath "C:\packages\Microsoft.Azure.Edge.Bootstrap.Setup.Official.release.10.3342.1.3008.nupkg"
    ```

    :::image type="content" source="./media/disconnected-operations-deploy/boot-strap-service-update.png" alt-text="Screenshot showing the bootstrap service update." lightbox=" ./media/disconnected-operations-deploy/boot-strap-service-update.png":::

1. Stop the bootstrap service.

    ```powershell
    stop-service *bootstrap*
    ```

1. Verify services are stopped.

    ```powershell
    Get-Service *bootstrap*
    ```

1. Modify the bootstrap configuration file.

    Edit the following file: `C:\Windows\System32\Bootstrap\content_10.3342.1.3008\Microsoft.Azure.Edge.Bootstrap.ManagementService\windows.mae.config.json`.

    - Locate the line saying:  `"EnableNodeAddValidation": true`.
    - Modify the line to : `"EnableNodeAddValidation": false`.
    - Save the file.

1. Start the bootstrap service.

    ```powershell
    start-service *bootstrap*
    ```

1. Verify services are running.

    ```powershell
    Get-Service *bootstrap*
    ```

### Initialize Azure Arc
1. Copy **Platform.zip** that you downloaded earlier to a directory such as **C:\zerodayupdate** on each node. Use a name for the zip file that includes the version. For example, **Platform.12.2606.0.3008.zip**.

1. On each node, run the `Invoke-AzStackHciArcInitialization` command:
    
    ```powershell
    $targetSolutionVersion = '12.2606.1003.205'     
    $localPlatformPath = "C:\zerodayupdate\Platform.12.2606.0.3008.zip"
    # Initialize Azure Arc with ALDO-specific parameters
      Invoke-AzStackHciArcInitialization
      -TenantId $Tenant
	  -SubscriptionID $Subscription
	  -ResourceGroup $RG
	  -Region $Region
    # cloud must be set to `Azure.local` for disconnected operations
      -Cloud "Azure.local" 
      -TargetSolutionVersion $targetSolutionVersion
      -LocalPlatformPackagePath $localPlatformPath
	```

    > [!IMPORTANT]
    > Set the **Cloud** parameter to `Azure.local`. Any other value causes the node to attempt registration with the public Azure cloud, which fails in a disconnected environment.
    > Ensure the **TargetSolutionVersion** matches your disconnected operations appliance version. Mismatched versions cause deployment failures.

    :::image type="content" source="./media/disconnected-operations-deploy/arc-initialization-zero-update.png" alt-text="Screenshot showing Arc initialization." lightbox=" ./media/disconnected-operations-deploy/arc-initialization-zero-update.png":::

1. Wait for the initialization to complete. This process might take up to 30-60 minutes.

1. Run the following command on the seed node and wait until the appliance is healthy:

    ```powershell
    Get-ApplianceHealthState
    ```

1. Run `Invoke-AzStackHciArcInitialization` again on each node.

::: moniker-end

::: moniker range=">=azloc-2602"

## Pre-create Azure Key Vault

Create the Azure Key Vault before you deploy Azure Local to avoid long deployment delays caused by a known issue.

For a code example, see [Known issues](./disconnected-operations-known-issues.md).

After you create the Key Vault, wait 5 minutes before you continue with the next portal deployment step.

## Review Azure Local update platform extension packs

In some cases - there might be security fixes or hotfixes to Azure Local that is shipped after the control plane monthly release. 
Always review if there are newer Azure Local updates available that should be installed prior to deploying Azure Local instances.

Follow these steps:
1. Access the Azure portal from a browser of your choice.
1. Navigate to your Azure Local disconnected operations instance
1. Navigate to Platform extension packs.
1. Look for the name 'azure-local-platform' and compatible with version matching your control plane version
1. Download the extension pack and install it by using the steps in [Manage platform extension packs for disconnected operations](../manage/disconnected-operations-platform-expansion-packs.md).

## Deploy the management cluster (first Azure Local instance)

With the control plane deployed and configured - you can complete the management cluster by deploying Azure Local using your local control plane.

Follow these steps to create an Azure Local instance (cluster):

1. Access the local portal from a browser of your choice.
1. Go to `portal.FQDN`. For example, `https://portal.aldo.cloud.private`.
1. Select your nodes and complete the deployment steps outlined in [Deploy Azure Local using the Azure portal](../deploy/deploy-via-portal.md).  

> [!NOTE]
> If you create Azure Key Vault during deployment, wait about 5 minutes for RBAC permissions to take effect.
>
> If you see a validation error, it’s a known issue. Permissions might still be propagating. Wait a bit, refresh your browser, and redeploy the cluster.

## Tasks after deploying disconnected operations

Perform the following tasks after deploying Azure Local with disconnected operations:

1. **Back up the BitLocker keys (do not skip this step)**. During deployment, the appliance is encrypted. Without the recovery keys for the volumes, you can't recover and restore the appliance. For more information, see [Understand security controls with disconnected operations on Azure Local](disconnected-operations-security.md).
1. **Assign extra operators**. You can assign one or more operators by navigating to **Operator subscriptions**. Assign the **contributor** role at the subscription level.
1. [Export the host guardian service certificates](disconnected-operations-security.md) and back up the folder you export them to on an external share or drive.
1. [Register the management cluster](disconnected-operations-registration.md)
1. **Lock down the management cluster**. Restrict operators from deploying workloads on the management cluster. Limit operator access to a select few and enforce this restriction using Azure Policy to block workloads on the cluster resource. 
1. Clean up disks. If data disks were used during the bootstrap process, ensure they are removed.

> [!NOTE]
> Do not skip these steps. Consider this as a deployment completion checklist. These steps are critical in order to be able to recover in case of disasters, receive support and to stay compliant.

## Deploy workload clusters

To deploy standard Azure Local instances as workload clusters, follow the same steps used for the management cluster.

### Deploy a rack aware cluster

Starting with the version 2604 release, you can deploy an Azure Local rack aware cluster in Azure Local disconnected operations.

A file share witness is required for deploying a rack aware cluster in Azure Local disconnected operations. The file share must be a local file share and hosted on a Windows server joined to the same Active Directory forest as the cluster.

Before starting the deployment, complete the following prerequisites:

- [Add the Azure Local disconnected operations environment to the nodes](/azure/azure-local/manage/disconnected-operations-deploy) 

- [Initialize each Azure Local node](/azure/azure-local/manage/disconnected-operations-deploy) 

- Import the root certificate public key onto each node. Refer to steps 8 to 10 of [Prepare Azure Local for disconnected deployments](/azure/azure-local/manage/disconnected-operations-prepare). 

To deploy a rack aware cluster, use the following ARM template: **[create-cluster-rac-enabled-disconnected](https://github.com/Azure/azure-quickstart-templates/tree/master/quickstarts/microsoft.azurestackhci/create-cluster-rac-enabled-disconnected)**. 

 For an example that shows the format of various inputs, such as ArcNodeResourceID, see parameter JSON file [azuredeploy.parameters.json](https://github.com/Azure/azure-quickstart-templates/blob/master/quickstarts/microsoft.azurestackhci/create-cluster-rac-enabled-disconnected/azuredeploy.parameters.json). For a detailed description of parameters defined in these files, see [ARM template parameters reference](/azure/azure-local/deploy/rack-aware-cluster-deployment-via-template?tabs=azure-powershell). 

> [!IMPORTANT]
> - Ensure that all parameters in the JSON file are filled out.  
> - Replace any placeholder values such as [""] with actual data. These placeholders indicate that the parameter expects an array structure.  
> - If required values are missing or incorrectly formatted, the validation fails.

#### Example rack aware cluster configuration

The following example deploys a four-node rack aware cluster with two nodes in each rack:

- **node1** and **node2** are physically located in the same rack (**Zone1**). 

- **node3** and **node4** are located in a different rack (**Zone2**).  

In addition to all standard deployment parameters, configure the following parameters for rack aware deployment.

**Arc node resource IDs**


```json
"arcNodeResourceIds": {
"value": [
"/subscriptions/<SubscriptionID>/resourceGroups/<ResourceGroupName>/providers/Microsoft.HybridCompute/machines/node1",
"/subscriptions/<SubscriptionID>/resourceGroups/<ResourceGroupName>/providers/Microsoft.HybridCompute/machines/node2",
"/subscriptions/<SubscriptionID>/resourceGroups/<ResourceGroupName>/providers/Microsoft.HybridCompute/machines/node3",
"/subscriptions/<SubscriptionID>/resourceGroups/<ResourceGroupName>/providers/Microsoft.HybridCompute/machines/node4"
]
}
```

**Cluster pattern and local availability zones** 

Set `clusterPattern` to **RackAware** and define a local availability zone for each rack. Assign nodes to zones based on their physical rack location. In this example, **node1** and **node2** are in **Zone1**, while **node3** and **node4** are in **Zone2**.


```json
"clusterPattern": {
"value": "RackAware"
},
"localAvailabilityZones": {
    "value": [
    {
        "localAvailabilityZoneName": "Zone1",
        "nodes": ["node1","node2"]  
    },
    {
        "localAvailabilityZoneName": "Zone2",
        "nodes": ["node3","node4"]
    }
    ]
}
```

**File share witness**

A rack aware cluster in Azure Local disconnected operations requires a file share witness. Set `witnessType` to **FileShare** and specify the UNC path to the file share.


```json
"witnessType": {
    "value": "FileShare"
},
"witnessPath": {
    "value": "witness_share_path"
}
```

**Network intent configuration** 

For rack aware clusters, the storage network intent must be a dedicated intent separate from management and compute traffic. Define two network intents:

- **ManagementCompute** — handles management and compute traffic on shared adapters.
- **Storage** — handles storage traffic on dedicated adapters.

Configure the storage VLAN IDs for each storage adapter. The default VLAN IDs (711 and 712) can be customized for your environment.


```json
"networkingType": {
    "value": "switchedMultiserverDeployment"
},
"networkingPattern": {
    "value" : "convergedManagementCompute"
},
"intentList" : {
    "value": [
        {
            "name": "ManagementCompute",
            "trafficType": [
                "Management",
                "Compute"
            ],
            "adapter": [
                "ethernet",
                "ethernet 2"
            ],
            "overridevirtualswitchConfiguration": false,
            "virtualswitchConfigurationoverrides": {
                "enableIov": "",
                "loadBalancingAlgorithm": ""
            },
            "overrideQosPolicy": false,
            "qosPolicyoverrides": {
                "priorityvalue8021Action_SMB": "",
                "priorityvalues8021Action_Cluster": "",
                "bandwidthPercentage_SMB": ""
            },
            "overrideAdapterProperty": false,
            "adapterPropertyoverrides": {
                "jumboPacket": "",
                "networkDirect": "",
                "networkDirectTechnology": ""
            }
        },
        {
            "name": "Storage",
            "trafficType": [
                    "Storage"
            ],
            "adapter": [
                "ethernet 3",
                "ethernet 4"
            ],
            "overridevirtualswitchConfiguration": false,
            "virtualswitchConfigurationoverrides": {
                "enableIov": "",
                "loadBalancingAlgorithm": ""
            },
            "overrideQosPolicy": false,
            "qosPolicyoverrides": {
                "priorityvalue8021Action_SMB": "",
                "priorityvalues8021Action_Cluster": "",
                "bandwidthPercentage_SMB": ""
            },
            "overrideAdapterProperty": false,
            "adapterPropertyoverrides": {
                "jumboPacket": "",
                "networkDirect": "",
                "networkDirectTechnology": ""
            }
      }
    ]
},
"storageNetworkList": {
    "value": [
        {
            "name": "Storage1Network",
            "networkAdapterName": "ethernet 3",
            "vlanId": "711"
        },
        {
            "name": "Storage2Network",
            "networkAdapterName": "ethernet 4",
            "vlanId": "712"
        }
    ]
}
```

## Appendix

### Lock down management cluster 

```powershell
$operatorSubscriptionId = 'a1b2c3d4-e5f6-7890-abcd-ef1234567890'
$resourceGroup = 'azurelocal-management-cluster'
$managementClusterLocationName = 'managementcluster-location'
$customLocationId = "/subscriptions/$($operatorSubscriptionId)/resourceGroups/$($resourceGroup)/providers/Microsoft.ExtendedLocation/customLocations/$($managementClusterLocationName)"
Import-Module "$applianceConfigBasePath\OperationsModule\AzureLocal.Orchestration.psm1" 
Set-ManagementClusterLock `
        -Enabled $true `
        -SubscriptionId $operatorSubscriptionId `
        -MgmtClusterCustomLocationId $customLocationId
```

### Clean up data disks used for bootstrap

```powershell
# ===============================
# Remove CSV and Return Space to Pool
# ===============================

$CsvName="Cluster Virtual Disk (InfraLocal_1)"
$VirtualDiskName ="InfraLocal_1"

Write-Host "Starting CSV removal process..." -ForegroundColor Cyan

# --- Validate CSV exists ---
$csv = Get-ClusterSharedVolume -Name $CsvName -ErrorAction Stop
Write-Host "Found CSV: $($csv.Name)"

# --- Remove CSV ---
$csv = remove-ClusterSharedVolume -Name $CsvName -ErrorAction Stop
Write-Host "Removed CSV: $($csv.Name)"

# --- Take Cluster Resources offline ---
Write-Host "Taking CSV resource offline..." -ForegroundColor Yellow
Stop-ClusterResource -Name $csv.name -Wait 120

# --- Remove Cluster Resources offline ---
Write-Host "Taking CSV resource offline..." -ForegroundColor Yellow
remove-ClusterResource -Name $csv.name

# --- Remove virtual disk and return space to pool ---
Write-Host "Remoing virtual disk..." -ForegroundColor Yellow
remove-virtualdisk -FriendlyName $VirtualDiskName
```

### Troubleshoot and reconfigure by using management endpoint

To use the management endpoint for troubleshooting and reconfiguration, you need the management IP address used during deployment, along with the client certificate and password used to secure the endpoint.

From a client with network access to the management endpoint, import the **OperationsModule** and set the context (modify the script to match your configuration):

```powershell  
Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force

$password = ConvertTo-SecureString 'RETRACTED' -AsPlainText -Force  
$context = Set-DisconnectedOperationsClientContext -ManagementEndpointClientCertificatePath "${env:localappdata}\AzureLocalOpModuleDev\certs\ManagementEndpoint\ManagementEndpointClientAuth.pfx" -ManagementEndpointClientCertificatePassword $password -ManagementEndpointIpAddress "169.254.53.25"  
```  

After setting the context, you can use all the management cmdlets provided by the Operations module, like resetting identity configuration, checking health state, and more.

To get a full list of cmdlets provided, use the PowerShell `Get-Command -Module OperationsModule`. To get details around each cmdlet, use the `Get-Help <cmdletname>` command.

### Troubleshooting deployments

#### System not configured

After you install the appliance, you might see this screen for a while. Let the configuration run for 2 to 3 hours. After you wait the 2 to 3 hours, the screen goes away, and you see the regular Azure portal. If the screen doesn't go away and you can't access the local Azure portal, troubleshoot the issue.

:::image type="content" source="./media/disconnected-operations/deployment/system-not-configured.png" alt-text="Screenshot showing the system isn't configured page." lightbox=" ./media/disconnected-operations/deployment/system-not-configured.png":::

- To find logs from the **OperationsModule** on the first machine, go to `C:\ProgramData\Microsoft\AzureLocalDisconnectedOperations\Logs`.

- To view the health state of your appliance, use the management endpoint `Get-ApplianceHealthState` cmdlet. If you see this screen and the cmdlet reports no errors and all services report 100, open a support ticket from the Azure portal.

#### Install-Appliance fails

Update the appliance configuration and rerun the installation after failure.

For example:

- If the IP address is already in use, modify the configuration object.
  
  Here's an example to modify the ingress IP address
  
  ```powershell
  # Set a new IP address
  $ingressNetworkConfiguration.IngressIpAddress = '192.168.0.115'
  ```

- If `install-appliance` fails during installation, update `$installAzureLocalParams` and rerun `Install-appliance` as described in [Install and configure the appliance](#install-and-configure-the-appliance).
  
- If the appliance deployment succeeded and you're updating network configuration, see `Get-Help Set-Appliance` for the settings you can update post-deployment.

## Next steps
- [Register disconnected operations for Azure Local](./disconnected-operations-registration.md).

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
