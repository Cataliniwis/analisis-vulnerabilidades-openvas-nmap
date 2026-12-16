# 🔍 Vulnerability Assessment and Mitigation: Nmap + Greenbone/OpenVAS

[![Kali Linux](https://img.shields.io/badge/Kali_Linux-557C94?logo=kalilinux&logoColor=white)](https://www.kali.org/)
[![Nmap](https://img.shields.io/badge/Nmap-NSE-4682B4)](https://nmap.org/)
[![OpenVAS](https://img.shields.io/badge/Greenbone-OpenVAS-66C430)](https://www.openvas.org/)
[![CVSS](https://img.shields.io/badge/CVSS-v3.1-red)](https://www.first.org/cvss/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-Completed-success)]()

> End-to-end vulnerability assessment of two lab servers that simulate the **sales** and **inventory** systems of a distributor: reconnaissance, automated scanning, severity rating, **mitigation** and a **follow-up scan** to measure before and after.

> 🔒 The case study is based on a real company. It is referred to here as **"the distributor"** and all IP addresses are generic. **All testing was done on isolated virtual machines, never on the company's systems.**

---

## 📋 Table of contents

- [Scenario](#-scenario)
- [Methodology](#-methodology)
- [Findings](#-findings)
- [Mitigations applied](#️-mitigations-applied)
- [Before vs. after](#-before-vs-after)
- [Repository structure](#-repository-structure)
- [Lessons learned](#-lessons-learned)
- [Author](#-author)

---

## 🎯 Scenario

```mermaid
flowchart LR
    K[Kali Linux<br/>Nmap · Greenbone/OpenVAS] -- "Isolated Host-only network" --> A[APP-SALES-LAB<br/>Sales server<br/>Legacy Linux]
    K -- "Isolated Host-only network" --> S[STOCK-LAB<br/>Inventory server<br/>Ubuntu]
```

| Asset | Simulated role | Initial surface |
|---|---|---|
| **APP-SALES-LAB** | Sales application | Dozens of exposed services, unsupported OS |
| **STOCK-LAB** | Inventory management | SSH only (22/tcp) |

---

## 🧭 Methodology

1. **Reconnaissance with Nmap:** full TCP port sweep (`-sV -p-`) and targeted verification with NSE scripts (`ftp-anon`, `http-headers`, `smb-protocols`, `smb-security-mode`, `nfs-showmount`, `nfs-ls`, `ssh2-enum-algos`, `ssh-auth-methods`).
2. **Automated scanning with Greenbone/OpenVAS:** *Full and fast* profile, all TCP ports plus the top 100 UDP, max 4 concurrent NVTs per host, and a **QoD ≥ 70%** filter.
3. **Severity rating** using two criteria:
   - **CVSS** severity from the scanner when QoD was ≥ 70%.
   - A **Probability × Impact (1–3) matrix** for configurations I confirmed with Nmap:

| P \ I | Low (1) | Medium (2) | High (3) |
|---|---|---|---|
| **High (3)** | Medium (3) | High (6) | Critical (9) |
| **Medium (2)** | Low (2) | Medium (4) | High (6) |
| **Low (1)** | Low (1) | Low (2) | Medium (3) |

4. **Mitigation** of critical vulnerabilities with reversible, low-cost controls.
5. **Follow-up scan** with the same parameters, for comparison.

> I did not assign a CVE or CVSS score to any finding without sufficient evidence. Insecure configurations are reported as such.

---

## 🚨 Findings

**APP-SALES-LAB initial scan: 71 findings** (14 critical · 10 high · 41 medium · 6 low).
**STOCK-LAB: 3 low findings** (TCP Timestamps, ICMP Timestamp and 64-bit MAC in SSH).

| Finding | Port | Severity | Method |
|---|---|---|---|
| **Ingreslock** backdoor (unauthenticated root shell) | 1524/tcp | 🔴 Critical 10.0 | OpenVAS (QoD 99%) |
| **dRuby/DRb** RCE running as root | 8787/tcp | 🔴 Critical 10.0 | OpenVAS (QoD 99%) |
| **Tomcat** with default credentials | 8180/tcp | 🔴 Critical 10.0 | OpenVAS (QoD 98%) |
| Legacy **rexec / rlogin / rsh** services | 512–514/tcp | 🔴 Critical 10.0 | OpenVAS + Nmap |
| Obsolete **TWiki** (XSS and command execution) | 80/tcp | 🔴 Critical 10.0 | OpenVAS |
| **End-of-life** operating system | general | 🔴 Critical 10.0 | OpenVAS |
| **Telnet** without encryption | 23/tcp | 🟠 High (P2×I3 = 6) | Nmap + manual connection |
| **NFS** exporting `/` to any client | 2049/tcp | 🟠 High (P3×I2 = 6) | Nmap `nfs-showmount`/`nfs-ls` |
| **Anonymous FTP** enabled | 21/tcp | 🟡 Medium (P3×I1 = 3) | Nmap + `anonymous` login |
| **SMBv1** with signing disabled | 139, 445/tcp | 🟡 Medium (P2×I2 = 4) | Nmap NSE |
| HTTP headers leaking versions (Apache 2.2.8, PHP 5.2.4) | 80/tcp | 🟢 Low (P2×I1 = 2) | Nmap `http-headers` |

---

## 🛠️ Mitigations applied

I picked the **four critical vulnerabilities** that most easily gave remote execution and applied low-cost controls:

| # | Vulnerability | Measure | Verification |
|---|---|---|---|
| 1 | Ingreslock (1524/tcp) | Commented the entry in `/etc/inetd.conf` and restarted `xinetd` | Nmap: port **closed** |
| 2 | rexec (512/tcp) | Commented the `exec` entry in `/etc/inetd.conf` | `netstat` no listener + Nmap **closed** |
| 3 | dRuby (8787/tcp) | Commented the startup in `/etc/rc.local` and stopped the process | Nmap **closed** |
| 4 | Tomcat (8180/tcp) | Backed up `tomcat-users.xml`, changed the 3 passwords, validated the XML and restarted | `tomcat:tomcat` → **HTTP 401** |

📄 Commands and configuration snippets are in [`mitigaciones/`](./mitigaciones).

### Cost/benefit
All four measures are **low cost** (configuration changes, no licenses) and remove the highest-severity RCE paths. None of them replaces the **root fix**, which is to update or rebuild the obsolete OS and components.

---

## 📊 Before vs. after

| Severity | Initial | Follow-up | Change |
|---|---|---|---|
| 🔴 Critical | 14 | **8** | **−6** |
| 🟠 High | 10 | 10 | 0 |
| 🟡 Medium | 41 | 40 | −1 |
| 🟢 Low | 6 | 6 | 0 |
| **Total** | **71** | **64** | **−7 (−9.9%)** |

The four addressed findings **no longer appear** among the criticals in the follow-up report.

**Residual risk (explicitly acknowledged):**
- 8 criticals remain: unsupported OS, TWiki, vsftpd, Tomcat AJP (*Ghostcat*), DistCC, PostgreSQL and VNC.
- rlogin and rsh (513–514) were not addressed.
- Disabling Ingreslock does not rule out a prior compromise. The recommendation is to rebuild the server from a trusted image.

---

## 📁 Repository structure

```
.
├── README.md
├── LICENSE
├── docs/
│   └── comandos_reconocimiento.md   # Nmap/NSE commands used per finding
└── mitigaciones/
    ├── 01_ingreslock_rexec.md       # inetd.conf + xinetd
    ├── 02_druby.md                  # rc.local + stopping the process
    └── 03_tomcat_credenciales.md    # tomcat-users.xml
```

---

## 💡 Lessons learned

- ✅ **CVSS measures technical severity, not business risk.** Final prioritization considered each asset's role in the sales or inventory process.
- ✅ **Conclusions are based on evidence.** A passive or unverified finding is not presented as a confirmed vulnerability.
- ✅ **Validate each mitigation individually** (Nmap, HTTP 401), rather than trusting only that the scanner's total dropped.
- ✅ **Mitigating is not remediating.** Closing a port reduces exposure but does not fix an obsolete system.

---

## 👩‍💻 Author

**Catalina Rebolledo Rojas** · [@Cataliniwis](https://github.com/Cataliniwis)

*Vulnerability Assessment* course · Cybersecurity Technician
Instituto Profesional San Sebastián · 2026

---

## 📄 License

This project is distributed under the MIT License. See [LICENSE](./LICENSE).

---

> ⚠️ **Disclaimer:** academic work done only in an isolated, authorized lab. The name of the case-study company, IP addresses and credentials were omitted or replaced.
