---
title: Protect Against Threats, Risks, and Vulnerabilities
tags:
  - cybersecurity
  - frameworks
  - controls
  - compliance
  - ethics
---

# Protect Against Threats, Risks, and Vulnerabilities

## Related Notes

- [[INTRO TO CYBER]]
- [[EVOLUTION OF CYBER]]
- [[CYBERTOOLS & PROGRAMMING]]
- [[SECURITY DOMAIN]]

## 1. Security Lifecycle

A security lifecycle is an evolving set of policies and procedures that protect an organization and the people it serves.

An effective security lifecycle includes:

1. Identifying assets and likely threats.
2. Assessing risk and prioritizing safeguards.
3. Implementing controls and procedures.
4. Monitoring for incidents and vulnerabilities.
5. Improving policies and defenses continuously.

The garden analogy illustrates this process: prepare for known risks, install safeguards, monitor the environment, and adjust the plan as new threats appear.

---

## 2. CIA Triad

The **CIA triad** is a foundational model for determining risk and establishing security controls.

| Principle | Meaning | Example control |
|---|---|---|
| **Confidentiality** | Only authorized users can access specific assets or data | Least privilege, multifactor authentication, encryption |
| **Integrity** | Data is correct, authentic, and reliable | Encryption, hashing, digital signatures, change monitoring |
| **Availability** | Authorized users can access data and systems when needed | Redundant systems, backups, capacity planning, incident recovery |

Security teams use the CIA triad to evaluate how a threat may affect organizational assets.

### Asset

An **asset** is an item perceived as having value to an organization. Value depends on the cost and impact associated with the asset.

- A sensitive-data application is a high-value asset and needs stronger controls.
- A public news website has lower confidentiality risk but still requires integrity and availability controls.

Related concepts: [[INTRO TO CYBER#7. Personally Identifiable Information]], [[EVOLUTION OF CYBER#6. Types of Attacks]]

---

## 3. Controls, Frameworks, and Compliance

### Security controls

**Security controls** are safeguards designed to reduce specific risks.

- Preventive controls reduce the chance of an incident.
- Detective controls identify suspicious or unauthorized activity.
- Corrective controls restore systems and limit damage after an incident.

### Security frameworks

A **security framework** provides guidelines for building a plan that manages risk and protects data and privacy.

Four core components are:

- Identify and document security goals.
- Set guidelines for achieving those goals.
- Implement security processes and controls.
- Monitor results and communicate findings.

### Compliance

**Compliance** means following internal standards and external laws or regulations. Controls and frameworks help organizations implement controls consistently and demonstrate compliance.

---

## 4. NIST Frameworks

The **National Institute of Standards and Technology (NIST)** is a U.S. agency that develops voluntary frameworks and standards.

### NIST Cybersecurity Framework (CSF)

The NIST CSF provides standards, guidelines, and best practices for managing cybersecurity risk. Organizations use it as a baseline for short-term and long-term risk management.

### NIST Risk Management Framework (RMF)

The NIST RMF provides a structured process for integrating risk management into system development and operation.

Framework requirements and implementation may vary based on the organization's mission, industry, and legal obligations.

---

## 5. Major Regulations and Standards

| Name | Purpose |
|---|---|
| **FERC-NERC** | Applies to organizations involved with the U.S. and North American power grid; requires preparation for, mitigation of, and reporting of applicable security incidents |
| **FedRAMP** | Standardizes cloud security assessment, authorization, monitoring, and ongoing handling for U.S. federal agencies and providers |
| **CIS Controls** | Provides prioritized actions and safeguards for defending systems and networks |
| **GDPR** | Protects the data and privacy rights of European Union residents, including breach notification within 72 hours by covered organizations |
| **PCI DSS** | Protects credit card data handled by organizations that store, process, transmit, or accept card payments |
| **HIPAA** | Protects U.S. health information through privacy, security, and breach notification obligations |
| **HITRUST** | Provides a security framework and assurance program that supports HIPAA compliance |
| **ISO** | Establishes international standards for technology, manufacturing, management, and organizational processes |
| **SOC 1** | Reports on controls relevant to financial reporting |
| **SOC 2** | Reports on controls for security, availability, processing integrity, confidentiality, and privacy |

Control failures and compliance gaps can increase legal, financial, operational, and reputational risk.

---

## 6. PII and Sensitive PII

**Personally identifiable information (PII)** is information that can identify a person. Examples include a name, email address, phone number, physical address, IP address, or date of birth.

**Sensitive PII (SPII)** requires stricter handling because exposure may cause greater harm. Examples include Social Security numbers, medical information, financial information, and biometric data.

**Protected health information (PHI)** relates to an individual's past, present, or future physical or mental health or treatment and care.

Organizations must handle PII deliberately:

- Collect only what is needed.
- Store it securely and track where it is located.
- Limit access to authorized personnel.
- Disclose or share it only according to policy and law.
- Notify affected individuals and regulators when required.

Compliance requirements vary by jurisdiction. Complex legal questions should be directed to qualified legal counsel.

Related concept: [[INTRO TO CYBER#7. Personally Identifiable Information]]

---

## 7. Security Ethics

**Security ethics** are guidelines for making appropriate decisions as a cybersecurity professional.

Ethical security professionals:

- Remain unbiased and follow established procedures.
- Protect confidential and private information.
- Do not exceed or abuse authorized access.
- Act honestly and responsibly.
- Be transparent and rely on evidence.
- Continue learning and stay informed.
- Follow applicable laws and organizational policies.

Examples of unethical behavior include:

- Sharing passwords or credentials.
- Providing unapproved system access.
- Viewing private records without a legitimate purpose.
- Searching for information about coworkers or celebrities.
- Using privileged access for personal benefit.
- Failing to protect files or data entrusted to the organization.

---

## 8. Confidentiality, Privacy, and Laws

### Confidentiality

Confidentiality as an ethical principle requires respecting privacy and safeguarding proprietary or private information, including PII and SPII.

### Privacy protection

Privacy protection means preventing unauthorized use or disclosure of personal information. A manager's urgency does not override required approval and handling procedures.

### Laws

Laws are rules recognized by a community and enforced by a governing entity. Security professionals must understand that technology and attacker behavior evolve, while legal and ethical obligations remain important.

For example, HIPAA may require an organization to investigate a breach and notify patients if protected health information is exposed.

---

## 9. Counterattacks

Security professionals should defend systems and follow incident response procedures rather than retaliate. Counterattacking can escalate harm, create legal liability, and affect unrelated parties.

### United States

Counterattacks are generally illegal under laws such as the Computer Fraud and Abuse Act and are considered vigilantism. In the United States, only authorized federal government or military personnel may conduct specific approved counteroperations.

### International context

The International Court of Justice describes narrow conditions under which a countermeasure may be considered lawful, including:

- It affects only the party that initiated the attack.
- It communicates a request to stop.
- It does not escalate the situation.
- Its effects can be reversed.

In practice, organizations usually avoid counterattacks because these conditions are difficult to establish and outcomes are difficult to control.

---

## 10. Real-World Ethical Decision Process

When an incident involves a friend, coworker, or senior leader:

1. Remain unbiased.
2. Follow the organization's incident response plan and policies.
3. Preserve evidence and document actions.
4. Limit access and contain the incident.
5. Escalate through the appropriate approval process.
6. Protect confidentiality while coordinating authorized investigation.

Privilege and trust require stronger—not weaker—ethical judgment.

---

## 11. Terms and Definitions

| Term | Definition |
|---|---|
| **Asset** | An item perceived as having value to an organization |
| **Availability** | Data and systems are accessible to authorized users |
| **CIA triad** | Confidentiality, integrity, and availability |
| **Compliance** | Adherence to internal standards and external laws or regulations |
| **Confidentiality** | Only authorized users can access specified assets or data |
| **Integrity** | Data is correct, authentic, and reliable |
| **PII** | Information used to infer an individual's identity |
| **SPII** | A type of PII requiring stricter handling |
| **PHI** | Health information about an individual's past, present, or future health or care |
| **Privacy protection** | Safeguarding personal information from unauthorized use |
| **Security controls** | Safeguards designed to reduce specific security risks |
| **Security ethics** | Guidelines for making appropriate decisions as a security professional |
| **Security frameworks** | Guidelines for building plans that manage risk and protect data |
| **Security governance** | Practices that support, define, and direct security efforts |
| **Security architecture** | A design composed of tools and processes that protect an organization |
| **Hacktivist** | A person who uses hacking to achieve a political goal |

---

## Key Takeaways

- CIA triad principles guide controls and risk decisions.
- Assets determine the level of security required.
- Controls implement safeguards; frameworks organize the work; compliance verifies obligations.
- PII and SPII require deliberate collection, storage, access, and disclosure controls.
- Ethical judgment is essential when a situation conflicts with personal loyalty or convenience.
- Defense and incident response are usually the appropriate action; counterattacks can be illegal and escalate harm.
- Security laws and frameworks evolve, so professionals must keep learning.

---

## Related Notes

- [[INTRO TO CYBER]] - Core security principles, analyst responsibilities, PII, and phishing
- [[EVOLUTION OF CYBER]] - Threat actors, malware, attacks, and CISSP domains
- [[../Manage Security Risk/SECURITY FRAMEWORK]] - NIST, OWASP, controls, principles, and audits
