# OSI vs TCP/IP Cheat Sheet

**Roadmap:** Week 2 — Networking Foundations II  
**Purpose:** Quick comparison of the OSI reference model and practical TCP/IP model

## 1. Layer Mapping

| OSI layer | TCP/IP layer | Main responsibility | Examples | PDU |
|---|---|---|---|---|
| 7. Application | Application | Provides network functions used by application processes | HTTP, HTTPS, DNS, DHCP, FTP, SMTP, SSH | Data |
| 6. Presentation | Application | Translation, formatting, encryption and compression | TLS concepts, encoding and data formats | Data |
| 5. Session | Application | Establishes, manages and ends communication sessions | Session-management concepts | Data |
| 4. Transport | Transport | Process-to-process delivery, ports, reliability or low-overhead delivery | TCP, UDP | TCP segment / UDP datagram |
| 3. Network | Internet | Logical addressing and delivery between networks | IPv4, IPv6, ICMP | Packet |
| 2. Data Link | Network Access | Framing, MAC addressing, local-link delivery and error detection | Ethernet, Wi-Fi, MAC, ARP* | Frame |
| 1. Physical | Network Access | Transmits bits as electrical, optical or radio signals | Cables, fibre, radio, connectors | Bits |

\*ARP connects IPv4 information with Ethernet MAC information. In this roadmap it is grouped with Network Access because it enables the next local frame to be built.

## 2. Models at a Glance

| OSI model | TCP/IP model |
|---|---|
| Seven layers | Four layers |
| General reference model | Practical model associated with the internet protocol suite |
| Separates Application, Presentation and Session | Combines them into Application |
| Separates Data Link and Physical | Combines them into Network Access |
| Useful for detailed learning and troubleshooting | Describes how real TCP/IP protocols work together |

## 3. Encapsulation Order

```text
Application data
      ↓
TCP segment / UDP datagram
      ↓
IP packet
      ↓
Ethernet frame
      ↓
Bits
```

At the destination, de-encapsulation occurs in reverse:

```text
Bits → Frame → Packet → Segment/Datagram → Application data
```

## 4. Addressing by Layer

| Information | Layer | What it identifies |
|---|---|---|
| Application name or resource | Application | The requested service or data, such as a URL or domain name |
| Port number | Transport | The source or destination application process |
| IP address | Internet / Network | The logical source and final destination across networks |
| MAC address | Network Access / Data Link | The sender and next receiver on the current local link |

## 5. Same Network vs Remote Network

| Same-network destination | Remote-network destination |
|---|---|
| Sender determines that the destination IP is local | Sender determines that the destination IP is outside the local network |
| ARP resolves the destination host's MAC | ARP resolves the default gateway's MAC |
| Frame destination MAC = destination host | First frame destination MAC = default gateway |
| Packet destination IP = destination host | Packet destination IP = remote host |
| Switch forwards the frame locally | Router receives the frame and routes the packet onward |

## 6. Device Decisions

| Device | Main decision information | Main job |
|---|---|---|
| Network interface | Destination MAC and frame validity | Accept or ignore the local frame |
| Ethernet switch | Destination MAC and MAC address table | Forward a frame within the local network |
| Router | Destination IP and routing table | Forward a packet between networks |
| End host | Transport port and application protocol | Deliver the data to the correct application process |

## 7. Core Relationship

```text
HTTP/HTTPS/DNS creates or interprets application data
                    ↓
TCP/UDP carries data between application processes
                    ↓
IP carries the packet toward the final destination network
                    ↓
ARP discovers the MAC needed for the next local delivery
                    ↓
Ethernet carries the packet inside a frame across the local link
```

## 8. One-Sentence Layer Summaries

- **Application:** What network service does the application need?
- **Transport:** Which application process should receive the data, and should delivery be reliable?
- **Internet/Network:** Which logical device and network is the packet trying to reach?
- **Network Access/Data Link:** Which interface should receive the frame on this local link?
- **Physical:** How are the bits transmitted through the medium?

## 9. OSI vs TCP/IP Model Simple Explanation

> The OSI model is a seven-layer reference model that separates networking functions in detail. The TCP/IP model is the practical four-layer model used to organize the protocols of modern network and internet communication. OSI layers 5–7 map to TCP/IP Application, OSI 4 maps to Transport, OSI 3 maps to Internet, and OSI layers 1–2 map to Network Access.

## 10. Self Testing Questions

1. Which three OSI layers are combined into TCP/IP Application?
2. Which two OSI layers are combined into TCP/IP Network Access?
3. At which layer are IP addresses used?
4. At which layer are MAC addresses used?
5. What is the PDU at the Transport, Internet and Network Access layers?
6. For remote communication, why can the destination IP identify the server while the destination MAC identifies the gateway?

