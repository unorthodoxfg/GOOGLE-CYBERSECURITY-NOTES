---
title: Network Architecture
tags:
  - cybersecurity
  - networking
  - network-security
  - cloud
  - tcp-ip
  - osi-model
---

# Network Architecture

## 1. What Is a Network?

A **network** is a group of connected devices that communicate and share data or services.

Devices send information as packets through wired or wireless connections.

| Network type | Purpose |
|---|---|
| **Local area network (LAN)** | Connects devices in a limited area, such as a home, school, or office |
| **Wide area network (WAN)** | Connects networks across a larger geographic area |
| **Internet** | A global network of interconnected networks |

---

## 2. Network Addresses

| Address | Purpose |
|---|---|
| **IP address** | Identifies a host or network for routing data between networks |
| **MAC address** | Identifies a network interface on a local network link |
| **Public IP address** | Identifies a network to the internet and is assigned by an internet service provider |
| **Private IP address** | Identifies devices within a local network and is not directly routable from the internet |

### IP address versions

- **IPv4** uses four decimal numbers separated by periods, such as `198.51.100.0`.
- IPv4 has about 4.3 billion possible addresses.
- IPv4 address exhaustion led to the development of **IPv6**.
- **IPv6** uses eight groups of hexadecimal characters separated by colons, such as `2002:0db8::ff21:0023:1234`.
- IPv6 provides a much larger address space and can reduce some private-address collisions found in IPv4.

### MAC addresses

A MAC address is a unique alphanumeric identifier assigned to a network interface. A switch reads destination MAC addresses and uses a MAC address table to forward frames toward the correct local port.

---

## 3. Common Network Devices

| Device | Function |
|---|---|
| **Endpoint** | An end-user or connected device, such as a computer, phone, or printer |
| **Server** | Provides data or services to clients |
| **Firewall** | Filters incoming and outgoing traffic using configured rules |
| **Hub** | Broadcasts received traffic to every connected port |
| **Switch** | Forwards local traffic toward the intended device using MAC addresses |
| **Router** | Connects networks and forwards packets using IP routing information |
| **Modem** | Connects a local network to an internet service provider |
| **Wireless access point (WAP)** | Allows wireless devices to join a network |

Servers include DNS, file, mail, and web servers. Routers may also include firewall features. Although useful, a firewall is only one part of a complete defense strategy.

---

## 4. Network Diagrams

A **network diagram** maps devices and how they connect.

Analysts and network administrators use diagrams to:

- Understand network architecture.
- Identify important systems and trust boundaries.
- Plan monitoring and security controls.
- Investigate incidents and troubleshoot failures.

Diagrams should reflect the actual network and be updated as the environment changes.

---

## 5. Packets and Network Performance

Packets contain addressing and control information used to move data across a network.

| Term | Meaning |
|---|---|
| **Data packet** | A basic unit of information sent between devices |
| **Datagram** | A packet used by connectionless protocols such as UDP |
| **Bandwidth** | Maximum data transmission capacity, measured in bits per second |
| **Speed** | The rate at which a device sends or receives data |
| **Throughput** | Data successfully transferred over time |
| **Latency** | Time required for data to travel between endpoints |
| **Packet loss** | Packets that fail to reach their destination |

Unexpected performance changes may indicate congestion, a fault, or a security issue. They are investigation signals, not proof of an attack.

### Packet sniffing

**Packet sniffing** captures and inspects network packets for troubleshooting or security monitoring.

Analysts should use authorized tools and follow privacy, evidence-handling, and organizational procedures.

---

## 6. IPv4 Packet Structure

An IPv4 packet is divided into a header and a data section.

- The header contains routing and protocol information.
- The data section contains the transmitted message, such as web or email data.
- An IPv4 header ranges from 20 to 60 bytes.
- The maximum size of an IPv4 packet is 65,535 bytes.
- Larger transmissions may be divided into fragments and reassembled at the destination.

| Header field | Purpose |
|---|---|
| **Version** | Identifies the IP version used by the packet |
| **Header length** | Indicates where the header ends and data begins |
| **Type of service** | Helps routers prioritize delivery |
| **Total length** | Gives the complete packet length, including header and data |
| **Identification** | Identifies fragments belonging to the original packet |
| **Flags** | Provides fragmentation information |
| **Fragmentation offset** | Indicates where a fragment belongs in the original packet |
| **Time to live (TTL)** | Limits how many routers can forward the packet |
| **Protocol** | Identifies the protocol used for the packet data |
| **Header checksum** | Helps detect corruption in the IPv4 header |
| **Source IP address** | Identifies the sending device |
| **Destination IP address** | Identifies the destination device |
| **Options** | Provides optional routing and security information |

Analyzing packet fields can reveal a packet's source, destination, protocol, and routing behavior. This information can help analysts assess security implications.

---

## 7. TCP/IP Model

The **TCP/IP model** is a four-layer framework that describes how network communication is organized.

| Layer | Main purpose | Examples |
|---|---|---|
| **Application** | Provides network services used by applications | HTTP, HTTPS, DNS, SMTP, SSH |
| **Transport** | Carries data between application endpoints | TCP, UDP |
| **Internet** | Addresses and routes packets between networks | IP, ICMP |
| **Network access** | Moves data across a local network link | Ethernet, Wi-Fi, ARP |

### Network access layer

The network access layer covers local link addressing and physical transmission.

- Ethernet and Wi-Fi operate at this layer.
- The **Address Resolution Protocol (ARP)** maps an IPv4 address to a MAC address on a local network.

### Internet layer

The internet layer handles IP addressing and routing between networks.

- **IP** provides addressing and routing but does not guarantee delivery.
- **ICMP** carries error and diagnostic messages, such as destination unreachable and time exceeded.

### Transport layer

The transport layer carries data between services on hosts. Port numbers identify transport endpoints.

- **Transmission Control Protocol (TCP)** is connection-oriented and supports ordered, reliable delivery through acknowledgments and retransmission.
- **User Datagram Protocol (UDP)** is connectionless and does not guarantee delivery or ordering.

### Application layer

| Protocol | Purpose |
|---|---|
| **HTTP/HTTPS** | Transfers web content; HTTPS encrypts the connection with TLS |
| **DNS** | Resolves domain names to IP addresses |
| **SMTP** | Transfers email between mail systems |
| **SSH** | Provides secure remote access |
| **FTP** | Transfers files but does not encrypt data by default |

Application protocols rely on lower layers to move data across the network.

---

## 8. OSI Model

The **Open Systems Interconnection (OSI) model** is a seven-layer reference model used to describe network communication.

| Layer | Name | Main purpose |
|---|---|---|
| **7** | Application | Network services used by applications |
| **6** | Presentation | Data formatting, compression, and encryption |
| **5** | Session | Establishes, manages, and ends communication sessions |
| **4** | Transport | Delivers data between hosts and manages transport behavior |
| **3** | Network | Routes packets between networks using logical addresses |
| **2** | Data link | Moves frames across a local link using MAC addresses |
| **1** | Physical | Transmits bits through cables or radio signals |

### Mapping TCP/IP to OSI

| TCP/IP layer | Corresponding OSI layers |
|---|---|
| Application | Application, Presentation, Session (7–5) |
| Transport | Transport (4) |
| Internet | Network (3) |
| Network access | Data link and Physical (2–1) |

This mapping is a practical guide rather than a strict one-to-one match.

---

## 9. Cloud Networking

**Cloud computing** uses remote servers, applications, storage, and network services hosted by a cloud service provider rather than relying only on local equipment.

### Cloud service models

| Model | Responsibility |
|---|---|
| **Software as a service (SaaS)** | The provider operates an application used remotely |
| **Infrastructure as a service (IaaS)** | The provider supplies configurable computing, storage, and networking resources |
| **Platform as a service (PaaS)** | The provider supplies a platform and tools for developing and running applications |

### Cloud environments

- A **hybrid cloud** combines cloud services with on-premises systems.
- A **multi-cloud** environment uses services from more than one cloud provider.

### Software-defined networking

**Software-defined networking (SDN)** uses software to configure and manage network behavior. Cloud platforms can provide virtual switches, routers, and firewalls.

### Cloud benefits and tradeoffs

- **Scalability:** Resources can adjust to demand.
- **Cost:** Organizations can pay for services as they use them.
- **Availability:** Providers offer resilient services, but outages and service dependencies still require planning.
- **Security responsibility:** Providers and customers share responsibility. Customers must secure identities, data, configurations, and connections.

---

## 10. Network Security Analyst Focus

When reviewing a network or an alert, an analyst may:

- Compare observed traffic with an approved network diagram and normal behavior.
- Review logs and packet metadata for source, destination, protocol, and timing.
- Check that firewalls and other controls match approved requirements.
- Investigate unusual traffic patterns while considering benign causes.
- Use the TCP/IP and OSI models to identify the affected layer.
- Escalate suspected incidents and follow evidence-handling procedures.

---

## 11. Key Takeaways

- Networks connect endpoints and services through wired or wireless links.
- Switches forward frames within local networks; routers forward packets between networks.
- Firewalls filter traffic, while network diagrams explain systems and trust boundaries.
- IPv4 and IPv6 provide network addressing, while MAC addresses identify local interfaces.
- TCP/IP and OSI are conceptual models used for analysis and troubleshooting.
- Cloud and software-defined networks increase flexibility but still require identity, configuration, and access management.
- Packet measurements and inspection should always be interpreted in context.

---

## Related Notes

- [[Foundation of Cybersec/INTRO TO CYBER]]
- [[Foundation of Cybersec/EVOLUTION OF CYBER]]
- [[Foundation of Cybersec/CYBERTOOLS & PROGRAMMING]]
- [[Foundation of Cybersec/PROTECT AGAINST TRV]]
- [[Manage Security Risk/SECURITY DOMAIN]]
- [[Manage Security Risk/SECURITY FRAMEWORK]]
