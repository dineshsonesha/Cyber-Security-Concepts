# 🔥 John the Ripper Lab — Offline Hash Cracking Using Kali Linux

> **Educational Purpose Only**

## 📌 Introduction

**John the Ripper**, commonly called **John**, is a powerful open-source password auditing and recovery tool.

It performs **offline password cracking**, meaning it works on password hashes stored in a local file rather than attempting to log in to an online website or service.

John can recover passwords using techniques such as:

* Wordlist attacks
* Rule-based attacks
* Incremental or brute-force attacks
* Password pattern mutations

In this lab, we will:

1. Install John the Ripper.
2. Prepare the `rockyou.txt` wordlist.
3. Create a small demo wordlist.
4. Generate an MD5 hash for a test password.
5. Identify the hash format.
6. Crack the hash using John.
7. Display the recovered password.
8. Test John’s word-mutation rules.

---

## 🧰 Lab Requirements

| Requirement      | Description                            |
| ---------------- | -------------------------------------- |
| Operating System | Kali Linux                             |
| Tool             | John the Ripper                        |
| Wordlist         | `rockyou.txt`                          |
| Hash Type        | Raw MD5                                |
| Demo Password    | `password123`                          |
| Internet         | Required only for package installation |

---

# 🛠️ Step-by-Step Procedure

## Step 1: Update Kali Linux Package Lists

```bash
sudo apt update
```

### Explanation

This command downloads the latest package information from the repositories configured on Kali Linux.

It does not upgrade installed packages. It only refreshes the package index.

---

## Step 2: Install John the Ripper

```bash
sudo apt install -y john
```

### Explanation

This command installs John the Ripper.

The `-y` option automatically confirms the installation prompt.

### Verify the Installation

```bash
john --version
```

On some Kali installations, the version command may not display information. You can also verify John by running:

```bash
john
```

or:

```bash
which john
```

Expected path:

```text
/usr/sbin/john
```

---

## Step 3: Check the Available John Formats

```bash
john --list=formats
```

To search specifically for MD5 formats:

```bash
john --list=formats | grep -i md5
```

You should find a format similar to:

```text
raw-md5
```

### Explanation

John supports different password-hash formats. The format name tells John how it should interpret and process the supplied hash.

---

## Step 4: Open the Kali Wordlists Directory

```bash
cd /usr/share/wordlists
```

List the available files:

```bash
ls
```

Kali Linux commonly provides the RockYou wordlist in compressed form:

```text
rockyou.txt.gz
```

---

## Step 5: Decompress the RockYou Wordlist

```bash
sudo gunzip rockyou.txt.gz
```

Check the directory again:

```bash
ls
```

You should now see:

```text
rockyou.txt
```

### Important Note

If `rockyou.txt` already exists, do not run `gunzip` again.

You may receive an error such as:

```text
gzip: rockyou.txt.gz: No such file or directory
```

This normally means the file has already been decompressed.

Check it using:

```bash
ls -lh /usr/share/wordlists/rockyou.txt
```

---

## Step 6: Return to the Home Directory

```bash
cd ~
```

Confirm the current directory:

```bash
pwd
```

Expected output:

```text
/home/kali
```

---

## Step 7: Create a Small Demo Wordlist

The complete RockYou wordlist is large. For this demonstration, create a smaller wordlist containing its first 1,000 entries:

```bash
head -n 1000 /usr/share/wordlists/rockyou.txt > ~/rockyou-1000.txt
```

### Explanation

* `head -n 1000` reads the first 1,000 lines.
* `>` redirects the output to a new file.
* `~/rockyou-1000.txt` is the new wordlist.

Check that the file was created:

```bash
ls -lh ~/rockyou-1000.txt
```

Count its lines:

```bash
wc -l ~/rockyou-1000.txt
```

Expected output:

```text
1000 /home/kali/rockyou-1000.txt
```

---

## Step 8: Create a Raw MD5 Hash

For this lab, the demo password is:

```text
password123
```

Generate its MD5 hash:

```bash
echo -n "password123" | md5sum | awk '{print $1}' > ~/john-hashes.txt
```

### Command Breakdown

| Part                    | Purpose                                      |
| ----------------------- | -------------------------------------------- |
| `echo -n "password123"` | Prints the password without adding a newline |
| `md5sum`                | Generates the MD5 hash                       |
| `awk '{print $1}'`      | Extracts only the hash value                 |
| `>`                     | Saves the output into a file                 |
| `~/john-hashes.txt`     | Hash file used by John                       |

The `-n` option is important because an extra newline would produce a different hash.

---

## Step 9: Display the Generated Hash

```bash
cat ~/john-hashes.txt
```

Expected output:

```text
482c811da5d5b4bc6d497ffa98491e38
```

This is the raw MD5 hash of:

```text
password123
```

You can also verify it directly:

```bash
echo -n "password123" | md5sum
```

---

# 🔍 Identifying the Hash Type

Before running John against an unknown lab hash, identify its possible format.

## Method 1: Identify It Manually

The generated hash is:

```text
482c811da5d5b4bc6d497ffa98491e38
```

Its characteristics are:

* 32 characters long
* Contains hexadecimal characters
* Uses digits from `0-9`
* Uses letters from `a-f`
* Does not contain a salt or format prefix

This pattern commonly represents a raw MD5 hash.

However, hash identification based only on length is not always exact. Some algorithms may produce values with similar-looking patterns.

---

## Method 2: Use `hashid` in Kali Linux

Install `hashid`:

```bash
sudo apt install -y hashid
```

Check the hash:

```bash
hashid "$(cat ~/john-hashes.txt)"
```

You may see possible matches such as:

```text
MD2
MD5
MD4
```

### Explanation

A hash-identification tool reports possible algorithms based on:

* Hash length
* Character set
* Prefix
* Separators
* Common format patterns

It does not mathematically prove which algorithm created the hash.

Because we generated this hash ourselves using `md5sum`, we know its correct John format is:

```text
raw-md5
```

---

## Method 3: Use `hash-identifier`

Install the tool if it is available:

```bash
sudo apt install -y hash-identifier
```

Run it:

```bash
hash-identifier
```

Paste the hash:

```text
482c811da5d5b4bc6d497ffa98491e38
```

Press **Enter** to view the possible hash types.

---

## Method 4: Use an Online Hash Identifier

You can use an online hash-type identifier such as the Hashes.com hash identifier.

General steps:

1. Open the hash-identification page.
2. Paste the hash value.
3. Select the identify or submit option.
4. Review the possible hash algorithms.
5. Match the identified type with a supported John format.

### Privacy Warning

Do not upload the following to public hash-identification websites:

* Real password hashes
* Company hashes
* Customer credentials
* Private `/etc/shadow` entries
* Leaked credential data
* Confidential authentication data

Use online tools only with dummy hashes created specifically for practice.

Hash identifiers normally analyze the structure and pattern of a hash. They may return multiple possible algorithms because different algorithms can produce similarly formatted values.

---

## Step 10: Ensure the Demo Password Is in the Wordlist

Append the demo password to the small wordlist:

```bash
echo "password123" >> ~/rockyou-1000.txt
```

Check its presence:

```bash
grep -n "^password123$" ~/rockyou-1000.txt
```

You can also check the updated line count:

```bash
wc -l ~/rockyou-1000.txt
```

The file may now contain:

```text
1001 /home/kali/rockyou-1000.txt
```

### Explanation

Adding the test password ensures that the demonstration finishes quickly and successfully.

---

# ⚔️ Running John the Ripper

## Step 11: Run a Wordlist Attack

```bash
john --format=raw-md5 --wordlist=~/rockyou-1000.txt ~/john-hashes.txt
```

### Explanation

| Option                          | Purpose                                     |
| ------------------------------- | ------------------------------------------- |
| `john`                          | Starts John the Ripper                      |
| `--format=raw-md5`              | Tells John that the input is a raw MD5 hash |
| `--wordlist=~/rockyou-1000.txt` | Defines the password candidate list         |
| `~/john-hashes.txt`             | Specifies the hash file                     |

John reads each candidate password from the wordlist, calculates its MD5 hash, and compares it with the target hash.

Expected successful output may include:

```text
password123      (?)
```

The exact terminal output may differ depending on the installed John version.

---

## Step 12: Display the Cracked Password

```bash
john --show --format=raw-md5 ~/john-hashes.txt
```

Expected output:

```text
?:password123

1 password hash cracked, 0 left
```

### Explanation

The `--show` option displays passwords that John has already recovered.

John normally stores recovered results in its pot file, commonly called:

```text
john.pot
```

Because of this, John may remember the cracked password in later runs.

---

## Step 13: Check John’s Current Status

While John is running, open another terminal and use:

```bash
john --status
```

You can also press:

```text
Enter
```

inside the active John terminal to display the current progress.

Status information may include:

* Number of guesses
* Hashes processed
* Cracking speed
* Elapsed time
* Current candidate password

---

# 🔁 Rule-Based Wordlist Attack

## Step 14: Run John with Built-In Rules

```bash
john --format=raw-md5 --wordlist=~/rockyou-1000.txt --rules ~/john-hashes.txt
```

### Explanation

Rules generate modified versions of the words in the wordlist.

For example, a base word such as:

```text
password
```

may be changed into candidates such as:

```text
Password
PASSWORD
password1
password123
Password123
```

This is useful when the exact password does not exist in the original wordlist but is a common variation of an existing word.

John’s official documentation explains that wordlist rules are applied to wordlist entries to generate additional password candidates.

---

# 🧪 Optional Rule Demonstration

Create a second test password:

```text
Password123
```

Generate its hash:

```bash
echo -n "Password123" | md5sum | awk '{print $1}' > ~/john-rules-hash.txt
```

Create a simple base wordlist:

```bash
echo "password" > ~/base-words.txt
```

Run John using rules:

```bash
john --format=raw-md5 --wordlist=~/base-words.txt --rules ~/john-rules-hash.txt
```

Display the result:

```bash
john --show --format=raw-md5 ~/john-rules-hash.txt
```

Whether the exact mutation is generated depends on the rule set available in the installed John configuration.

---

# ♻️ Resetting the Lab Result

John saves recovered passwords. Therefore, running the same command again may display:

```text
No password hashes left to crack
```

This does not necessarily indicate an error. It usually means the hash was cracked previously.

## Check the Saved Result

```bash
john --show --format=raw-md5 ~/john-hashes.txt
```

## Locate the John Pot File

```bash
find ~ -name "john.pot" 2>/dev/null
```

A common location is:

```text
~/.john/john.pot
```

## Safe Reset for This Practice Hash

First, back up the pot file:

```bash
cp ~/.john/john.pot ~/.john/john.pot.backup
```

Open the file:

```bash
nano ~/.john/john.pot
```

Remove only the entry related to the locally generated demo hash.

Do not delete the complete pot file unless you intentionally want to remove all saved John results.

---

# 🧹 Cleaning Up the Lab Files

Remove the files created during this lab:

```bash
rm -f ~/rockyou-1000.txt
rm -f ~/john-hashes.txt
rm -f ~/john-rules-hash.txt
rm -f ~/base-words.txt
```

Check that they were removed:

```bash
ls ~
```

---

# 🛠️ Common Errors and Solutions

## Error 1: `No password hashes loaded`

Example:

```text
No password hashes loaded
```

### Possible Causes

* Incorrect hash format
* Extra spaces in the hash file
* Wrong file path
* Unsupported format
* Hash includes additional text

### Solution

Check the file:

```bash
cat -A ~/john-hashes.txt
```

Check its length:

```bash
wc -c ~/john-hashes.txt
```

A 32-character MD5 hash followed by one newline normally produces:

```text
33
```

Run John with the correct format:

```bash
john --format=raw-md5 --wordlist=~/rockyou-1000.txt ~/john-hashes.txt
```

---

## Error 2: `No password hashes left to crack`

### Cause

John has already cracked the hash and saved the result.

### Solution

Display the saved result:

```bash
john --show --format=raw-md5 ~/john-hashes.txt
```

---

## Error 3: `Unknown ciphertext format name requested`

### Cause

The installed John version does not recognize the supplied format name.

### Solution

Check the available formats:

```bash
john --list=formats | grep -i md5
```

You may need the Jumbo version of John for additional formats.

---

## Error 4: `rockyou.txt.gz: No such file or directory`

### Cause

The wordlist may already be decompressed or may not be installed.

### Solution

Check the wordlists directory:

```bash
ls -lh /usr/share/wordlists
```

Look for:

```text
rockyou.txt
```

or:

```text
rockyou.txt.gz
```

---

## Error 5: `Permission denied`

### Cause

The command is trying to modify a protected system directory.

### Solution

Use `sudo` only for the command that requires administrative permission:

```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

Files created in your home directory normally do not require `sudo`.

---

## Error 6: John Does Not Find the Password

### Possible Causes

* Password is not present in the wordlist
* Incorrect hash format
* Hash was generated with a newline
* Password uses a variation not created by the selected rules

### Solution

Check whether the password exists:

```bash
grep -n "^password123$" ~/rockyou-1000.txt
```

Regenerate the hash without a newline:

```bash
echo -n "password123" | md5sum
```

---

# 📊 Observation Table

| Step                    | Command or Activity           | Observation                                     |
| ----------------------- | ----------------------------- | ----------------------------------------------- |
| Package update          | `sudo apt update`             | Kali package index was refreshed                |
| John installation       | `sudo apt install -y john`    | John the Ripper was installed                   |
| Wordlist preparation    | `gunzip rockyou.txt.gz`       | RockYou wordlist was decompressed               |
| Small wordlist creation | `head -n 1000 ...`            | A smaller practice wordlist was created         |
| Hash generation         | `echo -n ... \| md5sum`       | Raw MD5 hash was generated                      |
| Hash identification     | `hashid` or online identifier | Hash was identified as a possible MD5 value     |
| Wordlist attack         | `john --wordlist=...`         | John compared wordlist candidates with the hash |
| Result display          | `john --show ...`             | The password `password123` was recovered        |
| Rules attack            | `john --rules ...`            | Modified wordlist candidates were tested        |

---

# ✅ Result

John the Ripper was successfully installed and used in Kali Linux to perform an authorized offline wordlist attack against a locally generated raw MD5 hash.

The demo password `password123` was recovered using the custom `rockyou-1000.txt` wordlist. Hash-identification tools were also used to understand the likely hash format before selecting John’s `raw-md5` format.

---

# 🧠 Key Learning Outcomes

After completing this lab, you should understand:

* What offline password cracking means
* How password hashes differ from plain-text passwords
* How to install John the Ripper
* How to prepare the RockYou wordlist
* How to generate a raw MD5 hash
* How to identify a possible hash format
* How to run a wordlist attack
* How John’s rule-based mutations work
* How to display previously cracked passwords
* Why password cracking must only be performed with authorization

---

# 🔐 Security Note

MD5 is unsuitable for storing passwords because it is fast, outdated, and does not provide built-in salting.

Modern applications should use dedicated password-hashing algorithms such as:

* Argon2id
* bcrypt
* scrypt
* PBKDF2

These algorithms are deliberately slower and make large-scale password guessing more difficult.

---

# 📚 References

* John the Ripper official documentation
* John the Ripper command-line options documentation
* John the Ripper wordlist rules documentation
* Kali Linux RockYou wordlist
* Hashes.com hash identifier

---

> Use password-auditing tools responsibly, legally, and only in controlled or explicitly authorized environments.
