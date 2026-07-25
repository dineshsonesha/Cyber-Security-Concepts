# 🔐 Generate Wordlists with CUPP — Beginner Friendly (Kali Linux)

## Introduction

A **wordlist** is a plain-text file containing possible password candidates. In authorized password auditing, security professionals use wordlists to test whether passwords are weak, predictable, or based on personal information.

**CUPP** stands for **Common User Passwords Profiler**. It creates customized wordlists using profile details such as names, dates, nicknames, pets, company names, keywords, numbers, and special characters.

> [!WARNING]
> Use CUPP only on accounts, files, hashes, systems, and labs that you own or have explicit permission to test. Never use it against another person's account or an unauthorized system.

---

## What You Will Learn

- What a wordlist is and why it is used
- What CUPP is and when profile-based wordlists are useful
- How to install Git and Python 3 on Kali Linux
- How to download CUPP from GitHub
- How to run CUPP in interactive mode using `-i`
- How to process an existing wordlist using `-w`
- How to inspect, rename, sort, and remove duplicates from output files
- Basic legal and ethical rules

---

## What Is a Wordlist?

A wordlist usually stores one password candidate per line.

```text
demo
Demo123
demo@2026
student123
kali@linux
```

Wordlists are used during authorized security testing to:

- Audit password strength
- Test password policies
- Identify predictable password patterns
- Demonstrate why personal-information-based passwords are weak

A wordlist does not automatically contain the correct password. It only contains possible guesses.

---

## What Is CUPP?

CUPP is a Python-based tool that creates **profile-based password wordlists**.

Official GitHub repository:

```text
https://github.com/Mebus/cupp.git
```

CUPP may combine:

- First name and surname
- Nickname
- Birth date or birth year
- Partner's name
- Child's name
- Pet's name
- Company name
- Custom keywords
- Numbers
- Special characters
- Leet-style substitutions

Example combinations:

```text
dinesh
Dinesh123
dinesh@2026
sonesha2004
kali123
```

---

## Requirements

You need:

- Kali Linux or another Linux system
- Python 3
- Git
- Internet access to clone the repository
- Terminal access

Check installed versions:

```bash
python3 --version
git --version
```

---

## 01) Install Prerequisites

Update package information:

```bash
sudo apt update
```

Install Git and Python 3:

```bash
sudo apt install -y git python3
```

Verify:

```bash
git --version
python3 --version
```

| Command | Purpose |
|---|---|
| `sudo apt update` | Refresh package information |
| `sudo apt install -y git python3` | Install Git and Python 3 |
| `git --version` | Verify Git |
| `python3 --version` | Verify Python 3 |

---

## 02) Download CUPP

Clone the official repository:

```bash
git clone https://github.com/Mebus/cupp.git
```

Enter the project directory:

```bash
cd cupp
```

View files:

```bash
ls
```

You should see `cupp.py` and other project files.

---

## 03) View CUPP Help

```bash
python3 cupp.py -h
```

Main options:

```text
Usage: cupp.py [OPTIONS]

-h    Show help

-i    Interactive questions for user password profiling

-w    Process an existing dictionary or wordlist

-l    Download large wordlists from the repository

-a    Parse default usernames and passwords from the Alecto database

-v    Show CUPP version
```

| Option | Meaning |
|---|---|
| `-h` | Display the help menu |
| `-i` | Generate a profile-based wordlist interactively |
| `-w` | Process an existing dictionary |
| `-l` | Open the wordlist download menu |
| `-a` | Use the Alecto database feature |
| `-v` | Display version information |

---

## 04) Generate a Custom Wordlist with Interactive Mode

Run:

```bash
python3 cupp.py -i
```

CUPP will ask profile-related questions.

Example fictional practice information:

```text
First name: Demo
Surname: Student
Nickname: learner
Birthdate: 01012000
Partner name: sample
Pet name: lab
Company name: example
Keywords: kali,linux,security
```

CUPP may then create candidates such as:

```text
demo
Demo2000
learner123
sample@2000
kali2026
lab123
```

> [!IMPORTANT]
> Use fictional details while learning. Do not collect or use someone else's private information without permission.

---

## Interactive Questions Explained

| Question | Why CUPP asks it |
|---|---|
| First name | Creates name-based combinations |
| Surname | Adds family-name patterns |
| Nickname | Adds informal-name variants |
| Birth date | Creates date and year combinations |
| Partner's name | Adds relationship-based patterns |
| Child's name | Adds family-related patterns |
| Pet's name | Adds a commonly used password source |
| Company name | Adds workplace-related terms |
| Keywords | Adds hobbies, locations, teams, or custom words |
| Special characters | Adds symbols such as `!`, `@`, and `#` |
| Random numbers | Adds numeric combinations |
| Leet mode | Replaces letters with similar numbers or symbols |

Example leet transformations:

```text
password → p4ssw0rd
security → s3cur1ty
admin    → 4dm1n
```

---

## 05) Find and Read the Generated File

List text files:

```bash
ls -lh *.txt
```

Read a generated file:

```bash
less demo.txt
```

Show the first 20 entries:

```bash
head -n 20 demo.txt
```

Count entries:

```bash
wc -l demo.txt
```

Search inside it:

```bash
grep -i "demo" demo.txt
```

Replace `demo.txt` with the actual filename shown by CUPP.

---

## 06) Rename or Clean the Output

Rename the file:

```bash
mv demo.txt authorized_lab_wordlist.txt
```

Create a copy:

```bash
cp demo.txt authorized_lab_wordlist.txt
```

Remove duplicate entries:

```bash
sort -u demo.txt -o demo_unique.txt
```

Sort candidates by length:

```bash
awk '{ print length, $0 }' demo.txt | sort -n | cut -d' ' -f2- > demo_by_length.txt
```

> [!NOTE]
> CUPP's `-w` option does **not** directly set a custom output filename. Interactive mode usually creates a filename based on the entered profile name. Use `mv` or `cp` when you need another filename.

---

## 07) Use `-w` with an Existing Wordlist

The `-w` option processes an existing dictionary.

Syntax:

```bash
python3 cupp.py -w existing_wordlist.txt
```

Example:

```bash
python3 cupp.py -w demo.txt
```

CUPP may ask whether you want to add:

- Special characters
- Random numbers
- Leet substitutions
- Additional combinations

Create a small practice dictionary:

```bash
cat > base_words.txt << 'EOF'
demo
kali
security
linux
student
EOF
```

Process it:

```bash
python3 cupp.py -w base_words.txt
```

List generated or modified files:

```bash
ls -lh *.txt
```

Exact output naming may vary by CUPP version, so read the final terminal message.

---

## 08) Download Large Wordlists

Run:

```bash
python3 cupp.py -l
```

This opens CUPP's wordlist download menu.

Before downloading large files, check disk space:

```bash
df -h
```

Check the current directory size:

```bash
du -sh .
```

> [!CAUTION]
> Large wordlists can consume significant storage. Download only what is required for an authorized lab.

---

## Other Options

Show CUPP version:

```bash
python3 cupp.py -v
```

Run the Alecto database option:

```bash
python3 cupp.py -a
```

The Alecto option works with collections of default usernames and passwords.

> [!WARNING]
> Never test credential databases against unauthorized websites, devices, or accounts.

---

## Beginner Practice Workflow

### Step 1 — Install Requirements

```bash
sudo apt update
sudo apt install -y git python3
```

### Step 2 — Clone CUPP

```bash
git clone https://github.com/Mebus/cupp.git
cd cupp
```

### Step 3 — Read Help

```bash
python3 cupp.py -h
```

### Step 4 — Generate a Fictional Profile Wordlist

```bash
python3 cupp.py -i
```

### Step 5 — Find the Output

```bash
ls -lh *.txt
```

### Step 6 — Inspect It

```bash
head -n 20 demo.txt
wc -l demo.txt
```

### Step 7 — Remove Duplicates

```bash
sort -u demo.txt -o demo_unique.txt
```

### Step 8 — Rename It for Your Lab

```bash
mv demo_unique.txt authorized_lab_wordlist.txt
```

---

## Common Errors and Fixes

### `python3: command not found`

```bash
sudo apt update
sudo apt install -y python3
```

### `git: command not found`

```bash
sudo apt install -y git
```

### Repository folder already exists

```text
fatal: destination path 'cupp' already exists
```

Use:

```bash
cd cupp
git pull
```

### `can't open file 'cupp.py'`

Check location:

```bash
pwd
ls
```

Then enter the CUPP directory:

```bash
cd cupp
python3 cupp.py -h
```

### Generated file not found

```bash
ls -lt
find . -maxdepth 2 -type f -name "*.txt"
```

### Wordlist is too large

Count lines:

```bash
wc -l wordlist.txt
```

Remove duplicates:

```bash
sort -u wordlist.txt -o wordlist_unique.txt
```

Keep entries between 8 and 16 characters:

```bash
awk 'length($0) >= 8 && length($0) <= 16' wordlist.txt > filtered_wordlist.txt
```

---

## Quick Command Reference

| Task | Command |
|---|---|
| Install requirements | `sudo apt install -y git python3` |
| Clone CUPP | `git clone https://github.com/Mebus/cupp.git` |
| Enter folder | `cd cupp` |
| Show help | `python3 cupp.py -h` |
| Interactive mode | `python3 cupp.py -i` |
| Process an existing wordlist | `python3 cupp.py -w wordlist.txt` |
| Download wordlists | `python3 cupp.py -l` |
| Use Alecto feature | `python3 cupp.py -a` |
| Show version | `python3 cupp.py -v` |
| List text files | `ls -lh *.txt` |
| Read wordlist | `less wordlist.txt` |
| Count entries | `wc -l wordlist.txt` |
| Remove duplicates | `sort -u wordlist.txt -o unique.txt` |
| Rename output | `mv old.txt new.txt` |

---

## Quick Glossary

| Term | Meaning |
|---|---|
| **Wordlist** | Text file containing possible password candidates |
| **CUPP** | Common User Passwords Profiler |
| **Profile-Based Wordlist** | Wordlist created from names, dates, keywords, and related information |
| **Dictionary Attack** | Testing password candidates from a prepared list |
| **Password Auditing** | Authorized testing of password strength |
| **Leet Mode** | Replacing letters with numbers or symbols |
| **Candidate** | One possible password entry |
| **Interactive Mode** | CUPP mode that asks profile questions |
| **Repository** | Project files stored on GitHub |
| **Authorized Target** | A system you own or have explicit permission to test |

---

## Final Reminder

CUPP demonstrates why passwords based on personal details are weak.

A strong password should:

- Be long
- Be unique for every account
- Avoid names, dates, and personal information
- Avoid predictable substitutions
- Be generated and stored using a password manager
- Be protected with multi-factor authentication

Use CUPP responsibly and only inside an authorized cybersecurity lab.