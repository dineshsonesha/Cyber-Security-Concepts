# OWASP ZAP SHOCKING Scan 😱 — Hidden Security Flaws

A beginner-friendly, local-only practical guide for installing **ZAP by Checkmarx** on Linux and scanning **DVWA (Damn Vulnerable Web Application)**.

![OWASP ZAP Automated Scan](owasp-zap-automated-scan.png)

---

## ⚖️ Legal and Safety Disclaimer

Use ZAP only on:

- Applications you own
- Local vulnerable labs such as DVWA
- Systems for which you have explicit written permission

Do not scan public websites, college systems, company systems, or another person's server without permission.

DVWA is intentionally vulnerable. Keep it bound to `localhost` and never expose it directly to the internet.

---

## Part 1 — Install ZAP on Linux

### 1. Update Linux packages

```bash
sudo apt update
```

### 2. Install Java

ZAP requires Java 17 or later on Linux.

```bash
sudo apt install default-jre -y
```

Verify Java:

```bash
java -version
```

The displayed Java version should be **17 or newer**.

### 3. Download the Linux installer

Open the official ZAP download page:

```text
https://www.zaproxy.org/download/
```

Download the latest **Linux Installer**. It normally has a filename similar to:

```text
ZAP_<version>_unix.sh
```

### 4. Open the Downloads directory

```bash
cd ~/Downloads
```

Check the downloaded filename:

```bash
ls
```

### 5. Give the installer execute permission

> Important: Use `chmod +x`, not `chmod -x`.

```bash
chmod +x ZAP_*_unix.sh
```

- `+x` adds execute permission.
- `-x` removes execute permission.

You can also use the complete filename:

```bash
chmod +x ZAP_2_16_1_unix.sh
```

### 6. Run the ZAP installer

```bash
./ZAP_*_unix.sh
```

Follow the installation wizard and complete the setup.

### 7. Start ZAP

Launch ZAP from the Linux application menu.

If you are using the extracted Linux package instead of the installer, enter its directory and run:

```bash
./zap.sh
```

When ZAP asks whether to persist the session, beginners may choose:

```text
No, I do not want to persist this session at this moment
```

---

## Part 2 — Start DVWA

Skip this section if DVWA is already running.

### Option A — Existing DVWA setup

Open the DVWA URL in your browser. Examples:

```text
http://localhost:8000/
```

or:

```text
http://localhost/DVWA/
```

Make sure the login page opens before starting the scan.

### Option B — Run the official DVWA project with Docker

Verify Docker:

```bash
docker version
docker compose version
```

Clone DVWA:

```bash
git clone https://github.com/digininja/DVWA.git
cd DVWA
```

Start DVWA:

```bash
docker compose up -d
```

Open:

```text
http://localhost:4280/
```

If required, open **Setup DVWA** and select **Create / Reset Database**.

For training, you may set the DVWA security level to **Low**.

---

## Part 3 — Run an Automated ZAP Scan

### 1. Open Automated Scan

In ZAP, select:

```text
Quick Start → Automated Scan
```

### 2. Enter the DVWA URL

Use the URL that works in your browser.

Example:

```text
http://localhost:8000/
```

For the official DVWA Docker setup:

```text
http://localhost:4280/
```

### 3. Configure the spiders

Keep this enabled:

```text
Use traditional spider
```

The traditional spider discovers links and application pages.

For JavaScript-heavy applications, you can also enable:

```text
Use ajax spider
```

DVWA can normally be tested first with the traditional spider.

### 4. Start the scan

Click:

```text
Attack
```

ZAP will normally perform:

1. Spidering to discover pages
2. Passive analysis of requests and responses
3. Active security testing against the discovered application

Do not close DVWA while the scan is running.

---

## Part 4 — Scan DVWA After Login

An automated scan started from the login page may not reach all authenticated DVWA pages.

### Beginner method

1. Open:

```text
Quick Start → Manual Explore
```

2. Enter the DVWA URL.
3. Click **Launch Browser**.
4. Log in to DVWA through the ZAP-launched browser.
5. Open different DVWA vulnerability pages.
6. Return to ZAP.
7. In the **Sites** tree, right-click the DVWA site.
8. Select:

```text
Attack → Active Scan
```

9. Review the selected target.
10. Click **Start Scan**.

This allows ZAP to test pages that were discovered during the authenticated browsing session.

---

## Part 5 — Review the Security Alerts

Open the **Alerts** tab in the lower-left area of ZAP.

ZAP groups alerts by risk:

| Risk | Meaning |
|---|---|
| High | Serious weakness that may allow major compromise |
| Medium | Important security weakness requiring investigation |
| Low | Lower-impact issue or security hardening weakness |
| Informational | Useful information about the application |

Possible alerts include:

### Content Security Policy Header Not Set

The application does not send a Content Security Policy header. CSP can reduce the impact of some cross-site scripting and content-injection attacks.

### Missing Anti-clickjacking Header

The response does not contain suitable anti-clickjacking protection such as `X-Frame-Options` or an appropriate CSP `frame-ancestors` directive.

### Cookie Without HttpOnly Flag

JavaScript may be able to access the cookie. Sensitive session cookies should normally use the `HttpOnly` attribute.

### Cookie Without SameSite Attribute

The cookie does not specify a `SameSite` policy, which may increase exposure to some cross-site request attacks.

### Server Version Information Disclosure

The server response reveals software or version information that could help an attacker identify relevant weaknesses.

### X-Content-Type-Options Header Missing

The response does not include:

```http
X-Content-Type-Options: nosniff
```

This header helps prevent MIME-type sniffing.

> A scanner finding is not automatically proof of exploitation. Review the evidence, affected URL, request, response, confidence, and recommended solution before reporting it.

---

## Part 6 — View Alert Details

Select an alert to inspect:

- Risk
- Confidence
- Affected URL
- Parameter
- Attack payload
- Evidence
- CWE ID
- WASC ID
- Description
- Recommended solution
- Reference links

The **Request** and **Response** tabs help verify the exact HTTP traffic related to the finding.

---

## Part 7 — Generate an HTML Report

From the top menu, select:

```text
Report → Generate Report
```

Choose:

```text
Report format: HTML
```

Select a filename and save the report.

The report can include:

- Scan target
- Risk summary
- Alert details
- Affected URLs
- Evidence
- Recommended security fixes

---

## Part 8 — Stop the DVWA Lab

For the official Docker setup:

```bash
cd DVWA
docker compose down
```

To confirm that containers have stopped:

```bash
docker ps
```

---

## Common Problems and Fixes

### Permission denied while running the installer

Run:

```bash
chmod +x ZAP_*_unix.sh
./ZAP_*_unix.sh
```

### Installer does not start

Verify Java:

```bash
java -version
```

Install Java if required:

```bash
sudo apt install default-jre -y
```

### ZAP cannot connect to DVWA

Check the DVWA URL in a normal browser first:

```text
http://localhost:8000/
```

or:

```text
http://localhost:4280/
```

For Docker, verify the containers:

```bash
docker compose ps
docker compose logs
```

### ZAP finds only the login page

Use **Manual Explore**, log in through the ZAP-launched browser, browse DVWA pages, and then start an active scan from the **Sites** tree.

### Browser displays a certificate warning

ZAP acts as an intercepting proxy. Certificate warnings can occur when testing HTTPS applications. DVWA running locally over HTTP normally does not require certificate configuration.

---

## Important Limitations

Automated scanners cannot find every security problem. Business-logic weaknesses, authorization mistakes, workflow abuse, and role-based access-control issues often require manual testing.

Always validate findings before calling them confirmed vulnerabilities.

---

## Expected Result

ZAP successfully crawls the local DVWA application, performs passive and active checks, and displays security alerts such as missing security headers, unsafe cookie settings, information disclosure, and other intentionally vulnerable behavior.

---

## Official References

- ZAP Download: https://www.zaproxy.org/download/
- ZAP Getting Started: https://www.zaproxy.org/docs/desktop/start/
- ZAP Quick Start: https://www.zaproxy.org/docs/desktop/addons/quick-start/
- ZAP Active Scan: https://www.zaproxy.org/docs/desktop/start/features/ascan/
- Official DVWA Repository: https://github.com/digininja/DVWA
