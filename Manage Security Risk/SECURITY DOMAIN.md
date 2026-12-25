---
title: Security Domains, Risks, and Risk Management
tags:
  - cybersecurity
  - cissp
  - security-domains
  - risk-management
  - threats
  - vulnerabilities
  - nist-rmf
---

# Security Domains, Risks, and Risk Management

The CISSP framework organizes cybersecurity work into eight security domains. These domains help teams assign responsibilities, identify control gaps, establish a security posture, and manage risks to organizational assets.

## 1. Security posture

**Security posture** is an organization's ability to defend critical assets and data and respond to change.

A strong security posture depends on:

- Clear security goals and objectives
- Risk mitigation processes
- Compliance with laws and standards
- Business continuity planning
- Effective incident response
- Ethical and professional behavior

## 2. The CISSP security domains

### Domain 1: Security and risk management

This domain defines security goals, risk mitigation processes, compliance requirements, business continuity plans, legal responsibilities, and professional ethics.

Information security, or **InfoSec**, refers to processes that protect information. Related activities include incident response, vulnerability management, application security, cloud security, and infrastructure security.

Example: An organization adjusts how it handles PII to comply with GDPR.

### Domain 2: Asset security

**Asset security** manages the storage, maintenance, retention, backup, and destruction of physical and digital assets.

Analysts protect PII, SPII, intellectual property, devices, office locations, and customer data according to the value and risk associated with each asset.

Example: A hard drive is securely destroyed so that confidential data cannot be recovered.

### Domain 3: Security architecture and engineering

This domain uses effective tools, systems, and processes to protect organizational assets and data.

Important design principles include:

- Shared responsibility
- Threat modeling
- Least privilege
- Defense in depth
- Fail securely
- Separation of duties
- Keeping systems simple
- Zero trust
- Trust, but verify

**Shared responsibility** means everyone participates in lowering risk during system design and operation.

### Domain 4: Communication and network security

This domain manages and secures physical networks, wireless communications, remote access, and cloud communications.

Examples include restricting unsafe network connections, protecting remote workers, and securing on-premises and cloud environments.

### Domain 5: Identity and access management

**Identity and access management (IAM)** ensures that identities are verified and that users receive authorized access to assets.

The four IAM components are:

| Component | Definition |
|---|---|
| Identification | Claiming an identity with a username, access card, or biometric |
| Authentication | Proving an identity with a password, PIN, or MFA |
| Authorization | Granting access based on role or job responsibility |
| Accountability | Recording user actions to support audits and investigations |

The principle of **least privilege** grants only the access needed to complete a task.

### Domain 6: Security assessment and testing

This domain identifies and reduces risks, threats, and vulnerabilities by testing security controls and analyzing security data.

Activities include:

- Penetration testing
- Security control testing
- Security audits
- Vulnerability assessments
- Reviewing and improving user permissions

Testing must verify that controls achieve organizational goals and are configured correctly.

### Domain 7: Security operations

This domain investigates incidents and implements preventive measures.

Common activities include:

- Training and awareness
- Reporting and documentation
- Intrusion detection and prevention
- SIEM monitoring
- Log management
- Incident management
- Playbooks
- Digital forensics
- Lessons learned

Once a breach is identified, teams contain the incident, protect evidence, determine the cause, and implement preventative changes.

### Domain 8: Software development security

This domain integrates secure coding practices throughout the software development life cycle.

Security should be included during:

- Design
- Development
- Testing
- Deployment
- Maintenance
- Release

Secure design reviews, code reviews, application security testing, quality assurance, and penetration testing help prevent vulnerabilities from reaching production.

## 3. Assets

An **asset** is any item perceived as having value to an organization. Assets can be physical or digital.

Digital asset examples:

- PII
- SPII
- Social Security numbers
- Dates of birth
- Bank account numbers
- Mailing addresses
- Intellectual property

Physical asset examples:

- Office spaces
- Servers
- Desktop computers
- Payment kiosks
- Network devices

## 4. Threats, risks, and vulnerabilities

### Threat

A **threat** is any circumstance or event that can negatively affect assets.

Common threats include:

- Insider threats
- Advanced persistent threats
- Social engineering
- Phishing
- Ransomware

### Risk

A **risk** is anything that can affect the confidentiality, integrity, or availability of an asset.

A basic relationship is:

**Risk level = likelihood that a threat exploits an exposure**

Common risk factors include:

- External threat actors
- Internal or former employees
- Vendors and trusted partners
- Legacy systems
- Multiparty risks
- Software that is outdated or noncompliant
- Inadequately managed third-party access

Assets are commonly classified by impact:

| Asset level | Potential impact |
|---|---|
| Low | Little harm to operations, reputation, or finances |
| Medium | Some damage to operations, reputation, or finances |
| High | Severe impact, often involving PII, SPII, intellectual property, or legal obligations |

### Vulnerability

A **vulnerability** is a weakness that a threat can exploit.

Examples include:

- Outdated software or firmware
- Unpatched systems
- Weak passwords
- Unprotected confidential data
- Unsafe network configuration
- Insufficient logging and monitoring
- Excessive or misconfigured user access

Both a threat and a vulnerability must be present for a threat to create risk.

## 5. Common organizational impacts

### Financial impact

An incident can cause:

- Production or service interruption
- Investigation and recovery costs
- System replacement costs
- Legal penalties
- Regulatory fines
- Loss of customers or revenue

### Identity theft

Exposed PII can be used to impersonate individuals or commit financial and identity fraud.

Organizations should minimize data collection, restrict access, protect sensitive data, and retain information only as needed.

### Reputation damage

An exploited vulnerability can lead to:

- Loss of customer trust
- Negative media coverage
- Loss of competitive position
- Contract or regulatory consequences
- Long-term brand damage

## 6. Risk management strategies

| Strategy | Purpose |
|---|---|
| Acceptance | Accept the risk while maintaining business continuity |
| Avoidance | Change plans or processes to eliminate the risk |
| Transference | Shift responsibility to a third party |
| Mitigation | Reduce the likelihood or impact of the risk |

Organizations commonly use the NIST RMF and HITRUST, along with industry standards such as OWASP guidance, to structure risk management.

## 7. NIST Risk Management Framework

The **NIST Risk Management Framework (RMF)** has seven steps:

1. **Prepare:** Establish risk-management activities and controls before an incident.
2. **Categorize:** Determine how confidentiality, integrity, and availability could be affected.
3. **Select:** Choose and document controls that protect the organization.
4. **Implement:** Put controls and security plans into operation.
5. **Assess:** Verify that controls work and meet organizational needs.
6. **Authorize:** Accept and document accountability for remaining risk.
7. **Monitor:** Continuously assess systems, controls, and security goals.

## 8. Ransomware

**Ransomware** is malware that encrypts organizational data and demands payment in exchange for recovery access.

Ransomware can:

- Freeze systems
- Make devices unusable
- Encrypt confidential data
- Interrupt operations
- Lead to ransom negotiations or data leaks

Some ransomware communication and data trade occurs on the dark web.

## 9. Surface, deep, and dark web

| Web layer | Description |
|---|---|
| Surface web | Public content accessible through a standard browser |
| Deep web | Authorized or private content, such as an organization's intranet |
| Dark web | Content requiring special software and often associated with secrecy and criminal activity |

## 10. Key terms

| Term | Definition |
|---|---|
| Assess | Determine whether established controls are implemented correctly |
| Authorize | Accept accountability for security and privacy risk |
| Business continuity | Maintain operations through risk and disaster recovery planning |
| Categorize | Develop processes based on potential impact to CIA principles |
| External threat | A threat originating outside the organization |
| Implement | Put security and privacy plans into operation |
| Internal threat | A trusted employee, former employee, vendor, or partner who poses a risk |
| Monitor | Continuously evaluate systems and security goals |
| Prepare | Perform risk-management activities before a breach |
| Ransomware | Malware that encrypts data and demands payment for restoration |
| Risk | A factor that can affect confidentiality, integrity, or availability |
| Risk mitigation | Procedures that reduce the impact of a risk |
| Security posture | Ability to defend assets and respond to change |
| Select | Choose and document controls |
| Shared responsibility | Everyone takes an active role in lowering security risk |
| Social engineering | Manipulating people to reveal information or grant access |
| Vulnerability | A weakness that a threat can exploit |

## Attachments

- [Course 1 glossary](../Foundation%20of%20Cybersec/course1glossary.docx)

## Related Notes

- [[INTRO TO CYBER]]
- [[EVOLUTION OF CYBER]]
- [[CYBERTOOLS & PROGRAMMING]]
- [[PROTECT AGAINST TRV]]
