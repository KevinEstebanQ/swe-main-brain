---
title: OSI Model
type: concept
tags: [networking, security, protocols, osi]
sources: [devsecops-notes]
created: 2026-04-14
updated: 2026-04-14
---

# OSI Model

Open Systems Interconnection model. Seven-layer framework describing how data is transmitted across a network. Each layer has specific responsibilities. See [[topics/security]], [[concepts/rest-api]].

---

## The 7 Layers

| # | Layer | Key Responsibility |
|---|-------|-------------------|
| 7 | **Application** | User-facing protocols (HTTP, FTP, DNS, SMTP); used by devs to build and deploy apps |
| 6 | **Presentation** | Syntax and semantics; serialization/deserialization; encryption/decryption for data format |
| 5 | **Session** | Establishes, manages, and terminates sessions between machines; dialog control; token management to prevent simultaneous conflicting operations |
| 4 | **Transport** | End-to-end delivery; error-free point-to-point channel; TCP (reliable) vs UDP (fast) |
| 3 | **Network** | Routing packets from source to destination across subnets; IP addressing |
| 2 | **Data Link** | Transforms raw bits into frames; error detection; transmitter/receiver acknowledgement |
| 1 | **Physical** | Raw bit transmission; electrical/optical signals over cables/radio |

---

## Memory Aid

**"Please Do Not Throw Sausage Pizza Away"** (Physical → Application) or reverse: "All People Seem To Need Data Processing".

---

## Practical Relevance

- **HTTP/REST APIs** operate at Layer 7
- **TLS/SSL** sits between Layer 4 and 7 (sometimes called Layer 4.5 or 5)
- **Firewalls** typically operate at Layer 3–4; WAFs at Layer 7
- **Load balancers** can be Layer 4 (TCP) or Layer 7 (HTTP-aware)
- **Nmap** scans at Layers 3–4 (network/transport)

> [!gap] No coverage of: TCP/IP model (4-layer alternative), specific protocol details (TCP handshake, UDP, ARP), or how each layer maps to real network hardware.
