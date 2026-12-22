---
title: Acquire Disconnected Operations for Azure Local
description: Learn how to set up disconnected operations for Azure Local. Create a resource in the Azure portal and download the necessary files.
ms.topic: how-to
author: scompton1045
ms.author: scompton
ms.date: 12/22/2026
ms.reviewer: haraldfianbakken
ai-usage: ai-assisted
ms.subservice: hyperconverged
---

# Acquire disconnected operations for Azure Local

::: moniker range=">=azloc-2602"

This article explains how to acquire disconnected operations for Azure Local. Learn how to create a virtual appliance resource in the Azure portal, download installation files, and get support from Microsoft for your deployment.

## Prerequisites

- An active Azure subscription.  
- An approval for disconnected operations for Azure Local.
- An Azure account with Role-Based Access Control (RBAC) rights to create a disconnected operations instance.

When you finish these steps, you get:

- A disconnected operations instance in Azure that represents your on-premises virtual appliance.
- The files you need to deploy Azure Local disconnected operations.
- The correct ISO image required for Azure Local deployments.

> [!NOTE]
> Azure CLI isn't supported. Use the REST API if you need automation capabilities. For more information, see [Azure CLI REST command documentation](/cli/azure/use-azure-cli-rest-command?tabs=bash).

## Create virtual appliance and download installation files

To create a virtual appliance and download the required files for your on-premises installation, follow these steps:

1. Sign in to [the portal](https://portal.azure.com) and navigate to **Azure Local**. 
1. From the same browser session, select this [link](https://aka.ms/get-disconnected-operations).

    > [!NOTE]
    > If your subscription isn't approved for **Disconnected operations**, any action (such as create) fails.

1. From the **Disconnected operations** tab, select **Create**.

    :::image type="content" source="media/disconnected-operations/set-up/azure-local-page.png" alt-text="Screenshot of Azure Local for Disconnected operations page." lightbox="media/disconnected-operations/set-up/azure-local-page.png":::

1. On the **Basics** tab, complete these required fields:  

    | Field | Description |  
    | --------------------- | ------------ |  
    | **Subscription** | The subscription where you want to place the resource. |  
    | **Resource group** | The resource group where you want to place the resource. |  
    | **Virtual appliance name** | The name to identify your disconnected operations appliance. For example, *no-site-1*. |  
    | **Region** | The Azure region where you want to place the metadata. There's no metadata from the on-premises installation itself. This region is used for billing and support purposes. |  
    | **Outbound connectivity** | Select how you intend to deploy your disconnected operations appliance: <br></br> **Option 1: Limited connectivity** <br></br> Use this option if you want the appliance to be connected to Azure. This option: <br></br> - Simplifies management and supportability, should you require it. <br></br> - You optionally connect the control plane appliance for ease of management (to for example, get support, simplify update of appliance). <br></br> - All Azure Local (node) traffic and Arc agentry stays local on your network <br></br>  **Option 2: Air-gapped** </br></br> Use this option if you have no way or desire of connecting the appliance to Azure. <br></br> - You always need to import and export data in both directions (such as logs for support and updates) in and out of your datacenter when required. |
    | **Pricing model** | **2 month free trial** - Limited 2-month free trial. You can't create additional trials after you create an instance of disconnected operations.<br></br>**Capacity - Annual term** - Capacity based pricing is based on total Azure Local physical cores that you manage with disconnected operations. You pay monthly during the annual term after you create this resource. |  
    | **Cores** | Number of Azure Local physical cores you plan on deploying and managing disconnected operations. |

    > [!NOTE]
    > Both modes allow you to operate the control plane and surrounding Azure Local nodes fully disconnected.

    :::image type="content" source="media/disconnected-operations/set-up/basics-page.png" alt-text="Screenshot of the Basics page and required fields to create a virtual appliance." lightbox="media/disconnected-operations/set-up/basics-page.png":::

1. Select **Review + create** and check that the validation succeeds.

1. Review the privacy statement for Azure Local-disconnected operations and check the box to agree.

1. Then, select **Create**.

    :::image type="content" source="media/disconnected-operations/set-up/create-validation.png" alt-text="Screenshot of the validation page to create your virtual appliance resource." lightbox="media/disconnected-operations/set-up/create-validation.png":::

1. After the deployment finishes, go to your new resource. You see the resource details on the appliance page.

    > [!NOTE]
    > For the next two steps, see the supplemental documentation for getting the appliance.

1. Look for the **download manifest** and **get virtual appliance** actions. You need these files for your on-premises installation.

    | Action | Description | Estimated download size |  
    | ------ | ------------- | ---------------- |  
    | Manifest file | Identified as `AzureLocal.DisconnectedOperations.Appliance.manifest`. You need this file for deployment and to activate the appliance. It contains the required licensing information and more. | < 1 KB |  
    | Appliance | Shows a set of files you can download, identified as  `AzureLocal.disconnectedoperations.zip`, `ArcA_LocalData_A.vhdx`, `ArcA_SharedData_A.vhdx`, `OSAndDocker_A.vhdx`, `ArcA_SharedData_ACSBlob_A.vhdx`, and `ArcA_SharedData_ACSTable_A.vhdx`. These files contain the virtual hard disks and virtual machine together with the operations module required to deploy and configure the virtual appliance as a whole. You can download each file individually or run the script provided on the page to automate the download. | 250 GB+ |  

1. Select **download manifest**.

    :::image type="content" source="media/disconnected-operations/set-up/new-appliance.png" alt-text="Screenshot of the resource page for the virtual appliance you created." lightbox="media/disconnected-operations/set-up/new-appliance.png":::

1. Select **get virtual appliance** and download each file in the list. This process can take several hours. When completed, move these files to a single folder. Unzip the `AzureLocal.disconnectedoperations.zip` file in that folder. After you extract the zip file, delete it. You should have the following files required for installation in the folder after this step:

    - manifest.xml
    - OperationsModule
    - IRVM.zip
    - ArcA_LocalData_A.vhdx
    - ArcA_SharedData_A.vhdx
    - ArcA_SharedData_ACSBlob_A.vhdx
    - ArcA_SharedData_ACSTable_A.vhdx
    - OSAndDocker_A.vhdx
    - Storage.json

    > [!NOTE]
    > To download files faster, select and run the script from the portal instead of downloading each file individually.

1. When the steps are complete, put all the files in a share or on portable media. You need these files during deployment.

### Download Azure Local ISO

1. Sign in to [the portal](https://portal.azure.com) and navigate to **Azure Local**.
1. Select **Download software**.
1. Download Azure Local OS.
1. Select a subscription where you registered the `Microsoft.AzureStackHCI` resource provider.
1. Select the software version that's compatible with the version you're using.
1. Read the privacy notice and select **Download**.

Make sure you have the ISO available to install on your Azure Local nodes.

### Review disconnected operations for Azure Local compatible versions

| Disconnected Operations Milestone | Disconnected Operations Build | Azure Local Build | TargetSolution Version |
|--|--|--|--|
| 2611 | 2611.1.26824 | AzureLocal24H2.26100.32230.LCM.12.2610.0.3098 | 12.2611.1004.10 |
| 2610 | 2610.2.26835\* | AzureLocal24H2.26100.32230.LCM.12.2610.0.3098 | 12.2610.1004.41 |
| 2609 | 2609.3.26842\* | AzureLocal24H2.26100.32230.LCM.12.2609.0.3009 | 12.2609.1003.7 |
| 2608 | 2608.1.26197 | AzureLocal24H2.26100.32230.LCM.12.2608.0.3020 | 12.2608.1003.9 |
| 2607 | 2607.1.26162 | AzureLocal24H2.26100.32230.LCM.12.2607.0.3096 | 12.2607.1003.73 |
| 2606 | 2606.1.26063 | AzureLocal24H2.26100.32230.LCM.12.2606.0.3008 | 12.2606.1003.205 |
| 2605 | 2605.1.25825 | AzureLocal24H2.26100.32230.LCM.12.2605.1.3001 | 12.2605.1003.1003 |
| 2604 | 2604.3.25706 | AzureLocal24H2.26100.32230.LCM.12.2604.2.3003 | 12.2604.1003.1005 |
| 2603 | 2603.1.25508 | AzureLocal24H2.26100.32230.LCM.12.2603.0.3012 |
| 2602 | 2602.1.25411 | AzureLocal24H2.26100.32230.LCM.12.2602.0.3018 |
| 2601 | 2601.1.24997 | AzureLocal24H2.26100.1742.LCM.12.2601.0.3137 |
| 2512 | 10.1065058340.24001 | AzureLocal24H2.26100.1742.LCM.12.2512.0.3021 |
| 2511 | 10.1064997818.22636 | AzureLocal24H2.26100.1742.LCM.12.2511.0.3038 |
| 2509 | 9.1064929344.21347 | AzureLocal24H2.26100.1742.LCM.12.2508.0.3201 |
| 2508 | 8.1064855627.20050 | AzureLocal24H2.26100.1742.LCM.12.2506.0.3136 |
| M2 | 7.1064837202.19761 | AzureLocal24H2.26100.1742.LCM.12.2506.0.3136 |
| M1 | 6.1064663200.16860 | AzureLocal24H2.26100.1742.LCM.10.2411.2.3003 |

> [!NOTE]
> For new deployments, ensure you have the matching Azure Local build with your Azure Local deployment.
> Azure Local can never be on a newer version than your Disconnected operations build (control plane).
>
> The previous disconnected operations builds for 2610 (`2610.1.26525`) and 2609 (`2609.1.26316`) are no longer available for download. Use the replacement builds marked with an asterisk in the table.

## Original equipment manufacturer (OEM) golden images with lower version

If your nodes come preinstalled with a golden image, update the image so it reaches the correct target solution version. For exact versions, see the [Azure Local update versions](https://aka.ms/azureedgeupdates).

## Related content

- [Deploy disconnected operations for Azure Local](disconnected-operations-deploy.md).

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
