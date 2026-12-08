---
title: Use Azure CLI for Disconnected Operations for Azure Local
description: Learn how to configure Azure CLI for disconnected operations on Azure Local, including cloud setup, certificate trust, and extension installation.
ms.topic: how-to
author: scompton1045
ms.author: scompton
ms.date: 02/23/2026
ms.reviewer: haraldfianbakken
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Use Azure CLI for disconnected operations on Azure Local

::: moniker range=">=azloc-2602"

This article explains how to install and configure the Azure Command-Line Interface (CLI) and its extensions for disconnected operations for Azure Local. It provides an overview of CLI, supported versions, installation steps, and how to set up the CLI for disconnected operations.

## About Azure CLI

**CLI** is a versatile, cross-platform command line interface that you can use to create and manage Azure resources for Azure Local disconnected operations. For more information, see [What is Azure CLI](/cli/azure/what-is-azure-cli).

## Supported versions for CLI and extension

The supported version of Azure CLI for Azure Local disconnected operations is **2.88.0**. See [Azure CLI release notes](/cli/azure/release-notes-azure-cli). To check your installed version, run `az version`:  

```azurecli  
az version  
```

For more information, see [Azure CLI commands](/cli/azure/reference-index?view=azure-cli-latest#az_version&preserve-view=true).

## Install Azure CLI

To install the 32-bit version of CLI:

1. [Download version 2.88.0](https://azcliprod.blob.core.windows.net/msi/azure-cli-2.88.0.msi).
1. [Install the CLI](/cli/azure/install-azure-cli) locally on Linux, macOS, or Windows computers.

> [!NOTE]  
> The supported version of Azure CLI for Azure Local disconnected operations is **2.85.0**. For Azure Local nodes, install the 32-bit Azure CLI to avoid deployment failures. Use the 64-bit Azure CLI on client machines.

## Configure certificates for Azure CLI

To use CLI, you must trust the certificate authority (CA) root certificate on your machine.

For disconnected operations:

1. Learn about [public key infrastructure (PKI) for Azure Local with disconnected operations](disconnected-operations-pki.md).
1. Set up certificate trust for Azure CLI via PowerShell.

Choose one of these Python trust options:

- Option 1: Use the OS trust store (recommended). Install a Python module that allows Python to use the OS trust store.

  - Run this Windows example in PowerShell to install the **pip-system-certs** module in the Python environment bundled with Azure CLI. Replace the sample paths with the actual path on your system.

    ```powershell
    & "C:\Program Files (x86)\Microsoft SDKs\Azure\CLI2\python.exe" -m pip install pip-system-certs
    ```

  - If your client doesn't have the root cert imported, use this command to import it.
  
    ```powershell
    $applianceRootCertFile = "C:\AzureLocalDisconnectedOperations\applianceRoot.cer"
    Import-Certificate -FilePath $applianceRootCertFile -CertStoreLocation Cert:\LocalMachine\Root -Confirm:$false
    ```

- Option 2: Update the *.pem* file used by the Azure CLI installation.

    Here's an example PowerShell script:

    ```powershell
    # Define the helper method
    function UpdatePythonCertStore
    {
        [CmdletBinding()]
        param (
            [Parameter(Mandatory = $false)]
            [ValidateScript({Test-Path $_})]
            [string]
            $ApplianceRootCertPath = "$env:APPDATA\Appliance\applianceRoot.cer"
        )
    
        Write-Verbose "[START] Updating CLI cert store with Appliance root cert at $ApplianceRootCertPath"
        $cerFile = $ApplianceRootCertPath
        Write-Verbose "Updating Python cert store with $cerFile"
    
        # C:\Program Files\Microsoft SDKs\Azure\CLI2
        $azCli2Path = Split-Path -Path (Split-Path -Path (Get-Command -Name az).Source -Parent) -Parent
        $pythonCertStore = "${azCli2Path}\Lib\site-packages\certifi\cacert.pem"
    
         Write-Verbose "Python cert store location $pythonCertStore"
    
        $root = [System.Security.Cryptography.X509Certificates.X509Certificate2]::new()
    
        if(Test-Path $cerFile)
        {
            $root.Import($cerFile)
            Write-Verbose "$(Get-Date) Extracting required information from the cert file"
            $md5Hash    = (Get-FileHash -Path $cerFile -Algorithm MD5).Hash.ToLower()
            $sha1Hash   = (Get-FileHash -Path $cerFile -Algorithm SHA1).Hash.ToLower()
            $sha256Hash = (Get-FileHash -Path $cerFile -Algorithm SHA256).Hash.ToLower()
            $issuerEntry  = [string]::Format("# Issuer: {0}", $root.Issuer)
            $subjectEntry = [string]::Format("# Subject: {0}", $root.Subject)
            $labelEntry   = [string]::Format("# Label: {0}", $root.Subject.Split('=')[-1])
            $serialEntry  = [string]::Format("# Serial: {0}", $root.GetSerialNumberString().ToLower())
            $md5Entry     = [string]::Format("# MD5 Fingerprint: {0}", $md5Hash)
            $sha1Entry    = [string]::Format("# SHA1 Fingerprint: {0}", $sha1Hash)
            $sha256Entry  = [string]::Format("# SHA256 Fingerprint: {0}", $sha256Hash)
            $certText = (Get-Content -Path $cerFile -Raw).ToString().Replace("`r`n","`n")
            $rootCertEntry = "`n" + $issuerEntry + "`n" + $subjectEntry + "`n" + $labelEntry + "`n" + `
                                $serialEntry + "`n" + $md5Entry + "`n" + $sha1Entry + "`n" + $sha256Entry + "`n" + $certText
            Write-Verbose "Adding the certificate content to Python Cert store"
            Add-Content $pythonCertStore $rootCertEntry
            Write-Verbose "Python Cert store was updated to allow the Azure Stack CA root certificate"
        }
        else
        {
            $errorMessage = "$cerFile required to update CLI was not found."
            Write-Verbose "ERROR: $errorMessage"
            throw "UpdatePythonCertStore: $errorMessage"
        }
    
        Write-Verbose "[END] Updating CLI cert store"
    }
    
    # Run the helper method in PowerShell:
    UpdatePythonCertStore -ApplianceRootCertPath C:\AzureLocalDisconnectedOperations\applianceRoot.cer
    ```

## Set up Azure CLI for disconnected operations

To set up Azure CLI for disconnected operations on Azure Local, follow these steps:

1. Run the `Get-ApplianceAzCliCloudConfig` function to generate the JSON file that contains the required cloud endpoints.

    Here's an example PowerShell script you can run:

    ```PowerShell
    function Get-ApplianceAzCliCloudConfig
    {
        [CmdletBinding()]
        [OutputType([String])]
        param (
        [Parameter(Position = 0, Mandatory = $true)]
        [string]
        $fqdn,
        [Parameter(Position = 1, Mandatory = $false)]
        [string]
        $exportToFile
        )
    
    $cloudConfig = @"
    {
        "suffixes":  {
                        "keyvaultDns":  ".vault.autonomous.cloud.private",
                        "storageEndpoint":  "autonomous.cloud.private",
                        "acrLoginServerEndpoint":  ".edgeacr.autonomous.cloud.private"
                    },
        "endpoints":  {
                        "activeDirectory":  "https://login.autonomous.cloud.private/adfs",
                        "activeDirectoryGraphResourceId":  "https://graph.autonomous.cloud.private",
                        "resourceManager":  "https://armmanagement.autonomous.cloud.private",
                        "microsoftGraphResourceId":  "https://graph.autonomous.cloud.private",
                        "activeDirectoryResourceId":  "https://armmanagement.autonomous.cloud.private"
                    }
    }
    "@ -replace "autonomous.cloud.private", $fqdn

    if ($exportToFile)
    {
        $cloudConfig | Set-Content -Path "$exportToFile"
    }
    return $cloudConfig
    } 
    ```

    Use this helper method to get the endpoints and create a cloudConfig file for CLI:

    ```azurecli
    az config set core.enable_broker_on_windows=false
    az config set core.instance_discovery=false
    $fqdn = "autonomous.cloud.private"
    $cloudConfigJson = Get-ApplianceAzCliCloudConfig -fqdn $fqdn

    # Write the content to a file cloudConfig.json
    $cloudConfigJson | Out-File -FilePath cloudConfig.json
    ```

    Here's an example of content in the *cloudconfig.json* file:

    ```json
    { 
        "suffixes":  {
                      "keyvaultDns":  ".vault.autonomous.cloud.private",
                      "storageEndpoint":  "autonomous.cloud.private",
                      "acrLoginServerEndpoint":  ".edgeacr.autonomous.cloud.private"
                  },
         "endpoints":  {
                       "activeDirectory":  "https://login.autonomous.cloud.private/adfs",
                       "activeDirectoryGraphResourceId":  "https://graph.autonomous.cloud.private",
                       "resourceManager":  "https://armmanagement.autonomous.cloud.private",
                       "microsoftGraphResourceId":  "https://graph.autonomous.cloud.private",
                       "activeDirectoryResourceId":  "https://armmanagement.autonomous.cloud.private"
                   }
    }
    ```

1. Register the cloud configuration with CLI by using the *cloudConfig.json* file.

    ```azurecli
    az cloud register -n 'azure.local' --cloud-config '@cloudconfig.json'
    az cloud set -n azure.local
    ```

## Extensions for Azure CLI

Azure CLI extensions are Python wheels that run as CLI commands but aren't shipped with CLI. Extensions let you access experimental and prerelease commands and create your own CLI interfaces. When you use an extension for the first time, you receive a prompt to install it.

To get a list of available extensions, run the following command:

```azurecli
az extension list-available --output table  
```  

For more information, see [How to install and manage Azure CLI extensions](/cli/azure/azure-cli-extensions-overview).

To install a specific version of an extension, run the following command:

```azurecli
az extension add --name anextension --version 1.0.0
```

The following table lists the CLI extensions supported on Azure Local disconnected operations, the maximum extension version supported, and installation information.

| Disconnected operations services | Extensions | Maximum extension version supported | Installation information |  
| ---------------------------------- | ------------ | ------------------------------------ | -------------------------- |  
| Arc-enabled servers | az connectedmachine | 1.1.0 | [az connectedmachine](/cli/azure/connectedmachine?view=azure-cli-latest&preserve-view=true) |
| Azure Arc-enabled Kubernetes clusters | az connectedk8s <br></br> az k8s-extension <br></br> az k8s-configuration <br></br> az customlocation | connectedk8s: 1.6.2 <br></br> k8s-extension: 1.7.0 <br></br> k8sconfiguration: 2.0.0 <br></br> customlocation: 0.1.4 | [az connectedk8s](/cli/azure/connectedk8s?view=azure-cli-latest&preserve-view=true) <br></br> [az k8s-extension](/cli/azure/k8s-extension?view=azure-cli-latest&preserve-view=true) <br></br> [az k8s-configuration flux](/cli/azure/k8s-configuration/flux?view=azure-cli-latest&preserve-view=true) <br></br> [az customlocation](/cli/azure/customlocation?view=azure-cli-latest&preserve-view=true) |
| Azure Local VMs enabled by Azure Arc | az arcappliance <br></br> az k8s-extension <br></br> az customlocation <br></br> az stack-hci-vm | arcappliance: 1.8.0 <br></br> k8s-extension: 1.7.0 <br></br> customlocation: 0.1.4 <br></br> stack-hci-vm: 1.15.0 | [Enable Azure VM extensions using CLI](/azure/azure-arc/servers/manage-vm-extensions-cli) <br></br> [Troubleshoot Arc-enabled servers VM extension issues](/azure/azure-arc/servers/troubleshoot-vm-extensions) |
| Azure Kubernetes Service (AKS) Arc on Azure Local | az arcappliance <br></br> az k8s-extension <br></br> az customlocation <br></br> az stack-hci-vm <br></br> az aksarc | arcappliance: 1.8.0 <br></br> k8s-extension: 1.7.0 <br></br> customlocation: 0.1.4 <br></br> stack-hci-vm: 1.15.0 <br></br> aksarc: 1.5.74 | [Create Kubernetes clusters using Azure CLI](/azure/aks/aksarc/aks-create-clusters-cli) |
| Azure Local Resource Provider | Arcappliance <br></br> k8s-extension <br></br> customlocation <br></br> stack-hci-vm <br></br> connectedk8s <br></br> stack-hci | arcappliance: 1.8.0 <br></br> k8s-extension: 1.7.0 <br></br> customlocation: 0.1.4 <br></br> stack-hci-vm: 1.15.0 <br></br> connectedk8s: 1.6.2 <br></br> stack-hci: 1.1.0 | [How to install and manage Azure CLI extensions](/cli/azure/azure-cli-extensions-overview) |
| Azure Container Registry | Built-in | | |
| Azure Policy | Built-in | | [Quickstart: Create a policy assignment to identify noncompliant resources using Azure CLI](/azure/governance/policy/assign-policy-azurecli) |
| Azure Key Vault | Built-in | | [Quickstart: Create a key vault using Azure CLI](/azure/key-vault/general/quick-create-cli) |

### Download and sideload extensions for disconnected environments
You can download Azure CLI extensions and import them into disconnected environments.  

The following example shows how to discover extensions and download them:  

```powershell
$ExtensionName = "aks-preview"
$DownloadFolder = ".\extensions"
mkdir $DownloadFolder -Force | Out-Null
$Index = Invoke-RestMethod -Uri "https://aka.ms/azure-cli-extension-index-v1"
$Ext = $index.extensions."$extensionName"

if(-not $ext){
    Write-error 'Extension not found'
} else {
    $WhlUrl = $Ext.downloadUrl
    # Download the extension to a local folder
    Invoke-WebRequest -Uri $WhlUrl -OutFile (Join-Path $DownloadFolder (Split-Path $WhlUrl -Leaf))
}

```

To install an extension that you downloaded into a folder instead of using an online source, use the following command:  

```powershell
    az extension add --source .\extensions\aks_preview-21.0.0b.whl
```



## Appendix

### Create an Azure subscription (on disconnected operations)

To create an Azure subscription on disconnected operations, run this command:

```azurecli
az account alias create --name 'aliasName’ --billing-scope '/providers/Microsoft.Billing/billingAccounts/defaultaccount' --display-name 'displayName' --workload 'Production' 
```

To specify a different owner than the current user, pass the `subscriptionOwnerId` parameter and use `az rest`.

Here's an example:

```azurecli
$ownerId='<Owner ID>'
az rest --method put --uri "/providers/Microsoft.Subscription/aliases/aliastest?api-version=2021-10-01" --headers content-type="application/json" --body '{\"properties\": {\"displayName\": \"User Subscription 1\", \"workload\": \"Production\", \"billingScope\": \"/providers/Microsoft.Billing/billingAccounts/defaultaccount\", \"additionalProperties\":{\"subscriptionOwnerId\":\"'+$ownerId+'\"}}}' 
```

### Create a service principal for node registration

Use the operator account to create a service principal for Arc initialization of each Azure Local node. For bootstrap, the **Owner** role is required at the subscription level.

To create the service principal, follow these steps:

1. Configure CLI on your client machine and run this command:

    ```azurecli  
    $subscriptionName = 'Starter subscription'
    $resourcegroup = 'azurelocal-disconnected-operations'
    $appname = 'azlocalclusapp'      
    az cloud set -n 'azure.local'
    az login      
    az account set --subscription $subscriptionName
    $subscriptionId = az account show --query id --output tsv
    $rg = (az group create -n $resourcegroup -l autonomous)| ConvertFrom-Json  
    az ad sp create-for-rbac -n $appname --role Owner --scopes "/subscriptions/$($subscriptionId)"  
    ```  

    Here's an example output:

    ```json  
    {  
      "appId": "<AppId>",  
      "displayName": "azlocalclusapp",  
      "password": "<RETRACTED>",  
      "tenant": "<RETRACTED>"  
    }
    ```

1. Copy the *AppID* and *password* to use in command-line automation. Sign in by using this service principal instead of an interactive sign-in or device code.

### Troubleshoot Azure CLI

To troubleshoot Azure CLI, run CLI commands with the `--debug` parameter to get detailed logs and a stack trace. If the client doesn't trust your root CA, requests to private cloud endpoints can fail with SSL or connection errors.

::: moniker-end

::: moniker range="<=azloc-2601"

::: moniker-end
