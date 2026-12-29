# SOC portfolio index

**Target:** first SOC Analyst / Junior Security Operations role. This portfolio demonstrates controlled-lab work and documented technical contributions; it does not claim production SOC employment or customer incident handling.

## Public portfolio — recommended review order

| Priority | Project | What a recruiter can verify | Evidence boundary | Interview focus |
|---|---|---|---|---|
| **1 — SOC Core** | [SOC Analyst Lab](https://github.com/a-bonfim-tech/soc-analyst-lab) | Seven documented investigations; Defender for Endpoint/XDR and Microsoft Sentinel evidence in an authorized disposable lab; Windows endpoint telemetry; phishing and network cases; KQL/Sigma artifacts; severity, disposition and escalation reasoning | No production SOC employment, customer incident handling, enterprise-scale monitoring or production administration. Cases have different provenance; consult each case's evidence state. | Walk through [SOC-2026-006](https://github.com/a-bonfim-tech/soc-analyst-lab/blob/main/03-investigations/SOC-2026-006/investigation.md), then contrast with the [SOC-2026-007 phishing escalation](https://github.com/a-bonfim-tech/soc-analyst-lab/blob/main/03-investigations/SOC-2026-007/investigation.md). |
| **2 — Network Analysis** | [TShark Teamwork SOC Case Study](https://github.com/a-bonfim-tech/tshark-teamwork-soc-case-study) | Independently reproducible synthetic PCAP, generator, retained TShark packet/TCP/HTTP outputs, timeline, SHA-256 manifest and Tier 1 triage interpretation | Synthetic controlled traffic proves analysis mechanics, not real phishing, credential theft or production traffic. Historical TryHackMe training is separately labeled; its original PCAP and command transcript are not retained. | Reproduce the [PCAP lab](https://github.com/a-bonfim-tech/tshark-teamwork-soc-case-study/blob/main/REPRODUCE.md), explain the [Tier 1 triage note](https://github.com/a-bonfim-tech/tshark-teamwork-soc-case-study/blob/main/SOC_TRIAGE.md), and distinguish observed packet facts from inference. |
| **3 — Detection / Network Security** | [Cybersecurity Private Cloud Homelab](https://github.com/a-bonfim-tech/cybersecurity-private-cloud-homelab) | Native FreeBSD PF lab segmentation/routing/NAT evidence; Suricata offline positive and bounded negative PCAP tests; Wazuh 4.14.7 native `wazuh-logtest` rule evaluation; evidence manifest and CI validation | Synthetic detections and bounded native rule tests do not prove a continuously operating SIEM, production ingestion, a unified live packet path or control effectiveness. Native PF and reference nftables evidence are separate. | Explain [Wazuh execution evidence](https://github.com/a-bonfim-tech/cybersecurity-private-cloud-homelab/blob/main/docs/evidence/executions/wazuh/README.md), the [Tier 1 walkthrough](https://github.com/a-bonfim-tech/cybersecurity-private-cloud-homelab/blob/main/docs/evidence/SOC-TIER1-DETECTION-WALKTHROUGH.md), and why an IDS alert does not prove firewall blocking. |
| **4 — TLS / Cryptography** | [Security+ Crypto Lab](https://github.com/a-bonfim-tech/security-plus-crypto-lab) | Retained local TLS handshake and certificate-analysis observations | No production PKI ownership, compliance certification or incident response is claimed. | Explain the [TLS evidence](https://github.com/a-bonfim-tech/security-plus-crypto-lab/tree/main/evidence) and [reproduction procedure](https://github.com/a-bonfim-tech/security-plus-crypto-lab/blob/main/REPRODUCE.md). |

## Accepted upstream open-source contributions

- **[osquery #9119](https://github.com/osquery/osquery/pull/9119) — merged 29 December 2026:** corrected Windows `scheduled_tasks.hidden` to read the Task Scheduler `ITaskSettings::Hidden` property rather than the task's enabled state; added regression coverage verifying a hidden, disabled task reports `enabled = 0` and `hidden = 1`.
- **[Velociraptor #5046](https://github.com/Velocidex/velociraptor/pull/5046) — merged:** offline collector preconditions.

Other open and draft contributions are tracked in the profile README and are not represented as accepted upstream changes.

## Competency coverage

- **SOC investigation and triage:** alert context, evidence correlation, bounded timelines, severity reassessment, disposition and escalation.
- **SIEM / EDR:** controlled-lab Microsoft Defender XDR, Defender Advanced Hunting and Sentinel KQL evidence; Wazuh native rule-test evidence.
- **Detection engineering:** Sigma and KQL artifacts, Suricata rule testing, positive/negative controls and documented semantic limitations.
- **Network analysis:** TShark packet inspection, TCP conversation analysis, HTTP extraction, request/response correlation and PCAP integrity checks.
- **Endpoint investigation:** sanitized derived Windows Security, Sysmon and PowerShell telemetry from an authorized disposable lab.
- **Evidence handling:** provenance, hashes, reproducibility, explicit unknowns and separation of observation from inference.
- **Security engineering / open source:** C++ Windows API and COM integration, Task Scheduler property handling, regression testing and upstream code review through the merged osquery contribution.

## Important scope distinctions

- Synthetic PCAPs and fixtures are not real incidents.
- Controlled-lab Defender/Sentinel execution is not production SOC experience.
- Wazuh `wazuh-logtest` is rule evaluation, not proof of an operating SIEM pipeline.
- Suricata offline replay is not firewall enforcement.
- Native FreeBSD PF validation, reference nftables enforcement and detection tests are separate evidence packages.
- Historical TryHackMe notes are training-derived and must not be presented as independently reproduced findings.

## Recruiter-facing path

Start with the [SOC Analyst Lab README](https://github.com/a-bonfim-tech/soc-analyst-lab), then review the TShark case study and the Homelab detection walkthrough. Use the linked interview artifacts to demonstrate the exact commands, evidence, limitations and decisions you can personally explain and reproduce.

[CV / LinkedIn evidence map](SOC_PORTFOLIO_TO_CV_MAP.md)
