<div align="center">

# 🛡️ Blue Team, SOC & DFIR Toolkit — Complete Edition

**Koleksi tools, workflow, checklist, dan resource untuk Blue Team, SOC Analyst, SIEM, Log Management, Detection Engineering, Threat Hunting, DFIR, Malware Analysis, Network Security Monitoring, Threat Intelligence, Incident Response, SOAR, Cloud Detection, Email Security, dan Blue Team Labs.**

![Focus](https://img.shields.io/badge/focus-blue%20team%20%7C%20SOC%20%7C%20DFIR-7F77DD?style=flat-square)
![Usage](https://img.shields.io/badge/usage-defensive%20security-D85A30?style=flat-square)
![Category](https://img.shields.io/badge/category-detection%20%7C%20IR%20%7C%20threat%20hunting-1D9E75?style=flat-square)
![Resources](https://img.shields.io/badge/resources-199-58a6ff?style=flat-square)

</div>

---

## 📌 Tentang Repo Ini

Fokusnya adalah monitoring, SIEM, endpoint telemetry, Windows logging, detection rules, network security monitoring, threat intelligence, malware triage, incident response, forensic artifacts, cloud detection, vulnerability management, SOC automation, dan blue team labs.

Resource yang high-risk seperti malware samples, credential dumping, phishing kits, ransomware simulators, C2 frameworks, dan RAT dipisahkan ke bagian **Restricted / Research Only**.

---

## 📑 Daftar Isi

- [🎯 Blue Team Methodology, Frameworks & Checklists](#blue-team-methodology-frameworks--checklists)
- [🧠 SIEM, Log Management & SOC Platforms](#siem-log-management--soc-platforms)
- [🖥️ Endpoint Telemetry, Windows Logging & Host Visibility](#endpoint-telemetry-windows-logging--host-visibility)
- [🧩 Detection Rules, Sigma, YARA & ATT&CK Mapping](#detection-rules-sigma-yara--attck-mapping)
- [📡 Network Security Monitoring, IDS & Packet Analysis](#network-security-monitoring-ids--packet-analysis)
- [🧿 Threat Intelligence, IOC Enrichment & Case Management](#threat-intelligence-ioc-enrichment--case-management)
- [🧪 Malware Analysis, Triage & Reverse Engineering](#malware-analysis-triage--reverse-engineering)
- [💽 DFIR, Memory, Disk & Windows Artifact Forensics](#dfir-memory-disk--windows-artifact-forensics)
- [🚨 Incident Response, SOAR & Playbook Automation](#incident-response-soar--playbook-automation)
- [🛡️ Vulnerability Management, Hardening & Compliance](#vulnerability-management-hardening--compliance)
- [☁️ Cloud, Kubernetes & SaaS Detection](#cloud-kubernetes--saas-detection)
- [🔎 Threat Hunting Queries, Datasets & Detection Engineering](#threat-hunting-queries-datasets--detection-engineering)
- [📧 Email Security, Phishing Analysis & Document Triage](#email-security-phishing-analysis--document-triage)
- [🧪 Blue Team Labs, SOC Practice & Training](#blue-team-labs-soc-practice--training)
- [📝 Reporting, Evidence, Timeline & Case Documentation](#reporting-evidence-timeline--case-documentation)
- [🤖 AI-Assisted Blue Team, Detection & SOC Automation](#ai-assisted-blue-team-detection--soc-automation)
- [🚫 Restricted / Research Only](#restricted--research-only)

- [🧭 Blue Team / SOC Workflow](#-blue-team--soc-workflow)
- [✅ Blue Team / SOC Checklist](#-blue-team--soc-checklist)
- [⚖️ Disclaimer](#️-disclaimer)

---

## 🧭 Blue Team / SOC Workflow

1. **Asset & Log Source Inventory**
   - Identifikasi endpoint, server, network device, cloud accounts, identity systems, applications, EDR, firewall, proxy, DNS, email, and SIEM log sources.

2. **Log Collection & Normalization**
   - Kirim Windows Event Logs, Sysmon, Linux logs, cloud audit logs, firewall/proxy/DNS logs, EDR telemetry, and IDS alerts ke SIEM/log platform.

3. **Detection Engineering**
   - Buat rule berbasis Sigma/YARA/Suricata/Zeek/SIEM query. Map detection ke MITRE ATT&CK and define severity, false positive, and response action.

4. **Threat Hunting**
   - Hunt suspicious process execution, PowerShell abuse, credential access, persistence, lateral movement, command and control, DNS anomalies, and cloud identity anomalies.

5. **Alert Triage**
   - Validasi alert dengan context: host, user, process tree, network connection, file hash, parent/child process, timeline, IOC reputation, and business impact.

6. **Incident Response**
   - Containment, evidence collection, scoping, eradication, recovery, lessons learned, and reporting.

7. **DFIR & Malware Triage**
   - Analyze memory, disk artifacts, event logs, prefetch, Amcache, ShimCache, MFT, registry, email attachments, malware samples, and network PCAP.

8. **Threat Intelligence Enrichment**
   - Enrich IP, domain, URL, hash, email, and file indicators with TI platforms and reputation services.

9. **Detection Validation**
   - Use lab datasets, Atomic Red Team, CALDERA, EVTX samples, and safe simulations to validate detection coverage.

10. **Reporting & Improvement**
   - Document timeline, root cause, impact, affected assets, IOCs, TTPs, remediation, detection gaps, and hardening recommendations.

---

## 🎯 Blue Team Methodology, Frameworks & Checklists

| Resource | Link | Fungsi |
|---|---|---|
| MITRE ATT&CK | https://attack.mitre.org/ | Framework teknik adversary untuk detection engineering, threat hunting, dan mapping serangan. |
| MITRE D3FEND | https://d3fend.mitre.org/ | Framework defensive countermeasures untuk mapping kontrol blue team. |
| NIST Cybersecurity Framework | https://www.nist.gov/cyberframework | Framework identify, protect, detect, respond, recover. |
| NIST SP 800-61 | https://csrc.nist.gov/pubs/sp/800/61/r2/final | Computer Security Incident Handling Guide. |
| NIST SP 800-92 | https://csrc.nist.gov/pubs/sp/800/92/final | Guide to Computer Security Log Management. |
| CIS Controls | https://www.cisecurity.org/controls | Kontrol keamanan prioritas untuk hardening dan monitoring. |
| SOC-CMM | https://www.soc-cmm.com/ | SOC Capability Maturity Model. |
| The Pyramid of Pain | https://detect-respond.blogspot.com/2013/03/the-pyramid-of-pain.html | Model untuk memahami kualitas IOC dan detection. |
| MaGMa Use Case Framework | https://www.betaalvereniging.nl/wp-content/uploads/FI-ISAC-use-case-framework-verkorte-versie.pdf | Framework pengelolaan SIEM/detection use case. |
| Detection Engineering Roadmap | https://detectionengineering.io/ | Referensi detection engineering dan SOC workflow. |
| Awesome Incident Response | https://github.com/meirwah/awesome-incident-response | Awesome list incident response tools/resources. |
| Awesome Threat Detection | https://github.com/0x4D31/awesome-threat-detection | Awesome list detection engineering dan threat hunting. |
| Awesome Threat Intelligence | https://github.com/hslatman/awesome-threat-intelligence | Awesome list CTI tools dan resources. |

---

## 🧠 SIEM, Log Management & SOC Platforms

| Resource | Link | Fungsi |
|---|---|---|
| Wazuh | https://github.com/wazuh/wazuh | Open-source security monitoring, SIEM, EDR-style agent, FIM, vulnerability detection, dan compliance. |
| Elastic Stack | https://github.com/elastic/elasticsearch | Search/analytics platform untuk logs, detection, dan dashboards. |
| Kibana | https://github.com/elastic/kibana | Visualization and dashboarding untuk Elastic Stack. |
| Logstash | https://github.com/elastic/logstash | Log pipeline untuk ingest, transform, dan forward data. |
| Beats | https://github.com/elastic/beats | Lightweight shippers seperti Filebeat, Winlogbeat, Auditbeat, Packetbeat. |
| OpenSearch | https://github.com/opensearch-project/OpenSearch | Open-source search/analytics engine untuk SIEM/logging. |
| OpenSearch Dashboards | https://github.com/opensearch-project/OpenSearch-Dashboards | Dashboard dan visualization untuk OpenSearch. |
| Graylog | https://github.com/Graylog2/graylog2-server | Log management and SIEM-style platform. |
| Security Onion | https://github.com/Security-Onion-Solutions/securityonion | Linux distro/platform untuk threat hunting, NSM, dan log management. |
| Splunk | https://www.splunk.com/ | Commercial SIEM/log analytics platform. |
| Splunk Security Content | https://github.com/splunk/security_content | Detection content mapped to MITRE ATT&CK for Splunk. |
| HELK | https://github.com/Cyb3rWard0g/HELK | Hunting ELK stack untuk threat hunting lab. |
| LogonTracer | https://github.com/JPCERTCC/LogonTracer | Visualisasi Windows logon events untuk lateral movement analysis. |
| Timesketch | https://github.com/google/timesketch | Collaborative forensic timeline analysis. |

---

## 🖥️ Endpoint Telemetry, Windows Logging & Host Visibility

| Resource | Link | Fungsi |
|---|---|---|
| Sysmon | https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon | Windows system activity logging untuk process, network, registry, file, dan image load events. |
| SwiftOnSecurity Sysmon Config | https://github.com/SwiftOnSecurity/sysmon-config | Popular Sysmon config for endpoint telemetry. |
| Olaf Hartong Sysmon Modular | https://github.com/olafhartong/sysmon-modular | Modular Sysmon configuration. |
| SysmonForLinux | https://github.com/Sysinternals/SysmonForLinux | Linux version of Sysmon for endpoint telemetry. |
| Winlogbeat | https://www.elastic.co/beats/winlogbeat | Windows Event Log shipper untuk Elastic/OpenSearch pipeline. |
| Filebeat | https://www.elastic.co/beats/filebeat | Lightweight log shipper. |
| Auditbeat | https://www.elastic.co/beats/auditbeat | Linux audit and file integrity monitoring shipper. |
| osquery | https://github.com/osquery/osquery | SQL-powered endpoint visibility and inventory. |
| FleetDM Fleet | https://github.com/fleetdm/fleet | osquery fleet management platform. |
| Velociraptor | https://github.com/Velocidex/velociraptor | Endpoint DFIR, collection, and hunting platform. |
| GRR Rapid Response | https://github.com/google/grr | Remote live forensics and incident response framework. |
| Chainsaw | https://github.com/WithSecureLabs/chainsaw | Windows event log analysis and Sigma-based hunting. |
| Hayabusa | https://github.com/Yamato-Security/hayabusa | Windows event log threat hunting and timeline tool. |
| Event Log Explorer | https://eventlogxp.com/ | Windows event log analysis GUI. |
| Sysinternals Suite | https://learn.microsoft.com/en-us/sysinternals/downloads/sysinternals-suite | Windows troubleshooting and IR utilities. |

---

## 🧩 Detection Rules, Sigma, YARA & ATT&CK Mapping

| Resource | Link | Fungsi |
|---|---|---|
| Sigma | https://github.com/SigmaHQ/sigma | Generic SIEM detection rule format. |
| pySigma | https://github.com/SigmaHQ/pySigma | Python library/tooling untuk Sigma rules conversion. |
| SigmaHQ Rules | https://github.com/SigmaHQ/sigma/tree/master/rules | Community detection rules mapped to many log sources. |
| YARA | https://github.com/VirusTotal/yara | Pattern matching engine untuk malware/file detection. |
| YARA Rules | https://github.com/Yara-Rules/rules | Community YARA rules collection. |
| Neo23x0 Signature Base | https://github.com/Neo23x0/signature-base | YARA, Sigma, IOC, and detection rules by Florian Roth. |
| LOKI | https://github.com/Neo23x0/Loki | Simple IOC and YARA scanner. |
| THOR Lite | https://www.nextron-systems.com/thor-lite/ | Free IOC/YARA scanner for compromise assessment. |
| yarGen | https://github.com/Neo23x0/yarGen | Generate YARA rules from malware samples. |
| Valhalla | https://valhalla.nextron-systems.com/ | YARA and Sigma rule lookup/intelligence. |
| Suricata Rules | https://github.com/OISF/suricata | IDS/IPS rules and engine ecosystem. |
| ET Open Rules | https://rules.emergingthreats.net/open/ | Emerging Threats Open IDS rules. |
| ATT&CK Navigator | https://github.com/mitre-attack/attack-navigator | ATT&CK mapping and coverage visualization. |

---

## 📡 Network Security Monitoring, IDS & Packet Analysis

| Resource | Link | Fungsi |
|---|---|---|
| Zeek | https://github.com/zeek/zeek | Network security monitoring dan protocol logging. |
| Snort | https://www.snort.org/ | Network intrusion detection/prevention system. |
| Arkime | https://github.com/arkime/arkime | Large-scale packet capture and indexed session search. |
| Wireshark | https://gitlab.com/wireshark/wireshark | Packet capture dan protocol analysis GUI. |
| tcpdump | https://www.tcpdump.org/ | CLI packet capture tool. |
| libpcap | https://github.com/the-tcpdump-group/libpcap | Packet capture library used by many network analysis tools. |
| tshark | https://www.wireshark.org/docs/man-pages/tshark.html | CLI Wireshark untuk packet analysis. |
| NetworkMiner | https://www.netresec.com/?page=NetworkMiner | Network forensic analysis tool. |
| Brim / Zui | https://github.com/brimdata/zui | Desktop app for Zeek logs and packet analysis. |
| RITA | https://github.com/activecm/rita | Network traffic analysis for beaconing and suspicious patterns. |
| Malcolm | https://github.com/idaholab/Malcolm | Network traffic analysis suite with Zeek, Suricata, Arkime, and dashboards. |
| Kismet | https://github.com/kismetwireless/kismet | Wireless network detector, sniffer, and IDS. |

---

## 🧿 Threat Intelligence, IOC Enrichment & Case Management

| Resource | Link | Fungsi |
|---|---|---|
| MISP | https://github.com/MISP/MISP | Threat intelligence sharing platform. |
| OpenCTI | https://github.com/OpenCTI-Platform/opencti | Open-source cyber threat intelligence platform. |
| Yeti | https://github.com/yeti-platform/yeti | Threat intelligence platform for observables, TTPs, and entities. |
| TheHive | https://github.com/TheHive-Project/TheHive | Security incident response platform. |
| Cortex | https://github.com/TheHive-Project/Cortex | Observable analysis and response engine for TheHive. |
| IntelMQ | https://github.com/certtools/intelmq | Incident handling automation and threat intel processing. |
| OpenTAXII | https://github.com/eclecticiq/OpenTAXII | TAXII server implementation for threat intelligence sharing. |
| Stix2 Python | https://github.com/oasis-open/cti-python-stix2 | Python APIs for STIX 2 threat intelligence. |
| VirusTotal | https://www.virustotal.com/ | File, URL, domain, IP, and hash reputation/intelligence. |
| AlienVault OTX | https://otx.alienvault.com/ | Open threat intelligence community for IOC lookup. |
| Pulsedive | https://pulsedive.com/ | Threat intelligence search for domain, IP, URL, and IOC. |
| ThreatFox | https://threatfox.abuse.ch/ | IOC database for malware indicators. |
| URLhaus | https://urlhaus.abuse.ch/ | Malware URL database. |
| MalwareBazaar | https://bazaar.abuse.ch/ | Malware sample repository/hash lookup. |
| AbuseIPDB | https://www.abuseipdb.com/ | IP abuse reputation database. |
| GreyNoise | https://www.greynoise.io/ | Internet scanning/noise intelligence for IP reputation. |
| Intelligence X SDK | https://github.com/IntelligenceX/SDK | SDK untuk OSINT, breach/search intelligence, dan enrichment workflow legal. |

---

## 🧪 Malware Analysis, Triage & Reverse Engineering

| Resource | Link | Fungsi |
|---|---|---|
| CAPE Sandbox | https://github.com/kevoreilly/CAPEv2 | Malware analysis sandbox based on Cuckoo with advanced analysis features. |
| Cuckoo Sandbox | https://github.com/cuckoosandbox/cuckoo | Automated malware analysis sandbox; legacy but useful reference. |
| Assemblyline | https://github.com/CybercentreCanada/assemblyline | Malware detection and analysis platform. |
| REMnux | https://remnux.org/ | Linux toolkit for malware analysis and reverse engineering. |
| FLARE VM | https://github.com/mandiant/flare-vm | Windows malware analysis and reverse engineering VM setup. |
| Ghidra | https://github.com/NationalSecurityAgency/ghidra | Reverse engineering suite. |
| Cutter | https://github.com/rizinorg/cutter | GUI reverse engineering platform powered by Rizin. |
| x64dbg | https://github.com/x64dbg/x64dbg | Windows debugger for malware/reverse engineering. |
| Detect It Easy | https://github.com/horsicq/Detect-It-Easy | File type, packer, and compiler detection. |
| PEStudio | https://www.winitor.com/ | Static malware triage tool for Windows executables. |
| FLOSS | https://github.com/mandiant/flare-floss | Extract obfuscated strings from malware. |
| CyberChef | https://github.com/gchq/CyberChef | Encoding, decoding, and data transformation tool. |
| PE-bear | https://github.com/hasherezade/pe-bear | Portable Executable reverse engineering tool. |
| DIE Scripts | https://github.com/horsicq/DIE-engine | Detect It Easy engine and signatures. |

---

## 💽 DFIR, Memory, Disk & Windows Artifact Forensics

| Resource | Link | Fungsi |
|---|---|---|
| Volatility 3 | https://github.com/volatilityfoundation/volatility3 | Memory forensics framework. |
| Volatility 2 | https://github.com/volatilityfoundation/volatility | Legacy memory forensics framework. |
| Rekall | https://github.com/google/rekall | Memory forensic framework; archived but useful reference. |
| Autopsy | https://github.com/sleuthkit/autopsy | Digital forensics platform. |
| The Sleuth Kit | https://github.com/sleuthkit/sleuthkit | Disk image and filesystem forensic toolkit. |
| KAPE | https://www.kroll.com/en/services/cyber-risk/incident-response-litigation-support/kape | Kroll Artifact Parser and Extractor for Windows triage. |
| Eric Zimmerman's Tools | https://ericzimmerman.github.io/#!index.md | Windows forensic artifact parsers. |
| MFTECmd | https://github.com/EricZimmerman/MFTECmd | MFT parser. |
| EvtxECmd | https://github.com/EricZimmerman/evtx | Windows EVTX parser. |
| AmcacheParser | https://github.com/EricZimmerman/AmcacheParser | Amcache artifact parser. |
| RECmd | https://github.com/EricZimmerman/RECmd | Windows Registry parser. |
| PECmd | https://github.com/EricZimmerman/PECmd | Prefetch parser. |
| JLECmd | https://github.com/EricZimmerman/JLECmd | Jump List parser. |
| LECmd | https://github.com/EricZimmerman/LECmd | LNK file parser. |
| Plaso / log2timeline | https://github.com/log2timeline/plaso | Timeline generation from forensic artifacts. |

---

## 🚨 Incident Response, SOAR & Playbook Automation

| Resource | Link | Fungsi |
|---|---|---|
| Shuffle | https://github.com/Shuffle/Shuffle | Open-source SOAR automation platform. |
| n8n | https://github.com/n8n-io/n8n | Workflow automation platform for SOC playbooks and integrations. |
| DFIR-IRIS | https://github.com/dfir-iris/iris-web | Incident response platform for collaborative investigations. |
| RTIR | https://bestpractical.com/request-tracker | Request Tracker for Incident Response. |
| StackStorm | https://github.com/StackStorm/st2 | Event-driven automation platform. |
| Huginn | https://github.com/huginn/huginn | Automation agents for monitoring and workflows. |
| Mattermost Playbooks | https://github.com/mattermost/mattermost-plugin-playbooks | Incident response playbooks and collaboration. |
| IR Playbook Gallery | https://github.com/counteractive/incident-response-plan-template | Incident response plan template. |
| APTSimulator | https://github.com/NextronSystems/APTSimulator | Windows batch script to simulate attacker behavior for detection validation. |

---

## 🛡️ Vulnerability Management, Hardening & Compliance

| Resource | Link | Fungsi |
|---|---|---|
| Greenbone / OpenVAS | https://github.com/greenbone/gvmd | Vulnerability scanning dan management platform. |
| Nessus Essentials | https://www.tenable.com/products/nessus/nessus-essentials | Free vulnerability scanner edition for limited IPs. |
| Nuclei | https://github.com/projectdiscovery/nuclei | Template-based scanner for CVE, exposure, misconfiguration, and web/API issues. |
| Nuclei Templates | https://github.com/projectdiscovery/nuclei-templates | Detection templates for Nuclei. |
| Vuls | https://github.com/future-architect/vuls | Agentless vulnerability scanner for Linux/FreeBSD. |
| Lynis | https://github.com/CISOfy/lynis | Security auditing tool for Unix/Linux systems. |
| Trivy | https://github.com/aquasecurity/trivy | Vulnerability/misconfiguration scanner for container, filesystem, IaC, Kubernetes, and secrets. |
| Grype | https://github.com/anchore/grype | Vulnerability scanner for container image and filesystem. |
| OpenSCAP | https://github.com/OpenSCAP/openscap | SCAP compliance and vulnerability checking. |
| DefectDojo | https://github.com/DefectDojo/django-DefectDojo | Vulnerability management and reporting platform. |
| Faraday Community | https://github.com/infobyte/faraday | Security workspace and vulnerability management. |
| Wazuh Vulnerability Detection | https://documentation.wazuh.com/current/user-manual/capabilities/vulnerability-detection/index.html | Wazuh capability for vulnerability detection. |

---

## ☁️ Cloud, Kubernetes & SaaS Detection

| Resource | Link | Fungsi |
|---|---|---|
| AWS CloudTrail | https://docs.aws.amazon.com/awscloudtrail/latest/userguide/cloudtrail-user-guide.html | AWS audit logging service. |
| AWS GuardDuty | https://aws.amazon.com/guardduty/ | AWS threat detection service. |
| AWS Security Hub | https://aws.amazon.com/security-hub/ | AWS security posture and findings aggregation. |
| Azure Activity Log | https://learn.microsoft.com/en-us/azure/azure-monitor/essentials/activity-log | Azure control-plane audit logs. |
| Microsoft Sentinel | https://learn.microsoft.com/en-us/azure/sentinel/ | Cloud-native SIEM/SOAR for Microsoft/Azure environments. |
| Microsoft Defender XDR | https://learn.microsoft.com/en-us/defender-xdr/ | Microsoft extended detection and response platform. |
| Google Cloud Audit Logs | https://cloud.google.com/logging/docs/audit | GCP audit logging. |
| Google Security Command Center | https://cloud.google.com/security-command-center | GCP security and risk management. |
| Falco | https://github.com/falcosecurity/falco | Cloud-native runtime threat detection. |
| Falco Rules | https://github.com/falcosecurity/rules | Detection rules for Falco. |
| CloudTrail Sigma Rules | https://github.com/SigmaHQ/sigma/tree/master/rules/cloud/aws | Sigma rules for AWS logs. |
| Azure Sigma Rules | https://github.com/SigmaHQ/sigma/tree/master/rules/cloud/azure | Sigma rules for Azure logs. |

---

## 🔎 Threat Hunting Queries, Datasets & Detection Engineering

| Resource | Link | Fungsi |
|---|---|---|
| Azure Sentinel Hunting Queries | https://github.com/Azure/Azure-Sentinel | Microsoft Sentinel hunting queries, parsers, workbooks, and playbooks. |
| Elastic Detection Rules | https://github.com/elastic/detection-rules | Detection rules for Elastic Security. |
| Chronicle Detection Rules | https://github.com/chronicle/detection-rules | YARA-L rules for Google Chronicle/SecOps. |
| ThreatHunter-Playbook | https://github.com/OTRF/ThreatHunter-Playbook | Threat hunting playbooks and notebooks. |
| Mordor Dataset | https://github.com/OTRF/mordor | Pre-recorded security datasets mapped to ATT&CK. |
| Security Datasets | https://github.com/OTRF/Security-Datasets | Datasets for detection engineering and hunting. |
| OSSEM | https://github.com/OTRF/OSSEM | Open Source Security Events Metadata model. |
| EVTX-ATTACK-SAMPLES | https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES | Windows EVTX attack samples for detection testing. |
| Detection Rules by Roberto Rodriguez | https://github.com/Cyb3rWard0g/ThreatHunter-Playbook | Threat hunting and detection engineering references. |

---

## 📧 Email Security, Phishing Analysis & Document Triage

| Resource | Link | Fungsi |
|---|---|---|
| PhishTool | https://github.com/PhishTool/PhishTool | Phishing email analysis and case management platform. |
| mail-parser | https://github.com/SpamScope/mail-parser | Python email parser for forensic analysis. |
| emlAnalyzer | https://github.com/wahlflo/eml_analyzer | Analyze suspicious EML files. |
| oletools | https://github.com/decalage2/oletools | Analyze malicious Microsoft Office documents. |
| oledump.py | https://github.com/DidierStevens/DidierStevensSuite | Analyze OLE files and macros. |
| ViperMonkey | https://github.com/decalage2/ViperMonkey | VBA macro emulation for malware analysis. |
| checkdmarc | https://github.com/domainaware/checkdmarc | SPF/DKIM/DMARC/BIMI/MTA-STS/TLS-RPT checking. |
| MXToolbox | https://mxtoolbox.com/ | DNS, MX, blacklist, SMTP, SPF, DKIM, DMARC lookup. |

---

## 🧪 Blue Team Labs, SOC Practice & Training

| Resource | Link | Fungsi |
|---|---|---|
| DetectionLab | https://github.com/clong/DetectionLab | Windows/AD/security monitoring lab. |
| DetectionLabELK | https://github.com/cyberdefenders/DetectionLabELK | Detection lab with ELK stack. |
| Splunk Attack Range | https://github.com/splunk/attack_range | Detection engineering lab by Splunk. |
| Blue Team Labs Online | https://blueteamlabs.online/ | Blue team practice platform. |
| CyberDefenders | https://cyberdefenders.org/ | Blue team and DFIR CTF platform. |
| LetsDefend | https://letsdefend.io/ | SOC analyst training platform. |
| TryHackMe SOC Level 1 | https://tryhackme.com/path/outline/soclevel1 | SOC analyst learning path. |
| Security Blue Team | https://securityblue.team/ | Blue team training and certification provider. |
| Malware Traffic Analysis | https://www.malware-traffic-analysis.net/ | PCAP and malware traffic analysis exercises. |
| Boss of the SOC | https://github.com/splunk/botsv3 | Splunk Boss of the SOC dataset. |
| Atomic Red Team | https://github.com/redcanaryco/atomic-red-team | Detection validation tests mapped to ATT&CK. |
| CALDERA | https://github.com/mitre/caldera | Adversary emulation platform for lab validation. |

---

## 📝 Reporting, Evidence, Timeline & Case Documentation

| Resource | Link | Fungsi |
|---|---|---|
| Dradis CE | https://github.com/dradis/dradis-ce | Collaboration and reporting framework. |
| Obsidian | https://obsidian.md/ | Markdown knowledge base and note-taking. |
| CherryTree | https://github.com/giuspen/cherrytree | Hierarchical note-taking app. |
| draw.io | https://www.drawio.com/ | Incident flow diagrams and network diagrams. |
| Flameshot | https://github.com/flameshot-org/flameshot | Screenshot tool for evidence capture. |
| asciinema | https://github.com/asciinema/asciinema | Terminal session recorder. |

---

## 🤖 AI-Assisted Blue Team, Detection & SOC Automation

| Resource | Link | Fungsi |
|---|---|---|
| Decepticon | https://github.com/PurpleAILAB/Decepticon | AI/security research project for deception/detection research legal. |
| hexis-mcp-guard | https://github.com/Noumenon-ai/hexis-mcp-guard | MCP/security guard for AI agent workflows. |
| AgentSeal | https://github.com/getagentseal/agentseal | Security tooling for agent/AI workflow governance. |
| deepteam | https://github.com/confident-ai/deepteam | AI red-team/evaluation framework for LLM apps. |
| Trail of Bits Skills | https://github.com/trailofbits/skills | Security automation skills/plugins. |
| secskills | https://github.com/trilwu/secskills | Security skills/workflows for AI-assisted security work. |
| Guardian CLI | https://github.com/zakirkun/guardian-cli | AI-powered pentest/security automation CLI. |
| CAI | https://github.com/aliasrobotics/cai | Cybersecurity AI framework for agent security testing. |
| RAI | https://github.com/RevoltSecurities/RAI | CLI framework for LLM agent/team workflow. |
| AIRecon | https://github.com/pikpikcu/airecon | Autonomous security agent for recon/lab workflows; manual validation needed. |

---

## 🚫 Restricted / Research Only

> Resource di bagian ini high-risk atau rawan disalahgunakan. Gunakan hanya untuk lab terisolasi, defensive research, malware analysis legal, detection validation, atau purple team berizin.

| Resource | Link | Catatan |
|---|---|---|
| Malware samples | https://github.com/topics/malware-samples | Handle only in isolated lab and with legal/defensive purpose. |
| Credential dumping tools | https://github.com/topics/credential-dumping | High-risk; use only for controlled detection validation lab. |
| Phishing kits | https://github.com/topics/phishing | Awareness/training only; do not use for credential theft. |
| Ransomware simulators | https://github.com/topics/ransomware | Use only in isolated lab for detection validation. |
| C2 frameworks | https://github.com/topics/c2-framework | High-risk; defensive lab and authorized purple team only. |
| Remote administration tools | https://github.com/topics/rat | High-risk; awareness/research only. |
| DroneSploit | https://github.com/dronesploit/dronesploit | Drone/UAV offensive framework; not blue team core, keep restricted/research only. |
| CHAOS | https://github.com/tiagorlampert/CHAOS | Remote administration/security research project; restricted awareness only. |

---

## ✅ Blue Team / SOC Checklist

### Log Source & Visibility

```text
[ ] Windows Security logs
[ ] Sysmon logs
[ ] PowerShell logs
[ ] Linux auth/syslog/audit logs
[ ] DNS logs
[ ] Proxy logs
[ ] Firewall logs
[ ] VPN logs
[ ] EDR telemetry
[ ] Cloud audit logs
[ ] Email security logs
[ ] IDS/IPS alerts
```

### SOC Triage

```text
[ ] Identify alert source
[ ] Validate affected host/user
[ ] Check process tree
[ ] Check parent/child process
[ ] Check command line
[ ] Check network connections
[ ] Check file hash reputation
[ ] Check login history
[ ] Check related alerts
[ ] Determine false positive / true positive
[ ] Assign severity and priority
```

### Detection Engineering

```text
[ ] Map detection to MITRE ATT&CK
[ ] Define log source requirement
[ ] Define rule logic
[ ] Define false positive condition
[ ] Define severity
[ ] Define response playbook
[ ] Test against dataset/lab
[ ] Tune noisy rules
[ ] Document detection coverage
```

### Threat Hunting

```text
[ ] Hunt suspicious PowerShell
[ ] Hunt encoded commands
[ ] Hunt LOLBins abuse
[ ] Hunt credential dumping behavior
[ ] Hunt lateral movement
[ ] Hunt abnormal DNS traffic
[ ] Hunt beaconing patterns
[ ] Hunt persistence mechanisms
[ ] Hunt rare parent-child process chains
[ ] Hunt cloud identity anomalies
```

### DFIR

```text
[ ] Preserve evidence
[ ] Collect volatile data if needed
[ ] Collect event logs
[ ] Collect memory image if needed
[ ] Collect disk artifacts
[ ] Parse registry artifacts
[ ] Parse prefetch/amcache/shimcache
[ ] Build timeline
[ ] Extract IOCs
[ ] Document root cause and impact
```

### Incident Response

```text
[ ] Confirm incident
[ ] Scope affected assets
[ ] Contain affected host/account
[ ] Disable compromised credentials
[ ] Block malicious IOCs
[ ] Remove persistence
[ ] Patch exploited vulnerability
[ ] Recover service
[ ] Monitor for re-compromise
[ ] Write lessons learned
```

### Reporting

```text
[ ] Executive summary
[ ] Timeline
[ ] Affected assets
[ ] Affected users
[ ] Initial access vector
[ ] TTP mapping
[ ] IOCs
[ ] Evidence
[ ] Impact
[ ] Containment actions
[ ] Remediation
[ ] Detection improvements
```

---

## ⚖️ Disclaimer

Gunakan tools ini untuk defensive security, SOC operations, incident response, malware analysis legal, threat hunting, DFIR, detection engineering, blue team lab, dan security research yang etis.

Jangan menggunakan resource high-risk untuk akses ilegal, credential theft, phishing, malware deployment, persistence, data exfiltration, atau aktivitas yang merugikan pihak lain.

Malware samples, phishing kits, C2 frameworks, credential dumping tools, dan RAT hanya boleh dianalisis di lab terisolasi untuk tujuan defensive, edukasi, atau assessment yang berizin.
