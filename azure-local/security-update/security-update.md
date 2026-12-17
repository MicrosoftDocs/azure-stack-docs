---
title:  Security updates for Azure Local
description: Security updates for Azure Local.
author: scompton1045
ms.topic: release-notes
ms.date: 12/16/2026
ms.author: scompton
ms.subservice: hyperconverged
---

# Security updates for Azure Local

This article lists the security updates that are available for Azure Local.

::: moniker range="=azloc-2611"

## December OS security out-of-band (OOB) update (KB5143580) for Azure Local

This section describes the security updates for Azure Local associated with OS build **26100.34034** released on December 10, 2026 ([KB5143580](https://support.microsoft.com/help/5143580)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

### Improvements

This security update contains fixes and quality improvements from [KB5134635](https://support.microsoft.com/servicing/os/windows-server/2026/12/kb5134635-windows-server-2025-security-update) (released December 8, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Internet Information Services (IIS)]** Security: This out-of-band update addresses [CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519), a vulnerability in IIS that could allow an unauthenticated attacker to bypass certain application access restrictions.

Note: This update is separate from the cumulative update for .NET Framework released on December 8, 2026, which addresses [CVE-2026-142748](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-142748). Install the latest applicable Windows and .NET Framework security updates for your configuration to ensure both vulnerabilities are addressed.

To learn more about this vulnerability and recommended actions, see [CVE-2026-105519 customer guidance](https://aka.ms/IIS-customer-guidance).

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [December 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec).

### File information

To get a list of the files provided in this update, download the file information for [cumulative update 5143580](https://go.microsoft.com/fwlink/?LinkId=2392335).

## December OS security update (KB5134635) for Azure Local

This section describes the security updates for Azure Local associated with OS build **26100.34029** released on December 8, 2026 ([KB5134635](https://support.microsoft.com/help/5134635)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update contains fixes and quality improvements from [KB5131080](https://support.microsoft.com/servicing/os/windows-server/2026/11/kb5131080-windows-server-2025-security-update) (released November 10, 2026) and the out-of-band update [KB5136489](https://support.microsoft.com/servicing/os/windows-server/2026/11/kb5136489-windows-server-2025-update) (released November 13, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Device]** This security update improves Windows Performance Monitor by strengthening file-path validation when importing Data Collector Sets. It helps prevent unauthorized file operations while maintaining support for local file collection.

- **[Secure Boot]** This update improves device identification for Secure Boot certificate updates, helping Windows recognize some devices with incomplete manufacturer information when determining update eligibility.

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [December 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec).

### File information

To get a list of the files provided in this update, download the file information for [cumulative update 5134635](https://go.microsoft.com/fwlink/?LinkId=2390918).

::: moniker-end

::: moniker range="=azloc-2610 || =azloc-2611"

## November OS security update (KB5131080) for Azure Local

This section describes the security updates for Azure Local associated with OS build **26100.33822** released on November 10, 2026 ([KB5131080](https://support.microsoft.com/servicing/os/windows-server/2026/11/kb5131080-windows-server-2025-security-update)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update contains fixes and quality improvements from [KB5126646](https://support.microsoft.com/servicing/os/windows-server/2026/10/kb5126646-windows-server-2025-security-update) (released October 13, 2026) and the out-of-band update [KB5134137](https://support.microsoft.com/servicing/os/windows-server/2026/10/kb5134137-windows-server-2025-update) (released October 26, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Certificates]** Fixed: Device certificate enrollment might fail because some certificate handles didn't persist and key-type flags were set incorrectly, causing keys to be managed improperly.

- **[Date and Time]** This update adjusts daylight saving time (DST) rules for Cuba for the extended 2026-2027 DST period. Cuba remains on UTC-04:00 and doesn't observe the November 2026 and March 2027 transitions. It returns to UTC-05:00 in November 2027 and resumes its regular seasonal schedule in 2028. For the latest DST and time zone guidance, see the [Daylight Saving Time & Time Zone Blog](https://techcommunity.microsoft.com/category/windows/blog/dstblog).

- **[Printing]** Fixed: Adding a printer published in Active Directory through Settings > Bluetooth & devices > Printers & scanners > Add device might fail with error 87, "The parameter is incorrect." This issue was introduced by the October 2026 update and doesn't generally affect existing printers or printing.

- **[Remote Desktop]** Fixed: You couldn't configure the "Specify thumbprints of certificates representing trusted .rdp publishers" policy successfully through Microsoft Intune.

- **[Remote Desktop Web Access]** Fixed: RD Web Access might fail to load and display "Unable to display RD Web Access" in Microsoft Edge or Google Chrome when XSLT is disabled by browser policy. RD Web Access pages are now rendered on the server and no longer depend on browser XSLT support. To learn more, see [KB5130994: RD Web Access fails to load when XSLT is disabled in Microsoft Edge or Google Chrome](https://support.microsoft.com/help/5130994).

- **[Security]** This update improves NTLM security by enabling clients to offer NTLM message signing by default for non-anonymous connections. This change helps reduce exposure to NTLM relay attacks and provides auditing to identify connections that aren't using signing. To learn more, see [NTLM signing security improvements in Windows](https://support.microsoft.com/help/5135557).

- **[Start menu]** The [HideRecommendedSection policy](/windows/client-management/mdm/policy-csp-start#hiderecommendedsection) now applies to Windows 11 Enterprise multi-session, including Azure Virtual Desktop and ServerRDSH environments.

- **[Windows Deployment Services]** Fixed: After installing this security update, the Import-WdsInstallImage cmdlet requires administrator privileges. Attempts to run the cmdlet as a non-administrator fail with an `ACCESS_DENIED` error.

- **[Windows Setup]** Fixed: An in-place upgrade from Windows Server 2016 to Windows Server 2025 might fail during the compatibility check when using installation media that includes the October 2026 update. The failure displays the message "Sorry, we’re having trouble determining if your PC can run Windows Server" and error code `0x80070003 - 0x40008`.

- **[Exchange Server]** This update fixes an issue that affects on-premises Exchange servers. The issue might prevent signing in to Outlook on the web (OWA), cause email messages to remain in the Outlook Outbox without being delivered, or prevent Exchange from accessing mailboxes during mailbox replication.

- **[Windows PowerShell]** This update strengthens security for PowerShell script signing and signature verification by introducing stricter encoding validation. As a result, scripts containing invalid UTF-8 encoding might fail signature validation, even if they were previously accepted. To resolve this issue, review the affected scripts, save them using valid UTF-8 encoding with a byte order mark (BOM), and sign them again. For further guidance, see [Encoding Guidance for Signed PowerShell Scripts](https://support.microsoft.com/help/5135999).

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

#### Users might be unable to sign in to OWA or send emails on Exchange Server

**Symptoms**

After installing this update, some on-premises Exchange servers might experience issues accessing or sending email. Users might be unable to sign in to Outlook on the web (OWA), or email messages sent from Outlook might remain in the Outbox and not be delivered. Additionally, Exchange might experience issues accessing mailboxes during mailbox replication.

In some affected configurations, Exchange Server OWA might fail with an error `MapiExceptionMdbOffline: Unable to make connection to the server. (hr=0x80004005, ec=1142)` with Event ID 1006 logged in the application log. Another reported symptom is growing email queues. Installing the [October 2026 Exchange server security updates](https://techcommunity.microsoft.com/blog/exchange/released-october-2026-exchange-server-security-updates/4563014) isn’t required for these issues to occur.

**Workaround**

This issue can be temporarily mitigated by modifying the registry key as described in [Exchange servers may become unstable after installation of October 2026 Windows updates](https://techcommunity.microsoft.com/blog/exchange/exchange-servers-may-become-unstable-after-installation-of-october-2026-windows-/4565382).

The October 2026 update introduced a default limit on the amount of memory used by Endpoint Mapper when handling Endpoint Lookup calls.

For workloads such as Exchange Server, the default limit of 512 simultaneous Endpoint Lookup calls might not be sufficient under heavy load. Administrators can use this registry setting to increase the maximum number of simultaneous Endpoint Lookup calls, which increases the amount of memory that Endpoint Mapper can use.

**Microsoft Support:** An additional mitigation is available for affected devices through Microsoft Support. To apply this mitigation in your organization, contact Microsoft Support for business.

**Next steps:** Microsoft is investigating this issue and will provide more information when it is available.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [November 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Nov).

### File information

To get a list of the files provided in this update, download the file information for [cumulative update KB5131080](https://go.microsoft.com/fwlink/?LinkId=2388155).

::: moniker-end

::: moniker range="=azloc-2610"

## October OS security update (KB5126646) for Azure Local

This section describes the 2610 security updates associated with OS build **26100.33650** released on October 13, 2026 ([KB5126646](https://support.microsoft.com/help/5126646)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update contains fixes and quality improvements from [KB5122871](https://support.microsoft.com/servicing/os/windows-server/2026/09/kb5122871-windows-server-2025-security-update) (released September 8, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[App]** This update upgrades Curl for Windows to version 8.21.0, which includes the latest security improvements and reliability updates.

- **[Authentication]** This update improves Netlogon secure channel connections, helping member servers connect successfully to domain controllers that you set up before Windows Server 2025.

- **[Emoji]** This update improves security for emoji search in the Expressive Input Panel by updating the libraries used by EmojiSearchData.

- **[HyperV]** This update improves the reliability of Intel Trusted Domain Extensions (TDX) confidential virtual machines in Hyper-V reliability issues affecting TDX operation.

- **[Networking]** This update improves the NetUseAdd function, helping it establish SMB network connections successfully during NULL session attempts.

- **[ReFS security]** This update adds auditing and optional policy controls for [ReFS](/windows-server/storage/refs/refs-overview) volumes on externally attached storage devices. Auditing is enabled by default, while enforcement controls remain disabled by default to give administrators time to evaluate and prepare for future security hardening changes. To learn more, see [KB5130741](https://support.microsoft.com/help/5130741).

- **[Security]** New! This update adds support for ML-KEM post-quantum key exchange in Transport Layer Security (TLS) 1.3, helping protect encrypted connections against future quantum-computing threats.

- **[Timezone]** This update updates Windows time-zone data to support permanent daylight saving time (DST) in British Columbia and Alberta starting in November 2026.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

#### Remote Desktop Services might stop responding after September 2026 security update

**Symptoms**

After installing the September 2026 Windows security update, some organizations might experience issues with Remote Desktop Services (RDS).

In some environments, RDS might become unstable, resulting in RDP connections failing after several minutes, sign-in issues, or servers hanging at "Please wait for the Remote Desktop Configuration". Related tools, including Microsoft Management Console (MMC), RDS Licensing Diagnoser, and File Explorer might also become unresponsive. Additionally, the Windows Update page might stop responding and continuously display a loading indicator.

**Microsoft Support:** IT administrators who need an immediate workaround should contact [Microsoft Support for Business](https://support.microsoft.com/support-for-business) for assistance.

**Resolution**

This issue is resolved in Windows updates released on and after September 14, 2026 such as [KB5129235](https://support.microsoft.com/help/5129235). We recommend you install the latest Windows update for your device as it contains important improvements and issue resolutions, including this one.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [October 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Oct).

### File information

To get a list of the files provided in this update, download the file information for [cumulative update 5126646](https://go.microsoft.com/fwlink/?LinkId=2384036).

::: moniker-end

::: moniker range="=azloc-2609"

## September OS security update (KB5122871) for Azure Local

This section describes the 2609 security updates associated with OS build **26100.33438** released on September 8, 2026 ([KB5122871](https://support.microsoft.com/help/5122871)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update includes fixes and quality improvements from [KB5120233](https://support.microsoft.com/servicing/os/windows-server/2026/08/kb5120233-windows-server-2025-security-update) (released August 11, 2026). The following summary outlines key issues addressed by this update. It also lists new features. The bold text within the brackets indicates the item or area of the change.

- **[Certificates]** This update improves application compatibility during Windows certificate-authority updates, helping applications continue to work as expected as Microsoft transitions to newer signing certificates.

- **[Networking]** This update improves network failover on Windows Server systems by helping connections respond more quickly when a network adapter is disconnected. This helps network storage and file access continue to work as expected.

- **[Remote Desktop]** This update improves Remote Desktop audio redirection, helping audio from remote sessions play correctly on the local device.

- **[Sysmon]**
    - This update improves Sysmon's Process Tampering detection by preventing false Event ID 25 alerts for normal Windows Session Manager (smss.exe) activity.
    - This update improves Sysmon reliability during file monitoring, helping prevent unexpected system crashes when archive directories are unavailable.
    - This update improves Sysmon tampering detection by making executable file validation more reliable and consistent.
    - This update improves Sysmon file archiving reliability, helping monitored file operations complete as expected even when archive directories cannot be accessed.

- **[Timezone]** This update updates Morocco Standard Time in Windows to align with Morocco’s move to permanent UTC+00:00 starting September 20, 2026.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [September 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Sep).

### File information

To get a list of the files provided in this update, download the file information for [cumulative update 5122871](https://go.microsoft.com/fwlink/?LinkId=2378920).

::: moniker-end

::: moniker range="=azloc-2608"

## August OS security update (KB5120233) for Azure Local

This section describes the 2608 security updates associated with OS build **26100.33296** released on August 11, 2026 ([KB5120233](https://support.microsoft.com/help/5120233)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update includes fixes and quality improvements from [KB5099536](https://support.microsoft.com/servicing/os/windows-server/2026/07/july-14-2026-kb5099536-os-build-26100-33158) (released July 14, 2026). The following summary outlines key issues addressed by this update. It also lists new features. The bold text within the brackets indicates the item or area of the change.

- **[File Explorer]** This update improves File Explorer for files stored on DFS mapped drives, helping previews and copied files work as expected after reconnecting to the network.

- **[Windows]** This update improves support for post‑quantum cryptography (PQC) certificates by restoring PQC options during Certificate Authority configuration and enabling successful enrollment with newly created PQC certificate templates.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [August 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Aug).

### File information

For a list of the files provided in this update, download the file information for [cumulative update 5120233](https://go.microsoft.com/fwlink/?LinkId=2374840).

::: moniker-end

::: moniker range="=azloc-2607"

## July OS security update (KB5099536) for Azure Local

This section describes the 2607 security updates associated with OS build **26100.33158** released on July 14, 2026 ([KB5099536](https://support.microsoft.com/help/5099536)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update includes fixes and quality improvements from [KB5094125](https://support.microsoft.com/help/5094125) (released June 9, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Apps (Known issue)]** Fixed: This update addresses an issue that affects certain third-party apps that use [OLE](/windows/win32/api/oaidl/nf-oaidl-idispatch-invoke) Automation to interact with Microsoft Office. After installing the June 2026 security update ([KB5094125](https://support.microsoft.com/help/5094125)), these apps might fail to launch Office or open documents.

- **[Containers]** This update improves startup performance for Hyper-V–isolated Windows Server containers on Windows Server 2025. The updated Windows Server 2025 container base images (nanoserver, servercore, and windowsservercore) include this improvement and are available through the Microsoft Container Registry (MCR). Pull the latest image tag to get the update.

- **[Cryptography]**

    - This update adds support for hybrid post-quantum cryptography (PQC) key exchange in Transport Layer Security (TLS) 1.3. This enhancement helps protect secure network connections against emerging threats and improves readiness for future security challenges.

    - This update adds support for composite cryptographic formats that combine traditional and post-quantum algorithms in a single signature or key.

- **[Distributed Key Manager (DKM)]** This update introduces automatic detection of insecure DKM container ACL configurations in AD FS and provides an opt-in remediation mechanism to help administrators strengthen DKM container permissions. For more information about how to manage this change, see AD FS Distributed Key Manager container ACL hardening.

- **[Event Log]** This update improves the reliability of the Windows Event Log service on event collector servers that forward events to custom log channels configured with a manifest.

- **[File Explorer (known issue)]** Fixed: An issue where the OneDrive shortcut in File Explorer stops working when File Explorer runs in administrative mode. This issue might occur after installing the June 2026 security update ([KB5094125](https://support.microsoft.com/help/5094125)).

- **[Input]** This update changes hotkey unregister and cleanup behavior. In rare cases, some built-in Windows experiences that rely on previous hotkey lifecycle behavior might temporarily stop responding to certain keyboard shortcuts. This issue can typically be resolved by restarting the app affected. If the issue isn't resolved, report it through the [Feedback Hub](https://support.microsoft.com/Windows/Apps/send-feedback-to-microsoft-with-the-feedback-hub-app).

- **[Networking]**

    - This update improves how your device connects to shared network resources. Connections used by apps and system features, such as the NetUseAdd function, now work more reliably, including unauthenticated (null session) connections.

    - This update introduces a security hardening change that enforces TDI transport registration requirements. As a result, applications that use sockets over unregistered third-party TDI transports might stop working after installing this update. Registered TDI transports aren't affected. For more information, see Third-party TDI transports might stop working after installing Windows security updates released on or after July 14, 2026.

- **[Recycle Bin (known issue)]** Fixed: This update addresses an issue where the confirmation dialog might display an internal Recycle Bin file name instead of the original file name when permanently deleting a file. This issue might occur after installing the June 2026 security update (KB5094125).

- **[Remote Desktop (RDP) Security]** Support for SHA-2 certificate thumbprints is added for trusted RDP publishers, with SHA-1 support retained only for backward compatibility and planned for future removal. New guidance is available for managing RDP file security through Group Policy to help organizations reduce phishing risks by controlling which .rdp files users can open. IT administrators should migrate to SHA-256 thumbprints or a stronger algorithm as soon as possible to avoid disruption.

- **[System reliability]**

    - This update improves system reliability by addressing an issue that could cause Windows to stop responding in certain situations.

    - This update improves performance for virtual machines running graphics-intensive applications by resolving a memory leak in the graphics kernel driver. It also reduces excessive memory usage and helps maintain consistent sign-in access.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [July 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Jul).

### File information

For a list of the files provided in this update, download the file information for [cumulative update 5099536](https://go.microsoft.com/fwlink/?LinkId=2371133).

::: moniker-end

::: moniker range="=azloc-2606"

## June OS security update (KB5094125) for Azure Local

This section describes the 2606 security updates associated with OS build **26100.32995** released on June 9, 2026 ([KB5094125](https://support.microsoft.com/help/5094125)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update includes fixes and quality improvements from [KB5087539​​​​​​​](https://support.microsoft.com/topic/may-12-2026-kb5087539-os-build-26100-32860-fe3fd635-23fc-41bd-b7a7-00e57c1c4f91?preview=true) (released May 12, 2026). The following summary outlines key issues addressed by this update. It also includes available new features. The bold text within the brackets indicates the item or area of the change.

- **[Boot manager servicing update (Known issue)]** Fixed: This update addresses an issue where some devices might enter BitLocker Recovery after updating boot files on systems with certain Trusted Platform Module (TPM) validation settings, including invalid PCR7 (Platform Configuration Register 7) configurations. This issue might occur after installing the April 2026 security update ([KB5082063](https://support.microsoft.com/topic/april-14-2026-kb5082063-os-build-26100-32690-c57e289d-27c9-47cd-a183-72fabc62c5d7?preview=true)).

- **[File Explorer]** This update improves File Explorer search, including support for Chinese text, and UTF 8–encoded files without a byte order mark (BOM). Text now displays more clearly and consistently across search results, Content view, and tooltips.

- **[Reliability]** This update improves reliability during user profile load by managing system resources more efficiently.

- **[Secure Boot]**
    - This update adds the **LimitSecureBootRequiredServiceData** Group Policy and mobile device management (MDM) setting under **Computer Configuration** > **Administrative Templates** > **Windows Components** > **Secure Boot**. When enabled, Windows limits the Secure Boot service data it sends by suppressing the event normally sent to Microsoft. This policy is included in the Windows Restricted Traffic Limited Functionality Baseline. For information about the policy, see [Manage connections from Windows 10 and Windows 11 operating system components to Microsoft services](/windows/privacy/manage-connections-from-windows-operating-system-components-to-microsoft-services).

- **[Networking]** Windows Server 2025 DNS Server now supports DNS over HTTPS (DoH), enabling encrypted DNS communication between the server and clients. DoH helps improve privacy and security by protecting DNS queries from being viewed and preventing unauthorized modification of DNS responses. This feature is generally available and compatible with existing DNS infrastructure and management workflows.
    - Note: This support applies only to server-client communication and doesn’t support encrypted DNS communication between servers.

- **[Windows Update Deployment (known issue)]** Fixed: This update addresses an issue in Windows Server 2025, where updates installed using the Windows Update Standalone Installer (WUSA) might fail with error code `ERROR_BAD_PATHNAME`. This issue can occur when you double-click a .msu file or run WUSA from a network share that contains multiple .msu files.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [June 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Jun).

### File information

For a list of the files provided in this update, download the file information for [cumulative update 5094125](https://go.microsoft.com/fwlink/?LinkId=2368429).

::: moniker-end

::: moniker range="=azloc-previous"

## May OS security update (KB5087539) for Azure Local

This section describes the 2605 security updates associated with OS build **26100.32860** released on May 12, 2026 ([KB5087539](https://support.microsoft.com/help/5087539)).

For more information about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update includes fixes and quality improvements from [KB5082063](https://support.microsoft.com/topic/april-14-2026-kb5082063-os-build-26100-32690-c57e289d-27c9-47cd-a183-72fabc62c5d7?preview=true) (released April 14, 2026) and [KB5091157](https://support.microsoft.com/topic/april-19-2026-kb5091157-os-build-26100-32698-out-of-band-13ab53cc-ccc8-4a00-89d2-823b58fa03ec?preview=true) (released April 19, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.​​​

- **[Connectivity]** This update improves the reliability of Simple Service Discovery Protocol (SSDP) notifications to help prevent the service from becoming unresponsive.

- **[Daylight saving time (DST)]** This update supports the 2023 DST change for the Arab Republic of Egypt.

- **[Domain controllers]** This update improves the performance of the Local Security Authority Subsystem Service (LSASS) on domain controllers when Microsoft Defender is enabled. It reduces CPU and memory usage during Event Tracing for Windows collection of IDL_DRSGetNCChanges events.

- **[Remote Desktop (known issue)]** Fixed: This update addresses an issue that affects the Remote Desktop Connection security warning dialog. The dialog could render incorrectly in multimonitor scenario when the monitors had different scaling set. This problem might occur after installing the April 2026 ([KB5082063](https://support.microsoft.com/topic/april-14-2026-kb5082063-os-build-26100-32690-c57e289d-27c9-47cd-a183-72fabc62c5d7?preview=true)) security update. For more information, see [Understanding security warnings when opening Remote Desktop (RDP) files](/windows-server/remote/remote-desktop-services/remotepc/understanding-security-warnings).

- **​​​[Sign-In]** After you install the Windows update released on or after March 10, 2026, some users might experience an issue signing in to apps with a Microsoft account. Even when the device has a working Internet connection, a "no Internet" error appears during sign in and prevents access to Microsoft services and apps such as Microsoft Teams.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. To address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287), Microsoft temporarily removed this functionality.

#### Devices with an unrecommended BitLocker Group Policy configuration might need to enter their BitLocker recovery key

**Symptom**

Some devices with an unrecommended BitLocker Group Policy configuration might need to enter their BitLocker recovery key on the first restart after installing this update.

This issue only affects a limited number of systems in which **all** of the following conditions are true. These conditions are unlikely to be found on personal devices that IT departments don't manage.

1. BitLocker is enabled on the OS drive.

1. The Group Policy `Configure TPM platform validation profile for native UEFI firmware configurations` is configured, and PCR7 is included in the validation profile (or the equivalent registry key is set manually).

1. System Information (`msinfo32.exe`) reports Secure Boot State PCR7 Binding as `Not Possible`.

1. The Windows UEFI CA 2023 certificate is present in the device’s Secure Boot Signature Database (DB), making the device eligible for the 2023‑signed Windows Boot Manager to be made the default.

1. The device isn't already running the 2023-signed Windows Boot Manager.

In this scenario, the user only needs to enter the BitLocker recovery key once. Subsequent restarts don't trigger a BitLocker recovery screen, as long as the group policy configuration remains unchanged. For help finding your BitLocker recovery key, see the article, [Find your BitLocker recovery key](https://support.microsoft.com/windows/find-your-bitlocker-recovery-key-6b71ad27-0b89-ea08-f143-056f5ab347d6).

Enterprises should audit their BitLocker group policies for explicit PCR7 inclusion and check msinfo32.exe for their PCR7 binding status before installing this update. (See the Workaround section.)

**Workaround**

**Remove the Group Policy configuration before installing the update (Recommended)**

1. Open Group Policy Editor (`gpedit.msc`) or your Group Policy Management Console.

1. Go to: **Computer Configuration** > **Administrative Templates** > **Windows Components** > **BitLocker Drive Encryption** > **Operating System Drives**.

1. Set `Configure TPM platform validation profile for native UEFI firmware configurations` to `Not Configured`.

1. Run the following command on affected devices to propagate the policy change:

    ```
    gpupdate /force
    ```

1. Run the following command to suspend BitLocker (where BitLocker is enabled on the C: drive):

    ```
    manage-bde -protectors -disable C: 
    ```

1. Run the following command to resume BitLocker (where BitLocker is enabled on the C: drive):

    ```
    manage-bde -protectors -enable C: 
    ```

1. ​​​​​​​This command updates the BitLocker bindings to use the Windows-selected default PCR profile.

A permanent resolution for this issue is planned in a future Windows update. More information will be provided when it's available.

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [May 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-May).

### File information

For a list of the files provided in this update, download the file information for [cumulative update 5087539](https://go.microsoft.com/fwlink/?linkid=2364610).

## April OS security update (KB5082063) for Azure Local

This section provides the 2604 security updates associated with OS build **26100.32690** released on April 14, 2026 ([KB5082063](https://support.microsoft.com/help/5082063)).

To learn more about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with release 2603, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update contains fixes and quality improvements from [KB5078740](https://support.microsoft.com/topic/march-10-2026-kb5078740-os-build-26100-32522-fea85758-f53d-4e3e-bbbf-62d9998f92bd?preview=true) (released March 10, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Secure Boot]** This update addresses an issue where the device might enter BitLocker Recovery after the Secure Boot updates.

- **[Kerberos protocol]** This update changes the default DefaultDomainSupportedEncTypes value for Kerberos Key Distribution Center (KDC) operations to leverage AES-SHA1 for accounts that don't have an explicit msds-SupportedEncryptionTypes Active Directory attribute defined. For more information, see [How to manage Kerberos KDC usage of RC4 for service account ticket issuance changes related to CVE-2026-20833](https://support.microsoft.com/servicing/os/windows/2025/11/how-to-manage-kerberos-kdc-usage-of-rc4-for-service-account-ticket-issuance-changes-related-to-cve-2).

- **[Authentication]** This update improves how Windows uses Kerberos encryption policies during authentication. After you install this update, Windows reads the configured policy settings as expected, which helps ensure encryption behavior is applied consistently across the domain.

- **[Bluetooth]** This update improves Bluetooth device management in Settings and Quick Settings, helping connected devices appear consistently and making them easier to add and manage.

- **[Graphics]** This update improves color rendering when printing from Win32 desktop apps.

- **[Networking]** This update improves reliability when Windows uses SMB compression over QUIC. After you install this update, SMB compression requests over QUIC complete more consistently, reducing the likelihood of timeouts and supporting smoother, more dependable performance.

- **[PowerShell]** This update improves how the Set-GPPrefRegistryValue cmdlet in PowerShell imports registry preference values. The cmdlet now preserves each imported value in full, including the final character.

- **[Remote Desktop]** This update improves protection against phishing attacks that use Remote Desktop (.rdp) files. When you open an .rdp file, Remote Desktop shows all requested connection settings before it connects, with each setting turned off by default. A one-time security warning also appears the first time you open an .rdp file on a device. For more information, see [Understanding security warnings when opening Remote Desktop (RDP) files](https://go.microsoft.com/fwlink/?linkid=2347342).

- **​​​​​​​[Texts and Fonts]** This update improves Windows fonts by adding the new Saudi Riyal currency symbol. This change helps keep text clear, accurate, and visually consistent across your Windows apps and experiences​​​​​​​.

- **[Windows Deployment Services (WDS)]** This update disables the "Hands-Free Deployment" feature in WDS by default and is no longer a supported feature. For more information about this change, see [Windows Deployment Services (WDS) Hands-Free Deployment Hardening Guidance related to CVE-2026-0386](https://support.microsoft.com/topic/windows-deployment-services-wds-hands-free-deployment-hardening-guidance-related-to-cve-2026-0386-0daa3a3c-f3cd-4291-9147-a459c290c462?preview=true).

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. This functionality is temporarily removed to address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287).

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [April 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Apr).

To install the LCU on your Azure Local instance, see [Update Azure Local](../update/azure-update-manager-23h2.md).

### File Information

For a list of the files provided in this update, download the file information for [cumulative update 5082063](https://go.microsoft.com/fwlink/?linkid=2359591).

## March OS security update (KB5078740) for Azure Local

This section provides the 2603 security updates associated with OS build **26100.32522** released on March 10, 2026 ([KB5078740](https://support.microsoft.com/topic/march-10-2026-kb5078740-os-build-26100-32522-fea85758-f53d-4e3e-bbbf-62d9998f92bd)). It also includes key notifications, announcements, change logs, and end-of-support notices.

To learn more about Windows update terminology, see [Types of Windows updates](/troubleshoot/windows-client/deployment/standard-terminology-software-updates) and the [monthly quality update types](https://techcommunity.microsoft.com/t5/windows-it-pro-blog/windows-monthly-updates-explained/ba-p/3773544).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> Secure Boot certificates used by most Windows devices expire starting in June 2026. Starting with this release, Azure Local orchestrates the Secure Boot 2023 certificate update. This process helps you deploy protection for CVE-2023-24932 while minimizing risk during updates. For more information, see [Manage Secure Boot updates](../manage/manage-secure-boot-updates.md).

### Improvements

This security update contains fixes and quality improvements from [KB5075899](https://support.microsoft.com/topic/february-10-2026-kb5075899-os-build-26100-32370-ffae9df3-05c5-439c-9087-e034985c1b2e) (released February 10, 2026). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change. ​​​

This update makes miscellaneous security improvements to internal OS functionality.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. This functionality is temporarily removed to address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287).

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [March 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Mar).

To install the LCU on your Azure Local instance, see [Update Azure Local](../update/azure-update-manager-23h2.md).

### File Information

For a list of the files provided in this update, download the file information for [cumulative update 5078740](https://go.microsoft.com/fwlink/?linkid=2355918).

## February OS security update (KB5075899) for Azure Local

This section provides the 2602 security updates associated with OS build **26100.32370** released on February 10, 2026 ([KB5075899](https://support.microsoft.com/topic/february-10-2026-kb5075899-os-build-26100-32370-ffae9df3-05c5-439c-9087-e034985c1b2e?preview=true)). It also includes key notifications, announcements, change logs, and end-of-support notices.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates initiate the mitigation process to address this scenario.

### Improvements

This security update contains fixes and quality improvements from [KB5073379](https://support.microsoft.com/topic/january-13-2026-kb5073379-os-build-26100-32230-a6021fd2-b3b7-45a7-b68e-35c28a2a77da?preview=true) (released January 13, 2026), [KB5077793](https://support.microsoft.com/topic/january-17-2026-kb5077793-os-build-26100-32234-out-of-band-58c4a80a-0d1c-4684-b828-5f33ef3892e4?preview=true) (released January 17, 2026), and [KB5078135](https://support.microsoft.com/topic/january-24-2026-kb5078135-os-build-26100-32236-out-of-band-1dd50b78-08e5-4e13-ae0f-a0c4ff61a2e5?preview=true) (released January 24, 2026). The following summary outlines key issues addressed by this update. Also included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[File Explorer]** Fixed: This update addresses an issue where folder renaming with desktop.ini files in File Explorer doesn't work correctly. The `LocalizedResourceName` setting is ignored, so custom folder names don't appear.

- **[Fonts & Display]** Updates the Chinese fonts to support the GB180302022A standard for character coverage and display.

- **[Graphics]** Fixed: This update addresses an issue where certain GPU configurations might recently have experienced a system error related to dxgmms2.sys, resulting in the `KERNEL_SECURITY_CHECK_FAILURE` error.

- **[Performance & Reliability]** Fixed: This update disables the forwarded I/O feature in the NVMe stack by default.

- **[Networking]**

  - ​DNS over HTTPS (DoH) support for Windows DNS Server is now available in public preview. This preview enables evaluation of DoH for traffic between the server and its clients. This is intended for feedback only. It isn't supported for production use, and it might contain issues. Functionality might also change, including potential breaking changes, before General Availability (GA).  You can read more about this preview in the [DoH on Windows DNS Server](https://aka.ms/dohserver) blog.

  - Windows Server now supports random shuffling of resource records in DNS Server responses. This helps reduce scenarios where a single resource record becomes overloaded because it appears first in the returned list.

  To enable, create a `DWORD` registry key named `RandomShuffle` at:

  ```
  Computer\HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\DNS\Parameters
  ```

  Data to be set: `1`

  To disable or erase the key:

  Data to be set: `0`

For an overview of Azure Local, see [What is Azure Local?](../overview.md)

### Known issues

#### Windows Server Update Services (WSUS) doesn't display error details

After you install [KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122?preview=true) or later updates, Windows Server Update Services (WSUS) doesn't display synchronization error details within its error reporting. This functionality is temporarily removed to address the Remote Code Execution Vulnerability [CVE-2025-59287](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-59287).

### To install

#### Before you install this update

Microsoft combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [February 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Feb).

To install the LCU on your Azure Local instance, see [Update Azure Local](../update/azure-update-manager-23h2.md).

### File Information

For a list of the files provided in this update, download the file information for [cumulative update 5075899](https://go.microsoft.com/fwlink/?linkid=2350429).

## January OS security update (KB5073379) for Azure Local

This section provides the 2601 security updates associated with OS build **26100.32230** released on January 13, 2026 and also includes key notifications, announcements, change logs, and end-of-support notices.

Starting with the January 2026 security update, Azure Stack HCI OS, version 24H2 will use different KB identifiers and a different build number. This change does not affect how you receive or manage updates for Azure Local.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update contains fixes and quality improvements from [KB5072033](https://support.microsoft.com/topic/december-9-2025-kb5072033-os-builds-26200-7462-and-26100-7462-0c1a4334-19ba-406d-bb1e-88fcffc87b79) (released December 9, 2025). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Compatibility]** This update removes the following modem drivers: agrsm64.sys (x64), agrsm.sys (x86), smserl64.sys (x64), and smserial.sys (x86). Modem hardware is dependent on these specific drivers and no longer works in Windows.

- **[Networking (known issue)]** Fixed: This update addresses an issue where you might experience [RemoteApp](/azure/virtual-desktop/publish-applications-stream-remoteapp?tabs=portal) connection failures in Azure Virtual Desktop (AVD) environments. This might occur after installing [KB5072033](https://support.microsoft.com/topic/december-9-2025-kb5072033-os-build-26100-7462-fca31d8d-5fe8-4b5e-9591-6641ef1d26a1).

- **[Servicing (known issue)]** This update addresses an issue where devices that installed the out-of-band update ([KB5070881](https://support.microsoft.com/topic/october-23-2025-kb5070881-os-build-26100-6905-out-of-band-8e7ac742-6785-4677-87e4-b73dd8ac0122)) stopped receiving Hotpatch updates. Affected machines will resume Hotpatch updates after installing the January 2026 baseline update.

- **[Windows Deployment Services (WDS)]** This update introduces a change in behavior in which WDS will stop supporting hands-free deployment functionality by default. Detailed guidance for IT administrators is available at [Windows Deployment Services (WDS) Hands‑Free Deployment Hardening Guidance](https://go.microsoft.com/fwlink/?linkid=2344403).

### Known issues

Microsoft is not currently aware of any issues with this update.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [January 2026 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2026-Jan).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5073379](https://go.microsoft.com/fwlink/?linkid=2346838).

## December OS security update (KB5072033) for Azure Local

This section provides the 2512 security updates associated with OS build **26200.7462** and **26100.7462** released on December 9, 2025, and also includes key notifications, announcements, change logs, and end-of-support notices.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update contains fixes and quality improvements from [KB5072033](https://support.microsoft.com/topic/december-9-2025-kb5072033-os-builds-26200-7462-and-26100-7462-0c1a4334-19ba-406d-bb1e-88fcffc87b79) (released December 9, 2025). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Copilot]** Fixed: This update addresses an issue where Ask Copilot didn't activate the **Click to Do** window as expected. The window now appears in the foreground when you share data with Copilot.

- **[File Explorer (known issue)]** Fixed: This update addresses an issue where File Explorer briefly flashes white when you navigate between pages. This issue might occur after you install [KB5070311](https://support.microsoft.com/topic/december-1-2025-kb5070311-os-builds-26200-7309-and-26100-7309-preview-5cd455bf-3291-47fa-b0bf-e5f60d0ea7af?preview=true).

- **[Networking]** Fixed: This update fixes an issue where external virtual switches lose their physical network adapter (NIC) bindings after a host reboot. When this happens, the switches revert to internal mode, resulting in loss of network connectivity for virtual machines and blocking normal server operations.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

### Known issues

The following is a known issue with this update.

**Issue**
The Password icon might be missing or invisible in the lock screen sign-in options.

**Symptoms**
After installing the August 2025 non-security preview update (KB5064081) or later updates, you might notice that the password icon is not visible in the sign-in options on the lock screen. If you hover over the space where the icon should appear, you'll see that the password button is still available. Select this placeholder to open the password text box and enter your password. After entering your password, you can sign in normally.

**Workaround**
Microsoft is working to resolve this issue and will provide information when it's available.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [December 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Dec).

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB 5072033](https://go.microsoft.com/fwlink/?linkid=2345024).

## November OS security update (KB5068861) for Azure Local

This section provides the 2511 security updates associated with OS build **26200.7171** and **26100.7171** released on November 11, 2025, and also includes key notifications, announcements, change logs, and end-of-support notices.

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

#### Simplified Windows update titles

A new, standardized title format makes Windows updates easier to read and understand. It improves clarity by removing unnecessary technical elements like platform architecture. You keep key identifiers such as date prefixes, the KB number, and build or version so you can quickly recognize each update.

### Improvements

This security update contains fixes and quality improvements from [KB5068861](https://support.microsoft.com/topic/november-11-2025-kb5068861-os-builds-26200-7171-and-26100-7171-2e0512e4-3ad4-4da6-958c-a468a1af949e) (released November 11, 2025). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Gaming]**
    - Fixed: This update addresses an issue that affects gaming handheld devices. These devices were unable to stay in low-power states, which caused faster battery drain.​​​​​​​

    - Fixed: This update addresses an issue on some handheld gaming devices where after signing in using the built-in gamepad, the controller might not respond in apps for about five seconds, causing a delay. After you submit your password or PIN, the touch keyboard on the sign-in screen hides automatically.

- **[Storage]** Fixed: This update addresses an issue that could cause some Storage Spaces to become inaccessible or Storage Spaces Direct to fail when creating a storage cluster.

- **[System utilities (known issue)]** Fixed: This update addresses an issue where closing Task Manager with the Close button didn't fully end the process, leaving background instances that could slow performance over time.  This might occur after installing [KB5067036](https://support.microsoft.com/topic/october-28-2025-kb5067036-os-builds-26200-7019-and-26100-7019-preview-ec3da7dc-63ba-4b1d-ac41-cf2494d2123a?preview=true).

- **[Voice Access]** Fixed: This update addresses an issue where **Voice Access** failed during initial setup if no microphone was connected and the voice model wasn't installed.

- **​​​​​​​[Window management]** Fixed: This update addresses an issue where selecting the desktop could unexpectedly open **Task View**.

- **[Networking]** Fixed: This update fixes an issue in the `HTTP.sys` request parser, a Windows component that reads and processes HTTP requests. The parser allowed a single line break within HTTP/1.1 chunk extensions, where the RFC 9112 standard requires a carriage return and line feed (CRLF) sequence to terminate each chunk. This can cause a parsing discrepancy when front end proxies are a part of the setup.

To turn off strict parsing, use the following registry key and values:

**Registry Key:**
`HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Services\Http\Parameters]`

**Registry value:**
`"HttpAllowLenientChunkExtParsing"=dword:00000001`

**Data to be set**: `1`

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

### Known issues

Microsoft is not currently aware of any issues with this update.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [November 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Nov).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB 5068861](https://go.microsoft.com/fwlink/?linkid=2340951).

## October OS security updates (KB5066780 and KB5066835) for Azure Local

For the 2510 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5066780 | 25398.1913 | October 14, 2025 |
| KB5066835 | 26100.6899<br>26200.6899 | October 14, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2510 security updates associated with OS build **25398.1913**.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update contains fixes and quality improvements from [KB5066780](https://support.microsoft.com/topic/october-14-2025-kb5066780-os-build-25398-1913-fcae5a50-170f-40dd-af68-ea2a267a74e6) (released October 14, 2025). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Input]**
    - Fixed: An issue where some characters didn't display correctly when using the Chinese Input Method Editor (IME).
    - Fixed: This update addresses an issue where certain Chinese characters appeared as empty boxes in some text fields, such as those used in [Connection Manager Administration Kit](/previous-versions/windows/it-pro/windows-server-2012-R2-and-2012/hh831675(v=ws.11)), when a character limit was set.​​​​​​​

- **[Networking (known issue)]** Fixed: This update addresses an issue where you might not be able to connect to shared files and folders if you're using the Server Message Block (SMB) v1 protocol on NetBIOS over TCP/IP NetBIOS ([NetBT](/windows-hardware/customize/desktop/unattend/microsoft-windows-netbt)). This can happen after installing update [KB5065425](https://support.microsoft.com/topic/september-9-2025-kb5065425-os-build-25398-1849-5cbdf982-3ed6-49bf-a936-457f0edc7056?preview=true).

- **[PowerShell]** Fixed: This update addresses that affects PowerShell Remoting and Windows Remote Management (WinRM). Commands might time out after 10 minutes. ​​​​​

- **[Stability]** Fixed. This update addresses an issue observed in rare cases after installing the May 2025 security update and subsequent updates causing devices to experience stability issues. Some devices became unresponsive and stopped responding in specific scenarios.

- **[Compatibility]** Fixed. This update removes the ltmdm64.sys driver. Fax modem hardware dependent on this specific driver will no longer work in Windows.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For more information about security vulnerabilities, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [October 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Oct).

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [October 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Oct).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5066780](https://go.microsoft.com/fwlink/?linkid=2338807).

# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2510 security updates associated with OS build **26200.6899** and **26100.6899**.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update contains fixes and quality improvements from [KB5066835](https://support.microsoft.com/topic/october-14-2025-kb5066835-os-builds-26200-6899-and-26100-6899-1db237d8-9f3b-4218-9515-3e0a32729685) (released October 14, 2025). The following summary outlines key issues addressed by this update. Also, included are available new features. The bold text within the brackets indicates the item or area of the change.

- **[Browser]** Fixed: This update addresses an issue that caused the print preview screen to stop responding in Chromium-based browsers.

- **[Gaming]** Fixed: An issue occurred when users signed in to a Windows device using only a Gamepad at the lock screen. If no other input methods, such as touch or fingerprint, were used during sign-in, apps and games did not respond to input afterward.

- **[PowerShell]**
    - Fixed: This update addresses an issue that affects PowerShell Remoting and Windows Remote Management (WinRM), where commands might time out after 10 minutes.
    - ​Fixed: This update addresses an issue that prevented an audit event from being logged.

- **[Windows Hello]** Fixed: This update addresses an issue that affects the setup process for Windows Hello face recognition when using USB infrared camera modules. Users were unable to complete setup due to a persistent error message, such as "Make sure your face is centered in the frame."

- **[Compatibility]** Fixed. This update removes the ltmdm64.sys driver. Fax modem hardware dependent on this specific driver will no longer work in Windows.

If you already installed previous updates, your device downloads and installs only the new updates included in this package.

For more information about security vulnerabilities, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [October 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Oct).

### Known issues

The following is a known issue with this update.

**Issue**

Problems playing protected content in some BluRay/DVD/Digital TV apps.

**Symptoms**

Some Digital TV and Blu-ray/DVD apps might not play protected content as expected after installing the August 29, 2025, Windows non-security preview update ([KB5064081](https://support.microsoft.com/topic/august-29-2025-kb5064081-os-build-26100-5074-preview-3f9eb9e1-72ca-4b42-af97-39aace788d93?preview=true)), or later updates.

Apps that use [Enhanced Video Renderer](/windows/win32/medfound/enhanced-video-renderer) with [HDCP enforcement](https://www.digital-cp.com/hdcp-specifications) or [Digital Rights Management (DRM)](/windows-hardware/drivers/audio/drm-overview) for digital audio might show copyright protection errors, frequent playback interruptions, unexpected stops, or black screens.

Streaming services are not affected. 

**Workaround**

This issue is partially resolved. Problems affecting certain applications that use [Enhanced Video Renderer](/windows/win32/medfound/enhanced-video-renderer) with [HDCP enforcement](https://www.digital-cp.com/hdcp-specifications) have been addressed in the September 2025 Windows preview update ([KB5065789](https://support.microsoft.com/topic/september-29-2025-kb5065789-os-builds-26200-6725-and-26100-6725-preview-fa03ce47-cec5-4d1c-87d0-cac4195b4b4e?preview=true)) and later updates.

We recommend installing the latest update for your device. It includes important improvements and fixes, including a resolution for this issue.

However, some apps that use [DRM for digital audio](/windows-hardware/drivers/audio/drm-overview) might still experience problems.

​​​​​​​We're investigating a long-term solution for affected apps and will share more information when it's available.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [October 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Oct).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB 5066835](https://go.microsoft.com/fwlink/?linkid=2338912).

---

## September OS security updates (KB5065425 and KB5065426) for Azure Local

For the 2509 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5065425 | 25398.1849 | September 09, 2025 |
| KB5065426 | 26100.6584 | September 09, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2509 security updates associated with OS build **25398.1849**.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[App compatibility (known issue)]** Fixed: Addresses an issue that caused non-admin users to receive unexpected User Account Control (UAC) prompts when MSI installers perform certain custom actions. These actions might include configuration or repair operations in the foreground or background, during the initial installation of an application.

    This issue could prevent non-admin users from running apps that perform MSI repairs, including Office Professional Plus 2010 and multiple applications from Autodesk (including AutoCAD). This fix reduces the scope for requiring UAC prompts for MSI repairs and enables IT admins to disable UAC prompts for specific apps by adding them to an allow list.

    For more information, see [Unexpected UAC prompts when running MSI repair operations after installing the August 2025 Windows security update](https://support.microsoft.com/topic/unexpected-uac-prompts-when-running-msi-repair-operations-after-installing-the-august-2025-windows-security-update-5806f583-e073-4675-9464-fe01974df273?preview=true).

- **[Device management]**​​​​​​​ Fixed: An issue where the removable storage policy didn't correctly block external devices such as USB flash drives. 

- **[File sharing]** Fixed: This update addresses an issue where accessing files on a Server Message Block (SMB) share over Quick UDP Internet Connections (QUIC) might result in unexpected delays.

- **[File server]**: This update enabled auditing SMB client compatibility for SMB Server signing as well as SMB Server EPA. This allows customers to assess their environment and identify any potential device or software incompatibility issues before deploying the hardening measures that are already supported by SMB Server. For detailed guidance, see [CVE-2025-55234](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-55234).

- **[Input]**:

    - Fixed: This update fixes an issue where using Snap to organize desktop windows could cause the system to stop responding.

    - Fixed: An issue in Desktop Window Manager (uDWM) might cause the screen to stop responding during certain display operations.

    - Fixed: This update addresses an issue with the Chinese (Simplified) Input Method Editor (IME) where some extended characters appeared as empty boxes.

- **[Performance]** Improved: Added support for Certificate Revocation List (CRL) partitioning in Windows Certificate Authorities.

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

**Before you install this update**

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://msrc.microsoft.com/security-guidance) and the [September 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Sep).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

**Install this update**

| Release Channel | Available | Next Step |
|--|--|--|
| Windows Update and Microsoft Update | Yes | This update downloads and installs automatically from Windows Update. |
| Windows Update for Business | Yes | This update downloads and installs automatically from Windows Update in accordance with configured policies. |
| Microsoft Update Catalog | Yes | To get the standalone package for this update, go to the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=KB5065426). |
| Windows Server Update Services (WSUS) | Yes | This update automatically syncs with WSUS if you configure Products and Classifications as follows:<br>**Product:** Azure Stack HCI<br>**Classification:** Security Updates |

<!--
**If you want to remove the LCU**

To remove the LCU after installing the combined SSU and LCU package, use the DISM/Remove-Package command line option with the LCU package name as the argument. You can find the package name by using this command: **DISM /online /get-packages**.

Running [Windows Update Standalone Installer](https://support.microsoft.com/topic/description-of-the-windows-update-standalone-installer-in-windows-799ba3df-ec7e-b05e-ee13-1cdae8f23b19) **(wusa.exe)** with the **/uninstall** switch on the combined package will not work because the combined package contains the SSU. You cannot remove the SSU from the system after installation.
-->

## File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5065425](https://go.microsoft.com/fwlink/?linkid=2335305).

# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2509 security updates associated with OS build **26100.6584**.

To learn more about differences between security updates, optional non-security preview updates, out-of-band (OOB) updates, and continuous innovation, see [Windows monthly updates explained](https://techcommunity.microsoft.com/blog/windows-itpro-blog/windows-monthly-updates-explained/3773544). For information on Windows update terminology, see the different types of [Windows software updates](/troubleshoot/windows-client/installing-updates-features-roles/standard-terminology-software-updates).

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[App compatibility (known issue)]** ​​​​​​​Fixed: Addresses an issue that caused non-admin users to receive unexpected User Account Control (UAC) prompts when MSI installers perform certain [custom actions](/windows/win32/msi/custom-actions). These actions might include configuration or repair operations in the foreground or background, during the initial installation of an application.

    This issue could prevent non-admin users from running apps that perform MSI repairs, including Office Professional Plus 2010 and multiple applications from Autodesk (including AutoCAD). This fix reduces the scope for requiring UAC prompts for MSI repairs and enables IT admins to disable UAC prompts for specific apps by adding them to an allow list.

    For more information, see [Unexpected UAC prompts when running MSI repair operations after installing the August 2025 Windows security update](https://support.microsoft.com/topic/unexpected-uac-prompts-when-running-msi-repair-operations-after-installing-the-august-2025-windows-security-update-5806f583-e073-4675-9464-fe01974df273?preview=true).

- **[File server]**: This update enabled auditing SMB client compatibility for SMB Server signing as well as SMB Server EPA. This allows customers to assess their environment and identify any potential device or software incompatibility issues before deploying the hardening measures that are already supported by SMB Server. For detailed guidance, see [CVE-2025-55234](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2025-55234).

- **[Input]**:

    - Fixed: This update addresses an issue that caused certain apps to stop responding to input in some input method scenarios.

    - Fixed: This update addresses an issue that caused some Internet Information Services (IIS) modules to disappear from IIS Manager, preventing users from configuring IIS using the IIS Manager interface.

- **[Networking (known issue)]** Fixed: This update addresses an issue that affects audio in apps using the Network Device Interface (NDI). Audio stutters when Display Capture is on in OBS Studio Application. This can occur after installing [KB5063878](https://support.microsoft.com/topic/august-12-2025-kb5063878-os-build-26100-4946-e4b87262-75c8-4fef-9df7-4a18099ee294?preview=true).

To find more information on Azure local, see [Azure Local solution overview](../overview.md).

### Known issues

The following is a known issue with this update:

**PSDirect connections failing in hotpatched devices**

**Symptoms**

We are aware of an edge case affecting hotpatched devices that have installed the September 2025 Hotpatch update [(KB5065474)](https://support.microsoft.com/topic/september-9-2025-kb5065474-hotpatch-for-windows-11-enterprise-version-24h2-os-build-26100-6508-1591ce1b-9c6f-4bc9-8d3d-d65240a738ee?preview=true) or the September 2025 security update [(KB5065426)](https://support.microsoft.com/topic/september-9-2025-kb5065426-os-build-26100-6584-77a41d9b-1b7c-4198-b9a5-3c4b6706dea9?preview=true). These devices might experience failures with [PowerShell Direct (PSDirect)](/windows-server/virtualization/hyper-v/powershell-direct) connections when the host and guest virtual machines (VMs) are both not fully updated.

When a patched guest VM attempts to connect to an unpatched host (or vice versa), the system is expected to fall back to a legacy handshake and clean up the socket gracefully. However, this fallback mechanism fails intermittently, resulting in socket cleanup issues. The connection failure might appear random, and users might observe Event ID [4625](/previous-versions/windows/it-pro/windows-10/security/threat-protection/auditing/event-4625) logged in the Security Event log within Windows Event Viewer.

**Workaround**

This issue is addressed in [KB5066360](https://support.microsoft.com/topic/kb5066360-security-update-for-windows-powershell-hotpatch-1168dc4c-fa82-439d-9fc8-7d4231de0d5c?preview=true). If your hotpatched device is experiencing issues with PSDirect connection, we recommend updating both the host and guest VM with these updates.

### To install

**Before you install this update**

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For details about security vulnerabilities, see the [Security Update Guide](https://msrc.microsoft.com/update-guide) website and the [September 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Sep).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

**Install this update**

| Release Channel | Available | Next Step |
|--|--|--|
| Windows Update and Microsoft Update | Yes | This update downloads and installs automatically from Windows Update. |
| Windows Update for Business | Yes | This update downloads and installs automatically from Windows Update in accordance with configured policies. |
| Microsoft Update Catalog | Yes | To get the standalone package for this update, go to the [Microsoft Update Catalog](https://www.catalog.update.microsoft.com/Search.aspx?q=KB5065426). |
| Windows Server Update Services (WSUS) | Yes | This update automatically syncs with WSUS if you configure Products and Classifications as follows:<br>**Product:** Azure Stack HCI<br>**Classification:** Security Updates |

**If you want to remove the LCU**

To remove the LCU after installing the combined SSU and LCU package, use the DISM/Remove-Package command line option with the LCU package name as the argument. You can find the package name by using this command: **DISM /online /get-packages**.

Running [Windows Update Standalone Installer](https://support.microsoft.com/topic/description-of-the-windows-update-standalone-installer-in-windows-799ba3df-ec7e-b05e-ee13-1cdae8f23b19) **(wusa.exe)** with the **/uninstall** switch on the combined package will not work because the combined package contains the SSU. You cannot remove the SSU from the system after installation.

## File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5065426](https://go.microsoft.com/fwlink/?linkid=2334930).

---

## August OS security updates (KB5063899 and KB5063878) for Azure Local

For the 2508 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5063899 | 25398.1791 | August 12, 2025 |
| KB5063878 | 26100.4946 | August 12, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2508 security updates associated with OS build **25398.1791**.

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Input]** Fixed: An issue when using the Microsoft Changjie IME (input method editor) for Traditional Chinese might cause problems such as not being able to form or select words, unresponsive spacebar or blank key, incorrect word output, or a broken candidate window display. This can occur after installing KB5062570.

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [August 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Aug).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5063899](https://go.microsoft.com/fwlink/?linkid=2331617).

# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2508 security updates associated with OS build **26100.4946**.

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Authentication]** Fixed: This update addresses an issue that caused delays during sign-in on new devices. The delay was due to certain pre-installed packages.

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [August 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Aug).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5063878](https://go.microsoft.com/fwlink/?linkid=2331814).

---

## July OS security updates (KB5062570 and KB5062553) for Azure Local

For the 2507 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5062570 | 25398.1732 | July 8, 2025 |
| KB5062553 | 26100.4652 | July 8, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2507 security updates associated with OS build **25398.1732**.

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[DNS Server]** Fixed: This update addresses an issue where a full zone transfer can't be completed from a Windows DNS server to another DNS server when Extension Mechanisms for DNS is enabled.

- **[Language and character support]** Fixed: An issue that affected some Chinese characters and experienced compliance issues with GB18030. These characters didn't display correctly or weren't accepted when using extended Unicode. A modern ICU-based solution now properly supports GB18030-2022 requirements.

- **[Performance]** Fixed: This update addresses an issue that prevented the complete removal of unused language packs and Feature on Demand packages, which previously led to unnecessary storage use and longer Windows Update installation times.

- **[Security]** Fixed: This update upgrades the curl tool in Windows to version 8.13.0 to help protect against potential security risks, including unauthorized access to data or service disruptions.

- **[Microsoft RPC Netlogon protocol]** Fixed: This update includes a security hardening change to the Microsoft RPC Netlogon protocol. This change improves security by tightening access checks for a set of remote procedure call (RPC) requests. After this update is installed, Active Directory domain controllers will no longer allow anonymous clients to invoke some RPC requests through the Netlogon RPC server. These requests are typically related to domain controller location. Certain file and print service software can be affected, including Samba. If your organization uses Samba, please refer to the [Samba release notes](https://www.samba.org/samba/history/samba-4.22.3.html).

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [July 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Jul).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5062570.](https://go.microsoft.com/fwlink/?linkid=2326815).


# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2507 security updates associated with OS build **26100.4652**.

### Announcements and messages

This section provides key notifications related to this release, including announcements, change logs, and end-of-support notices.

#### Windows Secure Boot certificate expiration

> [!Important]
> The Azure Local product team is aware of the upcoming expiration of the boot certificates of Windows devices and is actively working with solution OEM partners to deliver a managed update. Upcoming solution updates will initiate the mitigation process to address this scenario.

### Improvements

This security update includes quality improvements. Here is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Graphics]** Fixed: This issue occurs only if the June 2025 non-security update (KB5060829) is installed. The cursor might shift out of place after pressing **ALT+Tab** to switch away from certain games running in full screen exclusive mode, when the game resolution doesn't match the desktop resolution.

- **[Multimedia]** Fixed: This update addresses an issue where notification sounds didn't play. Affected sounds included those for on-screen alerts, volume adjustments, and sign-in.

- **[Windows Firewall]** Fixed: This update addresses an issue found in Event Viewer as Event 2042 for Windows Firewall with Advanced Security. The event appears as "Config Read Failed" with the message "More data is available." For more information about this issue, see "Error events are logged for Windows Firewall" in the Windows Health Dashboard.

### Known issues

The following are known issues with this update:

#### Azure Local VM with Trusted Launch disabled

**Symptom**

A small subset of Generation 2 Azure Virtual Machines (VMs) with Trusted Launch disabled and Virtualization-Based Security (VBS) enforced via registry key might be unable to boot after installing this update.

To check if your virtual machine might be impacted:

1. Check if your VM is created as "Standard".

1. Check if VBS is enabled. Open **System Information** (msinfo32.exe) and confirm that Virtualization-based security is running and that the Hyper-V role is not installed on the VM.

**Workaround**

The workaround is addressed in [KB5064489](https://support.microsoft.com/topic/july-13-2025-kb5064489-os-build-26100-4656-out-of-band-14a82ab2-100f-4dd4-8141-f490ec90c8f4).

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [July 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Jul).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5062553.](https://go.microsoft.com/fwlink/?linkid=2326816).

---

## June OS security updates (KB5060118 and KB5060842) for Azure Local

For the 2506 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5060118 | 25398.1665 | June 10, 2025 |
| KB5060842 | 26100.4349 | June 10, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2506 security updates associated with OS build **25398.1665**.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Graphics]** Fixed: An issue where some characters appear wider than standard characters, and the sample paragraph in the font preview section doesn't display correctly.

- **[Memory leak]** Fixed: This update addresses an issue in the Input Service that causes increased memory usage, potentially impacting performance in multi-user, multilingual, and remote desktop environments.

- **[Windows Hello]** Fixed: This update addresses an issue that prevents users from signing in with self-signed certificates when using Windows Hello for Business with the Key Trust model.​​​​​​​

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [June 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Jun).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5060118](https://go.microsoft.com/fwlink/?linkid=2323858).

# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2506 security updates associated with OS build **26100.4349**.

### Improvements

This security update includes quality improvements. Here is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[System Restore]** After installing the June 2025 Windows security update, Azure Local, version 24H2 retains system restore points for up to 60 days. To apply a restore point, select **Open System Restore**. Restore points older than 60 days aren't available. This 60-day limit also applies to later releases of Azure Local, version 24H2.

- **[Windows Hello]** Fixed: This update addresses an issue that prevents users from signing in with self-signed certificates when using Windows Hello for Business with the Key Trust model.​​​​​​​

### Known issues

### Noto fonts

**Symptoms**

There are reports of blurry or unclear CJK (Chinese, Japanese, Korean) text when displayed at 96 DPI (100% scaling) in Chromium-based browsers such as Microsoft Edge and Google Chrome. The March 2025 Preview Update introduced Noto fonts in collaboration with Google, for CJK languages as fallbacks to improve text rendering when websites or apps don't specify appropriate fonts. The issue is due to limited pixel density at 96 DPI, which can reduce the clarity and alignment of CJK characters. Increasing the display scaling improves clarity by enhancing text rendering.

**Resolution**

As a temporary workaround, increase your display scaling to 125% or 150% to improve text clarity. For more information, see Change your screen resolution and layout in Windows.

We're investigating this issue and will provide more information when it's available.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [June 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Jun).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5060842](https://go.microsoft.com/fwlink/?linkid=2323769).

---

## May OS security updates (KB5058384 and KB5058411) for Azure Local

For the 2505 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5058384 | 25398.1611 | May 13, 2025 |
| KB5058411 | 26100.4061 | May 13, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2505 security updates associated with OS build **25398.1611**.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Graphics]** Fixed: This update addresses an issue where users are unable to export or generate PDF or XLSX format reports with charts.

- **[Graphics kernel]** Fixed: This update addresses an issue that affects users trying to start a new console session after closing the previous one, where the new session doesn't start successfully.

- **[Windows Kernel Vulnerable Driver Blocklist file (DriverSiPolicy.p7b)]** This update adds to the list of drivers that are at risk for Bring Your Own Vulnerable Driver (BYOVD) attacks.

- **[Azure Virtual Network]** Fixed: You can turn off the network interface card (NIC) symmetry check feature with the following registry keys:

    - Registry key: **SYSTEM\CurrentControlSet\Services\NetworkAtc\\**

    - Registry value: **NicSymmetryCheckEnabled**

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [May 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-May).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

> [!NOTE]
> This LCU includes an update for AI components in the Microsoft Update Catalog. Even though the AI component updates are included in this LCU, the AI components are only applicable to Windows Copilot+ PCs and won't install on Windows PC or Windows Server.

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5058384](https://go.microsoft.com/fwlink/?linkid=2320746).

# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2505 security updates associated with OS build **26100.4061**.

### Improvements

This security update includes quality improvements. Here is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Audio]** Fixed: This update addresses an issue where the audio from your microphone might mute unexpectedly.

- **[Eye controller]** Fixed: The eye controller app doesn't launch.

### AI components

The following AI components have been updated with this release:

| AI Component | Version |
| -- | -- |
| Image Search | 1.7.824.0 |
| Content Extraction | 1.7.824.0 |
| Semantic Analysis | 1.7.824.0 |

### Known issues

Microsoft is not currently aware of any issues with this update.​​​​​

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [May 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-May).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5058411](https://go.microsoft.com/fwlink/?linkid=2320918).

---

## April OS security updates (KB5055527 and KB5055523) for Azure Local

For the 2504 release of Azure Local, Microsoft released two security updates, each corresponding to a specific OS build. The following table provides the details of these security updates, including their associated OS builds and release dates.

| Security update | OS build | Release date |
|--|--|--|
| KB5055527 | 25398.1551 | April 12, 2025 |
| KB5055523 | 26100.3775 | April 12, 2025 |

# [OS build 25398.xxxx](#tab/os-build-25398-xxxx)

This section provides the 2504 security updates associated with OS build **25398.1551**.

### Improvements

This security update includes quality improvements. Here is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Daylight saving time (DST)]** Update for the Aysen region in Chile to support the government DST change order in 2025. For more info about DST changes, see the [Daylight Saving Time & Time Zone Blog](https://techcommunity.microsoft.com/category/windows/blog/dstblog).

### Known issues

The following is a known issue with this update.

**Symptom**

Devices that have certain Citrix components installed might be unable to complete installation of the January 2025 Windows security update.
 
Affected devices might initially download and apply the January 2025 Windows security update correctly, such as via the Windows Update page in Settings. However, when restarting the device to complete the update installation, an error message with text similar to "*Something didn't go as planned. No need to worry – undoing changes*" appears. The device then reverts to the Windows updates previously present on the device. 
 
This issue likely affects a limited number of organizations as version 2411 of the SRA application is a new version. Home users aren't expected to be affected by this issue.

**Workaround**

The issue has been resolved in Citrix Session Recording Agent version 2503, released on April 28, 2025, and newer versions.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [April 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Apr).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5055527](https://go.microsoft.com/fwlink/?linkid=2313660).

# [OS build 26100.xxxx](#tab/os-build-26100-xxxx)

This section provides the 2504 security updates associated with OS build **26100.3775**.

### Improvements

This security update includes quality improvements. Here is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Authentication]** This update addresses an issue affecting machine password rotation in the Identity Update Manager certificate/Pre-Bootstrapping Key Initialization path. This issue occurred particularly when Kerberos was used and Credential Guard was enabled, potentially causing user authentication problems. The feature **Machine Accounts in Credential Guard**, which is dependent on password rotation via Kerberos, is disabled until a permanent fix is made available.

- **[Daylight Saving Time (DST)]** This update is for the Aysén region in Chile to support the government DST change order in 2025. For more info about DST changes, see the [Daylight Saving Time & Time Zone Blog](https://techcommunity.microsoft.com/category/windows/blog/dstblog).

- **[PcaUiArm]** This update addresses an issue affecting the **PcaUiArmUpdate** feature, which results in unexpected behavior in specific scenarios.

### Known issues

This update has the following known issues:

**Symptom**

Devices that have certain Citrix components installed might be unable to complete installation of the January 2025 Windows security update.
 
Affected devices might initially download and apply the January 2025 Windows security update correctly, such as via the Windows Update page in Settings. However, when restarting the device to complete the update installation, an error message with text similar to *"Something didn't go as planned. No need to worry – undoing changes"* appears. The device will then revert to the Windows updates previously present on the device. 
 
This issue likely affects a limited number of organizations as version 2411 of the SRA application is a new version. Home users aren't expected to be affected by this issue. 

**Workaround**

The issue has been resolved in Citrix Session Recording Agent version 2503, released on April 28, 2025, and newer versions.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [April 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Apr).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5055523](https://go.microsoft.com/fwlink/?linkid=2313854).

---

## March OS security update (KB5053599) for Azure Local

This article describes the OS security update for Azure Local that was released on March 11, 2025 and applies to OS build 25398.1486.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Daylight saving time (DST)]** This update supports (DST) changes in Paraguay.

- **[Open Secure Shell (OpenSSH) (known issue)]** Fixed: The service fails to start, which stops SSH connections. There's no detailed logging, and you must run the sshd.exe process manually.

- **[GB18030-2022]** This update adds support for this amendment.

- **[Azure Virtual Network]** Fixed: You can turn off the virtual network metering feature with the following registry key:

    **HKLM\CurrentControlSet\Services\NcHostAgent\Parameters\Plugins\Vnet**

    Registry value:  **MeteringDisabled (DWORD type)**

    Data to be set: 1

### Known issues

The following is a known issue with this update.

**Symptom**

Devices that have certain Citrix components installed might be unable to complete installation of the January 2025 Windows security update.
 
Affected devices might initially download and apply the January 2025 Windows security update correctly, such as via the Windows Update page in Settings. However, when restarting the device to complete the update installation, an error message with text similar to "*Something didn't go as planned. No need to worry – undoing changes*" appears. The device will then revert to the Windows updates previously present on the device. 
 
This issue likely affects a limited number of organizations as version 2411 of the SRA application is a new version. Home users are not expected to be affected by this issue. 

**Workaround**

The issue has been resolved in Citrix Session Recording Agent version 2503, released on April 28, 2025, and newer versions.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [March 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Mar).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5053599](https://go.microsoft.com/fwlink/?linkid=2309855).

## February OS security update (KB5051980) for Azure Local

This article describes the OS security update for Azure Local that was released on February 11, 2025 and applies to OS build 25398.1425.

### Improvements

This security update includes quality improvements. Below is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Cluster stability]** Fixed: Many machines within the same system suddenly shut down. The network is less available, and latency rises.

- **[Task Manager]** Fixed: The CPU index number might be wrong when you set process affinity. This occurs on servers that have two or more non-uniform memory access (NUMA) nodes.

- **[GB18030-2022]** This update adds support for this amendment.

- **[Memory leak]** Fixed: Leaks occur when predictive input ideas show.

- **[Windows Kernel Vulnerable Driver Blocklist file (DriverSiPolicy.p7b)]** This update adds to the list of drivers that are at risk for Bring Your Own Vulnerable Driver (BYOVD) attacks.

- **[Virtual machine (VM) storage pool]** Fixed: Some operations that rely on a storage pool stop working. This issue occurs because the virtual machine (VM) can't reclaim disk space to do tasks such as load balancing.

- **[USB cameras]** Fixed: Your device does not recognize the camera is on. This issue occurs after you install the January 2025 security update.

- **Digital/Analog converter (DAC)** Fixed: You might experience issues with USB audio devices. This is more likely when you use a DAC audio driver based on [USB 1.0](/windows-hardware/drivers/audio/usb-audio-class-system-driver--usbaudio-sys-). USB audio devices might stop working, which stops playback.

### Known issues

The following is a known issue with this update.

**Symptom**

Following the installation of the October 2024 security update, some customers report that the OpenSSH (Open Secure Shell) service fails to start, preventing SSH connections. The service fails with no detailed logging, and manual intervention is required to run the sshd.exe process.

This issue affects enterprise, IoT, and education customers, with a limited number of devices impacted. Microsoft is investigating whether consumer customers who use Home or Pro editions of Windows are also affected.

**Workaround**

You can temporarily resolve this issue by updating permissions (ACLs) on the affected directories. Follow these steps:

1. Open PowerShell as an administrator.

1. Update the permissions for *C:\ProgramData\ssh* and *C:\ProgramData\ssh\logs* to allow full control for **System** and the **Administrators** group, while allowing read access for **Authenticated Users**. You can restrict read access to specific users or groups by modifying the permissions string if needed.

1. Use the following commands to update the permissions:

    ```azurecli
    $directoryPath = "C:\ProgramData\ssh" $acl = Get-Acl -Path $directoryPath $sddlString = "O:BAD:PAI(A;OICI;FA;;;SY)(A;OICI;FA;;;BA)(A;OICI;0x1200a9;;;AU)" $securityDescriptor = New-Object System.Security.AccessControl.RawSecurityDescriptor $sddlString $acl.SetSecurityDescriptorSddlForm($securityDescriptor.GetSddlForm("All")) Set-Acl -Path $directoryPath -AclObject $acl
    ```

1. Repeat the above steps for *C:\ProgramData\ssh\logs*.

Microsoft is actively investigating the issue and will provide a resolution in an upcoming Windows update. Further communications will be provided when a resolution or addition is available.

### To install

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [February 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Feb).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB 5051980](https://go.microsoft.com/fwlink/?linkid=2303533).

## January OS security update (KB5049984) for Azure Local

This article describes the OS security update for Azure Local that was released on January 14, 2025 and applies to OS build 25398.1369.

### Improvements

This security update includes quality improvements. Here is a summary of the key issues that this update addresses when you install this KB. If there are new features, it lists them as well. The bold text within the brackets indicates the item or area of the change.

- **[Virtual machine (VM) Fixed]**: A Windows guest machine fails to start up. This occurs when you turn on nested virtualization on a host that supports Advanced Vector Extensions 10 (AVX10).

- **[Windows Kernel Vulnerable Driver Blocklist file (DriverSiPolicy.p7b)]**: This update adds to the list of drivers that are at risk for Bring Your Own Vulnerable Driver (BYOVD) attacks.

- **[Win32_NetworkAdapter and Win32_NetworkAdapterConfiguration Fixed]**: You can't retrieve LAN over USB details on a certain platform. This occurs when you install two drivers on a device, and one of them has a different class ID. If you still have this issue after you install this update, run the commands below with administrative rights.
    - `pnputil /remove-device <Instance ID>`
    - `pnputil /scan-device`

### Known issues

Microsoft is not currently aware of any issues with this update.

### To install this update

Microsoft now combines the latest servicing stack update (SSU) for your operating system with the latest cumulative update (LCU). For general information about SSUs, see [Servicing stack updates](/windows/deployment/update/servicing-stack-updates) and [Servicing Stack Updates (SSU): Frequently Asked Questions](https://support.microsoft.com/topic/servicing-stack-updates-ssu-frequently-asked-questions-06b62771-1cb0-368c-09cf-87c4efc4f2fe).

For more information about security vulnerabilities addressed by this update, see the [Security Update Guide](https://portal.msrc.microsoft.com/security-guidance) and the [January 2025 Security Updates](https://msrc.microsoft.com/update-guide/releaseNote/2025-Jan).

To install the LCU on your Azure Local instance, see [Update Azure Stack Local instances](../update/about-updates-23h2.md).

### File list

For a list of the files that are provided in this update, download the file information for [Cumulative update KB5049984](https://go.microsoft.com/fwlink/?linkid=2300815).

::: moniker-end

## Next steps

- [Install updates via PowerShell](../update/update-via-powershell-23h2.md) for Azure Local.
- [Install updates via Azure Update Manager in Azure portal](../update/azure-update-manager-23h2.md) for Azure Local.
- For more information about previous releases, see [Security updates for Azure Local 23xx releases](../previous-releases/security-update-23.md) and [Security updates for Azure Local 24xx releases](../previous-releases/security-update-24.md).