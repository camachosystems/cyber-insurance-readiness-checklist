# Underwriting Evidence Packet

**Organization:** [Organization Name]
**Prepared by:** [MSP or IT Team Name]
**Prepared for:** [Insurer / Broker Name]
**Policy renewal date:** [YYYY-MM-DD]
**Packet date:** [YYYY-MM-DD]
**Packet version:** [1.0]

> Designed to help teams organize operational evidence for underwriting reviews. Attach this packet alongside the completed renewal application.

---

## 1. Organization Overview

| Item | Details |
| --- | --- |
| Industry | [Industry] |
| Number of employees | [Number] |
| Number of locations | [Number] |
| IT managed by | [Internal IT / MSP name] |
| Primary email and identity platform | [Platform] |
| Endpoint protection platform | [Platform] |
| Backup platform | [Platform] |
| Last vulnerability scan date | [YYYY-MM-DD] |

**Summary for the underwriter:** [Two or three sentences describing the security program and the main improvements since the last renewal.]

---

## 2. Readiness Summary

| Domain | Controls | Met | Partially Met | In Progress | Not Met | Not Applicable |
| --- | --- | --- | --- | --- | --- | --- |
| Identity & MFA | 4 | [#] | [#] | [#] | [#] | [#] |
| Vulnerability Scanning & Patch SLAs | 5 | [#] | [#] | [#] | [#] | [#] |
| Endpoint Detection & Response | 4 | [#] | [#] | [#] | [#] | [#] |
| Immutable & Tested Backups | 5 | [#] | [#] | [#] | [#] | [#] |
| Email Authentication (SPF/DKIM/DMARC) | 5 | [#] | [#] | [#] | [#] | [#] |
| Privileged Access & Admin Separation | 4 | [#] | [#] | [#] | [#] | [#] |
| Network Segmentation & Remote Access | 3 | [#] | [#] | [#] | [#] | [#] |
| Logging, Alerting & Incident Response | 4 | [#] | [#] | [#] | [#] | [#] |
| End-of-Life Systems & Vendor Access | 2 | [#] | [#] | [#] | [#] | [#] |
| **Total** | **36** | **[#]** | **[#]** | **[#]** | **[#]** | **[#]** |

---

## 3. Control Details by Domain

### 3.1 Identity & MFA

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-01 | Is multi-factor authentication enforced for all users of email and collaboration accounts? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-02 | Is multi-factor authentication required for all remote access, including VPN, remote desktop gateways, and remote support tools? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-03 | Is multi-factor authentication required for all privileged and administrator accounts? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-04 | Are accounts disabled or removed promptly when employees or contractors leave? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.2 Vulnerability Scanning & Patch SLAs

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-05 | Are vulnerability scans run on a regular schedule across internal systems and the external perimeter? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-06 | Are remediation timeframes defined by severity, for example critical findings within a set number of days? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-07 | Are critical and high vulnerabilities remediated within those timeframes and confirmed by retest? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-08 | Are operating system and third-party application patches applied on a regular schedule? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-09 | Are internet-facing systems and devices, such as firewalls, VPN appliances, and web servers, kept up to date? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.3 Endpoint Detection & Response

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-10 | Is endpoint detection and response (EDR) deployed on all servers and workstations? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-11 | Is EDR monitored around the clock, and who responds to alerts? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-12 | Is tamper protection enabled so endpoint protection cannot be disabled by users or attackers? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-13 | Are endpoint agents kept healthy and up to date? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.4 Immutable & Tested Backups

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-14 | Are all critical systems and data backed up on a regular schedule? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-15 | Are backups immutable, offline, or otherwise protected from deletion or encryption? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-16 | Is at least one backup copy stored separately from the production environment? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-17 | Are restores tested regularly, and when was the last successful restore test? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-18 | Are backup systems protected with separate credentials and multi-factor authentication? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.5 Email Authentication (SPF/DKIM/DMARC)

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-19 | Is an SPF record published that lists every service authorized to send email for the domain? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-20 | Is DKIM signing enabled for outbound email? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-21 | Is a DMARC record published, and what policy does it enforce? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-22 | Are email filtering controls in place for phishing, malware, and impersonation? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-23 | Do employees receive security awareness training, including phishing awareness? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.6 Privileged Access & Admin Separation

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-24 | Do administrators use separate admin accounts that are different from their everyday user accounts? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-25 | Are privileged accounts reviewed regularly and limited to people who need them? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-26 | Are local administrator rights removed from standard users on workstations? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-27 | Are administrative credentials stored in a password manager or vault? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.7 Network Segmentation & Remote Access

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-28 | Is remote desktop (RDP) blocked from direct exposure to the internet? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-29 | Is the network segmented so that critical systems, backups, and user devices are separated? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-30 | Are firewall rules reviewed regularly to remove unused or overly broad access? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.8 Logging, Alerting & Incident Response

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-31 | Are security logs collected centrally and retained for a defined period? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-32 | Are alerts configured for critical security events, and are they reviewed? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-33 | Is there a written incident response plan with defined roles and contacts? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-34 | Has the incident response plan been tested, for example with a tabletop exercise? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

### 3.9 End-of-Life Systems & Vendor Access

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-35 | Are end-of-life operating systems and software identified, with a replacement plan or compensating controls? | [Status] | [Artifact name] | [YYYY-MM-DD] |
| CIR-36 | Is third-party and vendor remote access controlled, logged, and protected with multi-factor authentication? | [Status] | [Artifact name] | [YYYY-MM-DD] |

**Notes for the underwriter:** [Context, improvements, or planned work for this domain.]

---

## 4. Improvements Since the Last Renewal

| Improvement | Completed | Evidence |
| --- | --- | --- |
| [Improvement] | [YYYY-MM-DD] | [Artifact name] |
| [Improvement] | [YYYY-MM-DD] | [Artifact name] |

---

## 5. Open Items and Remediation Plan

| Control ID | Gap | Planned Action | Owner | Target Date |
| --- | --- | --- | --- | --- |
| [CIR-XX] | [Description] | [Action] | [Owner Name] | [YYYY-MM-DD] |

---

## 6. Evidence Index

| Artifact | Related Controls | Date | Location |
| --- | --- | --- | --- |
| [Artifact name] | [CIR-XX] | [YYYY-MM-DD] | [Link or folder] |

---

## 7. Review and Sign-Off

| Role | Name | Date |
| --- | --- | --- |
| Prepared by (MSP / IT) | [Name] | [YYYY-MM-DD] |
| Reviewed by (Organization leadership) | [Name] | [YYYY-MM-DD] |

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Part of the [Cyber Insurance Readiness Checklist](./README.md).</sub>
