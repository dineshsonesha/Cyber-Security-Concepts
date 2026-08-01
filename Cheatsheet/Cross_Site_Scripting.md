# 💻 Cross-Site Scripting (XSS) Lab — Beginner Friendly (Docker DVWA)

## Introduction

**Cross-Site Scripting (XSS)** is a web security vulnerability in which an attacker injects malicious JavaScript or HTML code into a vulnerable web application.

When another user opens the affected page, the injected script may run inside the user's browser.

XSS can be used to:

- Display fake messages
- Modify webpage content
- Redirect users
- Steal session information
- Capture user input
- Perform actions using a logged-in user's session

This practical uses **DVWA — Damn Vulnerable Web Application**, an intentionally vulnerable web application designed for cybersecurity learning.

> [!WARNING]
> Perform these tests only inside DVWA, your own applications, or systems for which you have explicit written permission.

---

## 🔖 Quick Legal and Safety Reminder

Do not test XSS payloads on websites that you do not own or have permission to assess.

Use safe and authorized environments such as:

- DVWA
- OWASP Juice Shop
- PortSwigger Web Security Academy
- TryHackMe labs
- Hack The Box Academy
- Your own local test application

This guide uses a local Docker container so the testing remains isolated on your computer.

---

## Prerequisites

Before starting, ensure that the following tools are installed:

- Docker
- A modern web browser
- Terminal or command prompt
- Internet connection for downloading the Docker image

Check whether Docker is installed:

```bash
docker --version
```

Check whether the Docker service is running:

```bash
sudo systemctl status docker
```

Start Docker when it is not running:

```bash
sudo systemctl start docker
```

Enable Docker automatically during system startup:

```bash
sudo systemctl enable docker
```

> [!NOTE]
> On Docker Desktop for Windows or macOS, open Docker Desktop and wait until the Docker engine starts.

---

## 01) Update the System

For Ubuntu or Kali Linux, update the package list:

```bash
sudo apt update
```

**Purpose:** Downloads the latest package information from the configured software repositories.

---

## 02) Install Docker

Install Docker on Ubuntu or Kali Linux:

```bash
sudo apt install docker.io -y
```

### Option Used

| Option | Meaning |
|---|---|
| `docker.io` | Docker package available in the Linux repository |
| `-y` | Automatically confirm installation prompts |

Start and enable Docker:

```bash
sudo systemctl enable --now docker
```

**Purpose:** Starts Docker immediately and configures it to start automatically after reboot.

Verify the installation:

```bash
docker --version
```

---

## 03) Pull the DVWA Docker Image

Download the DVWA image:

```bash
sudo docker pull vulnerables/web-dvwa
```

**Purpose:** Downloads the intentionally vulnerable DVWA web application image from Docker Hub.

Check the downloaded image:

```bash
sudo docker images
```

Possible output:

```text
REPOSITORY             TAG       IMAGE ID       CREATED       SIZE
vulnerables/web-dvwa   latest    xxxxxxxxxxxx   ...           ...
```

> [!IMPORTANT]
> The `vulnerables/web-dvwa` image is mainly used for local cybersecurity practice. Do not expose it directly to the public internet.

---

## 04) Run the DVWA Container

Start the DVWA container:

```bash
sudo docker run --rm -it -p 8080:80 vulnerables/web-dvwa
```

### Options Used

| Option | Meaning |
|---|---|
| `--rm` | Automatically remove the container after it stops |
| `-it` | Run the container interactively |
| `-p 8080:80` | Map local port `8080` to container port `80` |
| `vulnerables/web-dvwa` | Name of the Docker image |

Open DVWA in the browser:

```text
http://localhost:8080
```

You can also use:

```text
http://127.0.0.1:8080
```

> [!NOTE]
> Keep the terminal running while using DVWA. Pressing `Ctrl + C` stops the container.

---

## 05) Run DVWA in the Background

To run DVWA in detached mode:

```bash
sudo docker run -d --name dvwa-lab -p 8080:80 vulnerables/web-dvwa
```

### Options Used

| Option | Meaning |
|---|---|
| `-d` | Run the container in the background |
| `--name dvwa-lab` | Assign the name `dvwa-lab` to the container |
| `-p 8080:80` | Forward local port `8080` to container port `80` |

Check the running container:

```bash
sudo docker ps
```

View container logs:

```bash
sudo docker logs dvwa-lab
```

Stop the container:

```bash
sudo docker stop dvwa-lab
```

Start it again:

```bash
sudo docker start dvwa-lab
```

Remove it:

```bash
sudo docker rm -f dvwa-lab
```

---

## 06) Configure the DVWA Database

Open the following address:

```text
http://localhost:8080/setup.php
```

Click:

```text
Create / Reset Database
```

After the database setup completes, DVWA redirects to the login page.

### Default Login Credentials

| Field | Value |
|---|---|
| Username | `admin` |
| Password | `password` |

Enter the credentials and click **Login**.

> [!NOTE]
> If the database setup page shows an error, restart the container and try the setup page again.

---

## 07) Set DVWA Security Level to Low

After logging in:

1. Open **DVWA Security** from the left menu.
2. Select **Low**.
3. Click **Submit**.

**Purpose:** The Low security level provides minimum input filtering and is suitable for understanding basic XSS behavior.

> [!WARNING]
> The Low security level is intentionally insecure. Use it only inside the local training lab.

---

## 08) Understand the Main Types of XSS

| XSS Type | Meaning |
|---|---|
| **Reflected XSS** | The payload is included in a request and immediately reflected in the response |
| **Stored XSS** | The payload is saved in the application and executes whenever the affected page is opened |
| **DOM-Based XSS** | Client-side JavaScript processes unsafe input and modifies the webpage DOM |

---

# 09) Reflected XSS

## What Is Reflected XSS?

Reflected XSS occurs when user input is sent to the server and immediately returned inside the webpage without proper validation or encoding.

The malicious input is normally delivered through:

- URL parameters
- Search boxes
- Error messages
- Form fields
- HTTP request values

---

## Open the Reflected XSS Page

From the DVWA menu, select:

```text
XSS (Reflected)
```

You will see an input field asking for your name.

---

## Basic HTML Test

Enter:

```html
<h1>Hello DVWA</h1>
```

Click **Submit**.

### Expected Result

The browser may display `Hello DVWA` as a large heading instead of showing the HTML characters as plain text.

This indicates that the application is rendering user-controlled HTML.

---

## Basic JavaScript Alert Test

Enter:

```html
<script>alert('Reflected XSS')</script>
```

Click **Submit**.

### Expected Result

A browser alert box appears with the message:

```text
Reflected XSS
```

This demonstrates that JavaScript entered by the user is executed by the browser.

---

## Image Error Event Test

Enter:

```html
<img src=x onerror=alert('XSS')>
```

Click **Submit**.

### Expected Result

The browser attempts to load an invalid image. The image loading fails, causing the `onerror` JavaScript event to run.

---

## Reflected XSS Observation

| Test Input | Expected Observation |
|---|---|
| `<h1>Hello DVWA</h1>` | HTML heading is rendered |
| `<script>alert('Reflected XSS')</script>` | JavaScript alert appears |
| `<img src=x onerror=alert('XSS')>` | Alert runs when image loading fails |

---

# 10) Stored XSS

## What Is Stored XSS?

Stored XSS occurs when the injected payload is permanently saved in the application database, file, comment section, profile, or message field.

The payload executes whenever another user opens the affected page.

Stored XSS is often more dangerous because one payload can affect multiple users.

---

## Open the Stored XSS Page

From the DVWA menu, select:

```text
XSS (Stored)
```

The page normally contains:

- Name field
- Message field
- Guestbook entries

---

## Basic Stored XSS Test

Enter the following values:

### Name

```text
Student
```

### Message

```html
<script>alert('Stored XSS')</script>
```

Click **Sign Guestbook**.

### Expected Result

The script is stored in the application.

When the guestbook page reloads, the browser displays an alert box:

```text
Stored XSS
```

The alert may appear again whenever the page is reopened.

---

## Stored HTML Test

Enter:

```html
<h2>This message was injected</h2>
```

### Expected Result

The message appears as a formatted heading in the guestbook.

---

## Stored XSS Observation

| Action | Observation |
|---|---|
| Submit a normal message | Message is displayed as text |
| Submit HTML | Browser renders the HTML |
| Submit JavaScript payload | Script runs when the page loads |
| Refresh the page | Stored payload may execute again |

> [!CAUTION]
> Stored XSS remains active until the saved payload is removed or the DVWA database is reset.

---

## Remove Stored Payloads

Open:

```text
http://localhost:8080/setup.php
```

Click:

```text
Create / Reset Database
```

This resets DVWA data and removes stored guestbook payloads.

---

# 11) DOM-Based XSS

## What Is DOM-Based XSS?

DOM-based XSS occurs when unsafe client-side JavaScript reads attacker-controlled input and inserts it into the webpage without proper validation.

The vulnerability may exist entirely inside browser-side JavaScript.

Common unsafe DOM functions include:

```javascript
document.write()
element.innerHTML
eval()
setTimeout(string)
location.href
location.hash
```

---

## Open the DOM XSS Page

From the DVWA menu, select:

```text
XSS (DOM)
```

The page normally provides a language selection option.

Select a language and observe the URL.

Example:

```text
http://localhost:8080/vulnerabilities/xss_d/?default=English
```

---

## DOM XSS Test Payload

Replace the `default` parameter with:

```html
<script>alert('DOM XSS')</script>
```

Example URL:

```text
http://localhost:8080/vulnerabilities/xss_d/?default=<script>alert('DOM XSS')</script>
```

When special characters are blocked or modified by the browser, use URL encoding.

Encoded example:

```text
%3Cscript%3Ealert%28%27DOM%20XSS%27%29%3C%2Fscript%3E
```

Complete example:

```text
http://localhost:8080/vulnerabilities/xss_d/?default=%3Cscript%3Ealert%28%27DOM%20XSS%27%29%3C%2Fscript%3E
```

### Expected Result

If the selected DVWA version and security level are vulnerable, the browser executes the injected JavaScript.

> [!NOTE]
> Browser behavior and DVWA versions may affect which DOM payload works. Use Developer Tools to inspect how the parameter is inserted into the page.

---

# 12) Use Browser Developer Tools

Open Developer Tools using:

```text
F12
```

or:

```text
Ctrl + Shift + I
```

Useful tabs include:

| Tab | Purpose |
|---|---|
| **Elements** | Inspect the HTML and injected elements |
| **Console** | View JavaScript errors and execute test commands |
| **Network** | Inspect HTTP requests and responses |
| **Sources** | Review JavaScript files and client-side logic |
| **Storage/Application** | Inspect cookies and browser storage |

---

## Inspect the Injected Element

After submitting an XSS payload:

1. Open the **Elements** tab.
2. Search for the injected text.
3. Check whether the payload became an HTML element.
4. Compare the original input with the rendered DOM.

**Purpose:** Helps identify where and how user input enters the webpage.

---

# 13) View DVWA Source Code

DVWA includes a **View Source** button on vulnerability pages.

Click:

```text
View Source
```

Review how user input is handled at each security level.

At Low security, input may be directly inserted into HTML without proper output encoding.

A simplified vulnerable pattern looks like:

```php
echo "Hello " . $_GET['name'];
```

A safer pattern uses output encoding:

```php
echo "Hello " . htmlspecialchars($_GET['name'], ENT_QUOTES, 'UTF-8');
```

---

# 14) Test Different DVWA Security Levels

DVWA provides several security levels:

| Level | Description |
|---|---|
| **Low** | Little or no protection |
| **Medium** | Basic filtering |
| **High** | Stronger filtering and validation |
| **Impossible** | Secure implementation used for comparison |

Change the level from:

```text
DVWA Security
```

Test the same payload at each level.

### Suggested Comparison Table

| Security Level | Reflected Payload Result | Stored Payload Result | Observation |
|---|---|---|---|
| Low | Executes | Executes | Input is not safely handled |
| Medium | May be filtered | May be filtered | Basic protection exists |
| High | Usually blocked or modified | Usually blocked or modified | Stronger validation exists |
| Impossible | Does not execute | Does not execute | Secure output handling is used |

> [!NOTE]
> Exact behavior can differ between DVWA versions.

---

# 15) Useful Beginner Payloads

Use these only inside an authorized laboratory.

## Display an Alert

```html
<script>alert('XSS')</script>
```

## Display the Current Domain

```html
<script>alert(document.domain)</script>
```

## Change Page Text

```html
<script>document.body.innerHTML='<h1>XSS Test Successful</h1>'</script>
```

## Image Error Event

```html
<img src=x onerror=alert('XSS')>
```

## SVG Event Test

```html
<svg onload=alert('XSS')>
```

## Simple HTML Injection

```html
<h1>Injected Heading</h1>
```

> [!IMPORTANT]
> Alert-box payloads are sufficient for learning. Avoid collecting credentials, cookies, personal data, or sensitive information.

---

# 16) URL Encoding for XSS Testing

Special characters in URLs may need to be encoded.

| Character | Encoded Value |
|---|---|
| `<` | `%3C` |
| `>` | `%3E` |
| `'` | `%27` |
| `"` | `%22` |
| `(` | `%28` |
| `)` | `%29` |
| Space | `%20` |
| `/` | `%2F` |

Example payload:

```html
<script>alert('XSS')</script>
```

Encoded payload:

```text
%3Cscript%3Ealert%28%27XSS%27%29%3C%2Fscript%3E
```

---

# 17) Why XSS Happens

XSS vulnerabilities normally occur because the application:

- Trusts user input
- Does not validate input
- Does not encode output
- Uses unsafe DOM functions
- Creates HTML using string concatenation
- Allows unsafe HTML content
- Uses weak Content Security Policy
- Stores unsanitized user input

---

# 18) Impact of XSS

A successful XSS vulnerability may allow an attacker to:

- Modify webpage content
- Display fake login forms
- Redirect users to malicious pages
- Perform actions using a user's active session
- Read information available to page scripts
- Capture form input
- Spread stored scripts to multiple users
- Damage the website's reputation

The actual impact depends on:

- User privileges
- Application functionality
- Cookie security settings
- Browser protections
- Content Security Policy
- Access available to JavaScript

---

# 19) XSS Prevention Methods

## 1. Output Encoding

Encode user-controlled data before inserting it into HTML.

Example in PHP:

```php
htmlspecialchars($input, ENT_QUOTES, 'UTF-8');
```

This converts characters such as `<` and `>` into safe HTML entities.

---

## 2. Input Validation

Accept only the expected data format.

Example:

- Names should contain letters and spaces
- IDs should contain numbers
- Email fields should contain valid email addresses
- Language values should match an approved list

---

## 3. HTML Sanitization

When HTML input is required, use a trusted sanitization library.

Examples include:

- DOMPurify for JavaScript
- OWASP Java HTML Sanitizer for Java
- HTML Purifier for PHP

---

## 4. Avoid Unsafe DOM Functions

Avoid inserting user input using:

```javascript
element.innerHTML = userInput;
```

Prefer:

```javascript
element.textContent = userInput;
```

`textContent` treats the value as text instead of executable HTML.

---

## 5. Use Content Security Policy

A Content Security Policy can restrict which scripts are allowed to run.

Example header:

```http
Content-Security-Policy: default-src 'self'; script-src 'self'
```

> [!NOTE]
> CSP is an additional defense. It should not replace secure coding and output encoding.

---

## 6. Use Secure Cookie Attributes

Important cookie settings include:

```text
HttpOnly
Secure
SameSite
```

| Attribute | Purpose |
|---|---|
| `HttpOnly` | Prevents JavaScript from directly reading the cookie |
| `Secure` | Sends the cookie only over HTTPS |
| `SameSite` | Reduces certain cross-site request risks |

---

## 7. Use Framework Escaping

Modern frameworks often escape text by default.

Examples:

- React
- Angular
- Vue
- Django templates
- Laravel Blade
- Spring Thymeleaf

Avoid bypassing built-in escaping unless absolutely necessary.

---

# 20) Observation Table

| Experiment | Input | Result | Vulnerability Type |
|---|---|---|---|
| HTML heading test | `<h1>Hello DVWA</h1>` | Heading rendered | HTML Injection |
| Alert test | `<script>alert('XSS')</script>` | Alert displayed | Reflected XSS |
| Image error test | `<img src=x onerror=alert('XSS')>` | Alert displayed | Reflected XSS |
| Guestbook script | `<script>alert('Stored XSS')</script>` | Runs after page load | Stored XSS |
| URL parameter test | Encoded script in `default` parameter | Script may execute | DOM XSS |

---

# 21) Practical Result

The DVWA application was successfully deployed using Docker on local port `8080`.

Reflected, Stored, and DOM-based XSS concepts were studied using controlled test payloads.

The experiment showed that unsafe handling of user input can cause the browser to interpret attacker-controlled data as HTML or JavaScript.

The practical also demonstrated that output encoding, input validation, sanitization, secure DOM methods, Content Security Policy, and secure cookie settings can reduce XSS risk.

---

# 22) Troubleshooting

## Docker Permission Denied

Error:

```text
permission denied while trying to connect to the Docker daemon socket
```

Temporary solution:

```bash
sudo docker ps
```

Add the current user to the Docker group:

```bash
sudo usermod -aG docker $USER
```

Log out and log in again.

---

## Port 8080 Is Already in Use

Error:

```text
bind: address already in use
```

Use another port:

```bash
sudo docker run -d --name dvwa-lab -p 8081:80 vulnerables/web-dvwa
```

Open:

```text
http://localhost:8081
```

---

## Container Stops Immediately

Check all containers:

```bash
sudo docker ps -a
```

View logs:

```bash
sudo docker logs dvwa-lab
```

Remove and recreate the container:

```bash
sudo docker rm -f dvwa-lab
sudo docker run -d --name dvwa-lab -p 8080:80 vulnerables/web-dvwa
```

---

## DVWA Page Does Not Open

Check whether the container is running:

```bash
sudo docker ps
```

Test the local web server:

```bash
curl -I http://localhost:8080
```

Restart the container:

```bash
sudo docker restart dvwa-lab
```

---

## Database Setup Fails

Restart the container:

```bash
sudo docker restart dvwa-lab
```

Open:

```text
http://localhost:8080/setup.php
```

Click:

```text
Create / Reset Database
```

---

## Stored Alert Keeps Appearing

Reset the DVWA database from:

```text
http://localhost:8080/setup.php
```

Then click:

```text
Create / Reset Database
```

---

# 23) Cleanup Commands

Stop the DVWA container:

```bash
sudo docker stop dvwa-lab
```

Remove the container:

```bash
sudo docker rm dvwa-lab
```

Remove the Docker image:

```bash
sudo docker rmi vulnerables/web-dvwa
```

Remove stopped containers:

```bash
sudo docker container prune
```

Remove unused Docker resources:

```bash
sudo docker system prune
```

> [!CAUTION]
> `docker system prune` removes unused Docker resources. Review the confirmation message before continuing.

---

# 24) Quick Glossary

| Term | Meaning |
|---|---|
| **XSS** | Cross-Site Scripting vulnerability |
| **Payload** | Test input used to demonstrate a vulnerability |
| **Reflected XSS** | Payload is immediately returned in the response |
| **Stored XSS** | Payload is permanently saved and later executed |
| **DOM XSS** | Client-side JavaScript creates the vulnerability |
| **DOM** | Browser representation of an HTML document |
| **Sanitization** | Removal of unsafe HTML or script content |
| **Output Encoding** | Converting dangerous characters into safe text |
| **CSP** | Browser security policy controlling allowed content |
| **HttpOnly** | Cookie flag blocking direct JavaScript access |
| **DVWA** | Intentionally vulnerable web application for training |
| **Docker Image** | Packaged application template used to create containers |
| **Docker Container** | Running instance of a Docker image |

---

## Final Reminder

Cross-Site Scripting testing is useful for:

- Learning secure web development
- Understanding browser-side attacks
- Testing your own applications
- Authorized penetration testing
- Cybersecurity practical laboratories
- Bug-bounty testing within the approved scope

Use only harmless demonstration payloads in your local lab.

Never test real websites without explicit authorization, never collect another person's data, and always document the affected input, execution context, security impact, and recommended fix.
