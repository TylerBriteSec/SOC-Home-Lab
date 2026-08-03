# 🔄 Lab 002 - TCP Three-Way Handshake

## Objective

Determine whether a TCP connection was successfully established between the client and the remote server before encrypted communication began.


## Lab Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Packet Analyzer: Wireshark

---


## Investigation

During my investigation, I analyzed the TCP packets exchanged between the client (10.0.2.15) and the remote server (34.160.144.191) over TCP port 443 (HTTPS).

The client initiated the connection by transmitting a SYN packet. The server acknowledged the request by returning a SYN-ACK packet. The client then completed the TCP three-way handshake by sending an ACK packet, successfully establishing a reliable TCP connection.

Immediately after the connection was established, encrypted communication began with a TLS Client Hello, followed by the server's Server Hello, key exchange messages, and encrypted application data. This confirmed that the connection transitioned from TCP session establishment to a secure TLS-encrypted HTTPS session.

---

## Evidence

Observation	Result
Client SYN observed	✅ Yes
Server SYN-ACK observed	✅ Yes
Client ACK observed	✅ Yes
TCP connection established	✅ Confirmed
TLS Client Hello observed	✅ Yes
TLS Server Hello observed	✅ Yes
Encrypted Application Data observed	✅ Yes

-
## Conclusion

Based on the packet capture, the TCP three-way handshake completed successfully, establishing a reliable connection between the client and the server. The successful handshake allowed the session to transition into a TLS-encrypted communication, where secure data exchange began. No failed retransmissions or connection errors were observed during the TCP connection establishment process.

## Skills Demonstrated

- Wireshark
- TCP/IP
- Packet Analysis
- Network Troubleshooting
- Network Communications

---

## What I Learned

A TCP connection is not considered established after observing only a SYN packet. The connection is confirmed only after the complete sequence of SYN → SYN-ACK → ACK has occurred. Once the handshake completes, higher-level protocols such as TLS can begin secure communication.<img width="1536" height="1152" alt="IMG_9415" src="https://github.com/user-attachments/assets/65be96c7-e09a-4b1e-91eb-19a2e9ba16f3" />
