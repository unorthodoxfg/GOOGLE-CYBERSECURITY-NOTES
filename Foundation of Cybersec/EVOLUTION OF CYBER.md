---
title: Evolution of Cybersecurity
tags:
  - cybersecurity
  - malware
  - social-engineering
  - security-history
---

# Evolution of Cybersecurity

## 1. Why Study Past Attacks?

Modern attacks often reuse or adapt older techniques. Studying past incidents helps security analysts:

- Recognize attack patterns.
- Investigate incidents.
- Improve preventive controls.
- Explain risk to technical and nontechnical audiences.

---

## 2. Core Terms

| Term | Definition |
|---|---|
| **Threat** | A circumstance or event that could negatively affect assets |
| **Threat actor** | A person or group that presents a security risk |
| **Malware** | Software designed to harm devices or networks |
| **Computer virus** | Malicious code that attaches to files or programs and spreads when an infected file is used |
| **Worm** | Malware that replicates and spreads between systems without needing a host file |
| **Social engineering** | Manipulating people into revealing information, granting access, or taking unsafe actions |
| **Phishing** | Deceptive digital communication used to reveal sensitive information or deploy malicious software |
| **Hacker** | A person who uses technical skills to gain access to computer systems, networks, or data |

---

## 3. Early Malware

### Brain Virus (1986)

The Alvi brothers created the Brain virus to track unauthorized copies of medical software. It infected computers running pirated copies and spread through floppy disks inserted into those computers.

The virus was not intended to destroy data or hardware, but it spread internationally and disrupted computer use. It demonstrated that software can have unintended consequences beyond its original purpose.

### Morris Worm (1988)

Robert Morris created a program intended to estimate the size of the internet. It did not reliably track systems it had already reached, so it repeatedly infected some computers.

- Approximately 6,000 computers were affected, or about 10% of the internet at the time.
- Excessive resource use caused many systems to slow down or crash.
- The incident contributed to the creation of Computer Emergency Response Teams (CERTs) to coordinate responses to computer security incidents.

---

## 4. Attacks in the Internet Era

As internet access expanded, malware could spread online without relying on physical media.

### LoveLetter or ILOVEYOU Attack (2000)

The LoveLetter malware arrived in an email with the subject **“I Love You”** and an attachment named **“Love Letter For You.”** When opened, it used the victim's address book to send copies of itself and could collect passwords and other information.

The attack spread rapidly by exploiting trust in messages that appeared to come from known contacts. It demonstrated how social engineering can help malware spread.

### Equifax Data Breach (2017)

Attackers accessed more than 143 million customer records at the credit reporting agency Equifax.

Exposed information included:

- Social Security numbers
- Birth dates
- Driver's license numbers
- Addresses
- Credit card numbers

The breach involved failures to address known vulnerabilities. Equifax later agreed to a settlement of up to $700 million with U.S. authorities and consumers. The incident highlighted timely patching, vulnerability management, and the protection of personally identifiable information (PII).

---

## 5. Common Social Engineering Techniques

| Technique | Description |
|---|---|
| **Business Email Compromise (BEC)** | A threat actor impersonates a trusted person or organization to obtain money or sensitive information |
| **Spear phishing** | A targeted phishing attempt aimed at a particular person or group |
| **Whaling** | Spear phishing that targets senior executives or other high-profile individuals |
| **Vishing** | Social engineering conducted over voice calls or voice communication |
| **Smishing** | Social engineering conducted through text messages |
| **Social media phishing** | Collecting information about a target on social media before initiating an attack |
| **Watering-hole attack** | Compromising a website frequently visited by a targeted group |
| **USB baiting** | Leaving removable media for someone to find and connect to a device or network |
| **Physical social engineering** | Impersonating an employee, customer, or vendor to gain unauthorized physical access |

Social engineering often uses authority, intimidation, social proof, scarcity, familiarity, trust, or urgency. Unusual requests should be paused and verified, especially requests involving credentials, money, sensitive data, or immediate action.

---

## 6. Types of Attacks

### Password attacks

A password attack attempts to gain access to password-secured devices, systems, networks, or data.

Examples include:

- Brute-force attacks
- Rainbow table attacks

Password attacks belong primarily to the **communication and network security** domain.

### Social engineering attacks

Social engineering exploits human error to obtain private information, access, or valuables.

Examples include:

- Phishing
- Smishing
- Vishing
- Spear phishing
- Whaling
- Social media phishing
- Business Email Compromise
- Watering-hole attacks
- USB baiting

### Physical attacks

A physical attack affects digital and physical environments.

Examples include:

- Malicious USB cables
- Malicious flash drives
- Card cloning and skimming

Physical attacks primarily belong to the **asset security** domain.

### Adversarial artificial intelligence

Adversarial AI manipulates artificial intelligence and machine learning technology to conduct attacks more efficiently.

It relates to both the **communication and network security** and **identity and access management** domains.

### Supply-chain attacks

A supply-chain attack targets systems, applications, hardware, or software to locate a vulnerability where malware can be deployed.

Because products pass through multiple third parties, a breach can occur at any point in the supply chain. These attacks can relate to several domains, including:

- Security and risk management
- Security architecture and engineering
- Security operations

### Cryptographic attacks

A cryptographic attack targets secure communication between a sender and an intended recipient.

Examples include:

- Birthday attacks
- Collision attacks
- Downgrade attacks

Cryptographic attacks belong primarily to the **communication and network security** domain.

---

## 7. CISSP Security Domains

The Certified Information Systems Security Professional (CISSP) framework organizes security work into eight domains. The domains are related, so gaps in one domain can affect the organization as a whole.

| Domain | Primary focus |
|---|---|
| **1. Security and risk management** | Security goals, risk mitigation, compliance, business continuity, and the law |
| **2. Asset security** | Protecting, storing, maintaining, retaining, and securely destroying digital and physical assets |
| **3. Security architecture and engineering** | Using effective tools, systems, and processes to optimize data security |
| **4. Communication and network security** | Securing physical networks and wireless communications |
| **5. Identity and access management** | Managing identities and controlling access to physical and logical assets |
| **6. Security assessment and testing** | Testing controls, analyzing data, and conducting audits |
| **7. Security operations** | Investigating incidents and implementing preventive measures |
| **8. Software development security** | Applying secure coding practices throughout the software development life cycle |

Example responsibilities:

- Update policies to comply with regulations such as HIPAA.
- Securely dispose of old equipment and confidential information.
- Configure and maintain firewalls.
- Restrict access to unsecured wireless networks.
- Review employee keycard and system permissions.
- Audit user access to sensitive information.
- Respond to unknown devices connected to an internal network.
- Advise software teams on secure password policies and data protection.

---

## 8. Types of Threat Actors

### Advanced persistent threats

Advanced persistent threats (APTs) have significant expertise and can access an organization's network without authorization. They often research targets in advance and remain undetected for extended periods.

Possible motivations include:

- Damaging critical infrastructure
- Gaining intellectual property
- Stealing trade secrets or patents

### Insider threats

Insider threats abuse authorized access to obtain data or harm an organization.

Possible motivations include:

- Sabotage
- Corruption
- Espionage
- Unauthorized data access or data leaks

### Hacktivists

Hacktivists use digital technology to accomplish political or social goals.

Possible goals include:

- Demonstrations
- Propaganda
- Social change campaigns
- Fame

---

## 9. Hacker Types

| Hacker type | Description |
|---|---|
| **Authorized hacker** | An ethical hacker who follows a code of ethics and the law to assess organizational risk |
| **Semi-authorized hacker** | A researcher who searches for vulnerabilities but does not exploit them |
| **Unauthorized hacker** | An unethical or malicious threat actor who seeks to steal or sell confidential data |

Other threat actors may include:

- New or unskilled threat actors seeking to learn, seek revenge, or exploit weaknesses using existing malware or scripts.
- Contracted hackers completing legal or illegal work for payment.
- Vigilante hackers who attempt to protect others from unethical hackers.

---

## 10. Incident Response Reminder

During a suspected breach:

- Follow the organization's incident response plan.
- Contain ongoing harm.
- Preserve relevant evidence.
- Escalate to the appropriate response team.
- Avoid unauthorized actions that could destroy evidence or disrupt recovery.

---

## 11. Key Takeaways

- Malware can spread through removable media, networks, and internet services.
- People and trust are often targeted alongside technical systems.
- Unpatched known vulnerabilities can lead to serious data breaches.
- Security awareness, timely maintenance, and coordinated incident response reduce risk.
- Historical patterns can help analysts recognize and investigate new incidents.
- CISSP domains describe how security responsibilities can be organized.
- Security teams must understand multiple domains because domains are connected.
- Entry-level analysts do not need to master every domain immediately.

---

## Related Notes

- [[INTRO TO CYBER]] - CIA principles, analyst responsibilities, PII, and phishing
- [[CYBERTOOLS & PROGRAMMING]] - Common security tools and practical analyst skills
- [[PROTECT AGAINST TRV]] - Controls, frameworks, compliance, PII handling, and security ethics
- [[../NETWORK ARCHITECTURE]] - Network communication, devices, protocols, and the TCP/IP and OSI models
