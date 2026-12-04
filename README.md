![Awesome Threat Detection & Management](assets/banner.svg)

<p align="center">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Threat-Detection-Management/pulls"><img src="https://img.shields.io/badge/PRs-welcome-brightgreen.svg?style=flat-square" alt="PRs Welcome" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# 🛡️ Awesome-Threat-Detection-Management

## 🚀 Top Threat Detection & Management Tools Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Cloud SIEM, XDR/EDR Telemetry, Detection-as-Code, Runtime Threat Hunting, Network IDS & Incident Response*  

**Last updated: December 2026**



This repository tracks notable **SaaS platforms** and **open-source projects** for **Threat Detection & Management**. These tools ingest endpoint, network, and cloud audit logs, run real-time detection-as-code rules, correlate behavioral anomalies, surface high-fidelity security alerts, and orchestrate SOC incident response.



**Examples** include Datadog Threat Management, CrowdStrike Falcon, SentinelOne, Microsoft Sentinel, Splunk ES, Exabeam, Securonix, Panther, Hunters, and Wiz (the category leaders).



**Open-source emphasis**: This section is heavily expanded with every major active project for open-source SIEM/XDR platforms, eBPF runtime threat detection, detection-as-code engines, endpoint forensics, network intrusion detection (NIDS), and SOAR/case management — ideal for SOC analysts, detection engineers, blue teamers, and security architects.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📑 Table of Contents

- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)

- [🔓 Open-Source GitHub Projects](#-open-source-github-projects)

- [🤝 How to Contribute](#-how-to-contribute)

- [⚠️ Disclaimer](#️-disclaimer)

- [⭐ Star History](#-star-history)

- [💖 Support](#-support)



## ☁️ SaaS/Hosted Platforms

### Sector Overview & Market Dynamics

The global SIEM market is estimated at **$6.7B–$12.1B in 2026** (growing at ~10–15% CAGR), while the broader cybersecurity threat detection systems market is valued at **$222B–$279B+**. The sector is **moderately concentrated and actively consolidating**—dominated at the enterprise core by major platform vendors (Microsoft, CrowdStrike, Cisco/Splunk, Google/Wiz) bundling SIEM, XDR, and CNAPP, alongside specialized cloud-native innovators.

| Platform | Description | Starting Pricing | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| --- | --- | --- | --- | --- |
| **[Microsoft Sentinel](https://microsoft.com)** | Cloud-native SIEM and SOAR solution delivering scalable security analytics, KQL threat hunting, UEBA, and Microsoft Defender XDR integration. | **$4.30/GB** ingested (Pay-As-You-Go Analytics tier, East US) | **31-day free trial**: first **10 GB/day** of data ingestion free (up to 20 workspaces per Azure tenant) | **~$3.5T–$3.66T** market cap (~$331.8B FY26 revenue) |
| **[CrowdStrike Falcon](https://crowdstrike.com)** | AI-native cloud XDR and endpoint detection and response (EDR) platform stopping breaches with behavioral telemetry, threat intelligence, and automated remediation. | **$59.99/device/year** (Falcon Go, annual; $7.99/device/mo); **$184.99/device/year** (Falcon Enterprise with EDR) | **15-day free trial** (no credit card required; includes Falcon Prevent, Device Control, and toggleable EDR modules) | **~$225B–$240B** market cap (~$4.81B FY26 revenue) |
| **[Datadog Cloud SIEM & Threat Management](https://datadoghq.com)** | Cloud-native security monitoring and threat detection platform analyzing operational and security logs in real time with out-of-the-box detection rules and attack path correlation. | **$5.00 per 1M events / GB** analyzed (annual commitment; $6.00–$7.50 on-demand, plus log ingestion) | **14-day free trial** of the full platform (includes Cloud SIEM and Log Management; credit card typically required) | **~$60B–$65B** market cap (~$4.28B TTM revenue) |
| **[Wiz (Wiz Defend & CNAPP)](https://wiz.io)** | Cloud security platform uniting cloud posture management with runtime eBPF threat detection (Wiz Defend) and real-time attack path analysis. | **~$24,000/year** (baseline CNAPP plan for ~100 cloud workloads; Wiz Defend priced as add-on) | **14-day free trial / PoC** with unlimited access to evaluate cloud, code, and AI environments | **$32B** acquisition by Google (~$1B+ ARR) |
| **[Splunk Enterprise Security (Splunk ES)](https://splunk.com)** | Enterprise SIEM platform offering risk-based alerting (RBA), MITRE ATT&CK threat correlation, custom SPL detections, and incident investigation workflows. | **~$1,800–$2,500 per GB/day annually** (core Splunk ingest, plus ES app; ~$116/GB/mo on AWS Marketplace) | **14-day cloud trial** (up to **5 GB/day**); **60-day** self-hosted trial; permanent **Splunk Free** tier capped at **500 MB/day** | **$28B** acquisition by Cisco (~$4.2B pre-acquisition revenue) |
| **[SentinelOne Singularity](https://sentinelone.com)** | Autonomous AI-powered XDR platform providing real-time threat prevention, detection, and automated rollback across endpoints, cloud workloads, and identities. | **$69–$99/endpoint/year** (Singularity Core); **$179.99/endpoint/year** (Singularity Complete with full EDR) | **14–30 day** partner/sales-led Proof of Concept (PoC) evaluation (no self-serve public free trial) | **~$8B–$9B** market cap (~$1.0B FY26 revenue) |
| **[Exabeam](https://exabeam.com)** | AI-driven security operations platform specializing in User and Entity Behavior Analytics (UEBA), automated timeline reconstruction, and threat detection. | **~$35,000–$75,000+/year** (base enterprise New-Scale SIEM tiers, priced by GB/day ingested) | **30–60 day** guided Proof of Value (POV) via sales/partners on live log data (no self-serve free trial) | **~$2.4B–$2.7B** valuation (~$150M–$170M est. revenue) |
| **[Panther](https://panther.com)** | Cloud-native SIEM built for detection-as-code, allowing security teams to write Python detection rules over high-scale security data lakes. | **$50,000/year per 1 TB/month** ingested (AWS Marketplace baseline with 1-year retention) | **Custom demo / PoC** via sales team (no self-serve free tier or public trial) | **$1.4B** last valuation (acquired by Databricks in 2026; ~$56M est. revenue) |
| **[Securonix](https://securonix.com)** | Unified Defense SIEM platform combining cloud-native log analytics, UEBA behavioral modeling, and automated threat detection and response. | **Quote-based by GB/day** capacity (Basic/Standard/Advanced tiers; unlimited analyst seats) | **Sales-coordinated PoC** only (no self-serve public free trial) | **~$1.0B** valuation (~$150M–$500M est. revenue) |
| **[Hunters](https://hunters.security)** | Open-schema SOC platform and SIEM replacement automating multi-source telemetry ingestion, threat correlation, and alert triage. | **Quote-based by data sources & entities** (decoupled from per-GB ingest pricing; cloud data lake model) | **Sales-led PoC / guided evaluation** (no self-serve public free trial) | **Private** ($118M total funding; ~$8M–$50M+ est. revenue) |





## 🔓 Open-Source GitHub Projects

- **[Grafana Loki](https://github.com/grafana/loki)** [![GitHub_Stars](https://img.shields.io/github/stars/grafana/loki?style=social&color=white)](https://github.com/grafana/loki/stargazers)  
  Horizontally scalable, cost-effective open-source log aggregation system widely paired with LogQL alerting rules for lightweight cloud threat detection.

- **[osquery](https://github.com/osquery/osquery)** [![GitHub_Stars](https://img.shields.io/github/stars/osquery/osquery?style=social&color=white)](https://github.com/osquery/osquery/stargazers)  
  SQL-powered operating system instrumentation and monitoring framework enabling security teams to query endpoint state and detect compromises across fleets.

- **[Wazuh](https://github.com/wazuh/wazuh)** [![GitHub_Stars](https://img.shields.io/github/stars/wazuh/wazuh?style=social&color=white)](https://github.com/wazuh/wazuh/stargazers)  
  Unified open-source XDR and SIEM platform providing endpoint threat detection, file integrity monitoring (FIM), log analysis, and active incident response.

- **[CrowdSec](https://github.com/crowdsecurity/crowdsec)** [![GitHub_Stars](https://img.shields.io/github/stars/crowdsecurity/crowdsec?style=social&color=white)](https://github.com/crowdsecurity/crowdsec/stargazers)  
  Modern, collaborative open-source behavior detection engine and IPS that analyzes logs to block aggressive IPs and shares crowdsourced threat intelligence.

- **[Atomic Red Team](https://github.com/redcanaryco/atomic-red-team)** [![GitHub_Stars](https://img.shields.io/github/stars/redcanaryco/atomic-red-team?style=social&color=white)](https://github.com/redcanaryco/atomic-red-team/stargazers)  
  Library of simple, focused tests mapped to MITRE ATT&CK for validating threat detection rules against real-world adversary techniques.

- **[Kubescape](https://github.com/kubescape/kubescape)** [![GitHub_Stars](https://img.shields.io/github/stars/kubescape/kubescape?style=social&color=white)](https://github.com/kubescape/kubescape/stargazers)  
  Open-source Kubernetes security posture and runtime threat detection aligned with NSA/CISA and MITRE ATT&CK frameworks.

- **[Sigma](https://github.com/SigmaHQ/sigma)** [![GitHub_Stars](https://img.shields.io/github/stars/SigmaHQ/sigma?style=social&color=white)](https://github.com/SigmaHQ/sigma/stargazers)  
  Generic, open-source signature format for SIEM systems enabling detection engineers to write vendor-agnostic rules convertible to Splunk, Elastic, Sentinel, and Loki.

- **[OpenCTI](https://github.com/OpenCTI-Platform/opencti)** [![GitHub_Stars](https://img.shields.io/github/stars/OpenCTI-Platform/opencti?style=social&color=white)](https://github.com/OpenCTI-Platform/opencti/stargazers)  
  Open-source cyber threat intelligence platform for enriching SIEM/XDR detections with structured STIX 2.1 threat actor and IOC intelligence.

- **[YARA](https://github.com/VirusTotal/yara)** [![GitHub_Stars](https://img.shields.io/github/stars/VirusTotal/yara?style=social&color=white)](https://github.com/VirusTotal/yara/stargazers)  
  Pattern-matching swiss knife for malware researchers and detection engineers to identify and classify malware samples via custom rules.

- **[Falco](https://github.com/falcosecurity/falco)** [![GitHub_Stars](https://img.shields.io/github/stars/falcosecurity/falco?style=social&color=white)](https://github.com/falcosecurity/falco/stargazers)  
  CNCF graduated cloud-native runtime security and threat detection engine using eBPF to alert on anomalous Linux kernel syscalls and Kubernetes activity.

- **[Zeek](https://github.com/zeek/zeek)** [![GitHub_Stars](https://img.shields.io/github/stars/zeek/zeek?style=social&color=white)](https://github.com/zeek/zeek/stargazers)  
  Powerful open-source network analysis framework converting raw packet streams into structured, high-context transaction logs for threat hunting.

- **[Graylog (Open Security Log Management)](https://github.com/Graylog2/graylog2-server)** [![GitHub_Stars](https://img.shields.io/github/stars/Graylog2/graylog2-server?style=social&color=white)](https://github.com/Graylog2/graylog2-server/stargazers)  
  Centralized open-source log management and SIEM core offering real-time stream processing, correlation pipelines, and security alerting.

- **[Suricata](https://github.com/OISF/suricata)** [![GitHub_Stars](https://img.shields.io/github/stars/OISF/suricata?style=social&color=white)](https://github.com/OISF/suricata/stargazers)  
  High-performance open-source Network IDS, IPS, and Network Security Monitoring (NSM) engine inspecting live traffic for signatures and protocol anomalies.

- **[MISP](https://github.com/MISP/MISP)** [![GitHub_Stars](https://img.shields.io/github/stars/MISP/MISP?style=social&color=white)](https://github.com/MISP/MISP/stargazers)  
  Open-source threat intelligence and sharing platform for storing, correlating, and distributing indicators of compromise (IOCs) across SIEMs and SOCs.

- **[Tetragon (Cilium)](https://github.com/cilium/tetragon)** [![GitHub_Stars](https://img.shields.io/github/stars/cilium/tetragon?style=social&color=white)](https://github.com/cilium/tetragon/stargazers)  
  eBPF-based security observability and runtime enforcement tool capable of detecting and blocking malicious process execution, network sockets, and file access in real time.

- **[OSSEC](https://github.com/ossec/ossec-hids)** [![GitHub_Stars](https://img.shields.io/github/stars/ossec/ossec-hids?style=social&color=white)](https://github.com/ossec/ossec-hids/stargazers)  
  Established, multi-platform open-source Host-based Intrusion Detection System (HIDS) performing log analysis, rootkit detection, and real-time alerting.

- **[Security Onion](https://github.com/Security-Onion-Solutions/securityonion)** [![GitHub_Stars](https://img.shields.io/github/stars/Security-Onion-Solutions/securityonion?style=social&color=white)](https://github.com/Security-Onion-Solutions/securityonion/stargazers)  
  Free and open platform for threat hunting, enterprise security monitoring, and log management integrating Suricata, Zeek, Wazuh, and Kibana.

- **[Tracee (Aqua Security)](https://github.com/aquasecurity/tracee)** [![GitHub_Stars](https://img.shields.io/github/stars/aquasecurity/tracee?style=social&color=white)](https://github.com/aquasecurity/tracee/stargazers)  
  Open-source Linux runtime security and forensics tool powered by eBPF to trace system events and detect container or host behavioral threats.

- **[Velociraptor](https://github.com/Velocidex/velociraptor)** [![GitHub_Stars](https://img.shields.io/github/stars/Velocidex/velociraptor?style=social&color=white)](https://github.com/Velocidex/velociraptor/stargazers)  
  Advanced open-source endpoint visibility, digital forensics, and continuous threat hunting platform using VQL for rapid fleet-wide detection and response.

- **[TheHive](https://github.com/TheHive-Project/TheHive)** [![GitHub_Stars](https://img.shields.io/github/stars/TheHive-Project/TheHive?style=social&color=white)](https://github.com/TheHive-Project/TheHive/stargazers)  
  Scalable, open-source Security Incident Response Platform (SIRP) designed for SOC teams to triage alerts, collaborate on cases, and run Cortex analyzers.

- **[Chainsaw](https://github.com/WithSecureLabs/chainsaw)** [![GitHub_Stars](https://img.shields.io/github/stars/WithSecureLabs/chainsaw?style=social&color=white)](https://github.com/WithSecureLabs/chainsaw/stargazers)  
  Rapidly hunts and detects threats inside Windows Event Logs using Sigma rules and built-in forensic logic.

- **[Snort (Snort 3)](https://github.com/snort3/snort3)** [![GitHub_Stars](https://img.shields.io/github/stars/snort3/snort3?style=social&color=white)](https://github.com/snort3/snort3/stargazers)  
  Classic open-source network intrusion prevention and detection system utilizing rule-driven packet inspection to detect exploits and malware traffic.

- **[Elastic Security (Open Detection Rules)](https://github.com/elastic/detection-rules)** [![GitHub_Stars](https://img.shields.io/github/stars/elastic/detection-rules?style=social&color=white)](https://github.com/elastic/detection-rules/stargazers)  
  Open repository of thousands of community-maintained SIEM detection rules and threat-hunting queries mapped directly to MITRE ATT&CK.

- **[StreamAlert](https://github.com/airbnb/streamalert)** [![GitHub_Stars](https://img.shields.io/github/stars/airbnb/streamalert?style=social&color=white)](https://github.com/airbnb/streamalert/stargazers)  
  Serverless, real-time open-source data analysis framework developed at Airbnb for ingesting logs and running Python-based threat detection rules at scale.

- **[Malcolm](https://github.com/cisagov/Malcolm)** [![GitHub_Stars](https://img.shields.io/github/stars/cisagov/Malcolm?style=social&color=white)](https://github.com/cisagov/Malcolm/stargazers)  
  Powerful, easily deployable network traffic analysis tool suite (developed by CISA) for full packet capture, Zeek logs, and Suricata alerts.

- **[Shuffle](https://github.com/Shuffle/Shuffle)** [![GitHub_Stars](https://img.shields.io/github/stars/Shuffle/Shuffle?style=social&color=white)](https://github.com/Shuffle/Shuffle/stargazers)  
  Open-source Security Orchestration, Automation, and Response (SOAR) platform enabling visual drag-and-drop alert enrichment and automated containment playbooks.

- **[Matano](https://github.com/matanolabs/matano)** [![GitHub_Stars](https://img.shields.io/github/stars/matanolabs/matano?style=social&color=white)](https://github.com/matanolabs/matano/stargazers)  
  Open-source cloud-native security lake and detection-as-code platform on AWS using Apache Iceberg and Python rules for high-scale log threat detection.

- **[ElastAlert 2](https://github.com/jertel/elastalert2)** [![GitHub_Stars](https://img.shields.io/github/stars/jertel/elastalert2?style=social&color=white)](https://github.com/jertel/elastalert2/stargazers)  
  Easy & flexible alerting framework for Elasticsearch and OpenSearch to detect anomalies, spikes, and threat patterns in near real time.

- **[Zircolite](https://github.com/wagga40/Zircolite)** [![GitHub_Stars](https://img.shields.io/github/stars/wagga40/Zircolite?style=social&color=white)](https://github.com/wagga40/Zircolite/stargazers)  
  Standalone, fast Python-based Sigma detection tool scanning EVTX, JSON, and auditd logs without a full SIEM.

- **[OpenSearch (Security Analytics)](https://github.com/opensearch-project/security-analytics)** [![GitHub_Stars](https://img.shields.io/github/stars/opensearch-project/security-analytics?style=social&color=white)](https://github.com/opensearch-project/security-analytics/stargazers)  
  Open-source SIEM and security analytics plugin built into OpenSearch featuring native Sigma rule support, threat intelligence feeds, and alert findings.

**🧩 Frameworks for building custom systems**: Combine **Wazuh + osquery** (endpoint XDR & FIM), **Falco + Tetragon** (eBPF cloud/Kubernetes runtime detection), **Suricata + Zeek** (network intrusion & traffic logs), **OpenSearch Security Analytics + Sigma** (SIEM & detection-as-code), and **TheHive + Shuffle** (incident response & SOAR) for a complete open-source Threat Detection & Management stack.

## 🤝 How to Contribute



1. Fork the repo.

2. Add/edit entries in `README.md` (follow existing format).

3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.

4. Submit PR with a short explanation.



Star the repo if you find it useful!



## ⚠️ Disclaimer



- This is a **community-curated** list — not exhaustive and not an endorsement.

- Threat detection and monitoring platforms ingest sensitive system, network, and user activity logs; deployments must comply with GDPR, HIPAA, PCI-DSS, SOC 2, and organizational privacy policies.

## ⭐ Star History

[![Star History Chart](https://star-history.dera.page/svg?repos=ishandutta2007/Awesome-Threat-Detection-Management&type=date&legend=top-left)](https://star-history.dera.page/#ishandutta2007/Awesome-Threat-Detection-Management&type=date&legend=top-left)
[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Threat-Detection-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Threat-Detection-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome-Threat-Detection-Management**! 🙏 If you find this curated list helpful, please consider:

- ⭐ **Starring** the repository
- 🍴 **Forking** and contributing new tools or updates
- 📢 **Sharing** it with your security & engineering community

☕ **Buy me a coffee** and support ongoing curation via the [GitHub Sponsor Dashboard](https://github.com/sponsors/ishandutta2007)!
