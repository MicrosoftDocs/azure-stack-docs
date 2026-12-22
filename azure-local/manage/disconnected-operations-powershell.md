---
title: Use Azure PowerShell for Disconnected Operations on Azure Local
description:  Learn how to use Azure PowerShell for disconnected operations on Azure Local.
ms.topic: how-to
author: scompton1045
ms.author: scompton
ms.date: 12/16/2026
ms.reviewer: haraldfianbakken
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Use Azure PowerShell for disconnected operations on Azure Local

::: moniker range=">=azloc-2602"

This article explains how to configure Azure PowerShell for disconnected operations on Azure Local.

## About Azure PowerShell

Azure PowerShell is a versatile, cross-platform set of PowerShell modules that you can use to create and manage Azure resources for disconnected operations on Azure Local. For more information, see [What is Azure PowerShell](/powershell/azure/what-is-azure-powershell).

## Configure certificates for Azure PowerShell

Before you begin, make sure your client computer trusts the public key used to secure the endpoints for your disconnected operations appliance. If you get a Secure Socket Layer (SSL) warning when using your private cloud endpoint, you didn't trust the public key on the client.

## Disable instance discovery
Disable instance discovery so the client doesn't reach out to an online endpoint during authentication. Run this command once for each client.

```powershell
    Update-AzConfig -DisableInstanceDiscovery $true
```
## Add a local private cloud

To add your private cloud, run the following command:

```powershell
$applianceCloudName = "azure.local"
$applianceFQDN = "aldo.cloud.private"
# prior to 2611 use https://armmanagement.$($applianceFQDN)/
$AdminManagementEndPointUri = "https://management.$($applianceFQDN)/"
$DirectoryTenantId = "<Tenant ID>"

#retrieve ALDO endpoints

$armMetadataEndpoint = $AdminManagementEndPointUri.ToString().TrimEnd('/') + "/metadata/endpoints?api-version=2015-01-01"
 
$endpoints = Invoke-RestMethod -Method Get -Uri $armMetadataEndpoint -ErrorAction Stop
$adfsEnabled = ($endpoints.authentication.loginEndpoint.TrimEnd("/").EndsWith("/adfs",[System.StringComparison]::OrdinalIgnoreCase))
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
-EnableAdfsAuthentication:$adfsEnabled
```

## List cloud endpoints

To list cloud endpoints, run the following command:

```powershell
Get-AzEnvironment
```

Here's a sample output:

```console
| Name              | Resource Manager Url                            | ActiveDirectory Authority               |
|-------------------|-------------------------------------------------|-----------------------------------------| 
| AzureChinaCloud   | https://management.chinacloudapi.cn/            | https://login.chinacloudapi.cn/         |
| AzureCloud        | https://management.azure.com/                   | https://login.microsoftonline.com       |
| AzureUSGovernment | https://management.usgovcloudapi.net/           | https://login.microsoftonline.us/       |
| azure.local       | https://management.aldo.cloud.private/ | https://login.aldo.cloud.private/ |
```

## Sign in to your private cloud (using device authentication)

To sign in to your private cloud using device authentication, run the following command:

```powershell
$applianceCloudName = "azure.local" 
Connect-AzAccount -EnvironmentName $applianceCloudName -UseDeviceAuthentication
```

## Sign in to your private cloud (using a service principal)

To sign in to your private cloud using a service principal, run the following command:

```powershell
# Replace client secret with your actual values.
$applianceCloudName = "azure.local" 
$clientSecret = "retracted"

# Define service principal credentials. Replace appId and TenantId with your actual values.
$appId = "your-application-id"
$TenantId = "your-tenant-id"
$SecurePassword = $clientSecret|ConvertTo-SecureString  -AsPlainText -Force
$Credential = New-Object System.Management.Automation.PSCredential($appId, $SecurePassword)

# Connect to Azure using the service principal
Connect-AzAccount -ServicePrincipal -Credential $Credential -TenantId $TenantId  -EnvironmentName $applianceCloudName
```

## Set Azure context (different subscription)

To set Azure context for a different subscription, run the following command:

```powershell
Write-Host "Selecting a different subscription than the default subscription.."
$subscriptionName = "Starter subscription"
$subscription = Get-AzSubscription -SubscriptionName $subscriptionName
# Set the context to that subscription
Set-AzContext -SubscriptionId $subscription.Id
```

## Appendix

A service principal name (SPN) is used to authenticate applications or automation scripts with Azure. Use the following commands to create an SPN for your automation tasks.

### Create an SPN for automation (with password)

To create an SPN for automation by using a password, run the following command:

```powershell
$sp = New-AzADServicePrincipal -DisplayName "MyAutomationSPN"
## Output the password - this will not be shown again!
$sp.PasswordCredentials.SecretText
(Get-AzContext).Tenant.Id
```

### Create an SPN for automation (with certificate)

To create an SPN for automation that uses a certificate, run the following command:

```powershell
$cert = [System.Convert]::ToBase64String((Get-Content "C:\path\cert.cer" -Encoding byte))
$sp = New-AzADServicePrincipal -DisplayName "CertAuthSPN" -CertValue $cert
(Get-AzContext).Tenant.Id
```

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
