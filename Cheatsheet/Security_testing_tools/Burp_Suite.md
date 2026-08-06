# Burp Suite — How Hackers Intercept & Test Logins 🔓

A beginner-friendly, **local-only** practical showing how Burp Suite can intercept, inspect, modify, and replay a DVWA login request.

> This lab is for DVWA or another application you own. Do not intercept other people’s traffic, test public login pages, or attempt unauthorized account access.

---

## Lab Flow

```text
Terminal 1 → Start Burp Suite
Terminal 2 → Start DVWA
Burp Browser → Open DVWA and intercept the login request
```

---

## Part 1 — Install Burp Suite on Kali Linux

```bash
sudo apt update
sudo apt install burpsuite -y
```

Start Burp Suite:

```bash
burpsuite
```

When Burp opens:

1. Select **Temporary project**.
2. Click **Next**.
3. Select **Use Burp defaults**.
4. Click **Start Burp**.

Burp Suite Community Edition is enough for this lab.

---

## Part 2 — Start DVWA in a New Terminal

Open another terminal.

### When DVWA is already downloaded

```bash
cd ~/DVWA
docker compose up -d
docker compose ps
```

Open DVWA at:

```text
http://localhost:4280/
```

### When DVWA has not been downloaded

```bash
cd ~
git clone https://github.com/digininja/DVWA.git
cd DVWA
docker compose up -d
```

If Docker requires administrator permission:

```bash
sudo docker compose up -d
```

If the database setup page appears, click **Create / Reset Database**.

Default DVWA credentials:

```text
Username: admin
Password: password
```

These credentials are intentionally weak because DVWA is a training application.

---

## Part 3 — Open DVWA Through Burp

In Burp Suite, go to:

```text
Proxy → Intercept
```

Click:

```text
Open Browser
```

Burp’s built-in browser is already configured to send traffic through Burp Proxy.

In the Burp browser, open:

```text
http://localhost:4280/login.php
```

---

## Part 4 — Intercept the Login Request

In Burp, make sure this is enabled:

```text
Proxy → Intercept → Intercept is on
```

In the Burp browser, enter:

```text
Username: admin
Password: password
```

Click **Login**.

The browser pauses because Burp has captured the request before it reaches DVWA.

A simplified request may look like:

```http
POST /login.php HTTP/1.1
Host: localhost:4280
Content-Type: application/x-www-form-urlencoded
Cookie: PHPSESSID=example-session-value

username=admin&password=password&Login=Login&user_token=example-token
```

Your cookie, token, headers, and content length will be different.

---

## Part 5 — Understand the Request

### Request method

```http
POST /login.php
```

The browser is sending login data to the server.

### Host

```http
Host: localhost:4280
```

This identifies the local DVWA server.

### Content type

```http
Content-Type: application/x-www-form-urlencoded
```

This shows how the form fields are encoded.

### Session cookie

```http
Cookie: PHPSESSID=...
```

The cookie identifies the current browser session.

### Login parameters

```text
username=admin
password=password
```

These are the submitted login values.

### CSRF token

```text
user_token=...
```

DVWA may include a changing token to protect the form from cross-site request forgery.

---

## Part 6 — Forward the Login Request

After reviewing the request, click:

```text
Forward
```

If Burp captures another request, click **Forward** again.

To stop pausing every request, click the interception button until it shows:

```text
Intercept is off
```

The browser should now open the DVWA dashboard.

---

## Part 7 — View the Request in HTTP History

Go to:

```text
Proxy → HTTP history
```

Find:

```text
POST /login.php
```

Select it to inspect:

- Request headers
- Request body
- Username and password fields
- Session cookie
- CSRF token
- Response status code
- Redirect location
- Login success or failure response

HTTP history continues recording proxied traffic even when interception is turned off.

---

## Part 8 — Replay the Login with Repeater

In **Proxy → HTTP history**:

1. Right-click the `POST /login.php` request.
2. Select **Send to Repeater**.
3. Open the **Repeater** tab.

### Test an incorrect password

Change:

```text
password=password
```

To:

```text
password=wrongpassword
```

Click:

```text
Send
```

Review the response and note changes in:

- Status code
- Response length
- Redirect location
- Error text
- Page title

### Test the correct DVWA password

Change it back to:

```text
password=password
```

Click **Send** again and compare the response.

> If the token or session has expired, capture a fresh login request and send the new request to Repeater.

This demonstrates controlled manual testing without running an automated password attack.

---

## Part 9 — Modify a Request Before Forwarding

Turn interception on again:

```text
Proxy → Intercept → Intercept is on
```

Log out of DVWA and submit:

```text
Username: admin
Password: wrongpassword
```

When Burp captures the request, find:

```text
password=wrongpassword
```

Change it to the known local DVWA password:

```text
password=password
```

Click **Forward**.

The server receives the modified request instead of the original browser input.

This does **not** bypass authentication. The server still accepts only valid credentials.

---

## Part 10 — What This Lab Demonstrates

### Plain HTTP exposes login data

When a login page uses unencrypted HTTP, credentials can be visible to a proxy or another party with a suitable network position.

Production login pages must use HTTPS.

### Weak default passwords are dangerous

Credentials such as `admin/password` are predictable and should never be used in production.

### Missing rate limiting increases risk

A secure login should limit repeated attempts and detect suspicious behaviour.

### Detailed errors may reveal usernames

Use a generic message such as:

```text
Invalid username or password
```

### Weak session handling can expose accounts

A secure application should regenerate the session identifier after login and protect session cookies.

---

## Part 11 — Recommended Login Defences

- Use HTTPS for the complete session.
- Hash passwords with Argon2id, bcrypt, or scrypt.
- Add rate limiting and progressive delays.
- Use generic authentication errors.
- Enable multi-factor authentication.
- Regenerate the session identifier after login.
- Set `HttpOnly`, `Secure`, and suitable `SameSite` cookie attributes.
- Use CSRF protection where required.
- Log suspicious login activity.
- Remove default credentials.
- Enforce authorization checks on the server.

---

## Part 12 — Stop DVWA

```bash
cd ~/DVWA
docker compose down
```

Verify that the containers stopped:

```bash
docker ps
```

Then close Burp Suite.

---

## Common Problems and Fixes

### `burpsuite: command not found`

```bash
sudo apt update
sudo apt install burpsuite -y
```

### DVWA does not open

```bash
cd ~/DVWA
docker compose ps
docker compose logs
```

Restart it:

```bash
docker compose down
docker compose up -d
```

### Browser keeps loading

A request may be waiting in Burp.

Go to:

```text
Proxy → Intercept
```

Click **Forward**, or set:

```text
Intercept is off
```

### No requests appear in Burp

Use Burp’s built-in browser:

```text
Proxy → Intercept → Open Browser
```

Then open:

```text
http://localhost:4280/
```

### Repeater login always fails

The CSRF token or session may have changed. Capture a fresh login request and send it to Repeater again.

### Docker permission denied

```bash
sudo docker compose up -d
```

For a permanent Docker group setup:

```bash
sudo usermod -aG docker "$USER"
```

Sign out and sign back in before trying again.

---

## Expected Result

Burp Suite intercepts the local DVWA login request. You can inspect the username, password field, headers, session cookie, and CSRF token; forward the request; review it in HTTP history; and manually compare controlled request changes using Repeater.

---

## Important Limitation

Intercepting or modifying a request does not automatically break authentication. It helps identify weaknesses such as plain HTTP, weak credentials, information leakage, missing rate limits, insecure session handling, and faulty authorization logic.

Every scanner or proxy observation must be manually verified before being reported as a confirmed vulnerability.

---

## Official References

- Kali Burp Suite package: https://www.kali.org/tools/burpsuite/
- Burp getting started: https://portswigger.net/burp/documentation/desktop/getting-started
- Burp Proxy interception: https://portswigger.net/burp/documentation/desktop/getting-started/intercepting-http-traffic
- Burp Repeater: https://portswigger.net/burp/documentation/desktop/tools/repeater
- Official DVWA repository: https://github.com/digininja/DVWA
