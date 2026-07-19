# 🔎 Reconnaissance Cheatsheet — Beginner Friendly (Kali Linux)

## Introduction

**Reconnaissance (Recon)** is the first phase of ethical hacking and penetration testing. It means collecting information about a target, such as:

- Domains
- IP addresses
- Subdomains
- Open services
- People and organizations
- Technologies used by the target

The goal is to build a clear picture of the target's **attack surface**.

Reconnaissance can be:

- **Passive Recon:** Collecting publicly available information without directly interacting with the target.
- **Active Recon:** Sending light probes, requests, or scans directly to the target.

> [!WARNING]
> Always get explicit permission before performing active reconnaissance or scanning.

---

## 🔖 Quick Legal Reminder

Do not scan systems that you do not own or do not have explicit permission to test.

Use safe and authorized practice targets such as:

- `scanme.nmap.org`
- Your own lab virtual machines
- TryHackMe labs
- Hack The Box labs
- Metasploitable or intentionally vulnerable systems

---

## Prerequisite — Install Core Tools

Run this command once to install the main reconnaissance tools on Kali Linux:

```bash
sudo apt update && sudo apt install -y whois dnsutils nmap curl jq git traceroute
```

Some additional tools, such as `theHarvester` and `subfinder`, may already be included in Kali Linux or may need to be installed separately.

---

## 01) Ping — Connectivity Check

```bash
ping -c 4 scanme.nmap.org
```

**Purpose:** Checks whether the host is reachable and measures network latency.

### Option Used

| Option | Meaning |
|---|---|
| `-c 4` | Send only 4 ping packets |

> [!NOTE]
> Some servers block ICMP ping requests. A failed ping does not always mean the server is offline.

---

## 02) Traceroute — Network Path and Hops

```bash
traceroute scanme.nmap.org
```

**Purpose:** Displays the intermediate routers, called **hops**, between your system and the target.

This can help identify:

- Network path
- Routing delays
- Approximate network location
- Where packet loss may be occurring

---

## 03) Whois — Domain Registration Information

```bash
whois example.com
```

**Purpose:** Retrieves publicly available domain registration metadata.

Possible information includes:

- Registrar name
- Domain creation date
- Domain expiry date
- Name servers
- Registration status
- Public contact details, when not privacy-protected

> [!NOTE]
> Many domain owners use privacy protection, so personal details may be hidden.

---

## 04) Dig — DNS A Record Lookup

```bash
dig example.com A +short
```

**Purpose:** Retrieves the IPv4 addresses associated with a domain.

### Options Used

| Option | Meaning |
|---|---|
| `A` | Request the IPv4 address record |
| `+short` | Display only the important result |

Multiple IP addresses may indicate:

- Load balancing
- CDN usage
- Multiple web servers
- High-availability infrastructure

### Other Useful DNS Queries

```bash
dig example.com MX +short
dig example.com NS +short
dig example.com TXT +short
```

| Record | Purpose |
|---|---|
| `MX` | Mail servers |
| `NS` | Authoritative name servers |
| `TXT` | Text records such as SPF, verification, or security policies |

---

## 05) theHarvester — Passive OSINT Collection

```bash
theHarvester -d example.com -b bing
```

**Purpose:** Collects publicly available information such as:

- Email addresses
- Hosts
- Subdomains
- Public IP addresses
- Search-engine results

### Options Used

| Option | Meaning |
|---|---|
| `-d example.com` | Target domain |
| `-b bing` | Use Bing as the data source |

> [!NOTE]
> Search-engine support can change between versions. Check available sources using:

```bash
theHarvester -h
```

---

## 06) Subfinder — Passive Subdomain Enumeration

```bash
subfinder -d example.com -silent > subs.txt
```

**Purpose:** Finds subdomains using multiple public data sources and saves the results to a file.

### Options Used

| Option | Meaning |
|---|---|
| `-d example.com` | Target domain |
| `-silent` | Show only discovered subdomains |
| `> subs.txt` | Save output to `subs.txt` |

View the saved results:

```bash
cat subs.txt
```

Remove duplicate entries:

```bash
sort -u subs.txt -o subs.txt
```

---

## 07) crt.sh — Certificate-Based Subdomain Discovery

```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sort -u
```

**Purpose:** Finds domain names and subdomains recorded in public TLS certificate transparency logs.

### Command Breakdown

| Part | Meaning |
|---|---|
| `curl -s` | Fetch data silently |
| `%25.example.com` | Search wildcard certificate entries |
| `output=json` | Request JSON output |
| `jq -r` | Extract plain-text values |
| `sort -u` | Sort and remove duplicates |

Save the results:

```bash
curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sort -u > crt-subs.txt
```

> [!NOTE]
> Certificate logs may contain old, duplicate, wildcard, or inactive subdomains. Always validate the results.

---

## 08) Nmap — Basic TCP SYN Scan

```bash
sudo nmap -sS -p 1-1000 -T4 scanme.nmap.org
```

**Purpose:** Scans TCP ports to identify open ports and accessible services.

### Options Used

| Option | Meaning |
|---|---|
| `-sS` | TCP SYN scan |
| `-p 1-1000` | Scan ports 1 through 1000 |
| `-T4` | Faster timing template |

> [!WARNING]
> Run Nmap only against systems you own or have explicit permission to test.

### Safer Basic Scan

```bash
nmap scanme.nmap.org
```

### Service Version Detection

```bash
nmap -sV scanme.nmap.org
```

**Purpose:** Attempts to identify the software and version running on open ports.

---

## 09) Curl — HTTP Header Fingerprinting

```bash
curl -I http://example.com
```

**Purpose:** Displays HTTP response headers.

Headers may reveal:

- Web server software
- Redirects
- Content type
- Caching settings
- Security headers
- Cookies
- CDN or reverse-proxy information

### Follow Redirects

```bash
curl -I -L http://example.com
```

| Option | Meaning |
|---|---|
| `-I` | Fetch response headers only |
| `-L` | Follow redirects |

---

## 🛠 Extra: Red Hawk — Quick Web Reconnaissance

Red Hawk is an all-in-one web reconnaissance tool that may collect information such as:

- IP address
- HTTP headers
- CMS details
- `robots.txt`
- Sitemap information
- Basic subdomain information
- GeoIP-related details

### Install

```bash
git clone https://github.com/Tuhinshubhra/RED_HAWK.git
cd RED_HAWK
sudo apt install php-cli -y
```

### Run

```bash
php rhawk.php -i example.com
```

**Purpose:** Performs a quick collection of common website information.

> [!IMPORTANT]
> Red Hawk is an older third-party project. Review its code, dependencies, and repository status before running it. Do not treat its findings as automatically correct. Validate results manually.

---

## 🔧 Quick Glossary

| Term | Meaning |
|---|---|
| **Recon** | Initial information-gathering phase |
| **OSINT** | Open-Source Intelligence gathered from public sources |
| **Attack Surface** | All publicly reachable systems, services, and entry points |
| **Footprint** | The target's digital presence and infrastructure map |
| **Subdomain** | A separate domain section, such as `api.example.com` |
| **DNS** | System that converts domain names into IP addresses |
| **Port** | Logical communication endpoint used by a network service |
| **Service** | Software listening on a network port |
| **Hop** | A router or network device traversed by a packet |
| **WHOIS** | Public domain registration information service |
| **Certificate Transparency** | Public logs containing issued TLS certificates |

---

## Suggested Beginner Workflow

```bash
# 1. Check connectivity
ping -c 4 scanme.nmap.org

# 2. View the network path
traceroute scanme.nmap.org

# 3. Check public domain registration data
whois example.com

# 4. Check DNS records
dig example.com A +short

# 5. Collect passive subdomains
subfinder -d example.com -silent > subs.txt

# 6. Review certificate transparency logs
curl -s "https://crt.sh/?q=%25.example.com&output=json" | jq -r '.[].name_value' | sort -u > crt-subs.txt

# 7. Fetch HTTP response headers
curl -I -L http://example.com

# 8. Scan only an authorized target
nmap scanme.nmap.org
```

---

## Final Reminder

Reconnaissance tools are useful for:

- Learning networking
- Auditing your own infrastructure
- Bug-bounty programs within their defined scope
- Authorized penetration testing
- Cybersecurity labs and training platforms

Use these commands responsibly, stay within the approved scope, and document every action during a professional assessment.