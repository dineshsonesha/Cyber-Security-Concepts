# 🔐 Session Hijacking Practical Demo — Cheat Sheet

## Introduction

**Session Hijacking** occurs when an attacker obtains a valid session ID and uses it to access another user's active session without knowing the username or password.

Basic flow:

1. Victim logs in.
2. Server creates a session ID.
3. Attacker copies the session ID.
4. Attacker adds it to another browser.
5. The server treats the attacker as the logged-in victim.

> [!WARNING]
> Use this practical only on your own local application or an authorized cybersecurity lab.

---

## 01) Install PHP

```bash
sudo apt update
sudo apt install php -y
```

Check PHP:

```bash
php --version
```

---

## 02) Create Project Folder

```bash
mkdir session-demo
cd session-demo
```

Project structure:

```text
session-demo/
├── login.php
├── dashboard.php
└── logout.php
```

---

## 03) Create `login.php`

```bash
nano login.php
```

```php
<?php
// Lab-only insecure cookie configuration
session_set_cookie_params([
    'lifetime' => 0,
    'path' => '/',
    'secure' => false,
    'httponly' => false,
    'samesite' => 'Lax'
]);

session_start();

if ($_SERVER['REQUEST_METHOD'] === 'POST') {
    // Lab-only login without password validation
    $_SESSION['user'] = 'admin';

    header('Location: dashboard.php');
    exit();
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Session Login</title>
</head>
<body>

    <h2>Login — Test Application</h2>

    <form method="post">
        <button type="submit">Login as Admin</button>
    </form>

    <p><a href="dashboard.php">Go to Dashboard</a></p>

</body>
</html>
```

---

## 04) Create `dashboard.php`

```bash
nano dashboard.php
```

```php
<?php
session_start();

if (!isset($_SESSION['user'])) {
    echo '<p>Not logged in. <a href="login.php">Login</a></p>';
    exit();
}
?>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Session Dashboard</title>
</head>
<body>

    <h2>
        Welcome,
        <?php echo htmlspecialchars($_SESSION['user'], ENT_QUOTES, 'UTF-8'); ?>!
    </h2>

    <p>
        Session ID:
        <strong>
            <?php echo htmlspecialchars(session_id(), ENT_QUOTES, 'UTF-8'); ?>
        </strong>
    </p>

    <p>
        PHPSESSID Cookie:
        <strong>
            <?php
            echo isset($_COOKIE['PHPSESSID'])
                ? htmlspecialchars($_COOKIE['PHPSESSID'], ENT_QUOTES, 'UTF-8')
                : 'None';
            ?>
        </strong>
    </p>

    <p><a href="logout.php">Logout</a></p>

</body>
</html>
```

> [!NOTE]
> Displaying the session ID is intentionally insecure and is used only for this local demonstration.

---

## 05) Create `logout.php`

```bash
nano logout.php
```

```php
<?php
session_start();

$_SESSION = [];

if (ini_get('session.use_cookies')) {
    $params = session_get_cookie_params();

    setcookie(
        session_name(),
        '',
        time() - 42000,
        $params['path'],
        $params['domain'],
        $params['secure'],
        $params['httponly']
    );
}

session_destroy();

header('Location: login.php');
exit();
```

---

## 06) Run the PHP Server

Inside the `session-demo` folder:

```bash
php -S 0.0.0.0:8081
```

Open:

```text
http://localhost:8081/login.php
```

Keep the terminal running.

---

# 07) Practical Demonstration

## Step 1 — Victim Login in Browser A

Open:

```text
http://localhost:8081/login.php
```

Click:

```text
Login as Admin
```

The dashboard displays:

```text
Welcome, admin!
```

---

## Step 2 — Copy Victim Session Cookie

In Browser A:

1. Press `F12`.
2. Open **Application** or **Storage**.
3. Open **Cookies**.
4. Select `http://localhost:8081`.
5. Find `PHPSESSID`.
6. Copy its value.

Example:

```text
a1b2c3d4e5f67890
```

---

## Step 3 — Add Cookie in Browser B

Open another browser or an incognito window.

Visit:

```text
http://localhost:8081/login.php
```

Do not log in.

Open Developer Tools and add or edit this cookie:

| Property | Value |
|---|---|
| Name | `PHPSESSID` |
| Value | Paste Browser A session ID |
| Domain | `localhost` |
| Path | `/` |

Open:

```text
http://localhost:8081/dashboard.php
```

---

## Step 4 — Verify the Result

Browser B should display:

```text
Welcome, admin!
```

Browser B accessed the victim's session without entering login credentials.

```text
Session Hijacking Demonstration Successful
```

---

## Observation Table

| Step | Observation |
|---|---|
| Victim logs in | Server creates an authenticated session |
| Browser receives `PHPSESSID` | Cookie identifies the active session |
| Cookie is copied | Another browser obtains the same session ID |
| Browser B opens dashboard | Server treats Browser B as the victim |

---

## Result

A vulnerable PHP application was created and run locally on port `8081`.

The victim's `PHPSESSID` cookie was copied from Browser A to Browser B. Browser B then accessed the authenticated dashboard without entering a username or password.

This demonstrates that possession of a valid session ID can allow unauthorized session access.

---

## Prevention

Use the following protections in real applications:

- Enable `HttpOnly` cookies.
- Enable `Secure` cookies and use HTTPS.
- Regenerate the session ID after login.
- Use `SameSite=Strict` or `Lax`.
- Set short session expiration times.
- Destroy the session properly during logout.
- Protect the application from XSS.
- Ask for re-authentication before sensitive actions.

Example:

```php
session_regenerate_id(true);
```

---

## Stop the Server

Press:

```text
Ctrl + C
```

---

## Final Reminder

Never copy or reuse session cookies from real users or websites.

This demonstration is only for a local and authorized cybersecurity lab.
