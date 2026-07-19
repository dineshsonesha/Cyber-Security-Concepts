# 🛰️ Nmap Cheatsheet — Beginner Friendly (Kali Linux)

## Table of Contents

1. [Introduction](#introduction)
2. [Legal & Safety Disclaimer](#legal--safety-disclaimer)
3. [Prerequisites](#prerequisites)
4. [Install and Verify Nmap](#01-install-and-verify-nmap)
5. [Check Your Kali IP](#02-check-your-kali-ip)
6. [Host Discovery](#03-host-discovery--find-live-hosts)
7. [Basic Reachability Check](#04-basic-reachability-check)
8. [Use `-Pn` When Ping Is Blocked](#05-force-host-up-when-icmp-is-blocked)
9. [Quick Top-100 Port Scan](#06-quick-top-100-port-scan)
10. [Service and Version Detection](#07-service-and-version-detection)
11. [Default NSE Scripts](#08-default-nse-scripts)
12. [Selective UDP Scan](#09-selective-udp-scan)
13. [Full TCP SYN Scan](#10-full-tcp-syn-scan)
14. [OS Detection and Aggressive Scan](#11-os-detection-and-aggressive-scan)
15. [NSE Vulnerability Scripts](#12-nse-vulnerability-scripts)
16. [Save Results in All Formats](#13-comprehensive-scan-and-save-all-formats)
17. [Grepable Output and Live Hosts](#14-grepable-output-and-live-host-extraction)
18. [Reading Nmap Output Files](#reading-nmap-output-files)
19. [Useful Scan Timing Tips](#scan-timing-tips)
20. [Quick Command Reference](#quick-command-reference)
21. [Beginner Practice Workflow](#beginner-practice-workflow)
22. [Glossary](#quick-glossary)

---

## Introduction

**Nmap**, short for **Network Mapper**, is an open-source network discovery and security auditing tool.

It can help you:

- Discover live hosts on a network
- Find open TCP and UDP ports
- Identify running services
- Detect service versions
- Estimate the target operating system
- Run Nmap Scripting Engine scripts
- Save scan results for reporting and analysis

Nmap is commonly used by:

- Network administrators
- Cybersecurity students
- Ethical hackers
- Penetration testers
- SOC and blue-team analysts
- System administrators

---

## Legal & Safety Disclaimer

> [!WARNING]
> Only scan systems and networks that you own, have explicit permission to test, or that are specifically provided for security testing.

Unauthorized scanning may violate:

- Laws
- Organization policies
- Cloud-provider rules
- Bug-bounty scope restrictions
- Internet service provider terms

Use safe practice targets such as:

- Your Kali and Metasploitable lab VMs
- Your own local subnet
- `scanme.nmap.org`
- TryHackMe labs
- Hack The Box labs
- Authorized vulnerable applications

The commands in this file are provided for **educational and authorized security testing purposes only**.

---

## Prerequisites

You should have:

- Kali Linux, Ubuntu, or another Debian-based system
- Root or `sudo` access
- An authorized target
- Basic networking knowledge
- Network connectivity to the target

> [!NOTE]
> UDP scans, full-port scans, OS detection, and aggressive scans can take longer and generate more network traffic.

---

## 01) Install and Verify Nmap

Update package information:

```bash
sudo apt update
```

Install Nmap:

```bash
sudo apt install -y nmap
```

Verify the installed version:

```bash
nmap --version
```

### Command Meaning

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh available package information |
| `sudo apt install -y nmap` | Install Nmap without confirmation prompts |
| `nmap --version` | Display the installed Nmap version |

---

## 02) Check Your Kali IP

Show all network interfaces:

```bash
ip a
```

Show only assigned IP addresses:

```bash
hostname -I
```

### Why This Is Useful

Your IP address helps you identify:

- Which network interface is active
- Your current subnet
- Which lab network you are connected to
- Which IP range may contain your target VM

Example:

```text
192.168.56.101
```

A common `/24` subnet for this IP would be:

```text
192.168.56.0/24
```

> [!IMPORTANT]
> Confirm that the subnet belongs to your own lab before scanning it.

---

## 03) Host Discovery — Find Live Hosts

Discover live hosts in an authorized subnet:

```bash
nmap -sn 192.168.56.0/24 -oN host_discovery.txt
```

Read the saved result:

```bash
less host_discovery.txt
```

Extract scan report lines:

```bash
grep "Nmap scan report for" host_discovery.txt
```

Extract host-up lines:

```bash
grep "Host is up" host_discovery.txt
```

### Options Used

| Option | Meaning |
|---|---|
| `-sn` | Host discovery only; do not perform a port scan |
| `192.168.56.0/24` | Scan all addresses in the `/24` subnet |
| `-oN host_discovery.txt` | Save normal output to a text file |

> [!NOTE]
> Older tutorials may call `-sn` a “ping scan.” Nmap may use several discovery probes, not only ICMP ping.

---

## 04) Basic Reachability Check

Check a target using the standard `ping` command:

```bash
ping -c 4 scanme.nmap.org
```

Check target availability using Nmap:

```bash
nmap -sn scanme.nmap.org -oN target_ping.txt
```

Read the output:

```bash
cat target_ping.txt
```

Or:

```bash
less target_ping.txt
```

### Option Used

| Option | Meaning |
|---|---|
| `-c 4` | Send four ICMP echo requests |
| `-sn` | Perform host discovery without a port scan |

> [!NOTE]
> A host can be online even when `ping` fails because many firewalls block ICMP traffic.

---

## 05) Force Host Up When ICMP Is Blocked

```bash
nmap -Pn scanme.nmap.org -oN target_Pn.txt
```

Read the result:

```bash
less target_Pn.txt
```

### What `-Pn` Does

`-Pn` tells Nmap:

> Skip host discovery and treat the target as online.

Use it when:

- Ping is blocked
- A firewall silently drops discovery probes
- You know the target is online
- Nmap reports the host as down despite another service being reachable

> [!CAUTION]
> `-Pn` may make scans slower because Nmap scans every specified target without first confirming whether it is alive.

---

## 06) Quick Top-100 Port Scan

```bash
nmap --top-ports 100 scanme.nmap.org -oN quick_top100.txt
```

Read the result:

```bash
less quick_top100.txt
```

Extract open TCP ports:

```bash
grep "/tcp.*open" quick_top100.txt
```

### Options Used

| Option | Meaning |
|---|---|
| `--top-ports 100` | Scan the 100 most commonly used ports |
| `-oN` | Save results in normal readable format |

This scan gives a fast overview before running deeper scans.

---

## 07) Service and Version Detection

```bash
sudo nmap -sV scanme.nmap.org -oN svc_version.txt
```

Read the result:

```bash
less svc_version.txt
```

Extract open ports:

```bash
grep "open" svc_version.txt
```

Extract service information:

```bash
grep "Service Info" svc_version.txt
```

### Option Used

| Option | Meaning |
|---|---|
| `-sV` | Probe open ports to identify service names and versions |

Example result:

```text
22/tcp open  ssh     OpenSSH 9.x
80/tcp open  http    Apache httpd
```

> [!NOTE]
> Version detection is based on service responses and fingerprints. Results should be manually validated.

---

## 08) Default NSE Scripts

Run Nmap's default script collection:

```bash
sudo nmap -sC scanme.nmap.org -oN nse_default.txt
```

Read the output:

```bash
less nse_default.txt
```

### Option Used

| Option | Meaning |
|---|---|
| `-sC` | Run the default NSE script category |
| `--script=default` | Long-form equivalent of `-sC` |

Equivalent command:

```bash
sudo nmap --script=default scanme.nmap.org
```

Default scripts may collect:

- HTTP titles
- SSH host keys
- SSL certificate details
- Basic service information
- Common protocol metadata

> [!IMPORTANT]
> “Default” does not mean permission is unnecessary. Run scripts only against authorized targets.

---

## 09) Selective UDP Scan

Scan selected common UDP ports:

```bash
sudo nmap -sU -p 53,67,68,69,161 TARGET_IP -T3 -oN udp_common.txt
```

Replace `TARGET_IP` with an authorized lab target.

Read the result:

```bash
less udp_common.txt
```

### Common UDP Ports

| Port | Common Service |
|---:|---|
| `53` | DNS |
| `67` | DHCP server |
| `68` | DHCP client |
| `69` | TFTP |
| `161` | SNMP |

### Options Used

| Option | Meaning |
|---|---|
| `-sU` | Perform a UDP scan |
| `-p` | Specify exact ports |
| `-T3` | Use normal scan timing |
| `-oN` | Save normal output |

> [!NOTE]
> UDP scanning is slower than TCP scanning. Results such as `open|filtered` mean Nmap could not clearly distinguish between an open port and a filtered port.

---

## 10) Full TCP SYN Scan

Scan the complete TCP port range:

```bash
sudo nmap -sS -p 1-65535 -T3 TARGET_IP -oN syn_fullports.txt
```

Shorter equivalent:

```bash
sudo nmap -sS -p- -T3 TARGET_IP -oN syn_fullports.txt
```

Read the result:

```bash
less syn_fullports.txt
```

Extract open TCP ports:

```bash
grep "/tcp.*open" syn_fullports.txt
```

### Options Used

| Option | Meaning |
|---|---|
| `-sS` | TCP SYN scan |
| `-p 1-65535` | Scan all TCP ports |
| `-p-` | Short form for all ports |
| `-T3` | Normal timing template |

> [!WARNING]
> A full-port scan generates significantly more traffic than a top-port scan. Use it only in an authorized scope.

---

## 11) OS Detection and Aggressive Scan

### OS Fingerprinting

```bash
sudo nmap -O TARGET_IP -oN os_detection.txt
```

Read the output:

```bash
less os_detection.txt
```

### Aggressive Detection

```bash
sudo nmap -A TARGET_IP -oN aggressive_scan.txt
```

Read the output:

```bash
less aggressive_scan.txt
```

### Options Used

| Option | Meaning |
|---|---|
| `-O` | Attempt operating-system fingerprinting |
| `-A` | Enable OS detection, version detection, scripts, and traceroute |

> [!NOTE]
> OS detection works best when Nmap can find at least one open and one closed TCP port.

> [!WARNING]
> `-A` performs several checks together and is more intrusive than a basic port scan.

---

## 12) NSE Vulnerability Scripts

Run scripts in Nmap's `vuln` category:

```bash
sudo nmap --script vuln TARGET_IP -oN nse_vuln.txt
```

Read the result:

```bash
less nse_vuln.txt
```

### Option Used

| Option | Meaning |
|---|---|
| `--script vuln` | Run NSE scripts classified in the vulnerability category |

> [!WARNING]
> Run vulnerability scripts only against your own lab or a target for which you have explicit authorization. Some scripts may send intrusive probes or trigger security alerts.

### Run a Specific Script

List scripts related to HTTP:

```bash
ls /usr/share/nmap/scripts/ | grep http
```

Get help for a script:

```bash
nmap --script-help SCRIPT_NAME
```

Example syntax:

```bash
sudo nmap --script SCRIPT_NAME TARGET_IP
```

---

## 13) Comprehensive Scan and Save All Formats

A broad authorized lab scan:

```bash
sudo nmap -sS -sV -O -p- -T3 TARGET_IP -oA scan_full
```

Read normal output:

```bash
less scan_full.nmap
```

Read grepable output:

```bash
less scan_full.gnmap
```

Extract open TCP ports:

```bash
grep "/tcp.*open" scan_full.nmap
```

### Why `-oA` Is Useful

```bash
-oA scan_full
```

creates three files:

```text
scan_full.nmap
scan_full.gnmap
scan_full.xml
```

| File | Purpose |
|---|---|
| `.nmap` | Human-readable normal output |
| `.gnmap` | Grepable line-based output |
| `.xml` | Structured output for tools and automation |

> [!NOTE]
> Avoid unnecessarily combining both `-A` and individual options already enabled by `-A`. A clear scan command is easier to understand and report.

A more aggressive version for an authorized lab is:

```bash
sudo nmap -A -p- -T3 TARGET_IP -oA aggressive_full
```

---

## 14) Grepable Output and Live-Host Extraction

Run host discovery and save grepable output:

```bash
nmap -sn -oG output.gnmap 192.168.56.0/24
```

Read it:

```bash
less output.gnmap
```

Extract live hosts:

```bash
grep "Status: Up" output.gnmap > live_hosts.txt
```

Display the saved list:

```bash
cat live_hosts.txt
```

Extract only live IP addresses:

```bash
awk '/Status: Up/{print $2}' output.gnmap > live_ips.txt
```

Display only the IPs:

```bash
cat live_ips.txt
```

### Command Meaning

| Command | Purpose |
|---|---|
| `-oG output.gnmap` | Save grepable output |
| `grep "Status: Up"` | Keep only live-host records |
| `awk '{print $2}'` | Extract the IP-address field |

---

## Reading Nmap Output Files

### Read a Normal Output File

```bash
less scan_full.nmap
```

Useful `less` controls:

| Key | Action |
|---|---|
| `Space` | Move forward one page |
| `b` | Move backward one page |
| `/open` | Search for the word `open` |
| `n` | Move to the next search match |
| `q` | Quit |

### Search Open Ports

```bash
grep "/tcp.*open" scan_full.nmap
```

For UDP:

```bash
grep "/udp.*open" udp_common.txt
```

For both TCP and UDP:

```bash
grep -E "/(tcp|udp).*open" scan_full.nmap
```

### Read XML Output

Basic reading:

```bash
less scan_full.xml
```

Format XML for easier viewing:

```bash
xmllint --format scan_full.xml | less
```

Install `xmllint` when needed:

```bash
sudo apt install -y libxml2-utils
```

---

## Scan Timing Tips

Nmap provides timing templates from `-T0` to `-T5`.

| Timing | Name | General Use |
|---:|---|---|
| `-T0` | Paranoid | Extremely slow and specialized |
| `-T1` | Sneaky | Very slow |
| `-T2` | Polite | Reduced network load |
| `-T3` | Normal | Safe default for most labs |
| `-T4` | Aggressive | Faster on stable and fast networks |
| `-T5` | Insane | Very fast; may reduce accuracy |

### Recommended Beginner Guidance

Use `-T3` when:

- Learning Nmap
- Scanning across a slower network
- Running UDP or full-port scans
- You want reliable results

Use `-T4` when:

- You are inside your own fast lab
- The target is responsive
- You need a faster top-port or service scan

Example:

```bash
nmap --top-ports 100 -T4 TARGET_IP
```

> [!CAUTION]
> Faster scans can miss results on unstable networks and may generate noticeable traffic.

---

## Pro Tips

### 1. Use `-Pn` Only When Needed

```bash
nmap -Pn TARGET_IP
```

Use it when Nmap says:

```text
Host seems down
```

but you know the target is online.

### 2. Start Small, Then Go Deeper

Recommended order:

```bash
nmap -sn TARGET_IP
nmap --top-ports 100 TARGET_IP
nmap -sV TARGET_IP
sudo nmap -sS -p- -T3 TARGET_IP
```

### 3. Parse Results Quickly

```bash
grep "/tcp.*open" scan.txt
```

```bash
grep "Nmap scan report for" host_discovery.txt
```

```bash
awk '/Status: Up/{print $2}' output.gnmap
```

### 4. Save Important Scans

```bash
nmap -sV TARGET_IP -oA service_scan
```

This preserves the results for:

- Reporting
- Comparison
- Documentation
- Tool import
- Later analysis

### 5. Scan Specific Ports After Discovery

After finding ports `22`, `80`, and `443`:

```bash
sudo nmap -sV -sC -p 22,80,443 TARGET_IP
```

This is faster and cleaner than repeating a full scan.

---

## Quick Command Reference

| Task | Command |
|---|---|
| Install Nmap | `sudo apt install -y nmap` |
| Check version | `nmap --version` |
| Check local IP | `ip a` |
| Show assigned IPs | `hostname -I` |
| Discover live hosts | `nmap -sn 192.168.56.0/24` |
| Treat target as online | `nmap -Pn TARGET_IP` |
| Scan top 100 ports | `nmap --top-ports 100 TARGET_IP` |
| Service detection | `nmap -sV TARGET_IP` |
| Default NSE scripts | `nmap -sC TARGET_IP` |
| TCP SYN scan | `sudo nmap -sS TARGET_IP` |
| All TCP ports | `sudo nmap -sS -p- TARGET_IP` |
| Selected UDP ports | `sudo nmap -sU -p 53,67,68,69,161 TARGET_IP` |
| OS detection | `sudo nmap -O TARGET_IP` |
| Aggressive detection | `sudo nmap -A TARGET_IP` |
| Vulnerability scripts | `sudo nmap --script vuln TARGET_IP` |
| Save normal output | `nmap TARGET_IP -oN scan.txt` |
| Save grepable output | `nmap TARGET_IP -oG scan.gnmap` |
| Save XML output | `nmap TARGET_IP -oX scan.xml` |
| Save all formats | `nmap TARGET_IP -oA scan_name` |

---

## Beginner Practice Workflow

Use only your own lab target.

Set a reusable shell variable:

```bash
TARGET=192.168.56.102
```

### Step 1 — Verify Your Network

```bash
ip a
```

### Step 2 — Check Whether the Target Is Up

```bash
nmap -sn "$TARGET"
```

If discovery is blocked:

```bash
nmap -Pn "$TARGET"
```

### Step 3 — Scan Common Ports

```bash
nmap --top-ports 100 "$TARGET" -oN 01_top_ports.txt
```

### Step 4 — Detect Services

```bash
sudo nmap -sV "$TARGET" -oN 02_services.txt
```

### Step 5 — Run Default Scripts on Open Ports

Example:

```bash
sudo nmap -sC -sV -p 22,80,443 "$TARGET" -oN 03_scripts.txt
```

Change the port list according to your previous scan results.

### Step 6 — Run a Full TCP Scan When Authorized

```bash
sudo nmap -sS -p- -T3 "$TARGET" -oA 04_full_tcp
```

### Step 7 — Review the Results

```bash
less 04_full_tcp.nmap
```

```bash
grep "/tcp.*open" 04_full_tcp.nmap
```

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Nmap** | Network discovery and security auditing tool |
| **Host** | A device connected to a network |
| **Subnet** | A defined range of network IP addresses |
| **Port** | Logical endpoint used by a network service |
| **TCP** | Connection-oriented transport protocol |
| **UDP** | Connectionless transport protocol |
| **SYN Scan** | TCP scan that sends SYN packets without completing a normal connection |
| **Service Detection** | Identification of software listening on a port |
| **Banner Grabbing** | Collecting service information from responses |
| **OS Fingerprinting** | Estimating the operating system from network behavior |
| **NSE** | Nmap Scripting Engine |
| **ICMP** | Protocol commonly used by ping and network diagnostics |
| **Filtered Port** | Port whose response is blocked or hidden by a firewall |
| **Open Port** | Port accepting connections or packets |
| **Closed Port** | Reachable port with no service listening |
| **`-Pn`** | Skip host discovery and treat the target as online |
| **`-oA`** | Save normal, grepable, and XML output together |

---

## Final Reminder

Follow this approach:

1. Confirm permission.
2. Identify the correct target.
3. Start with host discovery.
4. Run a small top-port scan.
5. Detect services only where necessary.
6. Save your results.
7. Run deeper or intrusive scans only inside the approved scope.
8. Validate findings manually before reporting them.

Use Nmap responsibly for learning, network administration, and authorized security testing.