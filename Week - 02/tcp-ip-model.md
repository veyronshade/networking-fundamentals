# TCP/IP Model
**Roadmap:** Week 2 — Networking Foundations II  

## 1. Why the TCP/IP Model Exists

Network communication involves many different jobs. An application creates data, the data must reach the correct application on another device, it may need to cross several networks, and it must finally travel through a physical or wireless medium.

If one protocol tried to perform every job, networking would be extremely difficult to design and troubleshoot. The TCP/IP model separates those jobs into layers. Each layer performs a particular group of functions and works with the layers above and below it.

The TCP/IP model is the practical layered model used to describe communication on modern networks and the internet.

## 2. Protocol, Protocol Suite, Model and Stack

- A **protocol** is an agreed set of rules for communication. Examples include HTTP, TCP, IP and Ethernet.
- The **TCP/IP protocol suite** is the collection of protocols that work together to enable network communication.
- The **TCP/IP model** organizes the functions performed by those protocols into layers.
- A **protocol stack** is the layered implementation of protocols on a device. The term *TCP/IP stack* refers to the TCP/IP protocols working together through these layers.

These terms are related, but they describe different things: the suite is the collection, the model is the organization, and the stack is the working layered implementation.

## 3. The Four TCP/IP Layers

| TCP/IP layer | Main responsibility | Example protocols and technologies |
|---|---|---|
| Application | Provides network functions used by applications and combines the functions of the OSI Application, Presentation and Session layers | HTTP, HTTPS, DNS, DHCP, FTP, SMTP, SSH |
| Transport | Provides communication between application processes; may provide reliability, sequencing and flow control | TCP, UDP |
| Internet | Provides logical addressing and moves packets from the source network to the destination network | IPv4, IPv6, ICMP |
| Network Access | Handles local data-link delivery, framing, MAC addressing and transmission through the medium | Ethernet, Wi-Fi, MAC, ARP |

### Application Layer

The Application layer does not mean that applications such as Chrome or WhatsApp are themselves protocols. Instead, it provides the network rules and services that application processes use to exchange information.

For example, a browser uses HTTP or HTTPS to request a web resource. DNS helps the device translate a domain name into an IP address.

### Transport Layer

The Transport layer provides communication between the correct application processes on the source and destination devices.

- **TCP** provides reliable, ordered delivery. It detects missing data and supports retransmission.
- **UDP** sends data without first creating a reliable connection or guaranteeing delivery.
- Port numbers help identify the sending and receiving application processes.

### Internet Layer

The Internet layer is responsible for logical addressing and delivery across one or more networks.

An IP packet contains:

- Source IP address
- Destination IP address
- Transport-layer data

Routers examine the destination IP address and decide the next network toward which the packet should be forwarded.

### Network Access Layer

The Network Access layer handles delivery over the current local link. On an Ethernet network, it places the IP packet inside an Ethernet frame and uses MAC addresses for local delivery.

This layer answers a local question:

> Which network interface should receive this frame on the current network?

It does not replace IP. IP identifies the logical source and final destination, while the Network Access layer handles delivery across the present link.

## 4. Encapsulation

As data moves down the TCP/IP stack, each layer adds information needed to perform its job. This process is called **encapsulation**.

```text
Application data
      ↓
Transport header + data = TCP segment or UDP datagram
      ↓
IP header + transport data = IP packet
      ↓
Ethernet header + IP packet + trailer = Ethernet frame
      ↓
Bits transmitted through the medium
```

The Ethernet frame does not replace the IP packet. The IP packet becomes the frame's payload.

At the receiving device, the headers and trailer are examined and removed in reverse order. This is called **de-encapsulation**.

Encapsulation occurs in both directions. A request is encapsulated when sent, and the response is separately encapsulated when returned.

## 5. Example: Opening a Website

When a user opens a website, the layers cooperate:

1. The Application layer uses DNS to learn the server's IP address and HTTP/HTTPS to create the web request.
2. The Transport layer uses TCP or UDP as required and identifies the relevant application processes with port numbers.
3. The Internet layer adds the source and destination IP addresses to create an IP packet.
4. The Network Access layer determines the MAC address of the next local hop, places the IP packet inside a frame and transmits it.
5. If the server is remote, routers remove and rebuild the local-link frame at each hop while forwarding the IP packet toward the destination.

The destination IP represents the final destination. The destination MAC represents the next device that must receive the frame on the current local link.

## 6. TCP/IP and OSI Relationship

The OSI model has seven layers, while TCP/IP commonly has four.

- TCP/IP Application combines OSI Application, Presentation and Session.
- TCP/IP Transport corresponds to OSI Transport.
- TCP/IP Internet corresponds to OSI Network.
- TCP/IP Network Access combines OSI Data Link and Physical.

The OSI model gives a more detailed reference for understanding and troubleshooting network functions. TCP/IP describes the practical suite of protocols used on real networks and the internet.

## 7. Why This Matters in Cybersecurity

Layered understanding helps an analyst identify where an event is occurring:

- A suspicious HTTP request concerns the Application layer.
- An unusual TCP connection concerns the Transport layer.
- A malicious or unexpected IP address concerns the Internet layer.
- ARP spoofing, strange MAC addresses and malformed Ethernet frames concern the local Network Access layer.

Tools such as Wireshark expose the headers added by these layers, allowing an analyst to follow communication from the frame through the packet and into the application protocol.

## 8. TCP/IP Model Simple Definition

> The TCP/IP model is a practical layered model that organizes the protocols used for network and internet communication into Application, Transport, Internet and Network Access layers. Each layer performs a specific group of functions, and data is encapsulated as it moves down the stack and de-encapsulated at the destination.

## 9. Key Takeaways

- The TCP/IP suite is a collection of protocols; the TCP/IP model organizes their functions.
- Application protocols create and interpret network messages.
- TCP and UDP provide process-to-process communication.
- IP provides logical addressing and delivery across networks.
- Ethernet and MAC addresses provide delivery across the current local link.
- ARP connects an IPv4 address to the MAC address needed for the next local delivery.
- Encapsulation adds the information required by each layer.

## 10. Self-Testing Questions

1. What is the difference between the TCP/IP protocol suite and TCP/IP model?
2. Which TCP/IP layer contains HTTP and DNS?
3. Which layer adds IP addresses?
4. Which layer creates an Ethernet frame?
5. What becomes the payload of an Ethernet frame?
6. Why can a device need both an IP address and a MAC address?

