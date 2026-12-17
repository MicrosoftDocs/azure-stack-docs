---
title: Troubleshoot unresponsive Nexus Kubernetes workloads
description: Diagnose unresponsive workloads after a network or storage interruption, decide whether to drain a worker node, and verify application recovery.
author: abailey011
ms.author: alexbailey
ms.service: azure-operator-nexus
ms.topic: troubleshooting
ms.custom: troubleshooting
ms.date: 12/17/2026
ai-usage: ai-generated
---

# Troubleshoot unresponsive Nexus Kubernetes workloads after a network or storage interruption

After a network or storage interruption, an application might still drop traffic, time out, or report input/output (I/O) errors. A pod can be `Running` on a `Ready` node even when the application can't serve requests. A [readiness probe](https://kubernetes.io/docs/concepts/workloads/pods/probes/) might not test the network path or storage operation that's failing.

Use this article to distinguish an ongoing infrastructure problem from a workload that hasn't recovered. If the problem is isolated to workloads on a worker node, rescheduling them on another node might help.

> [!IMPORTANT]
> Draining a node doesn't repair network or storage failures. If you can't confirm that the affected dependency has recovered, don't drain the node. [Contact Microsoft support](https://portal.azure.com/?#blade/Microsoft_Azure_Support/HelpAndSupportBlade).

## Prerequisites

- [Connect to the Nexus Kubernetes cluster](howto-kubernetes-cluster-connect.md). Run the Bash examples with `kubectl` configured for the affected workload cluster.
- Make sure you can inspect nodes, pods, logs, events, and disruption budgets across namespaces. Recovery also requires permission to cordon and uncordon nodes and evict pods.
- Work with the application owner to identify a safe test that reproduces the failure, the expected result, and an acceptable recovery window.

## Identify affected workloads and nodes

Confirm the cluster context before you continue. If it doesn't match the affected cluster or a command fails, stop and resolve the access or context issue.

```bash
kubectl config current-context
kubectl get nodes -o wide
kubectl get pods --all-namespaces -o wide
kubectl get events --all-namespaces --sort-by=.metadata.creationTimestamp
```

Match the time of the first failed request to pod events and node conditions. Use the `NODE` column to compare affected replicas with healthy replicas. Replace the example values with the namespace, pod, container, and worker node you identified.

```bash
namespace='example-namespace'
pod='example-pod'
container='example-container'
node='example-worker'
kubectl describe pod "$pod" -n "$namespace"
kubectl logs "$pod" -n "$namespace" -c "$container" --timestamps
kubectl describe node "$node"
```

Look for connection timeouts, mount or attachment failures, I/O errors, and changes in node readiness. Record which replicas fail the application test, not just which pods report errors.

## Confirm that the dependency recovers

Use the evidence to decide what to do next.

| Observation | Next step |
| --- | --- |
| Requests time out or packets drop. | Test the same destination and port from the affected worker and a healthy worker. If the failure persists across workers, investigate [worker node packet loss](troubleshoot-packet-loss.md) or [Kubernetes service connectivity](https://kubernetes.io/docs/tasks/debug/debug-application/debug-service/) before moving workloads. |
| Applications report storage errors. | Ask the storage operator to confirm recovery of the affected storage path. Check for new mount or attachment errors and verify I/O through an approved application check. For `FailedAttachVolume` events, see [Pods stuck in ContainerCreating](troubleshoot-nexus-kubernetes-cluster-pods.md). |
| Only one application fails across otherwise healthy nodes. | Follow the application owner's recovery procedure. Draining a worker also disrupts unrelated workloads. |
| A worker is `NotReady` or unreachable. | Don't use this drain procedure. See [Troubleshoot a NotReady node](troubleshoot-not-ready-kubernetes-cluster-node.md) or [Stuck workloads after a power failure](troubleshoot-kubernetes-cluster-stuck-workloads-due-to-power-failure.md). |

For example, after storage connectivity returns, an application might continue to report I/O errors on an existing mount. If the storage operator confirms that the path is healthy and only workloads on one worker still fail, recreating the affected pods elsewhere might restore access. A [`nexus-volume` volume](concepts-storage-kubernetes.md) can't be shared across workers simultaneously. Don't attach it to another worker to test connectivity.

## Decide whether to drain a worker

Identify **all** pods on the worker, including those in other namespaces, and review their [PodDisruptionBudgets](https://kubernetes.io/docs/concepts/workloads/pods/disruptions/#pod-disruption-budgets).

```bash
kubectl get pods --all-namespaces --field-selector "spec.nodeName=$node" -o wide
kubectl get pdb --all-namespaces
```

Proceed only if all of the following conditions are met:

- The target is a `Ready`, schedulable worker, not a control plane node or a node already cordoned for maintenance.
- The affected workload owners approve the disruption. Controllers can recreate the evicted pods, and the remaining replicas can maintain service and quorum.
- Healthy workers have enough capacity and meet resource, affinity, topology, and storage requirements for the replacement pods.
- The applicable budgets allow eviction. If `ALLOWED DISRUPTIONS` is zero, stop. The absence of a budget doesn't guarantee availability.
- No workload depends on local data that would be lost or become inaccessible, such as data in `emptyDir`, `hostPath`, or a local persistent volume.

## Drain one worker and verify recovery

Follow the Kubernetes guidance to [safely drain a node](https://kubernetes.io/docs/tasks/administer-cluster/safely-drain-node/). Work on **one worker at a time**.

1. Prevent new workloads from scheduling on the worker.

   ```bash
   kubectl cordon "$node"
   kubectl get node "$node"
   ```

   Confirm that the node shows `Ready,SchedulingDisabled` before you drain it.

1. Evict eligible pods. Replace `10m` with the agreed drain timeout.

   ```bash
   kubectl drain "$node" --ignore-daemonsets --timeout=10m
   ```

   Wait for the command to report that the node drained successfully. DaemonSet pods remain on the node. A blocked or timed-out drain can leave some pods evicted and the node cordoned. Don't force eviction, bypass disruption budgets, or delete local data to make the drain succeed.

1. Verify that controllers recreated the pods on healthy workers and restored the expected number of ready replicas.

   ```bash
   kubectl get pods --all-namespaces -o wide
   kubectl get events --all-namespaces --sort-by=.metadata.creationTimestamp
   ```

   Repeat the test that originally failed. For example, send a representative request from the affected client and verify the response, or read a known record through the application and confirm its value. Confirm that traffic and error rates return to normal. If pods remain pending, volume attachment fails, or the application doesn't recover within the agreed window, don't continue.

1. Check the original worker's conditions before you return it to service.

   ```bash
   kubectl describe node "$node"
   ```

   Confirm that the worker is `Ready` and has no new pressure or connectivity warnings. Node conditions alone don't confirm recovery. Repeat the affected network path check or confirm with the storage operator that the worker's storage path is healthy. Only then run:

   ```bash
   kubectl uncordon "$node"
   kubectl get node "$node"
   ```

   Verify that the node shows `Ready` without `SchedulingDisabled`. Repeat the application test. Before considering another affected worker, confirm service remains stable and repeat the capacity and disruption checks for that worker.
