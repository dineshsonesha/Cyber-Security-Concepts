# Linux Hardening Checklist: Steps to Secure a Production Server

> **Platform:** Commands use Ubuntu/Debian by default. RHEL/Rocky/AlmaLinux alternatives are shown where needed.
>
> **Safety:** Use only on servers you own or are authorized to administer. Test in staging first. Keep one working SSH session open while changing SSH settings.

---

## Contents

1. Production Server Hardening Checklist
2. Practical: Identifying the Current User and Shell Privileges
3. Practical: Auditing System Users and Shadow File Analysis
4. Practical: Mastering File Permissions with `chmod` and `chown`
5. Practical: Hardening SSH Configuration and Checking Service Status
6. Practical: Real-Time Log Monitoring
7. Final Verification Checklist
8. Common Mistakes
9. Official References

---

# 1. Production Server Hardening Checklist

Linux hardening reduces unnecessary users, services, permissions, ports, and attack surfaces while keeping required applications working.

## 1.1 Record System Information

```bash
hostnamectl
cat /etc/os-release
uname -a
timedatectl
df -h
free -h
uptime
```

Record:

- Linux distribution and version
- Kernel version
- Hostname
- Time synchronization status
- Disk and memory usage
- Current system load

---

## 1.2 Install Security Updates

### Ubuntu/Debian

```bash
sudo apt update
sudo apt upgrade -y
sudo apt autoremove --purge -y
```

Check whether a reboot is required:

```bash
if [ -f /var/run/reboot-required ]; then
    cat /var/run/reboot-required
else
    echo "No reboot is currently required."
fi
```

### RHEL/Rocky/AlmaLinux

```bash
sudo dnf upgrade --refresh -y
```

> Schedule production reboots during an approved maintenance window.

---

## 1.3 Audit Listening Ports and Services

```bash
sudo ss -tulpn
```

Options:

| Option | Meaning |
|---|---|
| `-t` | TCP sockets |
| `-u` | UDP sockets |
| `-l` | Listening sockets |
| `-p` | Related process |
| `-n` | Numerical ports and addresses |

List running services:

```bash
systemctl --type=service --state=running
```

List enabled startup services:

```bash
systemctl list-unit-files --type=service --state=enabled
```

Disable an unnecessary service only after checking dependencies:

```bash
sudo systemctl disable --now SERVICE_NAME
```

---

## 1.4 Configure a Host Firewall

### Ubuntu UFW

Allow SSH before enabling the firewall:

```bash
sudo ufw allow OpenSSH
```

Allow required web ports:

```bash
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp
```

Enable and verify:

```bash
sudo ufw enable
sudo ufw status numbered
```

### RHEL firewalld

```bash
sudo systemctl enable --now firewalld
sudo firewall-cmd --permanent --add-service=ssh
sudo firewall-cmd --permanent --add-service=https
sudo firewall-cmd --reload
sudo firewall-cmd --list-all
```

> Cloud servers may also require AWS Security Groups, Azure NSGs, GCP firewall rules, or another provider firewall.

---

## 1.5 Review Administrative Access

Ubuntu/Debian sudo members:

```bash
getent group sudo
```

RHEL-based systems:

```bash
getent group wheel
```

Review sudo rules safely:

```bash
sudo visudo
sudo visudo -c
sudo ls -la /etc/sudoers.d/
```

> Do not edit `/etc/sudoers` with a normal editor. A syntax error can break administrative access.

---

## 1.6 Review Active Sessions and Login History

```bash
who
w
last
sudo lastb
```

Check one account's password status:

```bash
sudo passwd -S USERNAME
```

Typical status values:

- `P` — Password is set
- `L` — Password is locked
- `NP` — No password is set

Exact output can vary by distribution.

---

## 1.7 Check AppArmor or SELinux

Ubuntu AppArmor:

```bash
sudo aa-status
```

RHEL SELinux:

```bash
getenforce
sestatus
```

A hardened RHEL production server normally keeps SELinux in:

```text
Enforcing
```

> Do not disable AppArmor or SELinux just to remove an application error. Correct the policy, path, label, or configuration.

---

## 1.8 Enable Automatic Security Updates on Ubuntu

```bash
sudo apt install unattended-upgrades -y
sudo dpkg-reconfigure --priority=low unattended-upgrades
sudo unattended-upgrade --dry-run --debug
```

Review configuration:

```bash
sudo cat /etc/apt/apt.conf.d/20auto-upgrades
```

---

## 1.9 Verify Backups

Production backups should be:

- Automated
- Encrypted
- Stored separately from the server
- Monitored for failure
- Protected with restricted permissions
- Tested through an actual restore

Finding backup-like directories:

```bash
sudo find / -xdev -type d -iname "*backup*" 2>/dev/null
```

This command does not prove that a valid backup exists. Confirm the job, destination, retention, and restoration procedure.

---

# 2. Practical: Identifying the Current User and Shell Privileges

## 2.1 Display the Current User

```bash
whoami
```

`whoami` shows the effective account running the command.

---

## 2.2 Display User and Group IDs

```bash
id
```

Example:

```text
uid=1000(dinesh) gid=1000(dinesh) groups=1000(dinesh),27(sudo)
```

| Field | Meaning |
|---|---|
| `uid` | User ID |
| `gid` | Primary group ID |
| `groups` | Additional groups |

A user in `sudo` or `wheel` may have administrative access.

---

## 2.3 Display Group Membership

```bash
groups
groups USERNAME
```

---

## 2.4 Identify the Shell

Login shell:

```bash
echo "$SHELL"
```

Current shell process:

```bash
ps -p $$ -o pid,ppid,user,comm,args
```

Account record:

```bash
getent passwd "$(whoami)"
```

Example:

```text
dinesh:x:1000:1000:Dinesh:/home/dinesh:/bin/bash
```

Format:

```text
username:password-marker:UID:GID:comment:home-directory:login-shell
```

---

## 2.5 Check sudo Privileges

```bash
sudo -l
```

Non-interactive check:

```bash
sudo -n true 2>/dev/null \
  && echo "Cached or passwordless sudo is available" \
  || echo "Sudo needs authentication or is not allowed"
```

`sudo -l` is more useful because it shows the actual policy.

---

## 2.6 Compare Real and Effective User IDs

```bash
id -ru
id -u
```

- `id -ru` — Real user ID
- `id -u` — Effective user ID

They are normally equal.

---

## 2.7 Identify Active Sessions

```bash
who
w
tty
pstree -s $$
```

Install `pstree` if required:

```bash
sudo apt install psmisc -y
```

### Record the Practical Result

```text
Current user:
UID:
Primary group:
Additional groups:
Login shell:
Home directory:
Sudo access:
Current terminal:
```

---

# 3. Practical: Auditing System Users and Shadow File Analysis

Linux stores public account information in `/etc/passwd` and protected password metadata in `/etc/shadow`.

## 3.1 Understand `/etc/passwd`

```bash
cat /etc/passwd
```

Example entry:

```text
dinesh:x:1000:1000:Dinesh:/home/dinesh:/bin/bash
```

| Field | Purpose |
|---|---|
| Username | Account name |
| `x` | Password data is stored elsewhere |
| UID | User identifier |
| GID | Primary group identifier |
| Comment | Description or full name |
| Home | Home directory |
| Shell | Login shell |

Use `getent` where LDAP, SSSD, or another identity source may be configured:

```bash
getent passwd
```

---

## 3.2 List Normal User Accounts

On many distributions, human accounts begin at UID 1000:

```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 65534 {print $1, $3, $6, $7}'
```

Confirm the configured UID range:

```bash
grep -E '^(UID_MIN|UID_MAX)' /etc/login.defs
```

---

## 3.3 Find UID 0 Accounts

```bash
getent passwd | awk -F: '$3 == 0 {print $1 ":" $3 ":" $6 ":" $7}'
```

Expected normal result:

```text
root:0:/root:/bin/bash
```

Any additional UID 0 account requires investigation. Do not immediately delete it. Check its owner, login history, SSH keys, sudo rules, processes, and service dependencies.

---

## 3.4 Find Accounts with Interactive Shells

```bash
getent passwd | awk -F: \
'$7 !~ /(nologin|false|sync|shutdown|halt)$/ {print $1 ":" $3 ":" $6 ":" $7}'
```

Common non-login shells:

```text
/usr/sbin/nologin
/bin/false
```

Review whether every interactive account still needs access.

---

## 3.5 Find Missing Home Directories

```bash
getent passwd | while IFS=: read -r user _ uid gid comment home shell; do
    if [ "$uid" -ge 1000 ] && [ "$uid" -lt 65534 ] && [ ! -d "$home" ]; then
        echo "Missing home directory: $user -> $home"
    fi
done
```

A missing home may be intentional for a service account, or it may indicate incomplete provisioning or account removal.

---

## 3.6 Understand `/etc/shadow`

Check its permissions:

```bash
sudo ls -l /etc/shadow
```

Typical protection is similar to:

```text
-rw-r----- 1 root shadow ...
```

Shadow format:

```text
username:password-data:last-change:min-days:max-days:warning:inactive:expire:reserved
```

> Never copy password hashes into screenshots, notes, Git repositories, tickets, or chat messages.

---

## 3.7 Analyze Password States without Printing Hashes

This command prints only a safe status label:

```bash
sudo awk -F: '
{
    if ($2 == "") {
        status = "EMPTY PASSWORD FIELD"
    } else if ($2 ~ /^[!*]/) {
        status = "LOCKED OR DISABLED"
    } else {
        status = "PASSWORD HASH PRESENT"
    }
    print $1 ": " status
}' /etc/shadow
```

Investigate any empty password field:

```bash
sudo passwd -S USERNAME
```

Lock an unauthorized account after approval:

```bash
sudo passwd -l USERNAME
```

Unlock an approved account:

```bash
sudo passwd -u USERNAME
```

> Password locking may not block SSH keys, existing sessions, cron jobs, or running services. Review every access path.

---

## 3.8 Check Password Aging

```bash
sudo chage -l USERNAME
```

Audit normal users:

```bash
getent passwd | awk -F: '$3 >= 1000 && $3 < 65534 {print $1}' |
while read -r user; do
    echo "===== $user ====="
    sudo chage -l "$user"
done
```

Set an approved expiry date:

```bash
sudo chage -E YYYY-MM-DD USERNAME
```

Example:

```bash
sudo chage -E 2026-12-31 contractor1
```

Remove expiry:

```bash
sudo chage -E -1 USERNAME
```

---

## 3.9 Review Login Activity

```bash
lastlog
last
sudo lastb
```

Find accounts that have never logged in:

```bash
lastlog | grep -i "Never logged in"
```

Service accounts often never log in, so review context before taking action.

---

## 3.10 Audit SSH Authorized Keys

Find authorized key files:

```bash
sudo find /home /root -xdev -type f -name authorized_keys -print 2>/dev/null
```

Check ownership and permissions without displaying keys:

```bash
sudo find /home /root -xdev -type f -name authorized_keys \
  -exec ls -l {} \; 2>/dev/null
```

Recommended permissions for user `deploy`:

```bash
sudo chown -R deploy:deploy /home/deploy/.ssh
sudo chmod 700 /home/deploy/.ssh
sudo chmod 600 /home/deploy/.ssh/authorized_keys
```

List fingerprints rather than sharing full keys:

```bash
sudo ssh-keygen -lf /home/deploy/.ssh/authorized_keys
```

---

## 3.11 Audit sudo Rules

Ubuntu:

```bash
getent group sudo
```

RHEL:

```bash
getent group wheel
```

Search active sudo rules:

```bash
sudo grep -R --line-number --no-messages \
  -E '^[[:space:]]*[^#].*(ALL|NOPASSWD)' \
  /etc/sudoers /etc/sudoers.d/
```

Validate:

```bash
sudo visudo -c
```

### Record the Practical Result

```text
UID 0 accounts:
Normal users:
Unexpected interactive shells:
Empty password fields:
Locked accounts:
Expired accounts:
Sudo users:
Authorized-key files checked:
Inactive accounts requiring review:
```

---

# 4. Practical: Mastering File Permissions (`chmod` and `chown`)

## 4.1 Create a Safe Practice Directory

```bash
mkdir -p ~/permission-lab/scripts
cd ~/permission-lab
touch app.env file.txt scripts/start.sh
ls -la
```

This prevents accidental practice on production system files.

---

## 4.2 Read Permission Output

```bash
ls -ld app.env scripts
```

Example:

```text
-rw-r--r-- 1 dinesh dinesh    0 Aug 3 12:00 app.env
drwxr-xr-x 2 dinesh dinesh 4096 Aug 3 12:00 scripts
```

Object type:

| Character | Type |
|---|---|
| `-` | Regular file |
| `d` | Directory |
| `l` | Symbolic link |

Permission groups:

```text
owner | group | others
rwx     rwx     rwx
```

---

## 4.3 Understand Numeric Modes

| Permission | Value |
|---|---:|
| Read `r` | 4 |
| Write `w` | 2 |
| Execute `x` | 1 |

Common modes:

| Mode | Meaning | Typical use |
|---|---|---|
| `600` | Owner read/write | Secret or private key |
| `640` | Owner read/write, group read | App configuration |
| `644` | Owner write, everyone read | Public non-secret file |
| `700` | Owner full access | Private directory |
| `750` | Owner full, group read/execute | App directory |
| `755` | Everyone read/execute | Public executable path |

---

## 4.4 Protect a Sensitive File

```bash
chmod 600 app.env
stat -c '%A %a %U:%G %n' app.env
```

Expected:

```text
-rw------- 600 dinesh:dinesh app.env
```

A `.env` file often contains credentials. Do not make it world-readable or commit it to Git.

---

## 4.5 Set Group Access

Create an application group:

```bash
sudo groupadd -f appteam
```

Assign the group:

```bash
sudo chown "$(whoami)":appteam app.env
```

Give the owner read/write and group read:

```bash
chmod 640 app.env
ls -l app.env
```

---

## 4.6 Change Ownership

Syntax:

```bash
sudo chown USER:GROUP FILE_OR_DIRECTORY
```

Examples:

```bash
sudo chown deploy:appteam app.env
sudo chown -R deploy:appteam /opt/freelancehub
```

> Verify paths before using `-R`. Recursive ownership changes on `/`, `/etc`, `/usr`, or `/var` can break a server.

---

## 4.7 Use Symbolic Permissions

Owner execute:

```bash
chmod u+x scripts/start.sh
```

Remove group and other write access:

```bash
chmod go-w file.txt
```

Add group read:

```bash
chmod g+r file.txt
```

Set exact access:

```bash
chmod u=rw,g=r,o= file.txt
```

Result:

```text
Owner: read/write
Group: read
Others: no access
```

---

## 4.8 Understand Directory Permissions

For a directory:

- `r` lists names
- `w` creates, removes, or renames entries
- `x` enters the directory and accesses contained paths

Example application ownership:

```bash
sudo chown -R deploy:www-data /opt/freelancehub
sudo find /opt/freelancehub -type d -exec chmod 750 {} \;
sudo find /opt/freelancehub -type f -exec chmod 640 {} \;
sudo chmod 750 /opt/freelancehub/scripts/start.sh
```

Adjust the service account and group to match your application.

---

## 4.9 Secure SSH File Permissions

```bash
chmod 700 ~/.ssh
chmod 600 ~/.ssh/id_ed25519
chmod 644 ~/.ssh/id_ed25519.pub
chmod 600 ~/.ssh/authorized_keys
chown -R "$(whoami)":"$(id -gn)" ~/.ssh
```

---

## 4.10 Find World-Writable Objects

World-writable files on the current filesystem:

```bash
sudo find / -xdev -type f -perm -0002 -print 2>/dev/null
```

World-writable directories:

```bash
sudo find / -xdev -type d -perm -0002 -print 2>/dev/null
```

`/tmp` is normally world-writable with the sticky bit:

```bash
stat -c '%A %a %U:%G %n' /tmp
```

Typical result:

```text
drwxrwxrwt 1777 root:root /tmp
```

---

## 4.11 Find SUID and SGID Files

SUID:

```bash
sudo find / -xdev -type f -perm -4000 -print 2>/dev/null
```

SGID:

```bash
sudo find / -xdev -type f -perm -2000 -print 2>/dev/null
```

These files are not automatically malicious. Compare them with a trusted baseline or package ownership.

Ubuntu package lookup:

```bash
dpkg -S /path/to/file
```

RHEL package lookup:

```bash
rpm -qf /path/to/file
```

---

## 4.12 Avoid `chmod 777`

Do not fix permission issues using:

```bash
chmod -R 777 /application
```

Instead:

1. Identify the service account.
2. Set the correct owner and group.
3. Grant only required permissions.
4. Test the application.
5. Read logs for denied access.

---

## 4.13 Clean Up the Lab

Check the path:

```bash
ls -ld ~/permission-lab
```

Remove it:

```bash
cd ~
rm -rf ~/permission-lab
```

---

# 5. Practical: Hardening SSH Configuration and Service Status

## 5.1 Prevent SSH Lockout

Before changing SSH:

1. Keep the current SSH connection open.
2. Open a second terminal for testing.
3. Verify key-based login.
4. Verify the user has sudo access.
5. Back up the configuration.
6. Run `sshd -t`.
7. Reload instead of restarting.
8. Close the original session only after a second login succeeds.

---

## 5.2 Check Installation and Service Status

Ubuntu package:

```bash
dpkg -l | grep openssh-server
```

RHEL package:

```bash
rpm -q openssh-server
```

Ubuntu service:

```bash
sudo systemctl status ssh --no-pager
```

RHEL service:

```bash
sudo systemctl status sshd --no-pager
```

Check enabled and active state:

```bash
sudo systemctl is-enabled ssh 2>/dev/null || sudo systemctl is-enabled sshd
sudo systemctl is-active ssh 2>/dev/null || sudo systemctl is-active sshd
```

Check the listening port:

```bash
sudo ss -ltnp | grep sshd
```

---

## 5.3 Inspect Effective SSH Settings

```bash
sudo sshd -T
```

Review important values:

```bash
sudo sshd -T | grep -E \
'^(port|permitrootlogin|passwordauthentication|pubkeyauthentication|permitemptypasswords|kbdinteractiveauthentication|maxauthtries|logingracetime|x11forwarding|allowtcpforwarding|clientaliveinterval|clientalivecountmax)'
```

Effective settings can come from defaults, the main file, included fragments, or `Match` blocks.

---

## 5.4 Back Up SSH Configuration

```bash
sudo cp -a /etc/ssh/sshd_config \
  "/etc/ssh/sshd_config.backup.$(date +%F-%H%M%S)"
```

Check included fragments:

```bash
sudo ls -la /etc/ssh/sshd_config.d/ 2>/dev/null
```

---

## 5.5 Test Key Authentication First

On the client computer:

```bash
ssh-keygen -t ed25519 -a 100
```

Copy the public key:

```bash
ssh-copy-id USERNAME@SERVER_IP
```

Test in a second terminal:

```bash
ssh USERNAME@SERVER_IP
sudo -v
```

Do not disable password authentication until this works.

---

## 5.6 Create a Hardening Fragment

On modern Ubuntu:

```bash
sudo nano /etc/ssh/sshd_config.d/99-hardening.conf
```

Suggested baseline:

```text
# Block direct root SSH login.
PermitRootLogin no

# Permit secure public-key login.
PubkeyAuthentication yes

# Reject accounts with empty passwords.
PermitEmptyPasswords no

# Reduce password/key guessing attempts.
MaxAuthTries 3

# Limit time available for authentication.
LoginGraceTime 30

# Disable X11 forwarding when unused.
X11Forwarding no

# Close inactive or unreachable sessions.
ClientAliveInterval 300
ClientAliveCountMax 2

# Record detailed authentication information.
LogLevel VERBOSE
```

After key login is verified, add:

```text
PasswordAuthentication no
KbdInteractiveAuthentication no
```

> Do not disable `KbdInteractiveAuthentication` if your SSH MFA setup needs it.

Optional restrictions that can break legitimate features:

```text
AllowTcpForwarding no
AllowAgentForwarding no
PermitTunnel no
```

Use them only when SSH tunnels, forwarding, and VPN tunnels are not required.

---

## 5.7 Restrict SSH Accounts

Allow specific users:

```text
AllowUsers deploy adminuser
```

Or use a group:

```text
AllowGroups sshusers
```

Create and populate the group:

```bash
sudo groupadd -f sshusers
sudo usermod -aG sshusers USERNAME
getent group sshusers
```

Ensure a working administrator matches the rule before reload.

---

## 5.8 Validate before Applying

Basic syntax validation:

```bash
sudo sshd -t
```

No output normally means basic validation passed.

Check final effective values:

```bash
sudo sshd -T | grep -E \
'^(permitrootlogin|passwordauthentication|pubkeyauthentication|permitemptypasswords|kbdinteractiveauthentication|maxauthtries|logingracetime|x11forwarding)'
```

For `Match` rules:

```bash
sudo sshd -T -C user=USERNAME,host="$(hostname)",addr=CLIENT_IP
```

---

## 5.9 Reload Safely

Ubuntu:

```bash
sudo systemctl reload ssh
```

RHEL:

```bash
sudo systemctl reload sshd
```

Verify:

```bash
sudo systemctl status ssh --no-pager 2>/dev/null || \
sudo systemctl status sshd --no-pager
```

Test from a second terminal:

```bash
ssh -vv USERNAME@SERVER_IP
```

Keep the first terminal open until the test succeeds.

---

## 5.10 Review SSH Logs

Ubuntu:

```bash
sudo journalctl -u ssh --since "30 minutes ago" --no-pager
sudo tail -n 100 /var/log/auth.log
```

RHEL:

```bash
sudo journalctl -u sshd --since "30 minutes ago" --no-pager
sudo tail -n 100 /var/log/secure
```

---

## 5.11 Optional Fail2ban Layer

Ubuntu:

```bash
sudo apt install fail2ban -y
sudo systemctl enable --now fail2ban
sudo fail2ban-client status
sudo fail2ban-client status sshd
```

Fail2ban does not replace SSH keys, firewall controls, least privilege, or monitoring.

---

# 6. Practical: Real-Time Log Monitoring

## 6.1 Follow New Journal Entries

```bash
sudo journalctl -f
```

Stop with `Ctrl+C`.

---

## 6.2 Follow One Service

Ubuntu SSH:

```bash
sudo journalctl -u ssh -f
```

RHEL SSH:

```bash
sudo journalctl -u sshd -f
```

Docker:

```bash
sudo journalctl -u docker -f
```

Nginx:

```bash
sudo journalctl -u nginx -f
```

Custom backend:

```bash
sudo journalctl -u freelancehub-backend.service -f
```

---

## 6.3 Display Recent Lines and Continue

```bash
sudo journalctl -u ssh -n 50 -f
```

- `-u` selects the service
- `-n 50` displays the latest 50 entries
- `-f` follows new entries

---

## 6.4 Filter by Time

Current boot:

```bash
sudo journalctl -b
```

Previous boot:

```bash
sudo journalctl -b -1
```

Last hour:

```bash
sudo journalctl --since "1 hour ago"
```

Specific time range:

```bash
sudo journalctl \
  --since "2026-08-03 17:00:00" \
  --until "2026-08-03 18:00:00"
```

---

## 6.5 Filter by Severity

Warnings and above:

```bash
sudo journalctl -p warning --since today
```

Errors:

```bash
sudo journalctl -p err --since "1 hour ago"
```

| Number | Priority |
|---:|---|
| 0 | Emergency |
| 1 | Alert |
| 2 | Critical |
| 3 | Error |
| 4 | Warning |
| 5 | Notice |
| 6 | Information |
| 7 | Debug |

---

## 6.6 Monitor Authentication Logs

Ubuntu:

```bash
sudo tail -F /var/log/auth.log
```

RHEL:

```bash
sudo tail -F /var/log/secure
```

`tail -F` keeps following after log rotation.

---

## 6.7 Watch SSH Authentication Events

Ubuntu:

```bash
sudo journalctl -u ssh -f |
grep --line-buffered -Ei \
'failed|accepted|invalid|disconnect|authentication'
```

RHEL:

```bash
sudo journalctl -u sshd -f |
grep --line-buffered -Ei \
'failed|accepted|invalid|disconnect|authentication'
```

Look for:

- Accepted public-key logins
- Failed password attempts
- Invalid usernames
- Authentication timeouts
- Repeated source IP addresses
- Unexpected disconnects

A single failure may be a typing error. Repeated or distributed failures should be investigated.

---

## 6.8 Check Login History

```bash
last
sudo lastb
who
w
```

---

## 6.9 Monitor Web Server Logs

Nginx:

```bash
sudo tail -F /var/log/nginx/access.log
sudo tail -F /var/log/nginx/error.log
```

Apache on Ubuntu:

```bash
sudo tail -F /var/log/apache2/access.log
sudo tail -F /var/log/apache2/error.log
```

---

## 6.10 Monitor Docker Logs

List containers:

```bash
docker ps
```

Follow backend logs:

```bash
docker logs -f --tail 100 freelancehub-backend
```

Add timestamps:

```bash
docker logs -f --timestamps --tail 100 freelancehub-backend
```

Last 30 minutes:

```bash
docker logs --since 30m freelancehub-backend
```

---

## 6.11 Find Failed Services

```bash
systemctl --failed
```

Inspect one service:

```bash
sudo systemctl status SERVICE_NAME --no-pager -l
sudo journalctl -u SERVICE_NAME -n 100 --no-pager
```

---

## 6.12 Review Kernel Security Messages

```bash
sudo journalctl -k -n 100 --no-pager
```

Follow new kernel messages:

```bash
sudo journalctl -k -f
```

Search important terms:

```bash
sudo journalctl -k --since today |
grep -Ei 'denied|segfault|oom|out of memory|blocked|apparmor|selinux'
```

---

## 6.13 Check Journal Storage

```bash
sudo journalctl --disk-usage
sudo ls -ld /var/log/journal
```

Controlled cleanup example:

```bash
sudo journalctl --vacuum-time=30d
```

Confirm legal, audit, and company retention requirements before removing historical logs. Do not delete logs during an active investigation.

---

## 6.14 Safe Monitoring Exercise

Terminal 1:

```bash
sudo journalctl -u ssh -f
```

Terminal 2:

```bash
ssh USERNAME@SERVER_IP
```

Observe the successful event in Terminal 1.

On your own lab server, enter one incorrect password and observe the failed event. Do not repeatedly generate failures on production because lockout controls or alerts may activate.

### Record the Practical Result

```text
SSH service state:
Latest accepted SSH login:
Latest failed SSH login:
Unexpected usernames:
Repeated source addresses:
Failed services:
Application errors:
Kernel warnings:
Journal disk usage:
Action taken:
```

---

# 7. Final Verification Checklist

## System

- [ ] OS, kernel, hostname, and time status recorded
- [ ] Security updates installed
- [ ] Reboot requirement checked
- [ ] Disk, memory, and load reviewed
- [ ] Backups and restoration tested

## Users

- [ ] All UID 0 accounts reviewed
- [ ] Human and service users reviewed
- [ ] Unused accounts handled after approval
- [ ] Interactive shells reviewed
- [ ] Empty password fields investigated
- [ ] Password aging and account expiry reviewed
- [ ] Sudo/wheel membership reviewed
- [ ] SSH keys and fingerprints reviewed

## Permissions

- [ ] Sensitive files are not public
- [ ] No application directory uses `777`
- [ ] Application ownership is correct
- [ ] SSH directories and keys use secure modes
- [ ] World-writable objects reviewed
- [ ] SUID and SGID files compared with a baseline

## Network

- [ ] Listening ports reviewed
- [ ] Unnecessary services disabled
- [ ] Host firewall enabled
- [ ] Only required ports allowed
- [ ] Cloud firewall rules reviewed
- [ ] Databases are not exposed publicly

## SSH

- [ ] Working administrative key tested
- [ ] Direct root login disabled
- [ ] Empty passwords rejected
- [ ] Password login disabled only after key testing
- [ ] Authentication attempts limited
- [ ] User/group restrictions checked
- [ ] `sshd -t` completed successfully
- [ ] SSH reloaded successfully
- [ ] Second connection tested before closing the first

## Monitoring

- [ ] Authentication logs reviewed
- [ ] Failed logins investigated
- [ ] Failed services investigated
- [ ] Application and container logs reviewed
- [ ] Kernel warnings reviewed
- [ ] Log retention configured
- [ ] Central logging and alerts considered

## Additional Controls

- [ ] AppArmor or SELinux active
- [ ] Automatic security updates configured
- [ ] Secrets stored outside source code
- [ ] Production credentials rotated under policy
- [ ] Incident response contacts documented

---

# 8. Common Mistakes

## Closing SSH Too Early

Keep the original connection open until another terminal successfully connects.

## Disabling Password Login before Testing Keys

Test:

```bash
ssh USERNAME@SERVER_IP
sudo -v
```

Then disable password authentication.

## Applying Invalid SSH Configuration

Always run:

```bash
sudo sshd -t
```

Then reload rather than restart.

## Using `chmod 777`

Correct the owner, group, and exact required permissions instead.

## Deleting Unknown Accounts Immediately

First review logins, SSH keys, sudo privileges, cron jobs, running processes, files, and service dependencies.

## Exposing `/etc/shadow` or Private Keys

Never share password hashes or private keys.

## Disabling SELinux or AppArmor

Correct the policy or file context rather than removing the security layer.

## Depending on Only One Security Control

Use layered protection:

```text
Cloud firewall
    ↓
Host firewall
    ↓
SSH hardening
    ↓
Least privilege
    ↓
Application security
    ↓
Logs, monitoring, and alerts
```

---

# 9. Official References

- Ubuntu Server Security  
  <https://ubuntu.com/server/docs/how-to/security/>

- Ubuntu OpenSSH Server  
  <https://ubuntu.com/server/docs/how-to/security/openssh-server/>

- Ubuntu User Management  
  <https://ubuntu.com/server/docs/how-to/security/user-management/>

- OpenSSH `sshd_config` Manual  
  <https://man.openbsd.org/sshd_config>

- systemd `journalctl` Manual  
  <https://www.freedesktop.org/software/systemd/man/latest/journalctl.html>

---

## Legal and Ethical Reminder

This guide is for authorized administration, defensive security training, and systems you own or have explicit permission to manage. Production changes should follow approved testing, backup, change-management, and incident-response procedures.
