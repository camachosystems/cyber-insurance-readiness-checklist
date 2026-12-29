# Cyber Insurance Readiness Checklist & Renewal Evidence Pack

A free, practical readiness pack for **MSPs** and **internal IT teams** preparing a client or organization for a cyber insurance renewal.

Underwriters ask many of the same questions every year: is MFA enforced, how fast are critical vulnerabilities patched, are backups immutable and tested, is email authenticated, and is there a written incident response plan. This pack turns those questions into a checklist, a tracker, and a client-ready evidence packet, so renewal season starts with organized proof instead of a scramble.

## What's Included

- **[`cyber-insurance-readiness-checklist.md`](./cyber-insurance-readiness-checklist.md)**: A checklist organized by the nine control areas underwriters most often ask about: Identity & MFA, Vulnerability Scanning & Patch SLAs, Endpoint Detection & Response, Immutable & Tested Backups, Email Authentication (SPF/DKIM/DMARC), Privileged Access & Admin Separation, Network Segmentation & Remote Access, Logging, Alerting & Incident Response, and End-of-Life Systems & Vendor Access. It also includes a 30-day renewal prep workflow.
- **[`cyber-insurance-evidence-tracker.csv`](./cyber-insurance-evidence-tracker.csv)**: 36 renewal controls with columns for Control ID, Domain, Underwriter Question / Requirement, Status, Owner, Target Date, Evidence Artifact, Last Verified Date, and Notes. Fillable fields are marked with brackets, such as `[Owner Name]`, `[Link to evidence]`, and `[YYYY-MM-DD]`.
- **[`underwriting-evidence-packet-template.md`](./underwriting-evidence-packet-template.md)**: A client-ready Markdown template to fill out and export to PDF, so it can be attached alongside the renewal application.
- **[`examples/sample-filled-renewal-packet.md`](./examples/sample-filled-renewal-packet.md)**: A completed sample packet for a fictional 35-person clinic, so you can see what a finished packet looks like.

> **Scope note:** Designed to help teams organize operational evidence for underwriting reviews. Each insurer and application uses its own wording, so match each control to the questions on the specific renewal form.

## 30-Day Renewal Prep Workflow

| When | What to do | Output |
| --- | --- | --- |
| **Days 30–26: Kick off** | Get the renewal application and last year's answers. Copy the tracker, assign an owner to every control, and confirm the renewal date. | Tracker with owners; list of application questions |
| **Days 25–18: Verify controls** | Check each control against live configuration and reports: MFA policies, scan and patch reports, EDR coverage, backup jobs and restore tests, DNS records for SPF/DKIM/DMARC, admin accounts, remote access, logging, and the incident response plan. | Status for each control; dated evidence artifacts |
| **Days 17–10: Close gaps** | Fix the gaps that matter most to underwriters first, such as missing MFA, untested backups, open critical findings, and missing DMARC. Record target dates for anything that will not be finished before submission. | Updated statuses; remediation plan with dates |
| **Days 9–5: Build the packet** | Fill in the evidence packet template, link each answer to its artifact, and have the client or leadership review the answers for accuracy. | Draft evidence packet |
| **Days 4–1: Review and submit** | Confirm every answer matches its evidence, export the packet to PDF, and submit it with the application. Archive the packet and tracker with the renewal. | Final packet and archived evidence |

## How to Use the Tracker

### Excel

1. Open Excel and go to **Data > From Text/CSV**, then select `cyber-insurance-evidence-tracker.csv`.
2. Set the delimiter to comma and the file origin to UTF-8, then load it.
3. Turn on filters, freeze the header row, and fill in the bracketed fields.

### Google Sheets

1. Create a new sheet and go to **File > Import > Upload**, then select the CSV.
2. Choose **Replace current sheet** and the comma separator.
3. Optionally add data validation to the **Status** column using the values `Met`, `Partially Met`, `In Progress`, `Not Met`, and `Not Applicable`.

### Each renewal

1. Copy the tracker so each renewal keeps its own snapshot.
2. Mark a control **Met** only when you have current evidence that shows it.
3. Keep the evidence artifacts in a restricted folder, since they describe the security of real systems.
4. Attach the completed evidence packet to the renewal application.

## About ExposureSpan

This pack is maintained by the team behind **[ExposureSpan](https://exposurespan.com)**, a self-hosted vulnerability assessment and compliance reporting platform for MSPs and internal IT teams. ExposureSpan runs credentialed and uncredentialed scans of internal networks, external targets, and web applications on Windows, Linux, and macOS hosts, using outbound-only workers. The core runs on Windows and Linux. Scanners run on Windows, Linux, and macOS 13 or later, on Intel and Apple silicon. It maps findings to 12 compliance frameworks (CIS Controls v8, NIST CSF 2.0, ISO/IEC 27001:2022 Annex A, NIST SP 800-53 Rev. 5, PCI DSS 4.0.1, HIPAA Security Rule, FTC Safeguards Rule, NIST SP 800-171 Rev. 2 / CMMC Level 2, NIST SP 800-171 Rev. 3, NIS2, Cyber Essentials, and Essential Eight) as supporting evidence. It produces branded PDF/HTML reports in English and Spanish, generates quarterly QBR PDFs automatically, and lets MSPs share results with multiple clients through a portal, all on flat subscription pricing with no per-asset fees. Its dated scan and verified retest reports make useful evidence for the vulnerability scanning and patching questions on a renewal application.

## License

MIT. Free to use, modify, and share with clients.

---

<sub>Maintained by [ExposureSpan](https://exposurespan.com). Companion resources: [MSP Security QBR Template](https://github.com/camachosystems/msp-security-qbr-template) and [Multi-Framework Compliance Evidence Tracker](https://github.com/camachosystems/compliance-evidence-tracker).</sub>
