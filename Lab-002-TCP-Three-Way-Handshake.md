# 🔄 Lab 002 - TCP Three-Way Handshake

## Objective

Understand how a TCP connection is established by analyzing the three-way handshake in Wireshark.

---

## Lab Environment

- Operating System: Ubuntu Linux
- Virtualization: Oracle VirtualBox
- Packet Analyzer: Wireshark

---

## Scenario

Captured network traffic while establishing a TCP connection to observe the TCP three-way handshake.

---

## Findings

The connection was established using the following sequence:

1. SYN
2. SYN-ACK
3. ACK

This confirms that both the client and server successfully established a reliable TCP connection before exchanging application data.

---

## Packet Analysis

### Packet 1 - SYN

- Source: Client
- Destination: Server
- Purpose:
  - Requests a new TCP connection.

---

### Packet 2 - SYN-ACK

- Source: Server
- Destination: Client
- Purpose:
  - Acknowledges the client's request.
  - Indicates the server is ready.

---

### Packet 3 - ACK

- Source: Client
- Destination: Server
- Purpose:
  - Confirms receipt of the SYN-ACK.
  - Completes the TCP three-way handshake.

---

## Skills Practiced

- Wireshark
- TCP/IP
- Packet Analysis
- Network Troubleshooting
- Network Communications

---

## What I Learned

This lab helped me understand how TCP establishes reliable communication before any application data is transmitted. I learned how to identify the SYN, SYN-ACK, and ACK packets in Wireshark and explain the purpose of each step in the connection process.<img width="1536" height="1152" alt="IMG_9415" src="https://github.com/user-attachments/assets/65be96c7-e09a-4b1e-91eb-19a2e9ba16f3" />
<img width="1536" height="1152" alt="IMG_9415" src="https://github.com/user-attachments/assets/2e0469b0-16da-46dd-a899-9c8609f8ec43" />
