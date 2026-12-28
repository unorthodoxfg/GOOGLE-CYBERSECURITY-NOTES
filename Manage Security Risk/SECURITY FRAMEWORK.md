---
title: Security Frameworks, Controls, Principles, and Audits
tags:
  - cybersecurity
  - frameworks
  - controls
  - cia-triad
  - nist
  - owasp
  - audits
---

# Security Frameworks, Controls, Principles, and Audits

Security frameworks provide guidance for managing risk. Security controls are specific safeguards that reduce that risk. Together, they support an organization's security posture and compliance obligations.

Related concepts: [[../../Foundation of Cybersec/INTRO TO CYBER.md]], [[../../Foundation of Cybersec/PROTECT AGAINST TRV.md]], [[SECURITY DOMAIN.md]]

---

## 1. Frameworks and Controls

### Security framework

A **security framework** provides guidelines for building plans that:

- Identify and document security goals.
- Define processes for achieving those goals.
- Implement controls and procedures.
- Monitor performance and communicate results.

Frameworks help organizations manage risks involving:

- Social engineering
- Ransomware
- Unprotected data
- Physical access
- Insecure systems

Frameworks also help organizations follow laws and industry requirements. The Cyber Threat Framework (CTF) provides a common language for describing cyber threat activity. ISO/IEC 27001 provides requirements and best practices for an information security management system.

### Security control

A **security control** is a safeguard that reduces a specific security risk.

Controls can be:

| Category | Examples |
|---|---|
| Physical | Locks, gates, guards, badges, cameras, alarms |
| Technical | Firewalls, MFA, antivirus, encryption, IDS |
| Administrative | Policies, separation of duties, authorization, asset classification |

Controls can also act as preventive, detective, or corrective measures:

- **Preventive:** Reduce the chance of an incident.
- **Detective:** Identify suspicious activity.
- **Corrective:** Limit damage and restore systems after an incident.

---

## 2. CIA Triad

The **CIA triad** provides a model for evaluating security risk:

| Principle | Meaning | Example safeguards |
|---|---|---|
| Confidentiality | Only authorized users access specific data | Least privilege, MFA, encryption |
| Integrity | Data is accurate, authentic, and reliable | Encryption, hashes, signatures, change monitoring |
| Availability | Authorized users can access data and systems when needed | Backups, redundancy, maintenance, recovery |

A security decision should consider whether it affects confidentiality, integrity, or availability.

---

## 3. NIST Frameworks

### NIST Cybersecurity Framework (CSF)

The **NIST Cybersecurity Framework (CSF)** is a voluntary framework of standards, guidelines, and best practices for managing cybersecurity risk.

CSF 2.0 organizes cybersecurity work into six core functions:

| Function | Purpose |
|---|---|
| Govern | Direct and oversee cybersecurity risk strategy, roles, policy, and compliance |
| Identify | Understand systems, assets, risks, and dependencies |
| Protect | Use safeguards to limit or contain incidents |
| Detect | Discover attacks and adverse events |
| Respond | Investigate, contain, and address incidents |
| Recover | Restore services and capabilities after an incident |

Example incident flow:

1. **Identify** the affected workstation.
2. **Protect** the organization by blocking the unknown device.
3. **Detect** additional malicious behavior.
4. **Respond** by investigating the cause and impact.
5. **Recover** affected files and restore the workstation.

### NIST SP 800-53

**NIST SP 800-53** provides a unified catalog of security and privacy controls for U.S. federal information systems and organizations working with federal systems. It helps organizations maintain the CIA triad through documented, tested controls.

### NIST Risk Management Framework (RMF)

The **NIST RMF** integrates security and privacy risk management into system development and operation. It is covered in more detail in [[SECURITY DOMAIN.md#7-nist-risk-management-framework]].

---

## 4. OWASP Security Principles

The Open Worldwide Application Security Project (OWASP) provides guidance for secure software and system design.

| Principle | Meaning |
|---|---|
| Minimize attack surface | Remove unnecessary features, services, accounts, and access paths |
| Least privilege | Give users and processes only the access needed for their tasks |
| Defense in depth | Use multiple controls so one failure does not compromise the system |
| Separation of duties | Divide sensitive actions among people or roles to prevent misuse |
| Keep security simple | Avoid unnecessary complexity that makes controls difficult to manage |
| Fix issues correctly | Identify the root cause, remediate it, and test the correction |
| Establish secure defaults | Use the safest configuration as the normal state |
| Fail securely | When a control fails, fail to the safer or closed state |
| Do not trust services | Verify third-party or external systems instead of assuming they are secure |
| Avoid security by obscurity | Do not rely on hidden implementation details as the primary defense |

Apply **least privilege** and **defense in depth** in both network and application design.

---

## 5. Security Audits

A **security audit** is an independent review of an organization's security controls, policies, procedures, and records against internal requirements and external standards.

Audits identify:

- Threats and vulnerabilities
- Ineffective or missing controls
- Compliance gaps
- Priorities for remediation
- Risks to the organization's business continuity

### Internal vs. external audits

| Audit type | Purpose |
|---|---|
| Internal | Assess the organization's own controls, policies, operations, and compliance posture |
| External | Independently assess compliance for regulators, customers, or other stakeholders |

### Internal audit process

1. **Define scope**
   - Identify systems, data, locations, people, policies, and technologies included.
2. **Set goals**
   - Define the controls and compliance improvements the organization wants to achieve.
3. **Conduct a risk assessment**
   - Identify assets, threats, vulnerabilities, exposure, and impact.
4. **Assess controls**
   - Determine whether administrative, technical, and physical controls are present and effective.
5. **Assess compliance**
   - Check applicable laws, regulations, contracts, and standards.
6. **Plan remediation**
   - Prioritize fixes by risk, cost, effort, and urgency.
7. **Communicate results**
   - Report findings, evidence, remediation recommendations, responsible owners, and deadlines.

### Control categories

| Category | Example assessment questions |
|---|---|
| Administrative | Are policies enforced? Are responsibilities separated? Are permissions reviewed? |
| Technical | Are firewalls configured? Is MFA used? Are systems encrypted and monitored? |
| Physical | Are facilities locked? Are cameras and alarms effective? Is visitor access controlled? |

---

## 6. Compliance

**Compliance** means meeting applicable laws, regulations, contracts, and internal standards. Frameworks and controls provide a practical structure for demonstrating compliance.

Common examples include:

| Standard or regulation | Primary purpose |
|---|---|
| GDPR | Protect data and privacy rights of EU residents |
| PCI DSS | Protect payment card data |
| HIPAA | Protect U.S. health information |
| FISMA/FedRAMP | Standardize security for U.S. federal systems and cloud services |
| ISO/IEC 27001 | Define an information security management system |
| SOC 1 | Report on controls relevant to financial reporting |
| SOC 2 | Report on controls for security and other trust principles |

Compliance requirements vary by industry and location. Legal interpretation should be handled by qualified counsel.

---

## 7. Key Terms

| Term | Definition |
|---|---|
| Asset | An item perceived as valuable to an organization |
| Attack vector | A pathway used to penetrate security defenses |
| Authentication | Verifying who a user or system is |
| Authorization | Granting access to specific resources |
| Availability | Making data and systems accessible to authorized users |
| Biometrics | Physical characteristics used to verify identity |
| CIA triad | Confidentiality, integrity, and availability |
| Risk | A factor that can affect the confidentiality, integrity, or availability of an asset |
| Security audit | A review of controls and procedures against established expectations |
| Security control | A safeguard that reduces a specific security risk |
| Security framework | Guidance for planning and managing security risk |
| Security posture | An organization's ability to defend assets and respond to change |
| Threat | A circumstance or event that could negatively affect assets |

## 8. Key Takeaways

- Frameworks organize security work; controls implement specific safeguards.
- The CIA triad provides the security goals used to evaluate risk.
- NIST provides widely used frameworks for risk and control management.
- OWASP principles help reduce vulnerabilities in systems and applications.
- Audits compare real controls and procedures with internal and external expectations.
- Strong audit results require evidence, clear priorities, remediation ownership, and follow-through.

---

## Related Notes

- [[../../Foundation of Cybersec/INTRO TO CYBER.md]] - Core security principles and analyst responsibilities
- [[../../Foundation of Cybersec/EVOLUTION OF CYBER.md]] - Threat actors, malware, attacks, and security domains
- [[../../Foundation of Cybersec/PROTECT AGAINST TRV.md]] - Controls, compliance, PII, and security ethics
- [[SECURITY DOMAIN.md]] - CISSP domains and NIST RMF
- [[USE PLAYBOOK]] - Incident response procedures and coordination
