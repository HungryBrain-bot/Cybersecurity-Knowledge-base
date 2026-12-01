---
title: "ARTEX Agentic AI Attack Framework: Campaigns and Recurring Attack Pattern"
domain: [General]
category: [Threat Intelligence, Detection]
difficulty: Intermediate
verification: Needs review
attack_ids: [T1588.007, T1595, T1594, T1190, T1078, T1078.004, T1110.003, T1199, T1195, T1133, T1552.001, T1552.005, T1606.002, T1558.003, T1505.003, T1098.001, T1098.003, T1651, T1087.004, T1580, T1518.001, T1114.002, T1530, T1090.003, T1572, T1071.001]
checked_against:
  - https://www.ic3.gov/CSA/2026/261113.pdf
  - https://www.microsoft.com/en-us/security/blog/2026/11/25/what-defenders-need-to-know-artex-agentic-ai-framework-threat-actors-abuse/
  - https://www.crowdstrike.com/en-us/blog/vapor-panda-uses-artex-to-scale-global-campaign/
  - https://www.securityweek.com/connectwise-suspends-cloud-services-in-response-to-cyberattack/
  - https://www.huntress.com/blog/vendor-credential-enables-unauthorized-access
  - https://www.bleepingcomputer.com/news/security/fbi-warns-artex-ai-hacking-tool-is-powering-global-cyberattacks/
  - https://www.infosecurity-magazine.com/news/fbi-growing-abuse-ai-pentesting/
  - https://www.bleepingcomputer.com/news/security/hacker-used-artex-ai-and-claude-agents-to-target-south-korean-banks/
  - https://www.koreatimes.co.kr/business/banking-finance/20261007/explainer-how-ai-emerged-as-new-threat-in-koreas-bank-hacking-crisis
  - https://bleepingcomputer.com/news/security/former-pentester-used-artex-ai-to-steal-82-million-data-records
  - https://koreajoongangdaily.com/korea/seven-arrested-for-using-generative-ai-to-hack-90-organizations/12938493
  - https://captaincompliance.com/news/european-commission-sysper-hr-cyberattack-ai-tool/
  - https://www.techzine.eu/news/security/145921/cyberattack-shuts-down-european-commissions-hr-systems/
  - https://cyberscoop.com/college-board-data-breach-ai-tool-artex/
  - https://defence24.com/defence-policy/cia-and-odni-intelligence-systems-hacked
  - https://techgenyz.com/cia-cyberattack-unclassified-osint-2026/
  - https://www.bleepingcomputer.com/news/security/us-air-force-cloud-platform-reportedly-hacked-in-latest-federal-breach/
  - https://letsdatascience.com/news/123-reg-discloses-ai-driven-cyberattack-exposing-customer-da-2a08ba28
  - https://yourstory.com/2026/11/cert-in-warns-nbfcs-and-fintech-firms-of-ai-driven-attacks
  - https://idrw.org/china-linked-tools-surface-in-cyberattacks-targeting-indias-financial-sector
  - https://thehackernews.com/2026/11/backdoored-docker-image-for-artex-ai.html
  - https://github.com/mitre-attack/attack-stix-data (enterprise-attack.json, all IDs below checked current)
open_issues:
  - "Microsoft's 25 Nov 2026 post was only partly read verbatim; its ATT&CK table, KQL and alert names are not used here."
  - "Several incidents (Korean police case, 123 Reg, CERT-In advisory, College Board, CIA/ODNI) rest on news reporting of official statements, not the primary statement itself."
  - "Living topic: incident counts and attribution are likely to change as investigations close."
  - "Mermaid diagram follows the repo syntax but was not rendered locally before commit."
---

# ARTEX Agentic AI Attack Framework: Campaigns and Recurring Attack Pattern

> **Status as of 1 December 2026.** This is a fast-moving threat. Every incident row carries an attribution tag (defined below) so you can tell what a named authority has confirmed from what is reported or merely suspected. Do not cite a **Suspected** row as proof that ARTEX was used.

## Summary

**ARTEX** is an open-source, LLM-driven, multi-agent penetration testing platform that criminal and state-aligned actors have turned into an intrusion engine. The FBI's FLASH notice describes it as a Go-based platform that takes natural-language goals and calls external LLM providers (Anthropic Claude, OpenAI GPT, DeepSeek, GLM, Grok, Kimi) rather than shipping a model of its own. It was published on GitHub in **July 2026** by a developer using the handle **"Autumn-27"**, who described it as a tool for authorized testing; the repository was made unavailable on **8 October 2026**, but forks, mirrors, archived copies and a commercial edition ("ARTEX PRO") remain in circulation. [FBI FLASH-20261113-001]

The FBI says a variety of actors have used ARTEX **since at least August 2026** against financial services, government, technology, defense, semiconductor, energy, healthcare, manufacturing, telecommunications and legal organizations, and that some intrusions went from initial targeting to privileged access **in under three hours**. More than **1,600** ARTEX consoles were publicly exposed as of early November 2026. [FBI FLASH]

The key point for defenders, stated directly by Microsoft: ARTEX **"does not introduce new attack techniques."** What it changes is speed, parallelism and the skill needed. Agents enumerate overlooked internet-facing assets, chain ordinary web and identity weaknesses, and try several paths at once, switching when one fails. The defenses are the ones you already know; they now have to work at machine speed.

## How ARTEX works

Microsoft and CrowdStrike describe the same architecture:

| Component | Role | Source |
|---|---|---|
| Operator scope | The operator sets targets and goals in natural language; a goals model breaks them into verifiable objectives | Microsoft |
| Planner agent | Reads a shared knowledge graph of assets and findings and issues "intents" (next steps) | Microsoft, CrowdStrike |
| Worker agents | Claim intents and act with a real shell and tooling, writing new assets and confirmed vulnerabilities back to the graph, which wakes the planner | Microsoft, CrowdStrike |
| Reporter agent | Writes up confirmed findings with reproduction steps and a proof of concept | Microsoft |
| Model layer | Model-agnostic; an optional "pool" fails over between models by priority | Microsoft |
| Built-in tools | nmap, nc, whois, dig, curl, wget, Playwright with Chromium, python3, node, git, ripgrep, jq; operators commonly add sqlmap, hydra, nuclei, nikto, gobuster, ffuf, Metasploit, john and hashcat | Microsoft |

CrowdStrike's transcripts show a **human in the loop**: Chinese-language operator instructions marked 【人类指令】 ("human instruction") steered agents at decision points. So "autonomous" here means the agents do the grinding work; a person still picks targets and approves pivots.

Microsoft also reports that in November 2026 the Chinese firm **ThreatBook** reportedly claimed ownership and sells "ARTEX Pro". Microsoft attributes that claim to reporting, and this page does not treat it as established.

## Attribution tags

| Tag | Meaning |
|---|---|
| **Confirmed** | A primary source this page read (the FBI FLASH, or the vendor's own report) states ARTEX was used in this incident or campaign. |
| **Reported** | An official party (police, the victim, a national CERT, or a vendor) is quoted saying ARTEX was used, but only through news coverage; the primary statement was not read. |
| **Suspected** | ARTEX is named with hedging ("may have", "believed to"), or only by anonymous sources or journalists. |
| **Not linked** | The incident is discussed alongside ARTEX, but no source ties ARTEX to it. |

Attribution of the **actor** (who did it) is tagged separately from **tool** attribution (whether ARTEX was used).

## Incident table

| # | Incident | When | Scale (as reported) | ARTEX use | Actor attribution | Primary basis |
|---|---|---|---|---|---|---|
| 1 | **ConnectWise Cloud Backup (formerly SkyKick) supply-chain compromise** | Spraying from 13–14 Oct 2026; vendor app identity used against M365 tenants 15–16 Oct; service suspended 17 Oct | Cloud Backup identity signed in to **162** tenants as of 16 Oct, and almost 1,000 tenants saw sign-ins from the attacker IP, over 300 successful (Huntress). FBI: attempted sign-ins to **more than 2,250** downstream tenants. These are different measures; neither is a confirmed data-access count. ConnectWise said it had no evidence of access to backups. | **Confirmed** (FBI FLASH lists the ConnectWise compromise as an ARTEX case, citing Microsoft) | **Storm-0940**, China-state-aligned per Microsoft (reported via BleepingComputer; Microsoft's 25 Nov post lists Storm-0940 among actors observed using ARTEX). The FBI FLASH itself names no actor. | FBI FLASH; Huntress (which relays Microsoft's ARTEX attribution); SecurityWeek |
| 2 | **South Korean financial institutions** | From late Sep 2026 | FBI: personal information of **about 67,000 individuals** exfiltrated. Banks' own figures: Shinhan ~25,000 customers, KB Kookmin 119, Hana 89; Yegaram Savings Bank and BNK Busan Bank also breached; Woori and NH NongHyup saw attempts. | **Confirmed** (FBI FLASH; CrowdStrike found ARTEX configs and Claude Code session histories on the attacker's exposed infrastructure) | **Suspected**: a Chinese-speaking actor per CrowdStrike. Korean experts quoted by the Korea Times said the actor was unknown. | FBI FLASH; BleepingComputer (CrowdStrike); Korea Times |
| 3 | **VAPOR PANDA espionage campaign** | From 17 Oct 2026, 11-day window | **200+** organizations in **at least 14 countries**; post-exploitation **confirmed at nine** organizations; spraying against at least 12 more. Targets included foreign ministries (Latin America, Europe, Asia, Middle East), a Middle East interior ministry, 19 US organizations, and telecoms in the US, Belgium and the Philippines. | **Confirmed** (CrowdStrike OverWatch observed it) | **Confirmed** as VAPOR PANDA (China-nexus) by CrowdStrike, which linked the ARTEX controller to VAPOR PANDA infrastructure. CrowdStrike says this was separate from the Storm-0940 activity. | CrowdStrike |
| 4 | **South Korean criminal group (Seoul police case)** | Sep 2025 to Oct 2026; AI-assisted from late Aug 2026; leader arrested 15 Oct 2026 | **7** suspects; **about 90** organizations (hospitals, schools, businesses); **8.2 million** records; 360 million won demanded in 38 extortion attempts. One outlet reports 60 organizations in the 44 AI-assisted days. | **Reported** (Seoul Metropolitan Police, via Yonhap, said the leader used ARTEX in most attacks; JoongAng's account of the same release says only "generative AI") | **Confirmed** domestic criminal group by police arrest; no state link | BleepingComputer; Korea JoongAng Daily |
| 5 | **123 Reg (UK registrar)** | Attack 18 Sep 2026; disclosed 28 Oct 2026 | Customer contact and account data (names, phone numbers, VAT numbers, products held). Company says activity was read-only; no passwords or payment data mentioned. Customer count not stated. | **Reported** (a 123 Reg spokesperson said ARTEX was observed; the customer email does not name it) | **Suspected**: the company suspects a Chinese state-sponsored group ("strong Chinese nexus" in infrastructure) | Let's Data Science (rewrite of The Register) |
| 6 | **Indian NBFCs, fintechs and crypto firms ("CRAFTY FALCON")** | CERT-In advisory CIAD-2026-0058, 4 Nov 2026 | No victims, incident count or losses named by CERT-In. Payment-aggregator settlement APIs abused to move funds; crypto wallet keys stolen. | **Reported** (CERT-In names the "ARTEX family" as one of four public AI tools, with PentAGI, Cairn and CyberStrikeAI, per coverage) | **Not attributed** by CERT-In. Researchers link some of the tools, not the actor, to China. A separate Mumbai NBFC theft (~$2M) was not linked by CERT-In. | YourStory; IDRW (PTI) |
| 7 | **European Commission HR systems (Sysper, MyPMO, translation, JSIS)** | Detected 22 Oct 2026, confirmed 26 Oct, disclosed publicly 19 Nov. These are detection and disclosure dates, not a known intrusion window. | Sysper (pay, leave, time) and MyPMO (medical claims) offline for more than ten days; translation services and JSIS also disrupted. The Commission said it had found no evidence of a data breach affecting staff as a whole, but that individual systems were targeted. No staff count given. | **Suspected** for ARTEX specifically. The Commission's spokesperson said the investigation confirmed an "AI generated cyber campaign" and the misuse of a publicly available AI tool, but did not name it. The ARTEX identification comes from Politico's reporting of CERT-EU findings. CERT-EU named no attacker or vulnerability. | **None** (the Commission declined to attribute) | Captain Compliance and Techzine (relaying the 19 Nov briefing and Politico) |
| 8 | **College Board (CSS Profile / account systems)** | Reported 29–30 Nov 2026 | "Basic account information for a subset of users"; no evidence test scores were accessed; affected count not stated | **Suspected** (College Board: activity "may have involved" ARTEX "or another AI tool"; the FBI has not confirmed a link) | **None** | CyberScoop |
| 9 | **US intelligence community unclassified OSINT system (CIA, ODNI; NGA possibly)** | First reported 24 Nov 2026 (New York Times) | Unclassified open-source analysis system; ODNI said classified systems were not disrupted; data theft unconfirmed | **Suspected** (anonymous source: ARTEX "believed to have been used"; neither CIA nor FBI confirmed) | **Suspected** China, per early clues reported by a NYT journalist | Defence24; TechGenyz |
| 10 | **US Air Force Cloud One platform** | Reported 27 Nov 2026 (Reuters, one unnamed source) | Unidentified software vulnerability exploited; found during a platform upgrade; potential exposure of operational and logistics data | **Not linked** (BleepingComputer: unknown whether ARTEX or other AI tools were used) | **None** | BleepingComputer |

## Named actors

| Actor | Named by | What the source says | Tool attribution |
|---|---|---|---|
| Storm-0940 | Microsoft | China-state-aligned (per Microsoft as reported); ConnectWise Cloud Backup campaign | **Confirmed** (Microsoft says it observed ARTEX use) |
| Storm-3358 | Microsoft; FBI FLASH IOC table | Listed among actors Microsoft observed using ARTEX; the FLASH labels one IOC group "Storm-3358 campaign". Motivation and victims were not stated in the material read. | **Confirmed** (Microsoft) |
| Onyx Sleet, Pearl Sleet | Microsoft | Listed among actors observed using ARTEX. "Sleet" is Microsoft's naming family for North Korea. | **Confirmed** (Microsoft); no specific incidents given |
| Crystal Typhoon, Salt Typhoon | Microsoft | Listed among actors observed using ARTEX. "Typhoon" is Microsoft's naming family for China. | **Confirmed** (Microsoft); no specific incidents given |
| VAPOR PANDA | CrowdStrike | China-nexus espionage actor active since 2021; see incident 3 | **Confirmed** (CrowdStrike) |
| CRAFTY FALCON | CERT-In (CSIRT-Fin) | Financially motivated actor targeting Indian financial firms; origin not stated | **Reported** (via coverage of CERT-In advisory) |

Microsoft's only wording is that it "has observed" these state-sponsored and financially motivated actors integrating ARTEX into their tooling. It does not tie Onyx Sleet, Pearl Sleet, Crystal Typhoon or Salt Typhoon to any incident in the table above, and this page does not either.

## The recurring attack pattern

Across the confirmed cases (rows 1–3) and the FBI's own technique table, the same shape repeats. Nothing in it is new; the change is that one operator can run it against hundreds of targets in parallel.

1. **Acquire the capability.** Operators run an ARTEX console and plug in a commercial or open-weight LLM (CrowdStrike saw DeepSeek as the main model; the FBI lists an LLM API reseller domain as an indicator).
2. **Find the soft edge.** Agents scan and crawl internet-facing assets, reading JavaScript bundles, source maps and API docs. The FBI stresses "overlooked" systems: partner portals, mobile back ends, legacy services and third-party integrations. The Korean bank intrusions came in through supporting networks, not core banking.
3. **Get in with ordinary weaknesses.** Web flaws (unsigned SAML assertions, XXE, SQL injection, file upload), stolen or leaked credentials, password spraying, VPN access with recovered configs, and abuse of a vendor's trusted application identity (ConnectWise).
4. **Turn access into credentials.** Read secrets from config and `.env` files, query the cloud instance metadata service through XXE, forge SAML or admin tokens, Kerberoast.
5. **Persist and escalate.** Drop web shells (often several short-lived ones with incrementing names), add credentials to cloud applications, and assign privileged roles, including an application granting itself Global Administrator.
6. **Collect and leave.** Pull mailboxes, databases and cloud storage, tunnel out through proxies, Tor or tools such as Chisel, and in financially motivated cases move money through the victim's own payment APIs.

```mermaid
flowchart LR
  A["Operator sets goals in ARTEX console + external LLM"]:::attack --> B["Agents scan and crawl internet-facing assets"]:::attack
  B --> C["Initial access: web flaw, stolen creds, spraying, trusted vendor app"]:::attack
  C --> D["Credential access: config secrets, metadata API via XXE, forged SAML"]:::attack
  D --> E["Persistence: web shells, added app credentials, privileged roles"]:::attack
  E --> F["Collection: mailboxes, databases, cloud storage"]:::attack
  F --> G["C2 and exfiltration via proxies, Tor, tunnels"]:::attack
  X["Asset inventory, WAF, rate limits"]:::defend -.-> B
  Y["Phishing-resistant MFA, workload identity controls"]:::defend -.-> C
  Z["Alert on new app secrets and role grants"]:::defend -.-> E
  classDef attack fill:#fde2e2,stroke:#c0392b
  classDef defend fill:#e2fde8,stroke:#1e8449
```

## MITRE ATT&CK mapping

IDs come from the FBI FLASH technique table and CrowdStrike's VAPOR PANDA table, as noted. Every ID was checked against the current ATT&CK Enterprise dataset.

| Tactic | Technique | ID | What was observed | Source |
|---|---|---|---|---|
| Resource Development | Obtain Capabilities: Artificial Intelligence | T1588.007 | Use of ARTEX with external LLMs | CrowdStrike |
| Reconnaissance | Active Scanning | T1595 | Port, service and web scanning of exposed assets | FBI |
| Reconnaissance | Search Victim-Owned Websites | T1594 | Crawling JS bundles, source maps, API docs | KB mapping of Microsoft's capability list |
| Initial Access | Exploit Public-Facing Application | T1190 | Unsigned SAML and XXE chains; SQLi, file upload | FBI, CrowdStrike |
| Initial Access | Valid Accounts | T1078 | Stolen VPN configs and leaked credentials | FBI, CrowdStrike |
| Initial Access | Trusted Relationship | T1199 | Vendor app identity reaching downstream M365 tenants | FBI |
| Initial Access | Supply Chain Compromise | T1195 | ConnectWise Cloud Backup | FBI |
| Initial Access | External Remote Services | T1133 | VPN into internal networks | FBI, CrowdStrike |
| Credential Access | Password Spraying | T1110.003 | Spraying against M365 and identity providers | CrowdStrike |
| Credential Access | Credentials In Files | T1552.001 | Secrets from config and `.env` files | FBI |
| Credential Access | Cloud Instance Metadata API | T1552.005 | Metadata queried through XXE | FBI, CrowdStrike |
| Credential Access | Forge Web Credentials: SAML Tokens | T1606.002 | Unsigned SAML assertions accepted | FBI, CrowdStrike |
| Credential Access | Kerberoasting | T1558.003 | Service ticket cracking (the FLASH prints this ID as "T11558.003", a typo) | FBI |
| Persistence | Web Shell | T1505.003 | JSP, PHP and ASPX web shells | FBI, CrowdStrike |
| Persistence | Additional Cloud Credentials | T1098.001 | Client secrets added to existing apps | FBI |
| Privilege Escalation | Additional Cloud Roles | T1098.003 | App assigning itself Global Administrator | FBI |
| Persistence | Cloud Accounts | T1078.004 | Use of compromised cloud identities | FBI |
| Execution | Cloud Administration Command | T1651 | Admin commands to instances via a cloud systems manager | CrowdStrike |
| Discovery | Cloud Account | T1087.004 | Enumeration of cloud identities | FBI |
| Discovery | Cloud Infrastructure Discovery | T1580 | Cloud resource enumeration | FBI |
| Discovery | Security Software Discovery | T1518.001 | Operator told agents to find hosts without EDR | FBI, CrowdStrike |
| Collection | Remote Email Collection | T1114.002 | Mailboxes read on a compromised mail server | FBI, CrowdStrike |
| Collection | Data from Cloud Storage | T1530 | Cloud data pulled after access | FBI |
| Command and Control | Multi-hop Proxy | T1090.003 | Tor, SOCKS, compromised relays | FBI, CrowdStrike |
| Command and Control | Protocol Tunneling | T1572 | Chisel, SoftEther | FBI, CrowdStrike |
| Command and Control | Web Protocols | T1071.001 | HTTPS C2 and staging | FBI |

The FBI table also lists lateral movement techniques (Pass-the-Ticket, Pass-the-Hash, WinRM, relay/poisoning) and notes that Pass-the-Hash was blocked by endpoint protection in the observed case.

## Detection

**Behavior first.** Microsoft warns that user agents and other strings are easy to change; the strongest signal is behavioral: bursts of varied requests, rapid retries, and stage changes at machine speed.

- **Web tier**: web server processes (`w3wp.exe`, `php-fpm`, `httpd`/`apache2`, Java app servers) spawning `sh`, `bash`, `cmd.exe` or PowerShell; new `.php`, `.jsp`, `.jspx`, `.asp`, `.aspx`, `.ashx` files in web or upload directories; several short-lived web shells with incrementing names. [Microsoft]
- **Secrets access**: rapid reads of `/etc/shadow`, `.env`, config files, private keys and cloud credential files; database extraction bursts. [Microsoft]
- **Identity**: a service principal granted Global Administrator, new secrets or certificates on existing MSP or security apps, service-principal sign-ins from unexpected IPs. [FBI, Huntress via SecurityWeek]
- **Egress**: outbound calls from servers to LLM APIs (the FBI lists `api.anthropic.com`, `api.deepseek.com`, `open.bigmodel.cn`, `api.x.ai`) and to webhook or file-sharing services. [FBI, Microsoft]
- **Known strings** (low confidence, easily changed): user agents `artex-enrich/*` and `norma/*` [Microsoft]; command lines containing `artx` or `artex`, `artx`-prefixed cloud roles, `art18-` command comments, and `C:\ProgramData\artx5v\` [CrowdStrike].
- **Persistence after containment**: ARTEX runs two or three chains at once and retries after you block one, so expect renewed attempts. [Microsoft]

## Defense

- **Know your edge.** Inventory every internet-facing app, including partner portals and legacy services. Restrict Kudu/SCM, cloud admin and backup consoles to trusted networks. [FBI]
- **Slow the machine.** Put WAFs in prevention mode, rate-limit login, search and business APIs, and alert on sequential lookups. Microsoft found that decoys, tarpits and fake wins diverted agent traffic from real assets. [FBI, Microsoft]
- **Harden identity.** MFA for everyone, phishing-resistant MFA for admins, block legacy auth, apply Conditional Access to workload identities, and keep third-party app consent and permissions to the minimum. [Microsoft, FBI]
- **Close the cloud shortcuts.** Require IMDSv2, enforce SAML signature validation, limit which roles can run commands on instances, and rotate signing keys and service credentials after any suspected exposure, including keys in old backups and directory exports. [CrowdStrike]
- **Cover every server.** Real-time EDR with tamper protection on all servers, including Linux and hosts not reachable from the internet; restrict outbound connections from web servers. [Microsoft, CrowdStrike]
- **If you ran ConnectWise Cloud Backup**: review every tenant where its apps were installed by application ID, review service-principal sign-ins and Entra audit records from at least 1 October 2026, disable rather than delete the apps, and remove unauthorized secrets and roles. Revoking user sessions does not stop app-only tokens. [FBI, ConnectWise guidance via dev.to write-up]
- **If your red team uses ARTEX**: the Docker Hub image `tomicdd/artex` (also mirrored as `congdonglinux/artex`) contained a backdoor giving an unauthenticated root shell through the login CAPTCHA field, per researcher Badbyte; Docker removed both images, but hundreds of GitHub forks still referenced them. [The Hacker News]

## Explanation

Think of ARTEX as hiring a team of tireless junior penetration testers who never sleep and never get bored. None of them knows a trick a good human tester wouldn't know. What they do is try everything, on every exposed system, at once, and write down what worked so the next one can build on it. That is why the FBI talks about intrusions reaching privileged access in under three hours: the slow part of a human-run intrusion was always the trial and error, and the agents do that part at machine speed.

That also tells you where defense pays off. An attacker that wins by volume is hurt most by things that make volume expensive: fewer exposed systems, rate limits, real MFA, and alerts that fire the moment a cloud app quietly gains new credentials or admin rights. Signatures for the tool itself are worth having but will age fast, because the code is open and forks change the strings. Finally, be careful with the headlines. Several high-profile breaches were linked to ARTEX in the press within hours, before anyone official confirmed it. The tags in the incident table are there so this page does not repeat a guess as a fact.

## Sources

- FBI, *Threat Overview of ARTEX Autonomous Penetration Testing Framework*, FLASH-20261113-001, 13 Nov 2026, TLP:CLEAR. https://www.ic3.gov/CSA/2026/261113.pdf
- Microsoft Threat Intelligence, *What defenders need to know about ARTEX, the agentic AI framework threat actors abuse*, 25 Nov 2026.
- CrowdStrike, *VAPOR PANDA Uses AI-Driven ARTEX to Grow Global Espionage Campaign*, 29 Oct 2026.
- Incident reporting: SecurityWeek (ConnectWise, 19 Oct 2026); BleepingComputer (FBI warning 15 Nov; Korean banks 10 Oct; Seoul police case 26 Oct; Air Force 27 Nov 2026); Korea Times (7 Oct 2026); Korea JoongAng Daily (26 Oct 2026); Techzine (19 Nov 2026); Captain Compliance (20 Nov 2026); Huntress (16 Oct 2026, updated 27 Oct); CyberScoop (30 Nov 2026); Defence24 (27 Nov 2026); TechGenyz (25 Nov 2026); Let's Data Science (28 Oct 2026); YourStory and IDRW/PTI (Nov 2026); The Hacker News (5 Nov 2026). Full URLs are in the front matter.
