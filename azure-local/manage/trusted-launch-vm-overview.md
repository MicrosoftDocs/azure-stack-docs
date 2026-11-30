---
title: Overview for Trusted launch for Azure Local VMs enabled by Azure Arc
description: Learn about Trusted launch for Azure Local VMs enabled by Azure Arc.
ms.topic: concept-article
author: scompton1045
ms.author: scompton
ms.service: azure-local
ms.date: 09/14/2026
---

# Introduction to Trusted launch for Azure Local VMs enabled by Azure Arc

[!INCLUDE [applies-to](../includes/hci-applies-to-23h2.md)]

This article introduces Trusted launch for Azure Local virtual machines (VMs) enabled by Azure Arc. You can create a Trusted launch for an Azure Local VM using the Azure portal or by using Azure Command-Line Interface (CLI).

## Introduction

Trusted launch for Azure Local VMs enables secure boot, installs a virtual Trusted Platform Module (vTPM) device, automatically transfers the vTPM state when the VM migrates or fails over to another machine within the system, and supports the ability to attest whether the VM started in a known good state.

Trusted launch is a security type that can be specified when you create Azure Local VMs. For more information, see [Trusted launch for Azure Local VMs enabled by Azure Arc](https://techcommunity.microsoft.com/t5/security-compliance-and-identity/trusted-launch-for-azure-arc-vms-on-azure-stack-hci-version-23h2/ba-p/3978051).

## Capabilities and benefits

| Capability | Benefit |
|----|----|
| Secure boot | Helps reduce risk of malware (rootkits) during boot by verifying that boot components are signed by trusted publishers. |
| vTPM | Virtualized version of a hardware TPM that serves as a dedicated vault for keys, certificates, and secrets.  |
| vTPM state transfer| Preserves vTPM when the VM migrates or fails over within a cluster. |
| Virtualization-based security (VBS) | Guest in the VM can create isolated regions of memory using VBS support. |
| Boot integrity verification | Verifies whether the VM started in a known good state (preview). See [Guest attestation](./trusted-launch-guest-attestation.md). |


## Guidance

- As part of Trusted launch for Azure Local VM creation, Hyper-V creates VM files at a default location on disk to store the VM state. By default, access to those VM files is restricted to host server administrators only. If you store those VM files in a different location, you must ensure that the location is access restricted to host server administrators only.

- VM live migration network traffic isn't encrypted. We strongly recommend that you enable a network layer encryption technology such as IPsec to protect live migration network traffic.

## Guest operating system images

All Windows images from Azure Marketplace supported by Azure Local VMs are supported. In addition, you can bring your own Windows custom image. For more information, see [Create Azure Local VM image using Azure Marketplace images](./virtual-machine-image-azure-marketplace.md#create-vm-image-from-marketplace-image) for a list of all supported Windows 11 images. Linux images are also supported through bringing your own custom image — to get started see [Using Ubuntu VM Image](virtual-machine-image-linux-sysprep.md), [CentOS VM Image](virtual-machine-image-centos.md), [Red Hat Enterprise VM image](virtual-machine-image-red-hat-enterprise.md), and [SUSE Linux VM image](virtual-machine-image-suse.md).

> [!NOTE]
> You can bring your own customized image and use it with Trusted launch VMs. However, since those images have not been validated, guest attestation will be disabled for custom images. For more information see, [Enable guest attestation](trusted-launch-guest-attestation.md).

## Backup and disaster recovery considerations

When working with Trusted launch Azure Local VMs, make sure to understand the following key considerations and limitations related to VM backup and recovery. 

### VM backup

- Back up all VM files. You can use any backup solution or tool to back up all VM files as long as they follow standard [Hyper-V Backup Approaches](/virtualization/hyper-v-on-windows/reference/hypervbackupapproaches).  

- Back up the VM guest state protection key. Unlike standard Azure Local VMs, Trusted launch Azure Local VMs use a VM guest state protection key to protect the VM guest state, including the virtual TPM (vTPM) state, while at rest. The VM guest state protection key is stored in a local key vault in the Azure Local instance where the VM resides. Without the guest state protection key, you can't start the VM. You must manually back up the VM guest state protection key as soon as you create a Trusted launch VM. For more information, see [Manual backup and recovery of VM guest state protection key](trusted-launch-vm-import-key.md).

### VM recovery

- Restore all VM files. You can use any backup solution or tool to restore all VM files as long as the backup solution or tool follows standard [Hyper-V Backup Approaches](/virtualization/hyper-v-on-windows/reference/hypervbackupapproaches).

- Restore VM guest state protection key. You must restore the VM guest state protection key to the local key vault of the Azure Local instance as described in [Manual backup and recovery of VM guest state protection key](trusted-launch-vm-import-key.md).

**Restoring to same Azure Local instance**

- In some situations, the VM may be restored to the same Azure Local instance, the same as the Azure Local instance where the VM resided before failure. When a Trusted launch VM is successfully restored to the same Azure Local instance, the VM can be managed via Azure Local control plane as it was before.

**Restoring to different Azure Local instance**

- In some situations, the VM may be restored to a different Azure Local instance, different from the Azure Local instance where the VM resided before failure. When a Trusted launch VM is successfully restored to a different Azure Local instance, the VM can no longer be managed via the Azure Arc control plane, but it can be managed using local VM management tools.

### VM replication

Azure Site Recovery, which can replicate virtual machines on your Azure Local instance to Azure, is not supported.

### Automatic key backup (preview)

To ensure business continuity and disaster recovery, provide a backup key vault (Azure Key Vault) when [creating your Azure Local instance](../deploy/deploy-via-portal.md). When you provide a backup key vault, the system automatically backs up system-level secrets such as Trusted Launch virtual machine keys (VM guest state protection keys), BitLocker recovery keys, and other sensitive information to the backup key vault. If data loss occurs, you can use the backup key vault for disaster recovery purposes.

## Supported operations

See [Supported Operations for Azure Local Virtual Machines (VMs) Enabled by Azure Arc](virtual-machine-operations.md) for a list of supported and unsupported VM operations.

> [!NOTE]
> VM cloning or VM copying isn't supported currently as it can result in corruption, management errors, or failure to start.

## Next steps

- [Create Trusted launch for Azure Local VMs](create-arc-virtual-machines.md).
