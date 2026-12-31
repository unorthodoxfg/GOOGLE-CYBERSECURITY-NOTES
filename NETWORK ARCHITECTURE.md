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

## What Is a Network?

A **network** is a group of connected devices that communicate and share data or services. Devices connect over wired or wireless links and send information as **packets**.

- A **local area network (LAN)** covers a limited area, such as a home, school, or office.
- A **wide area network (WAN)** connects networks over a larger geographic area.
- The internet is a global network of interconnected networks.

Devices use different addresses for communication:

- An **IP address** identifies a host or network for routing between networks.
- A **media access control (MAC) address** identifies a network interface on its local link.

## Common Network Devices

### Endpoints and servers

Computers, phones, printers, and other connected devices are **endpoints**. A **server** provides data or services to **clients**, which send requests. Examples include DNS, file, and mail servers.

### Firewalls

A **firewall** monitors and filters network traffic according to configured rules. Firewalls can restrict incoming and outgoing traffic, but they are only one part of a defense strategy.

### Hubs and switches

- A **hub** repeats received traffic to all connected ports. This can expose traffic to devices that do not need it, so hubs are uncommon in modern networks.
- A **switch** forwards traffic within a local network toward the intended device, using MAC address information.

### Routers

A **router** connects different networks and forwards packets based on IP routing information. It selects a path toward the destination network. Some routers also provide firewall features.

### Modems and wireless access points

- A **modem** connects a local network to an internet service provider (ISP) by translating signals used by the ISP connection. Modems are often combined with routers in home equipment.
- A **wireless access point (WAP)** provides Wi-Fi connectivity, allowing wireless devices to join a network.

## Network Diagrams

A **network diagram** maps devices and how they connect. Analysts and network administrators use diagrams to understand network architecture, identify important systems and trust boundaries, and plan monitoring and protection.

Common diagram elements include endpoints, servers, switches, routers, firewalls, wireless access points, and connections between them. Diagrams should reflect the actual network and be updated as it changes.

## Cloud Networking

**Cloud computing** uses remote servers, applications, and network services hosted by a cloud service provider (CSP), rather than relying only on equipment at an organization's own site.

A CSP operates data centers and offers services through APIs and web consoles. Organizations may use cloud services for computing, storage, applications, and networking.

### Cloud service models

- **Software as a service (SaaS):** The CSP operates an application that customers use remotely.
- **Infrastructure as a service (IaaS):** The CSP provides configurable computing, storage, and networking resources.
- **Platform as a service (PaaS):** The CSP provides a platform and tools for building and running applications.

### Hybrid and multi-cloud environments

- A **hybrid cloud** combines cloud services with an organization's on-premises systems.
- A **multi-cloud** environment uses services from more than one CSP.

Organizations choose these arrangements for flexibility, cost, control, or availability. They still need to manage identity, access, configuration, and network security across each environment.

### Software-defined networking

**Software-defined networking (SDN)** uses software to configure and manage network behavior. Cloud platforms can provide virtual switches, routers, and firewalls. SDN can make network changes more flexible and centralized, but configurations and access controls still need careful management.

### Cloud benefits and tradeoffs

- **Scalability:** Resources can be adjusted as demand changes.
- **Cost:** Organizations can pay for services they use instead of purchasing all infrastructure up front.
- **Availability:** Providers may offer resilient services, but organizations must understand service dependencies and plan for outages.
- **Security responsibility:** Cloud providers and customers have different responsibilities. Customers still need to secure identities, data, configurations, and connections.

## Packets and Network Performance

Packets carry data across a network. They contain addressing and control information used to deliver their contents. Routers use IP information to forward packets between networks; local network devices use link-layer information to deliver them on a local segment.

- **Bandwidth** is the capacity of a connection to carry data over time.
- **Throughput** is the amount of data successfully transferred over time.
- **Latency** is the time it takes data to travel between endpoints.
- **Packet loss** occurs when packets fail to reach their destination.

Unexpected changes in these measures may indicate congestion, a fault, or a security issue. They are signals to investigate, not proof of an attack by themselves.

**Packet sniffing** is capturing and inspecting network packets. It can help with troubleshooting and security monitoring. Analysts should use authorized tools and follow privacy and evidence-handling requirements.

## TCP/IP Model

The **TCP/IP model** is a four-layer framework for describing how network communication is organized. It helps network professionals discuss where a problem or security event may be occurring.

| Layer | Main purpose | Examples |
|---|---|---|
| **Application** | Provides network services used by applications | HTTP, DNS, SMTP, SSH |
| **Transport** | Carries data between application endpoints and uses port numbers | TCP, UDP |
| **Internet** | Addresses and routes packets between networks | IP, ICMP |
| **Network access** | Moves data across the local network link | Ethernet, Wi-Fi, ARP |

### Network access layer

This layer covers communication on a local network link, including link-level addressing and the physical means of transmission. Ethernet and Wi-Fi operate here. The **Address Resolution Protocol (ARP)** helps map an IPv4 address to a MAC address on a local network.

### Internet layer

This layer handles IP addressing and packet routing between networks.

- **Internet Protocol (IP)** provides addressing and routing for packets. IP itself does not guarantee delivery.
- **Internet Control Message Protocol (ICMP)** carries error and diagnostic messages, such as reports about unreachable destinations.

### Transport layer

The transport layer carries data between services on hosts. Port numbers identify transport-layer endpoints.

- **Transmission Control Protocol (TCP)** is connection-oriented and provides ordered, reliable delivery through mechanisms such as acknowledgments and retransmission.
- **User Datagram Protocol (UDP)** is connectionless and does not guarantee delivery or ordering. It can suit applications that prioritize low delay or handle reliability themselves.

### Application layer

This layer includes protocols used by applications and services. Examples include:

- **HTTP/HTTPS:** Web communication; HTTPS protects the connection using TLS.
- **DNS:** Resolves domain names to IP addresses.
- **SMTP:** Sends email between mail systems.
- **SSH:** Provides secure remote access.
- **FTP:** Transfers files, but does not encrypt data by default.

Application protocols rely on lower layers to move data across the network.

## OSI Model

The **Open Systems Interconnection (OSI) model** is a seven-layer reference model used to describe network communication. It gives network and security teams a shared vocabulary for troubleshooting and discussing where a function occurs.

| Layer | Name | Main purpose |
|---|---|---|
| **7** | Application | Network services used by applications |
| **6** | Presentation | Data representation, formatting, compression, and encryption functions |
| **5** | Session | Establishes, manages, and ends communication sessions |
| **4** | Transport | Delivers data between hosts and manages segmentation and transport behavior |
| **3** | Network | Routes packets between networks using logical addresses |
| **2** | Data link | Moves frames across a local link using link-layer addressing |
| **1** | Physical | Transmits bits through physical media, such as cables or radio signals |

### Mapping TCP/IP to OSI

The models describe communication at different levels of detail. A common mapping is:

| TCP/IP layer | Corresponding OSI layers |
|---|---|
| Application | Application, Presentation, Session (7–5) |
| Transport | Transport (4) |
| Internet | Network (3) |
| Network access | Data link and Physical (2–1) |

This mapping is a practical guide rather than a strict one-to-one match. Protocol implementations and troubleshooting boundaries can span multiple layers.

## Network Security Analyst Focus

When reviewing a network or an alert, an analyst may:

- Compare observed traffic with the expected network diagram and normal behavior.
- Review logs and packet metadata to understand source, destination, protocol, and timing.
- Check that firewalls and other controls match approved requirements.
- Investigate unusual traffic patterns while considering benign causes such as configuration changes or high demand.
- Use the TCP/IP and OSI models to describe where a communication problem or suspicious activity may occur.
- Escalate suspected incidents and follow the organization's response and evidence-handling procedures.

## Key Takeaways

- Networks connect endpoints and services through wired or wireless links.
- Switches forward traffic within local networks; routers forward traffic between networks.
- Firewalls filter traffic, while diagrams help explain how systems and controls fit together.
- Cloud and SDN services make network resources more flexible but do not remove the need for security management.
- TCP/IP and OSI are conceptual models that help describe network communication and troubleshoot issues.
- Traffic measurements and packet inspection support analysis, but should be interpreted in context.

## Related Notes

- [[Foundation of Cybersec/INTRO TO CYBER]]
- [[Foundation of Cybersec/EVOLUTION OF CYBER]]
- [[Foundation of Cybersec/CYBERTOOLS & PROGRAMMING]]
- [[Foundation of Cybersec/PROTECT AGAINST TRV]]
- [[Manage Security Risk/SECURITY DOMAIN]]
- [[Manage Security Risk/SECURITY FRAMEWORK]]
