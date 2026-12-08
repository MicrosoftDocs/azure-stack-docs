---
title: Plan Your Network for Disconnected Operations on Azure Local
description: Plan and integrate your network for disconnected operations on Azure Local.
ms.topic: concept-article
author: scompton1045
ms.author: scompton
ms.date: 02/23/2026
ai-usage: ai-assisted
ms.subservice: hyperconverged
---

# Plan your network for disconnected operations on Azure Local

::: moniker range=">=azloc-2602"

This article describes how to plan your network for disconnected operations on Azure Local. It covers key design considerations and requirements to help ensure reliable integration and performance in a disconnected environment.

## Understand network requirements

Disconnected operations run on Azure Local. Review Azure Local network requirements before you plan your deployment, ensuring that your network meets these requirements is essential for seamless integration and optimal performance. For more detailed information, see [Physical network requirements for Azure Local](../concepts/physical-network-requirements.md).

Azure Local supports flexible network configurations. Deploy the disconnected operations as a virtual machine (VM) appliance that integrates with the Azure Local network. This setup supports robust and reliable operations even when internet connectivity is intermittent or unavailable.

## Network checklist

Use this checklist to plan your network for disconnected operations on Azure Local:

- Review [Physical network requirements for Azure Local](../concepts/physical-network-requirements.md).

- Check [System requirements for Azure Local](../concepts/system-requirements.md).

- Develop the Azure Local network plan for disconnected operations:
  
  - Create the [host network plan (intents and switches)](../plan/cloud-deployment-network-considerations.md).
  
  - Reserve the management IP address pool.

- Set up the network for disconnected operations (ingress and management network):

  - Assign an ingress IP within the management IP address pool subnet. Make sure it doesn't overlap with the range IP used during deployment.

  - Check that the container network range doesn't conflict with the external network.

- Make sure the Domain Name System (DNS) server is accessible for disconnected operations. Set it up during deployment to flow through the ingress vNIC/IP.

- Check that the DNS server can resolve the endpoints for the ingress IP.

- Check that the disconnected operations appliance can reach endpoints (IP and port) through the ingress vNIC/IP.

- Make sure an identity provider is routable and accessible from the disconnected operations appliance on the management network (intent).

- Set up the external network so services outside Azure Local can resolve and route traffic to the disconnected operations ingress IP (port 443).

## Virtual network interface cards and network integration

The disconnected operations VM appliance uses two virtual network interface cards (vNICs) that connect to the network intent.

These vNICs are:

- **Management vNIC**  
- **Ingress vNIC**  

Here's a high-level workflow for vNIC management and deployment:

- Connect the vNICs to the virtual switch for management, which links to your physical network.
- Set an IP address for the vNICs during deployment.
- Use the vNIC interfaces for bootstrapping, troubleshooting, operations, and regular use through the portal or CLI.
  
:::image type="content" source="./media/disconnected-operations/network/disconnected-operations-disaggregate-air-gapped.svg" alt-text="Screenshot of how the management cluster is deployed with disconnected operations in an air-gapped mode." lightbox=" ./media/disconnected-operations/network/disconnected-operations-disaggregate-air-gapped.svg":::

## Plan your ingress IP  

When planning the ingress IP, make sure it's in the same subnet as the Azure Local instance, but outside the reserved IP range. For example, if your cluster's subnet range is 192.168.1.0/24 and the reserved IP range is 192.168.1.1 - 192.168.1.10, choose an ingress IP like 192.168.1.11 or higher, so it doesn't overlap with the reserved range.

> [!NOTE]
> Disconnected operations has a built-in container network range that can interfere with your existing network range. If you already use the range 10.131.19.0/24, isolate this range from your disconnected operations environment.
>
> - You can't reconfigure the built-in container network range.

### IP checklist for the disconnected appliance  

Use this checklist to plan your IP addresses for the disconnected operations appliance:

- **Ingress IP**:
  - Connects to the management intent.
  - Uses the standard network path for the control plane and Azure Local features.
  - Requires DNS resolution to the target fully qualified domain name (FQDN).
  - Must be in the same subnet as the Azure Local instance, but outside the reserved range used for the instance deployment.

- **Management IP**:
  - Connects to the management intent.
  - Must be a valid, unused IP on the local network.
  - Must be reachable if you access lower management application programming interfaces (APIs) from outside the cluster.

### Configure Virtual Local Area Networks for ingress or management networks

If your ingress or management network (control plane appliance) requires a virtual local area network (VLAN), configure it as shown in the following example:

```powershell
# List network adapters
Get-VMNetworkAdapter
# Set the network adapter default vlan and to allow untagged.
Set-VMNetworkAdapterIsolation -ManagementOS -VMNetworkAdapterName "vManagement(ManagementCompute)" -DefaultIsolationID 2259 -IsolationMode Vlan -AllowUntaggedTraffic $true

```

### Plan DNS and public key infrastructure (PKI)  

During deployment of disconnected operations, you need an FQDN for your appliance that resolves to the ingress IP. Plan your DNS and public key infrastructure (PKI) before deploying disconnected operations. Also, consider how you want to use them to serve clients in your environment.

The ingress network has several endpoints based on the configured FQDN. You must be able to resolve these endpoints and keep them secure in your network. For a list of endpoints, see [PKI for disconnected operations](../manage/disconnected-operations-pki.md#ingress-endpoints).

> [!NOTE]
> Wildcard endpoints support backing services that users create dynamically, such as Azure Key Vault or Azure Container Registry. Your infrastructure needs to resolve a wildcard for these specific endpoints.

If you plan to connect the appliance to Azure, make sure your DNS infrastructure resolves the required Microsoft endpoints. Allow DNS requests from the disconnected operations appliance and make sure there's a network path from disconnected operations to the ingress network to reach the external endpoints.

For more information, see [Firewall requirements for Azure Local](../concepts/firewall-requirements.md).

### DNS requirements

You need an explicit zone in your DNS for the FQDN dedicated to your disconnected operations environment. The FQDN can't be on the same level as your domain controller.

#### Configure your DNS server (running Windows Server DNS role)

Here's an example:

```powershell  
$externalFqdn = 'autonomous.cloud.private'
$IngressIPAddress = '192.168.200.115'

Add-DnsServerPrimaryZone -Name $externalFqdn -ReplicationScope Domain

Add-DnsServerResourceRecordA -Name "*" -IPv4Address $IngressIPAddress -ZoneName $externalFqdn 
```

> [!NOTE]
> You need an explicit zone in your DNS for your disconnected operations environment. This zone can't be on the same level as your domain controller.

#### Verify your DNS setup

Here's an example:

```console  
nslookup portal.autonomous.cloud.private
```

Here's a sample output:

```console  
Name:    portal.autonomous.cloud.private
Address:  192.168.200.115
```

## Run appliance with limited connectivity  

Run the appliance in limited connectivity mode to simplify support and allow system-generated logs to flow directly to Microsoft without requiring export or import jobs. The disconnected appliance only needs to resolve a subset of these endpoints for observability and diagnostics.

In limited connectivity mode, the appliance resolves certain Microsoft endpoints for observability and diagnostics.

Here are the endpoints that the appliance needs to resolve:

| Observability and diagnostics | Endpoint |
| ------------------------------- | ---------- |
| Geneva Observability Services | gcs.prod.monitoring.core.windows.net <br></br> *.prod.warm.ingest.monitor.core.windows.net |
| Azure Connected Machine Agent Managed Identity | login.windows.net <br></br> login.microsoftonline.com <br></br> pas.windows.net <br></br> management.azure.com <br></br> *.his.arc.azure.com <br></br> *.guestconfiguration.azure.com |

:::image type="content" source="./media/disconnected-operations/network/disconnected-operations-disaggregate-limited-connectivity.svg" alt-text="Screenshot of how the management cluster is deployed with disconnected operations in a limited connected mode." lightbox=" ./media/disconnected-operations/network/disconnected-operations-disaggregate-limited-connectivity.svg":::

## Related content

- [Plan your identity for disconnected operations on Azure Local](./disconnected-operations-identity.md).
- [Security considerations for Azure Local with disconnected operations](./disconnected-operations-security.md).
- [Public key infrastructure (PKI) for disconnected operations on Azure Local](./disconnected-operations-pki.md).

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
