---
author: scompton1045
ms.author: scompton
ms.service: azure-stack
ms.topic: include
ms.date: 04/27/2023
ms.reviewer: waltero
ms.lastreviewed: 04/27/2022

---

## Expired certificates for the front-proxy

- **Applicable to**: This issue applies to all releases.
- **Description**: When your certificate expires, `kubectl top`, the metrics server, may stop working.
- **Remediation**: You'll need to renew your certificate. You can find the steps at [Rotate Kubernetes certificates on Azure Stack Hub](../user/kubernetes-aks-engine-rotate-certs.md)
- **Occurrence**: Common