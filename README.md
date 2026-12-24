<div align="center">

```
 ░█▀▀░▀█▀░█▀█░█░█░█▀▀░█▀▄░░░▄█░█░█░▀▄▀
 ░█░░░░█░░█▀▀░█▀█░█▀▀░█▀▄░░░░█░░█░░░█░
 ░▀▀▀░▀▀▀░▀░░░▀░▀░▀▀▀░▀░▀░░░░▀░░▀░░▀░
```

### Eldor Nabijonov &nbsp;·&nbsp; <sub>Penetration Tester &nbsp;·&nbsp; Full-Stack Developer</sub>

Hunting vulnerabilities in web apps · Shipping [cdi-practice.uz](https://cdi-practice.uz) · Writing it up

[![Portfolio](https://img.shields.io/badge/-cdi--practice.uz-00d9ff?style=flat&logo=firefox&logoColor=white&labelColor=0b1220)](https://cdi-practice.uz)
[![LinkedIn](https://img.shields.io/badge/-LinkedIn-0a66c2?style=flat&logo=linkedin&logoColor=white&labelColor=0b1220)](https://linkedin.com/in/eldor-nabijonov-6714852b7)
[![Telegram](https://img.shields.io/badge/-Telegram-24a1de?style=flat&logo=telegram&logoColor=white&labelColor=0b1220)](https://t.me/ne_th_y_ch)
[![Email](https://img.shields.io/badge/-Email-ea4335?style=flat&logo=gmail&logoColor=white&labelColor=0b1220)](mailto:eldornabijonov.2005@gmail.com)

</div>

---

### &nbsp;About

Offensive-security engineer and web developer based in Tashkent, Uzbekistan.
I find bugs, disclose them responsibly, and build the tools I wish I had
during engagements. Recently cut my teeth on real-world appsec by shipping,
breaking, and re-shipping [cdi-practice.uz](https://cdi-practice.uz) — a
production web app that doubles as my own appsec lab.

### &nbsp;What I'm working on now

| | |
|---|---|
| [**tracehost**](https://github.com/cipheryx/tracehost) | Authorized endpoint telemetry: Python agent + Flask dashboard with real-time credential-share detection, screenshot evidence, and Telegram alerts. |
| [**CDI-Practice**](https://github.com/cipheryx/CDI-Practice) | The code behind [cdi-practice.uz](https://cdi-practice.uz) — the appsec-lab-slash-side-project I actively harden. |
| [**writeups**](https://github.com/cipheryx/writeups) | Long-form advisories and research on bugs I've disclosed. |

### &nbsp;Published research · 13 CVEs

Coordinated disclosure via CNA **Turan Security** · [full list](https://dbu.gs/researchers/Eldor%20Nabijonov) · ranked **#3,568 of 63,552** on dbu.gs

| CVE | Product | One-line | CVSS |
|---|---|---|:---:|
| [`CVE-2026-159155`](https://www.cve.org/CVERecord?id=CVE-2026-159155) | **Netmaker** | Authorization bypass — `NET_ID` header swap lets any role modify foreign-network hosts | `8.3` |
| [`CVE-2026-71206`](https://github.com/cipheryx/CVE-2026-71206-PoC) | **Shiori** | JWT `CheckToken()` never re-fetched account state — deleted users kept access via "remember me" | `8.3` |
| [`CVE-2026-106056`](https://www.cve.org/CVERecord?id=CVE-2026-106056) | **Rundeck** | OS command injection on Windows nodes via broken `CLIUtils.quoteWindowsCMDArg()` | `7.5` |
| [`CVE-2026-105835`](https://www.cve.org/CVERecord?id=CVE-2026-105835) | **Planka** | 2FA bypass — no rate limit on `/verify-totp`, 10-min pending token brute-forceable | `7.4` |
| [`CVE-2026-71205`](https://github.com/cipheryx/CVE-2026-71205-PoC) | **changedetection.io** | No `/login` rate limit with single shared PBKDF2 password | `6.5` |
| [`CVE-2026-72585`](https://www.cve.org/CVERecord?id=CVE-2026-72585) | **Grafana** | Incomplete fix for CVE-2026-21724 — Editor can DELETE protected contact points | `6.5` |
| [`CVE-2026-105834`](https://www.cve.org/CVERecord?id=CVE-2026-105834) | **Rundeck** | Path traversal via `resources.source.N.config.file` absolute path | `6.5` |
| [`CVE-2026-71204`](https://github.com/cipheryx/CVE-2026-71204-PoC) | **changedetection.io** | `/settings` POST silently disables API auth when checkbox unticked | `6.2` |
| [`CVE-2026-73525`](https://www.cve.org/CVERecord?id=CVE-2026-73525) | **Hi.Events** | CSV formula injection in XLSX organizer exports via unauth ticket orders | `6.1` |
| [`CVE-2026-142257`](https://www.cve.org/CVERecord?id=CVE-2026-142257) | **Monica** | Stored XSS via `javascript:` URLs in Uploadcare `cdn_url` | `5.4` |
| [`CVE-2026-71203`](https://github.com/cipheryx/CVE-2026-71203-PoC) | **changedetection.io** | `/api/v1/full-spec` leaks OpenAPI schema unauthenticated | `5.3` |
| [`CVE-2026-73529`](https://www.cve.org/CVERecord?id=CVE-2026-73529) | **Plainpad** | Unbounded `POST /v1/sessions` — Laravel 11+ left throttle unattached | `5.3` |
| [`CVE-2026-73528`](https://www.cve.org/CVERecord?id=CVE-2026-73528) | **BookLore** | Missing `@CheckBookAccess` on 6 bookId endpoints reads foreign-library metadata | `4.3` |

### &nbsp;Stack

```
Languages      Python, JavaScript, PHP, Go, Bash
Web            Flask, FastAPI, React, PostgreSQL, SQLite
Offensive      Burp Suite, nmap, ffuf, sqlmap, Nuclei, Metasploit
Infra & Ops    Linux, Docker, nginx, systemd, Windows AD
Interests      Appsec, DLP, endpoint monitoring, CVE research
```

### &nbsp;Credentials

**CRTA** · **WEB-RTA** · **HPTC (RED-1)** · **RED-0** · **Fortinet NSE 1–4** · **TryHackMe Advent of Cyber 2025** · **HTB Master rank** (`E1dorb3k`, 10 machines, Mythical + Puppet Pro Labs)

### &nbsp;Stats

<div align="center">

![cipher.yx's GitHub stats](https://github-readme-stats.vercel.app/api?username=cipheryx&show_icons=true&theme=tokyonight&hide_border=true&bg_color=0b1220&title_color=00d9ff&icon_color=818cf8&text_color=e2e8f0)
![cipher.yx's top languages](https://github-readme-stats.vercel.app/api/top-langs/?username=cipheryx&layout=compact&theme=tokyonight&hide_border=true&bg_color=0b1220&title_color=00d9ff&text_color=e2e8f0)

</div>

<div align="center">
<sub>Responsible disclosure &nbsp;·&nbsp; Reach out before you need to.</sub>
</div>
