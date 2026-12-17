---
title: Prerequisites for Azure Managed Lustre file systems
description: Learn about network and storage prerequisites to complete before you create an Azure Managed Lustre file system.
ms.topic: overview
ms.date: 10/16/2026
author: wolfgang-desalvador
ms.author: diberry
ms.reviewer: rohogue

# Intent: As an IT Pro, I need to understand network and storage requirements for using an Azure Managed Lustre file system, and I need to configure resource settings.
# Keyword: 

---

# Azure Managed Lustre file system prerequisites

This article explains the prerequisites that you must configure before creating an Azure Managed Lustre file system.

- [Network prerequisites](#network-prerequisites)
- [Blob integration prerequisites](#blob-integration-prerequisites)

## Network prerequisites

You supply the virtual network and subnet for Azure Managed Lustre networking. You have full control of which network security measures to apply, including which compute and other services can access Azure Managed Lustre. Ensure you follow the networking and security guidelines provided for Azure Managed Lustre. Include allowing required connections for essential services such as the Lustre protocol, engineering and diagnostic support, Azure Blob storage, and security monitoring. If your network settings disable one of the essential services, it leads to a degraded product experience or it reduces Microsoft’s support abilities.

You can't move a file system from one network or subnet to another after you create the file system.

Azure Managed Lustre accepts only IPv4 addresses. It doesn't support IPv6.

### Network size requirements

The size of the subnet you need depends on the size of the Azure Managed Lustre file system you create. Leave extra IP addresses available for other purposes, such as future deployments or compute resources in the same subnet. Azure reserves five IP addresses per subnet for its own use, such as DNS, gateway, and broadcast. To learn more, see [Private IP addresses](/azure/virtual-network/ip-services/private-ip-addresses).

The following table provides a rough estimate of the minimum subnet size required for Azure Managed Lustre file systems of different storage capacities.

> [!IMPORTANT]
> The subnet must be large enough to assign an IP address to all Azure Managed Lustre storage nodes, including:
>
> - All Object Storage Servers (OSSs)
> - All Metadata Servers (MDSs)
> - Any service or agent nodes required for data movement, such as services or agent nodes used for integration with Azure Blob Storage.
>
> The CIDR (Classless Inter-Domain Routing) values in the following table represent minimum guidance only. The exact number of required IP addresses depends on the specific configuration of the file system and enabled features.

| Storage capacity     | Recommended CIDR prefix value |
|----------------------|-------------------------------|
| 4 TiB to 16 TiB      | /27 or larger                 |
| 20 TiB to 40 TiB     | /26 or larger                 |
| 44 TiB to 92 TiB     | /25 or larger                 |
| 96 TiB to 196 TiB    | /24 or larger                 |
| 200 TiB to 400 TiB   | /23 or larger                 |

To determine the exact subnet size required for a specific Azure Managed Lustre configuration, query the service directly by using standard Azure interfaces such as REST APIs or the Azure CLI. For example, you can calculate the required subnet size for your precise file system SKU and capacity by running the following command:

```bash
az amlfs get-subnets-size --sku [SKU] --storage-capacity [capacity]
```

#### Other network size considerations

When you plan your virtual network and subnet, consider the requirements for any other services you want to locate within the Azure Managed Lustre subnet or virtual network.

If you're using Azure Kubernetes Service (AKS), follow [Plan network architecture for AKS with Azure Managed Lustre](/azure/aks/azure-managed-lustre-network-planning) for subnet, address-space, and connectivity requirements.

If you plan to host compute VMs on a different resource in the same virtual network, review the requirements before you create the virtual network and subnet for your Azure Managed Lustre system. When planning multiple clusters within the same subnet, you need to use an address space large enough to accommodate the total requirements for all clusters.

### Subnet access and permissions

Follow these guidelines when configuring your networking resources to work properly with the Azure Managed Lustre file system:

| Access type | Required network settings |
|-------------|---------------------------|
| DNS access  | Default: Use the Azure-based DNS server. <br>Advanced: [Guidelines for configuration with a custom DNS server](/azure/firewall/dns-settings). |
| Access between hosts on the Azure Managed Lustre subnet | Allow inbound and outbound access between hosts within the Azure Managed Lustre subnet. For example, you need access to TCP port 22 (SSH) for cluster deployment. |
| Azure cloud service access | Configure your network security group to permit the Azure Managed Lustre file system to access Azure cloud services from within the Azure Managed Lustre subnet.<br><br>Add an outbound security rule with the following properties:<br>- **Port**: Any<br>- **Protocol**: Any<br>- **Source**: Virtual Network<br>- **Destination**: "AzureCloud" service tag<br>- **Action**: Allow<br><br>Note: Configuring the Azure cloud service also enables the necessary configuration of the Azure Queue service.<br><br>For more information, see [Virtual network service tags](/azure/virtual-network/service-tags-overview). |
| Lustre access<br>(TCP ports 988, 1019-1023) | Your network security group must allow inbound and outbound traffic for TCP port 988 and TCP port range 1019-1023. Allow these rules between hosts on the Azure Managed Lustre subnet, and between any client subnets and the Azure Managed Lustre subnet. No other services can reserve or use these ports on your Lustre clients. The default rules `65000 AllowVnetInBound` and `65000 AllowVnetOutBound` meet this requirement. |
| Outbound networking access from the Azure Managed Lustre subnet | Starting March 31, 2026, new virtual networks default to using private subnets, which disables default outbound access from the subnet unless you explicitly enable it or use a NAT gateway. Azure Managed Lustre requires outbound access from the subnet to specific domains and ports as detailed in its [outbound security rules](configure-network-security-group.md#create-outbound-security-rules) for deployment, security monitoring, and telemetry. Ensure your subnet is created with outbound access by either disabling the private subnet option or using one of the supported methods in the [default outbound networking guide](/azure/virtual-network/ip-services/default-outbound-access). |

For detailed guidance about configuring a network security group for Azure Managed Lustre file systems, see [Create and configure a network security group](configure-network-security-group.md#create-and-configure-a-network-security-group).

#### Known limitations

The following known limitations apply to virtual network settings for Azure Managed Lustre file systems:

- Azure Managed Lustre and Azure NetApp Files resources can't share a subnet. If you use the Azure NetApp Files service, you must create your Azure Managed Lustre file system in a separate subnet. The deployment fails if you try to create an Azure Managed Lustre file system in a subnet that contains or contained Azure NetApp Files resources.
- If you use the `ypbind` daemon on your clients to maintain Network Information Services (NIS) binding information, ensure that `ypbind` doesn't reserve port 988. You can either manually adjust the ports that `ypbind` reserves, or ensure that your system startup infrastructure starts your Lustre client mount before starting `ypbind`.

> [!NOTE]
> After you create your Azure Managed Lustre file system, several new network interfaces appear in the file system's resource group. Their names start with **amlfs-** and end with **-snic**. Don't change any settings on these interfaces. Specifically, leave the default value, **enabled**, for the **Accelerated networking** setting. Disabling accelerated networking on these network interfaces degrades your file system's performance.

## Blob integration prerequisites

You need this section only if you plan to integrate your Azure Managed Lustre file system with Azure Blob Storage. To learn more about blob integration, see [Use Azure Blob storage with an Azure Managed Lustre file system](blob-integration.md).

Azure Managed Lustre works with storage accounts that have hierarchical namespace enabled and storage accounts with a nonhierarchical, or flat, namespace. The following minor differences apply:

- For a storage account with hierarchical namespace enabled, Azure Managed Lustre reads POSIX attributes from the blob header.
- For a storage account that *does not* have hierarchical namespace enabled, Azure Managed Lustre reads POSIX attributes from the blob metadata. A separate, empty file with the same name as your blob container contents is created to hold the metadata. This file is a sibling to the actual data directory in the Azure Managed Lustre file system.

To integrate Azure Blob Storage with your Azure Managed Lustre file system, create or configure the following resources before you create the file system:

- [Storage account](#storage-account)
- [Blob containers](#blob-containers)

### Storage account

You must create a storage account or use an existing one. The storage account must have the following settings:

- **Account type** - A compatible storage account type. To learn more, see [Supported storage account types](#supported-storage-account-types).
- **Access roles** - Role assignments for both the caller that creates the file system and the HPC Cache Resource Provider. To learn more, see [Required access roles](#access-roles-for-blob-integration).
- **Access keys** - The storage account must have the storage account key access setting set to **Enabled**.
- **Subnet access** - The storage account must be accessible from the Azure Managed Lustre subnet. To learn more, see [Enable subnet access](#enable-subnet-access).

#### Supported storage account types

You can use the following storage account types with Azure Managed Lustre file systems:

| Storage account type  | Redundancy                          |
|-----------------------|-------------------------------------|
| Standard              | Locally redundant storage (LRS), geo-redundant storage (GRS)<br><br>Zone-redundant storage (ZRS), read-access-geo-redundant storage (RAGRS), geo-zone-redundant storage (GZRS), read-access-geo-zone-redundant storage (RA-GZRS) |
| Premium - Block blobs | LRS, ZRS |

For more information about storage account types, see [Types of storage accounts](/azure/storage/common/storage-account-overview#types-of-storage-accounts).

#### Access roles for blob integration

When you create an Azure Managed Lustre file system with Blob integration, both the caller that submits the creation request and the **HPC Cache Resource Provider** service principal need authorization to access your storage account. Use [Azure role-based access control (Azure RBAC)](/azure/role-based-access-control/) to assign permissions.

Before creating the file system, assign both of the following roles to each principal at the **storage account scope**:

- [Storage Account Contributor](/azure/role-based-access-control/built-in-roles#storage-account-contributor)
- [Storage Blob Data Contributor](/azure/role-based-access-control/built-in-roles#storage-blob-data-contributor)

| Principal | Identity to assign the roles to |
| --- | --- |
| Creation caller | The user, service principal, or managed identity that submits the Azure Managed Lustre creation request. For portal deployments, this is the signed-in user. For automated deployments, use the identity authenticated by the deployment tool or pipeline. |
| HPC Cache Resource Provider | The service principal used by Azure Managed Lustre to access Blob Storage. The caller's role assignments are required in addition to this principal's role assignments, not instead of them. |

Use the caller's Microsoft Entra object ID (principal ID) to identify the principal for role assignments. For a service principal, this ID is its object ID, not its application (client) ID. Assign each role on the storage account that contains the data and logging containers, not on the Azure Managed Lustre resource or only on an individual container. This requirement applies regardless of whether you create the file system through the Azure portal or an automation interface.

> [!IMPORTANT]
> Both principals must have both roles before you create your Azure Managed Lustre file system with Blob integration. File system creation fails if either principal lacks a required storage account permission. It can take up to five minutes for the role settings to propagate through the Azure environment.

To assign the roles, you need `Microsoft.Authorization/roleAssignments/write` permission at the storage account scope, such as through the **Owner**, **Role Based Access Control Administrator**, or **User Access Administrator** role. If you don't have this permission, ask an administrator to make the assignments.

To add the roles for both principals, follow these steps:

1. Go to your storage account and select **Access control (IAM)** in the left navigation pane.
1. Select **Add** > **Add role assignment** to open the **Add role assignment** page.
1. Select **Storage Account Contributor**.
1. On the **Members** tab, select **User, group, or service principal**, and select **HPC Cache Resource Provider**.

   > [!TIP]
   > If you can't find the HPC Cache Resource Provider, search for **storagecache** instead. **storagecache Resource Provider** was the service principal name before general availability of the product.

1. Select **Review + assign** to review and save the assignment.
1. Repeat the role assignment process to assign **Storage Blob Data Contributor** to **HPC Cache Resource Provider**.
1. After you assign both roles to **HPC Cache Resource Provider**, use the same process to assign **Storage Account Contributor** and **Storage Blob Data Contributor** to the creation caller. On the **Members** tab, select **User, group, or service principal** for a user or service principal, or **Managed identity** for a managed identity. Select the identity that submits the creation request.
1. In **Access control (IAM)**, verify that both principals have both roles on this storage account before starting deployment.

For detailed steps, see [Assign Azure roles using the Azure portal](/azure/role-based-access-control/role-assignments-portal).

##### Check the caller's access with Azure CLI

Use [Azure CLI](/cli/azure/get-started-with-azure-cli) or Bash in [Azure Cloud Shell](/azure/cloud-shell/overview), authenticated as the identity that creates the file system. To check the current sign-in and tenant, run:

```azurecli
az account show --query "{Principal:user.name,Type:user.type,Tenant:tenantId,Subscription:id}" --output table
```

For a user sign-in, show the current user's principal ID:

```azurecli
az ad signed-in-user show --query "{Name:displayName,PrincipalId:id,UserPrincipalName:userPrincipalName}" --output table
```

To list that user's role assignments for the storage account, run the following commands in Bash. Replace the placeholders in `storageAccountId` with the subscription, resource group, and account name of the **storage account**, which might be in a different subscription from the file system.

```azurecli
storageAccountId="/subscriptions/<storage-subscription-id>/resourceGroups/<storage-resource-group>/providers/Microsoft.Storage/storageAccounts/<storage-account-name>"

principalId=$(az ad signed-in-user show --query id --output tsv) &&
az role assignment list \
    --assignee "$principalId" \
    --scope "$storageAccountId" \
    --include-groups \
    --include-inherited \
    --query "[].{Role:roleDefinitionName,PrincipalId:principalId,Scope:scope}" \
    --output table
```

The list includes assignments through group membership and inherited assignments. In the **Role** column, look for **Storage Account Contributor** and **Storage Blob Data Contributor**. For each role, verify that the **Scope** column shows the storage account's resource ID.

> [!NOTE]
> `az ad signed-in-user show` works only for user sign-ins. For a service principal or managed identity, set `principalId` to that identity's object ID instead of running the signed-in-user command, and omit `--include-groups` from the role-list command. Don't use an application (client) ID as the principal ID. Directory lookups and group membership queries require [Microsoft Graph permissions](/graph/permissions-overview). If a lookup fails, [check your access in the Azure portal](#check-your-access-in-the-azure-portal) or ask an administrator to verify the assignments.

For more information, see [az ad signed-in-user show](/cli/azure/ad/signed-in-user#az-ad-signed-in-user-show) and [List Azure role assignments using Azure CLI](/azure/role-based-access-control/role-assignments-list-cli).

##### Check your access in the Azure portal

1. Sign in to the Azure portal as the user who creates the file system.
1. Open the storage account that contains the data and logging containers.
1. Select **Access control (IAM)**, and then select the **Check access** tab.
1. Select **View my access** to check your own access. If your portal shows integrated Privileged Identity Management (PIM) controls, your assignments appear directly on the **Check access** tab.
1. Review the role assignments and their scopes. Verify the required **Storage Account Contributor** and **Storage Blob Data Contributor** assignments on the storage account. If a required role is only eligible through PIM, activate it before deployment.

Checking your own access doesn't verify the permissions of an automation identity or the HPC Cache Resource Provider. To check another principal, use **Check access** on the same tab and select that principal.

For illustrated instructions, see [Check access to an Azure resource](/azure/role-based-access-control/check-access). For PIM, see [Activate eligible Azure role assignments](/azure/role-based-access-control/role-assignments-eligible-activate).

#### Enable subnet access

Configure network access of the storage account to enable public access from all networks or from the subnet configured with the Azure Managed Lustre system.  If you choose to disable public access to the storage account (private endpoints), see [Private endpoints](#private-endpoints-optional).

To enable storage account access from the Azure Managed Lustre subnet, follow these steps:

1. Go to your storage account and expand **Security + Networking** in the left navigation pane.
1. Select **Networking**.
1. Under Public network access, select the option for either **Enable public access from selected virtual networks and IP Addresses** (recommended) or **Enable public access from all networks**. If you choose **Enable public access from selected virtual networks and IP Addresses**, continue with the following steps. If you choose **Enable public access from all networks**, go to the last step to **Save**.
![Screenshot showing Enable public access from selected virtual networks and IP Addresses in the Network access section.](./media/prerequisites/storage-account-subnet-access.png)
1. Under Virtual networks, select **Add existing virtual network**.
1. On the right, select the Virtual networks and Subnets used by Azure Managed Lustre.
1. Select **Enable**.
1. In the upper left, select **Save**.

### Blob containers

You need two separate blob containers in the same storage account. Use the containers for the following purposes:

- **Data container**: A blob container in the storage account that contains the files you want to use in the Azure Managed Lustre file system.
- **Logging container**: A second container for import and export logs in the storage account. You must store the logs in a different container from the data container.

> [!NOTE]
> You can add files to the file system later from clients. However, files added to the original blob container after you create the file system aren't imported to the Azure Managed Lustre file system unless you [create an import job](create-import-job.md).

### Private endpoints (optional)

If you use a private endpoint with your blob setup, you must enable the private endpoint setting **Integrate with private DNS Zone** during the creation of a new endpoint. This setting ensures Azure Managed Lustre can resolve the storage account name.

- **Integrate with Private DNS zone**: Set to **Yes**.

![Screenshot showing the DNS tab of the Endpoint setup process.](./media/prerequisites/blob-endpoints-dns-settings.png)

## Next steps

- [Create an Azure Managed Lustre file system in the Azure portal](create-file-system-portal.md)
