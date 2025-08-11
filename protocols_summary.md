# Protocols Summary - Task 5

## 1. DNS (Domain Name System)
- **Purpose:** Resolves human-readable domain names into IP addresses.
- **Example:** 
  - Source: `192.168.1.10` (my PC)
  - Destination: `8.8.8.8` (Google DNS)
  - Query: `google.com`
- **Observation:** Request sent to DNS server, response returned with IP `142.250.182.206`.

---

## 2. HTTP (HyperText Transfer Protocol)
- **Purpose:** Transfers data for web pages over the internet (unencrypted).
- **Example:**
  - Source: `192.168.1.10`
  - Destination: `93.184.216.34` (example.com)
  - Method: `GET /index.html HTTP/1.1`
- **Observation:** HTTP request sent to fetch a webpage, response contained HTML data.

---

## 3. TCP (Transmission Control Protocol)
- **Purpose:** Establishes reliable, ordered, and error-checked communication between applications.
- **Example:**
  - Source: `192.168.1.10`
  - Destination: `142.250.182.206`
  - Handshake: SYN → SYN/ACK → ACK
- **Observation:** TCP handshake established before HTTP communication.

---

## 4. TLS (Transport Layer Security)
- **Purpose:** Encrypts data sent over the network for security (used in HTTPS).
- **Example:**
  - Source: `192.168.1.10`
  - Destination: `172.217.160.78` (google.com)
  - Protocol: TLS 1.3
- **Observation:** Secure connection established before transferring encrypted web data.

---

## 5. ICMP (Internet Control Message Protocol)
- **Purpose:** Used for network diagnostics (e.g., `ping`).
- **Example:**
  - Source: `192.168.1.10`
  - Destination: `8.8.8.8`
  - Type: Echo (ping) request and reply.
- **Observation:** Successful ping to Google’s DNS server.
