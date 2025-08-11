# Task 5: Capture and Analyze Network Traffic Using Wireshark

## 🎯 Objective
Capture live network packets and identify different protocols.

## 🧰 Tools Used
- Wireshark

## 📋 Steps Taken
1. Installed Wireshark with Npcap.
2. Started capture on Wi-Fi interface.
3. Browsed multiple websites and pinged google.com.
4. Stopped capture and saved as `task5_capture.pcap`.
5. Applied filters for HTTP, DNS, and TCP.
6. Documented findings in `protocols_summary.md`.

## 📊 Protocols Found
| Protocol | Description | Example Traffic |
|----------|-------------|-----------------|
| DNS      | Resolves domain names to IP addresses | Query to 8.8.8.8 for google.com |
| HTTP     | Web traffic for unencrypted sites | GET request to example.com |
| TCP      | Connection establishment and data transfer | 3-way handshake with web server |

## 📷 Screenshots
See `/screenshots`.

---

## 🧠 Interview Questions & Answers

### 1. What is Wireshark used for?
A network protocol analyzer used to capture and inspect packets in real-time.

### 2. What is a packet?
A unit of data transmitted over a network, containing headers and payload.

### 3. How to filter packets in Wireshark?
Use display filters like `http`, `dns`, or `tcp.port == 80`.

### 4. Difference between TCP and UDP?
TCP is connection-oriented and reliable; UDP is connectionless and faster but unreliable.

### 5. What is a DNS query packet?
A packet sent to a DNS server requesting the IP for a domain name.

### 6. How can packet capture help in troubleshooting?
It helps identify network bottlenecks, errors, or malicious activity.

### 7. What is a protocol?
A set of rules for communication between devices on a network.

### 8. Can Wireshark decrypt encrypted traffic?
Yes, but only if you have the correct decryption keys or the traffic uses weak encryption.
