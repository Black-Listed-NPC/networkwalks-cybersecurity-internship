# PENETRATION TESTING REPORT

### Footprinting & Network Scanning Phases
**W2-PM-FINAL | CYBERSECURITY | NETWORKWALKS**

| Field | Detail |
|---|---|
| Pentester Name (Cybersecurity Professional) | Yash Kumar Kumawat |
| Program/Batch | B084D-Networkwalks |
| Date | 14 November 2026 |
| Modules completed | W2-PM4 (theHarvester based Footprinting)<br>W2-PM5 (Zenmap based Network Scanning)<br>W2-PM-FINAL (Report) |
| Target(s) | networkwalks.com (footprinting)<br>My own lab network 192.168.46.0/24 (scanning) |
| Testing platform | Kali Linux VM on VMware |
| Authorization | Letter of Authorization (see [Letter-of-Authorization.md](Letter-of-Authorization.md)) |

---

## Table of Contents
1. [Executive Summary](#1-executive-summary)
2. [Scope and Rules of Engagement](#2-scope-and-rules-of-engagement)
3. [Methodology](#3-methodology)
4. [W2-PM4: Footprinting with theHarvester](#4-w2-pm4-footprinting-with-theharvester)
5. [W2-PM5: Network Scanning with Zenmap](#5-w2-pm5-network-scanning-with-zenmap)
6. [Summary of Findings](#6-summary-of-findings)
7. [Recommendations](#7-recommendations)
8. [Conclusion and Lessons Learned](#8-conclusion-and-lessons-learned)

---

## 1. Executive Summary

This report covers the first two phases of a penetration test, **Reconnaissance (Footprinting)** and **Scanning**, which I carried out as part of the Week 2 project work for the Networkwalks Cybersecurity Internship.

In the footprinting phase I used **theHarvester** on Kali Linux to passively collect public information about networkwalks.com from search engines, certificate transparency logs and public DNS datasets. Nothing was sent to the target's servers.

In the scanning phase I used **Zenmap** (the GUI for Nmap) against my own lab network (192.168.46.0/24) to discover live hosts, open ports, running services and operating systems. Scanning was kept to my own network because that's what the authorization letter allows.

Main takeaways:
- theHarvester found **16 host records** for networkwalks.com, including **cpanel, webmail, webdisk, mail, autodiscover, cpcalendars and cpcontacts** subdomains. All of them resolve to a single IP, **192.232.216.135**. No email addresses or people were found.
- The subdomain names show that the website runs on **cPanel-based hosting**, and that the cPanel, Webmail and WebDisk login portals are reachable from the internet.
- Zenmap found **4 live hosts** on my lab network (192.168.46.0/24), all VMware virtual components plus my Kali VM. **No open TCP ports** were found. Two hosts silently drop all traffic (firewalled), and the gateway only shows DNS (53/tcp) as filtered, so the lab network has a very small attack surface.
- No exploitation was attempted. Everything stayed within information gathering and discovery, as required by the scope.

---

## 2. Scope and Rules of Engagement

**In scope**
- `networkwalks.com` and its public DNS records (passive footprinting only)
- My own lab network `192.168.46.0/24`, which I own and control

**Out of scope**
- Any other domain, IP or network not listed above
- Exploitation, brute force, DoS, social engineering, or accessing/modifying any data

**Testing date:** 14 November 2026

All work was done under the signed Letter of Authorization included in this repo.

---

## 3. Methodology

I followed the standard pentest phases and only went as far as phase 2:

| Phase | Name | Done in this report? |
|---|---|---|
| 1 | Reconnaissance / Footprinting | Yes (theHarvester) |
| 2 | Scanning & Enumeration | Yes (Zenmap) |
| 3 | Gaining Access | No |
| 4 | Maintaining Access | No |
| 5 | Covering Tracks / Reporting | Reporting only |

**Tools used**

| Tool | Version | Purpose |
|---|---|---|
| theHarvester | 4.11.1 | Passive OSINT: emails, subdomains, hosts, IPs |
| Nmap / Zenmap | Nmap 7.99 | Host discovery, port & service scan, OS detection |
| Kali Linux | VMware VM | Testing platform |

---

## 4. W2-PM4: Footprinting with theHarvester

### 4.1 Objective
Find out how much information about networkwalks.com is publicly available without touching the target directly. This is usually the first thing a real attacker does, because it's quiet and leaves no logs on the target.

### 4.2 About the tool
theHarvester is an OSINT tool that comes pre-installed on Kali. It queries public sources such as search engines, certificate transparency logs (crt.sh) and DNS databases, and collects:
- email addresses
- subdomains and hostnames
- IP addresses
- employee names (when available)

### 4.3 Steps performed

**Step 1: Checked the tool version and options**
```bash
theHarvester -h
```
The banner shows **theHarvester 4.11.1**. The `-b` option lists all supported sources. Many of them (Shodan, Hunter, SecurityTrails, etc.) need API keys, so I stuck to the free ones.

![theHarvester help](screenshots/01-harvester-help.png)

**Step 2: Ran theHarvester against networkwalks.com using several free sources**
```bash
theHarvester -d networkwalks.com -l 500 -b crtsh,duckduckgo,yahoo,hackertarget,rapiddns,dnsdumpster
```
- `-d` target domain
- `-l` limit the number of results
- `-b` data sources to search

DNSDumpster was skipped automatically because it now needs an API key (`[!] Missing API key for DNSDumpster`). The other five sources ran fine.

![theHarvester scan](screenshots/02-harvester-scan.png)

**Step 3: Ran it again and saved the results to a file**
```bash
theHarvester -d networkwalks.com -l 500 -b crtsh,duckduckgo,hackertarget,rapiddns -f harvester_networkwalks
```
Both runs returned the same 16 hosts. The `-f` option saved them as XML and JSON (`harvester_networkwalks.xml / .json`) for later reference.

![theHarvester results saved](screenshots/03-harvester-results.png)

### 4.4 Results

| Category | What was found |
|---|---|
| Emails | None found |
| People | None found |
| IPs (separate section) | None found |
| Hosts found | 16 records |

**Subdomains and what they resolve to**

| Subdomain | Resolves to | What it is |
|---|---|---|
| networkwalks.com | mail.networkwalks.com | Main domain |
| mail.networkwalks.com | 192.232.216.135 / 64:ff9b::c0e8:d887 | Mail server |
| webmail.networkwalks.com | networkwalks.com / mail.networkwalks.com | Webmail login (Roundcube/Horde via cPanel) |
| cpanel.networkwalks.com | networkwalks.com / mail.networkwalks.com | cPanel hosting control panel login |
| webdisk.networkwalks.com | 192.232.216.135 / 64:ff9b::c0e8:d887 | cPanel Web Disk (WebDAV file access) |
| autodiscover.networkwalks.com | 192.232.216.135 / 64:ff9b::c0e8:d887 | Email client auto-configuration |
| cpcalendars.networkwalks.com | 192.232.216.135 | cPanel calendar service (CalDAV) |
| cpcontacts.networkwalks.com | 192.232.216.135 | cPanel contacts service (CardDAV) |

### 4.5 Analysis
- **Single IP for everything:** every subdomain points to **192.232.216.135**, so the website, mail and control panel are all on one server, which looks like a typical shared/cPanel hosting setup. If that one server goes down or gets compromised, everything goes with it.
- **The IPv6 address isn't really IPv6:** `64:ff9b::c0e8:d887` uses the well-known NAT64 prefix (64:ff9b::/96). The last part, `c0e8:d887`, is just 192.232.216.135 written in hex (c0=192, e8=232, d8=216, 87=135). So it's the same IPv4 server, translated by the DNS resolver on my network, not a separate IPv6 host.
- **Hosting software exposed:** the cpanel, webdisk, cpcalendars and cpcontacts names give away that the hosting uses **cPanel**. An attacker now knows exactly which login pages to target (cPanel on 2083, Webmail on 2096, WebDisk on 2078) and could look for cPanel-specific vulnerabilities.
- **Login portals are public:** cPanel and Webmail are reachable by anyone, which makes them possible targets for password guessing or credential stuffing if strong passwords and 2FA aren't used.
- **No emails found:** this is good. The free sources didn't find any staff email addresses, so there's less phishing exposure from this angle.
- **Sources matter:** most of the results came from crt.sh and the DNS sources. The search engines (DuckDuckGo, Yahoo) didn't add anything, so using several `-b` sources together is important.

---

## 5. W2-PM5: Network Scanning with Zenmap

### 5.1 Objective
Discover what's running on my own lab network: which devices are alive, which ports are open, and what services and OS they're running. Then think about which of those would be a risk if an attacker got onto the same network.

### 5.2 About the tool
Zenmap is the official graphical front-end for Nmap. It has ready-made scan profiles (Ping scan, Quick scan, Intense scan, etc.), shows the exact Nmap command for each profile, and has a Topology tab that draws a map of the network.

### 5.3 Finding my own IP and subnet
```bash
ip a
```
My Kali VM's IP is **192.168.46.128/24** on `eth0`. The MAC address starts with `00:0c:29`, which belongs to VMware, so this is the VMware virtual network. The subnet to scan is therefore **192.168.46.0/24**.

![ip a output](screenshots/04-ip-a.png)

Checked the Nmap version:
```bash
nmap --version
```
**Nmap 7.99**

![nmap version](screenshots/05-nmap-version.png)

Then launched Zenmap as root, because OS detection and SYN scans need root privileges:
```bash
sudo zenmap
```
The terminal shows some Python/GTK deprecation warnings, but they're harmless and the GUI opens normally.

![Zenmap window](screenshots/06-zenmap-window.png)

### 5.4 Scans performed

**Scan 1: Ping scan (host discovery)**
Profile: *Ping scan*
```bash
nmap -sn 192.168.46.0/24
```
This only checks which hosts are alive (ARP on the local subnet), without scanning ports. It found **4 hosts up out of 256 addresses in 3.01 seconds**.

![Zenmap ping scan](screenshots/07-zenmap-ping-scan.png)

**Scan 2: Quick scan**
Profile: *Quick scan*
```bash
nmap -T4 -F 192.168.46.0/24
```
Scans the 100 most common ports on every live host.

![Zenmap quick scan](screenshots/08-zenmap-quick-scan.png)

**Scan 3: Intense scan on the gateway (192.168.46.2)**
Profile: *Intense scan*
```bash
nmap -T4 -A -v 192.168.46.2
```
`-A` turns on OS detection, version detection, NSE script scanning and traceroute. I picked 192.168.46.2 because it's the default gateway and the only host that answered with closed ports (resets) instead of silently dropping everything, so it gave the most to look at. Nmap loaded 158 NSE scripts, ran a SYN stealth scan on 1000 ports, and finished in 9.24 seconds.

![Zenmap intense scan part 1](screenshots/09-zenmap-intense-scan-1.png)
![Zenmap intense scan part 2](screenshots/09-zenmap-intense-scan-2.png)

**Ports / Hosts and Topology tabs**

![Zenmap ports and hosts](screenshots/10-zenmap-ports-hosts.png)
![Zenmap topology](screenshots/11-zenmap-topology.png)

### 5.5 Results

**Live hosts discovered**

| # | IP Address | MAC Address | Vendor | What it is |
|---|---|---|---|---|
| 1 | 192.168.46.1 | 00:50:56:C0:00:08 | VMware | VMnet8 virtual adapter on my host PC |
| 2 | 192.168.46.2 | 00:50:56:F9:CC:6F | VMware | VMware NAT gateway / DNS forwarder (default gateway) |
| 3 | 192.168.46.128 | 00:0c:29:88:be:5e | VMware | My Kali Linux VM (scanner) |
| 4 | 192.168.46.254 | 00:50:56:E8:0D:B8 | VMware | VMware DHCP server |

**Port scan results**

| Host | Quick scan (top 100) | Intense scan (top 1000) |
|---|---|---|
| 192.168.46.1 | All 100 ports **filtered** (no response) | Not run |
| 192.168.46.2 | 99 closed (reset), **53/tcp filtered (domain)** | 999 closed (reset), **53/tcp filtered (domain)** |
| 192.168.46.254 | All 100 ports **filtered** (no response) | Not run |

**OS detection (Intense scan on 192.168.46.2):**
- `No OS matches for host`. Nmap warned the result is unreliable because it *could not find at least 1 open and 1 closed port*.
- Network distance: **1 hop**. Traceroute shows 192.168.46.2 reached directly in 0.36 ms.

### 5.6 Analysis
- **Small, clean network:** only 4 hosts are alive, and all of them are VMware components plus my own Kali. Since the Kali VM uses VMware **NAT mode**, it sits on its own private virtual network, so my real home devices and the other lab VMs aren't visible from here.
- **No open ports anywhere:** none of the hosts had an open TCP port in the scanned ranges, so no services are exposed to other machines on this subnet. That's a good security result.
- **Filtered vs closed:** 192.168.46.1 and .254 dropped every probe ("no-response"), which means a firewall is silently discarding packets. On .1 that's the Windows Firewall on my host PC. The gateway (.2) instead sent back TCP resets ("closed"), so it's reachable but nothing is listening on those ports.
- **53/tcp filtered on the gateway:** the VMware NAT device acts as the DNS forwarder for the VMs. Normal DNS uses UDP 53, so TCP 53 being filtered is expected and not a problem.
- **OS detection failed:** Nmap needs at least one open and one closed port to fingerprint an OS reliably. With no open ports, it couldn't match an OS. This showed me that a well-filtered host also hides its OS from attackers.
- **Topology:** the Topology tab shows all four hosts one hop away from localhost (my Kali) on a single flat subnet, with no routers in between.

---

## 6. Summary of Findings

| ID | Finding | Module | Severity | Notes |
|---|---|---|---|---|
| F-01 | cPanel, Webmail and WebDisk login portals publicly discoverable | PM4 | Medium | Targets for password guessing/credential stuffing; reveals hosting software |
| F-02 | All services (web, mail, panel) hosted on a single IP 192.232.216.135 | PM4 | Low | Single point of failure; origin server IP is exposed |
| F-03 | 16 host records enumerable from public sources (crt.sh, DNS) | PM4 | Informational | Expands an attacker's knowledge of the attack surface |
| F-04 | No email addresses found via free OSINT sources | PM4 | Informational (positive) | Lower phishing exposure |
| F-05 | 4 live hosts discovered on 192.168.46.0/24 via ARP ping scan | PM5 | Informational | Any device on the same subnet can map the network in seconds |
| F-06 | No open TCP ports found on any host; .1 and .254 fully filtered | PM5 | Informational (positive) | Host/VMware firewalls are dropping unsolicited traffic |
| F-07 | 53/tcp (DNS) filtered on gateway 192.168.46.2 | PM5 | Informational | Expected for the VMware NAT DNS forwarder |
| F-08 | OS fingerprinting not possible (no open ports) | PM5 | Informational (positive) | Hosts don't leak OS details to a scanner |

---

## 7. Recommendations

**For networkwalks.com (footprinting findings)**
1. Enable **2FA** on cPanel and Webmail accounts and enforce strong, unique passwords.
2. Turn on cPanel's brute-force protection (**cPHulk**) and, if possible, restrict cPanel/WHM access to known IP addresses.
3. Disable services that aren't used, e.g. Web Disk, CalDAV/CardDAV (cpcalendars, cpcontacts), and remove their DNS records.
4. Consider putting the website behind a CDN/WAF so the origin server IP isn't exposed directly.
5. Review DNS records regularly and remove old or unused subdomains.

**For my lab network (scanning findings)**
1. Keep the Windows Firewall on the host PC turned on. It's the reason 192.168.46.1 showed every port as filtered.
2. Keep attack/testing VMs like Kali on NAT or host-only networks so they're isolated from the real home LAN, unless a test needs bridged access.
3. Don't open services on the VMs unless needed, and firewall any that are.
4. Re-scan periodically, including a UDP scan (`nmap -sU`), since this test only covered TCP.
5. For a fuller assessment, scan the other lab VMs (Windows 10, Ubuntu) after putting them on the same network as Kali.

---

## 8. Conclusion and Lessons Learned

This week showed how much can be learned about a target before even touching it. With one command, theHarvester gave me 16 host records for networkwalks.com. Just from the subdomain names I could tell the site runs on cPanel hosting, that web, mail and the control panel all share one IP, and where the login pages are. That's exactly what an attacker would use to plan the next step.

Zenmap was the opposite: active scanning. So I kept it to my own lab network. On my VMware NAT network it found 4 devices in about 3 seconds, and showed that none of them had open ports. The difference between *filtered* (firewall dropping packets) and *closed* (host replying with a reset) became much clearer once I saw both in real results. The Topology tab was really helpful for visualising the network.

Things I learned:
- Passive recon (theHarvester) only uses public information, but active scanning (Nmap/Zenmap) needs permission first, which is why the Letter of Authorization matters.
- Using several data sources in theHarvester gives much better results than relying on one, and some sources (DNSDumpster, Shodan, Hunter) now need API keys.
- An address like `64:ff9b::c0e8:d887` can look like a separate IPv6 host but is actually a NAT64 translation of the same IPv4 address, so results always need to be checked, not just copied.
- Zenmap shows the actual Nmap command for every profile, which is a good way to learn Nmap flags.
- OS detection needs at least one open and one closed port. On a well-firewalled host it fails, which is actually a good thing from the defender's side.
- The intense scan (`-A`) is noisy and slow, so it's better to start with a ping scan and only go deeper on interesting hosts.

---

### References
- Networkwalks Week 2 Project Modules and video guides (W2-PM4, W2-PM5)
- theHarvester: https://github.com/laramies/theHarvester
- Nmap / Zenmap documentation: https://nmap.org/book/zenmap.html
- RFC 6052 (NAT64 well-known prefix 64:ff9b::/96)
