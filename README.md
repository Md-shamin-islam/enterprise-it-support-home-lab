
# Enterprise IT Support Home Lab

**Hands-on L1/L2 IT Support portfolio covering Active Directory, Windows troubleshooting, Microsoft 365, Intune, networking and Jira Service Management.**

A simulated enterprise environment built to practise common service desk tasks, troubleshoot technical issues and document verified outcomes.

**Technologies:** Windows Server · Windows 11 · Active Directory · Entra ID · Microsoft 365 · Intune · Jira Service Management · VMware Workstation

[Scenario Register](docs/SCENARIO-REGISTER.md) · [Evidence Guide](docs/EVIDENCE-GUIDE.md) · [Medium Articles](docs/MEDIUM-ARTICLES.md) · [Known Limitations](docs/VALIDATION.md)

---

## 01 — Project Overview

I built this home lab to develop practical L1/L2 IT Support skills using enterprise-style tools and troubleshooting workflows.

The portfolio documents 24 practical work items across Jira Service Management, Active Directory, Windows troubleshooting, networking, Microsoft 365 and Intune. Completed, partial and unresolved work is identified in the scenario register.

My troubleshooting workflow:

**Ticket → Investigation → Troubleshooting → Resolution or Workaround → Verification → Documentation**

The project includes configuration evidence, screenshots, documented technical limitations and five detailed Medium articles.

## 02 — Published Technical Articles

The following articles document my practical work, investigations, configurations and results.

| Part | Technical Area | Article |
|---|---|---|
| 01 | Service Desk & Employee Lifecycle | [Read article](https://medium.com/@shamin.islam.professional/from-onboarding-to-offboarding-building-an-it-service-desk-home-lab-4a8e52fffde4) |
| 02 | Active Directory & Identity Management | [Read article](https://medium.com/@shamin.islam.professional/five-hands-on-identity-support-cases-active-directory-group-policy-and-entra-id-84d284ea2803) |
| 03 | Windows Desktop & Networking | [Read article](https://medium.com/@shamin.islam.professional/six-hands-on-windows-and-network-support-cases-dns-dhcp-vpn-rdp-and-more-da3370b3d199) |
| 04 | Microsoft 365 Administration | [Read article](https://medium.com/@shamin.islam.professional/four-hands-on-microsoft-365-support-cases-exchange-teams-onedrive-and-sharepoint-517285b0eddd) |
| 05 | Microsoft Intune & Endpoint Security | [Read article](https://medium.com/@shamin.islam.professional/four-hands-on-microsoft-intune-labs-7-zip-windows-update-bitlocker-and-autopilot-797f8bf491ad) |

[View detailed article index](docs/MEDIUM-ARTICLES.md)

## 03 — Tools and Technologies

| Area | Technologies and Skills |
|---|---|
| Service Desk / ITSM | Jira Service Management, tickets, SLAs, incident, problem and change management |
| Windows Administration | Windows Server, Windows 11, Event Viewer, PowerShell, troubleshooting |
| Active Directory | AD DS, DNS, DHCP, Group Policy, user and group administration, NTFS permissions |
| Microsoft 365 | Exchange Online, Outlook, Teams, OneDrive, SharePoint |
| Identity and Access | Microsoft Entra ID, MFA, SSPR, user access management |
| Endpoint Management | Microsoft Intune, Win32 application deployment, Windows Update, BitLocker, Autopilot |
| Networking and Remote Support | TCP/IP, DNS, DHCP, WireGuard VPN, RDP, Quick Assist |
| Lab Infrastructure | VMware Workstation, Windows virtual machines, Excel asset register |

## 04 — Lab Architecture

```mermaid
flowchart TB
    J[Jira Service Management<br/>Requests · Incidents · SLAs]

    subgraph LAB[Local VMware Lab]
        DC[DC01<br/>AD DS · DNS · DHCP · GPO]
        WS[Windows Endpoints<br/>SOC-WS01 · IT-LT02]
        DC <-->|Domain and network labs| WS
    end

    subgraph CLOUD[Microsoft 365 Cloud Lab]
        EN[Microsoft Entra ID]
        MS[Exchange · OneDrive · SharePoint]
        IN[Microsoft Intune<br/>Apps · Compliance · BitLocker]
        EN --- MS
        EN --- IN
    end

    WS -.->|Cloud device exercises| EN
    IN -.->|Endpoint management| WS
    J -.->|Support tickets| LAB
    J -.->|Support tickets| CLOUD
```

**Architecture note:** Local Active Directory and Microsoft Entra ID were used for separate exercises. Hybrid identity synchronisation using Entra Connect was not implemented.

## 05 — Troubleshooting and Lessons Learned

### BitLocker Encryption — Resolved

**Issue:** BitLocker encryption initially failed on a VMware Windows workstation.

**Investigation:** Windows BitLocker-API Event ID 853 identified attached bootable media.

**Resolution:** Disconnected the bootable ISO from the VMware virtual CD/DVD drive and retried encryption.

**Verification:** Confirmed BitLocker protection and reviewed Intune device encryption reporting.

[View troubleshooting evidence](evidence/166c-bitlocker-event-853-root-cause.png)

### Windows Autopilot — Partially Completed

**Goal:** Register and provision a Windows workstation using an Autopilot deployment profile.

**Successful:** Device registration, dynamic group membership, profile assignment, device naming and Microsoft Entra join.

**Unresolved:** Intune MDM enrollment did not complete. A later manual enrollment attempt returned error `0x80180024`.

**Lesson:** Autopilot registration, Entra joining and Intune MDM enrollment require separate verification.

[View Autopilot assignment](evidence/181-intune-autopilot-profile-assigned.png)

### Microsoft Teams — Workaround Applied

**Issue:** Teams camera functionality failed in Chrome.

**Workaround:** Camera, microphone, speaker and network checks succeeded using Microsoft Edge.

**Limitation:** The original Chrome-specific issue and related problem/change records remained unresolved in the recorded evidence.

[View verification and limitations](docs/VALIDATION.md)

## 06 — Selected Technical Evidence

These screenshots represent selected results from the lab. Additional evidence and detailed troubleshooting explanations are available in the linked Medium articles.

| Jira Service Desk — Onboarding | DNS & Network Troubleshooting |
|---|---|
| [![Jira onboarding request](evidence/08-jira-employee-onboarding-request.png)](evidence/08-jira-employee-onboarding-request.png) | [![DNS connectivity verification](evidence/59-dns-resolution-and-http-connectivity-success.png)](evidence/59-dns-resolution-and-http-connectivity-success.png) |
| Employee onboarding request | DNS resolution and HTTP connectivity verified |

| Intune — Application Deployment | BitLocker — Encryption Verification |
|---|---|
| [![Intune deployment report](evidence/155-intune-successful-application-deployment-report.png)](evidence/155-intune-successful-application-deployment-report.png) | [![BitLocker encryption report](evidence/169-intune-device-encryption-status-report.png)](evidence/169-intune-device-encryption-status-report.png) |
| Successful 7-Zip deployment report | Intune device encryption status |

[View additional screenshots and evidence descriptions](docs/EVIDENCE-GUIDE.md)

## 07 — Documentation

- [Scenario Register](docs/SCENARIO-REGISTER.md) — Recorded tasks, Jira IDs and outcomes.
- [Evidence Guide](docs/EVIDENCE-GUIDE.md) — Selected technical screenshots and explanations.
- [Verification and Limitations](docs/VALIDATION.md) — Incomplete exercises and testing boundaries.
- [Medium Articles](docs/MEDIUM-ARTICLES.md) — Detailed technical walkthroughs.

---

**Project Focus:** Enterprise IT Support · Service Desk · Windows Administration · Identity Management · Microsoft 365 · Endpoint Security
