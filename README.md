# Awesome-Threat-Detection-Management

# Top Threat Detection & Management Tools Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Cloud SIEM, XDR/EDR Telemetry, Detection-as-Code, Runtime Threat Hunting, Network IDS & Incident Response*  
**Last updated: December 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Threat Detection & Management**. These tools ingest endpoint, network, and cloud audit logs, run real-time detection-as-code rules, correlate behavioral anomalies, surface high-fidelity security alerts, and orchestrate SOC incident response.

**Examples** include Datadog Threat Management, CrowdStrike Falcon, SentinelOne, Microsoft Sentinel, Splunk ES, Exabeam, Securonix, Panther, Hunters, and Wiz (the category leaders).

**Open-source emphasis**: This section is heavily expanded with every major active project for open-source SIEM/XDR platforms, eBPF runtime threat detection, detection-as-code engines, endpoint forensics, network intrusion detection (NIDS), and SOAR/case management — ideal for SOC analysts, detection engineers, blue teamers, and security architects.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Datadog Cloud SIEM & Threat Management](https://datadoghq.com)**  
  Cloud-native security monitoring and threat detection platform analyzing operational and security logs in real time with out-of-the-box detection rules and attack path correlation.

- **[CrowdStrike Falcon](https://crowdstrike.com)**  
  AI-native cloud XDR and endpoint detection and response (EDR) platform stopping breaches with behavioral telemetry, threat intelligence, and automated remediation.

- **[SentinelOne Singularity](https://sentinelone.com)**  
  Autonomous AI-powered XDR platform providing real-time threat prevention, detection, and automated rollback across endpoints, cloud workloads, and identities.

- **[Microsoft Sentinel](https://microsoft.com)**  
  Cloud-native SIEM and SOAR solution delivering scalable security analytics, KQL threat hunting, UEBA, and Microsoft Defender XDR integration.

- **[Splunk Enterprise Security (Splunk ES)](https://splunk.com)**  
  Enterprise SIEM platform offering risk-based alerting (RBA), MITRE ATT&CK threat correlation, custom SPL detections, and incident investigation workflows.

- **[Exabeam](https://exabeam.com)**  
  AI-driven security operations platform specializing in User and Entity Behavior Analytics (UEBA), automated timeline reconstruction, and threat detection.

- **[Securonix](https://securonix.com)**  
  Unified Defense SIEM platform combining cloud-native log analytics, UEBA behavioral modeling, and automated threat detection and response.

- **[Panther](https://panther.com)**  
  Cloud-native SIEM built for detection-as-code, allowing security teams to write Python detection rules over high-scale security data lakes.

- **[Hunters](https://hunters.security)**  
  Open-schema SOC platform and SIEM replacement automating multi-source telemetry ingestion, threat correlation, and alert triage.

- **[Wiz (Wiz Defend & CNAPP)](https://wiz.io)**  
  Cloud security platform uniting cloud posture management with runtime eBPF threat detection (Wiz Defend) and real-time attack path analysis.


## Open-Source GitHub Projects

- **[Wazuh](https://github.com)**  
  Unified open-source XDR and SIEM platform providing endpoint threat detection, file integrity monitoring (FIM), log analysis, and active incident response.

- **[Falco](https://github.com)**  
  CNCF graduated cloud-native runtime security and threat detection engine using eBPF to alert on anomalous Linux kernel syscalls and Kubernetes activity.

- **[Tetragon (Cilium)](https://github.com)**  
  eBPF-based security observability and runtime enforcement tool capable of detecting and blocking malicious process execution, network sockets, and file access in real time.

- **[Tracee (Aqua Security)](https://github.com)**  
  Open-source Linux runtime security and forensics tool powered by eBPF to trace system events and detect container or host behavioral threats.

- **[OSSEC](https://github.com)**  
  Established, multi-platform open-source Host-based Intrusion Detection System (HIDS) performing log analysis, rootkit detection, and real-time alerting.

- **[osquery](https://github.com)**  
  SQL-powered operating system instrumentation and monitoring framework enabling security teams to query endpoint state and detect compromises across fleets.

- **[Velociraptor](https://github.com)**  
  Advanced open-source endpoint visibility, digital forensics, and continuous threat hunting platform using VQL for rapid fleet-wide detection and response.

- **[Matano](https://github.com)**  
  Open-source cloud-native security lake and detection-as-code platform on AWS using Apache Iceberg and Python rules for high-scale log threat detection.

- **[StreamAlert](https://github.com)**  
  Serverless, real-time open-source data analysis framework developed at Airbnb for ingesting logs and running Python-based threat detection rules at scale.

- **[Elastic Security (Open Detection Rules & Elastic Agent)](https://github.com)**  
  Open repository of thousands of community-maintained SIEM detection rules and threat-hunting queries mapped directly to MITRE ATT&CK.

- **[Sigma](https://github.com)**  
  Generic, open-source signature format for SIEM systems enabling detection engineers to write vendor-agnostic rules convertible to Splunk, Elastic, Sentinel, and Loki.

- **[Suricata](https://github.com)**  
  High-performance open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine inspecting live traffic for signatures and protocol anomalies.

- **[Zeek](https://github.com)**  
  Powerful open-source network analysis framework converting raw packet streams into structured, high-context transaction logs for threat hunting.

- **[Snort (Snort 3)](https://github.com)**  
  Classic open-source network intrusion prevention and detection system utilizing rule-driven packet inspection to detect exploits and malware traffic.

- **[CrowdSec](https://github.com)**  
  Modern, collaborative open-source behavior detection engine and IPS that analyzes logs to block aggressive IPs and shares crowdsourced threat intelligence.

- **[TheHive](https://github.com)**  
  Scalable, open-source Security Incident Response Platform (SIRP) designed for SOC teams to triage alerts, collaborate on cases, and run Cortex analyzers.

- **[Shuffle](https://github.com)**  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform enabling visual drag-and-drop alert enrichment and automated containment playbooks.

- **[Graylog (Open Security Log Management)](https://github.com)**  
  Centralized open-source log management and SIEM core offering real-time stream processing, correlation pipelines, and security alerting.

- **[OpenSearch (Security Analytics)](https://github.com)**  
  Open-source SIEM and security analytics plugin built into OpenSearch featuring native Sigma rule support, threat intelligence feeds, and alert findings.

- **[Grafana Loki](https://github.com)**  
  Horizontally scalable, cost-effective open-source log aggregation system widely paired with LogQL alerting rules for lightweight cloud threat detection.

### Additional Strong Open-Source Options

- **[Chainsaw](https://github.com)** for rapidly hunting and detecting threats inside Windows Event Logs using Sigma rules and built-in forensic logic.
- **[Zircolite](https://github.com)** for a standalone, fast Python-based Sigma detection tool scanning EVTX, JSON, and auditd logs without a full SIEM.
- **[Kubescape](https://github.com)** for open-source Kubernetes security posture and runtime threat detection aligned with NSA/CISA and MITRE ATT&CK frameworks.
- **[OpenCTI](https://github.com)** for enriching SIEM/XDR detections with structured STIX 2.1 threat actor and IOC intelligence.
- **[Atomic Red Team](https://github.com)** for validating threat detection rules against real-world MITRE ATT&CK adversary techniques.

**Frameworks for building custom systems**: Combine **Wazuh + osquery** (endpoint XDR & FIM), **Falco + Tetragon** (eBPF cloud/Kubernetes runtime detection), **Suricata + Zeek** (network intrusion & traffic logs), **OpenSearch Security Analytics + Sigma** (SIEM & detection-as-code), and **TheHive + Shuffle** (incident response & SOAR) for a complete open-source Threat Detection & Management stack.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- Threat detection and monitoring platforms ingest sensitive system, network, and user activity logs; deployments must comply with GDPR, HIPAA, PCI-DSS, SOC 2, and organizational privacy policies.
