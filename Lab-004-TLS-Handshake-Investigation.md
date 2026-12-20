# Lab 004 – TLS Handshake Investigation

**Status: Completed – analysis of the existing Wireshark HTTPS capture**

## Objective

Determine whether a previously established TCP connection transitioned to TLS-encrypted communication by examining handshake messages and subsequent encrypted application traffic.

## Lab Environment

- Ubuntu Linux running in Oracle VirtualBox
- Wireshark
- TCP destination port: `443` (HTTPS)

## Investigation

This report analyzes the same packet capture documented in [Lab 002 – TCP Three-Way Handshake](Lab-002-TCP-Three-Way-Handshake%20Investigation.md). The capture showed that a TCP connection was established before TLS communication began.

I reviewed the protocol progression and identified the following observations.

| Observation | Finding |
| --- | --- |
| TCP SYN, SYN-ACK and ACK | Connection establishment confirmed. |
| TLS Client Hello | The client initiated TLS negotiation. |
| TLS Server Hello | The server responded to the TLS negotiation. |
| Key exchange messages | Additional TLS negotiation was observed, as documented in the original investigation. |
| Encrypted application data | Traffic progressed to encrypted application communication. |

## Evidence

The original capture and its accompanying investigation are available in the [TCP handshake lab](Lab-002-TCP-Three-Way-Handshake%20Investigation.md). That report contains the original screenshot. No new capture is claimed for this write-up.

## Conclusion

The documented packet sequence supports the conclusion that the established TCP connection transitioned into a TLS-encrypted session and exchanged encrypted application data. This investigation did not independently validate the server certificate, negotiated cipher suite, TLS version or encrypted payload contents.

## Skills Demonstrated

- Wireshark packet analysis
- TCP port and protocol identification
- TLS handshake message recognition
- Differentiating TCP connection establishment from TLS negotiation
- Evidence-based documentation and network troubleshooting

## Service Desk and SOC Relevance

Recognizing the transition from TCP to TLS helps distinguish connection-establishment issues from later encryption-negotiation problems. Additional logs and evidence would be needed to diagnose a specific TLS failure.

