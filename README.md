# André Bonfim — SOC Analyst | Security Operations

My SOC portfolio demonstrates alert triage, evidence correlation, severity assessment, and documented closure or escalation decisions in controlled laboratories.

## SOC Analyst Lab — Primary SOC Portfolio

**[View SOC Analyst Lab](https://github.com/a-bonfim-tech/soc-analyst-lab)**

**7 documented SOC investigations · 3 Tier 2 escalation decisions · 9 evidence/telemetry categories**

Microsoft Defender for Endpoint / Defender XDR · Microsoft Sentinel · Windows · phishing/email · network · KQL · Sigma

**Primary proof:** [SOC-2026-003 — Windows endpoint investigation](https://github.com/a-bonfim-tech/soc-analyst-lab/blob/main/03-investigations/SOC-2026-003/CASE_OVERVIEW.md)

Windows Security, Sysmon and PowerShell telemetry correlation; severity reassessment from Medium to Low.

Evidence: documented investigations in controlled laboratory environments. Individual cases identify their own evidence provenance and limitations.

## Supporting SOC Projects

**[TShark Teamwork SOC Case Study](https://github.com/a-bonfim-tech/tshark-teamwork-soc-case-study)**

Reproducible synthetic PCAP lab with TShark packet/TCP/HTTP analysis, retained outputs, timeline reconstruction, SHA-256 integrity verification, automated HTTP timeline and form-field checks, and a Tier 1 triage interpretation. Historical TryHackMe training is separately labeled.

**[Cybersecurity Private Cloud Homelab](https://github.com/a-bonfim-tech/cybersecurity-private-cloud-homelab)**

Native FreeBSD PF lab segmentation, routing and NAT evidence; bounded Suricata offline positive/negative tests; Wazuh-native rule evaluation, a documented Tier 1 triage case and illustrative Tier 2 handover. This does not claim production SIEM operation or a unified live packet path.

[Portfolio index](PORTFOLIO_INDEX.md) · [CV / LinkedIn evidence map](SOC_PORTFOLIO_TO_CV_MAP.md)

## Open Source — External Validation

**Velociraptor — merged upstream contribution**

[PR #5046 — Fix offline collector source precondition enforcement](https://github.com/Velocidex/velociraptor/pull/5046)

Fixed offline collector handling of source-level preconditions and added regression coverage. **Merged upstream.**

**osquery — open upstream contribution**

[PR #9119 — Fix scheduled_tasks hidden state on Windows](https://github.com/osquery/osquery/pull/9119)

Submitted a fix for Windows scheduled-task hidden-state reporting with a regression test. **Open upstream PR — not merged.**

**Microsoft Sentinel — draft upstream contribution**

[PR #16030 — ASIM OpenSSH parser support for sshd-session](https://github.com/Azure/Azure-Sentinel/pull/16030)

Updated parser filters for OpenSSH 9.8+ authentication telemetry. **Draft PR — not yet ready for upstream review or merge.**

**pySigma Kusto backend — open upstream contribution**

[PR #53 — Fix IPv6 CIDR conversion](https://github.com/AttackIQ/pySigma-backend-kusto/pull/53)

Added IP-family-aware KQL generation and regression tests; 125 tests reported passing. Query generation tests do not establish live Kusto execution.

**Google Timesketch — open upstream contribution**

[PR #3916 — Persist analyzer initialization failures](https://github.com/google/timesketch/pull/3916)

Added error-state persistence and a regression test for analyzer initialization failures. Local validation on Python 3.14.11: Black and Pylint passed; the affected test module reported 16 passed and 2 skipped. The latest formatting-only commit is `a9281ea3`. Upstream workflow execution is awaiting maintainer approval; **not merged**.

## Professional Cybersecurity Experience

### Legal Pythia — SOC Analyst Tier 1 Intern
**November–December 2026 · Internship expected to end 28 December 2026**

- Contributing to security operations activities and technical security analysis during a supervised internship.
- Developing a Rust-based network traffic monitoring proof of concept as part of IDS development, with work on packet parsing, TCP/HTTP traffic tracking and latency measurement.
- Improving input validation, arithmetic robustness and automated tests; documenting architectural decisions and participating in code review.
- Exploring additional protocol coverage and detection approaches; planned capabilities are not presented as implemented or production-validated.

### Panos.AI — Cybersecurity Intern
**June–August 2026 · 320 hours · Berlin**

- Assessed and documented cloud security controls for encryption in transit and at rest, IAM, MFA, privileged access and audit logging.
- Reviewed TLS 1.3, HTTPS, certificate validation, HTTP-to-HTTPS redirection, HSTS and Azure Storage Encryption.
- Assessed evidence sufficiency and distinguished observed results from unsupported conclusions.
- Collaborated through GitHub pull requests, GitHub Actions, CodeQL and Linear; documented results in Python, JSON, JSON Schema and Markdown.

## Additional Security Projects

**[Officer-Bound Digital Investigation Agent](https://github.com/a-bonfim-tech/officer-bound-digital-investigation-agent)**

Go reference implementation exploring human-bound authorization, default-deny controls, replay protection, auditability, provenance and evidence integrity. Presented as a security engineering project, not as a production SOC platform.

- [Security+ Crypto Lab](https://github.com/a-bonfim-tech/security-plus-crypto-lab) — retained local TLS handshake and certificate-analysis evidence.

## Contact & Continued Development

[LinkedIn](https://www.linkedin.com/in/andr%C3%A9-bonfim) · [GitHub](https://github.com/a-bonfim-tech)

[TryHackMe](https://tryhackme.com/p/a.bonfim.tech) · [Coursera](https://www.coursera.org/user/387e903d6f45f8fb94e4fa3725859059)

## Training & Credentials

**MSIT GmbH — Cybersecurity Bootcamp · Security Operations Center Analysis**

2,720 instructional hours · June 2025 – August 2026

**Google Cybersecurity Professional Certificate** · February 2026

**ISC2 — Incident Response, Business Continuity and Disaster Recovery Concepts** · February 2026
