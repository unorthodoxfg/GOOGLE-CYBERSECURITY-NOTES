---
title: Cybersecurity Tools and Programming
tags:
  - cybersecurity
  - tools
  - siem
  - programming
  - linux
  - sql
  - python
  - portfolio
---

# Cybersecurity Tools and Programming

Cybersecurity tools help analysts monitor systems, investigate activity, automate repetitive work, and reduce risk. Organizations choose tools based on their security needs, technical environment, staffing, and compliance requirements.

## 1. Security Logs

A **log** is a record of events that occur within an organization's systems.

Examples include:

- Employee sign-in activity
- Application access
- Network connections
- System errors
- Security alerts

Logs are useful evidence for identifying vulnerabilities, suspicious activity, and potential security breaches. However, large volumes of logs can take hours or days to review manually.

## 2. Security Information and Event Management

A **security information and event management (SIEM) tool** collects and analyzes log data from multiple sources to monitor critical activity.

SIEM tools:

- Centralize and correlate security data.
- Generate alerts for specific threats or risky patterns.
- Provide dashboards for visual analysis.
- Support incident investigation and proactive threat searches.
- Help security teams prevent, detect, and react to threats.

Common SIEM tools include **Splunk Enterprise** and **Google Chronicle**.

| Tool | Hosting and purpose |
|---|---|
| Splunk Enterprise | A self-hosted data analysis platform for retaining, analyzing, and searching organization log data |
| Google Chronicle | A cloud-native SIEM that stores and analyzes security data |

Cloud-native tools can deliver updates and features quickly. Organizations choose hosting and tool configurations based on expertise, cost, compliance needs, and risk priorities.

## 3. Playbooks

A **playbook** is a documented process that explains how to perform a security or operational task. Playbooks guide analysts before, during, and after a security incident and help teams follow consistent procedures.

Playbooks may cover:

- Incident response
- Compliance reviews
- Access management
- Forensic investigations
- Evidence handling

### Chain of custody playbook

**Chain of custody** documents evidence possession and control throughout an incident.

- Record who collected, received, or transferred evidence.
- Record what evidence exists and where it is stored.
- Record every transfer and maintain an audit trail.
- Keep evidence secure and limit access to authorized personnel.

### Protecting and preserving evidence

Digital evidence can be fragile or volatile. The **order of volatility** prioritizes the preservation of data most likely to be lost first.

Best practice:

1. Preserve volatile evidence before it disappears.
2. Make and verify evidence copies.
3. Conduct the investigation on copies.
4. Use documented procedures to prevent evidence alteration.
5. Escalate legal or evidence-handling questions when required.

## 4. Network Protocol Analyzers

A **network protocol analyzer**, also called a **packet sniffer**, captures and analyzes network traffic.

Common tools include:

- **tcpdump**
- **Wireshark**

These tools help analysts examine packets, network behavior, protocols, and signs of suspicious communication. Packet analysis complements SIEM monitoring and incident investigation.

## 5. Operating Systems

An **operating system** provides the interface between computer hardware and the user.

Common operating systems include:

- Linux
- macOS
- Windows

### Linux

**Linux** is an open-source operating system that primarily uses a command-line interface. Open source means the source code is publicly available for use and contribution.

Linux is not a programming language. It supports text-based commands that allow users to:

- Navigate and manage the file system.
- Inspect system and application logs.
- Manage processes and permissions.
- Automate security tasks.

Entry-level analysts commonly use Linux commands to investigate unusual activity, such as unusually high network traffic.

## 6. Programming and Automation

**Programming** creates a specific set of instructions for a computer to execute tasks.

**Automation** uses technology to reduce manual effort and human error in common, repetitive work. Automation can save significant time and improve consistency, but its instructions still require appropriate review and testing.

### Python

**Python** is used to perform repetitive, time-consuming, or detail-intensive security tasks. Analysts may use it to:

- Parse log or text files.
- Automate repeated checks.
- Process and analyze datasets.
- Support security investigations and reporting.

### SQL

**Structured Query Language (SQL)** creates, interacts with, and requests information from databases.

A **database** is an organized collection of data. A **data point** is a specific piece of information.

Analysts use SQL to filter and retrieve records from potentially very large datasets, identify patterns, and support investigations.

## 7. Additional Security Tools

### Web vulnerability

A **web vulnerability** is a flaw in a web application that a threat actor could exploit to gain unauthorized access, steal data, or deploy malware.

Organizations can track high-risk web application issues using the OWASP Top 10.

### Antivirus software

**Antivirus software**, also called anti-malware, prevents, detects, and removes malware and viruses. Some products scan memory or files for patterns associated with malicious software.

### Intrusion detection system

An **intrusion detection system (IDS)** monitors system activity and alerts analysts to possible intrusions. It may inspect network packets, unauthorized access attempts, theft, or unusual behavior.

### Encryption

**Encryption** converts readable plaintext into encoded ciphertext so unauthorized users cannot read the data. The primary security goal is **confidentiality**.

Encryption and encoding serve different purposes:

- Encryption protects data confidentiality.
- Encoding changes data representation to enable sharing between systems using public algorithms.

### Penetration testing

**Penetration testing** is an authorized simulation of attacks used to identify vulnerabilities in systems, networks, websites, applications, and processes.

It evaluates potential weaknesses and threats before a real threat actor exploits them.

## 8. Cybersecurity Portfolio

A cybersecurity portfolio demonstrates practical education, skills, and knowledge. It can include professional documents, security audits, network analysis, Linux work, SQL queries, vulnerability assessments, incident journals, scripts, and resumes.

Portfolio options include:

- A documents folder
- Google Drive or Dropbox
- Google Sites
- A Git repository such as GitHub or GitLab

Do not include private, copyrighted, or proprietary information. Keep portfolio sites private until they are complete and ready to share.

### Professional statement materials

- [Professional statement outline](./ycHXR8sxRVaBUtZtDdKGzg_56029f0de6ce408aaa48eabc9a6515f1_Professional-statement-outline.docx)
- [Refine your professional statement](./puk2EvvXQNSPz-Z7xL7s5g_e598db864e4e457cb9e1eb18967488f1_Refine-your-professional-statement.docx)
- [Professional statement exemplar](./IH327Q-mQY6Cu24XQq1oSA_15b500be504a41dd9cb06f28896300f1_Professional-statement-exemplar.docx)

A strong professional statement:

- Is brief and authentic.
- States strengths, values, interests, and career goals.
- Explains how the candidate can support organizational security goals.
- Is updated as skills and knowledge grow.

## Related Notes

- [[INTRO TO CYBER]]
- [[EVOLUTION OF CYBER]]
- [[PROTECT AGAINST TRV]]
- [[SECURITY DOMAIN]]
- [[../Manage Security Risk/SECURITY FRAMEWORK]]
- [[../Manage Security Risk/INTRO CYBER TOOL]]
