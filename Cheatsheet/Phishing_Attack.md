# SEToolkit Phishing Awareness Lab

> **Use only in your own Kali/VirtualBox lab with dummy credentials.**
> Do not send the page to real users, expose it to the Internet, or enter real passwords.

## 1. Check Kali Linux IP Address

Open a **new terminal** and run:

```bash
ifconfig
```

Look for the IP address of your active interface.

Example:

```text
inet 10.0.2.15
```

You can also verify it using:

```bash
ip addr
```

For this lab, assume the Kali IP is:

```text
10.0.2.15
```

---

## 2. Start SEToolkit

Open another terminal:

```bash
sudo setoolkit
```

If SEToolkit shows the terms-of-service message, accept it only for your authorized lab.

---

## 3. Select Social Engineering Attack

From the main SEToolkit menu, select:

```text
1
```

This opens:

```text
Social-Engineering Attacks
```

---

## 4. Select Website Attack Vectors

Enter:

```text
2
```

This opens:

```text
Website Attack Vectors
```

---

## 5. Select Credential Harvester

Enter:

```text
3
```

This opens:

```text
Credential Harvester Attack Method
```

---

## 6. Select Web Templates

Enter:

```text
1
```

This selects:

```text
Web Templates
```

SEToolkit will ask for the IP address used to receive the form submission.

If it already shows:

```text
10.0.2.15
```

press:

```text
ENTER
```

Otherwise type:

```text
10.0.2.15
```

and press Enter.

---

## 7. Select the Training Login Template

SEToolkit may display several built-in templates.

For this lab, choose the training/demo template available in your version.

If your classroom setup specifically uses option `2`, enter:

```text
2
```

> Menu names can change between SEToolkit versions. Use the option your instructor has designated for the local training page. Do not use real accounts or real credentials.

---

## 8. Keep SEToolkit Running

After selecting the template, SEToolkit starts a local web server.

Do not close this terminal.

You may see output similar to:

```text
[*] Credential Harvester is running
[*] Information will be displayed here
```

---

## 9. Open Firefox

Open Firefox on the lab machine or another VM connected to the same authorized test network.

In the address bar enter:

```text
http://10.0.2.15
```

Press Enter.

The local awareness login page should appear.

---

## 10. Test with Dummy Credentials

Enter only fake data such as:

```text
Username: demo_user
Password: Demo12345
```

Submit the form.

Do **not** enter:

- Gmail passwords
- College account passwords
- Banking passwords
- OTPs
- Recovery codes
- Real personal credentials

---

## 11. Check the SEToolkit Terminal

Return to the terminal where SEToolkit is running.

The submitted **dummy** values may appear in the terminal output.

This demonstrates how a phishing page can capture information entered into a fake login form.

---

# Full Command / Menu Flow

```text
New Terminal
    |
    |-- ifconfig
    |      |
    |      |-- Check IP: 10.0.2.15
    |
    v

sudo setoolkit
    |
    |-- 1  Social-Engineering Attacks
    |
    |-- 2  Website Attack Vectors
    |
    |-- 3  Credential Harvester Attack Method
    |
    |-- 1  Web Templates
    |
    |-- ENTER on 10.0.2.15
    |
    |-- 2  Classroom/Training Template
    |
    v

Firefox
    |
    |-- http://10.0.2.15
    |
    |-- Enter dummy username/password
    |
    v

SEToolkit Terminal
    |
    |-- Observe submitted dummy values
```

---

# What This Lab Demonstrates

A phishing attack usually works like this:

```text
Fake Link
   ↓
Fake Login Page
   ↓
User Enters Credentials
   ↓
Data Goes to Attacker-Controlled Page
```

The page can look similar to a legitimate login page, which is why users may trust it.

---

# Red Flags of Phishing

Check for:

```text
Suspicious URL
Wrong domain name
Unexpected login request
Urgent warning message
Spelling mistakes
Strange sender address
Shortened links
Requests for OTP/password
```

---

# Protection

Use:

```text
MFA / 2FA
Password Manager
Official Website URLs
Strong Unique Passwords
Passkeys
Authenticator Apps
```

Before entering credentials, always check the website domain carefully.

---

# Result

The SEToolkit phishing awareness lab was performed on an isolated local system. The Kali Linux IP address was checked using `ifconfig`, SEToolkit's Website Attack Vector and Credential Harvester training flow was opened, and the local page was accessed through Firefox using:

```text
http://10.0.2.15
```

Dummy credentials were used to observe how information submitted to a fake login page can be captured. The activity demonstrates the importance of checking URLs, avoiding suspicious links, and using MFA.
