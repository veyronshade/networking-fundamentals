# MAC Addressing and Ethernet Switching

**Roadmap:** Week 2 — Networking Foundations II  
**OSI position:** Data Link layer  
**Main device:** Ethernet switch

## 1. Why MAC Addresses Are Needed

An IP address identifies a device logically and helps communication move between networks. However, an Ethernet network still needs a local identifier for each network interface.

A **MAC address** identifies a network interface for communication on the local link. Ethernet places source and destination MAC addresses in every frame so switches and network interfaces can deliver the frame locally.

## 2. MAC Address Format

A traditional Ethernet MAC address is 48 bits, or 6 bytes, and is commonly written as twelve hexadecimal digits.

```text
00:1A:2B:3C:4D:5E
```

The first portion commonly identifies the manufacturer, while the remaining portion is assigned to the interface.

MAC addresses are intended to identify interfaces, but they should not be treated as permanent proof of identity. Software can change or spoof a MAC address, and duplicate addresses can exist through misconfiguration or virtualization.

## 3. What an Ethernet Switch Does

An Ethernet switch connects devices within a local area network. It receives frames on its ports and makes forwarding decisions using the destination MAC address.

The switch maintains a **MAC address table**, sometimes called a CAM table. The table associates learned MAC addresses with switch ports.

| MAC address | Switch port |
|---|---|
| AA:AA:AA:AA:AA:AA | Fa0/1 |
| BB:BB:BB:BB:BB:BB | Fa0/2 |
| CC:CC:CC:CC:CC:CC | Fa0/3 |

The table tells the switch which port leads toward each known interface.

## 4. How a Switch Learns MAC Addresses

The switch learns from the **source MAC address**, not the destination MAC address.

When a frame enters a port, the switch asks:

> Which MAC address sent this frame, and through which port did it arrive?

It records or refreshes the association between that source MAC and the incoming port.

Example:

1. Host A sends a frame through port Fa0/1.
2. The frame's source MAC is `AA:AA:AA:AA:AA:AA`.
3. The switch records `AA:AA:AA:AA:AA:AA → Fa0/1`.

The switch cannot learn a device that has never transmitted traffic. This is why its table begins empty and grows as communication occurs.

## 5. How a Switch Forwards Frames

After learning the source, the switch examines the **destination MAC address** and chooses an action.

### Known Unicast

If the destination MAC exists in the table, the switch sends the frame only through the associated port.

```text
Destination MAC known
        ↓
Forward only through the recorded port
```

This reduces unnecessary traffic compared with sending the frame everywhere.

### Unknown Unicast

If the destination is a unicast address but is not yet in the table, the switch does not know the correct port. It floods the frame through all relevant ports in the same VLAN except the port on which the frame arrived.

Only the correct destination should accept the frame; other hosts normally ignore it.

When the destination replies, the switch learns its source MAC and can forward later frames more precisely.

### Broadcast

If the destination MAC is `FF:FF:FF:FF:FF:FF`, the switch floods the frame through all relevant ports in the same broadcast domain except the incoming port.

ARP requests are an important example of Ethernet broadcasts.

### Same-Port Filtering

If the destination MAC is known to be reachable through the same port on which the frame arrived, the switch does not need to forward it through another port.

## 6. MAC Address Aging

Dynamically learned entries are not normally stored forever. If no traffic is seen from a MAC address for a configured period, the switch removes the entry.

A commonly discussed default is approximately 300 seconds, or five minutes, although the actual value depends on the device and configuration.

Aging allows the table to adapt when devices disconnect, move or change ports.

## 7. Broadcast Domains and Containment

A **broadcast domain** is the group of interfaces that can receive one another's Layer 2 broadcast frames.

- A normal Layer 2 switch extends the broadcast domain across its connected ports within the same VLAN.
- A router separates broadcast domains.
- A router does not normally forward an Ethernet broadcast from one network into another.

This containment is essential. Without it, a broadcast such as an ARP request could spread across every connected network and create unnecessary load.

## 8. Example: Host A Sends to Host D

Assume Host A sends a frame to Host D:

```text
Source MAC      = AA:AA:AA:AA:AA:AA
Destination MAC = DD:DD:DD:DD:DD:DD
```

The switch performs two separate operations:

1. It learns that Host A's source MAC is reachable through the incoming port.
2. It searches the table for Host D's destination MAC.

If Host D is known, the switch forwards only through Host D's port. If Host D is unknown, the switch floods the frame and learns Host D when Host D transmits a reply.

## 9. Switch Versus Router

| Switch | Router |
|---|---|
| Primarily forwards Ethernet frames within a local network | Forwards IP packets between networks |
| Uses MAC addresses for forwarding decisions | Uses destination IP addresses and routing information |
| Builds a MAC address table | Maintains a routing table |
| Normally extends a broadcast domain within a VLAN | Separates broadcast domains |

## 10. Wireshark Visibility Note

On a modern switched network, one computer does not automatically receive every other computer's unicast traffic. The switch normally sends a known unicast frame only to the destination port.

A packet-capture tool can capture traffic delivered to the capturing interface, including its own unicast traffic, broadcasts and relevant multicasts. Seeing another host's unrelated unicast traffic usually requires an appropriate capture position or authorized network-monitoring configuration.

## 11. Why This Matters in Cybersecurity

MAC and switching knowledge helps an analyst understand:

- Which devices are communicating locally
- Why ARP broadcasts are visible to all hosts in a local broadcast domain
- Why ordinary switched traffic is not sent to every port
- How MAC spoofing, CAM-table attacks and ARP poisoning can affect local traffic
- Why a suspicious MAC-to-port change may deserve investigation

## 12. Switch Simple Definition

> A switch is a Layer 2 device that learns MAC addresses from the source MAC of incoming frames and stores each association in its MAC address table. It then checks the destination MAC to forward a known unicast through the correct port or flood an unknown unicast or broadcast within the relevant broadcast domain.

## 13. Key Takeaways

- A MAC address identifies an interface for local-link communication.
- A switch learns from the source MAC address.
- A switch forwards using the destination MAC address.
- Known unicasts are sent through one appropriate port.
- Unknown unicasts and broadcasts are flooded within the relevant broadcast domain.
- Switches learn only when traffic arrives.
- Dynamic entries age out so the table can adapt.
- Routers, not ordinary Layer 2 switches, contain broadcasts between networks.

## 14. Self-Testing Questions

1. Why does a switch learn from the source MAC address?
2. What happens when the destination MAC is known?
3. What happens when the destination MAC is unknown?
4. Why does a switch flood an ARP request?
5. Why does the MAC address table start empty?
6. What device normally separates broadcast domains?

