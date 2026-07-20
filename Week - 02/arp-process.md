# ARP Process

**ARP:** Address Resolution Protocol  
**Roadmap:** Week 2 — Networking Foundations II  
**Main purpose:** Resolve an IPv4 address to the MAC address required for the next local Ethernet delivery

## 1. The Problem ARP Solves

An application may know the IP address of the device with which it wants to communicate. However, Ethernet cannot deliver an IP packet across the current local link using only that IP address. It must place the packet inside a frame containing a destination MAC address.

ARP connects these two addressing systems by answering:

> Which MAC address should receive the frame for this IPv4 address on my local network?

ARP does not replace IP and does not route packets. It discovers the local-link address needed to build the next Ethernet frame.

## 2. Where ARP Operates

ARP is used with IPv4 on a local broadcast domain.

- An ARP request is carried as a local Ethernet broadcast.
- Routers do not normally forward that broadcast into another network.
- A device uses ARP for a directly connected destination or for its local next hop, usually the default gateway.
- IPv6 uses Neighbor Discovery rather than ARP.

ARP is often described as connecting Layer 3 IPv4 addressing with Layer 2 Ethernet addressing.

## 3. Before ARP: Local or Remote?

Before choosing whose MAC address it needs, the sender compares its own network information with the destination IP address.

Using its IP address and subnet mask, it decides whether the destination is:

1. On the **same network**, or
2. On a **remote network**.

This decision changes the IP address for which ARP performs resolution.

## 4. General ARP Process

### Step 1: Check the ARP Cache

The sender first checks its ARP cache or ARP table for an existing IP-to-MAC mapping.

Example:

| IPv4 address | MAC address |
|---|---|
| 192.168.1.1 | 00:11:22:33:44:55 |
| 192.168.1.20 | AA:BB:CC:DD:EE:FF |

If the required mapping is present and valid, the device can build the Ethernet frame immediately.

### Step 2: Send an ARP Request

If the mapping is unknown, the sender transmits an ARP request using the Ethernet broadcast destination:

```text
FF:FF:FF:FF:FF:FF
```

Conceptually, the request asks:

> Who owns this IPv4 address? Tell me your MAC address.

Every interface in the same broadcast domain receives the request, but only the device configured with the requested IPv4 address should answer.

### Step 3: Receive the ARP Reply

The owner of the requested IPv4 address normally returns an ARP reply directly to the requester using unicast.

The reply says, in effect:

> That IPv4 address belongs to me. This is my MAC address.

### Step 4: Store the Mapping

The requester stores the IP-to-MAC mapping temporarily in its ARP cache. This prevents the device from broadcasting a new request for every packet.

### Step 5: Build and Send the Frame

The sender places the appropriate MAC address in the Ethernet frame and encapsulates the IP packet inside it.

## 5. Destination on the Same Network

Suppose Host A wants to communicate with Host B, and both are on the same IPv4 network.

```text
Host A
IP:  192.168.1.10
MAC: AA:AA:AA:AA:AA:AA

Host B
IP:  192.168.1.20
MAC: BB:BB:BB:BB:BB:BB
```

Host A performs the following process:

1. It determines that `192.168.1.20` is on the same network.
2. It checks its ARP cache for `192.168.1.20`.
3. If no entry exists, it broadcasts: “Who owns 192.168.1.20?”
4. Host B replies with `BB:BB:BB:BB:BB:BB`.
5. Host A stores the mapping.
6. Host A builds the frame.

```text
IP packet:
Source IP      = 192.168.1.10
Destination IP = 192.168.1.20

Ethernet frame:
Source MAC      = AA:AA:AA:AA:AA:AA
Destination MAC = BB:BB:BB:BB:BB:BB
```

The destination IP and destination MAC both represent Host B because Host B is directly reachable on the same local network.

**Screenshot:**
> ![ARP Process in the Same Local Network](./screenshots/same-network-pdu-addressing.png)

## 6. Destination on a Remote Network

Suppose Host A wants to communicate with a server on another network.

```text
Host A IP:          192.168.1.10
Default gateway IP: 192.168.1.1
Remote server IP:   203.0.113.50
```

Host A determines that `203.0.113.50` is not on its local network. It cannot discover the remote server's MAC address because Ethernet broadcasts do not cross routers and the remote MAC would not be useful on Host A's local link.

Instead, Host A needs the MAC address of the next local hop: its default gateway.

The process is:

1. Host A determines that the server is remote.
2. Host A checks its ARP cache for the default gateway's IP, `192.168.1.1`.
3. If the mapping is unknown, Host A broadcasts: “Who owns 192.168.1.1?”
4. The router replies with the MAC address of its local interface.
5. Host A builds a frame addressed to the router.

```text
IP packet:
Source IP      = Host A
Destination IP = Remote server

First Ethernet frame:
Source MAC      = Host A
Destination MAC = Default gateway's local interface
```

**Screenshot:**
> ![Routing Process in a Remote Network](./screenshots/router-reencapsulation-ip-vs-mac.png)


The key distinction is:

- The **destination IP** is still the remote server because the packet is intended for that server.
- The **destination MAC** is the default gateway because the gateway is the next device that must receive the frame on the local network.

The remote server does not need Host A's MAC address. MAC addresses have local-link significance and do not travel end-to-end across routers.

## 7. What the Router Does Next

When the default gateway receives the frame:

1. It confirms that the destination MAC belongs to its local interface.
2. It removes the Ethernet header and trailer.
3. It examines the destination IP in the packet.
4. It consults its routing information and selects an outgoing interface or next hop.
5. It determines the MAC address required on the outgoing local link, using ARP if necessary.
6. It places the IP packet inside a new frame for that link.

This process can repeat at each routed hop.

```text
Original communication:
Source IP ─────────────────────────────> Destination IP

Local-link delivery:
MAC A -> Router MAC | Router MAC -> Next-hop MAC | Final-router MAC -> Server MAC
```

The frame is rebuilt because each link has different local participants. The IP packet continues toward the final destination.

## 8. Final Delivery to the Remote Host

When the final router reaches the network directly connected to the server, it needs the server's MAC address for the last local delivery.

If that mapping is not cached, the final router sends an ARP request on the server's local network. It then builds the final Ethernet frame addressed to the server's MAC.

The server therefore learns and communicates with its own local gateway. It does not need the original computer's MAC address.

## 9. Broadcast Containment

ARP requests are broadcasts, but they are contained within a broadcast domain.

- A switch floods the ARP request through the relevant ports in the same VLAN, except the incoming port.
- Every host in that broadcast domain receives the request.
- Only the correct host or gateway should reply.
- A router does not normally forward the Ethernet broadcast into another network.

This prevents a single ARP request from spreading across the entire internet. Routers divide networks into separate broadcast domains and contain local broadcast traffic.

## 10. ARP Cache

The ARP cache stores recently learned IPv4-to-MAC mappings. Entries are usually temporary and may expire so that changes in the network can be learned.

Common commands for viewing neighbor information include:

```bash
arp -a
```

## 11. Common Misconceptions

| Misconception | Correct understanding |
|---|---|
| ARP always discovers the final destination's MAC | ARP discovers the MAC needed for the next local delivery. For remote traffic, that is normally the gateway's MAC. |
| ARP routes the packet | ARP only resolves an IPv4 address to a local MAC address. Routers perform routing. |
| The remote server needs the sender's MAC | The server only needs addresses relevant to its own local link. MAC addresses do not travel end-to-end. |
| The destination IP becomes the gateway's IP | The packet normally retains the remote server's destination IP; the frame uses the gateway's destination MAC. |
| An ARP request crosses routers | An ordinary ARP broadcast remains inside its broadcast domain. |
| Every device should answer an ARP request | Every local device hears the broadcast, but only the device owning the requested IP should reply. |
| ARP is used by IPv6 | IPv6 uses Neighbor Discovery rather than ARP. |

## 12. ARP Security Relevance

ARP was designed for local address resolution, not authentication. A device can send false ARP information and claim that an IP address belongs to its MAC address.

This can cause **ARP spoofing** or **ARP poisoning**, which may redirect traffic through an attacker's device and enable a man-in-the-middle position or denial of service.

Defensive indicators can include:

- An important IP address suddenly mapping to a different MAC address
- Multiple IP addresses unexpectedly mapping to one MAC
- Frequent unsolicited ARP replies
- Duplicate-IP warnings or unstable connectivity

ARP information should therefore be treated as useful local-network information, not unquestionable proof of identity.

## 13. Packet Tracer Observations

When examining local and remote communication in Packet Tracer, check both the Layer 2 frame and Layer 3 packet:

- For local communication, the destination MAC belongs to the destination host.
- For remote communication, the first destination MAC belongs to the default gateway.
- The destination IP continues to identify the final remote host.
- At a router, the incoming frame is removed and a new outgoing frame is created.
- Each local segment uses the MAC addresses relevant to that segment.

## 14. ARP Simple Definition

> ARP is an IPv4 local-network protocol that resolves an IPv4 address to the MAC address needed for the next Ethernet delivery. If the destination is local, ARP resolves the destination host's MAC. If the destination is remote, ARP resolves the default gateway's MAC. The ARP request is broadcast within the local broadcast domain, and the owner normally responds by unicast.

## 15. Key Takeaways

- ARP connects IPv4 addressing with Ethernet MAC addressing.
- ARP works within a local broadcast domain.
- The sender checks its cache before broadcasting.
- Same-network traffic uses the destination host's MAC.
- Remote-network traffic uses the default gateway's MAC for the first frame.
- The final destination IP normally remains in the packet while MAC addresses change per routed link.
- Switches forward ARP broadcasts locally; routers contain them.
- ARP has no built-in authentication and can be spoofed.

## 16. Self-Testing Questions

1. What problem does ARP solve?
2. Why is an ARP request broadcast?
3. Why is an ARP reply normally unicast?
4. Whose MAC address is resolved for a same-network destination?
5. Whose MAC address is resolved for a remote destination?
6. Does the destination IP change to the gateway's IP?
7. Why does the remote server not need the original sender's MAC address?
8. How do routers contain ARP broadcasts?
9. What weakness makes ARP spoofing possible?

