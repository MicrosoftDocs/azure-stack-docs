---
title: Install the Azure Local Operating System for Disaggregated Deployments
description: Learn how to install the Azure Local operating system on each machine of your disaggregated deployment using SConfig.
author: troettinger
ms.topic: how-to
ms.date: 12/03/2026
ms.author: thoroet
ms.reviewer: thoroet
ms.service: azure-local
ms.custom: sfi-image-nochange
ms.subservice: hyperconverged
---

# Install the Azure Local operating system for disaggregated deployments

[!INCLUDE [applies-to](../includes/hci-applies-to-23h2.md)]

You can install the OS on your Azure Stack HCI machines in two distinct ways. You can use the **Install Azure Stack HCI** wizard and SConfig, or you can install and register the OS by using simplified machine provisioning (preview). This article describes the OS install by using the wizard only. To use simplified machine provisioning, see [Install and register the OS using simplified machine provisioning](simplified-machine-provisioning.md).

## Prerequisites

Before you begin, make sure you complete the following steps:

- Satisfy the [prerequisites](./deployment-prerequisites.md).
- Prepare your [Active Directory](./deployment-prep-active-directory.md) environment.
- Keep a password handy to sign in to the operating system. This password must conform to the length and complexity requirements. Use a password that's at least 14 characters long and contains a lowercase character, an uppercase character, a numeral, and a special character.
- Create a LUN with a minimum size of 250 GB for the infrastructure volume.
- Create a LUN with a minimum size of 20 GB for performance history.

> [!NOTE]
> Sysprep is not supported for the operating system.

## Boot and install the operating system

To install the operating system, follow these steps:

1. [Download the Azure Stack HCI operating system from the Azure portal](./download-23h2-software.md).

1. Start the **Install Azure Stack HCI** wizard on the system drive of the machine where you want to install the operating system.

1. Select **English (United States)** as the installation language and the time and currency format. Select **Next**, and then on the next page of the wizard, select **Install now**.

    :::image type="content" source="media/deployment-install-os/azure-stack-hci-install-language.png" alt-text="Screenshot of the language page of the Install Azure Stack HCI wizard." lightbox="media/deployment-install-os/azure-stack-hci-install-language.png":::

1. On the **Applicable notices and license terms** page, review the license terms, select the **I accept the license terms** checkbox, and then select **Next**.

1. On the **Which type of installation do you want?** page, select **Custom: Install the newer version of Azure Stack HCI only (advanced)**.

    > [!NOTE]
    > Upgrade installations aren't supported in this release of the operating system.

   :::image type="content" source="media/deployment-install-os/azure-stack-hci-install-which-type.png" alt-text="Screenshot of the type selection page of the Install Type Azure Stack HCI wizard." lightbox="media/deployment-install-os/azure-stack-hci-install-which-type.png":::

1. On the **Where do you want to install Azure Stack HCI?** page, confirm the drive on which the operating system is installed, and then select **Next**.

   :::image type="content" source="media/deployment-install-os/azure-stack-hci-install-where.png" alt-text="Screenshot of the installation type page of the Install Azure Stack HCI wizard." lightbox="media/deployment-install-os/azure-stack-hci-install-where.png":::

    > [!NOTE]
    > If the hardware was used before, run `diskpart` to clean the OS drive. For more information, see [how to use diskpart](/windows-server/administration/windows-commands/diskpart). Also see the instructions in [Clean drives](/windows-server/storage/storage-spaces/deploy-storage-spaces-direct#step-31-clean-drives).

1. The **Installing Azure Stack HCI** page displays to show status on the process.

   :::image type="content" source="media/deployment-install-os/azure-stack-hci-installing.png" alt-text="Screenshot of the status page of the Install Azure Stack HCI wizard." lightbox="media/deployment-install-os/azure-stack-hci-installing.png":::

    > [!NOTE]
    > The installation process restarts the operating system twice to complete the process. It displays notices on starting services before opening an Administrator command prompt.

1. At the Administrator command prompt, select **Ok** to change the user's password before signing in to the operating system, and then press **Enter**.

   :::image type="content" source="media/deployment-install-os/azure-stack-hci-change-admin-password.png" alt-text="Screenshot of the change password prompt." lightbox="media/deployment-install-os/azure-stack-hci-change-admin-password.png":::

1. At the **Enter new credential** for Administrator prompt, enter a new password.

    > [!IMPORTANT]
    > Make sure that the local administrator password follows Azure password length and complexity requirements. Use a password that's at least 14 characters long and contains a lowercase character, an uppercase character, a numeral, and a special character.

    Enter the password again to confirm it, and then press **Enter**.

1. At the **Your password has been changed** confirmation prompt, press **Enter**.

   :::image type="content" source="media/deployment-install-os/azure-stack-hci-admin-password-changed.png" alt-text="Screenshot of the changed password confirmation prompt." lightbox="media/deployment-install-os/azure-stack-hci-admin-password-changed.png":::

## Install drivers and firmware

To install the latest drivers and firmware, follow these steps:

1. Install the latest supported drivers and firmware according to the instructions provided by your hardware manufacturer. After the installation finishes, restart your machines.

1. Perform this step only if your hardware partner provides an SBE. Copy the SBE to each machine that you intend to cluster. Place the SBE content at *C:\SBE* to ensure that it's detected and used during deployment. For more information, see [Azure Local solution builder extension](../concepts/system-requirements-23h2.md#hardware-requirements).

Now you're ready to use the Server Configuration tool (SConfig) to perform important tasks.

## Configure the operating system using SConfig

You can use [*SConfig*](https://www.powershellgallery.com/packages/SCONFIG/2.0.1) to configure Azure Stack HCI OS after installation.

To use SConfig, sign in to the machine running the Azure Stack HCI operating system. This could be locally via a keyboard and monitor, or using a remote management (headless or BMC) controller, or Remote Desktop. The SConfig tool opens automatically when you sign in to the machine.

:::image type="content" source="media/deployment-install-os/azure-stack-hci-sconfig-screen.png" alt-text="Screenshot of the Server Configuration tool interface." lightbox="media/deployment-install-os/azure-stack-hci-sconfig-screen.png":::

> [!IMPORTANT]
> - Do not install Windows Updates using SConfig or Azure Update Manager (Microsoft.SoftwareUpdateManagement.WindowsOsUpdateExtension). Updates are installed during the deployment. Installing updates using SConfig or Azure Update Manager causes a deployment failure.

Follow these steps to configure the operating system using SConfig:

1. Configure networking as per your environment. You can configure the following optional settings:

    - Configure VLAN IDs for the management network. For more information, see [Management VLAN ID](../plan/cloud-deployment-network-considerations.md#management-vlan-id) and [Management VLAN ID with a virtual switch](../plan/cloud-deployment-network-considerations.md#management-vlan-id-with-a-virtual-switch).
    - Configure DHCP for the management network. For more information, see [DHCP IP assignment](../plan/cloud-deployment-network-considerations.md#dhcp-ip-assignment).

1. Use the **Network Settings** option in SConfig to configure a default valid gateway and a DNS server. Set **DNS** to the DNS of the domain you're joining.

   > [!IMPORTANT]
   > It is not supported to change the DNS servers after deployment. Make sure you plan your DNS strategy before doing the deployment. For more information, see [DNS Servers Considerations](../plan/cloud-deployment-network-considerations.md#dns-server-considerations).

1. Configure a valid time server on each machine. Validate that your machine is not using the local CMOS clock as a time source, using the following command:

   ```cmd
   w32tm /query /status
   ```

   To configure a valid time source, run the following command:

   ```cmd
   w32tm /config /manualpeerlist:"ntpserver.contoso.com,0x8" /syncfromflags:manual /update
   ```

   The `0x8` flag tells Windows Time Service to send Network Time Protocol (NTP) requests as a client. For more information, see the [NTP specification](https://www.rfc-editor.org/info/rfc5905/#section-3).

   Confirm that the time is successfully synchronizing using the new time server:

   ```cmd
   w32tm /query /status
   ```

   Once the machine is domain joined, it synchronizes its time from the PDC emulator.

1. (Optional) At this point, you can enable Remote Desktop Protocol (RDP) and then RDP to each machine rather than use the virtual console. This action should simplify performing the remainder of the configuration.

1. (Optional) Change the Computer Name as desired. This will be the name shown in the Azure portal as well as your Active Directory environment once joined.

    > [!NOTE]
    > Using underscore "_" in the computer name is not supported as it impacts storage path creation.

1. Remove any virtual media that have been used when installing the OS. Also validate that no other root drives exist.

1. Restart the machines.

1. Set the local administrator credentials to be identical across all machines.

    > [!NOTE]
    > Make sure that the local administrator password follows Azure password length and complexity requirements. Use a password that's at least 14 characters long and contains a lowercase character, an uppercase character, a numeral, and a special character.
   
Starting with version 2604, domain joining before deployment is supported. If you choose to domain join, you must add the deployment user to the local Administrators group. If you don't domain join beforehand, the machines are automatically joined to a domain during the [Deployment via Azure portal](./deploy-via-portal.md).

### Domain join before deployment

Starting with version 2604, you can domain join machines before deployment:

1. Use `SConfig option 1 Domain/workgroup` to join the machine to your domain.
1. Add the deployment user to the local Administrators group on each machine, using the following command:

    ```powershell
    Add-LocalGroupMember -Group "Administrators" -Member "DOMAIN\deploymentuser"
    ```

If you don't domain join beforehand, the machines are automatically joined to a domain during the [Deployment via Azure portal](./deploy-via-portal.md).

## Connect to SAN

You must complete the following steps for connecting to the SAN on every machine.

> [!IMPORTANT]
> Starting with Azure Local version 2610, for connected and disconnected deployments, **don't manually enable iSCSI on the machines before deployment**. The deployment wizard now includes iSCSI configuration as part of the deployment process. To learn more, see [Specify configuration settings](deploy-via-portal-disaggregated.md#specify-configuration-settings) in the disaggregated deployment via Azure portal article.
> 
> For earlier versions, follow the steps in this section to enable iSCSI manually.

# [FC](#tab/fc)

1. Install the drivers for your fibre channel (FC) HBA vendor and model. Here's a generic example that uses `pnputil` to install the driver. Consult your hardware partner's documentation for details about driver installation.

    ```cmd
    PNPUTIL /add-driver c:\driver\myhbadriver.inf /install
    ```

1. Retrieve the HBA Address (WWPN).

    ```powershell
    Get-InitiatorPort
    ```

1. Connect with your SAN administrator and share the HBA addresses to get the LUNs unmasked to the HBAs.

1. Configure MPIO following the vendor specific configuration. Learn more about [vendor specific MPIO configuration](./enable-external-storage.md).

1. Confirm you can see the LUNs before you proceed with Arc Registration.

    ```powershell
    Get-PhysicalDisk
    ```
   > [!IMPORTANT]
   > Don't initialize the drives, as the deployment expects the drive type to be RAW.
   
# [iSCSI](#tab/iscsi)

Azure Local only supports dedicated adapters for iSCSI.

1. Install the drivers for your network adapters that you will use for iSCSI. 

   > [!IMPORTANT]
   > Don't use the inbox drivers.
   
1. Assign an IP Address to each adapter and disable DNS client registration for that adapter.

   ```powershell
   $adapter1=get-netadapter |? name -eq "ethernet 3"
   New-NetIPAddress -IPAddress 100.68.120.11 -PrefixLength 25 -InterfaceIndex $adapter1.ifindex
   Set-DnsClient -InterfaceIndex $adapter1.ifindex -RegisterThisConnectionsAddress $false

   $adapter2=get-netadapter |? name -eq "ethernet 4"
   New-NetIPAddress -IPAddress 100.68.120.141 -PrefixLength 25 -InterfaceIndex $adapter2.ifindex
   Set-DnsClient -InterfaceIndex $adapter2.ifindex -RegisterThisConnectionsAddress $false
   ```

1. Validate connectivity from each adapter to your target IP address.

   ```powershell
   ping -S <sourceIP A> TargetIPA
   ping -S <sourceIP B> TargetIPB
   ```

1. (Optional) If routing is required for your iSCSI network, you must configure a static route for each adapter.

   ```powershell
   New-NetRoute -DestinationPrefix "100.68.121.0/24" -InterfaceIndex $adapter1.ifindex -NextHop "100.68.120.1"
   New-NetRoute -DestinationPrefix "100.68.122.0/24" -InterfaceIndex $adapter2.ifindex -NextHop "100.68.120.129"
   ```

1. Configure the iSCSI service and enable automatic startup.

   ```powershell
   Start-Service MSiSCSI
   Set-Service  MSiSCSI -StartupType Automatic
   ```

1. Enable MPIO for iSCSI using default policy (round robin). For more information, see [vendor specific MPIO configuration](./enable-external-storage.md).

   ```powershell
   Enable-MSDSMAutomaticClaim -BusType iSCSI
   ```

1. Configure the iscsi initiator.

   ```powershell
   $TargetIP1="100.68.121.100"     # iSCSI target portal 1
   $TargetIP2="100.68.122.100"      # iSCSI target portal 2
   $LocalIP1=get-netipaddress -InterfaceIndex $adapter1.ifindex    # local NIC/IP for path 1
   $LocalIP2=get-netipaddress -InterfaceIndex $adapter2.ifindex    # local NIC/IP for path 2
   ```

1. Add the target portal for each network path.

   ```powershell
   New-IscsiTargetPortal -TargetPortalAddress $TargetIP1 -InitiatorPortalAddress $LocalIP1.IPAddress[1] 
   New-IscsiTargetPortal -TargetPortalAddress $TargetIP2 -InitiatorPortalAddress $LocalIP2.IPAddress[1]
   $targets = Get-IscsiTarget | Where-Object { $_.IsConnected -eq $false -or $_.IsConnected -eq $true } 
   ```

1. Collect initiator identifiers and connect with your SAN administrator to configure LUN masking.

   ```powershell
   (Get-InitiatorPort | Where-Object ConnectionType -eq 'iSCSI').NodeAddress
   ```

1. (Optional) Set credentials for CHAP authentication.

   ```powershell
   $ChapUser = "chap-user"
   $ChapSecret = "change-me"
   ```

1. Connect to the target on each network path.

   ```powershell
   foreach ($target in $targets) {
   Connect-IscsiTarget -NodeAddress $target.NodeAddress -TargetPortalAddress $TargetIP1 -InitiatorPortalAddress $LocalIP1.IPAddress[1]  -IsPersistent $true -IsMultipathEnabled $true #-AuthenticationType ONEWAYCHAP -ChapUsername $ChapUser -ChapSecret $ChapSecret
   Connect-IscsiTarget -NodeAddress $target.NodeAddress -TargetPortalAddress $TargetIP2 -InitiatorPortalAddress $LocalIP2.IPAddress[1]  -IsPersistent $true -IsMultipathEnabled $true #-AuthenticationType ONEWAYCHAP -ChapUsername $ChapUser -ChapSecret $ChapSecret
   }    
   ```
1. Confirm you can see the LUNs before you proceed with Arc registration.

   ```powershell
   Get-PhysicalDisk
   ```
   > [!IMPORTANT]
   > Do not initialize the drives, as the deployment expects the drive type to be RAW!
   
---

## Next steps

- [Register Azure Local machines in your system with Azure Arc and assign permissions](./deployment-arc-register-server-permissions.md).
