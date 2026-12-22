---
title: Prepare Azure Local for Disconnected Deployments 
description: Prepare your Azure Local environment for disconnected deployments. Learn how to set up nodes, configure networking, and ensure deployment readiness.
ms.topic: how-to
author: haraldfianbakken
ms.author: hafianba
ms.date: 02/23/2026
ms.reviewer: robess
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Prepare Azure Local for disconnected deployments

::: moniker range=">=azloc-2602"

This article explains how to deploy an Azure Local node for deployment in disconnected environments. Prepare your environment to ensure a successful setup of your Azure Local instance using a local control plane. Complete these steps before setting up any Azure Local instances in your disconnected environment.

## Prepare Azure Local machines  

Prepare your Azure Local machines for disconnected operations by completing these steps to ensure proper setup and configuration. This process includes downloading the necessary ISO, configuring networking, and setting up certificates and environment variables.

1. Download the Azure Local ISO that matches your disconnected control plane version (for example, 2601).  

1. Install the OS and configure the node networking for each Azure Local machine you plan to use to form an instance. For more information, see [Install the Azure Stack HCI operating system](../deploy/deployment-install-os.md).

1. On physical hardware, install firmware and drivers as instructed by your OEM.
1. Rename network adapters.

    Use the same adapter name on each node for the physical network. Rename adapters to meaningful names if the default names aren't clear. Skip this step if the adapter names already match.

    Here's an example:

     ```powershell
      Rename-NetAdapter -Name "Mellanox #1" -NewName "ethernet"
      Rename-NetAdapter -Name "Mellanox #2" -NewName "ethernet 2" 
      # Other examples for naming e.g."storage port 0" 
     ```

1. Set up the virtual switches according to your planned network:

   - [Network considerations for cloud deployments of Azure Local](../plan/cloud-deployment-network-considerations.md).

   - If your network plan groups all traffic (management, compute, and storage), create a virtual switch called `ConvergedSwitch(ManagementComputeStorage)` on each node.  

     Here's an example:

     ```powershell
     # Example
     $networkIntentName = 'ManagementComputeStorage'
     New-VMSwitch -Name "ConvergedSwitch($networkIntentName)" -NetAdapterName "ethernet","ethernet 2" -EnableEmbeddedTeaming $true -AllowManagementOS $true

     # Rename the VMNetworkAdapter for management. During creation, Hyper-V uses the vSwitch name for the virtual network adapter.
     Rename-VmNetworkAdapter -ManagementOS -Name "ConvergedSwitch($networkIntentName)" -NewName "vManagement($networkIntentName)"

     # Rename the NetAdapter. During creation, Hyper-V adds the string "vEthernet" to the beginning of the name.
     Get-NetAdapter -name "vEthernet*"| Rename-NetAdapter -NewName "vManagement($networkIntentName)"
     ```

   - If you use VLANs, make sure you set the network adapter VLAN.

     ```powershell
     Set-NetAdapter -Name "ethernet 1" -VlanID 10
     ```

1. [Rename each node](/powershell/module/microsoft.powershell.management/rename-computer?view=powershell-7.4&preserve-view=true) according to your environment's naming conventions. For example, azlocal-n1, azlocal-n2, and azlocal-n3.  

1. **Management cluster only:** Check that you have sufficient disk space for disconnected operations deployment.

    Make sure you have at least 600 GB of free space on the drive you plan to use for deployment. If your drive has less space, use a data disk on each node and initialize it so each node has the same available data disks for deployment.

    Here's how to initialize a disk on the nodes and format it for a D partition:

    ```powershell
    $availableDrives = Get-PhysicalDisk | Where-Object { $_.MediaType -eq "SSD" -or $_.MediaType -eq "NVMe" } | where -Property CanPool -Match "True" | Sort-Object Size -Descending
    $driveGroup = $availableDrives | Group-Object Size | select -First 1
    $biggestDataDrives = $availableDrives | select -First $($driveGroup.Count)
    $firstDataDrive= ($biggestDataDrives | Sort-Object DeviceId | select -First 1).DeviceId
    Initialize-Disk -Number $firstDataDrive
    New-partition -disknumber $firstDataDrive -usemaximumsize | format-volume -filesystem NTFS -newfilesystemlabel Data
    Get-partition -disknumber $firstDataDrive -PartitionNumber 2 | Set-Partition -NewDriveLetter D
    ```

1. On each node, copy the root certificate public key. For more information, see [PKI for disconnected operations](disconnected-operations-pki.md). Modify the paths according to the location and method you use to export your public key for creating certificates.  

    ```powershell
    # Replace paths with your actual values.
    $applianceConfigBasePath = "C:\AzureLocalDisconnectedOperations\"
    $applianceRootCertFile = "C:\AzureLocalDisconnectedOperations\applianceRoot.cer"
    
    New-Item -ItemType Directory $applianceConfigBasePath
    Copy-Item \\fileserver\share\azurelocalcerts\publicroot.cer $applianceRootCertFile
    ```

1. Copy to the **APPData/AzureLocal** folder and name it **azureLocalRootCert**.

    ```powershell
    New-Item -ItemType Directory "$($env:APPDATA)\AzureLocal" -force

    Copy-Item $applianceRootCertFile "$($env:APPDATA)\AzureLocal\AzureLocalRootCert.cer"

    ```

    > [!NOTE]
    > During the Azure Local cluster deployment, this file is picked up and deployment fails if the file doesn't exist or isn't base64 encoded.

1. On each node, import the public key into the local store:

    ```powershell
    Import-Certificate -FilePath $applianceRootCertFile -CertStoreLocation Cert:\LocalMachine\Root -Confirm:$false
    ```

    > [!NOTE]
    > If you use a different root for the management certificate, repeat the process and import the key on each node.

1. Set the environment variable to support disconnected operations.

    ```powershell
    [Environment]::SetEnvironmentVariable("DISCONNECTED_OPS_SUPPORT", $true, [System.EnvironmentVariableTarget]::Machine)
    ```
1. Domain join the machine prior to deployment (recommended)

    We recommend you to domain join each Azure Local node prior to deployment. Here's an example using Powershell:

    ```powershell
    $credential = Get-Credential
    Add-Computer -DomainName contoso.com -Credential $credential -Restart
    # You can also specifcy OU path and skip one step below
    # Add-Computer -DomainName contoso.com -credential $credential -OUPAth 'OU=AzureLocal,DC=contoso,DC=com' -restart 
    ```
    You can also use SConfig to domain join your node.

    Once domain joined - you need to do the following:
    - Add deployment user to local administrator group of this machine
    - Add computer to the correct OU in the domain unless specified in the Add-Computer cmdlet

    Here's an example script you can run:
    ```powershell

    # Add deployment user to local administrator group 
    $deploymentUser = "contoso.com\lcmuser" # Change this to your deployment username
    try {
        Add-LocalGroupMember -Group "Administrators" -Member $deploymentUser -ErrorAction Stop
        Write-Host "Successfully added $deploymentUser to Administrators group"
    } catch {
        Write-Host "Error adding user to Administrators group: $_"
        Write-Host "Ensure user exists and domain is reachable"
    }
    
    # Move computer to the correct OU in the domain if not specified in previous step
    $computerName = $env:COMPUTERNAME
    # Modify these to match your domain and OU path
    $domain = "contoso.com"
    $ou = "OU=AzureLocal,DC=contoso,DC=com" 
    Move-ADObject -Identity "CN=$computerName,CN=Computers,DC=contoso,DC=com" -TargetPath $ou
    ```

1. From the list of node names, select the first machine and designate it as the (seed node). The seed node is the first node used to deploy the disconnected operations control plane. Use the following command to designate the seed node.

    ```powershell
    $seednode = @('azlocal-1', 'azlocal-2','azlocal-3')|Sort|select –first 1
    $seednode
    ```

## Time synchronization in fully disconnected (air-gapped) environments

For fully air‑gapped deployments with no outbound internet access, complete these actions on each Azure Local node and configure a local time server for time synchronization.

On each node, configure the time server to use your domain controller. Modify the script and run it from PowerShell:

```powershell
w32tm /config /manualpeerlist:"dc.contoso.com" /syncfromflags:manual /reliable:yes /update
net stop w32time
net start w32time
w32tm /resync /rediscover
# Check your NTP settings
w32tm /query /peers
```

### Install Microsoft code signing certificate in air-gapped environments
::: moniker-end

::: moniker range=">=azloc-2610"    

Fully air-gapped environments require you to download and install the Microsoft Code Signing PCA 2024 certificate. Follow these steps:

- From a machine with internet connectivity, download the [Microsoft Code Signing PCA 2024 certificate](https://www.microsoft.com/pkiops/certs/Microsoft%20Code%20Signing%20PCA%202024.crt).
- Copy the downloaded certificate file (Microsoft Code Signing PCA 2024.crt) to each Azure Local node.
- On each node, open an elevated PowerShell session and run:

```powershell
    Import-Certificate -FilePath "<CertPath>\Microsoft Code Signing PCA 2024.crt" -CertStoreLocation "Cert:\LocalMachine\CA"
```

::: moniker-end


::: ::: moniker range=">=azloc-2602 <=azloc-2609"

Fully air-gapped requirements require you to download and install the Microsoft Code Signing PCA 2011 certificate. Follow these steps:

- From a machine with internet connectivity, download the [Microsoft Code Signing PCA 2011 certificate](https://www.microsoft.com/pkiops/certs/MicCodSigPCA2011_2011-07-08.crt).
- Copy the downloaded certificate file (MicCodSigPCA2011_2011-07-08.crt) to each Azure Local node.
- On each node, open an elevated PowerShell session and run:

```powershell
    Import-Certificate -FilePath "<CertPath>\MicCodSigPCA2011_2011-07-08.crt" -CertStoreLocation "Cert:\LocalMachine\CA"
```

::: moniker-end

::: moniker range=">=azloc-2602"


> [!NOTE]
> If you don't install the code signing certificate, cloud deployment (cluster) fails and cluster upgrade fails.


## Next steps

- [Deploy disconnected operations for Azure Local and the management cluster](./disconnected-operations-deploy.md).

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
