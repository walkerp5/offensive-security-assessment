# Offensive Security Assessment: OSINT, Enumeration, and Social Engineering

A three-part offensive security assessment: reconnaissance of a real company through a public bug-bounty program, enumeration and vulnerability assessment of four lab hosts, and a social-engineering attack chain built in an isolated lab. Each part ends with what defenders should do about it.

> **Scope and ethics:** The reconnaissance in Part 1 was done through a **Bugcrowd** bug-bounty program. It combined passive OSINT with **limited active reconnaissance**, all within the program's published scope and rules of engagement: no data was accessed, modified, or deleted, and no service was disrupted. The target company is not named and no findings are disclosed here. Parts 2 and 3 were done only against lab systems we were authorized to test. This repo describes methods; it contains **no working payloads or exploit code**.

---

## Part 1: Bug-bounty reconnaissance of a Fortune 1000 company

**Goal:** map the external attack surface of a real company, assess the risk of what's exposed, and report it, staying inside the bug-bounty program's scope. Completed individually.

### Method

**Phase 1: Scoping**
- Chose a program with a reasonable rules-of-engagement policy that explicitly allowed reconnaissance.
- Recorded in-scope and out-of-scope assets before testing anything; customer instances and third-party apps were off-limits.

**Phase 2: Passive reconnaissance**
| Technique | Tools |
|---|---|
| Search-engine dorking for exposed documents and admin pages | Google operators (`site:`, `filetype:`, `intitle:`, `inurl:`, `allintext:`) |
| Historical content | Wayback Machine |
| Metadata review of the company's public PDFs | EXIF metadata viewer |
| Org mapping of the IT/security team; review of staff social media for technical disclosures | LinkedIn, X, Instagram, TheOrg |
| Search of the company's public code for leaked credentials or API keys | GitHub |
| Domain registration and DNS records | WHOIS, DNS lookups |
| Subdomain discovery through **certificate transparency logs** | Censys |
| Internet-exposed services and known vulnerabilities | Shodan |
| Email, host, and IP harvesting | theHarvester |
| Breach and leak exposure | Have I Been Pwned, paste sites |

**Phase 3: Limited active reconnaissance (within program rules)**
| Technique | Tools |
|---|---|
| Subdomain and virtual-host enumeration | Sublist3r |
| Web technology fingerprinting and HTTP header analysis | WhatWeb, HTTP header review |
| Port scanning and service enumeration | Nmap |
| SSL/TLS configuration review | sslscan |
| Directory and API-documentation discovery | gobuster, manual Swagger/OpenAPI path checks |
| JavaScript endpoint discovery | LinkFinder |
| robots.txt and sitemap review | wget |

**Phase 4: Analysis and reporting**
- Built an asset inventory (domains, subdomains, IPs, services) and an attack-surface map in **Maltego**.
- Scored each potential attack vector on a **5×5 likelihood × impact risk matrix**.
- Assessed social-engineering potential and third-party risk.

### Outcome
The target was well hardened: dorking surfaced only documents that were intentionally public, the public repositories contained no leaked secrets, staff social media disclosed nothing about internal systems, and directory and API discovery found nothing exposed. One possible configuration weakness was flagged for further investigation (details withheld).

### Defender takeaways
- **Certificate transparency is public.** Every subdomain you get a certificate for is discoverable, so internal hostnames shouldn't need public certificates.
- **Check what your public documents' metadata reveals** (authors, software versions, internal paths) before publishing them.
- **Staff discipline on social media keeps social-engineering risk low.** Here it left attackers almost nothing to work with.
- Scan your own public repositories for secrets (e.g., GitHub secret scanning).

---

## Part 2: Enumeration and vulnerability assessment of four lab hosts (lab only)

**Goal:** fingerprint four target hosts, identify every service and version, map them to known CVEs, and recommend fixes for high-severity findings.

### Method
- **OS fingerprinting** with Nmap OS detection, aggressive scans (`-A`), and `--osscan-guess`, checked against service banners and web pages (`curl`).
- **Full TCP port scans** (all 65,535 ports) with **service and version detection** (`-sV`).
- **Vulnerability mapping** with the Nmap **vulners** NSE script, then research of individual CVEs.
- Reported only findings with an estimated **CVSS ≥ 7.0** (High/Critical), with a remediation for each.

### Findings

| Host | Operating system | Open ports | Top findings (estimated CVSS) | Remediation |
|---|---|---|---|---|
| A | Windows Server 2019 | 14 | RDP exposed to the internet (9.0, e.g. CVE-2019-0708 "BlueKeep"); SMB on 445 (8.5, e.g. CVE-2017-0143 "EternalBlue"); MS SQL Server on 1433 (8.0) | Put RDP behind a VPN with MFA and account lockout; block 445 and 1433 at the firewall and disable SMBv1 |
| B | CentOS Stream | 14 | Memcached reachable externally (7.0); OpenSSH exposed (7.0) | Bind Memcached to localhost; require SSH keys / MFA and restrict SSH by source IP |
| C | Ubuntu 22.04 LTS | 31 | Samba remote code execution (CVE-2017-7494, "SambaCry"); large attack surface including Redis, MongoDB, LDAP, MySQL, and PostgreSQL | Update Samba; close every service that doesn't need to be reachable |
| D | Android (x86) | 10 | OpenSSH code execution via ProxyCommand (CVE-2025-61984, CVE-2025-61985); Android Debug Bridge (5555) also exposed | Update OpenSSH; don't expose ADB to the network |

### Lesson learned
**Don't trust OS fingerprinting blindly.** Nmap's `--osscan-guess` labeled Host D as Linux; further checks of its services showed it was actually Android. Always confirm a fingerprint against what the services themselves reveal.

### Defender takeaways
- **Remote-access and database services (RDP, SMB, SQL, Memcached, Redis) should never face the internet.** Most of the highest-severity findings came from those.
- Outdated, version-disclosing services are the easiest findings. Patch them and suppress version banners.
- Moving a service to a non-standard port doesn't hide it; a full port scan with version detection still identifies it.
- Every open port adds attack surface: Host C's 31 open ports produced far more CVE matches than could be listed in the report.

---

## Part 3: Social-engineering attack chain (lab only)

**Goal:** show how a phishing email can lead to remote access on a host with antivirus running, then work out how to detect and stop it.

```mermaid
flowchart LR
    A["Phishing email<br/>with pretext"] --> B["User opens<br/>Office document"]
    B --> C["Pretext persuades user<br/>to click 'Enable Content'"]
    C --> D["Macro runs<br/>encoded command"]
    D --> E["Reverse shell connects<br/>outbound to attacker"]
```

### What it showed
- **A believable pretext was the key step.** The technical payload depended on the user clicking *Enable Content*.
- **Antivirus stayed enabled and did not stop the Base64-encoded payload.** Encoding isn't encryption, but it was enough to avoid signature-based detection.
- **A reverse shell gets past inbound firewall rules** because the victim opens the connection outbound.
- The user saw **no warning** after the payload ran.

### Detection and defense
| Layer | Control |
|---|---|
| Email | Gateway filtering and sandboxing of macro-enabled attachments |
| Endpoint config | **Block macros in files from the internet** (Group Policy / Microsoft 365 default) |
| Endpoint detection | **EDR with behavioral detection**: Office spawning a script interpreter is a strong signal even when the payload is encoded |
| Logging | Script block logging; alert on long Base64 command-line arguments |
| Network | Egress filtering; alert on unexpected outbound connections from workstations |
| Execution control | Application allowlisting |
| People | Phishing-awareness training focused on "Enable Content" pretexts |

---

## Tools
**Recon:** Google dorking, Wayback Machine, EXIF metadata viewer, WHOIS/DNS, Censys, Shodan, theHarvester, Have I Been Pwned, Sublist3r, WhatWeb, sslscan, gobuster, LinkFinder, Maltego
**Enumeration:** Nmap (OS detection, `-A`, `-sV`, full port scans, vulners NSE), curl, CVE/CVSS research
**Social engineering:** Microsoft Office macros, reverse-shell listener, Kali Linux
