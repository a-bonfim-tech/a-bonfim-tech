# André Bonfim — SOC Analyst | Security Operations

I investigate alerts, correlate evidence, assess severity, and document clear closure or escalation decisions.

## SOC Analyst Lab — Primary SOC Portfolio

**[View SOC Analyst Lab](https://github.com/a-bonfim-tech/soc-analyst-lab)**

**7 documented SOC investigations · 3 Tier 2 escalation decisions · 9 evidence/telemetry categories**

Microsoft Defender for Endpoint / Defender XDR · Microsoft Sentinel · Windows · phishing/email · network · KQL · Sigma

**Primary proof:** [SOC-2026-006 — EDR-to-SIEM Incident Lifecycle](https://github.com/a-bonfim-tech/soc-analyst-lab/blob/main/03-investigations/SOC-2026-006/investigation.md)

Defender for Endpoint alerts → Defender XDR incident → Microsoft Sentinel + KQL → severity reassessment → analyst disposition → resolution.

Evidence: documented investigations in controlled laboratory environments. Individual cases identify their own evidence provenance and limitations.

## Supporting SOC Projects

**[TShark Teamwork SOC Case Study](https://github.com/a-bonfim-tech/tshark-teamwork-soc-case-study)**

Reproducible synthetic PCAP lab with TShark packet/TCP/HTTP analysis, retained outputs, timeline reconstruction, SHA-256 integrity verification and a Tier 1 triage interpretation. Historical TryHackMe training is separately labeled.

**[Cybersecurity Private Cloud Homelab](https://github.com/a-bonfim-tech/cybersecurity-private-cloud-homelab)**

Native FreeBSD PF lab segmentation, routing and NAT evidence; bounded Suricata offline positive/negative tests; Wazuh-native rule evaluation. This does not claim production SIEM operation or a unified live packet path.

[Portfolio index](PORTFOLIO_INDEX.md) · [CV / LinkedIn evidence map](SOC_PORTFOLIO_TO_CV_MAP.md)

## Open Source — External Validation

**Velociraptor — merged upstream contribution**

[PR #5046 — Fix offline collector source precondition enforcement](https://github.com/Velocidex/velociraptor/pull/5046)

Fixed offline collector handling of source-level preconditions and added regression coverage. **Merged upstream.**

**osquery — open upstream contribution**

[PR #9119 — Fix scheduled_tasks hidden state on Windows](https://github.com/osquery/osquery/pull/9119)

Submitted a fix for Windows scheduled-task hidden-state reporting with a regression test. **Open upstream PR — not merged.**

## Professional Cybersecurity Experience

### Legal Pythia — SOC Analyst Tier 1 Intern
**November–December 2026 · Internship expected to end 28 December 2026**

- Contributing to security operations activities and technical security analysis.
- Developing a lightweight intrusion detection system proof of concept in Rust, covering TCP, UDP, ICMP, DNS and ARP traffic analysis and host/flow statistics.
- Building modular detectors and initial detection logic for port scanning and SYN flood activity.
- Structuring JSON alerts with severity, technical evidence and MITRE ATT&CK references where applicable.
- Planning controlled Docker-lab tests; brute force, ARP spoofing and DNS tunnelling remain investigation/planning areas, not claimed completed detections.

### Panos.AI — Cybersecurity Intern
**June–August 2026 · 320 hours · Berlin**

- Assessed and documented cloud security controls for encryption in transit and at rest, IAM, MFA, privileged access and audit logging.
- Reviewed TLS 1.3, HTTPS, certificate validation, HTTP-to-HTTPS redirection, HSTS and Azure Storage Encryption.
- Assessed evidence sufficiency and distinguished observed results from unsupported conclusions.
- Collaborated through GitHub pull requests, GitHub Actions, CodeQL and Linear; documented results in Python, JSON, JSON Schema and Markdown.

## Additional Security Projects

- [Security+ Crypto Lab](https://github.com/a-bonfim-tech/security-plus-crypto-lab) — retained local TLS handshake and certificate-analysis evidence.
- [Velociraptor contribution](https://github.com/Velocidex/velociraptor/pull/5046) — merged upstream.
- [osquery contribution](https://github.com/osquery/osquery/pull/9119) — open upstream PR.

## Contact & Continued Development

[LinkedIn](https://www.linkedin.com/in/andr%C3%A9-bonfim) · [GitHub](https://github.com/a-bonfim-tech)

[TryHackMe](https://tryhackme.com/p/a.bonfim.tech) · [Coursera](https://www.coursera.org/user/387e903d6f45f8fb94e4fa3725859059)

## Training & Credentials

**MSIT GmbH — Cybersecurity Bootcamp · Security Operations Center Analysis**

2,720 instructional hours · June 2025 – August 2026

**Google Cybersecurity Professional Certificate** · February 2026

**ISC2 — Incident Response, Business Continuity and Disaster Recovery Concepts** · February 2026
