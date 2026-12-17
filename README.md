# Enterprise SOC Lab

**Design, deployment and validation of an integrated Security Operations Center**

<p>
  <img src="https://img.shields.io/badge/pfSense-212121?style=for-the-badge&logo=pfsense&logoColor=white" alt="pfSense" />
  <img src="https://img.shields.io/badge/Suricata-EC5E2B?style=for-the-badge&logo=suricata&logoColor=white" alt="Suricata" />
  <img src="https://img.shields.io/badge/Wazuh-005571?style=for-the-badge&logo=wazuh&logoColor=white" alt="Wazuh" />
  <img src="https://img.shields.io/badge/Windows_Server-0078D4?style=for-the-badge&logo=windows&logoColor=white" alt="Windows Server 2022" />
  <img src="https://img.shields.io/badge/MISP-000000?style=for-the-badge&logo=shield&logoColor=white" alt="MISP" />
  <img src="https://img.shields.io/badge/TheHive-F5A623?style=for-the-badge&logo=thehive&logoColor=white" alt="TheHive" />
  <img src="https://img.shields.io/badge/Cortex-4A90E2?style=for-the-badge&logo=elastic&logoColor=white" alt="Cortex" />
  <img src="https://img.shields.io/badge/Velociraptor-1F2937?style=for-the-badge&logo=linux&logoColor=white" alt="Velociraptor" />
  <img src="https://img.shields.io/badge/Shuffle_SOAR-FF6B00?style=for-the-badge&logo=n8n&logoColor=white" alt="Shuffle SOAR" />
</p>

| Internship information | Details |
|---|---|
| Author | YASSINE ELHALI |
| Host organization | Renault Tanger Méditerranée (RTE) 
| Academic institution | EMSI Tanger —
| Period | July 8 – August 10, 2026 (one month) 
| Status | End-to-end lab scenario validated 

> This repository documents an internship laboratory inspired by enterprise network segmentation. All addresses and attack activity shown here refer to the simulated environment, not a live Renault production network.

## 1. Executive summary

During my internship at Renault Tanger Méditerranée, I designed and implemented a modular SOC laboratory capable of converting suspicious network activity into actionable security incidents. The project combines network segmentation, intrusion detection, centralized security monitoring, threat intelligence, incident management, remote forensic collection and automated notifications.

The central objective was not simply to install security tools, but to integrate them into a functioning detection-to-response pipeline. A controlled reconnaissance scenario from Kali Linux against a DMZ web server was used to validate the workflow.

![Functional SOC architecture](assets/architecture/functional-architecture.webp)

*Figure 1 — Functional architecture showing the roles of detection, intelligence, incident management and orchestration. Containment actions shown in this conceptual diagram are future capabilities, not demonstrated automatic containment.*

## 2. Problem statement and objectives

A segmented network with static firewall rules can restrict connections, but does not by itself provide centralized threat visibility, incident context or an automated investigation workflow. The project addressed this gap through defense in depth.

- Separate external, exposed and internal systems through WAN, DMZ and LAN zones.
- Inspect network traffic and correlate security events from multiple sources.
- Match suspicious observables against known indicators of compromise (IOCs).
- Create traceable incident records and enrich them with investigation evidence.
- Automate initial triage and notify the security team.
- Validate the integration in a controlled environment with limited hardware resources.

## 3. Technology stack

| Layer | Technology | Responsibility |
|---|---|---|
| Virtualization | VMware Workstation | Isolated virtual machines and networks |
| Network security | pfSense | Routing, filtering and NAT |
| Network detection | Suricata | IDS/IPS and signature-based inspection |
| SIEM / XDR | Wazuh | Event collection, custom rules and correlation |
| Threat intelligence | MISP | IOC management and matching |
| Incident management | TheHive | Alerts, cases, observables and tasks |
| Observable analysis | Cortex | Enrichment and analysis |
| Digital forensics | Velociraptor | Remote artifact collection and VQL queries |
| SOAR | Shuffle | API-driven incident response workflows |
| Notifications | Discord | Initial and completion notifications |
| Container management | Docker / Portainer | Hosting and administration of SOC services |
| Test systems | Kali Linux, Ubuntu, Windows Server, Windows 10 | Controlled attacker, server and endpoint workloads |

The report compared alternatives including Snort, ELK, Splunk, OpenCTI, GRR and generic ticketing systems. The selected stack prioritized integration, modularity and deployment within the available time and hardware budget.

## 4. Network architecture and infrastructure

![Detailed network architecture](assets/architecture/network-topology.webp)

*Figure 2 — Original lab topology, including the three network zones, firewall and SOC services. The illustrated compromise path is conceptual; the demonstrated reconnaissance does not establish successful compromise.*

### 4.1 Virtualization environment

The internship environment used a single VMware Workstation host with an Intel Core i7-8850H (6 cores), 32 GB RAM and 400 GB dedicated storage. Separate virtual networks connected each pfSense interface to its corresponding zone.

| Zone | VMware network | Subnet | Firewall interface |
|---|---|---|---|
| WAN | VMnet8 (NAT) | 192.168.124.0/24 | 192.168.124.50 |
| LAN | VMnet1 (host-only) | 192.168.10.0/24 | 192.168.10.1 |
| DMZ | VMnet2 (host-only) | 192.168.20.0/24 | 192.168.20.1 |

![VMware virtual networks](assets/screenshots/01-vmware-networks.webp)

*Figure 3 — VMware Virtual Network Editor showing the three lab networks.*

### 4.2 Machine inventory

| Host | Zone | IP address | Purpose |
|---|---|---|---|
| pfSense | All | Three interfaces above | Firewall and Suricata sensor |
| Kali Linux | WAN | 192.168.124.100 | Controlled external test source |
| Ubuntu web server | DMZ | 192.168.20.10 | Exposed web and SSH services |
| Windows Server | LAN | 192.168.10.10 | Internal server |
| Windows 10 | LAN | 192.168.10.20 | User endpoint |
| Wazuh server | LAN | 192.168.10.30 | Dedicated SIEM |
| SOC container host | LAN | 192.168.10.50 | TheHive, Cortex, MISP, Velociraptor, Shuffle |

## 5. Implementation

### 5.1 pfSense — segmentation and traffic control

pfSense provides the routing and filtering boundary between the three zones. The DMZ hosts the exposed server, while security management services reside in the LAN.

![pfSense interfaces](assets/screenshots/02-pfsense-interfaces.webp)

*Figure 4 — Operational WAN, LAN and DMZ interfaces.*

The NAT configuration forwards TCP ports 80, 443 and 22 to the DMZ web server for controlled testing. The WAN screenshot shows an explicit SSH rule; the separate NAT screenshot records all three configured forwards.

![WAN firewall rules](assets/screenshots/03-wan-rules.webp)

*Figure 5 — WAN filtering rule.*

![NAT rules](assets/screenshots/06-nat-rules.webp)

*Figure 6 — Port-forwarding configuration for the lab server.*

The DMZ rules allow telemetry to Wazuh on TCP 1514–1515 and Velociraptor client communication on TCP 8800 before blocking other DMZ-to-LAN traffic. Outbound access is permitted by a later rule.

![DMZ firewall rules](assets/screenshots/05-dmz-rules.webp)

*Figure 7 — Ordered DMZ rules and exceptions for security monitoring.*

![LAN firewall rules](assets/screenshots/04-lan-rules.webp)

*Figure 8 — LAN administration and outbound rules. The default LAN allow rules remain broad; tighter least-privilege egress is an improvement opportunity.*

### 5.2 Suricata — network intrusion detection

Suricata was installed as a pfSense package and configured in inline IPS mode on the WAN interface, according to the internship report. Emerging Threats Open signatures were enabled and tuned to detect suspicious network activity, including reconnaissance targeting exposed services.

![Suricata rule sets](assets/screenshots/07-suricata-rules.webp)

*Figure 9 — Emerging Threats Open rule-set configuration.*

![Suricata alerts](assets/screenshots/08-suricata-alerts.webp)

*Figure 10 — Priority-one Nmap Scripting Engine alerts originating from the controlled Kali host. The screenshot shows detection; blocking results are separately documented in the report.*

### 5.3 Wazuh — centralized monitoring and correlation

A dedicated Ubuntu Wazuh server centralizes network alerts and monitored host logs. Custom detection rules distinguish reconnaissance events from threat-intelligence matches and assign higher severity to known indicators.

| Rule ID | Level | Observed description |
|---|---:|---|
| 100201 | 10 | Suricata: Possible scanning/recon activity detected |
| 100210 | 12 | MISP: IOC match found |
| 31101 | 5 | Web server 400 error code |

![Wazuh threat hunting](assets/screenshots/09-wazuh-alerts.webp)

*Figure 11 — Wazuh Threat Hunting view showing 127 hits in the selected dashboard window, including Suricata events, web errors and MISP matches. This dashboard count is not the 61-alert benchmark below.*

### 5.4 MISP — threat intelligence

The test source IP, `192.168.124.100`, was registered in MISP as an `ip-src` observable. Matching this known laboratory IOC against security events demonstrated how threat intelligence can add context and elevate alert severity.

![MISP attribute](assets/screenshots/10-misp-ioc.webp)

*Figure 12 — Locally seeded IOC used for controlled validation; not a public malicious-IP attribution.*

### 5.5 TheHive and Cortex — incident management

TheHive receives Wazuh-generated alerts and provides an environment for organizing observables, cases, tasks and investigation notes. Cortex was integrated for observable enrichment, as described in the internship report.

![TheHive alerts](assets/screenshots/11-thehive-alerts.webp)

*Figure 13 — High-severity Wazuh/MISP alerts in TheHive. The screenshot shows 28 alert records, not 28 confirmed incidents or Cortex analyzer outputs.*

### 5.6 Velociraptor — digital forensics and incident response

Velociraptor provides remote visibility into monitored hosts. The investigation examined network connection information and the automated workflow collected relevant Nginx access and SSH authentication logs from the DMZ web server.

![Velociraptor investigation](assets/screenshots/12-velociraptor-results.webp)

*Figure 14 — VQL network connection results, including TIME_WAIT entries between the web server and the test source. These entries show recent connections, not proof of compromise.*

### 5.7 Shuffle — security orchestration and automation

The SOAR workflow connects TheHive, Velociraptor and Discord through API calls and webhooks. Its purpose is to automate repetitive triage tasks while retaining evidence in the incident record.

![Shuffle workflow](assets/screenshots/13-shuffle-workflow.webp)

*Figure 15 — Implemented Shuffle workflow from case webhook to final notification.*

| Stage | Action | Output |
|---|---|---|
| Trigger | Receive TheHive case-creation webhook | Case metadata |
| 1 | Send initial Discord alert | High-severity notification |
| 2 | Retrieve TheHive observables | Suspicious source IP |
| 3 | Schedule Velociraptor artifact collection | Remote collection flow |
| 4 | Retrieve collection results | Relevant web and authentication logs |
| 5 | Create TheHive investigation task | Host triage task |
| 6 | Update task notes | Collected evidence attached to case |
| 7 | Send final Discord alert | Triage-completion notification |

![Discord incident response notifications](assets/screenshots/14-discord-notifications.webp)

*Figure 16 — Case #9: initial high-severity alert followed by successful triage completion and reported attachment of logs to TheHive. Triage completion is not equivalent to incident eradication or closure.*

## 6. End-to-end validation

The controlled scenario used Kali Linux on the simulated WAN to generate reconnaissance traffic targeting the DMZ server. The security pipeline was replayed with variations to verify consistent detection and notification behavior.

```mermaid
sequenceDiagram
    participant K as Kali (lab)
    participant S as pfSense / Suricata
    participant W as Wazuh
    participant M as MISP
    participant T as TheHive
    participant O as Shuffle
    participant V as Velociraptor
    participant D as Discord
    K->>S: Controlled reconnaissance traffic
    S->>W: Network security alerts
    W->>M: Check source IP
    M-->>W: Known lab IOC match
    W->>T: High-severity alert / incident
    T->>O: Case creation webhook
    O->>D: Initial notification
    O->>T: Retrieve observables
    O->>V: Schedule remote collection
    V-->>O: Investigation results
    O->>T: Create task and attach evidence
    O->>D: Triage completion
```

### 6.1 Acceptance results

| Capability | Result |
|---|---|
| Network segmentation and NAT | Configured and tested |
| Suricata detection | Alerts observed; active blocking reported |
| Wazuh centralization | Network and endpoint events observed |
| MISP matching | Known test IOC identified |
| TheHive incident management | Alert records observed; automated case creation reported |
| Cortex enrichment | Integrated according to report; analyzer output not supplied |
| Velociraptor investigation | Network results and automated triage demonstrated |
| Shuffle / Discord notifications | Initial and completion messages observed |

## 7. Engineering challenges and lessons learned

- **Resource constraints:** running several VMs and containerized services on one 32 GB host required careful allocation and monitoring.
- **Detection tuning:** community signatures initially produced noise, requiring iterative rule selection and validation.
- **Integration complexity:** API authentication, IOC formats and inter-tool communication required troubleshooting and documentation.
- **Operational traceability:** connecting alerts, observables, investigation tasks and notifications made the incident workflow easier to follow.

## 8. Limitations and future improvements

This was a one-month proof of concept. Simulated traffic does not represent production industrial traffic, the single host does not establish scalability or high availability, and the limited attack scenarios do not demonstrate comprehensive MITRE ATT&CK coverage.

Proposed next steps :

- Tighten firewall rules and restrict management and outbound access.
- Add custom detection rules, deduplication and richer correlation logic.
- Replace fixed workflow waits with status polling, timeouts and error handling.
- Introduce analyst-approved containment via Shuffle and pfSense.
- Add a DMZ honeypot and broader controlled detection scenarios.
- Track MTTD, MTTR, alert volume and false-positive rates with a representative workload.
- Improve secrets management, backups and service resilience.

## 9. Repository structure

```text
SOC-Lab/
├── README.md
├── assets/
│   ├── architecture/     # Original diagrams and generated metrics illustration
│   └── screenshots/      # 14 original implementation screenshots
├── docs/
│   ├── evidence-index.md # Screenshot inventory and interpretation
│   └── publication-checklist.md
└── .gitignore
```

This repository is a documentation portfolio, not an installation package. Original VM images, configuration exports, API credentials, raw logs and executable workflows are not included.

## 10. Skills demonstrated

Network administration · Firewall policy · Virtualization · Linux and Windows administration · Docker · SIEM engineering · Detection engineering · Threat intelligence · Incident response · Digital forensics · API integration · SOAR automation · Technical documentation.

## 11. Conclusion

The project demonstrated how independent security components can be integrated into a coherent SOC workflow, transforming a suspicious network event into a contextualized incident with remotely collected evidence and automated analyst notifications. It provided practical experience across network security, security monitoring and incident response engineering, while establishing a foundation for further work on detection quality, containment and operational resilience.

## 12. References and acknowledgments

Primary source: *Conception et déploiement d’un Security Operations Center (SOC) d’entreprise*, internship report, YASSINE ELHALI, EMSI Tanger, academic year 2025–2026. Sections 4.3–4.4 and 5.1–5.11, especially Tables 5.1 and 5.2. The original report is intentionally not bundled for public distribution.

Thanks to the internship and academic supervisors and the Renault Tanger Méditerranée and EMSI teams for their support throughout the project.

Official project resources: [pfSense](https://www.pfsense.org/) · [Suricata](https://suricata.io/) · [Wazuh](https://wazuh.com/) · [MISP](https://www.misp-project.org/) · [TheHive](https://thehive-project.org/) · [Velociraptor](https://docs.velociraptor.app/) · [Shuffle](https://shuffler.io/).
