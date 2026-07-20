# Ethernet Frames

**Roadmap:** Week 2 — Networking Foundations II  
**TCP/IP position:** Network Access layer  
**OSI position:** Data Link layer, with transmission occurring through the Physical layer

## 1. The Problem Ethernet Solves

An IP packet contains logical source and destination addresses, but a device still needs a format for moving that packet across its current local Ethernet link.

Ethernet solves this problem by placing the IP packet inside an **Ethernet frame**. The frame contains the local source and destination MAC addresses and the information required to identify and check the frame.

An Ethernet frame is therefore the local data-delivery container used to move data from one network interface to another across an Ethernet network.

## 2. Ethernet Frame Fields

| Field | Typical size | Purpose |
|---|---:|---|
| Preamble | 7 bytes | Helps the receiving interface synchronize with the incoming bits |
| Start Frame Delimiter (SFD) | 1 byte | Marks the end of synchronization and the beginning of the actual frame fields |
| Destination MAC address | 6 bytes | Identifies the intended receiver on the current local link |
| Source MAC address | 6 bytes | Identifies the interface that transmitted the frame on the current local link |
| Length/Type | 2 bytes | Indicates the payload length or identifies the encapsulated protocol, such as IPv4 or IPv6 |
| Data/Payload | Usually 46–1500 bytes | Carries the encapsulated data, commonly an IP packet |
| Frame Check Sequence (FCS) | 4 bytes | Allows the receiver to detect transmission errors |

### Preamble

The preamble is a repeating bit pattern that helps the receiving network interface synchronize with the incoming signal. It prepares the receiver to interpret the bits correctly.

### Start Frame Delimiter

The SFD tells the receiver that synchronization is complete and the actual addressing portion of the frame is beginning.

### Destination MAC Address

The destination MAC address identifies who should receive the frame on the current local Ethernet network.

It may be:

- A **unicast** MAC address for one interface
- The **broadcast** address `FF:FF:FF:FF:FF:FF` for every host in the broadcast domain
- A **multicast** address for a selected group

### Source MAC Address

The source MAC address identifies the interface that placed the frame onto the current link. Switches also use this field to learn which MAC address is reachable through which switch port.

### Length/Type

This field either describes the amount of payload data or identifies the protocol carried inside the frame. For example, it can indicate that the payload is an IPv4 packet or an IPv6 packet.

### Data/Payload

The payload is the higher-layer message carried by Ethernet. In normal internet communication, this is commonly an IP packet containing a TCP segment or UDP datagram and application data.

Ethernet does not need to understand the full application message. Its immediate job is to deliver the frame across the local link.

### Frame Check Sequence

The sender calculates an error-detection value and places it in the FCS. The receiver performs its own calculation and compares the result.

If the values do not match, the frame was corrupted during transmission and is normally discarded.

FCS provides error **detection**, not error correction, encryption or protection against deliberate tampering.

## 3. Encapsulation Inside an Ethernet Frame

```text
Ethernet header
├── Destination MAC
├── Source MAC
└── Type/Length

Payload
└── IP packet
    ├── Source IP
    ├── Destination IP
    └── TCP/UDP information and application data

Ethernet trailer
└── Frame Check Sequence
```

This demonstrates why a frame and a packet are not the same thing:

- The **packet** provides logical delivery from the original source toward the final destination.
- The **frame** provides delivery across one local link.

## 4. Same-Network Delivery

If two hosts are on the same network:

1. The sender determines that the destination IP is local.
2. ARP discovers the destination host's MAC address if it is not already cached.
3. The sender creates a frame containing its own MAC as the source and the destination host's MAC as the destination.
4. The switch forwards the frame toward the destination.

```text
IP packet:
Source IP = Host A
Destination IP = Host B

Ethernet frame:
Source MAC = Host A
Destination MAC = Host B
```

## 5. Remote-Network Delivery

If the final destination is on a remote network, the sender cannot deliver an Ethernet frame directly to that distant host. Ethernet operates only across the current local link.

The sender therefore builds the first frame for its default gateway:

```text
IP packet:
Source IP = Original host
Destination IP = Remote server

First Ethernet frame:
Source MAC = Original host
Destination MAC = Default gateway
```

The router removes the incoming Ethernet frame, examines the IP packet, chooses the next hop and builds a new frame for the next link.

The source and destination MAC addresses can therefore change at every routed hop. The original source and destination IP addresses normally remain associated with the end-to-end communication, although technologies such as NAT may modify an IP address.

## 6. What a Device Does With a Received Frame

A normal network interface accepts frames addressed to:

- Its own unicast MAC address
- The Ethernet broadcast address
- A multicast group it has joined

Frames that do not match are normally ignored by the interface.

On a switched Ethernet network, enabling promiscuous mode does not automatically cause the switch to send every other device's unicast traffic to the capturing computer. Capture visibility still depends on how the network forwards the traffic.

## 7. Why This Matters in Cybersecurity

Understanding frames helps an analyst:

- Read Layer 2 information in Wireshark
- Distinguish local delivery from end-to-end IP communication
- Investigate unexpected MAC addresses
- Recognize broadcast and ARP traffic
- Understand why packet captures taken at different network points may show different Ethernet headers
- Separate accidental corruption detected by FCS from cryptographic integrity protection

## 8. Ethernet Frame Simple Definition

> An Ethernet frame is the Layer 2 structure used to carry data across a local Ethernet link. It contains source and destination MAC addresses, information identifying the payload, the encapsulated data and an FCS for error detection. An IP packet is commonly carried inside the frame as its payload.

## 9. Key Takeaways

- Ethernet frames handle local-link delivery.
- MAC addresses belong to the Ethernet frame, while IP addresses belong to the IP packet.
- The IP packet is encapsulated inside the Ethernet frame.
- The destination MAC identifies the next receiver on the current link.
- For remote traffic, the first destination MAC is the default gateway's MAC.
- Routers remove and rebuild frames as packets move between networks.
- FCS detects transmission errors but does not provide security authentication.

## 10. Self-Testing Questions

1. What is the difference between a frame and a packet?
2. Which field allows a switch to learn the sender's location?
3. What does the Length/Type field identify?
4. What does the FCS detect?
5. Whose MAC address is used when sending to a remote network?
6. Which addresses normally remain end-to-end, and which change between routed links?

