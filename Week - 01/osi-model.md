# OSI Model

## Why was the OSI Model created?

When I first started learning networking, one question kept bothering me.

"If computers already communicate, why do we even need the OSI Model?"

The answer is surprisingly simple.

The OSI Model was **not** created to make computers communicate.

Protocols already do that.

The OSI Model was created to help humans understand **how** communication happens.

Instead of seeing networking as one huge complicated process, the OSI Model breaks communication into seven smaller layers.

Each layer has one specific responsibility.

---

## The Seven Layers

| Layer | Responsibility | Example |
|--------|---------------|---------|
| 7. Application | Provides network services to applications | HTTP, FTP, SMTP |
| 6. Presentation | Formats, encrypts and compresses data | SSL/TLS, JPEG |
| 5. Session | Starts, manages and ends communication sessions | Login session |
| 4. Transport | Reliable end-to-end communication | TCP, UDP |
| 3. Network | Finds the destination across networks | IP |
| 2. Data Link | Communication on the local network | Ethernet, MAC Address |
| 1. Physical | Sends electrical, radio or optical signals | Cables, Wi-Fi signals |

---

## How I think about the OSI Model

I don't see the OSI Model as something to memorize.

Instead, I see it as a workflow.

Every time data moves from one computer to another, it passes through each layer.

Each layer performs one job before handing the data to the next layer.

No layer performs every task.

Together, they make communication possible.

---

## A simple analogy

Sending a package.

Application Layer
→ You decide what you want to send.

Presentation Layer
→ Wrap the package.

Session Layer
→ Start the delivery process.

Transport Layer
→ Choose how it will be delivered.

Network Layer
→ Find the destination address.

Data Link Layer
→ Deliver it to the next stop.

Physical Layer
→ The truck, road, and movement.

---

## Relationship with Protocols

One thing I found interesting is that the OSI Model itself does not communicate.

Protocols do.

The OSI Model simply groups protocols according to the jobs they perform.

For example:

HTTP belongs to the Application Layer.

TCP belongs to the Transport Layer.

IP belongs to the Network Layer.

Ethernet belongs to the Data Link Layer.

This helped me understand that the OSI Model is more like a map than a technology itself.

---

## Key Takeaways

- The OSI Model is a reference model.
- It explains communication step by step.
- Each layer performs one responsibility.
- Protocols operate within these layers.
- Together they make network communication easier to understand and troubleshoot.