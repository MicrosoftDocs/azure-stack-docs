---
title: What's new in Hyperconverged Deployments of Azure Local latest release
description: Find out about the new features and enhancements in the latest Azure Local release for hyperconverged deployments.
ms.topic: overview
author: scompton1045
ms.author: scompton
ms.service: azure-local
ms.date: 12/16/2026
ms.subservice: hyperconverged
---

# What's new in hyperconverged deployments of Azure Local?

This article lists the features and improvements that are available in hyperconverged deployments of Azure Local. The latest version of Azure Local solution focuses on cloud-based deployment and updates, cloud-based monitoring, a new and simplified experience for Azure Local virtual machine (VM) management, security, and more.

::: moniker range="=azloc-2611"

## Features and improvements in 2611

This section describes release highlights and any subsequent security updates for hyperconverged deployments of Azure Local. For available solution builds and the default build for new deployments, see [Release information summary](./release-information-23h2.md).

> [!NOTE]
> Azure Local 2611 is the last release for calendar year 2026. The latest version of Azure Local 2611 includes the December 2026 security update. For more information, see [December OS out-of-band security update (KB5143580)](./security-update/security-update.md#december-os-security-out-of-band-oob-update-kb5143580-for-azure-local) and [December OS security update (KB5134635)](./security-update/security-update.md#december-os-security-update-kb5134635-for-azure-local).

### Security updates

#### December 2026 (solution version 12.2611.1004.13)

The December 2026 security update to Azure Local 2611 for hyperconverged deployments is version **12.2611.1004.13**, displayed as **2026.11 Feature Update + December Security Updates**. For more information, see [December OS out-of-band security update for Azure Local](./security-update/security-update.md#december-os-security-out-of-band-oob-update-kb5143580-for-azure-local).

- **OS changes**:
  - This update includes OS build **26100.34034**. For available solution builds and the default build for new deployments, see [Release information summary](./release-information-23h2.md).

- **.NET updates**:
  - This build uses .NET version **8.0.34** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.16** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).
  
  - This build includes updates for .NET Framework **3.5** and **4.8.1**. For more information, see [KB5137282](https://support.microsoft.com/servicing/dotnetframework/windows-11/25h2/december-8-2026-5137282).

- **PowerShell updates**: This build uses PowerShell version **7.6.11** (built on .NET 10). For more information, see [PowerShell 7.6 changelog](https://github.com/PowerShell/PowerShell/blob/master/CHANGELOG/7.6.md).

### Release highlights

The November 2026 release of hyperconverged deployments of Azure Local is version **12.2611.1004.10**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:
  - In the 2611 release, all new and existing deployments of Azure Local run the new OS version **26100.33822** (download from the Azure portal).
  - You also need a driver that's compatible with OS version **26100.33822** or Windows Server 2025.
  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:
  - This build uses .NET version **8.0.34** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.15** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **PowerShell updates**: This build uses PowerShell version **7.6.10** (built on .NET 10). For more information, see [PowerShell 7.6 changelog](https://github.com/PowerShell/PowerShell/blob/master/CHANGELOG/7.6.md).

<!--Keep the following Azure Migrate entry until Azure Migrate updates are included in the standard Azure Local release process.-->

- **Azure Migrate for Azure Local**: Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them. For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](../azure-local/migrate/migrate-whats-new.md).

- **Simplified GPU management**: The Azure portal GPU management experience no longer requires running the Edge machine creation script, simplifying setup and reducing manual configuration.

::: moniker-end

::: moniker range="=azloc-2610"

## Features and improvements in 2610

This section describes release highlights and any subsequent security updates for hyperconverged deployments of Azure Local. For available solution builds and the default build for new deployments, see [Release information summary](./release-information-23h2.md).

### Security updates

#### November 2026 (solution version 12.2610.1004.59)

The November 2026 security update to Azure Local 2610 for hyperconverged deployments is version **12.2610.1004.59**, displayed as **2026.10 Feature Update + November Security Updates**. For more information, see [November OS security update for Azure Local](./security-update/security-update.md?view=azloc-2610&preserve-view=true#november-os-security-update-kb5131080-for-azure-local).

- **OS changes**:
  - This update includes OS build **26100.33822**. For available solution builds and the default build for new deployments, see [Release information summary](./release-information-23h2.md).

- **.NET updates**:
  - This build uses .NET version **8.0.34** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.15** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **PowerShell updates**: This build uses PowerShell version **7.6.10** (built on .NET 10). For more information, see [PowerShell 7.6 changelog](https://github.com/PowerShell/PowerShell/blob/master/CHANGELOG/7.6.md).

### Release highlights

The October 2026 release of Azure Local 2610 for hyperconverged deployments is version **12.2610.1004.50**. For more information, see [Release information summary](./release-information-23h2.md).

For details about the included OS security update, see [October OS security update for Azure Local](./security-update/security-update.md?view=azloc-2610&preserve-view=true#october-os-security-update-kb5126646-for-azure-local).

The following list describes the capabilities, improvements, and requirements for this release.

- **OS changes**:
  - This release includes OS build **26100.33650** (download from the Azure portal). For available solution builds and the default build for new deployments, see [Release information summary](./release-information-23h2.md).
  - You also need a driver that's compatible with OS version **26100.33650** or Windows Server 2025.
  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:
  - This build uses .NET version **8.0.32** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.13** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **PowerShell updates**: This build uses PowerShell version 7.6.6 (built on .NET 10). For more information, see [PowerShell 7.6 changelog](https://github.com/PowerShell/PowerShell/blob/master/CHANGELOG/7.6.md).

<!--Keep the following Azure Migrate entry until Azure Migrate updates are included in the standard Azure Local release process.-->

- **Azure Migrate for Azure Local**: Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them. For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](../azure-local/migrate/migrate-whats-new.md).
    - **Reuse Azure Arc-enabled server resources during migration**: Retain existing Arc-enabled server resources on source VMware and Hyper-V VMs during migration. Tags, role-based access control (RBAC) assignments, Azure Policy configurations, monitoring settings, and VM extensions carry forward to the Azure Local VM.

- **Azure Government Arizona region expansion (preview)**: You can now deploy and manage Azure Local deployments using the US Gov Arizona region, providing an additional Azure Government region beyond US Gov Virginia with support up to Impact Level 5 (IL5). For more information about supported regions, see [Azure requirements](../azure-local/concepts/system-requirements-23h2.md#azure-requirements).

- **Rack aware clusters with SAN (preview)**: Rack aware clusters now support disaggregated SAN deployments, enabling workload protection across two rooms with synchronized storage replication and independent compute and storage management. For more information, see [Deploy a disaggregated rack aware Azure Local cluster with SAN storage](../azure-local/deploy/deploy-rack-aware-cluster-storage-area-network.md).

- **Disk witness for SAN deployments**: You can now configure disk witness for SAN deployments directly in the Azure portal deployment wizard, helping enable rack aware clusters with SAN. For more information, see [Deploy Azure Local using the Azure portal for disaggregated deployments](../azure-local/deploy/deploy-via-portal-disaggregated.md).

- **Composed ISO refresh cadence**: Composed ISO releases now follow a semiannual cadence instead of a monthly one. This change aligns ISO releases with OEM validation and release cycles. When you download the OS from the Azure portal, the **Software version** dropdown might list only one version. This is expected. It's the current baseline image for new deployments. Monthly feature and security updates continue to be available. After you deploy from the baseline image, apply the latest updates to bring your system to the current solution version. For more information, see [About updates for Azure Local](update/about-updates-23h2.md). To deploy a specific solution version, see [Register Azure Local](deploy/deployment-with-azure-arc-gateway.md).

- **Provisioned Machine resources**: Starting with this release, the Azure portal automatically creates a Provisioned Machine resource for each Azure Arc-enabled server in an Azure Local cluster, using the same resource name. These resources are created and managed automatically. No action is required, and you shouldn't delete them.

- **Per-node iSCSI configuration**: You can now configure iSCSI for each node directly in the Azure portal deployment wizard, simplifying SAN deployments and reducing manual setup. For more information, see [Deploy Azure Local using the Azure portal for disaggregated deployments](../azure-local/deploy/deploy-via-portal-disaggregated.md).

- **Update proxy settings (preview)**: Starting with this release, you have two preview options for changing how an existing Azure Local instance routes outbound traffic. For more information, see [Update proxy settings](../azure-local/manage/update-proxy-settings.md).

- **Enable Azure Arc gateway after deployment (preview)**: You can now enable Azure Arc gateway on an existing Azure Local instance after deployment. For more information, see [Enable Azure Arc gateway after deployment](../azure-local/manage/enable-arc-gateway-after-deployment.md).

- **Change outbound connectivity from public to private path (preview)**: Starting with Azure Local 2610, you can move an existing Azure Local instance from public-path connectivity to the Azure Local private path architecture. For more information, see [Move Azure Local from public path to private path connectivit](../azure-local/manage/move-public-path-to-private-path.md).

- **Confidential VMs on Azure Local with AMD SEV-SNP now generally available**: Confidential VMs powered by AMD SEV-SNP on AMD Genoa platforms are now generally available on Azure Local. This capability provides workload attestation and memory encryption to help protect VMs and strengthen security for sensitive workloads.

- **Combined OS and SBE CAU updates**: You can now update the operating system and OEM firmware and drivers in a single coordinated Cluster-Aware Updating (CAU) run, helping reduce update time and minimize workload disruption.

- **Security updates**: Starting in November 2026, operating system (OS) latest cumulative update (LCU) and .NET updates are released the same week as Patch Tuesday, helping you address vulnerabilities sooner and maintain compliance without waiting for a broader cumulative or feature release. The update experience depends on the Azure Local solution version currently installed:

    - **Systems already running the latest Azure Local release**: The security updates function as security-only updates.
    - **Systems running an applicable older Azure Local release**: Installing the security updates also applies all the required Azure Local security updates to bring the system to the target security release version.
    - **Supported update paths**: Security updates can only be applied through supported update paths.

- **Use built-in RBAC roles to manage infrastructure in Azure Local (preview)**: With this release, you can use Azure role-based access control (RBAC) to manage access to infrastructure resources in Azure Local. Currently, the built-in infrastructure roles apply only to GPU infrastructure. These roles help separate GPU infrastructure administration from workload administration and support least-privilege access. For more information, see [Use built-in RBAC roles to manage infrastructure in Azure Local (preview)](../azure-local/manage/assign-infrastructure-rbac-roles.md).

- **New role for filtering logs**: With this release, the new `SANDiagnostics` role lets you collect SAN storage diagnostics, including MPIO, Fibre Channel and iSCSI initiators, disks, volumes, Cluster Shared Volumes, iSCSI target reachability, event logs, and cluster logs. For more information, see [Roles available for filtering logs](../azure-local/manage/collect-logs.md#roles-available-for-filtering-logs).

- **New Get-SolutionHealthSummary PowerShell command**: With this release, the new `Get-SolutionHealthSummary` command lets you get a concise summary of the most recent solution health check results, highlighting critical and important health issues that you should immediately address. For more information, see [Use the Get-SolutionHealthSummary PowerShell command](./manage/use-get-solution-health-summary-powershell-command.md).

- **Security improvements**:
    - **Expanded security baseline coverage**: Azure Local continues to deepen its alignment with industry security benchmarks. Starting in 2610, the security baseline grows to 429 evaluated settings, up from 408, extending coverage against CIS and DISA STIG recommendations. The expanded baseline applies automatically to new deployment as well as updated with this release. For more information, see [Manage security defaults for Azure Local](../azure-local/manage/manage-secure-baseline.md).
    - **Customize the security baseline while keeping drift control**: Until now you could adjust only a small set of security toggles. Starting in 2610, you can customize the security baseline settings, and drift control keeps enforcing them. Guardrails determine whether a change is permitted, and the settings critical to system integrity stay protected. For more information, see [Manage security defaults for Azure Local](../azure-local/manage/manage-secure-baseline.md).
    - **Application Control cmdlets aligned to App Control for Business**: Microsoft retired the Windows Defender Application Control name in favor of App Control for Business. Starting in 2610, the Azure Local cmdlets for this capability are renamed to match. Your existing scripts continue to work. For more information, see [Manage Application Control settings with PowerShell](../azure-local/manage/manage-wdac.md#manage-application-control-settings-with-powershell).
  
- **HciSvc2 service**: Starting with version 2610, Azure Local uses HciSvc2 instead of HciSvc. We don't expect this change to have any impact. Don't manually start HciSvc.

::: moniker-end

::: moniker range="=azloc-2609"

## Features and improvements in 2609

The September 2026 release of hyperconverged deployments of Azure Local is version **12.2609.1003.7**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:
  - In the 2609 release, all new and existing deployments of Azure Local run the new OS version **26100.33438** (download from the Azure portal).
  - You also need a driver that's compatible with OS version **26100.33438** or Windows Server 2025.
  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:
  - This build uses .NET version **8.0.31** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.12** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **PowerShell updates**: This build uses PowerShell version 7.6.5 (built on .NET 10). For more information, see [PowerShell 7.6 changelog](https://github.com/PowerShell/PowerShell/blob/master/CHANGELOG/7.6.md).

<!--Keep the following Azure Migrate entry until Azure Migrate updates are included in the standard Azure Local release process.-->

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](../azure-local/migrate/migrate-whats-new.md). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

- **Automatic backup of system-level secrets (preview)**: With this release, you can automatically back up system-level secrets, such as Trusted Launch virtual machine keys, BitLocker recovery keys, and other sensitive information, to an Azure Key Vault instance that serves as a backup key vault. If data loss occurs, you can use the backup key vault for disaster recovery. For more information, see [Automatic key backup (preview)](../azure-local/manage/trusted-launch-vm-overview.md#automatic-key-backup-preview).

- **Local Identity with Azure Key Vault**:
    - **Internal DNS (preview)**: In this release, you can deploy Azure Local by using Local Identity with internal DNS. For more information, see [Deploy with Internal DNS](../azure-local/deploy/deployment-local-identity-with-key-vault.md#deploy-with-internal-dns-preview).
    - **Admin setup**: This release introduces a PowerShell-based local identity management solution that uses certificate-based authentication and integrates with Azure Key Vault. For more information, see [Managing local identity with Azure Key Vault clusters](../azure-local/deploy/deployment-local-identity-with-key-vault.md#managing-local-identity-with-azure-key-vault-clusters).

- **Documentation updates**: The following notable documentation updates are available in this release:
    - **TOC modernization**: The Azure Local documentation experience now features a new scenario-based structure, improved navigation, and a [Find your deployment type](../azure-local/plan/find-your-deployment-type.md) entry point to help you quickly find the right deployment and management guidance.
    - **Private path network for Azure Local documentation**: New documentation is available for planning and deploying private path network configurations. For more information see [What is the private path network for Azure Local?](../azure-local/concepts/private-path-network-overview.md) and [Register Azure Local with Azure Arc gateway and private path](../azure-local/deploy/deployment-with-azure-arc-gateway-private-path.md).

::: moniker-end

::: moniker range="=azloc-2608"

## Features and improvements in 2608

The August 2026 release of hyperconverged deployments of Azure Local is version **12.2608.1003.9**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:
  - In the 2608 release, all new and existing deployments of Azure Local run the new OS version **26100.33296** (download from the Azure portal).
  - You also need a driver that's compatible with OS version **26100.33296** or Windows Server 2025.
  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:
  - This build uses .NET version **8.0.30** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.11** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **PowerShell updates**:
  - This build uses PowerShell version **7.6.4** (built on .NET 10). For more information, see [PowerShell 7.6 changelog](https://github.com/PowerShell/PowerShell/blob/master/CHANGELOG/7.6.md).

<!--Keep the following Azure Migrate entry until Azure Migrate updates are included in the standard Azure Local release process.-->

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](../azure-local/migrate/migrate-whats-new.md). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

- **Azure Local VMs**:

  - **Graceful VM shutdown**: The Azure portal now provides Shut down (recommended) and Turn off options for Azure Local VMs. Shut down gracefully powers down the guest operating system before turning off the VM, while Turn off immediately powers off the VM. Requires Azure Local version 2604 or later.

  - **Azure Arc Site Manager (preview)**: View and manage Azure Local VMs across sites from a centralized Azure Arc Site Manager experience, with Kubernetes cluster support also available.

- **Add node via Azure portal (preview)**: You can now add nodes to an existing Azure Local cluster directly from the Azure portal with a new guided scale-out experience. For more information, see [Add a node on Azure Local](../azure-local/manage/add-server.md).

- **Update workflow changes**:
  - This release introduces the prepare updates workflow, allowing you to prepare updates now and install them at a later time.
  - Feature updates now include a new update state, **Pending OEM Validation**, indicating that the update is awaiting OEM validation before it can proceed.

- **GPU Management from Azure (preview)**: Manage and monitor GPU resources in Azure Local from Azure, including centralized GPU inventory, partition configuration, GPU assignment to workloads, and lifecycle management of GPU-accelerated workloads. For more information, see [Manage GPU fabric resources in Azure Local (preview)](../azure-local/manage/gpu-manage-fabric-resources.md).

::: moniker-end

::: moniker range="=azloc-2607"

## Features and improvements in 2607

The July 2026 release of hyperconverged deployments of Azure Local is version **12.2607.1003.73**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:
  - In the 2607 release, all new and existing deployments of Azure Local run the new OS version **26100.33158** (download from the Azure portal).
  - You also need a driver that's compatible with OS version **26100.33158** or Windows Server 2025.
  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:
  - This build uses .NET version **8.0.29** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.10** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **Azure Local VMs**:

  - **DNS server and gateway appliances for workloads can be deployed as Azure Local VMs (GA)**: You can now assign Azure Local VMs the DNS server or gateway IP address of a workload logical network. This capability enables you to host Active Directory Domain Services (AD DS) and DNS services, or Network Virtual Appliance (NVA) gateway appliances, directly on Azure Local. This capability isn't supported on clusters that use Software Defined Networking (SDN) enabled by Azure Arc.

  - **Full file system location displayed for storage paths**: The storage path property now displays the complete file system location, including the GUID folder, for both existing and new storage paths. This change helps you see exactly where workloads are placed.

- **Azure Migrate**:

  Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

  - **New built-in roles for Azure Local migrations**: Azure Migrate introduces new Azure role-based access control (RBAC) roles that provide purpose-built access for configuring, performing, and monitoring Azure Local migrations. For more information, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md).

  - **Terraform support for replication and migration (preview)**: You can now use Terraform to replicate and migrate VMs to Azure Local through Azure Migrate. This feature is currently in preview. For more information, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md).

- **SAN integration using iSCSI is now generally available (GA) for hyperconverged deployment**: You can now integrate external storage area network (SAN) storage from supported vendors with Azure Local using Internet Small Computer Systems Interface (iSCSI), in addition to Fibre Channel (FC). For more information, see [Connect an external storage array to Azure Local](./deploy/enable-external-storage.md).

- **Confidential VM on Azure Local (preview)**: Confidential VM functionality is now in public preview on Azure Local, powered by AMD SEV-SNP technology. This capability extends workload attestation and memory-encryption protections to your VMs.

- **Security baseline enforces 14-character minimum password length**: Starting with this release, the security baseline enforces a 14-character minimum password length for local account password requirements. This change helps align with security industry standards and compliance with the Azure Security Baseline applicable to the solution.

- **Disaggregated deployments**:

  - **SAN integration using iSCSI is now generally available (GA) for disaggregated deployment**: Azure Local now supports iSCSI-connected external SAN storage in disaggregated deployments. This enables customers to connect and manage supported SAN arrays over iSCSI, expanding storage connectivity options beyond Fibre Channel. For more information, see [Install the Azure Local operating system for disaggregated deployments](./deploy/deployment-install-os-disaggregated.md).

  - **Disaggregated deployment validation**: Machine validation now fails for disaggregated deployments that use external storage area networks (SANs) from unsupported vendors. The deployment wizard also prevents selection of unsupported vendor logical unit numbers (LUNs). For more information, see [Vendor array-side configuration](./deploy/enable-external-storage.md#vendor-array-side-configuration).

  - **Configure local availability zones for disaggregated deployments**: You can now use PowerShell to configure local availability zones for disaggregated deployments, and use the Azure portal to create Azure Local VMs within those zones. For more information, see [Configure local availability zones for disaggregated deployments](./manage/configure-local-availability-zones-disaggregated.md).

- **Update management**:

  - **Download update packages directly from the Azure portal**: You can now download Azure Local update packages directly from the Azure portal. This capability improves support for limited-connectivity and offline update scenarios. For more information, see [Import and discover update packages for limited connectivity](./update/import-discover-updates-offline-23h2.md).

  - **Updates for newer versions**: You might now see newer versions of your currently installed version offered as updates. You can review the changes to determine applicability.

::: moniker-end

::: moniker range="=azloc-2606"

## Features and improvements in 2606

The June 2026 release of hyperconverged deployments of Azure Local is version **12.2606.1003.205**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:
  - In the 2606 release, all new and existing deployments of Azure Local run the new OS version **26100.32995** (download from the Azure portal).
  - You also need a driver that's compatible with OS version **26100.32995** or Windows Server 2025.
  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:
  - This build uses .NET version **8.0.28** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.9** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

::: moniker-end

::: moniker range="=azloc-previous"

## Features and improvements in 2605

The May 2026 release of hyperconverged deployments of Azure Local is version **12.2605.1003.1003**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:

  - In the 2605 release, all new and existing deployments of Azure Local run the new OS version **26100.32860** (download from the Azure portal).

  - You also need a driver that's compatible with OS version **26100.32860** or Windows Server 2025.

  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:

  - This build uses .NET version **8.0.27** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.8** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **SAN integration using iSCSI (preview)**: You can now integrate external storage area network (SAN) storage from supported vendors with Azure Local using Internet Small Computer Systems Interface (iSCSI), in addition to Fibre Channel (FC). This feature is currently in preview. For more information, see [Connect an external storage array to Azure Local](./deploy/enable-external-storage.md).

- **GPU metrics**: You can now monitor GPU metrics in Azure Local for GPUs configured using GPU Partitioning (GPU-P). For more information, see [Metrics for GPU](../azure-local/manage/monitor-cluster-with-metrics.md#metrics-for-gpu).

- **Azure Migrate now supports migrating to Azure Local instances that use external (SAN) storage**: You can migrate VMs to Azure Local instances that use external Storage Area Network (SAN) storage, including volumes configured as NTFS. For more information, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#may-2026). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2604

The April 2026 release of hyperconverged deployments of Azure Local is version **12.2604.1003.1005**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:
  - In the 2604 release, all new and existing deployments of Azure Local run the new OS version **26100.32690** (download from the Azure portal).

  - You also need a driver that's compatible with OS version **26100.32690** or Windows Server 2025.

  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**:

  - This build uses .NET version **8.0.26** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

  - This build uses .NET version **10.0.6** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 10.0](https://dotnet.microsoft.com/download/dotnet/10.0).

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.31.12, 1.31.13, 1.32.8, 1.32.9, 1.33.4, 1.33.5. Kubernetes version 1.30 is no longer supported.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2602).

- **Disaggregated deployments for Azure Local**: Starting with this release, you can deploy Azure Local using Storage Area Network (SAN) storage only. This architecture enables independent scaling of storage and compute, allowing clusters to scale beyond 16 nodes. For more information, see [Disaggregated deployment](./overview/disaggregated-overview.md).

- **SAN support for Azure Local**: SAN storage is now generally available for Azure Local. You can attach SAN storage and use it alongside Storage Spaces Direct. For more information, see [attaching SAN storage](./deploy/enable-external-storage.md).

- **Local identity with Key Vault**: Starting with this release, local identity with Key Vault is generally available. For more information, see [Deploy Azure Local using local identity with Azure Key Vault](./deploy/deployment-local-identity-with-key-vault.md).

- **Manage update settings for Azure Local**: Starting with this release, you can control how updates are applied to Azure Local. For more information, see [update setting](./update/update-settings.md).

- **Domain join prior to deployment**: Starting with this release, domain join prior to deployment is supported. For more information, see [domain join prior to deployment](./deploy/deployment-install-os.md).

- **Validation improvements**: Validation time during deployment and update is reduced by up to 50%. Validation now resumes from the point of failure (within a three‑hour window) instead of starting over. If validation already ran and completed within a three-hour window, the "Validate environment" step during deployment has an 'Unknown' status.

- **Deployment performance improvements**: Deployment duration is now consistent for clusters of up to 8 nodes, with an overall time reduction of up to 40%.

- **Rack aware clustering**: Rack‑aware clustering now supports deployments using local identity with Azure Key Vault. For more information, see [Generally available or supported services](./deploy/deployment-local-identity-with-key-vault-overview.md#generally-available-or-supported-services).

- **GPU acceleration for Azure Local VMs general availability**: GPU acceleration for Azure Local VMs is now generally available. Azure Local supports attaching or detaching full GPUs (DDA) or GPU partitions (GPU‑P) to Azure Local VMs during creation or as a Day‑2 operation using the Azure CLI or Azure portal. For more information, see [Manage GPUs via Discrete Device Assignment](./manage/gpu-manage-via-device.md).

- **Enhanced data disk management experience in the Azure portal**: You can now create new data disks at the cluster level with a richer disk overview experience, along with overall visual and usability improvements across disk management workflows. Additionally, from the Azure Local VM view, you can now attach existing disks to your VM.

- **Enhanced Azure Marketplace image navigation in the Azure portal**: When creating a new VM image, the list of Azure Marketplace images available for download now opens in a full page view to make it easier to view and select images.

- **Graceful stop and restart by default for Azure Local VMs (CLI only)**: Azure Local VM stop and restart operation now performs a graceful shutdown by default. To use this feature via the Azure CLI, ensure the `stack-hci-vm` extension is updated (`az extension update --name "stack-hci-vm"`).To bypass the shutdown, use the `--skip-shutdown` flag when restarting the VM.

- **Enable or disable SDN management per network interface**: Azure Local now supports enabling or disabling SDN management for individual network interfaces. Use the `--bypass-sdn-policies` flag to configure this behavior. To use this feature via the Azure CLI, ensure the `stack-hci-vm` extension is updated (`az extension update --name "stack-hci-vm"`).

- **Security baseline improvements**: A user logon text and banner help comply with DISA STIG and CIS requirements. The new settings are protected by drift control; to customize the values, first disable drift control. For more information, see [Manage security defaults for Azure Local](./manage/manage-secure-baseline.md).

- **Azure Migrate now supports Azure CLI for replication and migration (preview)**: You can use Azure CLI to replicate and migrate VMs to Azure Local, which enables automation and scripting for migration workflows. For more information, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#april-2026). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2603

The March 2026 release of hyperconverged deployments of Azure Local is version **12.2603.1002.500**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and bug fixes.

- **OS changes**:

  - In the 2603 release, all new and existing deployments of Azure Local run the new OS version **26100.32522** (download from the Azure portal).

  - You also need a driver that's compatible with OS version **26100.32522** or Windows Server 2025.

  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**: This build uses .NET version **8.0.25** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.31.12, 1.31.13, 1.32.8, 1.32.9, 1.33.4, 1.33.5. Kubernetes version 1.30 is no longer supported.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.
  - Support for [Windows Server 2019 SKU for node pools](https://techcommunity.microsoft.com/blog/containers/announcing-the-3-year-retirement-of-windows-server-2019-on-azure-kubernetes-serv/3777341) ends in March 2026.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2602).

- **Support for NVIDIA RTX PRO 6000 Blackwell Server Edition GPU on Azure Local**: Starting with this release, NVIDIA RTX PRO 6000 GPU is supported on Azure Local VMs and Azure Kubernetes Service (AKS) enabled by Azure Arc. This feature allows you to run GPU-accelerated workloads on Azure Local using NVIDIA RTX PRO 6000 GPUs. For more information, see [Prepare GPUs for Azure Local instance](./manage/gpu-preparation.md).

- **Improved Secure Boot Certificate readiness**: Starting with this release, Azure Local orchestrates Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](./manage/manage-secure-boot-updates.md).

- **Simplified machine provisioning**: Starting with this release, use simplified machine provisioning to install the OS and register your Azure Local machines together in a single streamlined process. For more information, see [Simplified machine provisioning](./deploy/simplified-machine-provisioning.md).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#march-2026). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2602

The February 2026 release of hyperconverged deployments of Azure Local is version **12.2602.1002.501**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and other bug fixes.

- **OS changes**:

  - In the 2602 release, all new and existing deployments of Azure Local run the new OS version **26100.32370** (download from the Azure portal).

  - You also need a driver that's compatible with OS version **26100.32370** or Windows Server 2025.

  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- **.NET updates**: This build uses .NET version **8.0.24** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.31.12, 1.31.13, 1.32.8, 1.32.9, 1.33.4, 1.33.5. Kubernetes version 1.30 is no longer supported.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.
  - Support for [Windows Server 2019 SKU for node pools](https://techcommunity.microsoft.com/blog/containers/announcing-the-3-year-retirement-of-windows-server-2019-on-azure-kubernetes-serv/3777341) ends in March 2026.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2602).

- **Enhanced update workflow from the Azure portal**: Starting with this release, the update workflow from the Azure portal now provides richer, more detailed information.

- **End of Windows Server Subscription and Extended Security Updates (ESU) purchases for OS version 20349.xxxx (22H2)**: If running OS version 20349.xxxx (version 22H2), you can no longer purchase Windows Server Subscription or ESU.

- **Drift detection**: Starting with this release, the drift detection framework identifies configuration deviations, improves troubleshooting, and helps reduce configuration-related issues in your Azure Local environment. For more information, see [Drift detection](./manage/drift-detection.md).

- **Azure Migrate now preserves Secure Boot settings during migration**: For eligible UEFI (Generation 2) VMs, Secure Boot settings are preserved when you migrate to Azure Local, helping maintain workload security posture. For more information, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#february-2026). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2601

The January 2026 release of hyperconverged deployments of Azure Local is version **12.2601.1002.503**. For more information, see [Release information summary](./release-information-23h2.md).
This release includes various reliability improvements and other bug fixes.

- **OS changes**:

  - In the 2601 release, all new and existing deployments of Azure Local run the new OS version **26100.32230** (download from the Azure portal).

  - You also need a driver that's compatible with OS version **26100.32230** or Windows Server 2025.

  - For Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog), the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get a compatible OS image and a compatible driver.

- Build **12.2601.1002.503** improves system reliability by addressing several bugs across core workflows. If you already deployed or updated to **12.2601.1002.38**, no further action is needed. Both **12.2601.1002.38** and **12.2601.1002.503** are supported builds.

- **.NET updates**: This build uses .NET version **8.0.22** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Infrastructure logical network surfaced in Azure portal**: The infrastructure logical network created during Azure Local deployment is now visible in the Azure portal. This visibility allows administrators to review the infrastructure network configuration. This change also acts as a safeguard against accidental workload provisioning on the network reserved for Azure Local infrastructure.

    For more information, see [About infrastructure logical network for Azure Local VMs](./manage/manage-logical-networks.md#about-infrastructure-logical-network).

- **VMConnect for Azure Local VMs (Preview)**: Starting with 2601 release, you can connect to Windows and Linux based Azure Local VMs that don't have network connectivity or have boot failures.

    For more information, see [VMConnect for Azure Local VMs](./manage/connect-arc-vm-using-ssh.md#connect-to-an-azure-local-vm-using-vm-connect-preview).

- **Unique ID for data disks**: In 2601 release, you can identify data disks on your Azure Local instance with a new property called **Unique ID**. The unique ID matches the `UniqueId` of the data disk (`Get-Disk | Select-Object UniqueId`).

- **Rack aware clustering General Availability (GA)**: Rack aware clustering is now generally available. This feature allows you to define local availability zones based on physical racks in your datacenter, enhancing the resilience of your cluster against rack-level failures.

    For more information, see [Rack aware clustering](concepts/rack-aware-cluster-overview.md).

- **Diagnostics log collection in Azure portal**: You can now collect diagnostics logs directly from the Azure portal to help with support investigations. This change eliminates the need to manually gather logs from individual nodes.

- **Drift detection for Azure PowerShell modules and Azure Command-line Interface (CLI)**: This release adds the Drift Detection framework, enabling Azure Local to continuously validate component level state against the baseline of approved component versions and configurations. The system detects version mismatches during both deployment and runtime by comparing installed component metadata to that of the baseline. Administrators can manually trigger validation using the `Invoke-AzStackHciVSRDriftDetectionValidation` cmdlet to generate detailed drift reports for build components.

- **Dynamic Root of Trust for Measurement (DRTM) settings for 2504 deployments**: Starting with 2601 release, DRTM is enabled on Azure Local instances deployed prior to 2504, and those instances transition from Static Root of Trust for Measurement (SRTM) to DRTM to defend against the firmware level attacks. New deployments since 2504 have DRTM enabled by default.

    For more information, see [Defend against firmware level attacks](/windows-server/security/secured-core-server#defend-against-firmware-level-attacks).

- **Enable 26100.XXXX (24H2) security baseline for existing Azure Local deployments**: Starting with 2601 release, customers who perform the solution upgrade on an existing deployment can now match the security posture of newly deployed systems (post-upgrade actions) with new cmdlets to apply 26100.XXXX security baseline.

- **Pre-upgrade CredSSP validation**: To ensure successful upgrades, a new pre-upgrade check is added that validates that CredSSP isn't disabled on existing Azure Local instances.

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.30.13, 1.30.14, 1.31.9, 1.31.10, 1.32.5, 1.32.6.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.
  - Support for [Windows Server 2019 SKU for node pools](https://techcommunity.microsoft.com/blog/containers/announcing-the-3-year-retirement-of-windows-server-2019-on-azure-kubernetes-serv/3777341) ends in March 2026.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2510).

- **Azure Migrate now supports registering a new target appliance**: If the original target appliance becomes unresponsive or enters a bad state, you can register a new one and continue migrations without creating a new Azure Migrate project. For more information, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#january-2026). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2512

The December 2025 release of hyperconverged deployments of Azure Local is version **12.2512.1002.16**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes various reliability improvements and other bug fixes.

- **OS changes**:

  - The 2504 release introduced a new operating system for Azure Local deployments. From 2512 onwards, all new and existing deployments of Azure Local run the new OS version **26100.7462**. You can download the 2512 OS image from the Azure portal.

    - You also need a driver that's compatible with OS version **26100.7462** or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image that's compatible with **12.2512.1002.16** and a driver that's compatible with OS version **26100.7462** or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.22** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Simplified cluster registration during deployment**: Starting with this release, Azure Local cluster deployments don't use a Service Principal Name (Microsoft Entra ID App) with a self-signed certificate. Instead, the cluster uses system-assigned managed identity (SMI) to authenticate itself with Azure.
    For more information, see [Validate and deploy the system via Azure portal](./deploy/deploy-via-portal.md#verify-a-successful-deployment).

- **Support for NVIDIA L-series GPU on AKS on Azure Local (preview)**: Starting with this release, NVIDIA L-series GPU is supported on Azure Kubernetes Service (AKS) enabled by Azure Arc on Azure Local. This preview feature allows you to run GPU-accelerated workloads on AKS clusters deployed on Azure Local using NVIDIA L-series GPUs.

    For more information, see [Azure Kubernetes Service (AKS) enabled by Azure Arc](/azure/aks/aksarc/aks-overview#about-aks-on-azure-local).

- **Documentation updates**: The noteworthy changes include the following new articles or articles with major updates:
  - [SDN upgrade infrastructure](./manage/upgrade-sdn.md) guidance is released.
  - Azure Stack HCI renaming banners added to the top of the feature overview articles were removed. This change was consistent with Azure portal updates that removed the renaming banners.

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.30.13, 1.30.14, 1.31.9, 1.31.10, 1.32.5, 1.32.6.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.
  - Support for [Windows Server 2019 SKU for node pools](https://techcommunity.microsoft.com/blog/containers/announcing-the-3-year-retirement-of-windows-server-2019-on-azure-kubernetes-serv/3777341) ends in March 2026.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2510).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#december-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2511

The November 2025 release of hyperconverged deployments of Azure Local is version **12.2511.1002.502**. For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS changes**:

  - The 2504 release introduced a new operating system for Azure Local deployments. From 2511 onwards, all the new and existing deployments of Azure Local run the new OS version **26100.7171**. You can download the 2511 OS image from the Azure portal.

    - You also need a driver that's compatible with OS version **26100.7171** or Windows Server 2025. If a compatible driver isn't available, use the 2503 image.

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image that's compatible with **12.2511.1002.502** and a driver that's compatible with OS version **26100.7171** or Windows Server 2025.

- Build **12.2511.1002.502** improves the reliability of deploy and update admin actions. If you already deployed or updated to **12.2511.1002.5**, no further action is needed. Both **12.2511.1002.5** and **12.2511.1002.502** are supported builds.

- **.NET updates**: This build uses .NET version **8.0.22** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.30.13, 1.30.14, 1.31.9, 1.31.10, 1.32.5, 1.32.6.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.
  - Support for [Windows Server 2019 SKU for node pools](https://techcommunity.microsoft.com/blog/containers/announcing-the-3-year-retirement-of-windows-server-2019-on-azure-kubernetes-serv/3777341) ends in March 2026.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2510).

- This release includes various reliability improvements and other bug fixes.

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#november-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2510

There are two 2510 releases for October. Here are the details of each release:

| Solution version | OS version |
| --------- | --------- |
| 12.2510.1002.531 | 26100.6899 |
| 11.2510.1002.93 | 25398.1913 |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS changes**:

  - The 2504 release introduced a new operating system for Azure Local deployments. For 2510, all the new deployments of Azure Local run the new OS version **26100.6899**. You can download the 2510 OS image from the Azure portal.

    - You also need a driver that's compatible with OS version **26100.6899** or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

    - Existing deployments of Azure Local continue to use OS version **25398.1913**. For more information, see [Release information summary](./release-information-23h2.md).

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image that's compatible with **12.2510.1002.531** and a driver that's compatible with OS version **26100.6899** or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.21** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Azure Local rack aware clustering (Preview)**: Azure Local now supports rack aware clustering. This Preview feature allows you to define local availability zones based on physical racks in your datacenter, enhancing the resilience of your cluster against rack-level failures. For more information, see [Rack aware clustering](concepts/rack-aware-cluster-overview.md).

- **Upgrade**: Starting with this release, solution upgrade from 11.2510 to 12.2510 is available to everyone and no longer requires you to opt in. The reliability of the upgrade orchestration is also improved.
  - If you're already on 11.2510.1002.87, you can apply the OS upgrade to 12.2510.1002.531.
  - If you aren't on 11.2510.1002.87, you can update to 11.2510.1002.93 first before applying the upgrade to 12.2510.1002.531.

<!--- **Deployment**: Starting with this release, you can domain join your machines before deployment. If you choose to domain join machines before deployment, you must add the deployment user to the local Administrators group on each machine. For more information, see [Domain join before deployment](./deploy/deployment-install-os.md#domain-join-before-deployment).-->

- **Azure Local VM updates**:
  - **Software Defined Networking (SDN)**: SDN enabled by Azure Arc on Azure Local is now generally available. This feature allows you to create and manage network security groups (NSGs) and network security rules for your Azure Local VMs, providing enhanced network security and segmentation capabilities.

       For more information, see [Software Defined Networking (SDN) enabled by Azure Arc](./concepts/sdn-overview.md).

  - **Trusted Virtual Machine (Trusted VM) guest attestation (Preview)** - Azure Local 2510 release introduces guest attestation (also known as boot integrity verification) for Azure Local virtual machines with Trusted launch.

       This Preview feature lets you verify that the virtual machine starts in a well known good state by checking the integrity of the entire boot chain.  This helps detect any unexpected changes to the boot chain (firmware, OS boot loader, and drivers).

       For more information, see [Trusted VM guest attestation](manage/trusted-launch-guest-attestation.md).

- **Azure Local deployment using local identity**: This feature moved from Limited Preview to Preview. There were many changes made to the documentation for deploying Azure Local using local identity with Azure Key Vault, including:
  - Revised instructions for updating Azure Key Vault in Azure Local environments.
  - Added a new section on tool compatibility in Azure Local environments configured with Azure Key Vault.
  - Added a new FAQ section to address common questions.
    For more information, see [Deploy Azure Local using local identity with Azure Key Vault](./deploy/deployment-local-identity-with-key-vault.md).

- **Azure Migrate for VMware VM migration to Azure Local is generally available**: You can migrate your VMware VMs to Azure Local using Azure Migrate. For more information, see [Overview of Azure Migrate based VMware migration for Azure Local](./migrate/migration-azure-migrate-vmware-overview.md) and [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#october-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

- **OEM image support for registration** - OEM images are now supported for registration of Azure Local machines for both proxy and without proxy scenarios. For more information, see [Register with Arc gateway](./deploy/deployment-with-azure-arc-gateway.md) and [Register without Arc gateway](./deploy/deployment-without-azure-arc-gateway.md).

- **AKS enabled by Azure Arc changes**:
  - This release supports the following Kubernetes versions: 1.30.13, 1.30.14, 1.31.9, 1.31.10, 1.32.5, 1.32.6.
  - Support for Kubernetes version 1.32 is introduced. Kubernetes version 1.29 is no longer supported.
  - KMS v1 is deprecated soon. KMS v2 is included in this Azure Local release. Plan on redeploying your clusters by using KMS v2.
  - Support for [Windows Server 2019 SKU for node pools](https://techcommunity.microsoft.com/blog/containers/announcing-the-3-year-retirement-of-windows-server-2019-on-azure-kubernetes-serv/3777341) ends in March 2026.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2510).

<!--- **Documentation updates**: The noteworthy changes include the following new articles or articles with major updates:-->

## Features and improvements in 2509

There are two 2509 releases for September. Here are the details of each release:

| Solution version | OS version |
| --------- | --------- |
| 12.2509.1001.22 | 26100.6584 |
| 11.2509.1001.21 | 25398.1849 |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS changes**:

  - The 2504 release introduced a new operating system for Azure Local deployments. For 2509, all the new deployments of Azure Local run the new OS version **26100.6584**. You can download the 2509 OS image from the Azure portal.

    - You also need a driver that's compatible with OS version **26100.6584** or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

    - Existing deployments of Azure Local continue to use OS version **25398.1849**. For more information, see [Release information summary](./release-information-23h2.md).

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image that's compatible with **12.2509** and a driver that's compatible with OS version **26100.6584** or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.20** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Update and upgrade changes**: Starting with this release, you can opt in to update the solution version 11.25xx (running OS 25398.xxx) to solution version 12.25xx (running OS 26100.xxxx). For more information, see [Opt in update to Azure Local solution versions 12.25x](./update/update-opt-enable.md).

- **Azure Local VM updates**:
  - **Enhanced storage path deletion workflow** - Starting with this release, you can view all the dependent resources linked to a storage path before deletion. Azure portal lets you delete both the storage path and its dependent resources in a single, streamlined action, making cleanup faster and more intuitive.
  - **Live update memory of an Azure Local VM** - You can now live update (VM remains running) the memory of a VM. A restart might be required only if the guest OS doesn't support live memory updates.

- **AKS enabled by Azure Arc changes**:
  - The default OS disk size for the AKS VM is increased from 100 GB to 200 GB. A larger OS disk size offers flexibility on the size of the containerized workloads.
  - Starting with this release, the download of Windows VHD images is disabled by default.
  - This release supports the following Kubernetes versions: 1.29.12, 1.29.13, 1.30.8, 1.30.9, 1.31.4, 1.31.5.
  - Support for Kubernetes minor version 1.29 ends with this 2509 release.
  - KMS v1 is deprecated. We're adding support for KMS v2 in an upcoming Azure Local release.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local.

    For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2509).

- **Azure Local deployment using local identity** include zone name for both external and internal DNS servers.

- **Documentation updates**: The noteworthy changes include the following new articles or articles with major updates:

  - **Upgrade and update docs changes** include new articles and major updates to existing articles:
    - [**Opt in update to Azure Local solution versions 12.25x**](./update/update-opt-enable.md) is released.
    - [**Install solution upgrade on Azure Local using Azure Resource Manager template**](./upgrade/install-solution-upgrade-azure-resource-manager-template.md) is released.
    - [**ARM template parameters**](./deploy/deployment-azure-resource-manager-template.md#arm-template-parameters-reference) reference is added.
    - [**Update best practices**](./update/update-best-practices.md) is released.

  - **Azure Local VM doc changes** include:
    - **Disaster recovery for Azure Local VMs**: A new node in TOC **Implementing disaster recovery** is created consisting of four new articles and one updated article. These articles include [Disaster recovery overview](./manage/disaster-recovery-overview.md), [Infrastructure resiliency](./manage/disaster-recovery-infrastructure-resiliency.md), [Virtual machine resiliency overview](./manage/disaster-recovery-vm-resiliency.md), [Use Azure Site Recovery](./manage/azure-site-recovery.md), and [Workloads resiliency](./manage/disaster-recovery-workloads-resiliency.md).
    - **VM images**: For Azure Local VMs, two new articles are released including [Prepare Ubuntu Azure Marketplace image](manage/virtual-machine-azure-marketplace-ubuntu.md) and [Prepare RHEL Azure Marketplace image](manage/virtual-machine-azure-marketplace-red-hat.md).
  - A troubleshooting section is added for issues in [Add-server](./manage/add-server.md) and [Repair-server](./manage/repair-server.md) articles.

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#september-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2508

There are two 2508 releases for August. Here are the details of each release:

| Solution version | OS version |
| --------- | --------- |
| 12.2508.1001.52 | 26100.4946 |
| 11.2508.1001.51 | 25398.1791 |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS changes**:

  - In the 2504 release, Microsoft introduced a new operating system for Azure Local deployments. For 2508, all the new deployments of Azure Local run the new OS version **26100.4946**. You can download the 2508 OS image from the Azure portal.

    - You also need to get the driver compatible with OS version **26100.4946** or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

    - Existing deployments of Azure Local continue to use OS version **25398.1791**. For more information, see [Release information summary](./release-information-23h2.md).

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image compatible with **12.2508** and driver compatible with OS version **26100.4946** or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.18** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Trusted Virtual Machine (Trusted VM) guest attestation**: Azure Local 2508 release introduces guest attestation (also known as boot integrity verification) for Azure Local virtual machines with Trusted launch. This feature lets you verify that the virtual machine starts in a known good state by checking the integrity of the entire boot chain. This process helps detect any unexpected changes to the boot chain (firmware, OS boot loader, and drivers) and take action if it's compromised. For more information, see [Trusted VM guest attestation](manage/trusted-launch-guest-attestation.md).

- **Deployment and upgrade changes**:
  - Starting with this release, Azure Resource Manager (ARM) deployment templates are available for previous releases.
  - With this release, preexisting cluster (Brownfield) upgrade scenarios no longer require Service Principal Name (SPN) creation and moved to managed-system identity (MSI).
  - This release includes connectivity validators that ensure that external connectivity is available for Arc registration.

- **Azure Local VM updates**:
  - **Edit DNS servers on logical networks via Azure CLI**: Starting with this release, you can modify DNS servers associated with the logical networks for Azure Local virtual machines. For more information, see [Manage DNS server configuration on logical networks](./manage/manage-arc-virtual-machine-resources.md).
  - **Save and Pause Azure Local VMs**: The ability to save and pause an Azure Local VM is available on the Azure portal. For more information, see [Save and Pause Azure Local VMs](./manage/manage-arc-virtual-machines.md#save-a-vm).
  - **Limit enforcement**: Azure portal now enforces:
    - The correct memory and vCPU limits.
    - The correct disk size limits.

- **Disconnected operations**: Azure Local now supports disconnected operations, letting you work in environments with limited or no internet connectivity. Build, deploy, and manage virtual machines (VMs) and containerized applications with select Azure Arc-enabled services from a local control plane. You get the familiar Azure portal and Azure Command-Line Interface (CLI) experience.

    For more information, see [About Disconnected operations for Azure Local](./manage/disconnected-operations-overview.md).

- **Documentation updates**: These changes include:

  - **Azure Arc gateway documentation updates**: Improved guidance on registering with and without Azure Arc gateway and with and without proxy in an easy to use layout. For more information, see [Register with Azure Arc gateway](./deploy/deployment-with-azure-arc-gateway.md) and [Register with Azure Arc](./deploy/deployment-without-azure-arc-gateway.md).
  - **Upgrade documentation updates**: Clarified steps for upgrading from previous versions of Azure Local and an easy to use layout. For more information, see [Upgrade OS for Azure Local](./upgrade/upgrade-22h2-to-23h2-powershell.md).
  - **Azure Local security book**: This book was previously available as a *pdf* and is now available as web content on Learn. For more information, see [Azure Local security book](./security-book/overview.md).

- **AKS enabled by Azure Arc changes**:

  - This release supports the following Kubernetes versions: 1.29.12, 1.29.13, 1.30.8, 1.30.9, 1.31.4, 1.31.5.
  - Support for Kubernetes minor version 1.29 ends with the 2509 release.
  - KMS v1 is deprecated. We're adding support for KMS v2 in an upcoming Azure Local release.

    Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2508).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#august-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2507

Two 2507 releases are available for July. Here are the details of each release:

| Solution version | OS version |
| --------- | --------- |
| 12.2507.1001.10 | 26100.4652 |
| 11.2507.1001.9 | 25398.1732 |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS changes**:

  - In the 2504 release, Microsoft introduced a new operating system for Azure Local deployments. For 2507, all the new deployments of Azure Local run the new OS version **26100.4652**. You can download the 2507 OS image from the Azure portal.

    - You also need to get the driver compatible with OS version **26100.4652** or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

    - Existing deployments of Azure Local continue to use OS version **25398.1732**. For more information, see [Release information summary](./release-information-23h2.md).

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS comes preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image compatible with **12.2507** and driver compatible with OS version **26100.4652** or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.18** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **AKS on Azure Local** - This release has several new features and enhancements for AKS on Azure Local. This release supports the following Kubernetes versions: 1.28.12, 1.28.14, 1.29.7, 1.29.9, 1.30.3, and 1.30.4. Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2507).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#july-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2506

There are two 2506 releases for June. Here are the details of each release:

| Solution version | OS version |
| --------- | --------- |
| 12.2506.1001.29 | 26100.4349 |
| 11.2506.1001.28 | 25398.1665 |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS changes**:

  - In the 2504 release, Microsoft introduced a new operating system for Azure Local deployments. For 2506, all the new deployments of Azure Local run the new OS version **26100.4349**. You can download the 2506 OS image from the Azure portal.

       You also need to get the driver compatible with OS version **26100.4349** or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

       Existing deployments of Azure Local continue to use OS version **25398.1665**. For more information, see [Release information summary](./release-information-23h2.md).

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image compatible with **12.2506** and driver compatible with OS version **26100.4349** or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.17** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Software-Defined Networking (SDN) enabled by Azure Arc (Preview)**: Azure Local now supports creating Networking Security Groups (NSGs), configuring Network Security Rules, and assigning them to logical networks and network interfaces. This support provides a consistent networking experience across your cloud and edge environment. For more information, see [Software-Defined Networking (SDN) enabled by Azure Arc](./concepts/sdn-overview.md).

- **Deployment changes**: To ensure consistent validation before you deploy Azure Local, deployment validators for Microsoft On-premises Cloud and Azure resource bridge are now a part of environment checker.

- **Overprovisioning alert**: A warning is shown prior to starting an update if an Azure Local instance is overprovisioned. This alert indicates there's insufficient compute capacity (memory) to live migrate workloads during an update. You must acknowledge this alert before proceeding with an update, as VM workloads are paused due to the lack of available compute or memory capacity.

- **Security improvements**:
  - **New security baseline**: The 2506 release introduces a security baseline with 407 evaluated rules, a 25% increase from the previous 324. Key improvements include:
    - Over 90% alignment with CIS Azure Compute Windows Baseline and Defense Information Systems Agency (DISA) Security Technical Implementation Guide (STIG) benchmark.
    - Enhanced Microsoft Defender Antivirus settings, including Potentially Unwanted Apps (PUA), network inspection, and attack surface reduction rules.
    - Additional adjustments tailored for Azure Local.

      This release also improves conflict resolution with existing security policies. Instead of disabling drift control system-wide, you can now fine-tune individual settings while maintaining drift control. For more information, see [View and download security settings in Azure Local](./manage/manage-secure-baseline.md#view-and-download-security-settings).

  - To comply with National Institute of Standards and Technology (NIST) 2 guidelines, the minimum required password length when deploying Azure Local is changed to 14 characters.

- **Archival of Azure Local, version 22H2 documentation**: [Azure Local, version 22H2 documentation](/previous-versions/azure/azure-local/release-information) is now archived and available in the [Azure previous versions documentation](/previous-versions/azure/) for reference. The archived documentation isn't updated and isn't supported.

- **Azure Government cloud**: The solution update isn't supported for Azure Local instances deployment in Azure Government cloud.

- **AKS on Azure Local** - This release supports the following Kubernetes versions: 1.28.12, 1.28.14, 1.29.7, 1.29.9, 1.30.3, and 1.30.4. Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2503).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#june-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2505

There are two 2505 releases for May. Here are the details of each release:

| Solution version | OS version | Deployment |
| --------- | --------- | --------- |
| 12.2505.1001.23 | 26100.4061 | New deployments only. |
| 11.2505.1001.22 | 25398.1611 | Existing deployments only. |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS version changes**:

  - In the last release (2504), you saw a new operating system for Azure Local deployments. For 2505, all the new deployments of Azure Local run new OS version **26100.4061**. You can download the 2505 OS image from the Azure portal.

       You also need to get the driver compatible with Azure Local 12.2505 or Windows Server 2025. If a compatible driver isn't available, you can use the 2503 image.

       Existing deployments of Azure Local continue to use OS version **25398.1611**. For more information, see [Release information summary](./release-information-23h2.md).

  - If you purchased Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image compatible with **12.2505** and driver compatible with Azure Local 12.2505 or Windows Server 2025.

- **.NET updates**: This build uses .NET version **8.0.16** for both .NET Runtime and ASP.NET Core. For more information, see [Download .NET 8.0](https://dotnet.microsoft.com/download/dotnet/8.0).

- **Update changes**: This release includes reliability improvements to the update process. For more information, see [Fixed issues in 2505](./known-issues.md?view=azloc-previous&preserve-view=true#fixed-issues).

- **Ability to upload logs**: You can now upload a Support log package that includes all relevant logs to help Microsoft Support troubleshoot machine problems, directly from the Configurator app. For details, see [Upload the Support log package](./manage/troubleshoot-deployment-configurator-app.md#upload-the-support-log-package).

- **Archival of Azure Local, version 22H2 documentation**: The archival of Azure Local, version 22H2 documentation is currently in progress and will complete soon. Once archived, the articles are available in the [Azure previous versions documentation](/previous-versions/azure/) for reference. The archived documentation isn't updated and isn't supported.

- **AKS on Azure Local** - This release supports the following Kubernetes versions: 1.28.12, 1.28.14, 1.29.7, 1.29.9, 1.30.3, and 1.30.4. Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2503).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#may-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2504

Starting with the 2504 release, Microsoft uses a new versioning schema. There are two 2504 releases for April. Here are the details of each release:

| Solution version | OS version | Deployment |
| --------- | --------- | --------- |
| 12.2504.1001.20 | 26100.3775 | New deployments only. |
| 11.2504.1001.21 | 25398.1551 | Existing deployments only. |

For more information, see [Release information summary](./release-information-23h2.md).

This release includes the following features and improvements:

- **OS version changes**:
  - Starting with 2504, all new Azure Local deployments use a new operating system (OS) version **26100.3775**. You can download the 2504 OS image from the Azure portal. You also need to get the driver compatible with Azure Local 12.2504 or Windows Server 2025. Existing deployments continue to use the OS version **25398.1551**. For more information, see [Release information summary](./release-information-23h2.md).
  - If you purchase Integrated System or Premier solution hardware from the [Azure Local Catalog](https://aka.ms/AzureStackHCICatalog) through your preferred Microsoft hardware partner, the OS is preinstalled. Work with your Original Equipment Manufacturer (OEM) to get the OS image compatible with **12.2504** and driver compatible with Azure Local 12.2504 or Windows Server 2025.

- **.NET update installations improvements**:
  - Increased reliability of .NET security update installations.

- **Registration and deployment changes**:
  - Starting with this release, you can download a specific version of Azure Local software instead of just the latest version. For each upcoming release, you can choose from up to last six supported versions. For more information, see [Download Azure Local software](./deploy/download-23h2-software.md).
  - The error logging in the registration script is enhanced.
  - Proxy bypass list is now mandatory if a proxy configuration is specified.

- **Security changes**: The Dynamic Root of Trust for Measurement (DRTM) is enabled by default for all new 2504 deployments running OS version **26100.3775**. For more information, see [Security features for Azure Local](./concepts/security-features.md#security-features-for-azure-local).

- **Azure Local VM changes**:
  - **Data disk expansion**: With this release, you can expand the size of a data disk attached to an Azure Local VM. For more information, see [Expand the size of a data disk attached to an Azure Local VM](./manage/manage-arc-virtual-machine-resources.md).
  - **Live VM migration with GPU partitioning (GPU-P)**: You can now live migrate VMs with GPU-P. These VMs must be on the latest NVIDIA virtual GPU v18 drivers to enable live migration with GPU-P. For more information, see [Microsoft Azure Local - NVIDIA Docs](https://docs.nvidia.com/vgpu/18.0/grid-vgpu-release-notes-microsoft-azure-stack-hci/index.html).
  - **Documentation changes**: An article describing a [Comparison of the management capabilities of VMs on Azure](./concepts/compare-vm-management-capabilities.md) was released recently.

- **Update improvements**:
  - Improved reliability when downloading updates.
  - Added a health check to ensure failover cluster nodes are healthy before starting the update.
  - Simplified the Azure portal experience for viewing the progress and history of update runs.

- **Add and repair node changes**:
  - For Microsoft images, download the OS image matching the solution version of your existing cluster. See the [Release table](https://github.com/Azure-Samples/AzureLocal/blob/main/os-image/os-image-tracking-table.md) for the correct version. For OEM images, contact your OEM.

- **OEM license changes**:

  - **OEM license renamed**: Azure Stack HCI OEM license is now known as OEM license for Azure Local. For more information, see [OEM license overview](./oem-license.md) and [OEM license and billing FAQ](./license-billing.yml).
  - **OEM license with Windows Server 2025 guest VMs**: With the release of 2504, OEM license for Azure Local is available with Windows Server 2025 guest VMs. This license integrates essential services for your cloud infrastructure: Azure Local, and Windows Server Datacenter 2025 Guest rights.

- **Solution extension improvements**:
  - Improved error message to fix firewall blocking access to solution extension manifest endpoints.
  - Improved reliability of copying solution extension content locally to each machine.
  - Added specification of plug-in name in the solution extension.

- **Billing changes**: For deployments running solution version 12.2504.1001.20 and later, the usage record originates from the Azure Local resource in Azure directly. For more information, see [Billing and payment](./concepts/billing.md#billing-changes-for-version-2504-and-later).

- **Archival of Azure Local, version 22H2 documentation**: The documentation for version 22H2 is archived by May 31, 2025 and is available in the [Azure previous versions documentation](/previous-versions/azure/) for reference. The archived documentation isn't updated and isn't supported.

- **Observability changes**: You can now automatically collect, analyze, and debug Azure services crashes with the crash dump collection feature in Azure Local. For more information, see [Crash dump collection](./concepts/observability.md#crash-dump-collection).

- **AKS on Azure Local** - This release supports the following Kubernetes versions: 1.28.12, 1.28.14, 1.29.7, 1.29.9, 1.30.3, and 1.30.4. Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local. For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2503).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#april-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

## Features and improvements in 2503

This release includes the following features and improvements:

- **Preview availability of Azure Government cloud** - Azure Local is now available in the US Government regions in preview. Download the latest Azure Stack HCI OS image for Azure Government from [OS image](https://aka.ms/hcireleaseimage). For more information on where Azure Government is supported, see [Azure Local supported regions](./concepts/system-requirements-23h2.md#azure-requirements).

    The following preview features aren't supported for Azure Local in Azure Government cloud:

  - [Azure Arc Gateway](./deploy/deployment-azure-arc-gateway-overview.md).
  - [Deploy using local identity with Key Vault](./deploy/deployment-local-identity-with-key-vault.md).
  - [Azure Site Recovery](./manage/azure-site-recovery.md).
  - [Windows Admin Center in Azure portal](/windows-server/manage/windows-admin-center/azure/manage-vm).

- **Registration and deployment changes**
  - **Extension installation**: Extensions are no longer installed during the registration of Azure Local machines. Instead, the machine validation step during the Azure Local instance deployment installs the extensions. For more information, see [Register with Azure Arc via console](./deploy/deployment-arc-register-server-permissions.md) and [Deploy via Azure portal](./deploy/deploy-via-portal.md).
  - **Register via app**: You can bootstrap your Azure Local machines by using the Configurator app. The local UI is now deprecated. For more information, see [Register Azure Local machines using Configurator app](./deploy/deployment-without-azure-arc-gateway.md?tabs=app&pivots=register-proxy).
    - Composed image is now supported for Original Equipment Manufacturers (OEMs).
    - Several security enhancements were made for the Bootstrap service.
    - Service Principal Name (SPN) is deprecated for Arc registration.

  - **Deployment of current version and previous versions**: Starting with this release, you can deploy the current version of Azure Local by using the Azure portal. To deploy a previous version, use an Azure Resource Manager template that matches the version you want to deploy. For more information, see [Deploy via ARM template](./deploy/deployment-azure-resource-manager-template.md).

- **Environment checker related changes**
  - Environment checker is now integrated for connectivity tests.
  - Environment checker validates the composed image used for bootstrap.
  - Environment checker validates PowerShell modules as per the validated solution recipe in the Pre-Update checks.

- **Updates and upgrade improvements**
  - The Solution Builder Extension update now supports both supported and nonsupported SKUs for a given model.
  - A tag is added to indicate whether an update is the latest or is superseded.
  - HTTP content is now downloaded by using a more resilient service (Download Service).
  - OS content is packaged with the release, rather than determining applicable content on the device at runtime. This change minimizes failure points and supports [Importing content](update/update-via-powershell-23h2.md#step-3-import-and-rediscover-updates).
  - OS content is installed by using the CAU plug-ins that are shipped with OS.
  - Azure Local rebranding changes were made for this update.
  - OS update components for Azure Local are distributed as a static payload, so you can import and discover update packages with limited connectivity to Azure. For more information, see [Import and discover updates with limited connectivity](./update/import-discover-updates-offline-23h2.md).

- **Azure Local VM changes**: You can now connect to an Azure Local VM by using the SSH/RDP protocol without the need for line of sight (inside the host network). For more information, see [Connect to an Azure Local VM using SSH](./manage/connect-arc-vm-using-ssh.md).

- **Add and repair node changes**: Starting with this release, you must use the OS image of the same solution version as the version running on the existing cluster. For more information on the OS image, see [Add a node](./manage/add-server.md) and [Repair a node](./manage/repair-server.md).

- **Azure Migrate for Azure Local**: For the latest Azure Migrate features and fixes for migrating VMs to Azure Local, see [What's new in Azure Migrate for Azure Local](./migrate/migrate-whats-new.md#march-2025). Azure Migrate updates release on a separate cadence, so you don't need to upgrade to this Azure Local version to receive them.

- **AKS on Azure Local** - This release has several new features and enhancements for AKS on Azure Local. This release supports the following Kubernetes versions: 1.28.12, 1.28.14, 1.29.7, 1.29.9, 1.30.3, and 1.30.4. Ensure your AKS clusters are on a supported Kubernetes version before upgrading Azure Local.

    For more information, see [What's new in AKS enabled by Azure Arc on Azure Local](/azure/aks/aksarc/aks-whats-new-local#release-2503).

::: moniker-end

## Next steps

- [Read the Azure Local blog](https://aka.ms/ignite25/blog/azurelocal).
- Read the [blog announcing the general availability of Azure Local](https://techcommunity.microsoft.com/t5/azure-stack-blog/azure-stack-hci-version-23h2-is-generally-available/ba-p/4046110).
- Read [About hyperconverged deployment methods](./deploy/deployment-introduction.md).
- Learn how to [Deploy Azure Local via the Azure portal](./deploy/deploy-via-portal.md).
- For more information about previous releases, see [What's new in Azure Local 23xx releases?](previous-releases/whats-new-23.md) and [What's new in Azure Local 24xx releases?](previous-releases/whats-new-24.md).
