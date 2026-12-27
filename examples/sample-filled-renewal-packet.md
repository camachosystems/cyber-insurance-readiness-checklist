# Underwriting Evidence Packet (Sample)

> **Sample document.** This is a completed example for a fictional organization, Harborview Family Clinic, created to show what a finished renewal packet looks like. All names, dates, and figures are illustrative.

**Organization:** Harborview Family Clinic
**Prepared by:** Northgate IT Services (managed service provider)
**Prepared for:** Renewal broker
**Policy renewal date:** 2027-01-01
**Packet date:** 2026-11-30
**Packet version:** 1.0

> Designed to help teams organize operational evidence for underwriting reviews. Attach this packet alongside the completed renewal application.

---

## 1. Organization Overview

| Item | Details |
| --- | --- |
| Industry | Outpatient healthcare (family medicine) |
| Number of employees | 35 |
| Number of locations | 2 |
| IT managed by | Northgate IT Services (MSP) |
| Primary email and identity platform | Microsoft 365 Business Premium |
| Endpoint protection platform | Managed EDR with 24/7 monitoring |
| Backup platform | Image-based backup with immutable cloud repository |
| Last vulnerability scan date | 2026-11-12 |

**Summary for the underwriter:** Harborview Family Clinic runs a managed security program with quarterly vulnerability scanning, verified remediation, MFA on all accounts, and immutable, tested backups. Since the last renewal, the clinic added EDR with 24/7 monitoring, enabled DKIM signing, and completed its first incident response tabletop exercise.

---

## 2. Readiness Summary

| Domain | Controls | Met | Partially Met | In Progress | Not Met | Not Applicable |
| --- | --- | --- | --- | --- | --- | --- |
| Identity & MFA | 4 | 4 | 0 | 0 | 0 | 0 |
| Vulnerability Scanning & Patch SLAs | 5 | 4 | 1 | 0 | 0 | 0 |
| Endpoint Detection & Response | 4 | 4 | 0 | 0 | 0 | 0 |
| Immutable & Tested Backups | 5 | 5 | 0 | 0 | 0 | 0 |
| Email Authentication (SPF/DKIM/DMARC) | 5 | 4 | 0 | 1 | 0 | 0 |
| Privileged Access & Admin Separation | 4 | 4 | 0 | 0 | 0 | 0 |
| Network Segmentation & Remote Access | 3 | 2 | 1 | 0 | 0 | 0 |
| Logging, Alerting & Incident Response | 4 | 4 | 0 | 0 | 0 | 0 |
| End-of-Life Systems & Vendor Access | 2 | 1 | 1 | 0 | 0 | 0 |
| **Total** | **36** | **32** | **3** | **1** | **0** | **0** |

---

## 3. Control Details by Domain

### 3.1 Identity & MFA

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-01 | Is multi-factor authentication enforced for all users of email and collaboration accounts? | Met | M365 MFA policy and registration report | 2026-11-18 |
| CIR-02 | Is multi-factor authentication required for all remote access, including VPN, remote desktop gateways, and remote support tools? | Met | VPN MFA configuration export | 2026-11-18 |
| CIR-03 | Is multi-factor authentication required for all privileged and administrator accounts? | Met | Admin account MFA status list | 2026-11-18 |
| CIR-04 | Are accounts disabled or removed promptly when employees or contractors leave? | Met | Offboarding checklist and leaver sample | 2026-11-20 |

**Notes for the underwriter:** MFA is enforced for all 35 staff on email, VPN, and remote support, and for every administrator account. Two shared front-desk mailboxes are accessed only through licensed accounts that require MFA.

### 3.2 Vulnerability Scanning & Patch SLAs

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-05 | Are vulnerability scans run on a regular schedule across internal systems and the external perimeter? | Met | Q3 and Q4 internal and external scan reports | 2026-11-12 |
| CIR-06 | Are remediation timeframes defined by severity, for example critical findings within a set number of days? | Met | Vulnerability management policy v2.1 | 2026-10-02 |
| CIR-07 | Are critical and high vulnerabilities remediated within those timeframes and confirmed by retest? | Met | Critical and high retest report | 2026-11-24 |
| CIR-08 | Are operating system and third-party application patches applied on a regular schedule? | Partially Met | November patch compliance report | 2026-11-25 |
| CIR-09 | Are internet-facing systems and devices, such as firewalls, VPN appliances, and web servers, kept up to date? | Met | Firewall and VPN firmware inventory | 2026-11-19 |

**Notes for the underwriter:** Internal credentialed and external scans run quarterly. The policy sets 14 days for critical and 30 days for high findings, and the November retest confirmed all critical and high findings from the Q4 scan were resolved. Third-party application patching reached 94% compliance in November; the remaining devices are scheduled for the December maintenance window.

### 3.3 Endpoint Detection & Response

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-10 | Is endpoint detection and response (EDR) deployed on all servers and workstations? | Met | EDR coverage report (68 of 68 devices) | 2026-11-21 |
| CIR-11 | Is EDR monitored around the clock, and who responds to alerts? | Met | Managed detection service summary | 2026-11-21 |
| CIR-12 | Is tamper protection enabled so endpoint protection cannot be disabled by users or attackers? | Met | EDR tamper protection policy screenshot | 2026-11-21 |
| CIR-13 | Are endpoint agents kept healthy and up to date? | Met | EDR agent health report | 2026-11-21 |

**Notes for the underwriter:** EDR is deployed on all 52 workstations and 16 servers, with 24/7 monitoring by a managed detection provider and tamper protection enabled.

### 3.4 Immutable & Tested Backups

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-14 | Are all critical systems and data backed up on a regular schedule? | Met | Backup job list and 30-day success report | 2026-11-22 |
| CIR-15 | Are backups immutable, offline, or otherwise protected from deletion or encryption? | Met | Immutable repository settings export | 2026-11-22 |
| CIR-16 | Is at least one backup copy stored separately from the production environment? | Met | Backup architecture summary | 2026-11-22 |
| CIR-17 | Are restores tested regularly, and when was the last successful restore test? | Met | Restore test log, last test 2026-10-28 | 2026-10-28 |
| CIR-18 | Are backup systems protected with separate credentials and multi-factor authentication? | Met | Backup console access settings | 2026-11-22 |

**Notes for the underwriter:** Backups run nightly to an immutable repository with a 30-day lock, with a separate copy in offsite cloud storage. The most recent full restore test on 2026-10-28 restored the practice management server successfully.

### 3.5 Email Authentication (SPF/DKIM/DMARC)

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-19 | Is an SPF record published that lists every service authorized to send email for the domain? | Met | SPF record lookup | 2026-11-23 |
| CIR-20 | Is DKIM signing enabled for outbound email? | Met | DKIM signing status and selector lookup | 2026-11-23 |
| CIR-21 | Is a DMARC record published, and what policy does it enforce? | In Progress | DMARC record lookup (p=none) | 2026-11-23 |
| CIR-22 | Are email filtering controls in place for phishing, malware, and impersonation? | Met | Email security policy export | 2026-11-23 |
| CIR-23 | Do employees receive security awareness training, including phishing awareness? | Met | Training completion report (97%) | 2026-11-15 |

**Notes for the underwriter:** SPF and DKIM are in place and passing. DMARC is currently published with p=none while reports are reviewed; the move to p=quarantine is scheduled for 2027-01-15.

### 3.6 Privileged Access & Admin Separation

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-24 | Do administrators use separate admin accounts that are different from their everyday user accounts? | Met | Admin account inventory | 2026-11-20 |
| CIR-25 | Are privileged accounts reviewed regularly and limited to people who need them? | Met | Privileged access review, October 2026 | 2026-10-30 |
| CIR-26 | Are local administrator rights removed from standard users on workstations? | Met | Workstation local admin membership report | 2026-11-20 |
| CIR-27 | Are administrative credentials stored in a password manager or vault? | Met | Password manager deployment summary | 2026-11-20 |

**Notes for the underwriter:** Administrators use separate admin accounts, standard users do not have local admin rights, and privileged access was reviewed in October 2026.

### 3.7 Network Segmentation & Remote Access

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-28 | Is remote desktop (RDP) blocked from direct exposure to the internet? | Met | External scan showing no exposed RDP | 2026-11-12 |
| CIR-29 | Is the network segmented so that critical systems, backups, and user devices are separated? | Partially Met | Network diagram and VLAN plan | 2026-11-19 |
| CIR-30 | Are firewall rules reviewed regularly to remove unused or overly broad access? | Met | Firewall rule review, November 2026 | 2026-11-19 |

**Notes for the underwriter:** RDP is not exposed to the internet, and remote access uses the VPN with MFA. Clinical devices are on a separate VLAN; the backup server moves to its own restricted VLAN by 2027-01-31.

### 3.8 Logging, Alerting & Incident Response

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-31 | Are security logs collected centrally and retained for a defined period? | Met | Log collection and retention settings | 2026-11-21 |
| CIR-32 | Are alerts configured for critical security events, and are they reviewed? | Met | Alert rule list and reviewed alert samples | 2026-11-21 |
| CIR-33 | Is there a written incident response plan with defined roles and contacts? | Met | Incident response plan v1.3 | 2026-09-16 |
| CIR-34 | Has the incident response plan been tested, for example with a tabletop exercise? | Met | Tabletop exercise notes, September 2026 | 2026-09-16 |

**Notes for the underwriter:** Identity, endpoint, firewall, and email logs are collected centrally and retained for 12 months. The incident response plan was updated and tested in a tabletop exercise on 2026-09-16.

### 3.9 End-of-Life Systems & Vendor Access

| Control ID | Underwriter Question / Requirement | Status | Evidence Artifact | Last Verified |
| --- | --- | --- | --- | --- |
| CIR-35 | Are end-of-life operating systems and software identified, with a replacement plan or compensating controls? | Partially Met | End-of-life software report | 2026-11-12 |
| CIR-36 | Is third-party and vendor remote access controlled, logged, and protected with multi-factor authentication? | Met | Vendor access list and review | 2026-11-20 |

**Notes for the underwriter:** One imaging workstation runs an operating system that reaches end of support in 2027; it is isolated on the clinical VLAN and scheduled for replacement in Q1 2027. Vendor remote access is limited to two vendors, both using MFA, and was reviewed in November 2026.

---

## 4. Improvements Since the Last Renewal

| Improvement | Completed | Evidence |
| --- | --- | --- |
| Deployed EDR with 24/7 managed monitoring on all servers and workstations | 2026-03-20 | EDR coverage report |
| Enabled DKIM signing for outbound email | 2026-05-08 | DKIM signing status |
| Moved backups to an immutable repository with a 30-day lock | 2026-06-12 | Immutable repository settings export |
| Removed local administrator rights from standard users | 2026-08-04 | Workstation local admin membership report |
| Completed incident response tabletop exercise | 2026-09-16 | Tabletop exercise notes |

---

## 5. Open Items and Remediation Plan

| Control ID | Gap | Planned Action | Owner | Target Date |
| --- | --- | --- | --- | --- |
| CIR-08 | Third-party application patch compliance at 94% | Patch remaining devices in the December maintenance window | Northgate IT Services | 2026-12-18 |
| CIR-21 | DMARC policy set to p=none | Review DMARC reports and move to p=quarantine | Northgate IT Services | 2027-01-15 |
| CIR-29 | Backup server shares a VLAN with other servers | Move the backup server to a dedicated restricted VLAN | Northgate IT Services | 2027-01-31 |
| CIR-35 | One imaging workstation reaches end of OS support in 2027 | Keep isolated on the clinical VLAN and replace the workstation | Clinic operations manager | 2027-03-31 |

---

## 6. Evidence Index

| Artifact | Related Controls | Date | Location |
| --- | --- | --- | --- |
| M365 MFA policy and registration report | CIR-01, CIR-03 | 2026-11-18 | evidence/harborview/2026-renewal/identity/ |
| Q4 internal and external scan reports | CIR-05, CIR-28, CIR-35 | 2026-11-12 | evidence/harborview/2026-renewal/scans/ |
| Critical and high retest report | CIR-07 | 2026-11-24 | evidence/harborview/2026-renewal/scans/ |
| EDR coverage and agent health reports | CIR-10, CIR-11, CIR-12, CIR-13 | 2026-11-21 | evidence/harborview/2026-renewal/endpoint/ |
| Backup settings and restore test log | CIR-14 to CIR-18 | 2026-11-22 | evidence/harborview/2026-renewal/backups/ |
| SPF, DKIM, and DMARC record lookups | CIR-19, CIR-20, CIR-21 | 2026-11-23 | evidence/harborview/2026-renewal/email/ |
| Incident response plan and tabletop notes | CIR-33, CIR-34 | 2026-09-16 | evidence/harborview/2026-renewal/incident-response/ |

---

## 7. Review and Sign-Off

| Role | Name | Date |
| --- | --- | --- |
| Prepared by (MSP / IT) | Jordan Lee, Northgate IT Services | 2026-11-30 |
| Reviewed by (Organization leadership) | Dr. Morgan Ellis, Practice Owner | 2026-12-02 |

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Part of the [Cyber Insurance Readiness Checklist](../README.md).</sub>
