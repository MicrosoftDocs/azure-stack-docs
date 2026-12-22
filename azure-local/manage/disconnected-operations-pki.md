---
title: Understand Public Key Infrastructure (PKI) requirements for disconnected operations on Azure Local
description: Learn about public key infrastructure (PKI) requirements for disconnected operations on Azure Local. Discover how to create certificates to secure endpoints and ensure a trusted deployment.
ms.topic: concept-article
author: scompton1045
ms.author: scompton
ms.date: 12/22/2026
ms.reviewer: haraldfianbakken
ai-usage: ai-assisted
ms.subservice: hyperconverged
---

# Public key infrastructure (PKI) for disconnected operations on Azure Local

::: moniker range=">=azloc-2602"

This article explains the public key infrastructure (PKI) requirements for disconnected operations on Azure Local. You learn how to create certificates to secure appliance endpoints and ensure secure communication in your environment.

## PKI overview for disconnected operations

PKI for disconnected operations is essential for securing the endpoints that the disconnected operations appliance provides. Create and manage digital certificates to ensure secure communication and data transfer within your Azure Local environment.

## PKI requirements

Certificates must come from a public certificate authority (CA) or enterprise certificate authority. Make sure your certificates are part of the Microsoft Trusted Root Program. For more information, see [List of Participants - Microsoft Trusted Root Program](/security/trusted-root/participants-list).  

Group mandatory certificates by area with the appropriate Subject Alternative Name (SAN). Before you create the certificates, review these requirements:

- The use of self-signed certificates isn't supported. We recommend you use certificates issued by an enterprise CA.
- Disconnected operations require several external certificates for the endpoints it exposes.
- Generate individual certificates for each endpoint and copy them into the corresponding directory or folder structure. These certificates are required for disconnected operations deployment.
- Define the subject and SAN for all certificates, as required by most browsers.
- All certificates should share the same trust chain and have at least a two-year expiration from the day of deployment.
- Export all root certificates in Base64 encoded format. The resulting file typically has a .cer, .crt, or .pem extension.
- For fully disconnected deployments:
  - Use a private or internal certificate authority (CA).
  - Only internal network access to the certificate revocation list (CRL) endpoint is required.
  - Internet connectivity isn't required.
  - Make sure your disconnected operations infrastructure can reach the CRL endpoint specified in the certificates' CRL Distribution Point (CDP) extension. 
  - Use the script in the appendix to validate your CRL endpoints if you're unsure whether your setup is correct.
  - Don't use a public or external CA. Deployments fail if certificates come from a public CA, because internet connectivity is required to access the CRL and Online Certificate Status Protocol (OCSP) services for HTTPS.  

### Ingress endpoint certificate requirements

This table lists the mandatory certificates required for disconnected operations on Azure Local.

| Service | Required certificate subject (SN)  |  Subject Alternative Name (SAN) |
| ------------------- | ---------------------- |  ---------------------- |  
| Azure Blob storage |  `*.blob.fqdn` | `*.blob.fqdn` |
| Azure Container Registry |  `*.edgeacr.fqdn` |   `*.edgeacr.fqdn` |
| Azure queue storage |  `*.queue.fqdn` | `*.queue.fqdn` |
| Azure Service Bus |  `*.servicebus.fqdn` | `*.servicebus.fqdn` |
| Azure Table storage |  `*.table.fqdn` |   `*.table.fqdn` |
| Azure Key Vault |  `*.vault.fqdn` | `*.vault.fqdn` | 
| Admin management |  `adminmanagement.fqdn` |  `adminmanagement.fqdn` |
| Arc for Server Agent data service |  `agentserviceapi.fqdn` |  `agentserviceapi.fqdn` |
| Arc configuration data plane <br></br> Azure Arc-enabled Kubernetes |  `arckubernetesconfig.fqdn` |  `arckubernetesconfig.fqdn` |
| Azure Resource Manager |  `armmanagement.fqdn`  | `armmanagement.fqdn``management.fqdn` |
| Public portal catalog apis|  `catalogapi.fqdn` |  `catalogapi.fqdn` |
| Azure Data Policy |  `data.policy.fqdn` |   `data.policy.fqdn` |
| Azure Arc resource bridge data plane |  `dp.appliances.fqdn` | `dp.appliances.fqdn` |
| Licensing |  `dp.aszrp.fqdn` | `dp.aszrp.fqdn` |
| Front end appliances |  `frontend.appliances.fqdn` | `frontend.appliances.fqdn` |
| Graph |  `graph.fqdn` | `graph.fqdn` |
| Arc guest notification service |  `guestnotificationservice.fqdn` | `guestnotificationservice.fqdn` |
| Arc for server |  `his.fqdn` |  `his.fqdn` |
| Public portal hosting |  `hosting.fqdn` |   `hosting.fqdn` |
| Secure token service |  `login.fqdn` | `login.fqdn` |
| Public portal |  `portal.fqdn` |   `portal.fqdn` |

> [!NOTE]
> **The Azure Resource Manager certificate** must be a single certificate with subject `armmanagement.fqdn` and Subject Alternative Names `armmanagement.fqdn` and `management.fqdn`. Starting with 2611, deployment and certificate rotation reject an ARM certificate missing either name, and updates are blocked until it is rotated with `Set-ApplianceExternalEndpointCertificates`. `Get-ApplianceHealthState` warns if the current certificate is missing a name.


### Management endpoints

The management endpoint requires two certificates. Put these certificates in the same folder, *ManagementEndpointsCerts*. The certificates are:

| Management Endpoint Certificate | Required certificate subject |
| ---------------------- | ------------------ |
| Server | Management endpoint IP address: $ManagementIngressIpAddress. <br> If the management endpoint IP is `192.168.50.100`, the server certificate's subject name must match exactly. For example, **Subject = 192.168.50.100**. You can also use a fully qualified domain name (FQDN) as a server name (SN) as long as it resolves to the management IP address. |
| Client | Use a certificate subject that helps you distinguish it from others. Any string is acceptable. <br> For example, **Subject = ManagementEndpointClientAuth**. |

## Create certificates to secure endpoints

### Ingress endpoints

On the host machine or Active Directory virtual machine (VM), follow the steps in this section to create certificates for the ingress traffic and external endpoints of the disconnected operations appliance. The OperationsModule provides helper methods to generate certificate signing requests or automate the full certificate creation.

You need these certificates to deploy the disconnected operations appliance. You also need the public key for your local infrastructure to provide a secure trust chain.

> [!NOTE]
> **IngressEndpointsCerts** is the folder where you store all certificate files. **IngressEndpointPassword** is a secure string with the certificate password.

1. Connect to the CA.
1. Create a folder named **IngressEndpointsCerts**. Use this folder to store all certificates.
1. Create the certificates by using the OperationsModule helper method with the target **IngressEndpointsCerts** folder.
1. View and copy the certificates (.pfx files) exported to **IngressEndpointsCerts**.

The following script shows you how to use the OperationsModule to generate certificates. The script creates Certificate Signing Requests (CSRs), submits them to your Certificate Authority (CA), and then exports the generated certificates with password protection.

> [!NOTE]
> Run this script on a domain-joined machine by using an account with Domain Administrator access to issue certificates.

  ```PowerShell
  # Make sure you have the OperationsModule in this folder
  # In the Appendix you can find an alternative to the OperationModule if you prefer writing your own automation

  $applianceConfigBasePath = "C:\AzureLocalDisconnectedOperations\"
  $fqdn = "aldo.cloud.private" 
  $IngressEndpointsCertsFolder = 'C:\Certs\IngressEndpointsCerts'
  $certPassword  = Read-Host 'Password for output certificate file .pfx' -AsSecureString
  ## Automation alternative
  ## $certPassword =  (ConvertTo-SecureString "REPLACEME" -AsPlainText -Force)
  $caName = "mycaserver.contoso.com\Contoso-RootCA" # Replace with your CA server and CA name (Run certutil -config - -ping to find the names)
  
  Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force

  New-ApplianceExternalCertificatesFromCA -ExternalFQDN $fqdn -OutputFolder $IngressEndpointsCertsFolder -CAConfig $caName -CertificatePassword $certPassword
  ```

### Management endpoint

Here's an example of how to create certificates for securing the management endpoint. 

> [!NOTE]
> Run this script on a domain-joined machine by using an account with Domain Administrator access to issue certificates.
>
> After you create the certificates, copy the management certificates (*.pfx) to the directory structure represented in ManagementEndpointCerts.

```powershell
$applianceConfigBasePath = "C:\AzureLocalDisconnectedOperations\"
$fqdn = "aldo.cloud.private" 
$managementEndpointIp = '192.168.100.25'
$managementEndpointCertsFolder = 'C:\Certs\ManagementEndpointsCerts'
$certPassword  = Read-Host 'Password for output certificate file .pfx' -AsSecureString
## Automation alternative
## $certPassword =  (ConvertTo-SecureString "REPLACEME" -AsPlainText -Force)
$caName = "mycaserver.contoso.com\Contoso-RootCA" # Replace with your CA server and CA name (Run certutil -config - -ping to find the names)

Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force

New-ApplianceManagementCertificatesFromCA -ManagementEndpoint $managementEndpointIp -OutputFolder $managementEndpointCertsFolder -CAConfig $caName -CertificatePassword $certpassword

# Alternative pass -CertificateTemplate 'MyTemplate' to override the default Webserver 
# New-ApplianceManagementCertificatesFromCA -ManagementEndpoint $managementEndpointIp -OutputFolder $managementEndpointCertsFolder -CAConfig $caName -CertificatePassword $certpassword -CertificateTemplate 'MyTemplate'
```

> [!NOTE]
> If you don't have a template called **Webserver**, the method fails when issuing certificates. You can override the default name and use a different template name. 
>
> Use the following parameter to override the template name when creating certificates: `-CertificateTemplate 'MyTemplate'`


## Export root CA certificate

You need the root certificate public key for deployment. Export the root certificate with base64 encoding. 

Here's an example of how to export your root certificate public key:

```powershell
$applianceRootcert = "C:\AzureLocalDisconnectedOperations\applianceRoot.cer"
$dcName = "corp.contoso.com"
$caName = "$($dcname)$\Contoso-RootCA" # Replace with your CA server and CA name (Run certutil -config - -ping to find the names)

# Option 1) Get the Root CA certificate by its name:
$RootCACert = Get-ChildItem -Path Cert:\LocalMachine\Root | Where-Object { $_.Subject -like "*$($dcname)*" } | Select-Object -First 1

# # Option 2) Get the Root CA certificate by its thumbprint:
$RootCACert = Get-ChildItem -Path Cert:\LocalMachine\Root | Where-Object { $_.Thumbprint -eq "AA11BB22CC33DD44EE55FF66AA77BB88CC99DD00" } | Select-Object -First 1

# Check you have the correct Root CA certificate:
$RootCACert

# If it matches, export in CER (DER) format
Export-Certificate -Cert $RootCACert -FilePath "C:\Temp\RootCA-DER.cer" -Type CERT

# Finally, convert from CER (DER) to Base-64 CER (and store it in $applianceRootcert)
certutil -encode "C:\Temp\RootCA-DER.cer" $applianceRootcert

## Alternative method (If CA is setup and responds)
# certutil -ca.cert $applianceRootCert
```

For more information, see [Active Directory Certificate Services](/troubleshoot/windows-server/certificates-and-public-key-infrastructure-pki/export-root-certification-authority-certificate).

>[!NOTE]
> **Root certificate is required.** Use the explicit root certificate, not an intermediate certificate. Deployment fails if the full trust chain for the ingress endpoint certificate is missing.



## Obtain certificate information for identity integration
::: moniker-end

::: moniker range=">=azloc-2611"
### OIDC certificate trust change and recovery
Previously, when no OIDC certificates were supplied through the Winfield module, the identity service accepted any certificate presented by the external identity provider.

Starting with 2611, an empty tlsTrustBundle uses normal operating-system TLS certificate validation instead. It doesn't disable validation or reject every certificate. The relevant trust store is the ALDO backend's OS trust store, not the administrator's workstation.

Customers using private-CA or self-signed ADFS certificates that the backend OS doesn't trust must configure the certificate chain by using either of the following approaches:

| When |	How |
|------|---------|
| Before upgrading the appliance to 2611 | 	Patch OidcCertChainInfo through the Operations module. |
| After upgrading to 2611 | Patch the IdP's tlsTrustBundle through the Graph API, directly or with the general Update-AzLocalIdentityProvider helper provided in the [appendix](#update-azlocalidentityprovider-script).  |

These approaches are alternative paths; customers don't need to do both. Configuring trust before upgrading avoids potential sign-in interruption. If external sign-in is already broken after upgrading, use the automation service principal to authenticate and perform the Graph update.

### Update trust chain 
Prepare the public certificate chain
Obtain the required public root and intermediate certificates through your trusted PKI process. 

Here's an example using public DER .cer files.
```powershell

$certificatePaths = @(
    'C:\Certificates\adfs-root.cer'
    'C:\Certificates\adfs-intermediate.cer'
)

$oidcCertificates = @(
    foreach ($path in $certificatePaths) {
        [System.Security.Cryptography.X509Certificates.X509Certificate2]::new(
            [System.IO.File]::ReadAllBytes($path))
    }
)
# Do not use PFX files or private keys
```

#### Option A - Patch certificates before the appliance upgrade

Use `Update-ApplianceExternalIdentityConfiguration`, which patches the supplied settings and preserves omitted settings. **Don't submit a partial configuration through `Set-ApplianceExternalIdentityConfiguration`**, which replaces the configuration. This approach allows the configuration to converge before proceeding with the appliance upgrade.

Here's an example using the OperationsModule.
```powershell
$applianceConfigBasePath = 'C:\AzureLocalDisconnectedOperations'
Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force    
$password = ConvertTo-SecureString 'RETRACTED' -AsPlainText -Force  
$managementIp = "169.254.53.25"
$context = Set-DisconnectedOperationsClientContext -ManagementEndpointClientCertificatePath "${env:localappdata}\AzureLocalOpModuleDev\certs\ManagementEndpoint\ManagementEndpointClientAuth.pfx" -ManagementEndpointClientCertificatePassword $password -ManagementEndpointIpAddress $managementIp 


$config = New-AppliancePartialExternalIdentityConfiguration `
    -OidcCertChainInfo $oidcCertificates

Update-ApplianceExternalIdentityConfiguration `
    -DisconnectedOperationsClientContext $context `
    -Config $config
```

#### Option B - Patch certificates through Graph after the upgrade
After migration, you must use Graph to make IdP certificate changes. The system rejects IdP settings submitted through SysConfig.

Use the standalone [Update-AzLocalIdentityProvider.ps1](#update-azlocalidentityprovider-script) from the appendix. 

If normal administrative sign-in still works, connect to the appropriate ALDO tenant and proceed to the Graph update. If regular sign-in is broken, use the recovery path to sign in by using an automation account and run operations.

##### Connect by using your automation account or regular credentials

```powershell
Connect-AzAccount `
    -Environment $environmentName `
    -ServicePrincipal `
    -Tenant '98b8267d-e97f-426e-8b3f-7956511fd63f' `
    -ApplicationId '2cb981cc-147e-47cd-a32c-4bb0dfa60573' `
    -CertificateThumbprint $automationCert.Thumbprint `
    -SkipContextPopulation `
    -Scope Process```
```

**See [appendix](#create-automation-account-post-deployment)** for how to create an automation account post deployment if you don't have an automation account.

##### Patch the trust bundle

```powershell
. .\Update-AzLocalIdentityProvider.ps1

$trustBundle = @(
    $oidcCertificates | ForEach-Object {
        [Convert]::ToBase64String($_.RawData)
    }
)

Update-AzLocalIdentityProvider -TlsTrustBundle $trustBundle -WhatIf
Update-AzLocalIdentityProvider -TlsTrustBundle $trustBundle -Confirm -PassThru
```

::: moniker-end

::: moniker range=">=azloc-2602"
To secure your identity integration, pass these two parameters:

- LdapsCertChainInfo
- OidcCertChainInfo

These checks confirm that the certificates and chain for these endpoints aren't changed or tampered with.

Use a helper method in the OperationsModule to populate these parameters.

Here's an example of how to populate the required parameters:

```powershell
Import-Module "$applianceConfigBasePath\OperationsModule\Azure.Local.DisconnectedOperations.psd1" -Force
$oidcCertChain = Get-CertificateChainFromEndpoint -requestUri 'https://adfs.azurestack.local/adfs'
$ldapsCertChain = Get-CertificateChainFromEndpoint -requestUri 'https://dc01.azurestack.local'
```

Here's an example of the output from `Get-CertificateChainFromEndpoint`

```powershell
# Returns: System.Security.Cryptography.X509Certificates.X509Certificate2[]
>> Get-CertificateChainFromEndpoint
>>
Thumbprint                                Subject
----------                                -------
TESTING580E20618EA15357FC1028622518DDC4D  CN=www.website.com, O=Contoso Corporation, L=Redmond, S=WA, C=US
TESTINGDAA2345B48E507320B695D386080E5B25  CN=www.website.com, O=Contoso Corporation, L=Redmond, S=WA, C=US
TESTING9BFD666761B268073FE06D1CC8D4F82A4  CN=www.website.com, O=Contoso Corporation, L=Redmond, S=WA, C=US
```

### Appendix
#### Validate CRL by using PowerShell script
- Copy the below script into a file and name it ValidateCRL.ps1 
- Invoke the script by using `.\ValidateCRL.ps1 -domainFQDN 'cloud.contoso.com'`
```powershell
# Powershell script for validation of certificates

param (
[Parameter(Mandatory=$false)]
    [ValidateNotNullOrEmpty()]
    [string] $domainFQDN = "cloud.contoso.com"
)


$portalURI = "https://portal.$domainFQDN"
# For deployments prior to 2611 use armmanagement.$domainFQDN/metadata/endpoints?api-version=2022-09-01
$armURI = "https://management.$domainFQDN/metadata/endpoints?api-version=2022-09-01"
 

Add-Type -AssemblyName System.Net.Http
 

foreach ($uri in @($portalURI, $armURI)) {
    Write-Host "`n============================================" -ForegroundColor Cyan
    Write-Host "Testing: $uri" -ForegroundColor Cyan
    Write-Host "============================================" -ForegroundColor Cyan
 

    # --- Test 1: CRL check ENABLED (matches your failing code) ---
    Write-Host "`n[CRL CHECK = TRUE]" -ForegroundColor Yellow
    try {
        $handler = [System.Net.Http.HttpClientHandler]::new()
        $handler.CheckCertificateRevocationList = $true
        $client = [System.Net.Http.HttpClient]::new($handler)
        $task = $client.GetAsync($uri)
        $response = $task.GetAwaiter().GetResult()
        Write-Host "  Status: $([int]$response.StatusCode) ($($response.StatusCode))" -ForegroundColor Green
    }
    catch {
        Write-Host "  FAILED:" -ForegroundColor Red
        $ex = $_.Exception
        $depth = 0
        while ($ex) {
            $indent = "  " + ("  " * $depth)
            Write-Host "${indent}[$($ex.GetType().FullName)]" -ForegroundColor Red
            Write-Host "${indent}Message: $($ex.Message)" -ForegroundColor Red
            Write-Host "${indent}HResult: 0x$($ex.HResult.ToString('X8'))" -ForegroundColor DarkYellow
            $ex = $ex.InnerException
            $depth++
        }
    }
    finally {
        if ($client) { $client.Dispose() }
        if ($handler) { $handler.Dispose() }
    }
 

    # --- Test 2: CRL check DISABLED (matches your passing PowerShell test) ---
    Write-Host "`n[CRL CHECK = FALSE]" -ForegroundColor Yellow
    try {
        $handler2 = [System.Net.Http.HttpClientHandler]::new()
        $handler2.CheckCertificateRevocationList = $false
        $client2 = [System.Net.Http.HttpClient]::new($handler2)
        $task2 = $client2.GetAsync($uri)
        $response2 = $task2.GetAwaiter().GetResult()
        Write-Host "  Status: $([int]$response2.StatusCode) ($($response2.StatusCode))" -ForegroundColor Green
    }
    catch {
        Write-Host "  FAILED:" -ForegroundColor Red
        $ex2 = $_.Exception
        $depth2 = 0
        while ($ex2) {
            $indent2 = "  " + ("  " * $depth2)
            Write-Host "${indent2}[$($ex2.GetType().FullName)]" -ForegroundColor Red
            Write-Host "${indent2}Message: $($ex2.Message)" -ForegroundColor Red
            $ex2 = $ex2.InnerException
            $depth2++
        }
    }
    finally {
        if ($client2) { $client2.Dispose() }
        if ($handler2) { $handler2.Dispose() }
    }
}
 


```
#### Create certificates script based

If you prefer to control certificate generation, here's an example you can modify to create CSRs and issue certificates.

```powershell
$fqdn = "aldo.cloud.private" 
$caName = "<CA Computer Name>\<CA Name>" # Replace with your CA server and CA name (Run certutil -config - -ping to find the names)

$extCertFilePath = "C:\AzureLocalDisconnectedOperations\Certs\IngressEndpointsCerts"
# Making sure to create this directory if it does not exist
[void](New-Item -ItemType Directory -path $extCertFilePath -force)

$certPassword = Read-Host -AsSecureString -Message 'CertPass' -Force  
# Alternative
# $certPassword = "REPLACEME"|ConvertTo-SecureString -AsPlainText -Force
# Make sure the certificate list matches the table. Refer to the "Ingress endpoint certificate requirements" section for details.
$AzLCerts = @(    
  "*.edgeacr.$fqdn"      
  "*.vault.$fqdn"
  "*.queue.$fqdn"    
  "*.table.$fqdn"
  "*.blob.$fqdn" 
  "*.servicebus.$fqdn"   
  "data.policy.$fqdn"
  "arckubernetesconfig.$fqdn"
  "agentserviceapi.$fqdn"
  "his.$fqdn"
  "guestnotificationservice.$fqdn"
  "dp.appliances.$fqdn"
  "armmanagement.$fqdn,management.$fqdn"
  "adminmanagement.$fqdn"
  "frontend.appliances.$fqdn"
  "graph.$fqdn"
  "dp.aszrp.$fqdn"
  "portal.$fqdn"
  "hosting.$fqdn"    
  "catalogapi.$fqdn"    
  "login.$fqdn"    
  # Multi-San could be added with comma seperated list x.$fqdn,y.$fqdn    
)

$AzLCerts | ForEach-Object {
    # Check if this is a multi SAN certificate
    if ($_.Contains(',')) {
        $certSubject = "CN=$($_.Split(',')[0])"
        $dns = $_.Replace(',', '&DNS=').Replace(' ', '')
        $filePrefix = $_.Split(',')[0].Replace('*.', '')
    }
    else {
        $certSubject = "CN=$_"
        $dns = $certSubject.Split('=')[1]
        $filePrefix = $dns.Replace('*.', '')
    }
    $certFilePath = "$extCertFilePath\INF"
    New-Item -ItemType Directory -Path $certFilePath -Force | Out-Null
    Remove-Item "$certFilePath\$filePrefix.*" -Force -ErrorAction SilentlyContinue
    $csrPath = Join-Path -Path $certFilePath -ChildPath "$filePrefix.csr"
    $infPath = Join-Path -Path $certFilePath -ChildPath "$filePrefix.inf"

    # Create the INF file for the CSR
    @"
[NewRequest]
Subject = "$certSubject"
KeySpec = 1
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
SMIME = FALSE
PrivateKeyArchive = FALSE
UserProtected = FALSE
UseExistingKeySet = FALSE
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"
ProviderType = 12
RequestType = PKCS10
KeyUsage = 0xa0
HashAlgorithm = sha256

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "DNS=$dns"
"@ | Out-File -FilePath $infPath

    # Generate the CSR
    certreq -new $infPath $csrPath
    # Define parameters to submit the CSR
    $certPath = Join-Path $certFilePath -ChildPath "$filePrefix.cer"

    # Submit the CSR to the CA
    certreq -submit -attrib "CertificateTemplate:WebServer" -config $caName $csrPath $certPath
    Write-Verbose "Certificate request submitted. Certificate saved to $certPath" -Verbose

    # Accept the certificate and install it.
    $certReqOutput = certreq.exe -accept $certPath

    # Parse the thumbprint and export the certificate
    $match = $certReqOutput -match 'Thumbprint:\s*([a-fA-F0-9]+)'
    if ($null -ne $match) {
        $thumbprint = (($match[0]).Split(':')[1]).Trim()
        Write-Verbose "Thumbprint: $thumbprint" -Verbose
    }
    else {
        Write-Verbose "Thumbprint not found" -Verbose
        #return;
    }

    # Export the certificate to a PFX file
    $cert = Get-Item -Path "Cert:\LocalMachine\My\$thumbprint"
    $cert | Export-PfxCertificate -FilePath "$extCertFilePath\$filePrefix.pfx" -Password $certPassword -Force
    Write-Verbose "Certificate for $certSubject and private key exported to $extCertFilePath" -Verbose
}
```

```powershell
# Management certs alternative method
$caName = "mycaserver.contoso.com\Contoso-RootCA" # Replace with your CA server and CA name (Run certutil -config - -ping to find the names)

# For more info on how to find your CA: https://learn.microsoft.com/en-us/troubleshoot/windows-server/certificates-and-public-key-infrastructure-pki/find-name-enterprise-root-ca-server 
$certPassword = Read-Host -AsSecureString -Message 'ManagementCertPass' -Force 
# Alternative
# $certPassword = "REPLACEME"|ConvertTo-SecureString -AsPlainText -Force

$managementendpointPath = "C:\AzureLocalDisconnectedOperations\Certs\ManagementEndpointsCerts"
[void](New-Item -ItemType Directory -path $managementendpointPath -force)
$managementEndpointIPAddress = '192.168.100.25'
$fileNames = @('ManagementEndpointSsl', 'ManagementEndpointClientAuth')
$subjects = @($managementEndpointIPAddress,'ManagementEndpointClientAuth')  

$subjects|Foreach-Object {
    $subject=$_    
    $filename = $fileNames[$subjects.IndexOf($_)] 
    $infFilename = "$($managementendpointPath)\$($filename).inf"
    $csrPath = "$($managementendpointPath)\$($filename).csr"
    $certPath = "$($managementendpointPath)\$($filename).cer"
    $pfxPath = "$($managementendpointPath)\$($filename).pfx"
@"
[NewRequest]
Subject = "CN=$subject"
KeySpec = 1
KeyLength = 2048
Exportable = TRUE
MachineKeySet = TRUE
SMIME = FALSE
PrivateKeyArchive = FALSE
UserProtected = FALSE
UseExistingKeySet = FALSE
ProviderName = "Microsoft RSA SChannel Cryptographic Provider"
ProviderType = 12
RequestType = PKCS10
KeyUsage = 0xa0
HashAlgorithm = sha256

[Extensions]
2.5.29.17 = "{text}"
_continue_ = "DNS=$subject"
"@ | Out-File -FilePath $infFilename

    # Generate the CSR
    certreq -new $infFilename $csrPath
    
    # Submit the CSR to the CA
    certreq -submit -attrib "CertificateTemplate:WebServer" -config $caName $csrPath $certPath
    Write-Verbose "Certificate request submitted. Certificate saved to $certPath" -Verbose

    # Accept the certificate and install it.
    $certReqOutput = certreq.exe -accept $certPath

    # Parse the thumbprint and export the certificate
    $match = $certReqOutput -match 'Thumbprint:\s*([a-fA-F0-9]+)'
    if ($null -ne $match) {
        $thumbprint = (($match[0]).Split(':')[1]).Trim()
        Write-Verbose "Thumbprint: $thumbprint" -Verbose
    }
    else {
        Write-Verbose "Thumbprint not found" -Verbose
        #return;
    }

    # Export the certificate to a PFX file
    $cert = Get-Item -Path "Cert:\LocalMachine\My\$thumbprint"
    $cert | Export-PfxCertificate -FilePath $pfxPath -Password $certPassword -Force
    Write-Verbose "Certificate for $subject and private key exported to $certPath" -Verbose
}
```


### Update-AzLocalIdentityProvider script
```powershell
#requires -Version 5.1
#requires -Modules @{ ModuleName = 'Az.Accounts'; ModuleVersion = '5.5.1' }

function Update-AzLocalIdentityProvider {
    <#
    .SYNOPSIS
    Updates an existing ALDO external OIDC identity provider through Graph.
    .DESCRIPTION
    Standalone sample derived from Az.LocalIdentity. Uses the current Az context,
    or DefaultProfile, and sends only explicitly supplied properties. Requires
    Global Administrator or External Identity Provider Administrator in that tenant.
    Omit Id when the tenant has exactly one provider. Discovery follows pagination;
    zero or multiple providers cause an error without updating anything.
    Arrays and claim mappings replace their existing values. MetadataUrl is immutable.
    .PARAMETER Id
    Optional provider object ID. Required when more than one provider exists.
    .PARAMETER InputObject
    Provider returned by this sample or Az.LocalIdentity, accepted from the pipeline.
    Only its ID is used; update fields remain explicit parameters.
    .PARAMETER DisplayName
    Replacement friendly name.
    .PARAMETER ClientId
    Replacement external client/application ID, including correction of deployment input.
    .PARAMETER Domains
    Complete replacement array of routing domains.
    .PARAMETER InboundClaimMapping
    Replacement hashtable. Include userPrincipalNameClaim and every optional mapping
    to retain: onPremisesImmutableIdClaim, displayName, givenName, surname, email.
    .PARAMETER ClientAuthenticationMethod
    client_secret or private_key_jwt. Switching to private_key_jwt removes the stored secret.
    .PARAMETER ClientSecret
    Replacement SecureString. Omit both authentication parameters to preserve credentials.
    .PARAMETER ResponseType
    Replacement OIDC response_type.
    .PARAMETER ResponseMode
    Replacement OIDC response_mode.
    .PARAMETER Scope
    Replacement external OIDC scopes.
    .PARAMETER TlsTrustBundle
    Complete replacement array of base64-encoded public DER CA certificates.
    Omit to preserve trust; an empty array clears custom trust. Not file paths or PFX.
    .PARAMETER EnableJitProvisioning
    Explicit Boolean; false disables just-in-time provisioning.
    .PARAMETER PassThru
    Read and return the updated Graph object. A failed read reports that PATCH succeeded;
    the update is never retried or rolled back. Write-only secrets are not returned.
    .PARAMETER DefaultProfile
    Optional Az context/profile; defaults to the active context. No subscription is required.
    .OUTPUTS
    Nothing by default; a provider object with PassThru. WhatIf never writes, but may
    read the provider collection to resolve an omitted Id.
    .EXAMPLE
    Update-AzLocalIdentityProvider -ClientId $correctClientId
    .EXAMPLE
    Update-AzLocalIdentityProvider -TlsTrustBundle $certificates -WhatIf
    .EXAMPLE
    Update-AzLocalIdentityProvider -EnableJitProvisioning $false -PassThru
    #>
    [CmdletBinding(SupportsShouldProcess, DefaultParameterSetName = 'Id')]
    param(
        [Parameter(ParameterSetName = 'Id')]
        [guid] $Id,
        [Parameter(Mandatory, ValueFromPipeline, ParameterSetName = 'InputObject')]
        [PSTypeName('Az.LocalIdentity.ExternalOidcIdentityProvider')]
        [ValidateNotNull()]
        [psobject] $InputObject,
        [string] $DisplayName,
        [string] $ClientId,
        [string[]] $Domains,
        [ValidateNotNull()]
        [hashtable] $InboundClaimMapping,
        [ValidateSet('private_key_jwt', 'client_secret')]
        [string] $ClientAuthenticationMethod,
        [ValidateNotNull()]
        [securestring] $ClientSecret,
        [AllowEmptyString()]
        [string] $ResponseType,
        [AllowEmptyString()]
        [string] $ResponseMode,
        [AllowEmptyString()]
        [string] $Scope,
        [AllowEmptyCollection()]
        [string[]] $TlsTrustBundle,
        [bool] $EnableJitProvisioning,
        [switch] $PassThru,
        [Microsoft.Azure.Commands.Common.Authentication.Abstractions.Core.IAzureContextContainer] $DefaultProfile
    )
    process {
        $body = @{}
        foreach ($name in @('DisplayName', 'ClientId', 'Domains', 'ResponseType',
                'ResponseMode', 'Scope', 'TlsTrustBundle', 'EnableJitProvisioning')) {
            if ($PSBoundParameters.ContainsKey($name)) {
                $body[$name.Substring(0, 1).ToLowerInvariant() + $name.Substring(1)] = $PSBoundParameters[$name]
            }
        }
        if ($PSBoundParameters.ContainsKey('InboundClaimMapping')) {
            $body.inboundClaimMapping = @{}
            $claimNames = @('userPrincipalNameClaim', 'onPremisesImmutableIdClaim',
                'displayName', 'givenName', 'surname', 'email')
            foreach ($key in $InboundClaimMapping.Keys) {
                $canonicalName = $claimNames | Where-Object { $_ -ieq $key }
                if (-not $canonicalName) {
                    throw "Unknown inbound claim mapping '$key'."
                }
                $value = $InboundClaimMapping[$key]
                if ($null -ne $value) {
                    if ($value -isnot [string]) {
                        throw "Inbound claim mapping '$key' must be a string."
                    }
                    $body.inboundClaimMapping[$canonicalName] = $value
                }
            }
            if ([string]::IsNullOrWhiteSpace($body.inboundClaimMapping.userPrincipalNameClaim)) {
                throw 'InboundClaimMapping must include a nonempty userPrincipalNameClaim.'
            }
        }
        if ($PSBoundParameters.ContainsKey('ClientAuthenticationMethod') -or
            $PSBoundParameters.ContainsKey('ClientSecret')) {
            $body.clientAuthentication = @{}
            if ($PSBoundParameters.ContainsKey('ClientAuthenticationMethod')) {
                $body.clientAuthentication.method = $ClientAuthenticationMethod
            }
        }
        if ($body.Count -eq 0) {
            throw 'Supply at least one identity provider property to update.'
        }

        $contextParameters = @{ ErrorAction = 'Stop' }
        if ($null -ne $DefaultProfile) {
            $contextParameters.DefaultProfile = $DefaultProfile
        }
        $context = Get-AzContext @contextParameters
        if ($null -eq $context -or $null -eq $context.Account -or
            [string]::IsNullOrWhiteSpace($context.Tenant.Id)) {
            throw 'Connect to the intended ALDO directory tenant with Connect-AzAccount first.'
        }
        $graph = $null
        $audience = $null
        if (-not [uri]::TryCreate($context.Environment.GraphUrl, [UriKind]::Absolute, [ref] $graph) -or
            $graph.Scheme -ne 'https' -or $graph.UserInfo -or $graph.Query -or $graph.Fragment -or
            -not [uri]::TryCreate($context.Environment.GraphEndpointResourceId, [UriKind]::Absolute, [ref] $audience) -or
            $audience.UserInfo -or $audience.Fragment) {
            throw 'The selected Az environment must have an HTTPS Graph base URL and the exact Graph audience.'
        }
        $collectionUri = [uri] ($graph.AbsoluteUri.TrimEnd('/') + '/v1.0/identityProviders')
        $secret = $null

        function Protect-GraphText([string] $Text) {
            if ($secret) {
                $Text = $Text.Replace($secret, '[REDACTED]')
                $escaped = ConvertTo-Json -InputObject $secret -Compress
                $Text = $Text.Replace($escaped.Substring(1, $escaped.Length - 2), '[REDACTED]')
                $Text = $Text.Replace([uri]::EscapeDataString($secret), '[REDACTED]')
            }
            $Text = [regex]::Replace($Text,
                '(?i)("(?:clientSecret|client_secret|secretText|password|access_token|refresh_token|id_token|authorization)"\s*:\s*)"(?:\\.|[^"\\])*"',
                '$1"[REDACTED]"')
            return [regex]::Replace($Text, '(?i)\bBearer\s+[A-Za-z0-9._~+/-]+=*', 'Bearer [REDACTED]')
        }

        function Invoke-ProviderRequest([uri] $Uri, [string] $Method, [string] $Payload) {
            $request = @{
                Uri = $Uri
                ResourceId = $context.Environment.GraphEndpointResourceId
                DefaultProfile = $context
                Method = $Method
                ErrorAction = 'Stop'
                Debug = $false
                Verbose = $false
                WhatIf = $false
                Confirm = $false
            }
            if ($Method -eq 'PATCH') {
                $request.Payload = $Payload
            }
            try {
                $response = Invoke-AzRestMethod @request
            }
            catch {
                $detail = if ($_.ErrorDetails.Message) { $_.ErrorDetails.Message } else { $_.Exception.Message }
                throw [InvalidOperationException]::new("Graph $Method failed: $(Protect-GraphText $detail)")
            }
            finally {
                $request.Remove('Payload')
            }
            $expectedStatus = if ($Method -eq 'PATCH') { 204 } else { 200 }
            if ($null -eq $response -or [int] $response.StatusCode -ne $expectedStatus) {
                $exception = [InvalidOperationException]::new(
                    "Graph $Method returned HTTP $($response.StatusCode): $(Protect-GraphText ([string] $response.Content))")
                $exception.Data['StatusCode'] = [int] $response.StatusCode
                throw $exception
            }
            if ($Method -eq 'GET') {
                try {
                    return ConvertFrom-Json -InputObject $response.Content -ErrorAction Stop
                }
                catch {
                    throw 'Graph returned invalid JSON.'
                }
            }
        }

        $targetId = [guid]::Empty
        if ($PSCmdlet.ParameterSetName -eq 'InputObject') {
            if (-not [guid]::TryParse([string] $InputObject.id, [ref] $targetId) -or $targetId -eq [guid]::Empty) {
                throw 'InputObject must have a valid, nonempty identity provider ID.'
            }
        }
        elseif ($PSBoundParameters.ContainsKey('Id')) {
            if ($Id -eq [guid]::Empty) {
                throw 'Id must be a nonempty identity provider ID.'
            }
            $targetId = $Id
        }
        else {
            $uri = [uri] ($collectionUri.AbsoluteUri + '?$select=id,displayName&$top=2')
            $visited = [Collections.Generic.HashSet[string]]::new([StringComparer]::Ordinal)
            $providers = [Collections.Generic.List[guid]]::new()
            do {
                if (-not $visited.Add($uri.AbsoluteUri)) {
                    throw 'Graph returned a repeated paging link; no provider was updated.'
                }
                $page = Invoke-ProviderRequest -Uri $uri -Method GET
                if ($null -eq $page -or $page.value -isnot [array]) {
                    throw 'Graph did not return a provider collection with a value array.'
                }
                foreach ($provider in $page.value) {
                    $providerId = [guid]::Empty
                    if (-not [guid]::TryParse([string] $provider.id, [ref] $providerId) -or $providerId -eq [guid]::Empty) {
                        throw 'Graph returned a provider without a valid ID; no provider was updated.'
                    }
                    $providers.Add($providerId)
                    if ($providers.Count -gt 1) {
                        throw "Multiple identity providers exist in this tenant. Specify -Id explicitly. Returned IDs include: $($providers -join ', ')."
                    }
                }
                $next = $page.'@odata.nextLink'
                if ($null -eq $next) {
                    break
                }
                if ($next -isnot [string] -or [string]::IsNullOrWhiteSpace($next)) {
                    throw 'Graph returned an invalid paging link; no provider was updated.'
                }
                $uri = [uri]::new($uri, $next)
                if ($uri.Scheme -ne $collectionUri.Scheme -or $uri.Authority -ne $collectionUri.Authority -or
                    $uri.AbsolutePath -cne $collectionUri.AbsolutePath -or $uri.UserInfo -or $uri.Fragment) {
                    throw 'Graph paging left the selected identityProviders collection; no provider was updated.'
                }
            } while ($true)
            if ($providers.Count -eq 0) {
                throw 'No identity provider exists in the selected tenant. This cmdlet updates an existing provider; it does not create one.'
            }
            $targetId = $providers[0]
        }

        $target = "$targetId in tenant $($context.Tenant.Id), environment $($context.Environment.Name)"
        if ($PSCmdlet.ShouldProcess($target, 'Update identity provider')) {
            $resourceUri = [uri] ($collectionUri.AbsoluteUri + '/' + $targetId.ToString('D'))
            $payload = $null
            try {
                if ($PSBoundParameters.ContainsKey('ClientSecret')) {
                    $pointer = [Runtime.InteropServices.Marshal]::SecureStringToBSTR($ClientSecret)
                    try {
                        $secret = [Runtime.InteropServices.Marshal]::PtrToStringBSTR($pointer)
                        $body.clientAuthentication.clientSecret = $secret
                    }
                    finally {
                        [Runtime.InteropServices.Marshal]::ZeroFreeBSTR($pointer)
                    }
                }
                $payload = ConvertTo-Json -InputObject $body -Depth 10 -Compress -WarningAction Stop -ErrorAction Stop
                Invoke-ProviderRequest -Uri $resourceUri -Method PATCH -Payload $payload
                if ($PassThru) {
                    try {
                        $updated = Invoke-ProviderRequest -Uri $resourceUri -Method GET
                        if ($null -eq $updated -or $updated.id -ne $targetId.ToString('D')) {
                            throw 'Graph did not return the updated provider.'
                        }
                        $updated.PSObject.Properties.Remove('clientSecret')
                        if ($null -ne $updated.clientAuthentication) {
                            $updated.clientAuthentication.PSObject.Properties.Remove('clientSecret')
                        }
                        $updated.PSObject.TypeNames.Insert(0, 'Az.LocalIdentity.ExternalOidcIdentityProvider')
                        $updated
                    }
                    catch {
                        $exception = [InvalidOperationException]::new(
                            "Update succeeded for '$targetId', but reading it back failed. It was not rolled back or retried. $(Protect-GraphText $_.Exception.Message)")
                        $exception.Data['ResourceId'] = $targetId.ToString('D')
                        $exception.Data['UpdateSucceeded'] = $true
                        throw $exception
                    }
                }
            }
            finally {
                $payload = $null
                $secret = $null
                if ($body.ContainsKey('clientAuthentication')) {
                    $body.clientAuthentication.Remove('clientSecret')
                }
            }
        }
    }
}
```

### Create automation account post deployment
```powershell
# Create an automation account for recovery (post deployment)
$managementContext = Get-ApplianceClientContext
$automationCert = Get-Item `
    'Cert:\CurrentUser\My\<automation-certificate-thumbprint>'

if (-not $automationCert.HasPrivateKey) {
    throw 'The matching private key is required for Azure PowerShell authentication.'
}

$config = New-AppliancePartialExternalIdentityConfiguration `
    -AutomationCertificate $automationCert

Update-ApplianceExternalIdentityConfiguration `
    -DisconnectedOperationsClientContext $managementContext `
    -Config $config

```
## Related content

- [Plan hardware for Azure local with disconnected operations](disconnected-operations-overview.md#eligibility-criteria).
- [Plan and understand identity](disconnected-operations-identity.md).
- [Plan and understand networking](disconnected-operations-network.md).
- [Set up disconnected operations](disconnected-operations-acquire.md).

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
