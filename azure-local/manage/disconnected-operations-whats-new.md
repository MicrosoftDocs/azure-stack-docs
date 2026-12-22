---
title: What's new in disconnected operations
description: What's new in disconnected operations for Azure Local, including the latest features, security, API, and resource provider updates.
author: scompton1045
ms.topic: concept-article
ms.date: 10/15/2026
ms.author: scompton
ms.reviewer: haraldfianbakken
ai-usage: ai-assisted
---

# What's new in disconnected operations for Azure Local

This article describes new features and improvements in disconnected operations for Azure Local. Before you deploy disconnected operations with Azure Local, review the [Known issues](./disconnected-operations-known-issues.md) to understand current limitations and available workarounds.

::: moniker range="=azloc-2611"
## Features and improvements in 2611
 - **Security and quality updates.**
 - **Support for Azure Local 2611** and its associated capabilities.
 - **Automatic backup support**. Added ability to automatically back up the appliance before and after control plane updates, minimizing operational risk, and improving recovery readiness.
 - **Portal improvements:**
    - Single instance update support added.
    - ISCSI option enabled for SAN.
    - Two-node cluster deployment.
    - Cluster disk witness for cluster deployment.
    - File share witness for cluster deployment.
    - GPU support.
    - Foundry Local tile added.
    - Marketplace.
    - Adless cluster deployment.
    - Increased polling for extension installation.
 - **Azure Resource Graph (ARG)** performance and quality improvements.
- **GPU management in disconnected environments**: GPU management REST APIs and the portal experience are now supported in Azure Local disconnected environments, enabling you to manage GPU resources. For more information, see [REST APIs for GPU management in Azure Local disconnected operations](./disconnected-operations-gpu-manage-fabric-resources.md).

- **Infrastructure RBAC roles in disconnected environments**: The new Infrastructure Reader and Infrastructure Contributor roles are now available in disconnected environments, enabling role-based access control for GPU management operations. For more information, see [Manage GPU Fabric Resources in Azure Local disconnected operations](./disconnected-operations-gpu-rest-api-reference.md).

- **Automatic control-plane backups for disconnected operations**: Azure Local disconnected operations 2611 introduces optional automatic control-plane backups before and after appliance updates. You can opt in when you start an update. For more information, see [Back up before and after an update](./disconnected-operations-update.md#back-up-before-and-after-an-update).

 - **Cluster deployment templates**. You can now retrieve cluster deployment templates and parameter files directly from your ALDO appliance by using PowerShell, either as editable objects or as files for deployment automation.
 - **Kubernetes SSH configuration**. Added an SSH key input to the portal UX for AKS creation.

 - **Optional directory synchronization**. External identity configuration no longer requires LDAP pull synchronization. Omit all LDAP synchronization settings to leave it disabled, or provide the complete set to enable it.
 - **Network configuration.** Added support for management and ingress VLAN settings for appliance VM, including tagged and untagged configurations. 
 
::: moniker-end


::: moniker range="=azloc-2610"
## Features and improvements in 2610
 - Security and quality updates.
 - Fixed issue in Operationsmodule and certificate generation for conditions where CA Name contained whitespace.
 - Support for Azure Local 2610 and its associated capabilities.
 - Added support for Azure Local updates through platform extension packs 
 
::: moniker-end

::: moniker range="=azloc-2609"
## Features and improvements in 2609
 - AKS on Azure Local is generally available (GA).
 - AKS on Azure Local now supports Windows node pools.
 - Workload Identity Federation support for Arc-enabled Kubernetes.
 - Added support for scheduled backups.
 - Added support for Azure resource graph (ARG).
 - Azure portal updates.
 - Added support for writable graph (users and groups).
 - Added support for Local identity with Azure Key Vault.
 - Refresh of RBAC definitions.
 - Security and quality updates.
 - Usability improvements in OperationsModule.
 - OperationsModule - added support for specifying templatename on certificate generation to override default template name.
 - Support for Azure Local 2609 and its associated capabilities.
- **Documentation updates**: The following notable documentation updates are available in this release:
    - **Plan updates for Azure Local disconnected operations**: New guidance is available to help you plan and sequence updates for the control plane, data plane, and workloads in Azure Local disconnected operations. For more information, see [Plan updates for Azure Local disconnected operations](./disconnected-operations-plan-updates.md).

::: moniker-end

::: moniker range="=azloc-2608"
## Features and improvements in 2608
 - Quality and security improvements.
 - Refreshed RBAC definitions.
 - Support for Azure Local 2608 and its associated capabilities.
 - OperationsModule now supports custom template name for generating certificates.

::: moniker-end

::: moniker range="=azloc-2607"
## Features and improvements in 2607
 - Quality and security improvements.
 - Performance improvements.
 - API and resource provider updates.
 - Expanded monitoring and diagnostics with point-in-time dashboards.
 - Fallback log collection improvements.
 - Support for Azure Local 2607 and its associated capabilities.
  
::: moniker-end

::: moniker range="=azloc-2606"
## Features and improvements in 2606
 - Quality and security improvements.
 - Added documentation for certificate renewal.
 - Update supported from 2604 to 2606.
  
::: moniker-end

::: moniker range="=azloc-previous"

This feature is available only in Azure Local 2602 or later.

## Features and improvements in 2605

- Infrastructure hardening.
- Restored AKS-airgapped cluster creation.
- Improved support diagnostics.
- Scalability and reliability improvements.
- Support for Add and Repair node. 

## Features and improvements in 2604

- Added support for the Azure Local 2604 ISO and its associated capabilities.
- Enabled 64-node cluster support (workload clusters).
- Performance improvements.
- Security improvements to MSI.
- OperationsModule: Enables client certificate rotation, cmdlet naming standardization.
- Business continuity and disaster recovery (BCDR) : Restore implementation added to operation module.
- Added automation credential support and docs.

## Features and improvements in 2603

- Added support for the Azure Local 2603 ISO and its associated capabilities.
- Standardized PowerShell cmdlet naming.
- Implemented client certificate rotation.
- Added restore cmdlets and logic as part of Business Continuity and Disaster Recovery (BCDR).
- Added cmdlet to lock down management cluster.

## Features and improvements in 2602

- This release marks the general availability of disconnected operations for Azure Local.
- Added support for the Azure Local 2602 ISO and its associated capabilities.
- Several bug fixes for deployment stability and usability.
- Improved security and bug fixes.

## Related content

- [Disconnected operations for Azure Local](./disconnected-operations-overview.md).
- [Known issues in disconnected operations for Azure Local](./disconnected-operations-known-issues.md).

::: moniker-end