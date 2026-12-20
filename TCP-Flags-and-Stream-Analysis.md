# TCP Flags and Stream Analysis

**Independent Wireshark home lab | July 2026**

## Objective

Investigate TCP traffic, identify connection-related flags and use TCP stream reconstruction to understand how applications communicate.

## Environment and tools

- Ubuntu Linux virtual machine (Oracle VirtualBox)
- Wireshark
- Network interface: `enp0s3`
- Display filter: `tcp`

## Investigation

1. Captured live traffic on the Ubuntu virtual machine's network interface.
2. Applied the `tcp` display filter to isolate TCP packets.
3. Inspected source and destination addresses, destination ports and TCP flags. One observed SYN packet traveled from the virtual machine to a remote endpoint on TCP port 80.
4. Examined SYN, ACK, FIN/ACK and RST flags to distinguish connection attempts, acknowledgments, termination and resets.
5. Used **Follow TCP Stream** to inspect the reconstructed byte stream, including Firefox/Mozilla-related application traffic.

## Findings

| Observation | Meaning |
| --- | --- |
| SYN packet | A connection attempt was initiated. A SYN alone does not demonstrate an established connection. |
| ACK flag | A segment was acknowledged. |
| FIN/ACK flags | Acknowledgment and a request to terminate one direction of a connection. |
| RST flag | A connection was reset or rejected. The flag alone does not establish the underlying cause. |
| Follow TCP Stream | Helped review conversation data in sequence rather than treating each packet as an isolated event. |

## Conclusion

This investigation strengthened my understanding of TCP traffic, display filtering, source and destination addressing, ports, flags, and Wireshark's stream-analysis workflow. During this initial capture, I did not verify a complete three-way handshake. I verified all three handshake packets in my subsequent [TCP Three-Way Handshake investigation](Lab-002-TCP-Three-Way-Handshake%20Investigation.md).

## Service desk and security relevance

These techniques can help narrow down connectivity problems and support evidence-based escalation. Packet observations must be correlated with other evidence before attributing a problem to a specific device or service.

**Skills demonstrated:** Wireshark, TCP/IP, packet analysis, technical troubleshooting, network filtering, technical documentation.
