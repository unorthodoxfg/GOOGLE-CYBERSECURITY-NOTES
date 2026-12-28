---
title: SIEM and Cybersecurity Tools
tags:
  - cybersecurity
  - siem
  - splunk
  - chronicle
  - logs
  - automation
---

# SIEM and Cybersecurity Tools

Security teams use tools to collect, analyze, monitor, and respond to security events. SIEM tools centralize log data and help analysts identify and prioritize threats, risks, and vulnerabilities.

Related notes: [[../../Foundation of Cybersec/INTRO TO CYBER.md]], [[../../Foundation of Cybersec/CYBERTOOLS & PROGRAMMING.md]], [[SECURITY FRAMEWORK.md]], [[SECURITY DOMAIN.md]]

---

## 1. Security Logs

A **log** is a record of events in an organization's systems or networks.

Common log sources include:

| Log source | Records |
|---|---|
| Firewall log | Allowed or blocked inbound and outbound connections |
| Network log | Devices, connections, and network traffic |
| Server log | Login activity and events related to applications, email, or file services |

Logs provide evidence for investigations, vulnerability management, threat detection, and incident response. Manual review becomes inefficient when organizations generate large volumes of log data.

---

## 2. SIEM Tools

A **security information and event management (SIEM)** tool collects, centralizes, correlates, and analyzes log data.

SIEM tools:

- Monitor security events in real time.
- Generate alerts for suspicious patterns.
- Provide dashboards and searchable records.
- Support investigations and threat hunting.
- Improve the consistency and speed of incident response.

The more systems and services an organization uses, the more log sources and data a SIEM must process. SIEM configurations must be customized to an organization's environment and continuously updated as threats change.

### SIEM dashboards

A dashboard displays security information in charts, graphs, tables, timelines, or alerts.

Analysts use dashboards to:

- Review suspicious login attempts.
- Compare activity with normal behavior.
- Investigate events from a specific user, device, domain, or IP address.
- Prioritize high-risk incidents.
- Track operational and security trends.
- Share relevant metrics with stakeholders.

**Metrics** are technical measurements such as response time, availability, failure rate, and traffic volume.

---

## 3. SIEM Deployment Types

| Type | Characteristics |
|---|---|
| Self-hosted | The organization installs and maintains the tool using its own infrastructure |
| Cloud-hosted | A vendor operates and maintains the service; users access it through the internet |
| Cloud-native | A cloud-first tool designed to use cloud scalability, flexibility, and availability |
| Hybrid | The organization uses both self-hosted and cloud-hosted components |

Organizations choose a deployment type based on infrastructure, cost, expertise, physical data-control requirements, compliance obligations, and risk priorities.

---

## 4. Common SIEM Tools

### Splunk

Splunk provides tools for collecting, searching, monitoring, and analyzing log data.

| Tool | Use |
|---|---|
| **Splunk Enterprise** | Self-hosted log retention, search, monitoring, and analysis |
| **Splunk Cloud** | Cloud-hosted collection and monitoring of log data |

Important Splunk dashboards include:

- **Security posture:** Displays recent security events and whether controls are operating as intended.
- **Executive summary:** Provides an overall view of organizational security trends.
- **Incident review:** Highlights urgent events and displays the timeline of an incident.
- **Risk analysis:** Ranks risk objects such as users, devices, or IP addresses.

### Google Chronicle

**Google Chronicle** is a cloud-native SIEM that retains, analyzes, and searches log data across assets, domains, users, and IP addresses.

Important Chronicle dashboards include:

- **Enterprise insights:** Displays recent alerts and indicators of compromise.
- **Data ingestion and health:** Checks log-source configuration and processing success.
- **IOC matches:** Identifies notable threats and trends over time.
- **Main dashboard:** Provides a high-level event and data-ingestion summary.
- **Rule detections:** Shows the frequency and severity of rule-triggered incidents.
- **User sign-in overview:** Highlights unusual account-access activity.

---

## 5. Open-Source and Proprietary Tools

### Open-source tools

Open-source software is publicly available for use and modification under a defined license.

Examples include:

- **Linux:** An open-source operating system with a command-line interface for managing systems and applications.
- **Suricata:** An open-source network analysis and threat-detection tool that inspects traffic and generates alerts and network logs.

Open-source tools can be customized and improved by a broad community. Their transparency does not make them inherently unsafe or ineffective.

### Proprietary tools

Proprietary tools are owned and controlled by a vendor. Users typically pay for licenses or subscriptions and cannot freely access or modify the source code.

Examples include Splunk and Google SecOps.

Organizations should evaluate open-source and proprietary options based on:

- Security and support requirements
- Cost and licensing
- Customization needs
- Integration
- Compliance
- Staffing and operational expertise

---

## 6. SOAR and Automation

**Security orchestration, automation, and response (SOAR)** uses applications, tools, and workflows to automate repetitive incident-response actions.

Automation can:

- Accelerate response to common incidents.
- Reduce manual effort and human error.
- Correlate actions across security platforms.
- Free analysts to investigate complex incidents.

Automated actions still require appropriate review, testing, access controls, and human oversight.

---

## 7. Playbooks and Metrics

A **playbook** documents the steps for a security or operational process, including evidence to review and actions to take during an incident.

Incident response generally involves:

1. Detecting and identifying the event.
2. Investigating the scope and cause.
3. Containing damage.
4. Recovering affected systems and data.
5. Implementing prevention and lessons learned.

Metrics help analysts assess tool performance and determine whether controls are effective.

---

## 8. Key Terms

| Term | Definition |
|---|---|
| Chronicle | A cloud-native SIEM that retains, analyzes, and searches security data |
| Incident response | The process of identifying, containing, correcting, and learning from a security incident |
| Log | A record of events within systems or networks |
| Metric | A measurement used to evaluate software or security performance |
| Operating system | Software that connects computer hardware with users and applications |
| Playbook | A documented process for performing an operational or incident-response task |
| SIEM | An application that collects and analyzes log data to monitor critical activity |
| SOAR | A platform that uses automation and workflows to coordinate security responses |
| Splunk Enterprise | A self-hosted SIEM and log-analysis platform |
| Splunk Cloud | A cloud-hosted SIEM and log-monitoring platform |

---

## Key Takeaways

- Logs are the evidence SIEM tools collect and analyze.
- SIEM dashboards help analysts identify, investigate, and prioritize security events.
- Splunk and Chronicle provide different hosting and dashboard options.
- Open-source and proprietary tools can both support effective security operations.
- SOAR reduces repetitive manual work but does not replace professional judgment.
- Effective tool selection depends on an organization's infrastructure, controls, compliance, and risk priorities.

## Related Notes

- [[../../Foundation of Cybersec/CYBERTOOLS & PROGRAMMING.md]] - Security logs, playbooks, packet analysis, Linux, Python, SQL, and more tools
- [[../../Foundation of Cybersec/INTRO TO CYBER.md]] - Analyst responsibilities and core security concepts
- [[SECURITY FRAMEWORK.md]] - Controls, audits, and security governance
- [[SECURITY DOMAIN.md]] - Security operations and the CISSP domains
- [[USE PLAYBOOK]] - Incident response playbooks and response phases
