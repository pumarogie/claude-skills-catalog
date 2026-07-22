# All Claude Skills (1212)

Generated 2026-07-22. Grouped by source. See `by-source/` for per-source files, `skills.tsv` for raw data.

## anthropic-cybersecurity-skills (817)

| name | description |
|---|---|
| `abusing-dpapi-for-credential-access` | Extract DPAPI-protected secrets such as credentials and browser data offline and online.  |
| `abusing-shadow-credentials-for-privesc` | Take over Active Directory user and computer accounts by writing alternate certificate keys to msDS-KeyCredentialLink (S |
| `achieving-cmmc-level-2-compliance` | >-  |
| `acquiring-disk-image-with-dd-and-dcfldd` | Create forensically sound bit-for-bit disk images using dd and dcfldd  |
| `analyzing-active-directory-acl-abuse` | Detect dangerous ACL misconfigurations in Active Directory using ldap3  |
| `analyzing-android-malware-with-apktool` | Perform static analysis of Android APK malware samples using apktool  |
| `analyzing-api-gateway-access-logs` | 'Parses API Gateway access logs (AWS API Gateway, Kong, Nginx) to detect  |
| `analyzing-apt-group-with-mitre-navigator` | Analyze advanced persistent threat (APT) group techniques using MITRE  |
| `analyzing-azure-activity-logs-for-threats` | 'Queries Azure Monitor activity logs and sign-in logs via azure-monitor-query  |
| `analyzing-bootkit-and-rootkit-samples` | 'Analyzes bootkit and advanced rootkit malware that infects the Master  |
| `analyzing-browser-forensics-with-hindsight` | Analyze Chromium-based browser artifacts using Hindsight to extract browsing  |
| `analyzing-campaign-attribution-evidence` | Campaign attribution analysis involves systematically evaluating evidence  |
| `analyzing-certificate-transparency-for-phishing` | Monitor Certificate Transparency logs using crt.sh and Certstream to  |
| `analyzing-cloud-storage-access-patterns` | Detect abnormal access patterns in AWS S3, GCS, and Azure Blob Storage  |
| `analyzing-cobalt-strike-beacon-configuration` | Extract and analyze Cobalt Strike beacon configuration from PE files  |
| `analyzing-cobaltstrike-malleable-c2-profiles` | Parse and analyze Cobalt Strike Malleable C2 profiles using dissect.cobaltstrike  |
| `analyzing-command-and-control-communication` | 'Analyzes malware command-and-control (C2) communication protocols to  |
| `analyzing-cyber-kill-chain` | 'Analyzes intrusion activity against the Lockheed Martin Cyber Kill Chain  |
| `analyzing-disk-image-with-autopsy` | Perform comprehensive forensic analysis of disk images using Autopsy  |
| `analyzing-dns-logs-for-exfiltration` | 'Analyzes DNS query logs to detect data exfiltration via DNS tunneling,  |
| `analyzing-docker-container-forensics` | Investigate compromised Docker containers by analyzing images, layers,  |
| `analyzing-email-headers-for-phishing-investigation` | Parse and analyze email headers to trace the origin of phishing emails,  |
| `analyzing-ethereum-smart-contract-vulnerabilities` | Perform static and symbolic analysis of Solidity smart contracts using  |
| `analyzing-golang-malware-with-ghidra` | Reverse engineer Go-compiled malware using Ghidra with specialized scripts  |
| `analyzing-heap-spray-exploitation` | Detect and analyze heap spray attacks in memory dumps using Volatility3  |
| `analyzing-indicators-of-compromise` | 'Analyzes indicators of compromise (IOCs) including IP addresses, domains,  |
| `analyzing-ios-app-security-with-objection` | >-  |
| `analyzing-kubernetes-audit-logs` | 'Parses Kubernetes API server audit logs (JSON lines) to detect exec-into-pod,  |
| `analyzing-linux-audit-logs-for-intrusion` | 'Uses the Linux Audit framework (auditd) with ausearch and aureport utilities  |
| `analyzing-linux-elf-malware` | 'Analyzes malicious Linux ELF (Executable and Linkable Format) binaries  |
| `analyzing-linux-kernel-rootkits` | Detect kernel-level rootkits in Linux memory dumps using Volatility3  |
| `analyzing-linux-system-artifacts` | Examine Linux system artifacts including auth logs, cron jobs, shell  |
| `analyzing-lnk-file-and-jump-list-artifacts` | Analyze Windows LNK shortcut files and Jump List artifacts to establish  |
| `analyzing-macro-malware-in-office-documents` | 'Analyzes malicious VBA macros embedded in Microsoft Office documents  |
| `analyzing-malicious-pdf-with-peepdf` | Perform static analysis of malicious PDF documents using peepdf, pdfid,  |
| `analyzing-malicious-url-with-urlscan` | URLScan.io is a free service for scanning and analyzing suspicious URLs.  |
| `analyzing-malware-behavior-with-cuckoo-sandbox` | 'Executes malware samples in Cuckoo Sandbox to observe runtime behavior  |
| `analyzing-malware-family-relationships-with-malpedia` | Use the Malpedia platform and API to research malware family relationships,  |
| `analyzing-malware-persistence-with-autoruns` | Use Sysinternals Autoruns to systematically identify and analyze malware  |
| `analyzing-malware-sandbox-evasion-techniques` | Detect sandbox evasion techniques in malware samples by analyzing timing  |
| `analyzing-memory-dumps-with-volatility` | 'Analyzes RAM memory dumps from compromised systems using the Volatility framework to identify malicious processes,  |
| `analyzing-memory-forensics-with-lime-and-volatility` | 'Performs Linux memory acquisition using LiME (Linux Memory Extractor)  |
| `analyzing-mft-for-deleted-file-recovery` | Analyze the NTFS Master File Table ($MFT) to recover metadata and content  |
| `analyzing-network-covert-channels-in-malware` | Detect and analyze covert communication channels used by malware including  |
| `analyzing-network-flow-data-with-netflow` | Parse NetFlow v9 and IPFIX records to detect volumetric anomalies, port  |
| `analyzing-network-packets-with-scapy` | Craft, send, sniff, and dissect network packets using Scapy for protocol  |
| `analyzing-network-traffic-for-incidents` | 'Analyzes network traffic captures and flow data to identify adversary activity during security incidents, including  |
| `analyzing-network-traffic-of-malware` | 'Analyzes network traffic generated by malware during sandbox execution  |
| `analyzing-network-traffic-with-wireshark` | 'Captures and analyzes network packet data using Wireshark and tshark  |
| `analyzing-office365-audit-logs-for-compromise` | Parse Office 365 Unified Audit Logs via Microsoft Graph API to detect  |
| `analyzing-outlook-pst-for-email-forensics` | Analyze Microsoft Outlook PST and OST files for email forensic evidence  |
| `analyzing-packed-malware-with-upx-unpacker` | 'Identifies and unpacks UPX-packed and other packed malware samples to  |
| `analyzing-pdf-malware-with-pdfid` | 'Analyzes malicious PDF files using PDFiD, pdf-parser, and peepdf to  |
| `analyzing-persistence-mechanisms-in-linux` | Detect and analyze Linux persistence mechanisms including crontab entries,  |
| `analyzing-powershell-empire-artifacts` | Detect PowerShell Empire framework artifacts in Windows event logs by  |
| `analyzing-powershell-script-block-logging` | Parse Windows PowerShell Script Block Logs (Event ID 4104) from EVTX  |
| `analyzing-prefetch-files-for-execution-history` | Parse Windows Prefetch files to determine program execution history including  |
| `analyzing-ransomware-encryption-mechanisms` | 'Analyzes encryption algorithms, key management, and file encryption  |
| `analyzing-ransomware-leak-site-intelligence` | Monitor and analyze ransomware group data leak sites (DLS) to track victim  |
| `analyzing-ransomware-network-indicators` | Identify ransomware network indicators including C2 beaconing patterns,  |
| `analyzing-ransomware-payment-wallets` | 'Traces ransomware cryptocurrency payment flows using blockchain analysis  |
| `analyzing-sbom-for-supply-chain-vulnerabilities` | 'Parses Software Bill of Materials (SBOM) in CycloneDX and SPDX JSON  |
| `analyzing-security-logs-with-splunk` | 'Leverages Splunk Enterprise Security and SPL (Search Processing Language)  |
| `analyzing-slack-space-and-file-system-artifacts` | Examine file system slack space, MFT entries, USN journal, and alternate  |
| `analyzing-supply-chain-malware-artifacts` | Investigate supply chain attack artifacts including trojanized software  |
| `analyzing-threat-actor-ttps-with-mitre-attack` | MITRE ATT&CK is a globally-accessible knowledge base of adversary tactics,  |
| `analyzing-threat-actor-ttps-with-mitre-navigator` | 'Map advanced persistent threat (APT) group tactics, techniques, and  |
| `analyzing-threat-intelligence-feeds` | 'Analyzes structured and unstructured threat intelligence feeds to extract  |
| `analyzing-threat-landscape-with-misp` | Analyze the threat landscape using MISP (Malware Information Sharing  |
| `analyzing-tls-certificate-transparency-logs` | 'Queries Certificate Transparency logs via crt.sh and pycrtsh to detect  |
| `analyzing-typosquatting-domains-with-dnstwist` | Detect typosquatting, homograph phishing, and brand impersonation domains  |
| `analyzing-uefi-bootkit-persistence` | 'Analyzes UEFI bootkit persistence mechanisms including firmware implants  |
| `analyzing-usb-device-connection-history` | Investigate USB device connection history from Windows registry, event  |
| `analyzing-web-server-logs-for-intrusion` | Parse Apache and Nginx access logs to detect SQL injection attempts,  |
| `analyzing-windows-amcache-artifacts` | 'Parses and analyzes the Windows Amcache.hve registry hive to extract  |
| `analyzing-windows-event-logs-in-splunk` | 'Analyzes Windows Security, System, and Sysmon event logs in Splunk to  |
| `analyzing-windows-lnk-files-for-artifacts` | Parse Windows LNK shortcut files to extract target paths, timestamps,  |
| `analyzing-windows-prefetch-with-python` | Parse Windows Prefetch files using the windowsprefetch Python library  |
| `analyzing-windows-registry-for-artifacts` | Extract and analyze Windows Registry hives to uncover user activity,  |
| `analyzing-windows-shellbag-artifacts` | Analyze Windows Shellbag registry artifacts to reconstruct folder browsing  |
| `assessing-vector-and-embedding-weaknesses` | Test vector stores for embedding inversion, cross-tenant leakage, and poisoning.  |
| `attacking-entra-id-with-roadtools` | Enumerate Entra ID with ROADrecon and acquire and exchange tokens with roadtx.  |
| `attacking-oauth-with-device-code-phishing` | Run OAuth 2.0 device-code and illicit-consent phishing against Microsoft Entra ID to steal access and refresh tokens, by |
| `auditing-aws-s3-bucket-permissions` | 'Systematically audit AWS S3 bucket permissions to identify publicly  |
| `auditing-azure-active-directory-configuration` | 'Auditing Microsoft Entra ID (Azure Active Directory) configuration to  |
| `auditing-cloud-with-cis-benchmarks` | 'This skill details how to conduct cloud security audits using Center  |
| `auditing-entra-id-with-aadinternals` | Run Microsoft Entra ID tenant reconnaissance, token acquisition and manipulation, and federation backdoor testing with t |
| `auditing-foundry-smart-contract-security` | >-  |
| `auditing-gcp-iam-permissions` | 'Auditing Google Cloud Platform IAM permissions to identify overly permissive  |
| `auditing-kubernetes-cluster-rbac` | 'Auditing Kubernetes cluster RBAC configurations to identify overly permissive  |
| `auditing-kubernetes-rbac-privilege-escalation` | Find over-permissive RBAC roles and service-account token abuse paths in Kubernetes using kubectl auth can-i, rbac-polic |
| `auditing-mcp-servers-for-tool-poisoning` | Scan Model Context Protocol servers and tool metadata for poisoning, SSRF, and unauthenticated exposure.  |
| `auditing-terraform-infrastructure-for-security` | 'Auditing Terraform infrastructure-as-code for security misconfigurations  |
| `auditing-tls-certificate-transparency-logs` | 'Monitors Certificate Transparency (CT) logs to detect unauthorized certificate  |
| `auditing-uefi-firmware-with-chipsec` | Use Intel CHIPSEC to assess platform firmware configuration, SPI flash write protection, BIOS lock, SMM/SMRR, and Secure |
| `automating-ioc-enrichment` | 'Automates the enrichment of raw indicators of compromise with multi-source  |
| `benchmarking-kubernetes-with-kube-bench` | Run CIS Kubernetes Benchmark checks and remediate findings with kube-bench.  |
| `building-adversary-infrastructure-tracking-system` | Build an automated system to track adversary infrastructure using passive  |
| `building-attack-pattern-library-from-cti-reports` | Extract and catalog attack patterns from cyber threat intelligence reports  |
| `building-automated-malware-submission-pipeline` | 'Builds an automated malware submission and analysis pipeline that collects  |
| `building-c2-infrastructure-with-sliver-framework` | Build and configure a resilient command-and-control infrastructure using  |
| `building-c2-redirector-infrastructure` | Architect redirectors with nginx and Apache, malleable profiles, and OPSEC  |
| `building-cloud-siem-with-sentinel` | 'This skill covers deploying Microsoft Sentinel as a cloud-native SIEM  |
| `building-detection-rule-with-splunk-spl` | Build effective detection rules using Splunk Search Processing Language  |
| `building-detection-rules-with-sigma` | 'Builds vendor-agnostic detection rules using the Sigma rule format for  |
| `building-devsecops-pipeline-with-gitlab-ci` | Design and implement a comprehensive DevSecOps pipeline in GitLab CI/CD  |
| `building-identity-federation-with-saml-azure-ad` | Establish SAML 2.0 identity federation between on-premises Active Directory  |
| `building-identity-governance-lifecycle-process` | 'Builds comprehensive identity governance and lifecycle management processes  |
| `building-incident-response-dashboard` | 'Builds real-time incident response dashboards in Splunk, Elastic, or  |
| `building-incident-response-playbook` | 'Designs and documents structured incident response playbooks that define  |
| `building-incident-timeline-with-timesketch` | Build collaborative forensic incident timelines using Timesketch to ingest,  |
| `building-ioc-defanging-and-sharing-pipeline` | Build an automated pipeline to defang indicators of compromise (URLs,  |
| `building-ioc-enrichment-pipeline-with-opencti` | OpenCTI is an open-source platform for managing cyber threat intelligence  |
| `building-malware-incident-communication-template` | Build structured communication templates for malware incidents including  |
| `building-patch-tuesday-response-process` | Establish a structured operational process to triage, test, and deploy  |
| `building-phishing-reporting-button-workflow` | Implement a phishing report button in email clients with automated triage  |
| `building-ransomware-playbook-with-cisa-framework` | 'Builds a structured ransomware incident response playbook aligned with  |
| `building-red-team-c2-infrastructure-with-havoc` | Deploy and configure the Havoc C2 framework with teamserver, HTTPS listeners,  |
| `building-role-mining-for-rbac-optimization` | Apply bottom-up and top-down role mining techniques to discover optimal  |
| `building-soc-escalation-matrix` | Build a structured SOC escalation matrix defining severity tiers, response  |
| `building-soc-metrics-and-kpi-tracking` | 'Builds SOC performance metrics and KPI tracking dashboards measuring  |
| `building-soc-playbook-for-ransomware` | 'Builds a structured SOC incident response playbook for ransomware attacks  |
| `building-super-timelines-with-plaso` | Generate log2timeline and Plaso super-timelines and triage them in Timesketch.  |
| `building-threat-actor-profile-from-osint` | Build comprehensive threat actor profiles using open-source intelligence  |
| `building-threat-feed-aggregation-with-misp` | Deploy MISP (Malware Information Sharing Platform) to aggregate, correlate,  |
| `building-threat-hunt-hypothesis-framework` | Build a systematic threat hunt hypothesis framework that transforms threat  |
| `building-threat-intelligence-enrichment-in-splunk` | Build automated threat intelligence enrichment pipelines in Splunk Enterprise  |
| `building-threat-intelligence-feed-integration` | 'Builds automated threat intelligence feed integration pipelines connecting  |
| `building-threat-intelligence-platform` | Building a Threat Intelligence Platform (TIP) involves deploying and  |
| `building-vulnerability-aging-and-sla-tracking` | Implement a vulnerability aging dashboard and SLA tracking system to  |
| `building-vulnerability-dashboard-with-defectdojo` | Deploy DefectDojo as a centralized vulnerability management dashboard  |
| `building-vulnerability-exception-tracking-system` | Build a vulnerability exception and risk acceptance tracking system with  |
| `building-vulnerability-scanning-workflow` | 'Builds a structured vulnerability scanning workflow using tools like  |
| `bypassing-authentication-with-forced-browsing` | Discovering and accessing unprotected pages, APIs, and administrative  |
| `coercing-authentication-with-coercer-petitpotam` | Trigger machine account authentication with PetitPotam (MS-EFSR) and Coercer across MS-RPRN, MS-DFSNM, and MS-FSRVP to f |
| `collecting-indicators-of-compromise` | 'Systematically collects, categorizes, and distributes indicators of  |
| `collecting-open-source-intelligence` | 'Collects and synthesizes open-source intelligence (OSINT) about threat  |
| `collecting-threat-intelligence-with-misp` | MISP (Malware Information Sharing Platform) is an open-source threat  |
| `collecting-volatile-evidence-from-compromised-host` | Collect volatile forensic evidence from a compromised system following  |
| `conducting-api-security-testing` | 'Conducts security testing of REST, GraphQL, and gRPC APIs to identify  |
| `conducting-cloud-incident-response` | 'Responds to security incidents in cloud environments (AWS, Azure, GCP) by performing identity-based containment,  |
| `conducting-cloud-penetration-testing` | 'This skill outlines methodologies for performing authorized penetration  |
| `conducting-cyber-risk-assessment-with-nist-800-30` | >-  |
| `conducting-domain-persistence-with-dcsync` | Perform DCSync attacks to replicate Active Directory credentials and  |
| `conducting-external-reconnaissance-with-osint` | 'Conducts external reconnaissance using Open Source Intelligence (OSINT)  |
| `conducting-full-scope-red-team-engagement` | Plan and execute a comprehensive red team engagement covering reconnaissance  |
| `conducting-internal-network-penetration-test` | Execute an internal network penetration test simulating an insider threat  |
| `conducting-internal-reconnaissance-with-bloodhound-ce` | Conduct internal Active Directory reconnaissance using BloodHound Community  |
| `conducting-malware-incident-response` | 'Responds to malware infections across enterprise endpoints by identifying the malware family, determining infection  |
| `conducting-man-in-the-middle-attack-simulation` | 'Simulates man-in-the-middle attacks using Ettercap, mitmproxy, and Bettercap  |
| `conducting-memory-forensics-with-volatility` | 'Performs memory forensics analysis using Volatility 3 to extract evidence  |
| `conducting-mobile-app-penetration-test` | 'Conducts penetration testing of iOS and Android mobile applications  |
| `conducting-network-penetration-test` | 'Conducts comprehensive network penetration tests against authorized  |
| `conducting-pass-the-ticket-attack` | Pass-the-Ticket (PtT) is a lateral movement technique that uses stolen  |
| `conducting-phishing-incident-response` | 'Responds to phishing incidents by analyzing reported emails, extracting  |
| `conducting-post-incident-lessons-learned` | Facilitate structured post-incident reviews to identify root causes,  |
| `conducting-social-engineering-penetration-test` | Design and execute a social engineering penetration test including phishing,  |
| `conducting-social-engineering-pretext-call` | Plan and execute authorized vishing (voice phishing) pretext calls to  |
| `conducting-spearphishing-simulation-campaign` | Spearphishing simulation is a targeted social engineering attack vector  |
| `conducting-wireless-network-penetration-test` | 'Conducts authorized wireless network penetration tests to assess the  |
| `configuring-active-directory-tiered-model` | Implement Microsoft's Enhanced Security Admin Environment (ESAE) tiered  |
| `configuring-aws-verified-access-for-ztna` | Configure AWS Verified Access to provide VPN-less zero trust network  |
| `configuring-certificate-authority-with-openssl` | A Certificate Authority (CA) is the trust anchor in a PKI hierarchy,  |
| `configuring-host-based-intrusion-detection` | 'Configures host-based intrusion detection systems (HIDS) to monitor  |
| `configuring-hsm-for-key-storage` | Hardware Security Modules (HSMs) are tamper-resistant physical devices  |
| `configuring-identity-aware-proxy-with-google-iap` | 'Configuring Google Cloud Identity-Aware Proxy (IAP) to enforce per-request  |
| `configuring-ldap-security-hardening` | Harden LDAP directory services against common attacks including credential  |
| `configuring-microsegmentation-for-zero-trust` | Configure microsegmentation policies to enforce least-privilege workload-to-workload  |
| `configuring-multi-factor-authentication-with-duo` | Deploy Cisco Duo multi-factor authentication across enterprise applications,  |
| `configuring-network-segmentation-with-vlans` | 'Designs and implements VLAN-based network segmentation on managed switches  |
| `configuring-oauth2-authorization-flow` | Configure secure OAuth 2.0 authorization flows including Authorization  |
| `configuring-pfsense-firewall-rules` | 'Configures pfSense firewall rules, NAT policies, VPN tunnels, and traffic  |
| `configuring-snort-ids-for-intrusion-detection` | 'Installs, configures, and tunes Snort 3 intrusion detection system to  |
| `configuring-suricata-for-network-monitoring` | 'Deploys and configures Suricata IDS/IPS with Emerging Threats rulesets,  |
| `configuring-tls-1-3-for-secure-communications` | TLS 1.3 (RFC 8446) is the latest version of the Transport Layer Security  |
| `configuring-windows-defender-advanced-settings` | 'Configures Microsoft Defender for Endpoint (MDE) advanced protection  |
| `configuring-windows-event-logging-for-detection` | 'Configures Windows Event Logging with advanced audit policies to generate  |
| `configuring-zscaler-private-access-for-ztna` | 'Configuring Zscaler Private Access (ZPA) to replace traditional VPN  |
| `containing-active-breach` | 'Executes containment strategies to stop active adversary operations  |
| `continuous-llm-red-teaming-with-promptfoo` | Wire Promptfoo and DeepTeam into CI/CD for automated regression red-teaming of LLM apps against OWASP LLM Top 10 and OWA |
| `correlating-security-events-in-qradar` | 'Correlates security events in IBM QRadar SIEM using AQL (Ariel Query  |
| `correlating-threat-campaigns` | 'Correlates disparate security incidents, IOCs, and adversary behaviors  |
| `defending-llms-with-guardrails` | Deploy Llama Guard, NeMo Guardrails, and LLM Guard input/output scanners as runtime defenses.  |
| `deobfuscating-javascript-malware` | 'Deobfuscates malicious JavaScript code used in web-based attacks, phishing  |
| `deobfuscating-powershell-obfuscated-malware` | Systematically deobfuscate multi-layer PowerShell malware using AST analysis,  |
| `deploying-active-directory-honeytokens` | 'Deploys deception-based honeytokens in Active Directory including fake  |
| `deploying-cloud-deception-with-decoy-resources` | >-  |
| `deploying-cloudflare-access-for-zero-trust` | 'Deploying Cloudflare Access with Cloudflare Tunnel to provide zero trust  |
| `deploying-decoy-files-for-ransomware-detection` | 'Deploys canary files (honeytokens) across file systems to detect ransomware  |
| `deploying-edr-agent-with-crowdstrike` | 'Deploys and configures CrowdStrike Falcon EDR agents across enterprise  |
| `deploying-honeytokens-and-canarytokens` | Plant canarytokens and honey credentials and alert on breach.  |
| `deploying-osquery-for-endpoint-monitoring` | 'Deploys and configures osquery for real-time endpoint monitoring using  |
| `deploying-palo-alto-prisma-access-zero-trust` | 'Deploying Palo Alto Networks Prisma Access for SASE-based zero trust  |
| `deploying-ransomware-canary-files` | 'Deploys and monitors ransomware canary files across critical directories  |
| `deploying-software-defined-perimeter` | Deploy a Software-Defined Perimeter using the CSA v2.0 specification  |
| `deploying-tailscale-for-zero-trust-vpn` | Deploy and configure Tailscale as a WireGuard-based zero trust mesh VPN  |
| `designing-adversary-engagement-with-mitre-engage` | >-  |
| `detecting-ai-model-prompt-injection-attacks` | 'Detects prompt injection attacks targeting LLM-based applications using  |
| `detecting-anomalies-in-industrial-control-systems` | 'This skill covers deploying anomaly detection systems for industrial  |
| `detecting-anomalous-authentication-patterns` | 'Detects anomalous authentication patterns using UEBA analytics, statistical  |
| `detecting-api-enumeration-attacks` | Detect and prevent API enumeration attacks including BOLA and IDOR exploitation  |
| `detecting-arp-poisoning-in-network-traffic` | Detect and prevent ARP spoofing attacks using ARPWatch, Dynamic ARP Inspection,  |
| `detecting-attacks-on-historian-servers` | 'Detect cyber attacks targeting OT historian servers (OSIsoft PI, Ignition,  |
| `detecting-attacks-on-scada-systems` | 'This skill covers detecting cyber attacks targeting Supervisory Control  |
| `detecting-aws-cloudtrail-anomalies` | Detect unusual API call patterns in AWS CloudTrail logs using boto3,  |
| `detecting-aws-credential-exposure-with-trufflehog` | 'Detecting exposed AWS credentials in source code repositories, CI/CD  |
| `detecting-aws-guardduty-findings-automation` | Automate AWS GuardDuty threat detection findings processing using EventBridge  |
| `detecting-aws-iam-privilege-escalation` | Detect AWS IAM privilege escalation paths using boto3 and Cloudsplaining  |
| `detecting-azure-lateral-movement` | Detect lateral movement in Azure AD/Entra ID environments using Microsoft  |
| `detecting-azure-service-principal-abuse` | Detect and investigate Azure service principal abuse including privilege  |
| `detecting-azure-storage-account-misconfigurations` | Audit Azure Blob and ADLS storage accounts for public access exposure,  |
| `detecting-beaconing-patterns-with-zeek` | 'Performs statistical analysis of Zeek conn.log connection intervals  |
| `detecting-bluetooth-low-energy-attacks` | 'Detects and analyzes Bluetooth Low Energy (BLE) security attacks including  |
| `detecting-broken-object-property-level-authorization` | Detect and test for OWASP API3:2023 Broken Object Property Level Authorization  |
| `detecting-business-email-compromise-with-ai` | Deploy AI and NLP-powered detection systems to identify business email  |
| `detecting-business-email-compromise` | Business Email Compromise (BEC) is a sophisticated fraud scheme where  |
| `detecting-cloud-threats-with-guardduty` | 'This skill teaches security teams how to deploy and operationalize Amazon  |
| `detecting-command-and-control-over-dns` | 'Detects command-and-control (C2) communications tunneled through DNS  |
| `detecting-compromised-cloud-credentials` | 'Detecting compromised cloud credentials across AWS, Azure, and GCP by  |
| `detecting-container-drift-at-runtime` | Detect unauthorized modifications to running containers by monitoring  |
| `detecting-container-escape-attempts` | Container escape is a critical attack technique where an adversary breaks  |
| `detecting-container-escape-with-falco-rules` | Detect container escape attempts in real-time using Falco runtime security  |
| `detecting-container-runtime-threats-with-falco` | Write and deploy Falco rules with the modern eBPF driver to detect container escape, namespace abuse, privileged mounts, |
| `detecting-credential-dumping-techniques` | Detect LSASS credential dumping, SAM database extraction, and NTDS.dit  |
| `detecting-cryptomining-in-cloud` | 'This skill teaches security teams how to detect and respond to unauthorized  |
| `detecting-data-and-model-poisoning` | Identify poisoned training data and backdoored models across the ML pipeline.  |
| `detecting-dcsync-attack-in-active-directory` | Detect DCSync attacks where adversaries abuse Active Directory replication  |
| `detecting-deepfake-audio-in-vishing-attacks` | 'Detects AI-generated deepfake audio used in voice phishing (vishing)  |
| `detecting-dependency-confusion` | Detect and prevent public-over-private name resolution in npm, PyPI, and Maven.  |
| `detecting-dll-sideloading-attacks` | Detect DLL side-loading attacks where adversaries place malicious DLLs  |
| `detecting-dnp3-protocol-anomalies` | 'Detect anomalies in DNP3 (Distributed Network Protocol 3) communications  |
| `detecting-dns-exfiltration-with-dns-query-analysis` | Detect data exfiltration through DNS tunneling by analyzing query entropy,  |
| `detecting-email-account-compromise` | Detect compromised O365 and Google Workspace email accounts by analyzing  |
| `detecting-email-forwarding-rules-attack` | Detect malicious email forwarding rules created by adversaries to maintain  |
| `detecting-entra-offensive-tools-in-graph-logs` | Hunt AADGraphActivityLogs and MicrosoftGraphActivityLogs in Microsoft Sentinel/Log Analytics for fingerprints of offensi |
| `detecting-evasion-techniques-in-endpoint-logs` | 'Detects defense evasion techniques used by adversaries in endpoint logs  |
| `detecting-exfiltration-over-dns-with-zeek` | Detect DNS-based data exfiltration by analyzing Zeek dns.log for high-entropy  |
| `detecting-fileless-attacks-on-endpoints` | 'Detects fileless malware and in-memory attacks that execute entirely  |
| `detecting-fileless-malware-techniques` | 'Detects and analyzes fileless malware that operates entirely in memory  |
| `detecting-golden-ticket-attacks-in-kerberos-logs` | Detect Golden Ticket attacks in Active Directory by analyzing Kerberos  |
| `detecting-golden-ticket-forgery` | Detect Kerberos Golden Ticket forgery by analyzing Windows Event ID 4769  |
| `detecting-indirect-prompt-injection` | Detect and defend against prompt injection hidden in documents, web pages, and images consumed by an agent.  |
| `detecting-insider-data-exfiltration-via-dlp` | 'Detects insider data exfiltration by analyzing DLP policy violations,  |
| `detecting-insider-threat-behaviors` | Detect insider threat behavioral indicators including unusual data access,  |
| `detecting-insider-threat-with-ueba` | Implement User and Entity Behavior Analytics using Elasticsearch/OpenSearch  |
| `detecting-kerberoasting-attacks` | Detect Kerberoasting attacks by monitoring for anomalous Kerberos TGS  |
| `detecting-lateral-movement-in-network` | 'Identifies lateral movement techniques in enterprise networks by analyzing  |
| `detecting-lateral-movement-with-splunk` | Detect adversary lateral movement across networks using Splunk SPL queries  |
| `detecting-lateral-movement-with-zeek` | 'Detect lateral movement in network traffic using Zeek (formerly Bro)  |
| `detecting-living-off-the-land-attacks` | 'Detect abuse of legitimate Windows binaries (LOLBins) used for living  |
| `detecting-living-off-the-land-with-lolbas` | Detect Living Off the Land Binaries (LOLBins/LOLBAS) abuse including  |
| `detecting-malicious-npm-packages` | Triage npm packages for install-script malware, exfiltration, and worming behavior.  |
| `detecting-malicious-scheduled-tasks-with-sysmon` | 'Detect malicious scheduled task creation and modification using Sysmon  |
| `detecting-mimikatz-execution-patterns` | Detect Mimikatz execution through command-line patterns, LSASS access  |
| `detecting-misconfigured-azure-storage` | 'Detecting misconfigured Azure Storage accounts including publicly accessible  |
| `detecting-mobile-malware-behavior` | 'Detects and analyzes malicious behavior in mobile applications through  |
| `detecting-modbus-command-injection-attacks` | 'Detect command injection attacks against Modbus TCP/RTU protocol in  |
| `detecting-modbus-protocol-anomalies` | 'This skill covers detecting anomalies in Modbus/TCP and Modbus RTU communications  |
| `detecting-model-extraction-attacks` | Detect model stealing, model inversion, and membership inference performed through inference-API abuse by monitoring que |
| `detecting-network-anomalies-with-zeek` | 'Deploys and configures Zeek (formerly Bro) network security monitor  |
| `detecting-network-scanning-with-ids-signatures` | Detect network reconnaissance and port scanning using Suricata and Snort  |
| `detecting-ntlm-relay-with-event-correlation` | 'Detect NTLM relay attacks through Windows Security Event correlation  |
| `detecting-oauth-token-theft` | 'Detects and responds to OAuth token theft and replay attacks in cloud  |
| `detecting-pass-the-hash-attacks` | Detect Pass-the-Hash attacks by analyzing NTLM authentication patterns,  |
| `detecting-pass-the-ticket-attacks` | Detect Kerberos Pass-the-Ticket (PtT) attacks by analyzing Windows Event  |
| `detecting-port-scanning-with-fail2ban` | 'Configures Fail2ban with custom filters and actions to detect port scanning  |
| `detecting-privilege-escalation-attempts` | Detect privilege escalation attempts including token manipulation, UAC  |
| `detecting-privilege-escalation-in-kubernetes-pods` | Detect and prevent privilege escalation in Kubernetes pods by monitoring  |
| `detecting-process-hollowing-technique` | Detect process hollowing (T1055.012) by analyzing memory-mapped sections,  |
| `detecting-process-injection-techniques` | 'Detects and analyzes process injection techniques used by malware including  |
| `detecting-qr-code-phishing-with-email-security` | Detect and prevent QR code phishing (quishing) attacks that bypass traditional  |
| `detecting-ransomware-encryption-behavior` | 'Detects ransomware encryption activity in real time using entropy analysis,  |
| `detecting-ransomware-precursors-in-network` | 'Detects early-stage ransomware indicators in network traffic before  |
| `detecting-rdp-brute-force-attacks` | Detect RDP brute force attacks by analyzing Windows Security Event Logs  |
| `detecting-rootkit-activity` | 'Detects rootkit presence on compromised systems by identifying hidden  |
| `detecting-s3-data-exfiltration-attempts` | 'Detecting data exfiltration attempts from AWS S3 buckets by analyzing  |
| `detecting-secure-boot-bypass` | Detect bootkits such as BlackLotus and Bootkitty and Secure Boot bypass via DBX and binary checks.  |
| `detecting-serverless-function-injection` | 'Detects and prevents code injection attacks targeting serverless functions  |
| `detecting-service-account-abuse` | Detect abuse of service accounts through anomalous interactive logons,  |
| `detecting-shadow-api-endpoints` | Discover and inventory shadow API endpoints that operate outside documented  |
| `detecting-shadow-it-cloud-usage` | Detect unauthorized SaaS and cloud service usage (shadow IT) by analyzing  |
| `detecting-spearphishing-with-email-gateway` | Spearphishing targets specific individuals using personalized, researched  |
| `detecting-sql-injection-via-waf-logs` | Analyze WAF (ModSecurity/AWS WAF/Cloudflare) logs to detect SQL injection  |
| `detecting-stuxnet-style-attacks` | 'This skill covers detecting sophisticated cyber-physical attacks that  |
| `detecting-supply-chain-attacks-in-ci-cd` | 'Scans GitHub Actions workflows and CI/CD pipeline configurations for  |
| `detecting-suspicious-oauth-application-consent` | Detect risky OAuth application consent grants in Azure AD / Microsoft  |
| `detecting-suspicious-powershell-execution` | Detect suspicious PowerShell execution patterns including encoded commands,  |
| `detecting-t1003-credential-dumping-with-edr` | Detect OS credential dumping techniques targeting LSASS memory, SAM database,  |
| `detecting-t1055-process-injection-with-sysmon` | Detect process injection techniques (T1055) including classic DLL injection,  |
| `detecting-t1548-abuse-elevation-control-mechanism` | Detect abuse of elevation control mechanisms including UAC bypass, sudo  |
| `detecting-typosquatting-packages-in-npm-pypi` | 'Detects typosquatting attacks in npm and PyPI package registries by  |
| `detecting-typosquatting-packages` | Flag misspelled, brandjacked, and typosquatted package names across npm, PyPI, and crates.io before installation using e |
| `detecting-wmi-persistence` | Detect WMI event subscription persistence by analyzing Sysmon Event IDs  |
| `emulating-cloud-attacks-with-stratus-red-team` | Detonate granular AWS, Azure, GCP, and Kubernetes attack techniques to validate  |
| `enumerating-cloud-with-cloudfox` | Map AWS and Azure attack paths and find exploitable misconfigurations with  |
| `eradicating-malware-from-infected-systems` | Systematically remove malware, backdoors, and attacker persistence mechanisms  |
| `escaping-containers-to-host` | Exploit privileged pods, host mounts, runC CVEs, and exposed Docker sockets to break out of a container and reach the un |
| `evaluating-threat-intelligence-platforms` | 'Evaluates and selects Threat Intelligence Platform (TIP) products based  |
| `executing-active-directory-attack-simulation` | 'Executes authorized attack simulations against Active Directory environments  |
| `executing-nist-rmf-authorization-to-operate` | >-  |
| `executing-phishing-simulation-campaign` | 'Executes authorized phishing simulation campaigns to assess an organization''s  |
| `executing-red-team-engagement-planning` | Red team engagement planning is the foundational phase that defines scope,  |
| `executing-red-team-exercise` | 'Executes comprehensive red team exercises that simulate real-world adversary  |
| `exploiting-active-directory-certificate-services-esc1` | Exploit misconfigured Active Directory Certificate Services (AD CS) ESC1  |
| `exploiting-active-directory-with-bloodhound` | BloodHound is a graph-based Active Directory reconnaissance tool that  |
| `exploiting-adcs-with-certipy` | Enumerate and exploit Active Directory Certificate Services ESC1 through ESC16 misconfigurations with Certipy, including |
| `exploiting-api-injection-vulnerabilities` | 'Tests APIs for injection vulnerabilities including SQL injection, NoSQL  |
| `exploiting-aws-with-pacu` | Use Pacu modules for AWS privilege escalation, persistence, and backdooring.  |
| `exploiting-bgp-hijacking-vulnerabilities` | 'Analyzes and simulates BGP hijacking scenarios in authorized lab environments  |
| `exploiting-broken-function-level-authorization` | 'Tests APIs for Broken Function Level Authorization (BFLA) vulnerabilities  |
| `exploiting-broken-link-hijacking` | Discover and exploit broken link hijacking vulnerabilities by identifying  |
| `exploiting-constrained-delegation-abuse` | Exploit Kerberos Constrained Delegation misconfigurations in Active Directory  |
| `exploiting-deeplink-vulnerabilities` | 'Tests and exploits deep link (URL scheme and App Link) vulnerabilities  |
| `exploiting-excessive-data-exposure-in-api` | 'Tests APIs for excessive data exposure where endpoints return more data  |
| `exploiting-http-request-smuggling` | Detecting and exploiting HTTP request smuggling vulnerabilities caused  |
| `exploiting-idor-vulnerabilities` | Identifying and exploiting Insecure Direct Object Reference vulnerabilities  |
| `exploiting-insecure-data-storage-in-mobile` | 'Identifies and exploits insecure local data storage vulnerabilities  |
| `exploiting-insecure-deserialization` | Identifying and exploiting insecure deserialization vulnerabilities in  |
| `exploiting-ipv6-vulnerabilities` | 'Identifies and exploits IPv6-specific vulnerabilities including SLAAC  |
| `exploiting-jwt-algorithm-confusion-attack` | 'Exploits JWT algorithm confusion vulnerabilities where the server''s  |
| `exploiting-kerberoasting-with-impacket` | Perform Kerberoasting attacks using Impacket's GetUserSPNs to extract  |
| `exploiting-mass-assignment-in-rest-apis` | Discover and exploit mass assignment vulnerabilities in REST APIs to  |
| `exploiting-ms17-010-eternalblue-vulnerability` | MS17-010 (EternalBlue) is a critical vulnerability in Microsoft's SMBv1  |
| `exploiting-nopac-cve-2021-42278-42287` | Exploit the noPac vulnerability chain (CVE-2021-42278 sAMAccountName  |
| `exploiting-nosql-injection-vulnerabilities` | Detect and exploit NoSQL injection vulnerabilities in MongoDB, CouchDB,  |
| `exploiting-oauth-misconfiguration` | Identifying and exploiting OAuth 2.0 and OpenID Connect misconfigurations  |
| `exploiting-prototype-pollution-in-javascript` | Detect and exploit JavaScript prototype pollution vulnerabilities on  |
| `exploiting-race-condition-vulnerabilities` | Detect and exploit race condition vulnerabilities in web applications  |
| `exploiting-server-side-request-forgery` | Identifying and exploiting SSRF vulnerabilities to access internal services,  |
| `exploiting-smb-vulnerabilities-with-metasploit` | 'Identifies and exploits SMB protocol vulnerabilities using Metasploit  |
| `exploiting-sql-injection-vulnerabilities` | 'Identifies and exploits SQL injection vulnerabilities in web applications  |
| `exploiting-sql-injection-with-sqlmap` | Detecting and exploiting SQL injection vulnerabilities using sqlmap to  |
| `exploiting-template-injection-vulnerabilities` | Detecting and exploiting Server-Side Template Injection (SSTI) vulnerabilities  |
| `exploiting-type-juggling-vulnerabilities` | Exploit PHP type juggling vulnerabilities caused by loose comparison  |
| `exploiting-vulnerabilities-with-metasploit-framework` | The Metasploit Framework is the world's most widely used penetration  |
| `exploiting-websocket-vulnerabilities` | Testing WebSocket implementations for authentication bypass, cross-site  |
| `exploiting-zerologon-vulnerability-cve-2020-1472` | Exploit the Zerologon vulnerability (CVE-2020-1472) in the Netlogon Remote  |
| `extracting-browser-history-artifacts` | Extract and analyze browser history, cookies, cache, downloads, and bookmarks  |
| `extracting-config-from-agent-tesla-rat` | Extract embedded configuration from Agent Tesla RAT samples including  |
| `extracting-credentials-from-memory-dump` | Extract cached credentials, password hashes, Kerberos tickets, and authentication  |
| `extracting-iocs-from-malware-samples` | 'Extracts indicators of compromise (IOCs) from malware samples including  |
| `extracting-memory-artifacts-with-rekall` | 'Uses Rekall memory forensics framework to analyze memory dumps for process  |
| `extracting-windows-event-logs-artifacts` | Extract, parse, and analyze Windows Event Logs (EVTX) using Chainsaw,  |
| `fleet-hunting-with-velociraptor` | Deploy a Velociraptor server and agents and write VQL hunts across a fleet.  |
| `generating-and-analyzing-sboms` | Produce and ingest CycloneDX and SPDX SBOMs and correlate them to vulnerability intelligence.  |
| `generating-forensic-timelines-with-hayabusa` | Produce Sigma-based EVTX timelines and summaries with Hayabusa.  |
| `generating-threat-intelligence-reports` | 'Generates structured cyber threat intelligence reports at strategic,  |
| `hardening-docker-containers-for-production` | Hardening Docker containers for production involves applying security  |
| `hardening-docker-daemon-configuration` | Harden the Docker daemon by configuring daemon.json with user namespace  |
| `hardening-linux-endpoint-with-cis-benchmark` | 'Hardens Linux endpoints using CIS Benchmark recommendations for Ubuntu,  |
| `hardening-windows-endpoint-with-cis-benchmark` | 'Hardens Windows endpoints using CIS (Center for Internet Security) Benchmark  |
| `hunting-advanced-persistent-threats` | 'Proactively hunts for Advanced Persistent Threat (APT) activity within  |
| `hunting-bootkits-in-efi-system-partition` | Baseline the EFI System Partition and hunt malicious EFI binaries (ESPecter, BlackLotus, Bootkitty, Glupteba) by mountin |
| `hunting-credential-stuffing-attacks` | 'Detects credential stuffing attacks by analyzing authentication logs  |
| `hunting-evtx-with-chainsaw` | Perform rapid Sigma and keyword hunting across Windows event logs with  |
| `hunting-for-anomalous-powershell-execution` | 'Hunt for malicious PowerShell activity by analyzing Script Block Logging  |
| `hunting-for-beaconing-with-frequency-analysis` | Identify command-and-control beaconing patterns in network traffic by  |
| `hunting-for-cobalt-strike-beacons` | Detect Cobalt Strike beacon network activity using default TLS certificate  |
| `hunting-for-command-and-control-beaconing` | Detect C2 beaconing patterns in network traffic using frequency analysis,  |
| `hunting-for-data-exfiltration-indicators` | Hunt for data exfiltration through network traffic analysis, detecting  |
| `hunting-for-data-staging-before-exfiltration` | Detect data staging activity before exfiltration by monitoring for archive  |
| `hunting-for-dcom-lateral-movement` | 'Hunt for DCOM-based lateral movement by detecting abuse of MMC20.Application,  |
| `hunting-for-dcsync-attacks` | Detect DCSync attacks by analyzing Windows Event ID 4662 for unauthorized  |
| `hunting-for-defense-evasion-via-timestomping` | 'Detect NTFS timestamp manipulation (MITRE T1070.006) by comparing $STANDARD_INFORMATION  |
| `hunting-for-dns-based-persistence` | Hunt for DNS-based persistence mechanisms including DNS hijacking, dangling  |
| `hunting-for-dns-tunneling-with-zeek` | Detect DNS tunneling and data exfiltration by analyzing Zeek dns.log  |
| `hunting-for-domain-fronting-c2-traffic` | Detect domain fronting C2 traffic by analyzing SNI vs HTTP Host header  |
| `hunting-for-lateral-movement-via-wmi` | Detect WMI-based lateral movement by analyzing Windows Event ID 4688  |
| `hunting-for-living-off-the-cloud-techniques` | Hunt for adversary abuse of legitimate cloud services for C2, data staging,  |
| `hunting-for-living-off-the-land-binaries` | Proactively hunt for adversary abuse of legitimate system binaries (LOLBins)  |
| `hunting-for-lolbins-execution-in-endpoint-logs` | Hunt for adversary abuse of Living Off the Land Binaries (LOLBins) by  |
| `hunting-for-ntlm-relay-attacks` | Detect NTLM relay attacks by analyzing Windows Event 4624 logon type  |
| `hunting-for-persistence-mechanisms-in-windows` | Systematically hunt for adversary persistence mechanisms across Windows  |
| `hunting-for-persistence-via-wmi-subscriptions` | Hunt for adversary persistence through Windows Management Instrumentation  |
| `hunting-for-process-injection-techniques` | Detect process injection techniques (T1055) including CreateRemoteThread,  |
| `hunting-for-registry-persistence-mechanisms` | Hunt for registry-based persistence mechanisms including Run keys, Winlogon  |
| `hunting-for-registry-run-key-persistence` | Detect MITRE ATT&CK T1547.001 registry Run key persistence by analyzing  |
| `hunting-for-scheduled-task-persistence` | Hunt for adversary persistence via Windows Scheduled Tasks by analyzing  |
| `hunting-for-shadow-copy-deletion` | Hunt for Volume Shadow Copy deletion activity that indicates ransomware  |
| `hunting-for-spearphishing-indicators` | Hunt for spearphishing campaign indicators across email logs, endpoint  |
| `hunting-for-startup-folder-persistence` | Detect T1547.001 startup folder persistence by monitoring Windows startup  |
| `hunting-for-supply-chain-compromise` | Hunt for supply chain compromise indicators including trojanized software  |
| `hunting-for-suspicious-scheduled-tasks` | Hunt for adversary persistence and execution via Windows scheduled tasks  |
| `hunting-for-t1098-account-manipulation` | Hunt for MITRE ATT&CK T1098 account manipulation including shadow admin  |
| `hunting-for-unusual-network-connections` | Hunt for unusual network connections by analyzing outbound traffic patterns,  |
| `hunting-for-unusual-service-installations` | Detect suspicious Windows service installations (MITRE ATT&CK T1543.003)  |
| `hunting-for-webshell-activity` | Hunt for web shell deployments on internet-facing servers by analyzing  |
| `hunting-saas-sso-token-abuse` | Detect SSO and OAuth token replay and SaaS lateral movement.  |
| `implementing-aes-encryption-for-data-at-rest` | AES (Advanced Encryption Standard) is a symmetric block cipher standardized  |
| `implementing-alert-fatigue-reduction` | 'Implements strategies to reduce SOC alert fatigue by tuning detection  |
| `implementing-anti-phishing-training-program` | Security awareness training is the human layer of phishing defense. An  |
| `implementing-anti-ransomware-group-policy` | 'Configures Windows Group Policy Objects (GPO) to prevent ransomware  |
| `implementing-api-abuse-detection-with-rate-limiting` | Implement API abuse detection using token bucket, sliding window, and  |
| `implementing-api-gateway-security-controls` | 'Implements security controls at the API gateway layer including authentication  |
| `implementing-api-key-security-controls` | 'Implements secure API key generation, storage, rotation, and revocation  |
| `implementing-api-rate-limiting-and-throttling` | 'Implements API rate limiting and throttling controls using token bucket,  |
| `implementing-api-schema-validation-security` | Implement API schema validation using OpenAPI specifications and JSON  |
| `implementing-api-security-posture-management` | Implement API Security Posture Management to continuously discover, classify,  |
| `implementing-api-security-testing-with-42crunch` | Implement comprehensive API security testing using the 42Crunch platform  |
| `implementing-api-threat-protection-with-apigee` | Implement API threat protection using Google Apigee policies including  |
| `implementing-application-whitelisting-with-applocker` | 'Implements application whitelisting using Windows AppLocker to restrict  |
| `implementing-aqua-security-for-container-scanning` | Deploy Aqua Security's Trivy scanner to detect vulnerabilities, misconfigurations,  |
| `implementing-attack-path-analysis-with-xm-cyber` | Deploy XM Cyber's continuous exposure management platform to map attack  |
| `implementing-attack-surface-management` | 'Implements external attack surface management (EASM) using Shodan, Censys,  |
| `implementing-aws-config-rules-for-compliance` | 'Implementing AWS Config rules for continuous compliance monitoring of  |
| `implementing-aws-iam-permission-boundaries` | Configure IAM permission boundaries in AWS to delegate role creation  |
| `implementing-aws-macie-for-data-classification` | Implement Amazon Macie to automatically discover, classify, and protect  |
| `implementing-aws-nitro-enclave-security` | 'Implements AWS Nitro Enclave-based confidential computing environments  |
| `implementing-aws-security-hub-compliance` | 'Implementing AWS Security Hub to aggregate security findings across  |
| `implementing-aws-security-hub` | 'This skill covers deploying AWS Security Hub as a centralized cloud  |
| `implementing-azure-ad-privileged-identity-management` | Configure Microsoft Entra Privileged Identity Management to enforce just-in-time  |
| `implementing-azure-defender-for-cloud` | 'Implementing Microsoft Defender for Cloud to enable cloud security posture  |
| `implementing-beyondcorp-zero-trust-access-model` | 'Implementing Google''s BeyondCorp zero trust access model to eliminate  |
| `implementing-bgp-security-with-rpki` | Implement BGP route origin validation using RPKI with Route Origin Authorizations,  |
| `implementing-browser-isolation-for-zero-trust` | 'Deploys remote browser isolation (RBI) as a core component of a Zero  |
| `implementing-canary-tokens-for-network-intrusion` | 'Deploys DNS, HTTP, and AWS API key canary tokens across network infrastructure  |
| `implementing-cisa-zero-trust-maturity-model` | Implement the CISA Zero Trust Maturity Model v2.0 across the five pillars  |
| `implementing-cloud-dlp-for-data-protection` | 'Implementing Cloud Data Loss Prevention (DLP) using Amazon Macie, Azure  |
| `implementing-cloud-security-posture-management` | 'Implementing Cloud Security Posture Management (CSPM) to continuously  |
| `implementing-cloud-trail-log-analysis` | 'Implementing AWS CloudTrail log analysis for security monitoring, threat  |
| `implementing-cloud-vulnerability-posture-management` | Implement Cloud Security Posture Management using AWS Security Hub, Azure  |
| `implementing-cloud-waf-rules` | 'This skill covers deploying and tuning Web Application Firewall rules  |
| `implementing-cloud-workload-protection` | 'Implements cloud workload protection using boto3 and google-cloud APIs  |
| `implementing-code-signing-for-artifacts` | 'This skill covers implementing code signing for build artifacts to ensure  |
| `implementing-conditional-access-policies-azure-ad` | Configure Microsoft Entra ID (Azure AD) Conditional Access policies for  |
| `implementing-conduit-security-for-ot-remote-access` | 'Implement secure conduit architecture for OT remote access following  |
| `implementing-container-image-minimal-base-with-distroless` | Reduce container attack surface by building application images on Google  |
| `implementing-container-network-policies-with-calico` | Enforce Kubernetes network segmentation using Calico CNI network policies  |
| `implementing-continuous-security-validation-with-bas` | Deploy Breach and Attack Simulation tools to continuously validate security  |
| `implementing-data-loss-prevention-with-microsoft-purview` | 'Implements data loss prevention policies using Microsoft Purview to  |
| `implementing-ddos-mitigation-with-cloudflare` | Configure Cloudflare DDoS protection with managed rulesets, rate limiting,  |
| `implementing-deception-based-detection-with-canarytoken` | Deploy and monitor Canary Tokens via the Thinkst Canary API for deception-based  |
| `implementing-delinea-secret-server-for-pam` | 'Implements Delinea Secret Server for privileged access management (PAM)  |
| `implementing-device-posture-assessment-in-zero-trust` | 'Implementing device posture assessment as a zero trust access control  |
| `implementing-devsecops-security-scanning` | 'Integrates Static Application Security Testing (SAST), Dynamic Application  |
| `implementing-diamond-model-analysis` | The Diamond Model of Intrusion Analysis provides a structured framework  |
| `implementing-digital-signatures-with-ed25519` | Ed25519 is a high-performance digital signature algorithm using the Edwards  |
| `implementing-disk-encryption-with-bitlocker` | 'Implements full disk encryption using Microsoft BitLocker on Windows  |
| `implementing-dmarc-dkim-spf-email-security` | SPF, DKIM, and DMARC form the three pillars of email authentication.  |
| `implementing-dragos-platform-for-ot-monitoring` | 'Deploy and configure the Dragos Platform for OT network monitoring,  |
| `implementing-ebpf-security-monitoring` | 'Implements eBPF-based security monitoring using Cilium Tetragon for  |
| `implementing-email-sandboxing-with-proofpoint` | Email sandboxing detonates suspicious attachments and URLs in isolated  |
| `implementing-end-to-end-encryption-for-messaging` | End-to-end encryption (E2EE) ensures that only the communicating parties  |
| `implementing-endpoint-detection-with-wazuh` | Deploy and configure Wazuh SIEM/XDR for endpoint detection including  |
| `implementing-endpoint-dlp-controls` | 'Implements endpoint Data Loss Prevention (DLP) controls to detect and  |
| `implementing-envelope-encryption-with-aws-kms` | Envelope encryption is a strategy where data is encrypted with a data  |
| `implementing-epss-score-for-vulnerability-prioritization` | Integrate FIRST's Exploit Prediction Scoring System (EPSS) API to prioritize  |
| `implementing-file-integrity-monitoring-with-aide` | Configure AIDE (Advanced Intrusion Detection Environment) for file integrity  |
| `implementing-fuzz-testing-in-cicd-with-aflplusplus` | Integrate AFL++ coverage-guided fuzz testing into CI/CD pipelines to  |
| `implementing-gcp-binary-authorization` | Implement GCP Binary Authorization to enforce deploy-time security controls  |
| `implementing-gcp-organization-policy-constraints` | Implement GCP Organization Policy constraints to enforce security guardrails  |
| `implementing-gcp-vpc-firewall-rules` | 'Implementing and auditing GCP VPC firewall rules to enforce network  |
| `implementing-gdpr-data-protection-controls` | The General Data Protection Regulation (EU) 2016/679 (GDPR) is the EU's  |
| `implementing-gdpr-data-subject-access-request` | 'Automates GDPR Data Subject Access Request (DSAR) workflows including  |
| `implementing-github-advanced-security-for-code-scanning` | Configure GitHub Advanced Security with CodeQL to perform automated static  |
| `implementing-google-workspace-admin-security` | 'Implements comprehensive Google Workspace security hardening including  |
| `implementing-google-workspace-phishing-protection` | Configure Google Workspace advanced phishing and malware protection settings  |
| `implementing-google-workspace-sso-configuration` | Configure SAML 2.0 single sign-on for Google Workspace with a third-party  |
| `implementing-hardware-security-key-authentication` | 'Implements FIDO2/WebAuthn hardware security key authentication including  |
| `implementing-hashicorp-vault-dynamic-secrets` | 'Implements HashiCorp Vault dynamic secrets engines for database credentials,  |
| `implementing-hipaa-security-rule-safeguards` | >-  |
| `implementing-honeypot-for-ransomware-detection` | 'Deploys canary files, honeypot shares, and decoy systems to detect ransomware  |
| `implementing-honeytokens-for-breach-detection` | 'Deploys canary tokens and honeytokens (fake AWS credentials, DNS canaries,  |
| `implementing-ics-firewall-with-tofino` | 'Deploy and configure Tofino industrial firewalls from Belden/Hirschmann  |
| `implementing-identity-governance-with-sailpoint` | Deploy SailPoint IdentityNow or IdentityIQ for identity governance and  |
| `implementing-identity-verification-for-zero-trust` | Implement continuous identity verification for zero trust using phishing-resistant  |
| `implementing-iec-62443-security-zones` | 'This skill covers designing and implementing security zones and conduits  |
| `implementing-image-provenance-verification-with-cosign` | Sign and verify container image provenance using Sigstore Cosign with  |
| `implementing-immutable-backup-with-restic` | 'Implements immutable backup strategy using restic with S3-compatible  |
| `implementing-infrastructure-as-code-security-scanning` | 'This skill covers implementing automated security scanning for Infrastructure  |
| `implementing-iso-27001-information-security-management` | ISO/IEC 27001:2022 is the international standard for establishing, implementing,  |
| `implementing-just-in-time-access-provisioning` | Implement Just-In-Time (JIT) access provisioning to eliminate standing  |
| `implementing-jwt-signing-and-verification` | JSON Web Tokens (JWT) defined in RFC 7519 are compact, URL-safe tokens  |
| `implementing-kubernetes-network-policy-with-calico` | Implement Kubernetes network segmentation using Calico NetworkPolicy  |
| `implementing-kubernetes-pod-security-standards` | Pod Security Standards (PSS) define three levels of security policies  |
| `implementing-llm-guardrails-for-security` | 'Implements input and output validation guardrails for LLM-powered applications  |
| `implementing-log-forwarding-with-fluentd` | Configure Fluentd and Fluent Bit for centralized log aggregation, routing,  |
| `implementing-log-integrity-with-blockchain` | Build an append-only log integrity chain using SHA-256 hash chaining  |
| `implementing-memory-protection-with-dep-aslr` | 'Implements memory protection mechanisms including DEP (Data Execution  |
| `implementing-microsegmentation-with-guardicore` | 'Implementing microsegmentation using Akamai Guardicore Segmentation  |
| `implementing-mimecast-targeted-attack-protection` | Deploy Mimecast Targeted Threat Protection including URL Protect, Attachment  |
| `implementing-mitre-attack-coverage-mapping` | Implement MITRE ATT&CK coverage mapping to identify detection gaps, prioritize  |
| `implementing-mobile-application-management` | 'Implements Mobile Application Management (MAM) policies to protect enterprise  |
| `implementing-mtls-for-zero-trust-services` | 'Configures mutual TLS (mTLS) authentication between microservices using  |
| `implementing-nerc-cip-compliance-controls` | 'This skill covers implementing North American Electric Reliability Corporation  |
| `implementing-network-access-control-with-cisco-ise` | Deploy Cisco Identity Services Engine for 802.1X wired and wireless authentication,  |
| `implementing-network-access-control` | 'Implements 802.1X port-based network access control using RADIUS authentication,  |
| `implementing-network-deception-with-honeypots` | Deploy and manage network honeypots using OpenCanary, T-Pot, or Cowrie  |
| `implementing-network-intrusion-prevention-with-suricata` | Deploy and configure Suricata as a network intrusion prevention system  |
| `implementing-network-policies-for-kubernetes` | Kubernetes NetworkPolicies provide pod-level network segmentation by  |
| `implementing-network-segmentation-for-ot` | 'This skill covers implementing network segmentation in Operational Technology  |
| `implementing-network-segmentation-with-firewall-zones` | Design and implement network segmentation using firewall security zones,  |
| `implementing-network-traffic-analysis-with-arkime` | Deploy and query Arkime (formerly Moloch) for full packet capture network  |
| `implementing-network-traffic-baselining` | Build network traffic baselines from NetFlow/IPFIX data using Python  |
| `implementing-next-generation-firewall-with-palo-alto` | Configure and deploy Palo Alto Networks next-generation firewalls with  |
| `implementing-opa-gatekeeper-for-policy-enforcement` | Enforce Kubernetes admission policies using OPA Gatekeeper with ConstraintTemplates,  |
| `implementing-ot-incident-response-playbook` | 'Develop and implement OT-specific incident response playbooks aligned  |
| `implementing-ot-network-traffic-analysis-with-nozomi` | 'Deploy Nozomi Networks Guardian sensors for passive OT network traffic  |
| `implementing-pam-for-database-access` | Deploy privileged access management for database systems including Oracle,  |
| `implementing-passwordless-auth-with-microsoft-entra` | 'Implements passwordless authentication using Microsoft Entra ID with  |
| `implementing-passwordless-authentication-with-fido2` | Deploy FIDO2/WebAuthn passwordless authentication using security keys  |
| `implementing-patch-management-for-ot-systems` | 'This skill covers implementing a structured patch management program  |
| `implementing-patch-management-workflow` | Patch management is the systematic process of identifying, testing, deploying,  |
| `implementing-pci-dss-compliance-controls` | PCI DSS 4.0.1 establishes 12 requirements across 6 control objectives  |
| `implementing-pod-security-admission-controller` | Implement Kubernetes Pod Security Admission to enforce baseline and restricted  |
| `implementing-policy-as-code-with-open-policy-agent` | 'This skill covers implementing Open Policy Agent (OPA) and Gatekeeper  |
| `implementing-privileged-access-management-with-cyberark` | Deploy CyberArk Privileged Access Management to discover, vault, rotate,  |
| `implementing-privileged-access-workstation` | Design and implement Privileged Access Workstations (PAWs) with device  |
| `implementing-privileged-session-monitoring` | 'Implements privileged session monitoring and recording using Privileged  |
| `implementing-proofpoint-email-security-gateway` | Deploy and configure Proofpoint Email Protection as a secure email gateway  |
| `implementing-purdue-model-network-segmentation` | 'Implement network segmentation based on the Purdue Enterprise Reference  |
| `implementing-ransomware-backup-strategy` | 'Designs and implements a ransomware-resilient backup strategy following  |
| `implementing-ransomware-kill-switch-detection` | 'Detects and exploits ransomware kill switch mechanisms including mutex-based  |
| `implementing-rapid7-insightvm-for-scanning` | Deploy and configure Rapid7 InsightVM Security Console and Scan Engines  |
| `implementing-rbac-hardening-for-kubernetes` | Harden Kubernetes Role-Based Access Control by implementing least-privilege  |
| `implementing-rsa-key-pair-management` | RSA (Rivest-Shamir-Adleman) is the most widely deployed asymmetric cryptographic  |
| `implementing-runtime-application-self-protection` | Deploy Runtime Application Self-Protection (RASP) agents to detect and  |
| `implementing-runtime-security-with-tetragon` | Implement eBPF-based runtime security observability and enforcement in  |
| `implementing-saml-sso-with-okta` | Implement SAML 2.0 Single Sign-On (SSO) using Okta as the Identity Provider  |
| `implementing-scim-provisioning-with-okta` | Implement automated user provisioning and deprovisioning using SCIM 2.0  |
| `implementing-secret-scanning-with-gitleaks` | 'This skill covers implementing Gitleaks for detecting and preventing  |
| `implementing-secrets-management-with-vault` | 'This skill covers deploying HashiCorp Vault for centralized secrets  |
| `implementing-secrets-scanning-in-ci-cd` | Integrate gitleaks and trufflehog into CI/CD pipelines to detect leaked  |
| `implementing-security-chaos-engineering` | 'Implements security chaos engineering experiments that deliberately  |
| `implementing-security-information-sharing-with-stix2` | 'Create, validate, and share STIX 2.1 threat intelligence objects using  |
| `implementing-security-monitoring-with-datadog` | 'Implements security monitoring using Datadog Cloud SIEM, Cloud Security  |
| `implementing-semgrep-for-custom-sast-rules` | Write custom Semgrep SAST rules in YAML to detect application-specific  |
| `implementing-siem-correlation-rules-for-apt` | Write multi-event correlation rules that detect APT lateral movement  |
| `implementing-siem-use-case-tuning` | Tune SIEM detection rules to reduce false positives by analyzing alert  |
| `implementing-siem-use-cases-for-detection` | 'Implements SIEM detection use cases by designing correlation rules,  |
| `implementing-sigstore-for-software-signing` | 'Implements Sigstore-based software signing and verification using Cosign  |
| `implementing-soar-automation-with-phantom` | 'Implements Security Orchestration, Automation, and Response (SOAR) workflows  |
| `implementing-soar-playbook-for-phishing` | Automate phishing incident response using Splunk SOAR REST API to create  |
| `implementing-soar-playbook-with-palo-alto-xsoar` | Implement automated incident response playbooks in Cortex XSOAR to orchestrate  |
| `implementing-stix-taxii-feed-integration` | STIX (Structured Threat Information eXpression) and TAXII (Trusted Automated  |
| `implementing-supply-chain-security-with-in-toto` | Implement software supply chain integrity verification for container  |
| `implementing-syslog-centralization-with-rsyslog` | Configure rsyslog for centralized log collection with TLS encryption,  |
| `implementing-taxii-server-with-opentaxii` | Deploy and configure an OpenTAXII server to share and consume STIX-formatted  |
| `implementing-threat-intelligence-lifecycle-management` | Implement a structured threat intelligence lifecycle encompassing planning,  |
| `implementing-threat-modeling-with-mitre-attack` | 'Implements threat modeling using the MITRE ATT&CK framework to map adversary  |
| `implementing-ticketing-system-for-incidents` | 'Implements an integrated incident ticketing system connecting SIEM alerts  |
| `implementing-usb-device-control-policy` | 'Implements USB device control policies to restrict unauthorized removable  |
| `implementing-velociraptor-for-ir-collection` | Deploy and configure Velociraptor for scalable endpoint forensic artifact  |
| `implementing-vulnerability-management-with-greenbone` | Deploy and operate Greenbone/OpenVAS vulnerability management using the  |
| `implementing-vulnerability-remediation-sla` | Vulnerability remediation SLAs define mandatory timeframes for patching  |
| `implementing-vulnerability-sla-breach-alerting` | Build automated alerting for vulnerability remediation SLA breaches with  |
| `implementing-web-application-logging-with-modsecurity` | 'Configure ModSecurity WAF with OWASP Core Rule Set (CRS) for web application  |
| `implementing-zero-knowledge-proof-for-authentication` | Zero-Knowledge Proofs (ZKPs) allow a prover to demonstrate knowledge  |
| `implementing-zero-standing-privilege-with-cyberark` | Deploy CyberArk Secure Cloud Access to eliminate standing privileges  |
| `implementing-zero-trust-dns-with-nextdns` | Implement NextDNS as a zero trust DNS filtering layer with encrypted  |
| `implementing-zero-trust-for-saas-applications` | 'Implementing zero trust access controls for SaaS applications using  |
| `implementing-zero-trust-in-cloud` | 'This skill guides organizations through implementing zero trust architecture  |
| `implementing-zero-trust-network-access-with-zscaler` | Implement Zero Trust Network Access using Zscaler Private Access (ZPA)  |
| `implementing-zero-trust-network-access` | 'Implementing Zero Trust Network Access (ZTNA) in cloud environments  |
| `implementing-zero-trust-with-beyondcorp` | Deploy Google BeyondCorp Enterprise zero trust access controls using  |
| `implementing-zero-trust-with-hashicorp-boundary` | Implement HashiCorp Boundary for identity-aware zero trust infrastructure  |
| `integrating-dast-with-owasp-zap-in-pipeline` | 'This skill covers integrating OWASP ZAP (Zed Attack Proxy) for Dynamic  |
| `integrating-sast-into-github-actions-pipeline` | 'This skill covers integrating Static Application Security Testing (SAST)  |
| `intercepting-mobile-traffic-with-burpsuite` | 'Intercepts and analyzes HTTP/HTTPS traffic from mobile applications  |
| `investigating-insider-threat-indicators` | 'Investigates insider threat indicators including data exfiltration attempts,  |
| `investigating-phishing-email-incident` | 'Investigates phishing email incidents from initial user report through  |
| `investigating-ransomware-attack-artifacts` | Identify, collect, and analyze ransomware attack artifacts to determine  |
| `managing-cloud-identity-with-okta` | 'This skill covers implementing Okta as a centralized identity provider  |
| `managing-intelligence-lifecycle` | 'Manages the end-to-end cyber threat intelligence lifecycle from planning  |
| `managing-third-party-vendor-risk` | >-  |
| `mapping-attack-paths-with-bloodhound-ce` | Collect Active Directory data with SharpHound and Entra ID data with AzureHound, ingest into BloodHound Community Editio |
| `mapping-mitre-attack-techniques` | 'Maps observed adversary behaviors, security alerts, and detection rules  |
| `migrating-to-post-quantum-cryptography` | Inventory cryptography, deploy hybrid X25519 and ML-KEM, and prioritize harvest-now-decrypt-later data.  |
| `modeling-threats-with-opencti` | Model threat actors, intrusion sets, campaigns, and TTPs as a STIX 2.1 knowledge graph in OpenCTI (Filigran) using the p |
| `monitoring-darkweb-sources` | 'Monitors dark web forums, marketplaces, paste sites, and ransomware  |
| `monitoring-scada-modbus-traffic-anomalies` | 'Monitors Modbus TCP traffic on SCADA and ICS networks to detect anomalous  |
| `moving-laterally-with-netexec` | Use NetExec for SMB, WinRM, LDAP, and MSSQL enumeration, password spraying,  |
| `operating-havoc-c2` | Deploy a Havoc team server with Yaotl profiles, generate evasive Demon agents with indirect syscalls and sleep obfuscati |
| `operating-sliver-c2` | Stand up a Sliver C2 server and listeners, generate cross-platform implants and beacons, and run post-exploitation, pivo |
| `operationalizing-misp-threat-feeds` | Run MISP, curate feeds, and auto-generate detections for Wazuh, Sigma, and Suricata.  |
| `orchestrating-llm-attacks-with-pyrit` | Build multi-turn, Crescendo, and Tree-of-Attacks-with-Pruning (TAP) automated attack chains against conversational LLM a |
| `parsing-artifacts-with-eric-zimmerman-tools` | Parse registry, prefetch, shellbags, and MFT with EZ Tools and Timeline Explorer.  |
| `performing-access-recertification-with-saviynt` | Configure and execute access recertification campaigns in Saviynt Enterprise  |
| `performing-access-review-and-certification` | Conduct systematic access reviews and certifications to ensure users  |
| `performing-active-directory-bloodhound-analysis` | Use BloodHound and SharpHound to enumerate Active Directory relationships  |
| `performing-active-directory-compromise-investigation` | Investigate Active Directory compromise by analyzing authentication logs,  |
| `performing-active-directory-forest-trust-attack` | Enumerate and audit Active Directory forest trust relationships using  |
| `performing-active-directory-penetration-test` | Conduct a focused Active Directory penetration test to enumerate domain  |
| `performing-active-directory-vulnerability-assessment` | Assess Active Directory security posture using PingCastle, BloodHound,  |
| `performing-adversary-in-the-middle-phishing-detection` | Detect and respond to Adversary-in-the-Middle (AiTM) phishing attacks  |
| `performing-agentless-vulnerability-scanning` | Configure and execute agentless vulnerability scanning using network  |
| `performing-ai-driven-osint-correlation` | Use AI and LLM-based reasoning to correlate findings across multiple  |
| `performing-alert-triage-with-elastic-siem` | Perform systematic alert triage in Elastic Security SIEM to rapidly classify,  |
| `performing-android-app-static-analysis-with-mobsf` | 'Performs automated static analysis of Android applications using Mobile  |
| `performing-api-fuzzing-with-restler` | 'Uses Microsoft RESTler to perform stateful REST API fuzzing by automatically  |
| `performing-api-inventory-and-discovery` | 'Performs API inventory and discovery to identify all API endpoints in  |
| `performing-api-rate-limiting-bypass` | 'Tests API rate limiting implementations for bypass vulnerabilities by  |
| `performing-api-security-testing-with-postman` | 'Uses Postman to perform structured API security testing by building  |
| `performing-arp-spoofing-attack-simulation` | 'Simulates ARP spoofing attacks in authorized lab or pentest environments  |
| `performing-asset-criticality-scoring-for-vulns` | Develop and apply a multi-factor asset criticality scoring model to weight  |
| `performing-authenticated-scan-with-openvas` | Configure and execute authenticated vulnerability scans using OpenVAS/Greenbone  |
| `performing-authenticated-vulnerability-scan` | Authenticated (credentialed) vulnerability scanning uses valid system  |
| `performing-automated-malware-analysis-with-cape` | Deploy and operate CAPEv2 sandbox for automated malware analysis with  |
| `performing-aws-account-enumeration-with-scout-suite` | Perform comprehensive security posture assessment of AWS accounts using  |
| `performing-aws-privilege-escalation-assessment` | 'Performing authorized privilege escalation assessments in AWS environments  |
| `performing-bandwidth-throttling-attack-simulation` | 'Simulates bandwidth throttling and network degradation attacks using  |
| `performing-binary-exploitation-analysis` | 'Analyze binary exploitation techniques including buffer overflows and  |
| `performing-blind-ssrf-exploitation` | Detect and exploit blind Server-Side Request Forgery vulnerabilities  |
| `performing-bluetooth-security-assessment` | Assess Bluetooth Low Energy device security by scanning, enumerating  |
| `performing-brand-monitoring-for-impersonation` | Monitor for brand impersonation attacks across domains, social media,  |
| `performing-clickjacking-attack-test` | Testing web applications for clickjacking vulnerabilities by assessing  |
| `performing-cloud-asset-inventory-with-cartography` | Perform comprehensive cloud asset inventory and relationship mapping  |
| `performing-cloud-forensics-investigation` | Conduct forensic investigations in cloud environments by collecting and  |
| `performing-cloud-forensics-with-aws-cloudtrail` | Perform forensic investigation of AWS environments using CloudTrail logs  |
| `performing-cloud-incident-containment-procedures` | Execute cloud-native incident containment across AWS, Azure, and GCP  |
| `performing-cloud-log-forensics-with-athena` | 'Uses AWS Athena to query CloudTrail, VPC Flow Logs, S3 access logs,  |
| `performing-cloud-native-forensics-with-falco` | 'Uses Falco YAML rules for runtime threat detection in containers and  |
| `performing-cloud-native-threat-hunting-with-aws-detective` | Hunt for threats in AWS environments using Detective behavior graphs,  |
| `performing-cloud-penetration-testing-with-pacu` | 'Performing authorized AWS penetration testing using Pacu, the open-source  |
| `performing-cloud-storage-forensic-acquisition` | Perform forensic acquisition and analysis of cloud storage services including  |
| `performing-container-escape-detection` | 'Detects container escape attempts by analyzing namespace configurations,  |
| `performing-container-image-hardening` | 'This skill covers hardening container images by minimizing attack surface,  |
| `performing-container-security-scanning-with-trivy` | Scan container images, filesystems, and Kubernetes manifests for vulnerabilities,  |
| `performing-content-security-policy-bypass` | Analyze and bypass Content Security Policy implementations to achieve  |
| `performing-credential-access-with-lazagne` | Extract stored credentials from compromised endpoints using the LaZagne  |
| `performing-cryptographic-audit-of-application` | A cryptographic audit systematically reviews an application's use of  |
| `performing-csrf-attack-simulation` | Testing web applications for Cross-Site Request Forgery vulnerabilities  |
| `performing-cve-prioritization-with-kev-catalog` | Leverage the CISA Known Exploited Vulnerabilities catalog alongside EPSS  |
| `performing-dark-web-monitoring-for-threats` | Dark web monitoring involves systematically scanning Tor hidden services,  |
| `performing-deception-technology-deployment` | 'Deploys deception technology including honeypots, honeytokens, and decoy  |
| `performing-directory-traversal-testing` | Testing web applications for path traversal vulnerabilities that allow  |
| `performing-disk-forensics-investigation` | 'Conducts disk forensics investigations using forensic imaging, file  |
| `performing-dmarc-policy-enforcement-rollout` | Execute a phased DMARC rollout from p=none monitoring through p=quarantine  |
| `performing-dns-enumeration-and-zone-transfer` | 'Enumerates DNS records, attempts zone transfers, brute-forces subdomains,  |
| `performing-dns-tunneling-detection` | 'Detects DNS tunneling by computing Shannon entropy of DNS query names,  |
| `performing-docker-bench-security-assessment` | Docker Bench for Security is an open-source script that checks dozens  |
| `performing-dynamic-analysis-of-android-app` | 'Performs runtime dynamic analysis of Android applications using Frida,  |
| `performing-dynamic-analysis-with-any-run` | 'Performs interactive dynamic malware analysis using the ANY.RUN cloud  |
| `performing-endpoint-forensics-investigation` | 'Performs digital forensics investigation on compromised endpoints including  |
| `performing-endpoint-vulnerability-remediation` | 'Performs vulnerability remediation on endpoints by prioritizing CVEs  |
| `performing-entitlement-review-with-sailpoint-iiq` | 'Performs entitlement review and access certification campaigns using  |
| `performing-external-network-penetration-test` | Conduct a comprehensive external network penetration test to identify  |
| `performing-false-positive-reduction-in-siem` | Perform systematic SIEM false positive reduction through rule tuning,  |
| `performing-file-carving-with-foremost` | Recover files from disk images and unallocated space using Foremost's  |
| `performing-firmware-extraction-with-binwalk` | 'Performs firmware image extraction and analysis using binwalk to identify  |
| `performing-firmware-malware-analysis` | 'Analyzes firmware images for embedded malware, backdoors, and unauthorized  |
| `performing-fuzzing-with-aflplusplus` | 'Perform coverage-guided fuzzing of compiled binaries using AFL++ (American  |
| `performing-gcp-penetration-testing-with-gcpbucketbrute` | Perform GCP security testing using GCPBucketBrute for storage bucket  |
| `performing-gcp-security-assessment-with-forseti` | 'Performing comprehensive security assessments of Google Cloud Platform  |
| `performing-graphql-depth-limit-attack` | Execute and test GraphQL depth limit attacks using deeply nested recursive  |
| `performing-graphql-introspection-attack` | 'Performs GraphQL introspection attacks to extract the full API schema  |
| `performing-graphql-security-assessment` | Assessing GraphQL API endpoints for introspection leaks, injection attacks,  |
| `performing-hardware-security-module-integration` | Integrate Hardware Security Modules (HSMs) using PKCS#11 interface for  |
| `performing-hash-cracking-with-hashcat` | Hash cracking is an essential skill for penetration testers and security  |
| `performing-http-parameter-pollution-attack` | Execute HTTP Parameter Pollution attacks to bypass input validation,  |
| `performing-ics-asset-discovery-with-claroty` | 'Perform comprehensive ICS/OT asset discovery using Claroty xDome platform,  |
| `performing-indicator-lifecycle-management` | Indicator lifecycle management tracks IOCs from initial discovery through  |
| `performing-initial-access-with-evilginx3` | Perform authorized initial access using EvilGinx3 adversary-in-the-middle  |
| `performing-insider-threat-investigation` | 'Investigates insider threat incidents involving employees, contractors,  |
| `performing-ioc-enrichment-automation` | 'Automates Indicator of Compromise (IOC) enrichment by orchestrating  |
| `performing-ios-app-security-assessment` | 'Performs comprehensive iOS application security assessments using Frida  |
| `performing-iot-security-assessment` | 'Performs comprehensive security assessments of IoT devices and their  |
| `performing-ip-reputation-analysis-with-shodan` | Analyze IP address reputation using the Shodan API to identify open ports,  |
| `performing-jwt-none-algorithm-attack` | Execute and test the JWT none algorithm attack to bypass signature verification  |
| `performing-kerberoasting-attack` | Kerberoasting is a post-exploitation technique that targets service accounts  |
| `performing-kubernetes-cis-benchmark-with-kube-bench` | Audit Kubernetes cluster security posture against CIS benchmarks using  |
| `performing-kubernetes-etcd-security-assessment` | Assess the security posture of Kubernetes etcd clusters by evaluating  |
| `performing-kubernetes-penetration-testing` | Kubernetes penetration testing systematically evaluates cluster security  |
| `performing-lateral-movement-detection` | 'Detects lateral movement techniques including Pass-the-Hash, PsExec,  |
| `performing-lateral-movement-with-wmiexec` | Perform lateral movement across Windows networks using WMI-based remote  |
| `performing-linux-log-forensics-investigation` | Perform forensic investigation of Linux system logs including syslog,  |
| `performing-log-analysis-for-forensic-investigation` | Collect, parse, and correlate system, application, and security logs  |
| `performing-log-source-onboarding-in-siem` | Perform structured log source onboarding into SIEM platforms by configuring  |
| `performing-malware-hash-enrichment-with-virustotal` | Enrich malware file hashes using the VirusTotal API to retrieve detection  |
| `performing-malware-ioc-extraction` | Malware IOC extraction is the process of analyzing malicious software  |
| `performing-malware-persistence-investigation` | Systematically investigate all persistence mechanisms on Windows and  |
| `performing-malware-triage-with-yara` | 'Performs rapid malware triage and classification using YARA rules to  |
| `performing-memory-forensics-with-volatility3-plugins` | Analyze memory dumps using Volatility3 plugins to detect injected code,  |
| `performing-memory-forensics-with-volatility3` | Analyze volatile memory dumps using Volatility 3 to extract running processes,  |
| `performing-mobile-app-certificate-pinning-bypass` | 'Bypasses SSL/TLS certificate pinning implementations in Android and  |
| `performing-mobile-device-forensics-with-cellebrite` | Acquire and analyze mobile device data using Cellebrite UFED and open-source  |
| `performing-network-forensics-with-wireshark` | Capture and analyze network traffic using Wireshark and tshark to reconstruct  |
| `performing-network-packet-capture-analysis` | Perform forensic analysis of network packet captures (PCAP/PCAPNG) using  |
| `performing-network-traffic-analysis-with-tshark` | Automate network traffic analysis using tshark and pyshark for protocol  |
| `performing-network-traffic-analysis-with-zeek` | Deploy Zeek network security monitor to capture, parse, and analyze network  |
| `performing-nist-csf-maturity-assessment` | The NIST Cybersecurity Framework (CSF) 2.0, released in February 2024,  |
| `performing-oauth-scope-minimization-review` | 'Performs OAuth 2.0 scope minimization review to identify over-permissioned  |
| `performing-oil-gas-cybersecurity-assessment` | 'This skill covers conducting cybersecurity assessments specific to oil  |
| `performing-open-source-intelligence-gathering` | Open Source Intelligence (OSINT) gathering is the first active phase  |
| `performing-osint-with-spiderfoot` | Automate OSINT collection using SpiderFoot REST API and CLI for target  |
| `performing-ot-network-security-assessment` | 'This skill covers conducting comprehensive security assessments of Operational  |
| `performing-ot-vulnerability-assessment-with-claroty` | 'This skill covers performing vulnerability assessments in OT environments  |
| `performing-ot-vulnerability-scanning-safely` | 'Perform vulnerability scanning in OT/ICS environments safely using passive  |
| `performing-packet-injection-attack` | 'Crafts and injects custom network packets using Scapy, hping3, and Nemesis  |
| `performing-paste-site-monitoring-for-credentials` | Monitor paste sites like Pastebin and GitHub Gists for leaked credentials,  |
| `performing-phishing-simulation-with-gophish` | GoPhish is an open-source phishing simulation framework used by security  |
| `performing-physical-intrusion-assessment` | Conduct authorized physical penetration testing using tailgating, badge  |
| `performing-plc-firmware-security-analysis` | 'This skill covers analyzing Programmable Logic Controller (PLC) firmware  |
| `performing-post-quantum-cryptography-migration` | 'Assesses organizational readiness for post-quantum cryptography migration  |
| `performing-power-grid-cybersecurity-assessment` | 'This skill covers conducting cybersecurity assessments of electric power  |
| `performing-privacy-impact-assessment` | 'Automates the Privacy Impact Assessment (PIA) workflow including data  |
| `performing-privilege-escalation-assessment` | 'Performs privilege escalation assessments on compromised Linux and Windows  |
| `performing-privilege-escalation-on-linux` | Linux privilege escalation involves elevating from a low-privilege user  |
| `performing-privileged-account-access-review` | Conduct systematic reviews of privileged accounts to validate access  |
| `performing-privileged-account-discovery` | Discover and inventory all privileged accounts across enterprise infrastructure  |
| `performing-purple-team-atomic-testing` | 'Executes Atomic Red Team tests mapped to MITRE ATT&CK techniques, performs  |
| `performing-purple-team-exercise` | 'Performs purple team exercises by coordinating red team adversary emulation  |
| `performing-ransomware-response` | 'Executes a structured ransomware incident response from initial detection  |
| `performing-ransomware-tabletop-exercise` | 'Plans and facilitates tabletop exercises simulating ransomware incidents  |
| `performing-red-team-phishing-with-gophish` | Automate GoPhish phishing simulation campaigns using the Python gophish  |
| `performing-red-team-with-covenant` | Conduct red team operations using the Covenant C2 framework for authorized  |
| `performing-s7comm-protocol-security-analysis` | 'Perform security analysis of Siemens S7comm and S7CommPlus protocols  |
| `performing-sca-dependency-scanning-with-snyk` | 'This skill covers implementing Software Composition Analysis (SCA) using  |
| `performing-scada-hmi-security-assessment` | 'Perform security assessments of SCADA Human-Machine Interface (HMI)  |
| `performing-second-order-sql-injection` | Detect and exploit second-order SQL injection vulnerabilities where malicious  |
| `performing-security-headers-audit` | Auditing HTTP security headers including CSP, HSTS, X-Frame-Options,  |
| `performing-serverless-function-security-review` | 'Performing security reviews of serverless functions across AWS Lambda,  |
| `performing-service-account-audit` | Audit service accounts across enterprise infrastructure to identify orphaned,  |
| `performing-service-account-credential-rotation` | Automate credential rotation for service accounts across Active Directory,  |
| `performing-soap-web-service-security-testing` | Perform security testing of SOAP web services by analyzing WSDL definitions  |
| `performing-soc-tabletop-exercise` | 'Performs tabletop exercises for SOC teams simulating security incidents  |
| `performing-soc2-type2-audit-preparation` | 'Automates SOC 2 Type II audit preparation including gap assessment against  |
| `performing-sqlite-database-forensics` | Perform forensic analysis of SQLite databases to recover deleted records  |
| `performing-ssl-certificate-lifecycle-management` | SSL/TLS certificate lifecycle management encompasses the full process  |
| `performing-ssl-stripping-attack` | 'Simulates SSL stripping attacks using sslstrip, Bettercap, and mitmproxy  |
| `performing-ssl-tls-inspection-configuration` | Configure SSL/TLS inspection on network security devices to decrypt,  |
| `performing-ssl-tls-security-assessment` | Assess SSL/TLS server configurations using the sslyze Python library  |
| `performing-ssrf-vulnerability-exploitation` | Test for Server-Side Request Forgery vulnerabilities by probing cloud  |
| `performing-static-malware-analysis-with-pe-studio` | 'Performs static analysis of Windows PE (Portable Executable) malware  |
| `performing-steganography-detection` | Detect and extract hidden data embedded in images, audio, and other media  |
| `performing-subdomain-enumeration-with-subfinder` | Enumerate subdomains of target domains using ProjectDiscovery's Subfinder  |
| `performing-supply-chain-attack-simulation` | Simulate and detect software supply chain attacks including typosquatting  |
| `performing-thick-client-application-penetration-test` | Conduct a thick client application penetration test to identify insecure  |
| `performing-threat-emulation-with-atomic-red-team` | 'Executes Atomic Red Team tests for MITRE ATT&CK technique validation  |
| `performing-threat-hunting-with-elastic-siem` | 'Performs proactive threat hunting in Elastic Security SIEM using KQL/EQL  |
| `performing-threat-hunting-with-yara-rules` | 'Use YARA pattern-matching rules to hunt for malware, suspicious files,  |
| `performing-threat-intelligence-sharing-with-misp` | Use PyMISP to create, enrich, and share threat intelligence events on  |
| `performing-threat-landscape-assessment-for-sector` | Conduct a sector-specific threat landscape assessment by analyzing threat  |
| `performing-threat-modeling-with-owasp-threat-dragon` | Use OWASP Threat Dragon to create data flow diagrams, identify threats  |
| `performing-timeline-reconstruction-with-plaso` | Build comprehensive forensic super-timelines using Plaso (log2timeline)  |
| `performing-user-behavior-analytics` | 'Performs User and Entity Behavior Analytics (UEBA) to detect anomalous  |
| `performing-vlan-hopping-attack` | 'Simulates VLAN hopping attacks using switch spoofing and double tagging  |
| `performing-vulnerability-scanning-with-nessus` | 'Performs authenticated and unauthenticated vulnerability scanning using  |
| `performing-web-application-firewall-bypass` | Bypass Web Application Firewall protections using encoding techniques,  |
| `performing-web-application-penetration-test` | 'Performs systematic security testing of web applications following the  |
| `performing-web-application-scanning-with-nikto` | Nikto is an open-source web server and web application scanner that tests  |
| `performing-web-application-vulnerability-triage` | Triage web application vulnerability findings from DAST/SAST scanners  |
| `performing-web-cache-deception-attack` | Execute web cache deception attacks by exploiting path normalization  |
| `performing-web-cache-poisoning-attack` | Exploiting web cache mechanisms to serve malicious content to other users  |
| `performing-wifi-password-cracking-with-aircrack` | 'Captures WPA/WPA2 handshakes and performs offline password cracking  |
| `performing-windows-artifact-analysis-with-eric-zimmerman-tools` | Perform comprehensive Windows forensic artifact analysis using Eric Zimmerman's  |
| `performing-wireless-network-penetration-test` | Execute a wireless network penetration test to assess WiFi security by  |
| `performing-wireless-security-assessment-with-kismet` | Conduct wireless network security assessments using Kismet to detect  |
| `performing-yara-rule-development-for-detection` | Develop precise YARA rules for malware detection by identifying unique  |
| `post-exploiting-microsoft-graph-with-graphrunner` | Perform recon, persistence, privilege escalation, and data search via the Microsoft Graph API using GraphRunner.  |
| `prioritizing-vulnerabilities-with-cvss-scoring` | The Common Vulnerability Scoring System (CVSS) is the industry standard  |
| `processing-stix-taxii-feeds` | 'Processes STIX 2.1 threat intelligence bundles delivered via TAXII 2.1  |
| `profiling-threat-actor-groups` | 'Develops comprehensive threat actor profiles for APT groups, criminal  |
| `recovering-deleted-files-with-photorec` | Recover deleted files from disk images and storage media using PhotoRec's  |
| `recovering-from-ransomware-attack` | 'Executes structured recovery from a ransomware incident following NIST  |
| `red-teaming-llms-with-garak` | Run NVIDIA garak probe suites against an LLM endpoint to test for jailbreaks, prompt injection, data leakage, and toxic  |
| `relaying-ntlm-for-adcs-esc8` | Run ntlmrelayx into ADCS web enrollment to obtain a domain controller certificate via ESC8.  |
| `remediating-s3-bucket-misconfiguration` | 'This skill provides step-by-step procedures for identifying and remediating  |
| `reverse-engineering-android-malware-with-jadx` | 'Reverse engineers malicious Android APK files using JADX decompiler  |
| `reverse-engineering-dotnet-malware-with-dnspy` | 'Reverse engineers .NET malware using dnSpy decompiler and debugger to  |
| `reverse-engineering-ios-app-with-frida` | 'Reverse engineers iOS applications using Frida dynamic instrumentation  |
| `reverse-engineering-malware-with-ghidra` | 'Reverse engineers malware binaries using NSA''s Ghidra disassembler  |
| `reverse-engineering-ransomware-encryption-routine` | Reverse engineer ransomware encryption routines to identify cryptographic  |
| `reverse-engineering-rust-malware` | Reverse engineer Rust-compiled malware using IDA Pro and Ghidra with  |
| `scanning-container-images-with-grype` | Scan container images for known vulnerabilities using Anchore Grype with  |
| `scanning-containers-with-trivy-in-cicd` | 'This skill covers integrating Aqua Security''s Trivy scanner into CI/CD  |
| `scanning-docker-images-with-trivy` | Trivy is a comprehensive open-source vulnerability scanner by Aqua Security  |
| `scanning-iac-and-images-with-trivy` | Scan container images, IaC, and SBOMs for vulnerabilities and misconfigurations in CI/CD with Trivy.  |
| `scanning-infrastructure-with-nessus` | Tenable Nessus is the industry-leading vulnerability scanner used to  |
| `scanning-kubernetes-manifests-with-kubesec` | Perform security risk analysis on Kubernetes resource manifests using  |
| `scanning-network-with-nmap-advanced` | 'Performs advanced network reconnaissance using Nmap''s scripting engine,  |
| `securing-agentic-ai-tool-invocation` | Apply least-privilege tool allowlisting, identity binding, and human-in-the-loop controls for agent tool calls.  |
| `securing-api-gateway-with-aws-waf` | 'Securing API Gateway endpoints with AWS WAF by configuring managed rule  |
| `securing-aws-iam-permissions` | 'This skill guides practitioners through hardening AWS Identity and Access  |
| `securing-aws-lambda-execution-roles` | 'Securing AWS Lambda execution roles by implementing least-privilege  |
| `securing-azure-with-microsoft-defender` | 'This skill instructs security practitioners on deploying Microsoft Defender  |
| `securing-container-registry-images` | 'Securing container registry images by implementing vulnerability scanning  |
| `securing-container-registry-with-harbor` | Harbor is an open-source container registry that provides security features  |
| `securing-github-actions-workflows` | 'This skill covers hardening GitHub Actions workflows against supply  |
| `securing-helm-chart-deployments` | Secure Helm chart deployments by validating chart integrity, scanning  |
| `securing-historian-server-in-ot-environment` | 'This skill covers hardening and securing process historian servers (OSIsoft  |
| `securing-kubernetes-on-cloud` | 'This skill covers hardening managed Kubernetes clusters on EKS, AKS,  |
| `securing-remote-access-to-ot-environment` | 'This skill covers implementing secure remote access to OT/ICS environments  |
| `securing-serverless-functions` | 'This skill covers security hardening for serverless compute platforms  |
| `testing-android-intents-for-vulnerabilities` | 'Tests Android inter-process communication (IPC) through intents for  |
| `testing-api-authentication-weaknesses` | 'Tests API authentication mechanisms for weaknesses including broken  |
| `testing-api-for-broken-object-level-authorization` | 'Tests REST and GraphQL APIs for Broken Object Level Authorization (BOLA/IDOR)  |
| `testing-api-for-mass-assignment-vulnerability` | 'Tests APIs for mass assignment (auto-binding) vulnerabilities where  |
| `testing-api-security-with-owasp-top-10` | Systematically assessing REST and GraphQL API endpoints against the OWASP  |
| `testing-cors-misconfiguration` | Identifying and exploiting Cross-Origin Resource Sharing misconfigurations  |
| `testing-for-broken-access-control` | Systematically testing web applications for broken access control vulnerabilities  |
| `testing-for-business-logic-vulnerabilities` | Identifying flaws in application business logic that allow price manipulation,  |
| `testing-for-email-header-injection` | Test web application email functionality for SMTP header injection vulnerabilities  |
| `testing-for-host-header-injection` | Test web applications for HTTP Host header injection vulnerabilities  |
| `testing-for-json-web-token-vulnerabilities` | Test JWT implementations for critical vulnerabilities including algorithm  |
| `testing-for-open-redirect-vulnerabilities` | Identify and test open redirect vulnerabilities in web applications by  |
| `testing-for-sensitive-data-exposure` | Identifying sensitive data exposure vulnerabilities including API key  |
| `testing-for-system-prompt-leakage` | Extract and defend system prompts plus embedded secrets and routing logic.  |
| `testing-for-xml-injection-vulnerabilities` | Test web applications for XML injection vulnerabilities including XXE,  |
| `testing-for-xss-vulnerabilities-with-burpsuite` | Identifying and validating cross-site scripting vulnerabilities using  |
| `testing-for-xss-vulnerabilities` | 'Tests web applications for Cross-Site Scripting (XSS) vulnerabilities  |
| `testing-for-xxe-injection-vulnerabilities` | Discovering and exploiting XML External Entity injection vulnerabilities  |
| `testing-jwt-token-security` | Assessing JSON Web Token implementations for cryptographic weaknesses,  |
| `testing-mobile-api-authentication` | 'Tests authentication and authorization mechanisms in mobile application  |
| `testing-oauth2-implementation-flaws` | 'Tests OAuth 2.0 and OpenID Connect implementations for security flaws  |
| `testing-prompt-injection-in-rag-pipelines` | Probe RAG applications for prompt injection via poisoned retrieved context and embedding manipulation.  |
| `testing-ransomware-recovery-procedures` | Test and validate ransomware recovery procedures including backup restore  |
| `testing-websocket-api-security` | 'Tests WebSocket API implementations for security vulnerabilities including  |
| `tracking-threat-actor-infrastructure` | Threat actor infrastructure tracking involves monitoring and mapping  |
| `triaging-security-alerts-in-splunk` | 'Triages security alerts in Splunk Enterprise Security by classifying  |
| `triaging-security-incident-with-ir-playbook` | Classify and prioritize security incidents using structured IR playbooks  |
| `triaging-security-incident` | 'Performs initial triage of security incidents to determine severity,  |
| `triaging-vulnerabilities-with-ssvc-framework` | Triage and prioritize vulnerabilities using CISA's Stakeholder-Specific  |
| `triaging-windows-with-kape` | Run targeted forensic artifact collection and module parsing with KAPE.  |
| `validating-backup-integrity-for-recovery` | Validate backup integrity through cryptographic hash verification, automated  |
| `validating-tpm-measured-boot-attestation` | Verify TPM PCRs and measured-boot and remote-attestation integrity.  |
| `verifying-build-provenance-with-slsa-sigstore` | Verify signed artifacts and SLSA build provenance with Sigstore cosign and slsa-verifier, enforce keyless OIDC identity, |

## caveman (6)

| name | description |
|---|---|
| `caveman-commit` | >  |
| `caveman-compress` | >  |
| `caveman-help` | >  |
| `caveman-review` | >  |
| `caveman` | >  |
| `compress` | >  |

## claude-plugins-official (69)

| name | description |
|---|---|
| `access` | Manage Discord channel access — approve pairings, edit allowlists, set DM/group policy. Use when the user asks to pair,  |
| `agent-development` | This skill should be used when the user asks to "create an agent", "add an agent", "write a subagent", "agent frontmatte |
| `ai-gateway` | Vercel AI Gateway expert guidance. Use when configuring model routing, provider failover, cost tracking, or managing mul |
| `ai-sdk` | Vercel AI SDK expert guidance. Use when building AI-powered features — chat interfaces, text generation, structured outp |
| `auth` | Authentication integration guidance — Clerk (native Vercel Marketplace), Descope, and Auth0 setup for Next.js applicatio |
| `bootstrap` | Project bootstrapping orchestrator for repos that depend on Vercel-linked resources (databases, auth, and managed integr |
| `build-mcp-app` | This skill should be used when the user wants to build an "MCP app", add "interactive UI" or "widgets" to an MCP server, |
| `build-mcp-server` | This skill should be used when the user asks to "build an MCP server", "create an MCP", "make an MCP integration", "wrap |
| `build-mcpb` | This skill should be used when the user wants to "package an MCP server", "bundle an MCP", "make an MCPB", "ship a local |
| `cardputer-buddy` | Iterate on the Cardputer-Adv MicroPython app bundle (Claude Buddy, Snake, Hello) after the device is already provisioned |
| `chat-sdk` | Vercel Chat SDK expert guidance. Use when building multi-platform chat bots — Slack, Telegram, Microsoft Teams, Discord, |
| `claude-automation-recommender` | Analyze a codebase and recommend Claude Code automations (hooks, subagents, skills, plugins, MCP servers). Use when user |
| `claude-md-improver` | Audit and improve CLAUDE.md files in repositories. Use when user asks to check, audit, update, improve, or fix CLAUDE.md |
| `command-development` | This skill should be used when the user asks to "create a slash command", "add a command", "write a custom command", "de |
| `configure` | Set up the Discord channel — save the bot token and review access policy. Use when the user pastes a Discord bot token,  |
| `deployments-cicd` | Vercel deployment and CI/CD expert guidance. Use when deploying, promoting, rolling back, inspecting deployments, buildi |
| `env-vars` | Vercel environment variable expert guidance. Use when working with .env files, vercel env commands, OIDC tokens, or mana |
| `example-command` | An example user-invoked skill that demonstrates frontmatter options and the skills/<name>/SKILL.md layout  |
| `example-skill` | This skill should be used when the user asks to "demonstrate skills", "show skill format", "create a skill template", or |
| `figma-code-connect` | Creates and maintains Figma Code Connect template files that map Figma components to code snippets. Use when the user me |
| `figma-create-new-file` | "**MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `create_new_file` tool call. NEVER call `create_ne |
| `figma-design-to-code` | "Use this skill when implementing a Figma design as code (design → code) — the read-FROM-Figma direction. Triggers: 'imp |
| `figma-generate-design` | "Use this skill alongside figma-use when the task involves translating an application page, view, or multi-section layou |
| `figma-generate-diagram` | "MANDATORY prerequisite — load this skill BEFORE every `generate_diagram` tool call. NEVER call `generate_diagram` direc |
| `figma-generate-library` | "Build or update a professional-grade design system in Figma from a codebase. Use when the user wants to create variable |
| `figma-implement-motion` | Translates Figma motion and animations into production-ready application code. Use when implementing animation/motion fr |
| `figma-swiftui` | "SwiftUI ↔ Figma translation. Use whenever the user mentions Swift, SwiftUI, iOS, iPhone, or iPad — in EITHER direction  |
| `figma-use-figjam` | "This skill helps agents use Figma's use_figma MCP tool in the FigJam context. Can be used alongside figma-use which has |
| `figma-use-motion` | "Motion / animation context for the `use_figma` MCP tool — animating Figma nodes via manual keyframes, animation styles, |
| `figma-use-slides` | "This skill helps agents use Figma's use_figma MCP tool in the Slides context. Can be used alongside figma-use which has |
| `figma-use` | "**MANDATORY prerequisite** — you MUST invoke this skill BEFORE every `use_figma` tool call. NEVER call `use_figma` dire |
| `frontend-design` | Guidance for distinctive, intentional visual design when building new UI or reshaping an existing one. Helps with aesthe |
| `generate-project-plan` | "Generate a FigJam project plan board from a PRD plus codebase context. Interactive flow: research → propose sections →  |
| `hook-development` | This skill should be used when the user asks to "create a hook", "add a PreToolUse/PostToolUse/Stop hook", "validate too |
| `knowledge-update` | Corrects outdated LLM knowledge about the Vercel platform and introduces new products. Injected at session start.  |
| `m5-onboard` | End-to-end onboarding for a freshly-plugged-in M5Stack ESP32 device (Cardputer, Cardputer-Adv, Core, CoreS3, Stick) — de |
| `marketplace` | Vercel Marketplace expert guidance — discovering, installing, and building integrations, auto-provisioned environment va |
| `math-olympiad` |   |
| `mcp-integration` | This skill should be used when the user asks to "add MCP server", "integrate MCP", "configure MCP in plugin", "use .mcp. |
| `microfrontends` | Guide for building, configuring, and deploying microfrontends on Vercel. Use this skill when the user mentions microfron |
| `next-best-practices` | Next.js best practices - file conventions, RSC boundaries, data patterns, async APIs, metadata, error handling, route ha |
| `next-cache-components` | Next.js 16 Cache Components guidance — PPR, use cache directive, cacheLife, cacheTag, updateTag, and migration from unst |
| `next-forge` | next-forge expert guidance — production-grade Turborepo monorepo SaaS starter by Vercel. Use when working in a next-forg |
| `next-upgrade` | Upgrade Next.js to the latest version following official migration guides and codemods. Use when upgrading Next.js versi |
| `nextjs` | Next.js App Router expert guidance. Use when building, debugging, or architecting Next.js applications — routing, Server |
| `playground` | Creates interactive HTML playgrounds — self-contained single-file explorers that let users configure something visually  |
| `plugin-settings` | This skill should be used when the user asks about "plugin settings", "store plugin configuration", "user-configurable p |
| `plugin-structure` | This skill should be used when the user asks to "create a plugin", "scaffold a plugin", "understand plugin structure", " |
| `project-artifact` | Generate and publish a project status artifact — an opinionated, tabbed status page for a project too big for one update |
| `react-best-practices` | React best-practices reviewer for TSX files. Triggers after editing multiple TSX components to run a condensed quality c |
| `receipts` | Generate a personal Claude Code usage & impact report ("receipts") from this machine's local session transcripts — for j |
| `routing-middleware` | Vercel Routing Middleware guidance — request interception before cache, rewrites, redirects, personalization. Works with |
| `runtime-cache` | Vercel Runtime Cache API guidance — ephemeral per-region key-value cache with tag-based invalidation. Shared across Func |
| `session-report` | Generate an explorable HTML report of Claude Code session usage (tokens, cache, subagents, skills, expensive prompts) fr |
| `shadcn` | shadcn/ui expert guidance — CLI, component installation, composition patterns, custom registries, theming, Tailwind CSS  |
| `skill-creator` | Create new skills, modify and improve existing skills, and measure skill performance. Use when users want to create a sk |
| `skill-development` | This skill should be used when the user wants to "create a skill", "add a skill to plugin", "write a new skill", "improv |
| `turbopack` | Turbopack expert guidance. Use when configuring the Next.js bundler, optimizing HMR, debugging build issues, or understa |
| `vercel-agent` | Vercel Agent guidance — AI-powered code review, incident investigation, and SDK installation. Automates PR analysis and  |
| `vercel-cli` | Vercel CLI expert guidance. Use when deploying, managing environment variables, linking projects, viewing logs, querying |
| `vercel-firewall` | Vercel Firewall expert guidance — automatic DDoS mitigation, the Vercel WAF (custom rules, IP blocking, managed rulesets |
| `vercel-functions` | Vercel Functions expert guidance — Serverless Functions, Edge Functions, Fluid Compute, streaming, Cron Jobs, and runtim |
| `vercel-react-best-practices` | React and Next.js performance optimization guidelines from Vercel Engineering. This skill should be used when writing, r |
| `vercel-sandbox` | Vercel Sandbox guidance — ephemeral Firecracker microVMs for running untrusted code safely. Supports AI agents, code gen |
| `vercel-storage` | Vercel storage expert guidance — Blob, Edge Config, and Marketplace storage (Neon Postgres, Upstash Redis). Use when cho |
| `verification` | "Full-story verification — infers what the user is building, then verifies the complete flow end-to-end: browser → API → |
| `video-interaction-mapper` | >  |
| `workflow` | Vercel Workflow DevKit (WDK) expert guidance. Use when building durable workflows, long-running tasks, API routes or age |
| `writing-hookify-rules` | This skill should be used when the user asks to "create a hookify rule", "write a hook rule", "configure hookify", "add  |

## gtm-agents (240)

| name | description |
|---|---|
| `ab-testing` | Use when designing experiments for subject lines, offers, cadences, or  |
| `account-based-blueprint` | Framework for consolidating manufacturing account intelligence, buying  |
| `account-health-framework` | Use to score accounts, flag risks, and standardize remediation triggers.  |
| `account-tiering` | Use when defining ABM tiers, scoring logic, and coverage rules.  |
| `activation-map` | Use to link segments and insights to GTM plays, owners, and measurement  |
| `adoption-playbook` | Structured guide for designing and executing customer adoption programs.  |
| `advocacy-programs` | Use when designing and scaling reference, story, advisory, or community  |
| `advocacy-roster-system` | Scoring and governance framework for managing reference customers and  |
| `advocate-sourcing` | Use to identify, score, and prioritize customer advocates for programs.  |
| `api-style-guide` | Style and formatting rules for API/SDK documentation, samples, and tutorials.  |
| `asset-approval` | Use to manage co-marketing asset reviews with traceable evidence and  |
| `asset-tracking` | Use when managing asset metadata, dependencies, and delivery workflows  |
| `attribution-playbook` | Standard operating guide for campaign tagging, attribution models, and  |
| `attribution` | Use to define measurement, data sharing, and ROI reporting for joint  |
| `battlecard-library` | Template system for building, tagging, and distributing competitive battlecards.  |
| `battlecard-system` | Use to standardize competitive positioning, objection handling, and talk  |
| `board-readiness-kit` | Narrative and artifact system for preparing SaaS board/investor updates.  |
| `brand-governance-os` | Operating system for intake, approvals, QA, and training across brand  |
| `brand-governance` | Use to manage brand guidelines, approvals, and ongoing refresh cadence.  |
| `brand-guardrails` | Use to review voice, visual, legal, and partner requirements before publishing  |
| `brand-measurement-dashboard` | KPI framework and reporting system for tracking brand health, consistency,  |
| `brand-narrative-playbook` | Messaging and storytelling template that keeps positioning consistent  |
| `brand-voice-glossary` | Tone, diction, and phrasebook system for consistent writing + localization.  |
| `budget-optimization` | Use when reallocating spend across channels/ad sets or setting guardrails  |
| `cadence-design` | Use when spacing, sequencing, and pacing multi-touch email programs.  |
| `calendar-governance` | Use to enforce cadence rules, timezone coverage, and operational controls  |
| `call-analysis-framework` | Use to score calls, capture highlights, and convert insights into actions.  |
| `call-brief-framework` | Use to structure concise call briefs with objectives, agendas, and role  |
| `call-highlights` | Use to capture, tag, and distribute call clips for coaching and enablement  |
| `call-review-kit` | Use to facilitate structured call review sessions with agendas, scorecards,  |
| `campaign-architecture` | Use when structuring paid media campaigns/ad sets to balance testing,  |
| `campaign-planning` | Use when developing campaign strategy, briefs, KPIs, and workback schedules before execution.  |
| `capacity-modeling` | Use to model bookings targets vs headcount, ramp, and productivity assumptions.  |
| `case-studies` | Use when creating customer stories that prove ROI, highlight use cases, and equip sales with proof.  |
| `champion-engagement-system` | Framework for recruiting, activating, and rewarding community champions.  |
| `channel-integration` | Use when synchronizing messaging, timing, and measurement across multiple campaign channels.  |
| `channel-pacing-guardrails` | Guardrail framework for monitoring spend, efficiency, and CAC thresholds  |
| `channel-roadmap-kit` | Template system for building quarterly social channel roadmaps with KPIs  |
| `clinical-proof-library` | Repository blueprint for managing clinical studies, testimonials, and  |
| `closed-loop-community-playbook` | Processes for routing community insights/actions and communicating outcomes  |
| `closed-loop-playbook` | Governance system for routing VoC insights to owners and tracking follow-through.  |
| `co-branding` | Use to enforce visual, messaging, and legal standards across partner  |
| `co-marketing-governance` | Governance playbook for joint marketing programs, MDF, and performance  |
| `coaching-framework` | Use to structure competency rubrics, scoring guides, and coaching plan  |
| `cohort-analysis` | Standard method for slicing bookings, pipeline, and retention cohorts  |
| `cold-email-personalization` | >-  |
| `cold-outreach` | Master cold email, LinkedIn, and first-touch prospect outreach. Use when crafting outbound sequences, social touches, or |
| `community-advocacy-toolkit` | Playbook for activating current students, alumni, and partners as advocates.  |
| `community-engagement` | Use when planning programs, rituals, and response frameworks for owned  |
| `community-insight-taxonomy` | Tagging schema for classifying community signals by persona, journey,  |
| `community-kpi-dashboard` | Measurement system tracking engagement, health, and business impact of  |
| `community-ops` | Use to orchestrate workflows, tooling, and automation for community programs.  |
| `community-program-matrix` | Planning framework for mapping community programming across personas,  |
| `community-sentiment-dashboard` | Reporting template for tracking sentiment, risks, and advocacy signals  |
| `comp-mechanics` | Use to assemble rate tables, accelerator logic, and plan governance templates.  |
| `competitive-intel` | Use when researching, documenting, and sharing competitor insights with  |
| `compliance-briefing-kit` | Standardized template for campaign compliance intake, reviews, and approvals.  |
| `compliance-statement-library` | Repository pattern for pre-approved financial disclosures and claim language.  |
| `content-variants` | Use when planning, approving, and versioning personalized creative assets.  |
| `conversion-diagnostic-kit` | Structured approach for investigating funnel issues across e-commerce  |
| `creative-brief-framework` | Use to structure concise creative briefs with goals, audience, and guardrails.  |
| `creative-iteration-playbook` | Framework for briefing, testing, and scaling social creative variations.  |
| `creative-qa-checklist` | Use to verify creative assets meet brand, accessibility, and localization  |
| `creative-variants` | Use when developing hooks, visuals, and copy variations for paid campaigns  |
| `crisis-playbooks` | Use when incidents occur and you need pre-approved workflows, templates,  |
| `crm-hygiene` | Use to enforce stage definitions, next-step requirements, and data completeness  |
| `curriculum-alignment-kit` | Toolkit to map EdTech programs to academic standards, accreditation,  |
| `customer-feedback-taxonomy` | Standardized tagging schema for personas, lifecycle stages, drivers,  |
| `customer-insights` | Use when consolidating product usage, health, and sentiment signals for  |
| `customer-trust-dashboard` | Reporting framework for monitoring trust, sentiment, and regulator-facing  |
| `cxo-briefing-kit` | Use to package concise executive updates, decks, and decision logs for  |
| `dashboard-playbook` | Best-practice kit for BI dashboard layout, storytelling, and adoption.  |
| `data-contract-framework` | Operating model for defining, enforcing, and auditing BI data contracts.  |
| `data-governance` | Use when defining data contracts, consent policies, and monitoring for  |
| `data-sourcing` | Optimize provider selection, routing, and credit usage across 150+ enrichment sources for company/contact intelligence.  |
| `deal-desk` | Use to manage pricing, packaging, and approval workflows for renewal  |
| `deal-health-dashboard` | Reporting framework for executive visibility into manufacturing pursuits.  |
| `deal-quality-model` | Scoring system for opportunity hygiene, win likelihood, and inspection  |
| `deal-review` | Use to run structured opportunity inspections that align pipeline data  |
| `decision-trees` | Use when designing branching logic, eligibility rules, and fallback paths.  |
| `deliverability-ops` | Use when investigating inbox placement, reputation, and compliance signals  |
| `diagnostics` | Use for structured technical SEO audits, incident response, and validation.  |
| `discovery-calls` | Use when planning, running, or summarizing discovery calls to uncover pain, timeline, and authority.  |
| `distribution-analytics` | Use when planning channel distribution and measuring video performance.  |
| `distribution-checklist` | Use when planning multi-channel publishing, promotions, and measurement  |
| `doc-requirements-matrix` | Framework for capturing documentation requirements, scoring priority,  |
| `drip-campaigns` | Use when you need to map sequenced nurture flows with pacing, storytelling  |
| `editorial-calendar` | Use when structuring pillar calendars, approvals, and cadence governance.  |
| `editorial-ops` | Use when planning multi-channel editorial calendars, enforcing publishing cadences, and coordinating distribution workfl |
| `elasticity-lab` | Use to run pricing elasticity experiments with consistent assumptions  |
| `enablement-kit` | Use to plan rollout communications, trainings, and assets after pricing  |
| `engagement-analytics` | Use when measuring webinar funnel performance and diagnosing audience  |
| `enrollment-persona-playbook` | Persona + messaging framework for K-12, higher-ed, and workforce enrollment  |
| `escalation-framework` | Use to govern executive involvement, cross-functional response, and risk  |
| `escalation` | Use to define incident tiers, response protocols, and stakeholder communications.  |
| `event-briefs` | Use when documenting event objectives, requirements, and alignment across  |
| `exec-briefing-kit` | Template for packaging revenue analytics into concise exec/board narratives.  |
| `exec-briefing` | Use to craft concise executive updates, agendas, and follow-up logs for  |
| `exec-dashboard-blueprint` | Layout and storytelling guide for marketing analytics executive dashboards.  |
| `executive-briefing-kit` | Framework for packaging competitive updates into executive-ready narratives  |
| `executive-briefs` | Use to craft concise revenue updates for executives and boards.  |
| `executive-ebr-kit` | Template pack for executive business reviews with outcomes, risks, and  |
| `executive-kpi-briefings` | Template pack for summarizing BI insights for ELT/board stakeholders.  |
| `expansion-playbook` | Use to package upsell, cross-sell, and advocacy motions tied to customer  |
| `expansion-plays` | Use when planning adoption-to-expansion motions and cross-sell/upsell  |
| `experience-system-blueprint` | Documentation pattern for translating brand platforms into modular experience  |
| `experiment-design-kit` | Toolkit for structuring hypotheses, variants, guardrails, and measurement  |
| `field-playbooks` | Use when operationalizing regional/field events with consistent playbooks  |
| `financial-product-blueprint` | Template for packaging financial products with pricing, underwriting,  |
| `firmographic-analysis` | Use when interpreting company-level enrichment data to segment accounts, spot buying triggers, and tailor outreach.  |
| `forecast-discipline` | Use to drive consistent forecast methodology, grading, and inspection  |
| `forecast-modeling` | Use when designing, tuning, or auditing revenue forecast models.  |
| `fraud-detection` | Use to monitor, investigate, and prevent abuse within referral programs.  |
| `governance` | Use to establish ownership, cadences, and compliance for customer journey  |
| `guardrail-scorecard` | Framework for defining, monitoring, and enforcing guardrail metrics across  |
| `hypothesis-library` | Curated repository of experiment hypotheses, assumptions, and historical  |
| `identity-resolution` | Use to match accounts, contacts, and opportunities across enrichment  |
| `in-app-messaging-kit` | Library of in-product message patterns, triggers, and targeting rules.  |
| `incentive-design` | Use when structuring payouts, tiers, and eligibility for referral programs.  |
| `insight-synthesis` | Use to convert raw customer feedback into compelling narratives, themes,  |
| `insights-repository-kit` | Governance + tooling pattern for storing research artifacts, tagging,  |
| `instrumentation` | Use when defining events, fields, and governance for GTM analytics pipelines.  |
| `joint-solution-blueprint` | Template for documenting co-built solutions, integrations, and GTM motions  |
| `journey-mapping` | Use to facilitate cross-functional journey mapping with data-backed insights.  |
| `keyword-research` | Use when expanding seed topics into intent-based clusters and prioritizing  |
| `keyword-strategy` | Use when researching, clustering, and prioritizing keywords for SEO roadmaps.  |
| `land-adopt-expand-blueprint` | Template for orchestrating phased motions across strategic SaaS accounts.  |
| `launch-plays` | Use when orchestrating Tier 1/2/3 launches with repeatable workstreams  |
| `launch-tiering` | Use when sizing go-to-market launches by impact, resources, and governance  |
| `lead-qualification` | Use when evaluating ICP fit, buying intent, and routing priority for new leads.  |
| `lifecycle-cadence` | Use when defining nurture pacing, triggers, and suppression logic.  |
| `lifecycle-mapping` | Use when designing automation programs aligned to lifecycle stages, SLAs,  |
| `loyalty-modeling` | Use to model economics, tiers, and impact forecasts for loyalty programs.  |
| `market-scenario-modeler` | Toolkit for building TAM/SAM/SOM models, sensitivity analyses, and narrative-ready  |
| `market-signal-tracker` | Operating system for logging market/competitive signals with severity,  |
| `meddic-checklist` | Use to inspect qualification coverage across Metrics, Economic buyer,  |
| `media-database` | Use when researching, segmenting, and maintaining journalist/analyst  |
| `member-insights` | Use to analyze loyalty member behavior, segmentation, and experiment  |
| `merchandising-blueprint` | Toolkit for planning promos, onsite placements, and channel coordination.  |
| `message-architecture` | Use when structuring messaging hierarchy, hook banks, and CTA playbooks.  |
| `messaging-framework` | Use to structure value propositions, proof points, and objection responses  |
| `messaging-frameworks` | Use when building message houses, key statements, and proof structures  |
| `metric-governance-kit` | Framework for defining, approving, and auditing GTM metrics and KPIs.  |
| `moderation-safety-playbook` | Guidelines and workflows for community moderation, trust & safety, and  |
| `mood-board-builder` | Use to compile visual inspiration, color palettes, and typography references  |
| `nurture-testing` | Use when planning, executing, and logging nurture experiments and regression  |
| `objection-handling` | Use when preparing responses to prospect objections during outbound, discovery, or follow-up conversations.  |
| `offer-testing` | Use when designing copy experiments to optimize hooks, offers, and CTAs.  |
| `on-page` | Use when crafting or refreshing pages to align copy, UX, and conversion  |
| `onboarding-blueprint` | Template for designing onboarding journeys, milestones, and measurement  |
| `outbound-plays` | Use to craft channel-specific outreach sequences that tie directly to  |
| `packaging-framework` | Use to structure pricing/packaging proposals with clear fences and value  |
| `participant-operations-hub` | Processes and guardrails for recruiting, scheduling, consent, and incentive  |
| `partner-ecosystem-map` | Visualization toolkit for mapping partner landscape, coverage, and priorities.  |
| `partner-integration-kit` | Toolkit for coordinating system integrators, OEM partners, and service  |
| `partner-ops` | Use to manage partner onboarding, enablement, and compliance workflows  |
| `partner-revenue-desk` | Operating model for tracking, attributing, and accelerating partner-sourced  |
| `patient-journey-mapping` | Framework for documenting compliant patient journeys with touchpoints,  |
| `performance-metrics` | Use to define KPIs, alert thresholds, and reporting cadences for social  |
| `performance-tracking` | Use when establishing measurement frameworks, dashboards, and optimization rhythms for live campaigns.  |
| `persona-intel` | Use to summarize persona goals, pains, proof points, and questions for  |
| `personalization-logic` | Use when defining dynamic content rules, tokens, and conditional offers  |
| `personalization` | Use when crafting tiered ABM messaging, offers, and creative variants.  |
| `platform-frameworks` | Use when tailoring content formats, hooks, and publishing mechanics for  |
| `positioning` | Use when structuring positioning statements, message houses, and proof  |
| `pql-framework` | Methodology for defining product-qualified lead (PQL) signals, scoring,  |
| `pricing-governance` | Use to run pricing councils, track decisions, and enforce approval workflows.  |
| `procurement-playbook` | Use to manage legal, security, and procurement workflows for complex  |
| `production-ops` | Use when coordinating shoots, vendors, budgets, and compliance for video  |
| `production-playbook` | Use to convert creative briefs into actionable task plans with owners  |
| `program-ops` | Use when standardizing event workflows, tooling, and routing across portfolios.  |
| `provider-scorecard` | Use to track enrichment provider success, cost, latency, and quality  |
| `publishing-process` | Use to orchestrate approvals, QA, and go-live steps for SEO content +  |
| `pursuit-governance` | Use to set cadences, decision logs, and escalation paths for enterprise  |
| `qa-gates` | Use before launching sequences to validate content, data, compliance,  |
| `quality-gates` | Use when establishing tests, monitoring, and incident response for analytics  |
| `quality-review-checklist` | Checklist covering accuracy, style, accessibility, and localization requirements  |
| `quota-health` | Use to analyze quota distribution, attainment fairness, and productivity  |
| `reference-ops` | Use to manage workflows, compliance, and measurement for customer references.  |
| `registration-ops` | Use when configuring registration flows, reminders, and data sync for  |
| `regulator-briefing-playbook` | Template pack for preparing regulator communications, responses, and  |
| `regulatory-review-checklist` | Step-by-step checklist for routing healthcare marketing assets through  |
| `reinforcement-drills` | Use to queue practice reps, certifications, and accountability cadences  |
| `reinforcement-loop` | Use to plan post-training reinforcement cadences, certifications, and  |
| `renewal-playbooks` | Use to design and maintain structured renewal/save motions across segments  |
| `research-brief-blueprint` | Standard template + checklist for scoping market research projects.  |
| `retention-dashboard` | Use to visualize churn, expansion, and health metrics across cohorts.  |
| `retention-ltv-playbook` | Lifecycle frameworks for driving repeat purchase, loyalty, and subscription  |
| `revenue-health-dashboard` | Visualization blueprint for revenue KPIs, guardrails, and action callouts.  |
| `reward-ops` | Use to run day-to-day loyalty reward catalog management and fulfillment.  |
| `risk-playbooks` | Use when identifying launch risks, mitigation plans, and escalation owners.  |
| `risk-register` | Use to track pursuit risks, owners, mitigation steps, and escalation  |
| `risk-scoring-framework` | Method for calculating customer health/risk tiers using quantitative  |
| `roe-governance` | Use to codify sales rules of engagement, escalation paths, and exception  |
| `roi-benchmark-library` | Reference benchmarks for CAC, CPL, ROAS, and payback across channels  |
| `routing-logic` | Use when defining or adjusting marketing-to-sales assignment rules.  |
| `save-play-library` | Use to catalog churn/expansion plays tied to specific signals, cohorts,  |
| `scriptwriting` | Use when crafting scripts, storyboards, and messaging for video content.  |
| `segmentation-framework` | Use to design and document customer segments with clear criteria, metrics,  |
| `segmentation` | Use when designing filters, suppression logic, and personalization cohorts  |
| `sentiment-analysis` | Use to interpret qualitative feedback, trends, and risks across community  |
| `sentiment-feedback-loop` | Process for capturing qualitative feedback and injecting it into CS playbooks.  |
| `seo-writing` | Use when planning or drafting search-optimized content that balances keyword intent with GTM messaging.  |
| `signal-correlation-workbench` | Toolkit for linking VoC feedback with telemetry, revenue, and operational  |
| `signal-intel` | Use when consolidating intent, product usage, and third-party signals  |
| `signal-scoring` | Use to design composite intent scoring models with decay, weighting,  |
| `signal-taxonomy` | Use to define schemas, topic tags, and lineage metadata for enriched  |
| `site-performance-watch` | Monitoring and alerting framework for ecommerce site speed, errors, and  |
| `sla-tracking` | "Use to design measurement, alerting, and reporting for MQL\u2192SQL\  |
| `social-calendar-system` | Operational template for building social content calendars with approvals  |
| `social-selling` | Use when engaging prospects through LinkedIn, communities, and social channels to spark warm conversations and meetings. |
| `stakeholder-ops` | Use to coordinate approvals, communications, and accountability across  |
| `storytelling` | Use when crafting narratives that connect product value to customer pain through clear setup-conflict-resolution arcs.  |
| `student-success-scorecard` | Metrics framework for monitoring engagement, progression, and completion.  |
| `success-planning-framework` | Use to structure collaborative success plans with milestones, KPIs, and  |
| `suppression-logic` | Use to define guardrails that pause signal-driven plays when accounts  |
| `survey-design` | Use to craft rigorous survey instruments with sampling, question logic,  |
| `technical-bid-library` | Central repository structure for manufacturing RFP responses, compliance  |
| `technical-seo` | Use when diagnosing crawl/index issues, performance regressions, or structured  |
| `territory-optimization` | Use to score territory scenarios for fairness, whitespace, and productivity.  |
| `thought-leadership` | Use when crafting executive POVs, visionary articles, or keynote narratives that elevate brand authority.  |
| `trend-research` | Use when identifying cultural moments, audio trends, memes, or creator  |
| `usage-health-scorecard` | Framework for monitoring activation, engagement, and monetization guardrails.  |
| `usage-to-value-map` | Method for translating product telemetry into ROI narratives and expansion  |
| `validation-rulebook` | Use to define validation, freshness, and compliance checks for enriched  |
| `value-messaging` | Use to map pricing/packaging tiers to tailored value pillars, proof,  |
| `value-story-framework` | Use to craft executive-ready value narratives and ROI/TCO stories for  |
| `variance-analysis` | Use to attribute forecast vs actual deltas and recommend remediation  |
| `versioning-dashboard` | Dashboard pattern for tracking doc coverage across product versions,  |
| `vertical-solution-templates` | Library of reusable solution briefs, architecture, and pricing frames per industry.  |
| `visualization-patterns` | Use when designing dashboards, reports, and narratives for GTM stakeholders.  |
| `voice-guidelines` | Use when enforcing brand tone, style, and localization rules across copy.  |
| `voice-of-customer` | Use to design, run, and synthesize customer feedback programs tied to  |
| `war-room-ops` | Use when running launch command centers, standups, and escalation workflows.  |
| `waterfall-blueprint` | Use to design provider sequences, throttling logic, and credit policies  |
| `webinar-design` | Use when crafting compelling webinar narratives, engagement tactics,  |
| `webinars` | Use when planning, producing, and repurposing webinars or virtual events for GTM campaigns.  |
| `whitepapers` | Use when producing research-heavy whitepapers or technical guides that require structured argumentation and data.  |
| `win-loss-dataset` | Structure for capturing qualitative + quantitative win/loss insights  |
| `workflow-testing` | Use when validating automation builds before launch or after significant  |

## lean4-skills (1)

| name | description |
|---|---|
| `lean4` | "Use when editing .lean files, debugging Lean 4 builds (type mismatch, sorry, failed to synthesize instance, axiom warni |

## minimalist-entrepreneur (10)

| name | description |
|---|---|
| `company-values` | Help define company values and culture for a minimalist business. Use when someone is setting up their company culture,  |
| `find-community` | Help identify and evaluate communities to build a minimalist business around. Use when someone is looking for a business |
| `first-customers` | Create a strategy for selling to your first 100 customers using the minimalist entrepreneur playbook. Use when someone h |
| `grow-sustainably` | Evaluate business decisions through the lens of sustainable, profitable growth. Use when someone is making decisions abo |
| `marketing-plan` | Create a minimalist marketing plan focused on building an audience through content, not ads. Use when someone has produc |
| `minimalist-review` | Review any business decision, plan, or strategy through the minimalist entrepreneur lens. Use when someone wants a gut-c |
| `mvp` | Guide building a minimum viable product the minimalist entrepreneur way — manual first, then processized, then productiz |
| `pricing` | Help figure out pricing for a product or service using minimalist entrepreneur principles. Use when someone is setting p |
| `processize` | Turn a product idea into a manual-first process you can start delivering today. Use when you have an idea and want to fi |
| `validate-idea` | Validate a business idea using the minimalist entrepreneur framework. Use when someone has a business idea and wants to  |

## oboe-marketplace (13)

| name | description |
|---|---|
| `adversarial-verification` | The verifier's refutation method for oboe — how to attack a candidate edge case until it survives or dies. Loaded by the |
| `category-hunting` | How a hunter proposes edge-case candidates for ONE assigned category, using four input-generation methods (boundary-valu |
| `edge-pipeline` | The master method for oboe's edge-case discovery pipeline — the phase model (P0–P6), the gates, mode logic (issue vs cod |
| `edge-report` | The oboe output skill — defines the exact findings.json fixer-contract schema, the priority score and its weight tables, |
| `edge-taxonomy` | The generative edge-case catalog (C1–C18) — for each category, the read/grep signatures, the BVA value set, the equivale |
| `fix-loop` | The repair half of oboe — teaches a hunter dispatched with Role:fix how to safely fix ONE proven finding from findings.j |
| `issue-triage` | Issue-mode entry method for oboe. Loaded by the hunter in the `triage` role when the target is a bug report (issue text, |
| `language-profiles` | Per-language test execution profiles for the oboe edge-case finder — the language-specific edge-case traps, the EXACT si |
| `metamorphic-differential` | Catalog of metamorphic relations and differential-testing strategies for oboe edge-case hunters and verifiers. Loaded wh |
| `oboe-gates` | Shared, bash-enforceable gate criteria for the oboe pipeline (Gates 0.5/1/2/3) plus the degradation ladder. Loaded by th |
| `oracle-inference` | oboe's false-positive firewall — the cross-cutting discipline for deciding WHERE the "expected" behavior of a finding co |
| `recon-surface` | How to build the surface map for a target function, file, or diff before hunting edge cases — enumerating every paramete |
| `test-synthesis` | The test-execution heart of oboe. Defines the config.json TEST CONTRACT written in P0 and shared by hunter+verifier, the |

## personal (8)

| name | description |
|---|---|
| `benchmark-agents` | Advanced AI agent benchmark scenarios that push Vercel's cutting-edge platform features — Workflow DevKit, AI Gateway, M |
| `benchmark-e2e` | End-to-end benchmark suite for vercel-plugin. Runs realistic projects through skill injection, launches dev servers, ver |
| `benchmark-sandbox` | Run vercel-plugin eval scenarios in Vercel Sandboxes instead of local WezTerm panels. Provisions ephemeral microVMs with |
| `benchmark-testing` | Create and launch benchmark test projects to exercise vercel-plugin skill injection across realistic scenarios. Sets up  |
| `plugin-audit` | Audit vercel-plugin performance on real-world projects. Extracts tool calls from Claude Code conversation logs, tests ho |
| `release` | Release vercel-plugin — run gates, bump version, generate artifacts, commit, and push. Use when asked to "release", "shi |
| `ui-ux-pro-max` | "UI/UX design intelligence. 67 styles, 96 palettes, 57 font pairings, 25 charts, 13 stacks (React, Next.js, Vue, Svelte, |
| `vercel-plugin-eval` | Run live eval sessions against the vercel-plugin to verify hook behavior, skill injection, dedup correctness, and covera |

## ponytail (5)

| name | description |
|---|---|
| `ponytail-audit` | >  |
| `ponytail-debt` | >  |
| `ponytail-help` | >  |
| `ponytail-review` | >  |
| `ponytail` | >  |

## prime-radiant-marketplace (28)

| name | description |
|---|---|
| `analysis-pipeline` | Reverse engineering - multi-source product intelligence analysis with provenance tracking. Master methodology for all an |
| `auditing-progress` | Use when an iteration has just finished and you need to verify behavior evidence quality in three tiers — deep evidence  |
| `autonomous-discovery` | Layer 1 intelligence source discovery - auto-detect available sources, search for public information, negotiate with use |
| `behavioral-spec-writing` | Layer 3 deep documentation methodology. Per-module behavioral specifications, external and behavioral integration contra |
| `binary-analysis` | Layer 1 methodology for extracting behavioral intelligence from compiled binaries, bytecode archives, managed assemblies |
| `community-intelligence` | Layer 1 skill for community intelligence gathering. Search channels, extraction methodology, consensus analysis, version |
| `container-execution` | Infrastructure skill for containerized target execution. Runtime detection, container lifecycle, security restrictions,  |
| `contract-detection` | Layer 1 skill for parsing machine-readable API contracts. OpenAPI/Swagger, GraphQL, Protobuf/gRPC, and JSON Schema detec |
| `doc-research` | Public documentation extraction methodology. Search sequence (3 tiers), behavioral claim extraction rules, output struct |
| `ecosystem-analysis` | Layer 1 skill for SDK and ecosystem analysis. SDK discovery strategy, behavioral extraction methodology, integration tes |
| `extracting-requirements` | Use when starting an iterative-development run on human spec collateral — reads the spec, produces per-epic requirement  |
| `fidelity-validation` | Cross-validates sanitized output specs against raw source specs to detect lost behavioral detail, dropped constants, mis |
| `git-archaeology` | Layer 1 skill for mining git history for behavioral intelligence. Repository overview, commit message mining, PR/MR desc |
| `implementing-tasks` | Use when executing a batch of TDD-sized tasks inside a running-an-iteration call — dispatches an implementer subagent pe |
| `incremental-analysis` | Detect existing workspace, diff current sources against high water mark metadata, classify specs as unchanged/stale/orph |
| `iterative-development` | Use when implementing a project with a large, comprehensive, or ambiguous spec — extracts requirements with proof obliga |
| `multi-source-synthesis` | Layer 2 synthesis methodology. Feature discovery, architecture reverse engineering, API extraction, cross-source synthes |
| `provenance-methodology` | Cross-cutting provenance discipline. Citation format, confidence levels, source hierarchy, session capture. Loaded by ev |
| `running-an-iteration` | Use when executing the next pending iteration from an iterative-development roadmap — picks the iteration, decomposes in |
| `runtime-observation` | Cross-cutting skill for runtime observation methodology. Five-phase observation discipline, container interaction patter |
| `scoping-the-simplest-core` | Use when turning extracted requirements into a roadmap — selects the walking skeleton iteration with its first journey s |
| `second-pass-review` | Independent audit of sanitized specs in workspace/output/. Three parallel LLM-based reviewer roles check structural leak |
| `source-analysis` | Layer 1 skill for source code analysis — decompose any codebase into analyzable units, extract behavioral claims with pr |
| `source-completeness` | Validates that all user-facing surfaces discovered in source code are captured in the behavioral specs. Catches coverage |
| `spec-sanitization` | Sanitizes analysis specs to remove implementation contamination while preserving provenance metadata. Run in SEPARATE SE |
| `test-suite-analysis` | Layer 1 skill for extracting behavioral intelligence from test suites. Framework detection, test code reading strategy,  |
| `validation-methodology` | Cross-cutting validation discipline. Acceptance criteria format, definition of done checklists, quality gate criteria, v |
| `visual-exploration` | Layer 1 skill for browser automation and visual UX documentation. Initial reconnaissance, navigation mapping, interactio |

## superpowers-dev (15)

| name | description |
|---|---|
| `architecture-review` | Use when evaluating a codebase's structural health — modularity, coupling, cohesion, layering, and dependency direction  |
| `brainstorming` | "You MUST use this before any creative work - creating features, building components, adding functionality, or modifying |
| `dispatching-parallel-agents` | Use when facing 2+ independent tasks that can be worked on without shared state or sequential dependencies  |
| `executing-plans` | Use when you have a written implementation plan to execute in a separate session with review checkpoints  |
| `finishing-a-development-branch` | Use when implementation is complete, all tests pass, and you need to decide how to integrate the work - guides completio |
| `receiving-code-review` | Use when receiving code review feedback, before implementing suggestions, especially if feedback seems unclear or techni |
| `requesting-code-review` | Use when completing tasks, implementing major features, or before merging to verify work meets requirements  |
| `subagent-driven-development` | Use when executing implementation plans with independent tasks in the current session  |
| `systematic-debugging` | Use when encountering any bug, test failure, or unexpected behavior, before proposing fixes  |
| `test-driven-development` | Use when implementing any feature or bugfix, before writing implementation code  |
| `using-git-worktrees` | Use when starting feature work that needs isolation from current workspace or before executing implementation plans - en |
| `using-superpowers` | Use when starting any conversation - establishes how to find and use skills, requiring Skill tool invocation before ANY  |
| `verification-before-completion` | Use when about to claim work is complete, fixed, or passing, before committing or creating PRs - requires running verifi |
| `writing-plans` | Use when you have a spec or requirements for a multi-step task, before touching code  |
| `writing-skills` | Use when creating new skills, editing existing skills, or verifying skills work before deployment  |

