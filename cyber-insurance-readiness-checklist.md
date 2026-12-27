# Cyber Insurance Readiness Checklist

A practical checklist for **MSPs** and **internal IT teams** preparing for a cyber insurance renewal. Each item reflects a control that underwriters commonly ask about on renewal applications. Track progress for each item in [`cyber-insurance-evidence-tracker.csv`](./cyber-insurance-evidence-tracker.csv), then summarize the results in the [`underwriting-evidence-packet-template.md`](./underwriting-evidence-packet-template.md).

> **Scope note:** Designed to help teams organize operational evidence for underwriting reviews. Wording and required controls vary by insurer, so match each item to the questions on the specific renewal form.

**Status key for the tracker:** `Met`, `Partially Met`, `In Progress`, `Not Met`, `Not Applicable`.

---

## 1. Identity & MFA

MFA is one of the most common renewal questions. Underwriters usually want it on email, remote access, and privileged accounts for every user.

- [ ] **CIR-01** Is multi-factor authentication enforced for all users of email and collaboration accounts?
  - *Evidence:* Identity provider or email admin MFA policy screenshot and user MFA registration report
- [ ] **CIR-02** Is multi-factor authentication required for all remote access, including VPN, remote desktop gateways, and remote support tools?
  - *Evidence:* VPN or remote access MFA configuration and remote support tool security settings
- [ ] **CIR-03** Is multi-factor authentication required for all privileged and administrator accounts?
  - *Evidence:* Admin account list with MFA status for each account
- [ ] **CIR-04** Are accounts disabled or removed promptly when employees or contractors leave?
  - *Evidence:* Offboarding checklist and a sample of recent leavers with disable dates

## 2. Vulnerability Scanning & Patch SLAs

Underwriters look for regular scanning, clear remediation timeframes, and proof that fixes were confirmed.

- [ ] **CIR-05** Are vulnerability scans run on a regular schedule across internal systems and the external perimeter?
  - *Evidence:* Dated internal and external scan reports with scope and coverage notes
- [ ] **CIR-06** Are remediation timeframes defined by severity, for example critical findings within a set number of days?
  - *Evidence:* Patch and vulnerability management policy showing severity-based timeframes
- [ ] **CIR-07** Are critical and high vulnerabilities remediated within those timeframes and confirmed by retest?
  - *Evidence:* Retest reports showing critical and high findings resolved
- [ ] **CIR-08** Are operating system and third-party application patches applied on a regular schedule?
  - *Evidence:* Patch compliance report for operating systems and applications
- [ ] **CIR-09** Are internet-facing systems and devices, such as firewalls, VPN appliances, and web servers, kept up to date?
  - *Evidence:* Firmware and version inventory for internet-facing devices with last update dates

## 3. Endpoint Detection & Response

Show that modern endpoint protection covers servers and workstations and that someone responds to alerts.

- [ ] **CIR-10** Is endpoint detection and response (EDR) deployed on all servers and workstations?
  - *Evidence:* EDR console coverage report compared with the asset inventory
- [ ] **CIR-11** Is EDR monitored around the clock, and who responds to alerts?
  - *Evidence:* Monitoring arrangement, alert escalation contacts, and sample alert tickets
- [ ] **CIR-12** Is tamper protection enabled so endpoint protection cannot be disabled by users or attackers?
  - *Evidence:* EDR or antivirus policy showing tamper protection enabled
- [ ] **CIR-13** Are endpoint agents kept healthy and up to date?
  - *Evidence:* Agent health report showing last check-in and agent versions

## 4. Immutable & Tested Backups

Backups carry the most weight when they are protected from deletion and restores have been tested.

- [ ] **CIR-14** Are all critical systems and data backed up on a regular schedule?
  - *Evidence:* Backup job list and recent job success reports
- [ ] **CIR-15** Are backups immutable, offline, or otherwise protected from deletion or encryption?
  - *Evidence:* Backup repository settings showing immutability, object lock, or offline copies
- [ ] **CIR-16** Is at least one backup copy stored separately from the production environment?
  - *Evidence:* Backup architecture summary showing offsite or separate cloud storage
- [ ] **CIR-17** Are restores tested regularly, and when was the last successful restore test?
  - *Evidence:* Restore test log with dates, systems restored, and results
- [ ] **CIR-18** Are backup systems protected with separate credentials and multi-factor authentication?
  - *Evidence:* Backup console access settings and admin account list

## 5. Email Authentication (SPF/DKIM/DMARC)

SPF, DKIM, and DMARC records are easy to check from public DNS, so keep them current and documented.

- [ ] **CIR-19** Is an SPF record published that lists every service authorized to send email for the domain?
  - *Evidence:* DNS lookup of the SPF TXT record
- [ ] **CIR-20** Is DKIM signing enabled for outbound email?
  - *Evidence:* Email admin DKIM status and DNS lookup of the DKIM selectors
- [ ] **CIR-21** Is a DMARC record published, and what policy does it enforce?
  - *Evidence:* DNS lookup of the _dmarc TXT record and any DMARC reports
- [ ] **CIR-22** Are email filtering controls in place for phishing, malware, and impersonation?
  - *Evidence:* Email security settings for anti-phishing, attachment, and link protection
- [ ] **CIR-23** Do employees receive security awareness training, including phishing awareness?
  - *Evidence:* Training completion report and phishing simulation results

## 6. Privileged Access & Admin Separation

Separating admin accounts from everyday accounts limits the damage if a user account is compromised.

- [ ] **CIR-24** Do administrators use separate admin accounts that are different from their everyday user accounts?
  - *Evidence:* Admin account inventory showing separate admin accounts
- [ ] **CIR-25** Are privileged accounts reviewed regularly and limited to people who need them?
  - *Evidence:* Most recent privileged access review with date and reviewer
- [ ] **CIR-26** Are local administrator rights removed from standard users on workstations?
  - *Evidence:* Policy or report showing local admin group membership on workstations
- [ ] **CIR-27** Are administrative credentials stored in a password manager or vault?
  - *Evidence:* Password manager deployment summary and access policy

## 7. Network Segmentation & Remote Access

Exposed remote desktop and flat networks are common concerns, so show how remote access and segmentation are handled.

- [ ] **CIR-28** Is remote desktop (RDP) blocked from direct exposure to the internet?
  - *Evidence:* External scan results for ports 3389 and other remote access services
- [ ] **CIR-29** Is the network segmented so that critical systems, backups, and user devices are separated?
  - *Evidence:* Network diagram and VLAN or firewall segmentation rules
- [ ] **CIR-30** Are firewall rules reviewed regularly to remove unused or overly broad access?
  - *Evidence:* Most recent firewall rule review with date and changes made

## 8. Logging, Alerting & Incident Response

Underwriters want to know that incidents can be detected, investigated, and handled with a written plan.

- [ ] **CIR-31** Are security logs collected centrally and retained for a defined period?
  - *Evidence:* Log collection configuration and retention settings
- [ ] **CIR-32** Are alerts configured for critical security events, and are they reviewed?
  - *Evidence:* Alert rule list and sample reviewed alerts
- [ ] **CIR-33** Is there a written incident response plan with defined roles and contacts?
  - *Evidence:* Current incident response plan document
- [ ] **CIR-34** Has the incident response plan been tested, for example with a tabletop exercise?
  - *Evidence:* Tabletop exercise notes with date, participants, and follow-up actions

## 9. End-of-Life Systems & Vendor Access

Unsupported systems and unmanaged vendor access are frequent follow-up questions.

- [ ] **CIR-35** Are end-of-life operating systems and software identified, with a replacement plan or compensating controls?
  - *Evidence:* End-of-life software report with replacement plan or documented exception
- [ ] **CIR-36** Is third-party and vendor remote access controlled, logged, and protected with multi-factor authentication?
  - *Evidence:* Vendor access list, access method, MFA status, and review date

---

## 30-Day Renewal Prep Workflow

1. **Days 30–26: Kick off.** Collect the renewal application and last year's answers. Copy the tracker for this renewal and assign an owner to every control.
2. **Days 25–18: Verify controls.** Check each control against live settings and reports, and save dated evidence for each one.
3. **Days 17–10: Close gaps.** Prioritize gaps underwriters weigh most heavily, such as MFA coverage, backup immutability and restore tests, open critical vulnerabilities, exposed remote access, and email authentication. Give every remaining gap an owner and a target date.
4. **Days 9–5: Build the packet.** Complete the evidence packet template, link each answer to its artifact, and review the answers with the client or leadership.
5. **Days 4–1: Review and submit.** Confirm every answer matches its evidence, export the packet to PDF, submit it with the application, and archive everything together.

### Evidence tips

- Use dated evidence, such as reports, screenshots with visible dates, and exported configuration.
- Answer each question based on what the evidence shows today.
- For controls that are partially met, describe what is in place and the plan and date to complete it.
- Keep evidence in a restricted folder and follow your retention requirements.

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Companion resources: [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template) and [Multi-Framework Compliance Evidence Tracker](https://github.com/camachosystems/compliance-evidence-tracker).</sub>
