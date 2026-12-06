# Week 2 — Footprinting & Network Scanning

**NetworkWalks Cybersecurity Internship | Batch B084**  
**Author:** Kevin Shyaka  
**Modules:** W2-PM1 (Footprinting) and W2-PM5 (Zenmap Network Scanning)

This repository is being used to document the Week 2 practical work on domain footprinting and authorized local-network discovery. It will contain the commands used, observations from the practical exercises, screenshots, and the final report.

> **Authorization and evidence note:** Reconnaissance of `networkwalks.com` must remain within the scope authorized by NetworkWalks. Network scanning must be limited to a network you own or have explicit permission to test. Results and screenshots in this repository will be added from our own lab work; another student's report is a reference for the task structure only, not evidence of work performed by the author.

## Objectives

- Collect basic domain-registration information with WHOIS.
- Identify publicly observable web technologies with WhatWeb.
- Resolve the domain using `nslookup`.
- Inspect HTTP response headers with cURL.
- Check for a Web Application Firewall using WAFW00F.
- Enumerate DNS records using DNSRecon.
- Identify the local IP address and subnet for an authorized lab network.
- Use Zenmap/Nmap host discovery to identify responding hosts.
- Record IP/MAC information where the scan output provides it.
- Generate and document a network topology.

## Lab scope and environment

| Item | Details |
|---|---|
| Training target | `networkwalks.com` — only within the assigned/authorized training scope |
| Local scanning target | **To be confirmed from the author's own lab** |
| Footprinting platform | Kali Linux |
| Network discovery tool | Zenmap / Nmap |
| Host configuration tool | Windows CMD or the relevant system network utility |

Do not copy the reference student's local subnet or scan results into this report. Record the subnet shown by your own machine before scanning.

## Tools

| Tool | Purpose |
|---|---|
| WHOIS | Domain registration and name-server information |
| WhatWeb | Web technology fingerprinting |
| nslookup | DNS resolution |
| cURL | HTTP response-header inspection |
| WAFW00F | Web Application Firewall detection |
| DNSRecon | DNS record enumeration |
| Zenmap / Nmap | Authorized local host discovery and topology visualization |

---

## Part 1 — W2-PM1: Footprinting

Run the following commands in the authorized training environment. Save the terminal output and capture screenshots after checking that no credentials, cookies, session tokens, or private values are visible.

### 1. WHOIS

```bash
whois networkwalks.com
```

**Purpose:** Review public domain-registration information such as registrar, registration dates, status, and name servers.

**Our observation:** _Pending our own command output._

**Evidence:** `W2-PM1/screenshots/01-whois.png`

### 2. WhatWeb

```bash
whatweb networkwalks.com
```

**Purpose:** Identify technologies and components that the website publicly exposes.

**Our observation:** _Pending our own command output. Detected software is not automatically a vulnerability._

**Evidence:** `W2-PM1/screenshots/02-whatweb.png`

### 3. DNS lookup

```bash
nslookup networkwalks.com
```

**Purpose:** Record the DNS resolver and address returned at the time of the query.

**Our observation:** _Pending our own command output._

**Evidence:** `W2-PM1/screenshots/03-nslookup.png`

### 4. HTTP response headers

```bash
curl -I https://networkwalks.com
```

**Purpose:** Inspect the HTTP status and response headers without downloading the full page.

**Our observation:** _Pending our own command output. Do not publish Set-Cookie values._

**Evidence:** `W2-PM1/screenshots/04-curl-headers.png`

### 5. WAF detection

```bash
wafw00f https://networkwalks.com
```

**Purpose:** Check whether a Web Application Firewall is detected.

**Our observation:** _Pending our own command output. WAF detection does not prove that an application is secure or insecure._

**Evidence:** `W2-PM1/screenshots/05-wafw00f.png`

### 6. DNS enumeration

```bash
dnsrecon -d networkwalks.com
```

**Purpose:** Review DNS records such as SOA, NS, A, MX, TXT, and SRV where returned.

**Our observation:** _Pending our own command output. Redact verification tokens and other sensitive values._

**Evidence:** `W2-PM1/screenshots/06-dnsrecon.png`

---

## Part 2 — W2-PM5: Network Scanning with Zenmap

This part must use the author's own authorized lab network. First identify the active network configuration; do not assume the example subnet in another student's report is yours.

### 1. Identify the local IP address and subnet

On Windows, run:

```cmd
ipconfig
```

Record the active adapter's IPv4 address, subnet mask, and default gateway. Calculate the correct network range before scanning.

**Our network/subnet:** _Pending local configuration._

**Evidence:** `W2-PM5/screenshots/01-local-ip-and-subnet.png`

### 2. Install and open Zenmap

Install Zenmap from the official Nmap distribution appropriate for the system. Record the version and capture the installed application.

**Evidence:** `W2-PM5/screenshots/02-zenmap-installation.png`

### 3. Perform host discovery

Use the actual authorized subnet identified in the previous step. The general Nmap command is:

```bash
nmap -sn <your-authorized-subnet>
```

The `-sn` option performs host discovery without a port scan. In Zenmap, the equivalent scan can be configured through the profile/command field.

**Our command and result:** _Pending our own scan._

**Evidence:** `W2-PM5/screenshots/03-host-discovery.png`

### 4. Record discovered hosts

Complete this table from the actual scan output. Do not guess missing MAC addresses or vendor names.

| Host | IP address | MAC address | Status / notes |
|---|---|---|---|
| 1 | Pending | Pending / not shown | Pending |
| 2 | Pending | Pending / not shown | Pending |

**Total addresses scanned:** _Pending_  
**Live hosts discovered:** _Pending_

### 5. Generate the network topology

Use Zenmap's Topology view to visualize the hosts discovered in the authorized lab. Export the topology if the practical requires a saved file.

**Evidence:** `W2-PM5/screenshots/04-network-topology.png`  
**Exported topology:** `W2-PM5/topology/Network-Topology.pdf`

---

## Findings and recommendations

The findings section will be completed after collecting our own evidence. Distinguish between:

- **Observation:** What the tool actually returned.
- **Potential impact:** Why the observation may matter.
- **Risk:** A reasoned assessment, not an automatic label based only on a tool result.
- **Recommendation:** A practical defensive action.

A detected technology, exposed IP address, DNS record, or live host is not by itself proof of a vulnerability. No exploitation or vulnerability validation is claimed in this project.

## Evidence structure

Add screenshots using the filenames referenced above:

```text
.
├── README.md
├── W2-PM1/
│   └── screenshots/
│       ├── 01-whois.png
│       ├── 02-whatweb.png
│       ├── 03-nslookup.png
│       ├── 04-curl-headers.png
│       ├── 05-wafw00f.png
│       └── 06-dnsrecon.png
└── W2-PM5/
    ├── screenshots/
    │   ├── 01-local-ip-and-subnet.png
    │   ├── 02-zenmap-installation.png
    │   ├── 03-host-discovery.png
    │   └── 04-network-topology.png
    └── topology/
        └── Network-Topology.pdf
```

## Key learning outcomes

After completing the practicals, this section will summarize what was learned about domain footprinting, DNS and web reconnaissance, interpreting HTTP headers, identifying WAFs, subnet discovery, host discovery, and documenting network evidence accurately.

## Author

**Kevin Shyaka**  
NetworkWalks Cybersecurity Internship — Batch B084

**Repository:** https://github.com/Hoodk123/networkwalks-b084-week-2
