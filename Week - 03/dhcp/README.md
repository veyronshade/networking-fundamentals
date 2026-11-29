# DHCP and DORA

**DHCP:** Dynamic Host Configuration Protocol  
**Roadmap:** Week 3 - Networking Foundations III  
**TCP/IP position:** Application layer  
**Activity:** Cisco Networking Academy - Networking Basics  
**Practical tool:** Cisco Packet Tracer

## 1. The Problem DHCP Solves

Before a device can communicate over an IPv4 network, it needs the appropriate IP configuration. This normally includes an IP address, a subnet mask and, where required, a default gateway and DNS server information.

These settings can be entered manually, but configuring every device individually becomes time-consuming as the network grows. Incorrect settings or duplicate IP addresses can also cause connectivity problems.

DHCP allows devices to obtain their network configuration automatically from a DHCP server instead of requiring each device to be configured manually.

## 2. How DHCP Assigns Network Configuration

A DHCP client requests network configuration from a DHCP server. The server manages a pool of available IP addresses and assigns an address to a client for a specified period known as a **lease**.

| Configuration | Purpose |
|---|---|
| IPv4 address | Identifies the device logically on the network |
| Subnet mask | Identifies the network and host portions of the IP address |
| Default gateway | Allows the device to communicate with other networks |
| DNS server | Provides name-resolution services |
| Lease duration | Determines how long the assigned address can be used before renewal is required |

The DHCP server does not have to be the default gateway. In my Packet Tracer practical, the home router performed both roles.

## 3. The DORA Process

DORA describes the four main DHCP messages exchanged when a client initially obtains an IPv4 lease.

### Step 1: Discover

The client broadcasts a DHCP Discover message to locate available DHCP servers because it does not yet have the required network configuration.

### Step 2: Offer

A DHCP server responds with an offer containing an available IPv4 address and other network configuration information.

### Step 3: Request

The client sends a DHCP Request message to indicate which offer it has selected and request the proposed address.

### Step 4: Acknowledge

The selected DHCP server sends a DHCP Acknowledgement (ACK), confirming the lease and associated configuration. The client can then configure its interface using the assigned settings.

**DORA diagram:**

> ![DHCP DORA sequence between a client and a server](./dora.svg)

*Conceptual diagram prepared with AI assistance. It illustrates the initial lease process and is not a capture of the individual DHCP messages from my practical.*

## 4. Cisco Packet Tracer Practical

The objective of this practical was to configure a small LAN where a home router acts as the DHCP server and automatically assigns IPv4 addresses to three client computers.

I configured the DHCP service on the router, set the client computers to obtain their IP addresses automatically and verified the assigned configuration and connectivity.

### Final Network Configuration

| Item | Recorded configuration |
|---|---|
| LAN network | `192.168.50.0/24` |
| Subnet mask | `255.255.255.0` |
| Router / default gateway | `192.168.50.1` |
| Address assignment | DHCP (automatic) |

### Assigned Client Addresses

| Client | Assigned IPv4 address |
|---|---|
| PC0 | `192.168.50.115` |
| PC1 | `192.168.50.116` |
| PC2 | `192.168.50.117` |

These are the addresses recorded during the practical, not permanent assignments to the devices.

### Configuration Mistake

During the practical, I selected a `/26` subnet mask by mistake, but the incorrect setting was not applied. The final active network configuration remained `/24` (`255.255.255.0`).

This highlights the importance of checking the active configuration rather than assuming that every setting selected in an interface has been applied.

## 5. Verification and Practical Results

I used `ipconfig` to inspect the IP configuration assigned to the client computers.

```text
ipconfig
```

I also used ping tests to check connectivity with the default gateway and between the client computers.

| Verification | Recorded result |
|---|---|
| Client IP configuration | Expected DHCP-assigned IPv4 addresses |
| Ping to the default gateway | Successful |
| Ping between clients | Successful |

The practical demonstrated that the clients could obtain their network configuration automatically and communicate within the simulated LAN.

A successful ping confirms connectivity to the tested destination. It does not, by itself, prove that an address was obtained through DHCP. The `ipconfig` and ping results also do not constitute a capture of the four DORA messages.

**Screen recording:**

> [DHCP Packet Tracer Practical — X (Twitter)](https://x.com/veyronshade/status/2108702275409752192)

The link is to my previously published demonstration. The configuration values and results above are taken from my earlier practical records; the video was not independently re-inspected during this documentation update.

## 6. Why This Matters in Cybersecurity

DHCP knowledge helps a SOC analyst understand how IP addresses are assigned and investigate network activity in context.

For example, an IP address may be assigned to one device at a particular time and later assigned to another device. Where DHCP lease records are available, an analyst can use them to help associate an IP address with a client during the relevant time period.

An IP address alone should not be treated as permanent proof of a device's or user's identity. This association depends on the accuracy and availability of the records.

This practical focused on DHCP configuration and connectivity verification, not packet analysis or a security incident investigation.

## 7. DHCP Simple Definition

> DHCP is an Application-layer protocol that automatically provides network configuration to client devices. In the initial IPv4 lease process, the client discovers a DHCP server, receives an offer, requests the selected address and receives an acknowledgement confirming the lease.

## 8. Key Takeaways

- DHCP reduces the need to configure IP settings manually on every client.
- The DHCP server assigns addresses from an available pool for a lease period.
- DORA stands for Discover, Offer, Request and Acknowledge.
- A home router can act as both the DHCP server and the default gateway.
- `ipconfig` helps inspect assigned network settings, while ping tests check connectivity.
- DHCP lease records can help associate a client with an IP address at a particular time during an investigation.