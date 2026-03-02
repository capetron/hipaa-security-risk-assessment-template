# HIPAA Security Risk Assessment Template

[![License: CC BY-SA 4.0](https://img.shields.io/badge/License-CC_BY--SA_4.0-lightgrey.svg)](https://creativecommons.org/licenses/by-sa/4.0/)
[![HIPAA](https://img.shields.io/badge/HIPAA-Security_Rule-blue.svg)]()
[![45 CFR 164](https://img.shields.io/badge/45_CFR-Part_164-green.svg)]()

A free, comprehensive **HIPAA security risk assessment template** for healthcare organizations, business associates, and covered entities. This template follows HHS Office for Civil Rights (OCR) guidance and addresses all safeguards required under the HIPAA Security Rule (45 CFR Part 164, Subpart C).

> **Maintained by [Petronella Technology Group](https://petronellatech.com)** — A cybersecurity and compliance firm based in Raleigh, NC with 23+ years of experience helping healthcare organizations achieve and maintain HIPAA compliance. For professional HIPAA risk assessment and compliance services, visit our [HIPAA Compliance page](https://petronellatech.com/compliance/hipaa-compliance/).

---

## Table of Contents

- [Why Conduct a HIPAA Security Risk Assessment?](#why-conduct-a-hipaa-security-risk-assessment)
- [Who Must Conduct a HIPAA Risk Assessment?](#who-must-conduct-a-hipaa-risk-assessment)
- [HIPAA Security Risk Assessment Process](#hipaa-security-risk-assessment-process)
- [Risk Assessment Template](#risk-assessment-template)
  - [Administrative Safeguards (164.308)](#administrative-safeguards-164308)
  - [Physical Safeguards (164.310)](#physical-safeguards-164310)
  - [Technical Safeguards (164.312)](#technical-safeguards-164312)
  - [Organizational Requirements (164.314)](#organizational-requirements-164314)
  - [Policies, Procedures, and Documentation (164.316)](#policies-procedures-and-documentation-164316)
- [Risk Scoring Methodology](#risk-scoring-methodology)
- [Common HIPAA Risk Assessment Findings](#common-hipaa-risk-assessment-findings)
- [HIPAA Breach Notification Requirements](#hipaa-breach-notification-requirements)
- [Downloadable Template](#downloadable-template)
- [Additional Resources](#additional-resources)
- [About](#about)

---

## Why Conduct a HIPAA Security Risk Assessment?

The **HIPAA Security Risk Assessment (SRA)** is not optional -- it is a direct requirement of the HIPAA Security Rule under 45 CFR 164.308(a)(1)(ii)(A). The risk assessment is the foundation of your entire HIPAA compliance program and serves several critical purposes:

1. **Regulatory requirement** — OCR has cited failure to conduct a risk assessment as the single most common HIPAA violation in enforcement actions
2. **Identify vulnerabilities** — Discover where electronic Protected Health Information (ePHI) is at risk before a breach occurs
3. **Prioritize remediation** — Focus limited resources on the highest-risk areas first
4. **Demonstrate due diligence** — Show OCR that your organization takes HIPAA compliance seriously
5. **Meaningful Use / Promoting Interoperability** — An SRA is required for EHR incentive programs
6. **Cyber insurance** — Many insurers require evidence of a current risk assessment

### What Happens Without a Risk Assessment?

OCR enforcement data shows that organizations without a documented risk assessment face significantly higher penalties during breach investigations. In 2023 alone, OCR settled multiple cases where the lack of a risk assessment was a primary finding, with settlements ranging from hundreds of thousands to millions of dollars.

## Who Must Conduct a HIPAA Risk Assessment?

Under the HIPAA Security Rule, the following entities must conduct a security risk assessment:

- **Covered Entities**: Health plans, healthcare clearinghouses, and healthcare providers who transmit health information electronically
- **Business Associates**: Any person or organization that creates, receives, maintains, or transmits ePHI on behalf of a covered entity
- **Subcontractors**: Business associates of business associates (downstream entities)

This includes, but is not limited to:
- Hospitals and health systems
- Physician practices (all sizes, including solo practitioners)
- Dental offices
- Mental and behavioral health practices
- Pharmacies
- Health insurance companies
- Medical billing companies
- IT service providers serving healthcare
- Cloud hosting providers storing ePHI
- EHR vendors
- Medical device manufacturers with access to ePHI

## HIPAA Security Risk Assessment Process

The risk assessment should follow a structured methodology. The HHS Office for Civil Rights recommends the following steps:

### Step 1: Scope the Assessment
- Identify all systems that create, receive, maintain, or transmit ePHI
- Document data flows — how does ePHI move through your organization?
- Include all locations (offices, data centers, cloud environments, remote workers)
- Include all media types (electronic, paper, oral)

### Step 2: Identify Threats and Vulnerabilities
- **Natural threats**: Floods, earthquakes, tornadoes, power failures
- **Human threats**: Unauthorized access, social engineering, insider threats, hackers
- **Environmental threats**: Power surges, HVAC failures, water damage
- **Technical threats**: System failures, software bugs, malware, ransomware

### Step 3: Assess Current Controls
- Review existing administrative, physical, and technical safeguards
- Evaluate whether current controls adequately address identified threats
- Document control effectiveness

### Step 4: Determine Likelihood and Impact
- Rate the likelihood of each threat exploiting each vulnerability
- Rate the potential impact of a successful exploit on ePHI confidentiality, integrity, and availability
- Use a consistent scoring methodology (see [Risk Scoring Methodology](#risk-scoring-methodology))

### Step 5: Determine Risk Level
- Combine likelihood and impact to calculate overall risk level
- Prioritize risks by severity (Critical, High, Medium, Low)

### Step 6: Document and Remediate
- Document all findings in a risk assessment report
- Develop a remediation plan with timelines and responsible parties
- Implement corrective actions based on risk priority
- Re-assess periodically (at least annually) or when significant changes occur

---

## Risk Assessment Template

### Administrative Safeguards (164.308)

#### Security Management Process — 164.308(a)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 1 | Risk Analysis | Required | [ ] | | | | |
| 2 | Risk Management | Required | [ ] | | | | |
| 3 | Sanction Policy | Required | [ ] | | | | |
| 4 | Information System Activity Review | Required | [ ] | | | | |

#### Assigned Security Responsibility — 164.308(a)(2)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 5 | Designate a Security Official | Required | [ ] | | | | |

#### Workforce Security — 164.308(a)(3)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 6 | Authorization and/or Supervision | Addressable | [ ] | | | | |
| 7 | Workforce Clearance Procedure | Addressable | [ ] | | | | |
| 8 | Termination Procedures | Addressable | [ ] | | | | |

#### Information Access Management — 164.308(a)(4)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 9 | Isolating Healthcare Clearinghouse Functions | Required | [ ] | | | | |
| 10 | Access Authorization | Addressable | [ ] | | | | |
| 11 | Access Establishment and Modification | Addressable | [ ] | | | | |

#### Security Awareness and Training — 164.308(a)(5)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 12 | Security Reminders | Addressable | [ ] | | | | |
| 13 | Protection from Malicious Software | Addressable | [ ] | | | | |
| 14 | Log-in Monitoring | Addressable | [ ] | | | | |
| 15 | Password Management | Addressable | [ ] | | | | |

#### Security Incident Procedures — 164.308(a)(6)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 16 | Response and Reporting | Required | [ ] | | | | |

#### Contingency Plan — 164.308(a)(7)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 17 | Data Backup Plan | Required | [ ] | | | | |
| 18 | Disaster Recovery Plan | Required | [ ] | | | | |
| 19 | Emergency Mode Operation Plan | Required | [ ] | | | | |
| 20 | Testing and Revision Procedures | Addressable | [ ] | | | | |
| 21 | Applications and Data Criticality Analysis | Addressable | [ ] | | | | |

#### Evaluation — 164.308(a)(8)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 22 | Technical and Non-Technical Evaluation | Required | [ ] | | | | |

#### Business Associate Contracts — 164.308(b)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 23 | Written Contract or Other Arrangement | Required | [ ] | | | | |

### Physical Safeguards (164.310)

#### Facility Access Controls — 164.310(a)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 24 | Contingency Operations | Addressable | [ ] | | | | |
| 25 | Facility Security Plan | Addressable | [ ] | | | | |
| 26 | Access Control and Validation Procedures | Addressable | [ ] | | | | |
| 27 | Maintenance Records | Addressable | [ ] | | | | |

#### Workstation Use — 164.310(b)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 28 | Policies and Procedures for Workstation Use | Required | [ ] | | | | |

#### Workstation Security — 164.310(c)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 29 | Physical Safeguards for Workstations | Required | [ ] | | | | |

#### Device and Media Controls — 164.310(d)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 30 | Disposal | Required | [ ] | | | | |
| 31 | Media Re-use | Required | [ ] | | | | |
| 32 | Accountability | Addressable | [ ] | | | | |
| 33 | Data Backup and Storage | Addressable | [ ] | | | | |

### Technical Safeguards (164.312)

#### Access Control — 164.312(a)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 34 | Unique User Identification | Required | [ ] | | | | |
| 35 | Emergency Access Procedure | Required | [ ] | | | | |
| 36 | Automatic Logoff | Addressable | [ ] | | | | |
| 37 | Encryption and Decryption | Addressable | [ ] | | | | |

#### Audit Controls — 164.312(b)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 38 | Hardware, Software, and Procedural Mechanisms for Recording and Examining Activity | Required | [ ] | | | | |

#### Integrity — 164.312(c)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 39 | Mechanism to Authenticate ePHI | Addressable | [ ] | | | | |

#### Person or Entity Authentication — 164.312(d)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 40 | Verify Identity of Person or Entity Seeking Access | Required | [ ] | | | | |

#### Transmission Security — 164.312(e)(1)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 41 | Integrity Controls | Addressable | [ ] | | | | |
| 42 | Encryption | Addressable | [ ] | | | | |

### Organizational Requirements (164.314)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 43 | Business Associate Contracts or Other Arrangements | Required | [ ] | | | | |
| 44 | Requirements for Group Health Plans | Required | [ ] | | | | |

### Policies, Procedures, and Documentation (164.316)

| # | Requirement | Implementation Spec | Status | Risk Level | Current Controls | Gaps | Remediation Plan |
|---|------------|-------------------|--------|-----------|-----------------|------|-----------------|
| 45 | Policies and Procedures | Required | [ ] | | | | |
| 46 | Documentation — Time Limit | Required | [ ] | | | | |
| 47 | Documentation — Availability | Required | [ ] | | | | |
| 48 | Documentation — Updates | Required | [ ] | | | | |

---

## Risk Scoring Methodology

Use the following scales to rate likelihood and impact for each identified risk:

### Likelihood Scale

| Rating | Value | Description |
|--------|-------|-------------|
| **Very Low** | 1 | Unlikely to occur; strong existing controls |
| **Low** | 2 | Could occur but not expected in normal operations |
| **Medium** | 3 | Reasonably expected to occur at some point |
| **High** | 4 | Likely to occur within the assessment period |
| **Very High** | 5 | Almost certain to occur; has occurred before |

### Impact Scale

| Rating | Value | Description |
|--------|-------|-------------|
| **Negligible** | 1 | Minimal impact on operations or ePHI |
| **Minor** | 2 | Limited impact; easily recoverable |
| **Moderate** | 3 | Significant impact on operations; some ePHI exposure possible |
| **Major** | 4 | Serious impact; substantial ePHI exposure; regulatory notification likely required |
| **Critical** | 5 | Catastrophic impact; large-scale ePHI breach; organizational viability threatened |

### Risk Matrix

| | **Impact: 1** | **Impact: 2** | **Impact: 3** | **Impact: 4** | **Impact: 5** |
|---|---|---|---|---|---|
| **Likelihood: 5** | Medium (5) | Medium (10) | High (15) | Critical (20) | Critical (25) |
| **Likelihood: 4** | Low (4) | Medium (8) | High (12) | High (16) | Critical (20) |
| **Likelihood: 3** | Low (3) | Medium (6) | Medium (9) | High (12) | High (15) |
| **Likelihood: 2** | Low (2) | Low (4) | Medium (6) | Medium (8) | Medium (10) |
| **Likelihood: 1** | Low (1) | Low (2) | Low (3) | Low (4) | Medium (5) |

**Risk = Likelihood x Impact**

| Score Range | Risk Level | Action Required |
|-------------|-----------|-----------------|
| 1-4 | **Low** | Accept risk or address during normal operations |
| 5-10 | **Medium** | Develop corrective action plan within 90 days |
| 11-16 | **High** | Implement corrective action within 30 days |
| 17-25 | **Critical** | Immediate action required |

## Common HIPAA Risk Assessment Findings

Based on industry experience, these are the most frequently identified risks during HIPAA security risk assessments:

1. **No documented risk assessment** — The most common OCR finding in enforcement actions
2. **Lack of encryption** — ePHI stored unencrypted on laptops, USB drives, or in email
3. **No business associate agreements** — Missing BAAs with vendors who handle ePHI
4. **Insufficient access controls** — Shared login credentials, excessive access permissions
5. **Missing audit logs** — No logging of ePHI access or system activity
6. **No contingency plan** — No tested backup and disaster recovery plan
7. **Inadequate training** — Staff not trained on HIPAA policies and security awareness
8. **Unsecured mobile devices** — No mobile device management (MDM) for devices accessing ePHI
9. **Missing termination procedures** — Former employee accounts not promptly disabled
10. **No patch management** — Systems not regularly updated with security patches

## HIPAA Breach Notification Requirements

If your risk assessment identifies that a breach of unsecured ePHI has occurred, the HIPAA Breach Notification Rule requires:

| Requirement | Timeline | Details |
|------------|----------|---------|
| **Individual Notice** | Within 60 days of discovery | Written notice to affected individuals |
| **HHS/OCR Notice** | Within 60 days (500+) or annually (under 500) | Report to HHS via the breach portal |
| **Media Notice** | Within 60 days (500+ in a state/jurisdiction) | Notice to prominent local media |

## Downloadable Template

For a spreadsheet version of this risk assessment template, see:
- [`hipaa-sra-template.csv`](hipaa-sra-template.csv) — CSV format for import into Excel, Google Sheets, or compliance tools

## Additional Resources

### Official Sources
- [HHS Security Risk Assessment Tool](https://www.healthit.gov/topic/privacy-security-and-hipaa/security-risk-assessment-tool) — Free SRA tool from HHS
- [HIPAA Security Rule (45 CFR Part 164)](https://www.hhs.gov/hipaa/for-professionals/security/index.html) — Official regulation text
- [OCR Breach Portal](https://ocrportal.hhs.gov/ocr/breach/breach_report.jsf) — Report and view breaches
- [NIST Cybersecurity Framework](https://www.nist.gov/cyberframework) — Complementary framework for healthcare security

### Related Open-Source Resources
- [Incident Response Plan Template](https://github.com/capetron/incident-response-plan-template) — Free IR plan template
- [Cybersecurity Awareness Training Materials](https://github.com/capetron/cybersecurity-awareness-training-materials) — Free training resources
- [NIST 800-171 Controls Matrix](https://github.com/capetron/nist-800-171-controls-matrix) — Controls mapping resource

### Professional HIPAA Services

For healthcare organizations that need expert guidance on HIPAA compliance, [Petronella Technology Group](https://petronellatech.com/compliance/hipaa-compliance/) provides:

- **HIPAA security risk assessments** conducted by experienced professionals
- **Gap analysis and remediation planning** with prioritized action items
- **Policy and procedure development** tailored to your organization
- **Security awareness training** for healthcare staff
- **Managed security services** for ongoing HIPAA compliance
- **Breach response and notification** assistance

> Visit [petronellatech.com/compliance/hipaa-compliance/](https://petronellatech.com/compliance/hipaa-compliance/) to learn more about our HIPAA compliance services.

---


---

## ⚠️ Why Self-Conducted HIPAA Risk Assessments Fall Short

The OCR has been clear: **a risk assessment is the #1 item they review during a breach investigation.** If yours is incomplete, it becomes evidence *against* you. Common pitfalls:

- **Using a checklist as the assessment** — A checklist identifies requirements; a risk assessment quantifies threats, vulnerabilities, and likelihood for *your specific environment*
- **Missing ePHI inventory** — If you can't document every system, device, and workflow that touches ePHI, your assessment has blind spots
- **No risk ratings** — Listing safeguards without scoring likelihood × impact means you can't prioritize remediation
- **Static documents** — OCR expects risk assessments to be updated whenever systems change, not just annually
- **Business Associate gaps** — Your BA agreements and their security posture must be part of your assessment

> **In 2024-2025, the average HIPAA breach settlement was $1.2M. In every case, OCR cited inadequate risk analysis as a contributing factor.**

---

## 📞 Need a Professional HIPAA Risk Assessment?

**This template gives you the framework. We give you a defensible assessment that stands up to OCR scrutiny.**

[Petronella Technology Group](https://petronellatech.com/compliance/hipaa-compliance/) has conducted HIPAA security risk assessments for healthcare providers, dental practices, behavioral health clinics, and business associates since 2002.

| Service | What You Get |
|---------|-------------|
| **Free HIPAA Readiness Call** | 30-minute assessment of your current compliance posture |
| **Full SRA Engagement** | On-site or remote assessment, ePHI flow mapping, risk scoring, remediation roadmap |
| **Managed HIPAA Compliance** | Ongoing monitoring, policy updates, workforce training, breach response |
| **Technical Safeguard Implementation** | Encryption, access controls, audit logging, backup/DR |

**→ [Schedule a Free HIPAA Consultation](https://petronellatech.com/contact-us/schedule-appointment/)** | Call [(919) 422-8500](tel:+19194228500)


## About

This HIPAA security risk assessment template is maintained by **[Petronella Technology Group](https://petronellatech.com)**, a cybersecurity and IT compliance firm headquartered in Raleigh, North Carolina. Founded in 2002, Petronella Technology Group has over 23 years of experience helping healthcare organizations protect patient data and achieve HIPAA compliance.

### Other Compliance Resources
- [CMMC Compliance Checklist](https://github.com/capetron/cmmc-compliance-checklist)
- [NIST 800-171 Controls Matrix](https://github.com/capetron/nist-800-171-controls-matrix)
- [Incident Response Plan Template](https://github.com/capetron/incident-response-plan-template)
- [Cybersecurity Awareness Training Materials](https://github.com/capetron/cybersecurity-awareness-training-materials)

---

*This template is provided for informational purposes and should not be considered legal or compliance advice. Organizations should consult with qualified HIPAA compliance professionals and legal counsel for their specific situation.*

*Licensed under [CC-BY-SA-4.0](LICENSE). Contributions welcome — see [CONTRIBUTING.md](CONTRIBUTING.md).*
