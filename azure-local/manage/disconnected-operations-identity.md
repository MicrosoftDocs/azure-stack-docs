---
title: Plan your Identity for Disconnected Operations on Azure Local
description: Plan and integrate your identity on disconnected operations for Azure Local.
ms.topic: concept-article
author: scompton1045
ms.author: scompton
ms.date: 02/23/2026
ms.service: azure-local
ms.subservice: hyperconverged
ai-usage: ai-assisted
---

# Plan your identity for disconnected operations on Azure Local

::: moniker range=">=azloc-2602"

This article explains how to plan and integrate your identity for disconnected operations on Azure Local. Learn how to set up your identity solution, and understand the actions and roles available to operators.

## Understand and plan identity

For disconnected operations, you need to integrate with an existing identity and access management solution. Before you deploy disconnected operations, make sure that you understand the steps required to integrate and apply the identity solution.

Disconnected operations support these solutions:

- Active Directory: Groups and memberships  
- Active Directory Federation Services (AD FS): Authentication  

> [!NOTE]
> Only Universal groups are supported for Active Directory. Set your group scope to Universal when you set up group memberships.

## Understand how identity integration works

During deployment, set up disconnected operations to integrate with your identity provider (IDP) and identity and access management. Specify a **Root operator**. This user owns a special operator subscription and adds other operators after deployment. The **Operator subscription** defines the scope for operator actions, and individual actions depend on the **Operator role**.

At a high level, the OpenID Connect (OIDC) endpoint authenticates users to disconnected operations, and the Lightweight Directory Access Protocol (LDAP) endpoint integrates groups and memberships from your organization. After integration, standard Azure role-based access control is assigned to the desired scopes.

:::image type="content" source="./media/disconnected-operations/identity/identity-layout.png" alt-text="Screenshot of how the Appliance and users or workloads communicate with the service." lightbox=" ./media/disconnected-operations/identity/identity-layout.png":::

> [!NOTE]
> Role assignments and policies aren't inherited from the operator subscription to individual subscriptions. Each subscription has its own scope. Only specific roles assigned to individual subscriptions can perform actions within that specific subscription.

### Understand the operator role and actions  

You can assign more operators to the operator subscription so they can perform day-to-day actions. The built-in **Owner** role on the operator subscription grants operators the ability to perform these actions on the scope: `/Subscriptions/\<GUID>/Microsoft.AzureLocalOperator/*`.  

To help you understand the operator role and the actions they can perform, the following tables provide a detailed breakdown of the available actions across different categories. These categories include identity and access management, subscription management, and observability and diagnostics. 

Use these tables to identify the specific tasks operators can execute within the operator subscription scope.

#### Identity and access management

| Action                                | Operator |  
|---------------------------------------|----------|  
| Assign more operators                 | Yes      |  
| Create SPN                            | Yes      |  
| Delete SPN                            | Yes      |  
| List Service Principal Names (SPNs)   | Yes      |  
| Update SPN                            | Yes      |
| View group memberships (synced)       | Yes      |  
| View Identity configuration           | Yes      |  
| View identity synchronization status  | Yes      |  

#### Subscription management

| Action                                | Operator |
|---------------------------------------|----------|
| Create Alias                          | Yes      |  
| Create subscriptions                  | Yes      |  
| Delete Alias                          | Yes      |  
| Delete subscription                   | Yes      |  
| List alias                            | Yes      |  
| List all subscriptions                | Yes      |  
| Reassign subscription ownership       | Yes      |  
| Rename subscription                   | Yes      |  
| Resume subscription                   | Yes      |  

#### Observability and diagnostics

| Action                                                     | Operator |
|------------------------------------------------------------|----------|  
| Collect logs                                               | Yes      |  
| Configure diagnostics and system-generated log settings    | Yes      |
| Configure syslog forwarding                                | Yes      |  
| Download logs                                              | Yes      |  

There are a couple of exceptions to the actions available to operators:

- Operators can't delete an operator subscription.

- Owners assigned to a service principal name (SPN) can also delete that SPN.

> [!NOTE]
> Only the actions provided are available in the Azure portal.
>
> Other built-in roles such as *Security operator*, *Subscription manager*, and *Support operator* might be considered and evaluated, if needed. To achieve more detailed operator roles, you can create custom role definitions based on the operator role and assign access to the operator subscription.

### Understand synchronization  

After you finish the initial setup, the system synchronizes groups with group memberships, making them accessible for disconnected operations. To see which groups and memberships are synchronized, use an operator application programming interface (API), such as `Get-ApplianceExternalIdentityObservability` listed in the [Appendix](#appendix). Synchronization runs periodically, every six hours.

## Identity checklist  

Use this checklist to plan your identity integration with disconnected operations.

- Identify IP addresses or a fully qualified domain name (FQDN) for the:  
  - LDAP endpoint (Active Directory)  
  - Login endpoint (AD FS/OIDC)  

- If you use an FQDN for the LDAP endpoint:  
  - Make sure the disconnected operations appliance is set and uses a domain name system (DNS) that resolves the provided endpoint.

- Create an account with read-only access on the LDAP v3 server (Active Directory).  
- Identify the root group for membership synchronization.  
- Identify UPN. This user should be assigned the role of **Initial operator**.

Collect and make available the following parameters before deployment:

| Parameter Name | Description | Example |  
| ----------------------- | ------------------------ | ------------------------- |  
| Authority | An accessible authority URI that gives information about OIDC endpoints, metadata, and more. | `https://adfs.contoso-AzureLocal.com/adfs` |
| ClientID | AppID created when setting up the adfsclient app. | `00001111-aaaa-2222-bbbb-3333cccc4444` |  
| LdapCredential (Username and Password) | Credentials (read-only) for LDAP integration. | Username: `ldap` <br></br> Password: ****** |  
| LdapsCertChainInfo | Certificate chain information for your LDAP endpoint. You can omit the certificate chain information for demo purposes. | [How to get the certificate chain](disconnected-operations-pki.md) |
| OidcCertChainInfo | Certificate chain information for your OIDC endpoint. You can omit the certificate chain information for demo purposes. | [How to get the certificate chain](disconnected-operations-pki.md) |
| LdapServer | LDAP endpoint that can be reached from disconnected operations. This endpoint synchronizes groups and group memberships. | `Ldap.local.contoso.com` |  
| LdapPort | LDAP port that is used to connect to the global catalog. Default 3268 is a nonsecure channel and 3269 is a ssl/secure channel for global catalog | 3269 |
| RootOperatorUserPrincipalName | UPN for the initial operator persona granted access to the Operator subscription | `Cloud-admin@local.contoso.com` |
| SyncGroupIdentifier | GUID to Active Directory group to start syncing from. <br></br> `$group = Get-ADGroup -Identity “mygroup” \| Select-Object Name, ObjectGUID` | `81d71e5c5-abc4-11af-8132-afdf6bbe2ec1` |
| AutomationCertificate | (Optional) Certificate to use for automation account <br></br> Create client cert using your own PKI or use self-signed certificate and safeguard this certificate | $cert=New-SelfSignedCertificate -Subject 'Automation Account' |

Example configuration parameter:

```console  
$ldapPass = 'retracted'|Convertto-securestring -asplaintext -force
$idpConfig = @{ 
     authority = 'https://adfs.contoso-AzureLocal.com/adfs'    
           clientId  = '9e7655c5-1bc4-45af-8345-cdf6bbf4ec1'    
           rootOperatorUserPrincipalName = 'operator@local.contoso.com'    
           ldapServer                    = 'ldap.local.contoso.com'    
           LdapCredential = New-Object PSCredential -ArgumentList @("ldap", $ldapPass)
      syncGroupIdentifier           = '81d71e5c5-abc4-11af-8132-afdf6bbe2ec1'
}
```
## Fully automated deployments
For fully automated deployments, use the AutomationCertificate as part of the IdentityConfiguration. This allows you to automate the full deployment flow as this account can be used to log in as an operator, to create subscriptions, register resource providers, and run with full automation.

Here is an example on how to login with that certificate post-deployment:
```powershell
$username = '2cb981cc-147e-47cd-a32c-4bb0dfa60573'
$certPath = 'C:\Aldo\operatorcert.pem'
$tenantId = 'aaaabbbb-0000-cccc-1111-dddd2222eeee'
# Example using az login
az login --service-principal --username $username --certificate $certPath --tenant $tenantId

# Example using Powershell
# Make sure the cert is installed in the CurrentUser cert store
$CertThumbprint = (Get-ChildItem Cert:\CurrentUser\My | Where-Object { $_.Subject -like "*Azure Local disconnected operations automation credential*" }).Thumbprint
Connect-AzAccount -ServicePrincipal `
                  -ApplicationId $username`
                  -TenantId $tenantId `
                  -CertificateThumbprint $certThumbprint
```
Please make note of the following:
 - Username is static. This is the application id acting as the operator
 - You need to ensure you have converted/exported the certificate to a .pem file

## Limitations

Consider these limitations when you plan your identity integration with disconnected operations:

- **Users and group removal after synchronization**: If you remove users and groups with memberships after the last sync, disconnected operations don't clean them up. This limitation can cause errors when you query group memberships.
  
- **No force synchronization capability**: The initial sync can take up to six hours. After that, the sync runs every 15 minutes.
  
- **No management groups or aggregate root level**: This feature isn't available for multiple subscriptions.
  
- **Supported validations**: Only Active Directory/AD FS are validated for support.
  - [Install Active Directory Domain Services (Level 100)](/windows-server/identity/ad-ds/deploy/install-active-directory-domain-services--level-100-).
  - [Active Directory Federation Services Overview](/windows-server/identity/ad-fs/ad-fs-overview).

## Mitigate issues with identity integration  

As a host admin, use the disconnected operations PowerShell cmdlet to update settings and fix issues. Here are some scenarios where you might need to reconfigure your identity settings:

- **Synchronization failed or didn't start**:  
  - Check that LDAP credentials are valid.
  - Check that LDAP credentials have **read** access.
  - Check that disconnected operations can reach the LDAP server, resolve the FQDN (if not using an IP address), and that no firewalls block traffic.

- **Wrong set of groups synchronized**:  
  - Check that the `SyncGroupIdentifier` is set to the correct root. The one you're synchronizing from.  

- **Lost access to operator subscription**:
  - To restore access to the operator, change the `rootOperatorUserPrincipalName`.

## Cmdlets for identity integration  

As a host admin, use the disconnected operations module and installation certificates to run cmdlets that help you change settings and troubleshoot identity integration. Run `Get-Command ApplianceExternalIdentity` to list available cmdlets for identity integration.

### Test identity configuration

Use this cmdlet to quickly validate your identity configuration on the client side.

```powershell
$idpConfig = new-applianceIdentityConfiguration @identityParams

Test-ApplianceExternalIdentityConfiguration -config $idpConfig
```

### Test identity configuration (deep validation)

Use this cmdlet to validate your parameters and setup before you apply your configuration.

```powershell
$idpConfig = new-applianceIdentityConfiguration @identityParams

Test-ApplianceExternalIdentityConfigurationDeep -config $idpConfig
```

### Set or reset identity

Use this cmdlet to reset the operator subscription. Only use this cmdlet if you have problems with your identity integration.

```powershell
Set-ApplianceExternalIdentityConfiguration
```

### Identity management

Use this cmdlet to list all cmdlets that help you set up and troubleshoot identity configurations.

```powershell
Get-Command *Appliance*ExternalIdentity*
```

## Appendix

Use PowerShell on Windows Server 2022 or newer for these commands.

### Set up Active Directory or Active Directory Domain Services (ADDS) for demo purposes

```powershell
# Modify to fit your domain/installation
$GSMAAccount = 'Local\gmsa_adfs$'

Install-WindowsFeature -Name AD-Domain-Services -IncludeManagementTools

# Import the ADDSDeployement module
Import-Module ADDSDeployment

# Install the AD FS role
Install-WindowsFeature ADFS-Federation -IncludeManagementTools

# Promote the server to a domain controller
Install-ADDSForest `
    -DomainName "local.contoso.com" `
    -DomainNetbiosName "local" ` #NETBIOS 15 char limit
    -SafeModeAdministratorPassword (ConvertTo-SecureString "" -AsPlainText -Force) `
    -InstallDns

# Test only
Add-KdsRootKey -EffectiveTime ((get-date).addhours(-10))
$cert = New-SelfSignedCertificate -DnsName "adfs.local.contoso.com" 

# Import the AD FS module and configure AD FS
Import-Module ADFS

# Install AD FS
Install-AdfsFarm `
    -CertificateThumbprint "$($cert.Thumbprint)" `
    -FederationServiceName "adfs.local.contoso.com" `
    -FederationServiceDisplayName "Local Contoso ADFS" `
    -GroupServiceAccountIdentifier $GSMAAccount
```

### Create AD FS client app, sample users, and groups

```powershell
# ClientID can be any unique id in your organization - hardcoded GUID here just as example
Add-AdfsClient `
    -Name "Azure Local Disconnected operations Sign In Service" `
    -ClientId "11112222-bbbb-3333-cccc-4444dddd5555" `
    -RedirectUri "https://login.autonomous.cloud.private/signin-oidc"

# Import the Active Directory module
Import-Module ActiveDirectory

# Create new Active Directory users
$users = @('operator', 'ldap', 'user1', 'user2', 'user3')
$users | % {Remove-ADUser $_ -Confirm:$false -ErrorAction SilentlyContinue }

$users | % {New-ADUser `
    -Name "AzureLocal User $_" `
    -GivenName "AzureLocal" `
    -Surname "User $_" `
    -SamAccountName $_ `
    -UserPrincipalName "$_@Local.contoso.com" `
    -Path "CN=Users,DC=local,DC=contoso,DC=com" `
    -AccountPassword (ConvertTo-SecureString "" -AsPlainText -Force) `
    -Enabled $true
 }

# Create a new Active Directory group
New-ADGroup `
    -Name "AzureLocal Users" `
    -GroupScope Universal `
    -Path "CN=Users,DC=local,DC=contoso,DC=com"

# Add the user to the group
Add-ADGroupMember `
    -Identity "AzureLocal Users" `
    -Members $users

# Create AD FS sync group and add the operator to it
# Variables
$groupName = "ADFS_Sync_Group"
$ouPath = "CN=Users,DC=local,DC=contoso,DC=com"
$users = @("operator")

# Create the group
New-ADGroup -Name $groupName `
            -SamAccountName $groupName `
            -GroupScope Universal `
            -GroupCategory Security `
            -Path $ouPath `
            -Description "Sync group for ADFS purposes"

# Add members to the group
foreach ($user in $users) {
    Add-ADGroupMember -Identity $groupName -Members $user
}

# Retrieve the group's ObjectGUID
$group = Get-ADGroup -Identity $groupName | Select-Object Name, ObjectGUID

# Display the syncGroupIdentifier (ObjectGUID), which is required by the IDP script run from the host
$group
```

### Grant LDAP User read access on Users with inherit option

The following example grants read access to the LDAP user on the Users container by using the `ActiveDirectorySecurityInheritance "All"` setting. Assigning an access rule with "All" makes the rule apply to the entire subtree of the target object.

```powershell
$domain = Get-ADDomain
$identity = [System.Security.Principal.NTAccount]"$($domain.Name)\ldap"
$accessRule = New-Object System.DirectoryServices.ActiveDirectoryAccessRule($identity,  [System.DirectoryServices.ActiveDirectoryRights] "GenericRead",    [System.Security.AccessControl.AccessControlType] "Allow",    [System.DirectoryServices.ActiveDirectorySecurityInheritance] "All")
$acl = Get-Acl -Path "AD:\CN=Users,$($domain.DistinguishedName)"
$acl.AddAccessRule($accessRule)
Set-ACL -Path "AD:\CN=Users,$($domain.DistinguishedName)" -AclObject $acl
Write-Verbose "Granted 'GenericRead' permissions to LDAP account."
```

### Grant the GSMA account permission to read user properties

The following example shows how to let the GSMA account read user properties in Active Directory from the sync group.

```powershell
# GroupName and GSMAccount defined earlier

# Get group details
$Group = Get-ADGroup -Identity $GroupName
$GroupDN = $Group.DistinguishedName

# Build the access rule
$Identity = New-Object System.Security.Principal.NTAccount($GSMAAccount)
$ActiveDirectoryRights = [System.DirectoryServices.ActiveDirectoryRights]::ReadProperty
$AccessControlType = [System.Security.AccessControl.AccessControlType]::Allow
$InheritanceType = [System.DirectoryServices.ActiveDirectorySecurityInheritance]::All

# Create the access rule and apply it to the group
# bf9679c0-0de6-11d0-a285-00aa003049e2 (Member attribute): https://learn.microsoft.com/en-us/windows/win32/adschema/a-member?redirectedfrom=MSDN 
$Rule = New-Object System.DirectoryServices.ActiveDirectoryAccessRule $Identity, $ActiveDirectoryRights, $AccessControlType, "bf9679c0-0de6-11d0-a285-00aa003049e2", $InheritanceType
$GroupEntry = [ADSI]"LDAP://$GroupDN"
$Security = $GroupEntry.ObjectSecurity
$Security.AddAccessRule($Rule)
$GroupEntry.CommitChanges()
```

> [!NOTE]
> If the GSMA account for your ADFS farm can't read user properties, the sign in fails even if the credentials entered on the ADFS sign in page are correct.

### Verify and test ADFS functionality

To enable the IDPInitiated Signon test page, follow these steps:

1. Enable the sign-in test page. Run this command:

   ```powershell
    Set-AdfsProperties -EnableIdpInitiatedSignonPage $true
   ```

1. Go to IdpInitiatedSignon (`https://adfs.FDQN/adfs/ls/IdpInitiatedSignon.aspx`) and replace FQDN with your actual domain name.

   Here's an example using your domain name:

   `https://adfs.MYFQDN/adfs/ls/IdpInitiatedSignon.aspx`

1. Sign in by using your operator account to confirm that ADFS functionality.  

::: moniker-end

::: moniker range="<=azloc-2601"

This feature is available only in Azure Local 2602 or later.

::: moniker-end
