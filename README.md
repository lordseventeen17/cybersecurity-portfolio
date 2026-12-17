<h1 style="color: #4169E1;">Cybersecurity Portfolio 🛡️</h1>

<h3 style="color: #C41E3A;">Desmond R. Whitlock</h3>

![GitHub](https://img.shields.io/badge/GitHub-lordseventeen17-C41E3A?style=for-the-badge&logo=github&logoColor=white)
![Google Cybersecurity](https://img.shields.io/badge/Google_Cybersecurity-Certificate-4169E1?style=for-the-badge&logo=google&logoColor=white)
![NIST CSF](https://img.shields.io/badge/NIST_CSF-Applied-C41E3A?style=for-the-badge)
![Incident Response](https://img.shields.io/badge/Incident_Response-NIST_CSF-4169E1?style=for-the-badge)

<p style="color: #4169E1;"><strong>Focus Areas:</strong> Network Security • Incident Response • Risk Management • Security Frameworks</p>
<p style="color: #C41E3A;"><strong>Last Updated:</strong> December 2026</p>

---

## <span style="color: #4169E1;">🎓 Certifications</span>

### <span style="color: #C41E3A;">Google Cybersecurity Certificate – Foundations of Cybersecurity</span>
| | |
|---|---|
| **Issued** | September 30, 2026 |
| **Issuer** | Google (via Coursera) |
| **Credential ID** | `22W5X585970D` |
| **Verify** | [View Certificate](https://coursera.org/verify/22W5X585970D) |

> Introductory course covering core cybersecurity concepts, the CIA triad, security frameworks (including NIST CSF), common threats, and foundational security principles.

### <span style="color: #4169E1;">Google Cybersecurity Certificate – Play It Safe: Manage Security Risks</span>
| | |
|---|---|
| **Issued** | October 20, 2026 |
| **Issuer** | Google (via Coursera) |
| **Credential ID** | `URKZNRDXFMC5` |
| **Verify** | [View Certificate](https://coursera.org/verify/URKZNRDXFMC5) |

> Focuses on risk management, security frameworks, controls, and practical approaches to identifying and mitigating security risks.

---

## <span style="color: #C41E3A;">🚨 Portfolio Project 1: ICMP Flood DoS Incident Response</span>

| | |
|---|---|
| **Role** | Cybersecurity Analyst |
| **Organization** | Multimedia / Digital Services Company |
| **Framework** | NIST Cybersecurity Framework (CSF) |

### Summary
Volumetric DoS attack via an ICMP echo-request flood entered through an unconfigured firewall, making internal services unavailable for ~2 hours. Contained by blocking inbound ICMP, isolating non-critical services, and restoring critical ones. Follow-up actions included rate limiting, anti-spoofing, monitoring, and IDS/IPS filtering.

### Attack Details
- **Type:** Volumetric ICMP flood
- **Vector:** Unrestricted inbound ICMP on perimeter firewall
- **Impact:** Availability loss (no data compromise)

### NIST CSF Analysis

| Function | Gap Identified | Improvement Actions |
|----------|----------------|---------------------|
| **Identify** | Unconfigured firewall; no prior ICMP risk assessment | Regular configuration audits, asset inventory, DoS-focused risk assessments |
| **Protect** | Missing default-deny & rate limiting | Least-privilege rules, ICMP rate limiting, anti-spoofing, change management |
| **Detect** | Reactive detection only | Traffic baselines, IDS/IPS for high-volume ICMP, centralized alerting |
| **Respond** | Informal process | Formal DoS playbook, defined roles, post-incident reviews, tabletop exercises |
| **Recover** | Services restored in ~2 hours | Tested recovery procedures, integrity checks, lessons learned feedback loop |

### Key Recommendations
- Apply defense-in-depth (perimeter controls + monitoring + process)
- Formalize incident response and recovery
- Conduct quarterly firewall configuration audits

---

## <span style="color: #4169E1;">🔌 Portfolio Project 2: Network Protocols & Common Attacks</span>

Quick reference demonstrating knowledge of protocols, attack vectors, and defenses.

### Common Network Protocols

| Protocol | Layer | Port(s) | Purpose | Security Notes |
|----------|-------|---------|---------|----------------|
| ICMP | Internet | N/A | Diagnostics (ping) | Common DoS vector — rate-limit or restrict |
| TCP | Transport | Various | Reliable connections | Vulnerable to SYN floods |
| UDP | Transport | Various | Fast, connectionless | DNS / amplification risks |
| DNS | Application | 53 | Name resolution | Critical service |
| HTTPS | Application | 443 | Encrypted web | Preferred over HTTP |
| SSH | Application | 22 | Secure remote access | Prefer key-based auth |

### Common Attacks & Defenses

| Attack | Type | Key Defenses |
|--------|------|--------------|
| ICMP Flood | Volumetric DoS | Rate limiting, anti-spoofing, default-deny |
| SYN Flood | DoS | SYN cookies, rate limiting, firewall rules |
| Smurf Attack | Amplified DoS | Disable directed broadcasts, anti-spoofing |
| On-path (MitM) | Interception | Encryption (TLS) |
| IP Spoofing | Spoofing | Ingress filtering, anti-spoofing |

### Detection Tools
- Packet analyzers (tcpdump, Wireshark)
- IDS/IPS for signature & anomaly detection
- SIEM for log correlation
- Flow logs (NetFlow)
- Firewall logs

---

## <span style="color: #C41E3A;">Summary</span>

This portfolio demonstrates practical application of cybersecurity fundamentals through:
- Completed Google Cybersecurity Certificate courses
- Real-world incident response analysis using the NIST CSF
- Solid understanding of network protocols and common attack vectors

Relevant for junior SOC, network security, and risk management roles.
