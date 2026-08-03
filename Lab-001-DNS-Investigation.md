
# Lab 001 - DNS Resolution Investigation

## Objective

Learn how DNS translates a domain name into an IP address using Wireshark.

---

## Lab Environment

- Windows 11
- Ubuntu Linux
- Oracle VirtualBox
- Wireshark

---

## Scenario

A user wanted to verify that YouTube was resolving correctly through DNS.

---

## Questions

- Did DNS receive a query?
- Did DNS return a response?
- Did DNS return valid IP addresses?
- What evidence supports my conclusion?

---

## Wireshark Filter

dns

---

## Evidence

I observed:

- Standard DNS Query
- Standard DNS Response
- Multiple IPv4 addresses
- Multiple IPv6 addresses

---

## Conclusion

The packet capture showed that youtube.com successfully resolved to multiple IP addresses. Based on the evidence collected, there was no indication of a DNS resolution failure during this investigation.

---

## Lessons Learned

- Every filter answers a question.
- Never assume.
- Only document what the evidence proves.
- DNS translates domain names into IP addresses.
<img width="1152" height="1536" alt="dns" src="https://github.com/user-attachments/assets/d6ce1fda-ae7e-43e4-a2ca-3ee711507420" />
