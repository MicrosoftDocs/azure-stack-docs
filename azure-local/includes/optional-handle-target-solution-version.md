---
ms.date: 12/01/2026
ms.topic: include
author: PragyaDw
ms.author: pradwivedi
ms.service: azure-local
---

### (Optional) Handle target solution version for automated deployments

Run the following commands to query the available platform updates and retrieve the validated solution recipe version associated with the platform version. Set `$solutionVersion` and `$platformVersion` to the current solution and platform versions identified in the installed ISO name, not the desired update versions. The following example uses the versions for the 2610 ISO.


```powershell
# Define the subscription, tenant, and region used in step 2.
$subscriptionId = ""
$tenantId = ""
$location = "eastus"

# Define the current solution and platform versions from the installed ISO.
$solutionVersion = "12.2610.1004.41"
$platformVersion = "12.2610.0.3098"
$solutionType = "HCI"
$apiVersion = "2025-12-01-preview"

# Sign in to the subscription used for registration.
Connect-AzAccount -Subscription $subscriptionId -Tenant $tenantId -ErrorAction Stop

# Build the request path.
$uri = "/subscriptions/$subscriptionId" +
 "/providers/Microsoft.AzureStackHCI/locations/$location" +
 "/platformUpdates/${solutionVersion}" +
 "?api-version=$apiVersion" +
 "&solution-type=$solutionType" +
 "&platform-version=$platformVersion"

# Query the platform updates applicable to the installed image.
$response = Invoke-AzRestMethod -Path $uri -Method GET -ErrorAction Stop
$result = $response.Content | ConvertFrom-Json -ErrorAction Stop

# Select the highest returned platform version.
$latestUpdate = $result.properties.platformUpdateDetails |
 Sort-Object { [version]$_.platformVersion } -Descending |
 Select-Object -First 1

if ([string]::IsNullOrWhiteSpace($latestUpdate.validatedSolutionRecipeVersion)) {
 throw "No validated target solution version was returned. Verify the subscription, region, and input versions before continuing."
}

# Use this value in the step 3 registration script.
$TargetSolutionVersion = $latestUpdate.validatedSolutionRecipeVersion
$TargetSolutionVersion
```
