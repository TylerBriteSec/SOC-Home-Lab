# SOC Home Lab

**Network traffic analysis | IT troubleshooting | Defensive security**

I'm Tyler Brite, a Cybersecurity student at ECPI University. This repository documents my practical home-lab investigations using Wireshark, Ubuntu Linux and VirtualBox. My focus is developing evidence-based troubleshooting skills for IT support and security operations.

## Lab Environment

| Component | Tool |
| --- | --- |
| Host operating system | Windows 11 |
| Virtual machine | Ubuntu Linux |
| Virtualization | Oracle VirtualBox |
| Packet capture and analysis | Wireshark |
| Documentation | GitHub |

## Investigation Portfolio

| Investigation | Status | Key findings and demonstrated skills |
| --- | --- | --- |
| [Lab 001 – DNS Resolution](Lab-001-DNS-Investigation.md) | ✅ Completed | Used the `dns` display filter to capture queries and responses. Verified successful domain-to-IP resolution and inspected IPv4 and IPv6 responses. |
| [Lab 002 – TCP Three-Way Handshake](Lab-002-TCP-Three-Way-Handshake%20Investigation.md) | ✅ Completed | Identified SYN, SYN-ACK and ACK packets, confirmed a TCP connection on port 443, and observed subsequent TLS handshake messages and encrypted application traffic. |
| [Lab 003 – TCP Flags and Stream Analysis](TCP-Flags-and-Stream-Analysis.md) | ✅ Completed | Used the `tcp` display filter, inspected addresses and ports, analyzed SYN, ACK, FIN/ACK and RST flags, and used Follow TCP Stream to examine application traffic. |
| [Lab 004 – TLS Handshake Investigation](Lab-004-TLS-Handshake-Investigation.md) | ✅ Completed | Documented TLS Client Hello, Server Hello and encrypted application data using the existing HTTPS capture from Lab 002. |

The original DNS and TCP lab reports include the original packet-capture screenshots.

## Skills Demonstrated

- Live network packet capture and Wireshark display filtering.
- DNS resolution, IPv4/IPv6 addressing, TCP/IP and port identification.
- Connection establishment, termination and reset analysis.
- TCP stream reconstruction and TLS/HTTPS protocol identification.
- Evidence-based technical documentation and network connectivity troubleshooting.
- Ubuntu Linux and virtual machine administration fundamentals.

## How This Relates to Service Desk and SOC Work

I approach investigations by identifying the reported issue, collecting relevant evidence, interpreting the results, documenting the findings and determining whether further troubleshooting or escalation is necessary.

The DNS investigation demonstrates how to distinguish a successful name resolution from a potential DNS issue. The TCP investigations demonstrate how to check connection establishment and transition to encrypted communication. These are foundational skills for both IT support and security operations.

## Current Development

- CompTIA Security+ preparation
- Network protocol analysis and Linux administration
- IT support, incident management and documentation fundamentals
- Threat detection fundamentals and security operations

[View my GitHub profile](https://github.com/TylerBriteSec)
