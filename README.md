# Enterprise IT Support Home Lab

**Hands-on IT Support home lab covering service desk operations, Windows troubleshooting, Active Directory, Microsoft 365 and Intune.**

A simulated enterprise environment for practising real-world IT support tasks.

**Windows Server · Windows 11 · Active Directory · Entra ID · Microsoft 365 · Intune · Jira Service Management · VMware Workstation**

[**Scenario index (all recorded work)**](docs/SCENARIO-REGISTER.md) · [**Evidence guide**](docs/EVIDENCE-GUIDE.md) · [**Medium write-ups**](docs/MEDIUM-ARTICLES.md) · [**Known limitations**](docs/VALIDATION.md)

---

## 01 — Project objective

I created this home lab to practise real L1/L2 service desk workflows: receiving a ticket, reproducing the issue, investigating the cause, applying a controlled fix, verifying the outcome and documenting the result.

**Project scope:** 23 Jira work-item IDs and a separate Win32 application-deployment exercise, across **24 recorded practical work items**. The project roadmap reached **Scenario 28**; this is not a claim that 28 separate scenarios were completed. I collected 203 screenshots as working evidence and selected a smaller public-facing set.

## 02 — Tools used

| Domain | Technologies |
| --- | --- |
| Ticketing / ITSM | Jira Service Management, queues, SLAs, incident / problem / change records |
| Windows & identity | Windows Server, AD DS, DNS, DHCP, GPO, NTFS permissions |
| Microsoft cloud | Microsoft Entra ID, Microsoft 365, Exchange Online, OneDrive / SharePoint |
| Endpoint administration | Microsoft Intune, BitLocker, application deployment, Windows Update |
| Network & remote support | WireGuard VPN, RDP, Quick Assist, Event Viewer, PowerShell |
| Lab infrastructure | VMware Workstation and Windows test VMs; Excel asset register (AST-001) |

## 03 — How I built it

```mermaid
flowchart TB
    J[Jira Service Management<br/>Requests · Incidents · SLAs]
    subgraph LAB[Local VMware test environment]
       DC[DC01<br/>Active Directory · DNS · DHCP · GPO]
       WS[Windows test endpoints<br/>SOC-WS01 · IT-LT02]
       DC <-->|domain and network exercises| WS
    end
    subgraph CLOUD[Microsoft 365 cloud lab]
       EN[Microsoft Entra ID]
       MS[Microsoft 365<br/>Exchange · OneDrive · SharePoint]
       IN[Microsoft Intune<br/>Compliance · Apps · BitLocker]
       EN --- MS
       EN --- IN
    end
    WS -.->|cloud-joined test cases| EN
    IN -.->|endpoint policies| WS
    J -.->|documented service requests| LAB
    J -.->|documented support cases| CLOUD
```

*Architecture boundary: the local Active Directory domain and Microsoft cloud tenant were used for separate exercises. Hybrid Entra Connect synchronisation was not implemented.*

**Workflow:** Jira request → investigate → configure / remediate → verify → evidence → ticket update. [Browse the full scenario index](docs/SCENARIO-REGISTER.md).

## 04 — Issues and lessons learned

### BitLocker — resolved

**Issue:** Encryption initially failed on a lab workstation. Windows Event ID 853 led to a boot-media investigation. After disconnecting the attached bootable ISO, I verified BitLocker protection and the Intune encryption report.

[Investigative screenshot](evidence/166c-bitlocker-event-853-root-cause.png) · [Verified encryption evidence](evidence/169-intune-device-encryption-status-report.png)

### Windows Autopilot — partially completed

**Issue:** Autopilot device registration, deployment-profile assignment, automatic naming and Entra join succeeded, but Intune MDM enrollment did not complete. I corrected an MDM user-scope exclusion; later manual enrollment returned `0x80180024`. Further remediation was deferred.

[Autopilot assignment evidence](evidence/181-intune-autopilot-profile-assigned.png) · [Scope and outcome notes](docs/VALIDATION.md)

### Teams / ITIL — limitations documented

Teams functionality was restored through an Edge workaround, while the Chrome-specific fault and related problem / change records remained unresolved in the latest evidence. I did not represent those records as closed.

## 05 — Screenshots and results

The images below are **selected evidence**, not a complete 203-image gallery. Click an image to open its original full-frame view.

### Jira service desk — request intake

[![Jira onboarding request](evidence/08-jira-employee-onboarding-request.png)](evidence/08-jira-employee-onboarding-request.png)

*Evidence: the employee onboarding service request and its ticket details.*

### Network troubleshooting — DNS recovery

[![DNS resolution and HTTP connectivity verification](evidence/59-dns-resolution-and-http-connectivity-success.png)](evidence/59-dns-resolution-and-http-connectivity-success.png)

*Evidence: DNS and HTTP connectivity after troubleshooting; the accompanying ticket records the incident lifecycle.*

### Intune — Win32 app deployment

[![Intune required app installation report](evidence/155-intune-successful-application-deployment-report.png)](evidence/155-intune-successful-application-deployment-report.png)

*Evidence: Intune device-installation status for the 7-Zip deployment.*

### BitLocker — verified encryption

[![Intune encryption status](evidence/169-intune-device-encryption-status-report.png)](evidence/169-intune-device-encryption-status-report.png)

*Evidence: encryption report for the managed lab endpoint; not proof of every possible recovery workflow.*

### Offboarding — cloud account administration

[![Entra user disabled](evidence/187-entra-offboarding-account-disabled.png)](evidence/187-entra-offboarding-account-disabled.png)

*Evidence: Entra account disablement. An interactive blocked-login test was not completed.*

[**See evidence descriptions and additional screenshots**](docs/EVIDENCE-GUIDE.md)

---

## Explore all practical scenarios

The full [**scenario register**](docs/SCENARIO-REGISTER.md) covers the work from onboarding and asset tracking to AD, networking, Microsoft 365, Intune, BitLocker, Autopilot and cloud offboarding. It preserves the difference between *scenario numbers*, *Jira IDs* and *verified outcomes*.

## Read the detailed Medium write-ups
### Published Articles
- [01 — Service Desk & Employee Lifecycle](https://medium.com/@shamin.islam.professional/from-onboarding-to-offboarding-building-an-it-service-desk-home-lab-4a8e52fffde4?postPublishedType=initial)
- [02 — Active Directory & Identity Management](https://medium.com/@shamin.islam.professional/five-hands-on-identity-support-cases-active-directory-group-policy-and-entra-id-84d284ea2803?postPublishedType=initial)
- [03 — Windows Desktop & Networking](https://medium.com/@shamin.islam.professional/six-hands-on-windows-and-network-support-cases-dns-dhcp-vpn-rdp-and-more-da3370b3d199)
- [04 — Microsoft 365 Administration](https://medium.com/@shamin.islam.professional/four-hands-on-microsoft-365-support-cases-exchange-teams-onedrive-and-sharepoint-517285b0eddd?postPublishedType=initial)
-  [05 — Microsoft Intune & Endpoint Security](https://medium.com/@shamin.islam.professional/four-hands-on-microsoft-intune-labs-7-zip-windows-update-bitlocker-and-autopilot-797f8bf491ad?postPublishedType=repub)





[**Medium article index and link instructions**](docs/MEDIUM-ARTICLES.md)

---

