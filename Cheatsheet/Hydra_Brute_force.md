# ⚡ Hydra Lab — Simple HTTP Brute-Force Demo on Kali Linux

> ❌ Never use Hydra against public websites, accounts, servers, or systems you do not own or have permission to test.

---

## 📌 Repository Purpose

The purpose of this repository is to understand:

* How HTTP login brute-force attacks work
* How Hydra sends repeated login requests
* How failed login responses are detected
* How brute-force activity appears in server logs
* How developers can protect login systems from these attacks

---

## 🔥 What Is Hydra?

Hydra is a fast and modular password-guessing tool used for testing authentication security.

It supports several network services, including:

* HTTP and HTTPS forms
* SSH
* FTP
* SMTP
* Telnet
* MySQL
* PostgreSQL
* SMB
* RDP

In this lab, Hydra is used only against a small PHP login page hosted on the local Kali Linux machine.

---

## 🧪 Lab Environment

| Component        | Purpose                     |
| ---------------- | --------------------------- |
| Kali Linux       | Lab operating system        |
| Hydra            | Password-testing tool       |
| PHP CLI          | Runs the local login server |
| RockYou wordlist | Provides test passwords     |
| cURL             | Tests the login response    |
| Nano             | Creates the PHP file        |

---

# 🛠️ Lab Setup

Run each command block separately.

---

## 1. Update Kali Linux

```bash
sudo apt update
```

This command updates the available package information.

---

## 2. Install PHP and Hydra

```bash
sudo apt install -y php-cli hydra curl
```

This installs:

* PHP command-line tools
* Hydra
* cURL

Verify the installations:

```bash
php --version
hydra -h
curl --version
```

---

## 3. Create the Demo Project Folder

```bash
mkdir -p ~/hydra-demo
cd ~/hydra-demo
```

The `mkdir -p` command creates the project directory if it does not already exist.

---

## 4. Create the PHP Login Page

Open a new file using Nano:

```bash
nano index.php
```

Paste the following PHP code into `index.php`:

```php
<?php

$correct_user = "demo";
$correct_pass = "password123";

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    $user = $_POST['username'] ?? '';
    $pass = $_POST['password'] ?? '';

    if ($user === $correct_user && $pass === $correct_pass) {
        echo "Login successful. Welcome, " . htmlentities($user) . "!";
    } else {
        echo "Login failed: Invalid username or password.";
    }

    exit;
}

?>

<!doctype html>
<html lang="en">
<head>
    <meta charset="utf-8">
    <title>Hydra Demo Login</title>
</head>

<body>
    <h2>Demo Login</h2>

    <form method="POST" action="index.php">
        <label>
            Username:
            <input type="text" name="username">
        </label>

        <br><br>

        <label>
            Password:
            <input type="password" name="password">
        </label>

        <br><br>

        <input type="submit" value="Login">
    </form>
</body>
</html>
```

Save and close Nano:

```text
Ctrl + O
Enter
Ctrl + X
```

---

## 5. Understand the Demo Credentials

The PHP application contains the following test credentials:

```text
Username: demo
Password: password123
```

The application returns this message for an incorrect login:

```text
Login failed: Invalid username or password.
``` 

Hydra uses the substring `Login failed` to identify unsuccessful login attempts.

> These credentials are intentionally hardcoded only for this isolated educational lab. Real applications must never store passwords directly in source code.

---

## 6. Start the PHP Development Server

Move into the project directory:

```bash
cd ~/hydra-demo
```

Start the PHP server:

```bash
php -S 127.0.0.1:8000
```

The application will be available at:

```text
http://127.0.0.1:8000/index.php
```

Keep this terminal open while performing the lab.

Using `127.0.0.1` restricts the server to the local machine.

---

## 7. Test the Login Page in a Browser

Open the following address in your Kali Linux browser:

```text
http://127.0.0.1:8000/index.php
```

Test an incorrect password first:

```text
Username: demo
Password: wrongpassword
```

Expected response:

```text
Login failed: Invalid username or password.
```

Now test the correct credentials:

```text
Username: demo
Password: password123
```

Expected response:

```text
Login successful. Welcome, demo!
```

---

# 📚 Preparing the Wordlist

## 8. Check the Kali Wordlists Directory

Open another terminal and run:

```bash
cd /usr/share/wordlists
ls
```

You may see:

```text
rockyou.txt.gz
```

---

## 9. Decompress RockYou

Check whether the compressed file exists:

```bash
ls /usr/share/wordlists/rockyou.txt.gz
```

Decompress it:

```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

Confirm that the text file exists:

```bash
ls /usr/share/wordlists/rockyou.txt
```

> If `rockyou.txt` already exists, do not run the `gunzip` command again.

---

## 10. Create a Small Demo Wordlist

Create a smaller list containing the first 1,000 entries:

```bash
head -n 1000 /usr/share/wordlists/rockyou.txt > ~/rockyou-1000.txt
```

Check the number of entries:

```bash
wc -l ~/rockyou-1000.txt
```

Add the lab password to the end of the file:

```bash
echo "password123" >> ~/rockyou-1000.txt
```

Confirm that it was added:

```bash
tail -n 5 ~/rockyou-1000.txt
```

Expected output should include:

```text
password123
```

---

# 🔎 Testing the HTTP Response

## 11. Confirm the Failed Login Message

Run:

```bash
curl -s -X POST http://127.0.0.1:8000/index.php \
  -d "username=wrong&password=bad"
```

Expected output:

```text
Login failed: Invalid username or password.
```

Hydra needs a consistent failure message to distinguish incorrect credentials from successful credentials.

---

## 12. Confirm the Successful Login Message

Run:

```bash
curl -s -X POST http://127.0.0.1:8000/index.php \
  -d "username=demo&password=password123"
```

Expected output:

```text
Login successful. Welcome, demo!
```

---

# ⚔️ Running the Controlled Hydra Test

## 13. Run Hydra from Another Terminal

Make sure the PHP server is still running.

Then execute:

```bash
hydra -l demo \
  -P ~/rockyou-1000.txt \
  127.0.0.1 \
  http-post-form \
  "/index.php:username=^USER^&password=^PASS^:Login failed" \
  -s 8000 \
  -t 4 \
  -f \
  -V
```

Hydra will test passwords from the small wordlist against the local PHP login page.

---

## 🧩 Hydra Command Explanation

| Option                  | Meaning                                      |
| ----------------------- | -------------------------------------------- |
| `-l demo`               | Uses `demo` as the username                  |
| `-P ~/rockyou-1000.txt` | Uses the specified password list             |
| `127.0.0.1`             | Targets the local mac hine                    |
| `http-post-form`        | Tests an HTTP POST login form                |
| `/index.php`            | Login page path                              |
| `username=^USER^`       | Replaces `^USER^` with the username          |
| `password=^PASS^`       | Replaces `^PASS^` with each password         |
| `Login failed`          | Failure-response text                        |
| `-s 8000`               | Uses port `8000`                             |
| `-t 4`                  | Runs four parallel tasks                     |
| `-f`                    | Stops after finding the first valid password |
| `-V`                    | Displays every login attempt                 |

---

## ✅ Expected Result

When Hydra reaches the correct password, it should display output similar to:

```text
[8000][http-post-form] host: 127.0.0.1
login: demo
password: password123
```

The exact formatting may differ depending on the Hydra version.

---

# 📊 Observing the Server Logs

Return to the terminal running:

```bash
php -S 127.0.0.1:8000
```

You should see multiple HTTP requests arriving in a short period.

This demonstrates that brute-force activity can create:

* Many repeated POST requests
* Multiple failed login attempts
* Requests from the same source address
* A high request rate within a short time

These patterns can be detected by server-side monitoring systems.

---

# 🛡️ How to Defend Against Brute-Force Attacks

Real login systems should use multiple security controls.

## 1. Rate Limiting

Limit how many login attempts a user or IP address can make within a specific period.

Example:

```text
Maximum 5 login attempts per minute
```

---

## 2. Temporary Account Lockout

Temporarily lock an account after several failed login attempts.

Example:

```text
Lock the account for 15 minutes after 5 failed attempts
```

Avoid permanent lockouts because attackers could intentionally lock legitimate users out.

---

## 3. Multi-Factor Authentication

Require an additional verification method, such as:

* Authenticator application
* Security key
* One-time verification code
* Biometric verification

A stolen password alone will not be enough to access the account.

---

## 4. Strong Password Hashing

Passwords should never be stored as plain text.

Use secure password-hashing algorithms such as:

* Argon2
* bcrypt
* scrypt

---

## 5. Logging and Monitoring

Monitor:

* Repeated login failures
* Unusually high request rates
* Login attempts against many accounts
* Login attempts from unusual locations
* Successful access after many failures

---

## 6. CAPTCHA or Challenge Systems

A CAPTCHA can be introduced after suspicious or repeated login failures.

It should not necessarily appear for every user because that can reduce usability.

---

## 7. Web Application Firewall

A WAF can identify and block suspicious automated login traffic.

---

## 8. Generic Error Messages

Avoid revealing whether the username or password was incorrect.

Recommended message:

```text
Invalid username or password.
```

This prevents attackers from easily identifying valid usernames.

---

# 🧹 Stop and Clean Up the Lab

## Stop the PHP Server

In the PHP server terminal, press:

```text
Ctrl + C
```

---

## Remove the Demo Files

```bash
rm -rf ~/hydra-demo
rm -f ~/rockyou-1000.txt
```

This removes the PHP application and the small test wordlist.

---

# 🐞 Troubleshooting

## PHP Command Not Found

Install PHP CLI:

```bash
sudo apt update
sudo apt install -y php-cli
```

---

## Hydra Command Not Found

Install Hydra:

```bash
sudo apt install -y hydra
```

---

## Port 8000 Is Already in Use

Check which process is using the port:

```bash
sudo ss -ltnp | grep 8000
```

Alternatively, start PHP on another port:

```bash
php -S 127.0.0.1:8080
```

Then update the Hydra command:

```bash
hydra -l demo \
  -P ~/rockyou-1000.txt \
  127.0.0.1 \
  http-post-form \
  "/index.php:username=^USER^&password=^PASS^:Login failed" \
  -s 8080 \
  -t 4 \
  -f \
  -V
```

---

## RockYou Is Already Decompressed

Check the file:

```bash
ls /usr/share/wordlists/rockyou.txt
```

If it exists, skip the decompression step.

---

## Hydra Does Not Find the Password

Confirm that the password exists in the wordlist:

```bash
grep -n "^password123$" ~/rockyou-1000.txt
```

Confirm the failure response:

```bash
curl -s -X POST http://127.0.0.1:8000/index.php \
  -d "username=wrong&password=bad"
```

Confirm the field names in the PHP form are:

```html
name="username"
name="password"
```

---

# ⚖️ Ethical and Legal Notice

This project is provided strictly for cybersecurity education and authorized security testing.

Do not use the commands or techniques in this repository against:

* Public websites
* Social media accounts
* Email accounts
* College or company systems
* Wi-Fi routers
* Cloud servers
* Any system without explicit permission

Unauthorized access attempts may be illegal and can result in account suspension, academic action, employment consequences, or criminal penalties.

---
