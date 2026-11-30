---
title: Recover OpenTelemetry collectors after storage-path loss
description: Temporarily recover Azure Operator Nexus OpenTelemetry collector pods with CSI input/output errors after storage-path loss, and verify that all replicas are ready.
author: matternst7258
ms.author: matthewernst
ms.date: 11/10/2026
ms.topic: troubleshooting
ms.service: azure-operator-nexus
---

# Recover OpenTelemetry collectors after storage-path loss

After a storage-path outage, existing Container Storage Interface (CSI) mounts can continue returning `input/output error`. This condition can prevent the platform OpenTelemetry (OTel) collector pods in the `nc-platform-geneva-otel-statefulset` StatefulSet from starting.

This article provides a temporary mitigation for this specific failure. It creates a window with no consumers of the StatefulSet's ten volumes, allows volume attachments to clear, and then recreates the ten collector replicas. Recovery is confirmed when all ten pods are `Running` and ready. This procedure doesn't repair the underlying storage-path failure.

> [!WARNING]
> All ten durable OTel collector replicas are unavailable during this procedure. Platform log delivery is delayed while DaemonSet-side queues retry. Sustained traffic can fill those queues and cause log loss. Coordinate the recovery window with the incident owner and Microsoft support before proceeding.
>
> Don't delete PVCs, PVs, or `VolumeAttachment` objects. Don't force-detach or manually reattach volumes.

## Prerequisites

- An Azure account with permission to run `az networkcloud baremetalmachine run-read-command` for diagnostics, and separate permission to run `az networkcloud baremetalmachine run-command` for the approved recovery, on a control-plane bare metal machine in the affected cluster.
- The [Azure CLI and Network Cloud extension](./howto-install-cli-extensions.md).
- A Bash environment with `mktemp` and GNU `base64`, such as Azure Cloud Shell in Bash mode. The examples aren't PowerShell commands. Only the mutation scripts require base64 encoding.
- One bare metal machine with the `control-plane` role, `poweredState=On`, and `readyState=True` in the affected cluster. It doesn't need to host an affected OTel pod. Use the same machine for every command in this procedure; `kubectl` through run-read is supported only on control-plane machines.
- The affected subscription ID, cluster managed resource group, and control plane bare metal machine name. Replace the three placeholders in every command.
- An approved recovery window coordinated with the incident owner and Microsoft support.

These commands target the underlying platform (undercloud), not a tenant Kubernetes cluster. Use [run-read](./howto-baremetal-run-read.md) for read-only diagnostics and [run-command](/cli/azure/networkcloud/baremetalmachine#az-networkcloud-baremetalmachine-run-command) only for the approved scale changes and their safety checks. Don't SSH to the undercloud or copy its kubeconfig. The remote mutation scripts use the platform cluster's `/etc/kubernetes/admin.conf` and require `kubectl` and `jq` on the selected control-plane machine. Never include credentials in command arguments or scripts sent to an API.

For every command, inspect the operation status and each remote command's output and exit status. An accepted operation doesn't mean that the remote command succeeded. The result preview contains only the first 4,000 characters; use `--output-directory` and inspect the complete downloaded output, not the preview, for every decision below. You need access to the output storage account as described in [run-read output retrieval](./howto-baremetal-run-read.md). Each example creates a fresh local directory to avoid overwriting existing evidence. If download fails, output is missing or incomplete, a command fails, or its result is uncertain, stop and contact Microsoft support. Missing output is never a successful check. Review and redact sensitive output before sharing it through your support request's secure channel.

## Confirm the failure signature

Run this read-only diagnostic. The output requires human inspection; it doesn't automatically establish that the failure signature matches.

```bash
OUTPUT_DIR=$(mktemp -d "./otel-signature.XXXXXX") || exit 1
az networkcloud baremetalmachine run-read-command \
  --subscription "<subscription-id>" \
  --resource-group "<cluster-managed-resource-group>" \
  --name "<ready-control-plane-bmm-name>" \
  --limit-time-seconds 600 \
  --commands "[{command:'kubectl get',arguments:[events,-n,nc-system,--field-selector,involvedObject.kind=Pod,-o,json]},{command:'kubectl get',arguments:[statefulset,nc-platform-geneva-otel-statefulset,-n,nc-system,-o,json]},{command:'kubectl get',arguments:[pods,-n,nc-system,-o,json]}]" \
  --output-directory "$OUTPUT_DIR"
```

Continue only if at least one result belongs to the current incident and contains all of the following:

- A pod named exactly `nc-platform-geneva-otel-statefulset-<ordinal>` for an ordinal from `0` through `9`, owned by this StatefulSet.
- The message `failed to generate container`.
- A CSI path containing both `kubernetes.io~csi` and `/mount`.
- The error `input/output error`.

In the complete event JSON, record the timestamp, pod, node (`source.host` or `reportingInstance`), reason, and message. Check `series.lastObservedTime`, `lastTimestamp`, or `eventTime` if an event has repeated. Match the event's `involvedObject.uid` to the current pod's `metadata.uid` and its controller owner reference to the StatefulSet's UID. Old events don't establish that the current failure matches. If there are no current matching events, stop; this mitigation doesn't apply. Inspect the StatefulSet JSON for `spec.replicas=10` and `spec.persistentVolumeClaimRetentionPolicy.whenScaled=Retain` (an omitted policy defaults to `Retain`). Don't change either value to make this procedure apply.

Don't use this procedure solely because logs stopped flowing after an Azure disconnection. For that different failure, see [Troubleshoot logs disrupted after prolonged disconnection](./troubleshoot-logs-disrupted-post-prolonged-disconnection.md).

## Scale the collectors down

After the read-only prechecks, the following mutation script rechecks that the StatefulSet is configured for ten replicas and retains PVCs when scaled down, then scales it to zero. These safety checks stay with the approved run-command mutation to reduce the gap between checking and changing state. If either check fails, stop and consult Microsoft support rather than changing the replica count or PVC retention policy to fit this procedure.

```bash
SCRIPT=$(cat <<'BMM_SCRIPT' | base64 -w 0
#!/bin/bash
set -euo pipefail
export KUBECONFIG=/etc/kubernetes/admin.conf

kubectl get statefulset nc-platform-geneva-otel-statefulset -n nc-system -o json |
  jq -e '
    if .spec.replicas != 10 then
      error("Expected ten replicas. Stop and contact Microsoft support.")
    elif (.spec.persistentVolumeClaimRetentionPolicy.whenScaled // "Retain") != "Retain" then
      error("PVCs must be retained when scaling down. Stop and contact Microsoft support.")
    else
      "Prechecks passed: ten replicas; PVC retention is Retain."
    end
  '

kubectl scale statefulset nc-platform-geneva-otel-statefulset \
  --replicas=0 -n nc-system
BMM_SCRIPT
)
OUTPUT_DIR=$(mktemp -d "./otel-scale-down.XXXXXX") || exit 1
az networkcloud baremetalmachine run-command \
  --subscription "<subscription-id>" \
  --resource-group "<cluster-managed-resource-group>" \
  --bare-metal-machine-name "<ready-control-plane-bmm-name>" \
  --limit-time-seconds 180 \
  --script "$SCRIPT" \
  --output-directory "$OUTPUT_DIR"
```

Confirm that the remote script succeeded before continuing.

## Wait for pods and volume attachments to clear

Wait three minutes, and then retrieve the following read-only inventories. Inspect the complete downloaded output manually; successful execution alone doesn't establish cleanup.

```bash
OUTPUT_DIR=$(mktemp -d "./otel-cleanup.XXXXXX") || exit 1
az networkcloud baremetalmachine run-read-command \
  --subscription "<subscription-id>" \
  --resource-group "<cluster-managed-resource-group>" \
  --name "<ready-control-plane-bmm-name>" \
  --limit-time-seconds 600 \
  --commands "[{command:'kubectl get',arguments:[statefulset,nc-platform-geneva-otel-statefulset,-n,nc-system,-o,json]},{command:'kubectl get',arguments:[pods,-n,nc-system,-o,json]},{command:'kubectl get',arguments:[pvc,-n,nc-system,-o,json]},{command:'kubectl get',arguments:[volumeattachments.storage.k8s.io,-o,'custom-columns=NAME:.metadata.name,PV:.spec.source.persistentVolumeName,NODE:.spec.nodeName']}]" \
  --output-directory "$OUTPUT_DIR"
```

Confirm all of the following before proceeding:

- The StatefulSet still exists with `spec.replicas=0` and PVC retention `Retain`.
- No pod named `nc-platform-geneva-otel-statefulset-<ordinal>` remains, including terminating pods. Check the complete pod list, not just ready or running pods.
- Exactly ten retained PVCs belong to this StatefulSet's `spec.volumeClaimTemplates`, with names `<claim-template>-nc-platform-geneva-otel-statefulset-<ordinal>` for ordinals `0` through `9`. Each has `status.phase=Bound` and a nonempty `spec.volumeName`. Record the mapping and require **ten distinct PV names**.
- No VolumeAttachment has `spec.source.persistentVolumeName` equal to any of those ten PV names, regardless of attachment status. Other workloads' attachments need not be empty. Use the minimal cluster-wide attachment inventory only to identify these matches; retain only relevant evidence for sharing.

If pods or attachments remain, wait one more minute and repeat this check once. If cleanup is still incomplete, or a command or PVC check fails, **don't scale up**. Capture the output and escalate to Microsoft support. Don't remove finalizers, delete volume attachments, or force-delete pods to make the check pass.

## Restore ten replicas

Only after confirming successful cleanup, run:

```bash
SCRIPT=$(cat <<'BMM_SCRIPT' | base64 -w 0
#!/bin/bash
set -euo pipefail
export KUBECONFIG=/etc/kubernetes/admin.conf

kubectl scale statefulset nc-platform-geneva-otel-statefulset \
  --replicas=10 -n nc-system
BMM_SCRIPT
)
OUTPUT_DIR=$(mktemp -d "./otel-scale-up.XXXXXX") || exit 1
az networkcloud baremetalmachine run-command \
  --subscription "<subscription-id>" \
  --resource-group "<cluster-managed-resource-group>" \
  --bare-metal-machine-name "<ready-control-plane-bmm-name>" \
  --limit-time-seconds 180 \
  --script "$SCRIPT" \
  --output-directory "$OUTPUT_DIR"
```

Confirm that the remote script succeeded.

## Verify recovery

Wait two minutes, and then retrieve read-only recovery evidence:

```bash
OUTPUT_DIR=$(mktemp -d "./otel-recovery.XXXXXX") || exit 1
az networkcloud baremetalmachine run-read-command \
  --subscription "<subscription-id>" \
  --resource-group "<cluster-managed-resource-group>" \
  --name "<ready-control-plane-bmm-name>" \
  --limit-time-seconds 600 \
  --commands "[{command:'kubectl get',arguments:[statefulset,nc-platform-geneva-otel-statefulset,-n,nc-system,-o,json]},{command:'kubectl get',arguments:[pods,-n,nc-system,-o,json]}]" \
  --output-directory "$OUTPUT_DIR"
```

Inspect the complete output manually. The StatefulSet must report `spec.replicas=10`, `status.replicas=10`, and `status.readyReplicas=10`. There must be exactly ten pods owned by this StatefulSet's UID, named `nc-platform-geneva-otel-statefulset-0` through `nc-platform-geneva-otel-statefulset-9`. Each must have no `metadata.deletionTimestamp`, `status.phase=Running`, and a `Ready` condition with `status=True`. Missing fields or missing pods aren't success.

If the collectors aren't ready, wait another three minutes and repeat verification once. If verification still fails, capture the output and escalate. Don't automatically repeat the scale-down and scale-up procedure. If the pods recover but logs still don't arrive in Azure, report that remaining symptom to Microsoft support.

## Escalate an incomplete recovery

Open or update an [Azure support request](https://portal.azure.com/?#blade/Microsoft_Azure_Support/HelpAndSupportBlade) and include:

- The affected cluster's Azure resource ID and incident time range.
- The failure-signature diagnostic output.
- The scale-down and scale-up operation results and remote script output.
- The pod and volume attachment cleanup output.
- The final StatefulSet replica counts and pod status output.

If you stopped after scaling down, explicitly report that the StatefulSet remains at zero replicas and platform log collection is interrupted. Coordinate the next action with Microsoft support; don't bypass the cleanup checks.

## Related content

- [Troubleshoot failed volume attachments](./troubleshoot-failed-volume-attachments.md)
- [Troubleshoot unhealthy CSI pods](./troubleshoot-unhealthy-container-storage-interface.md)
- [Troubleshoot logs disrupted after prolonged disconnection](./troubleshoot-logs-disrupted-post-prolonged-disconnection.md)
