---
title: Manage Platform Extension Packs for Disconnected Operations
description: Learn how to manage platform extension packs to add capabilities to disconnected operations for Azure Local after deployment.
author: haraldfianbakken
ms.author: hafianba
ms.reviewer: robess
ms.date: 12/22/2026
ms.topic: concept-article
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Manage platform extension packs for disconnected operations

::: moniker range=">=azloc-2606"

Platform extension packs provide a mechanism for adding and managing capabilities on demand (post deployment) in disconnected operations for Azure Local. By using platform extension packs, you can discover, acquire, and manage the lifecycle of platform extensions for new features you need on disconnected operations.

This article focuses on how to manage platform extension packs for disconnected operations.

## Prerequisites

Before onboarding a platform extension pack, review the following list:

- Azure Local disconnected operations deployed and running minimum version 2607
- Acquired and downloaded an approved platform extension pack package.
- extension pack copied to seed node or client machine, for example: `C:\AzureLocalDisconnectedOperations\packs\myextensionpack.zip`
- Management endpoint client secret and operator access
- OperationsModule available on client machine (or seed node) to access the platform extension pack commands
- Sufficient storage capacity for uploading and installing the platform extension pack.

## Manage platform extension packs by using operations module

### Discover and download platform extension packs

#### Azure portal

- Go to your Azure Local disconnected operations resource.
- Select **Extension packs**.

### Discover the platform extension pack commands

Load the OperationsModule and set the management client context:

```powershell
$applianceConfigBasePath = 'C:\AzureLocalDisconnectedOperations'
# Import the OperationsModule
Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force    
$password = ConvertTo-SecureString 'RETRACTED' -AsPlainText -Force  
$managementIp = "169.254.53.25"
$context = Set-DisconnectedOperationsClientContext -ManagementEndpointClientCertificatePath "${env:localappdata}\AzureLocalOpModuleDev\certs\ManagementEndpoint\ManagementEndpointClientAuth.pfx" -ManagementEndpointClientCertificatePassword $password -ManagementEndpointIpAddress $managementIp 
```

Discover commands available through the operations module.

```powershell
  Get-Command *extension* -Module Azure.Local.DisconnectedOperations
```

### Upload a platform extension pack

```powershell
$extensionPackPath = 'C:\AzureLocalDisconnectedOperations\packs\myextensionpack.zip'
$uploadId = Start-AldoextensionPackUpload `
    -extensionPackPath $uploadId
```

### Monitor platform extension pack upload status

Use the upload status cmdlet to verify that the package uploads successfully and is ready for installation.

```powershell
  Get-AldoextensionPackUploadStatus
```

### Start platform extension pack installation

Use the installation cmdlet to start installing a previously uploaded platform extension pack. Review the following examples:

```powershell
# 1. Start async (do not block)
Start-AldoextensionPackInstallation `
    -extensionPackId $uploadId

# 2. Start upload and block until completion
Start-AldoextensionPackInstallation `
    -extensionPackId $uploadId `
    -Wait
```

### Monitor platform extension pack installation status

Use the installation status cmdlet to monitor progress until installation finishes.

```powershell
Get-AldoextensionPackInstallationStatus `
    -extensionPackId $uploadId

# If supported
Get-AldoextensionPackInstallationStatus `
    -extensionPackId $uploadId `
    -Wait
```

### List extension packs and inspect installed content

List all extension packs, view a specific extension pack, and if supported, view component-level details.

```powershell
# List all packs
Get-AldoextensionPackDetails

# View a specific pack
Get-AldoextensionPackDetails `
    -ExtensionPackId $uploadId

# View a specific component inside a platform extension pack
Get-AldoextensionPackDetails `
    -ExtensionPackId $uploadId `
    -ComponentId '<component-id>'

```

### Remove a platform extension pack

Use the remove cmdlet when you no longer need a platform extension pack. Use it with caution because the content is no longer available in the system or for tenants to use.

```powershell
# Remove the entire extension pack
Remove-AldoextensionPack `
    -ExtensionPackId $uploadId

# Remove a specific component in the extension pack
Remove-AldoextensionPack `
    -ExtensionPackId $uploadId `
    -ComponentId '<component-id>'
```

### Cmdlet reference

|Cmdlet|Use It To|
|---|-----|
|Start-ApplianceExtensionPackUpload|Upload and stage a platform extension pack|
|Get-ApplianceExtensionPackUploadStatus|Check upload progress or completion|
|Start-ApplianceExtensionPackInstallation|Start installation of an uploaded extension pack|
|Get-ApplianceExtensionPackInstallationStatus|Monitor installation progress of an extension pack|
|Get-ApplianceExtensionPackDetails|List extension packs and inspect details|
|Remove-ApplianceExtensionPack|Remove a platform extension pack|

::: moniker-end

::: moniker range="<=azloc-2605"

This feature is available only in Azure Local 2606 or later.

::: moniker-end
