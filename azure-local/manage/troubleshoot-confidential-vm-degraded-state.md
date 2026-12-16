---
title: Troubleshoot Confidential VM degraded state on Azure Local
description: Learn how to identify affected machines and resolve a degraded Confidential VM state on Azure Local.
ms.author: scompton
author: scompton1045
ms.date: 12/04/2026
ms.topic: how-to
ms.service: azure-local
ms.subservice: hyperconverged
---

# Troubleshoot Confidential VM degraded state on Azure Local

> [!IMPORTANT]
> Confidential VM support on Azure Local is in preview. See the Supplemental Terms of Use for Microsoft Azure Previews.

If you enable Confidential VM (CVM) support on an Azure Local cluster but it doesn't fully activate on every machine, the cluster is in a **degraded** state, and you can't create Confidential VMs. Azure Local raises a warning alert so you can find and fix the issue.

A cluster can enter this state at any time, for example, after a reboot, a firmware change, or adding a machine.

| Cluster CVM status | Meaning |
|---|---|
| `PartiallyEnabled` | Some machines support CVM, but not all. |
| `Disabled` | No machines in the cluster support CVM. |

## Step 1: Check whether your cluster is degraded

1. In the Azure portal, go to your Azure Local cluster.

1. On the **Overview** page, look for the **System alerts** banner or the **Warning** count on the **Alerts** tile.

   Select **View alerts**, or go to **Monitoring** > **Alerts**.

   :::image type="content" source="media/troubleshoot-confidential-vm/system-alerts-banner.png" lightbox="media/troubleshoot-confidential-vm/system-alerts-banner.png" alt-text="Screenshot of the System alerts banner on the Azure Local cluster Overview page.":::

   :::image type="content" source="media/troubleshoot-confidential-vm/alerts-tile-warning-count.png" lightbox="media/troubleshoot-confidential-vm/alerts-tile-warning-count.png" alt-text="Screenshot of the warning count on the Alerts tile for an Azure Local cluster.":::

1. Select the **Confidential VM support on your Azure Local cluster is degraded** alert (Severity: Warning). The description shows the current CVM status and the reason.

   :::image type="content" source="media/troubleshoot-confidential-vm/confidential-vm-support-alert.png" lightbox="media/troubleshoot-confidential-vm/confidential-vm-support-alert.png" alt-text="Screenshot of the Confidential VM support is not fully enabled warning alert and its description.":::

> [!NOTE]
> The alert resolves automatically when CVM support becomes fully enabled.

## Step 2: Find which machines are affected

1. Go to the resource group that contains the cluster showing the alerts. Select **JSON View** to view the Confidential VM properties, including whether CVM support is partially enabled or disabled.

   :::image type="content" source="media/troubleshoot-confidential-vm/cluster-confidential-vm-properties-json.png" lightbox="media/troubleshoot-confidential-vm/cluster-confidential-vm-properties-json.png" alt-text="Screenshot of Confidential VM properties in the cluster resource JSON view.":::

1. Review each machine in the cluster to identify which machine is affected.

1. Select a machine whose **Type** is **Provisioned Machine**, not **Machine - Azure Arc**.

   :::image type="content" source="media/troubleshoot-confidential-vm/select-provisioned-machine-resource.png" lightbox="media/troubleshoot-confidential-vm/select-provisioned-machine-resource.png" alt-text="Screenshot of selecting a Provisioned Machine resource in an Azure Local cluster.":::

1. On the machine's **Overview** page, select **JSON View**. In the **Resource JSON** pane, select the latest preview version from **API Versions**, for example, `2026-10-15-preview`.

   :::image type="content" source="media/troubleshoot-confidential-vm/select-preview-api-version.png" lightbox="media/troubleshoot-confidential-vm/select-preview-api-version.png" alt-text="Screenshot of selecting the latest preview API version in the Resource JSON pane.":::

1. Scroll to `confidentialVmProfile` and check `igvmStatus`.

   - `Enabled` means the machine is ready.
   - `Disabled` or `Unknown` means the machine needs attention.
   - `statusDetails` lists the reasons for the status.

   :::image type="content" source="media/troubleshoot-confidential-vm/check-status-details.png" lightbox="media/troubleshoot-confidential-vm/check-status-details.png" alt-text="Screenshot of igvmStatus and statusDetails in the confidentialVmProfile section of the resource JSON.":::

1. Repeat these steps for each **Provisioned Machine** in the cluster.

## Step 3: Resolve the degraded state

1. On each affected machine, enable the required BIOS/UEFI settings according to the OEM guidance.

1. Reboot the affected machines.

1. If needed, rerun the CVM configuration by retriggering the `ConfigureCVM` job.

1. Recheck the status. When it shows `Enabled`, the alert resolves and you can create Confidential VMs.
