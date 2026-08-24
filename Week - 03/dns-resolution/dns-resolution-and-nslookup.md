# DNS Resolution and `nslookup`

**Roadmap:** Week 3 - Networking Foundations III
***Primary activity:** Cisco Networking Academy - Networking Basics, Module 16.3: Domain Name System
**Reinforcement:** TryHackMe - DNS in Detail
**Status:** DNS-resolution draft

## 1. Activity Overview 

This activity focused on how DNS resolves a human-readable domain name into address information a client needs to reach a service

I completed Cisco's DNS lesson and `nslookup` in its Windows and Linux-style Syntax Checker environments. I also completed the five tasks in TryHackMe's **DNS in Detail** room to reinforce the DNS hierarchy, recursive resolution, caching and TTL.

The goal of this note is to document the DNS-resolution process I studied and basic `nslookup` practice I completed. It does not cover DNS administration, DNS attacks, packet analysis or DHCP.

## 2. DNS Resolution

People usually remember names such as `www.cisco.com`, while network communication requires IP addressing information. DNS connects these two parts by resolving a requested name into the relevant DNS record.

The main components in the resolution process are:

- **Client:** Requests DNS information for a domain name.
- **Recursive resolver:** Receives the client's query, checks its cache and performs the necessary lookup on the client's behalf.
- **Root DNS server:** Refers the resolver to the appropriate top-level domain server.
- **Top-level domain server:** Refers the resolver to the authoritative name server for the requested domain.
- **Authoritative name server:** Holds the official DNS records for the domain and returns the requested record. 

The record types I encountered at this stage include:

- **A:** Associates a name with an IPv4 address
- **AAAA:** Associates a name with an IPv6 address.
- **CNAME:** Makes one DNS name an alias for another hostname.

## 3. `nslookup` Practice

`nslookup` is a command-line tool used to manually query DNS information. I practised it through Cisco's simulated command prompts and in a Kali Linux virtual machine running in Oracle VirtualBox. The returned addresses were results from the time of the recordings and should not be treated as permanent addresses.


### Interactive lookup
**Screen recording:**
> [Cisco Interactive Terminal](./screenshots/interactive-mode.mp4)
>  *Displayed DNS server configured for the simulated client*

#### Commands Used For Windows Terminal Simulation
``` powershell
> nslookup

> www.cisco.com

> exit
```

or

``` powershell
> nslookup www.gooogle.com
```

#### Commands Used for Linux Terminal Simulation
```bash
nslookup

> www.google.com

>exit 
```

or

```bash
nslookup www.google.com
```

The server address displayed by `nslookup` identifies the DNS resolver being asked. It is different from the address information returned for the queried domain.

### Kali Linux Terminal (*Oracle VirtualBox*)
**Screen recording:**
> [Kali-Linux Terminal](./screenshots/kali-terminal.mp4)

#### Direct lookups commands
``` bash
nslookup google.com
nslookup www.cisco.com
```

## 4. DNS-Resolution Flow

```mermaid
sequenceDiagram
    participant C as Client
    participant R as Recursive Resolver
    participant Root as Root DNS Server
    participant TLD as TLD Server
    participant A as Authoritative Name Server

    C->>R: Query for a domain's DNS record
    R->>R: Check cached records
    alt Valid cached answer exists
        R-->>C: Return the cached DNS record
    else No valid cached answer exists
        R->>Root: Ask where to continue the lookup
        Root-->>R: Referral to the appropriate TLD server
        R->>TLD: Ask for the domain's authoritative server
        TLD-->>R: Referral to the authoritative name server
        R->>A: Request the DNS record
        A-->>R: Return the authoritative answer
        R->>R: Cache the answer according to its TTL
        R-->>C: Return the DNS record
    end
```

*Mermaid diagram drafted with AI assistance and checked against my competed Dns notes*


## 5. How the Flow Works 
1. The client requests DNS information for a domain name.
2. The client sends the query to a recursive resolver instead of contacting every DNS server itself.
3. The resolver checks whether it already has a valid cached answer.
4. If a valid cached answer exists, the resolver returns it to the client without repeating the full hierarchy lookup.
5. If no valid cached answer exists, the resolver asks a root DNS server where to continue.
6. The root server refers the resolver to the appropriate TLD server, such as the server responsible for `.com`. 
7. The TLD server refer the resolver to the authoritative name server for the requested domain.
8. The authoritative name server returns the requested DNS record to the resolver.
9. The resolver will then cache the answer according to its TTL and then returns it to the client.
10. The client can use the resolved information to begin separate communication with the destination service.

## 6. Important Boundaries

### Cache and TTL 

Caching allows a recursive resolver to reuse recently obtained DNS information. This can make repeated lookups faster and avoid unnecessary requests through the full DNS hierarchy. 

TTL, or Time to Live, controls how long a cached DNS record remains valid before it must be refreshed. For example, a TTL of 300 seconds allows the cached copy to be used for five minutes. It does not mean that the official DNS record permanently disappears after five minutes.

### Referrals and Authoritative Answers

The root and TLD servers do not normally return the final website IP address in this simplified flow

- The root server returns a referral toward the appropriate TLD server.
- The TLD server returns a referral toward the domain's authoritaive name server.
- The authoritative name server returns the requested DNS record.

A **non-authoritative answer** is not false or invalid. It means the response was not supplied directly by the authoritative server responsible for the domain's official records. A recursive resolver may return information it obtained or cached earlier.

### DNS Resolution and Website Communication

DNS resolution and loading a website are separate stages.

DNS provides the address information needed to locate the destination service. After the client receives that information to locate the destination service, it must still communicate with the web service using the appropriate web protocol, such as HTTP or HTTPS.

Therefore, a successful DNS lookup confirms that name resolution worked. It does not prove that the website or application itself is available, and DNS does not deliver the webpage.