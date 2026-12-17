# Cybersecurity Portfolio – Desmond R. Whitlock

**Focus Areas:** Network Security, Incident Response, Risk Management, Security Frameworks  
**Last Updated:** December 16, 2026

---

## Certifications

### Google Cybersecurity Certificate – Foundations of Cybersecurity
- **Issued:** September 30, 2026  
- **Issuer:** Google (via Coursera)  
- **Credential ID:** 22W5X585970D  
- **Verify:** [https://coursera.org/verify/22W5X585970D](https://coursera.org/verify/22W5X585970D)  
- **Description:** Introductory course covering core cybersecurity concepts, the CIA triad, security frameworks (including NIST CSF), common threats, and foundational security principles.

### Google Cybersecurity Certificate – Play It Safe: Manage Security Risks
- **Issued:** October 20, 2026  
- **Issuer:** Google (via Coursera)  
- **Credential ID:** URKZNRDXFMC5  
- **Verify:** [https://coursera.org/verify/URKZNRDXFMC5](https://coursera.org/verify/URKZNRDXFMC5)  
- **Description:** Focuses on risk management, security frameworks, controls, and practical approaches to identifying and mitigating security risks.

---

## Portfolio Project 1: ICMP Flood Denial-of-Service Incident Response

**Role:** Cybersecurity Analyst  
**Organization Type:** Multimedia / Digital Services Company (Web Design, Graphic Design, Social Media Marketing)  
**Frameworks Applied:** NIST Cybersecurity Framework (CSF)

### Summary
The organization experienced a volumetric DoS attack via an ICMP echo-request (ping) flood that entered through an unconfigured firewall. Internal network services were unavailable for approximately two hours. The incident response team contained the attack by blocking inbound ICMP, isolating non-critical services, and restoring critical services. Post-incident actions included implementing rate limiting, source IP verification (anti-spoofing), network monitoring, and IDS/IPS filtering.

### Attack Type & Impact
- **Attack:** Volumetric ICMP flood (ping flood)
- **Vector:** Unrestricted inbound ICMP on the perimeter firewall
- **Duration:** Approximately 2 hours
- **Impact:** Loss of availability to internal systems and client-facing services. No evidence of data compromise or unauthorized access.

### NIST CSF Analysis

| Function   | Gap Identified | Improvement Actions |
|------------|----------------|---------------------|
| **Identify** | Unconfigured firewall and no prior risk assessment of ICMP exposure | Regular configuration audits, asset inventory, and risk assessments focused on DoS vectors |
| **Protect**  | Missing default-deny rules and rate limiting | Enforce least-privilege firewall policies, ICMP rate limiting, anti-spoofing, change management, and staff training |
| **Detect**   | Detection was reactive (noticed after services failed) | Continuous monitoring with traffic baselines, IDS/IPS rules for high-volume ICMP, centralized alerting, and periodic detection testing |
| **Respond**  | Containment worked but process was informal | Formal DoS playbook, defined roles, structured post-incident reviews, and tabletop exercises |
| **Recover**  | Critical services restored in ~2 hours | Tested recovery procedures, post-restoration integrity checks, stakeholder communication, and lessons learned fed back into controls |

### Key Recommendations
- Apply defense-in-depth: perimeter controls + monitoring + process.
- Formalize incident response and recovery steps to reduce future impact.
- Conduct quarterly firewall configuration audits to prevent similar gaps.

---

## Portfolio Project 2: Network Protocols & Common Attacks Reference Sheet

**Purpose:** Quick reference demonstrating foundational knowledge of network protocols, attack vectors, and detection/prevention methods.

### Common Network Protocols

| Protocol | Layer (TCP/IP) | Port(s)     | Purpose                              | Security Notes                                      |
|----------|----------------|-------------|--------------------------------------|-----------------------------------------------------|
| ICMP     | Internet       | N/A         | Error reporting, diagnostics (ping)  | Common DoS vector. Rate-limit or restrict.          |
| TCP      | Transport      | Various     | Reliable connection-oriented transfer| Vulnerable to SYN floods targeting the handshake.   |
| UDP      | Transport      | Various     | Fast, connectionless transfer        | Used by DNS; can be abused in amplification attacks.|
| DNS      | Application    | 53 (UDP/TCP)| Resolves domain names to IP addresses| Critical service; failures often appear as "port unreachable." |
| HTTP     | Application    | 80          | Unencrypted web traffic              | Insecure; migrate to HTTPS.                         |
| HTTPS    | Application    | 443         | Encrypted web traffic (TLS)          | Preferred for protecting data in transit.           |
| SSH      | Application    | 22          | Secure remote access                 | Replaces Telnet; prefer key-based authentication.   |

### Common Network Attacks

| Attack          | Type              | How It Works                                      | Key Defenses                                      |
|-----------------|-------------------|---------------------------------------------------|---------------------------------------------------|
| ICMP Flood      | Volumetric DoS    | Flood of ping packets saturates bandwidth/CPU     | Rate limiting, anti-spoofing, default-deny rules  |
| SYN Flood       | DoS               | Incomplete TCP handshakes exhaust server resources| SYN cookies, rate limiting, firewall rules        |
| Smurf Attack    | DoS (amplified)   | Spoofed ICMP sent to broadcast address            | Disable directed broadcasts, anti-spoofing        |
| On-path (MitM)  | Interception      | Attacker sits between parties and intercepts data | Encryption (TLS)                                  |
| IP Spoofing     | Spoofing          | Forged source IP to impersonate trusted systems   | Ingress filtering, anti-spoofing on firewalls     |

### Detection & Monitoring Tools
- **Packet analyzers** (tcpdump, Wireshark): Inspect traffic for floods or failed connections.
- **IDS/IPS**: Signature and anomaly detection for volumetric attacks.
- **SIEM**: Correlate logs from firewalls, IDS/IPS, and network devices.
- **Flow logs** (NetFlow): Track volume and sources without full packet capture.
- **Firewall logs**: Confirm rule effectiveness and blocked traffic.

---

## Summary
This portfolio demonstrates practical application of cybersecurity fundamentals, including incident response using the NIST CSF, understanding of network protocols and common attacks, and completion of core Google Cybersecurity Certificate courses. The projects focus on real-world scenarios relevant to junior SOC, network security, and risk management roles.
