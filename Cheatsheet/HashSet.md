# 🔥 Hashcat Lab — Powerful Offline Password Cracking Tool Using Kali Linux

## 📌 Introduction

**Hashcat** is a high-performance password recovery and password-auditing tool used for **offline hash cracking**.

It can use:

* Graphics Processing Unit or GPU
* Central Processing Unit or CPU
* Dictionary attacks
* Mask attacks
* Rule-based attacks
* Combination attacks
* Hybrid attacks

Hashcat is known for its speed because it can use GPU parallel processing to test a large number of password candidates.

In this lab, we will:

1. Install Hashcat.
2. Check available CPU and GPU devices.
3. Prepare a small RockYou wordlist.
4. Generate a raw MD5 hash.
5. Identify the hash type.
6. Perform a dictionary attack.
7. Display the recovered password.
8. Perform a mask attack.
9. Apply password mutation rules.
10. Run a device benchmark.

---

# 🧰 Lab Requirements

| Requirement      | Description                |
| ---------------- | -------------------------- |
| Operating System | Kali Linux                 |
| Tool             | Hashcat                    |
| Wordlist         | `rockyou.txt`              |
| Demo Password    | `password123`              |
| Hash Type        | Raw MD5                    |
| Hashcat Mode     | `0`                        |
| Attack Modes     | Dictionary, mask and rules |
| Hardware         | CPU or supported GPU       |

---

# 🛠️ Step-by-Step Procedure

## Step 1: Update Kali Linux Package Lists

```bash
sudo apt update
```

### Explanation

This command refreshes Kali Linux package information from the configured repositories.

It helps ensure that the latest available Hashcat package can be installed.

---

## Step 2: Install Hashcat

```bash
sudo apt install -y hashcat
```

### Explanation

This command installs Hashcat.

The `-y` option automatically confirms the installation prompt.

---

## Step 3: Verify the Hashcat Installation

```bash
hashcat --version
```

Expected output may look similar to:

```text
v6.x.x
```

The exact version may differ depending on the Kali Linux repositories.

You can also check the Hashcat help menu:

```bash
hashcat --help
```

---

# 🔍 Checking CPU and GPU Devices

## Step 4: Display Detected Devices

```bash
hashcat -I
```

The uppercase letter `I` is used in this command.

### Explanation

The `-I` option displays information about the devices and computing platforms detected by Hashcat.

It may show:

* CPU name
* GPU name
* OpenCL platform
* CUDA platform
* Device memory
* Driver information
* Supported compute capabilities

Example structure:

```text
OpenCL Info:

Platform ID #1
  Vendor..: Intel

  Device ID #1
    Type...........: CPU
    Name...........: Intel CPU
```

The actual output depends on your computer and installed drivers.

---

## CPU-Only Execution

Hashcat can work with a CPU when no supported GPU is available.

However, CPU cracking is generally slower than GPU cracking.

To force Hashcat to use CPU devices:

```bash
hashcat -D 1 -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

### Device Type Values

| Value | Device Type               |
| ----- | ------------------------- |
| `1`   | CPU                       |
| `2`   | GPU                       |
| `3`   | FPGA, DSP or co-processor |

To use a GPU:

```bash
hashcat -D 2 -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

Do not force GPU mode when Hashcat does not detect a supported GPU.

---

# 📂 Preparing the RockYou Wordlist

## Step 5: Check the Wordlist Directory

```bash
cd /usr/share/wordlists
```

List the available files:

```bash
ls -lh
```

You may see:

```text
rockyou.txt.gz
```

or:

```text
rockyou.txt
```

---

## Step 6: Decompress RockYou When Required

If the file is compressed, run:

```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

Verify the file:

```bash
ls -lh /usr/share/wordlists/rockyou.txt
```

### Important Note

Do not run `gunzip` when `rockyou.txt` is already available.

If you receive:

```text
gzip: rockyou.txt.gz: No such file or directory
```

the wordlist may already be decompressed.

---

## Step 7: Return to the Home Directory

```bash
cd ~
```

Verify the current directory:

```bash
pwd
```

Expected output:

```text
/home/kali
```

The username and path may differ on your machine.

---

## Step 8: Create a Small Demo Wordlist

```bash
head -n 1000 /usr/share/wordlists/rockyou.txt > ~/rockyou-1000.txt
```

### Explanation

This command copies the first 1,000 entries from `rockyou.txt` into a smaller file.

Using a small wordlist makes the lab:

* Faster
* Easier to understand
* Suitable for virtual machines
* Less resource-intensive

Check the file:

```bash
ls -lh ~/rockyou-1000.txt
```

Count the entries:

```bash
wc -l ~/rockyou-1000.txt
```

Expected output:

```text
1000 /home/kali/rockyou-1000.txt
```

---

## Step 9: Add the Demo Password

```bash
echo "password123" >> ~/rockyou-1000.txt
```

### Explanation

This command adds the demonstration password to the end of the wordlist.

It ensures that the dictionary attack succeeds quickly.

Check whether the password exists:

```bash
grep -n "^password123$" ~/rockyou-1000.txt
```

Check the new line count:

```bash
wc -l ~/rockyou-1000.txt
```

The file may now contain 1,001 lines:

```text
1001 /home/kali/rockyou-1000.txt
```

---

# 🔐 Creating the Demo Hash

## Step 10: Generate a Raw MD5 Hash

The test password used in this lab is:

```text
password123
```

Generate its MD5 hash:

```bash
echo -n "password123" | md5sum | awk '{print $1}' > ~/hashcat-hashes.txt
```

### Command Breakdown

| Command Part            | Purpose                               |
| ----------------------- | ------------------------------------- |
| `echo -n "password123"` | Prints the password without a newline |
| `md5sum`                | Generates the MD5 hash                |
| `awk '{print $1}'`      | Extracts only the hash                |
| `>`                     | Redirects the output                  |
| `~/hashcat-hashes.txt`  | Stores the generated hash             |

The `-n` option is important because it prevents `echo` from adding a newline character.

Without `-n`, a different hash would be generated.

---

## Step 11: Display the Hash

```bash
cat ~/hashcat-hashes.txt
```

Expected output:

```text
482c811da5d5b4bc6d497ffa98491e38
```

This is the raw MD5 hash of:

```text
password123
```

Verify it directly:

```bash
echo -n "password123" | md5sum
```

---

# 🔎 Identifying the Hash Type

Before running Hashcat against a lab hash, determine its possible hash format.

## Method 1: Manual Identification

The generated hash is:

```text
482c811da5d5b4bc6d497ffa98491e38
```

Its characteristics are:

* 32 characters long
* Uses hexadecimal characters
* Contains digits from `0-9`
* Contains letters from `a-f`
* Does not contain a visible salt
* Does not contain a special format prefix

This structure commonly represents a raw MD5 hash.

However, hash length alone does not prove the exact algorithm because several algorithms may produce similar-looking values.

---

## Method 2: Use `hashid`

Install `hashid`:

```bash
sudo apt install -y hashid
```

Check the generated hash:

```bash
hashid "$(cat ~/hashcat-hashes.txt)"
```

Possible results may include:

```text
MD2
MD4
MD5
```

Because we created the hash using `md5sum`, we know that the correct type is raw MD5.

The corresponding Hashcat mode is:

```text
0
```

---

## Method 3: Use `hash-identifier`

Install it when available:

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

Press **Enter** to display possible hash types.

---

## Method 4: Use an Online Hash Identifier

An online hash-type identification website can also suggest the possible format.

General procedure:

1. Open a trusted hash-identification website.
2. Paste only the demonstration hash.
3. Select the identify option.
4. Review the suggested algorithms.
5. Match the identified algorithm with a Hashcat mode.

### Privacy Warning

Never upload real or private hashes to an online service.

Do not upload:

* Real account password hashes
* Company credential data
* Customer hashes
* `/etc/shadow` entries
* Leaked databases
* Confidential authentication records

Only use dummy hashes generated specifically for educational practice.

---

# 🔢 Understanding Hashcat Modes

Hashcat uses a numeric mode to identify the hash algorithm.

To search available hash modes:

```bash
hashcat --help
```

Search specifically for MD5:

```bash
hashcat --help | grep -i md5
```

You should find an entry similar to:

```text
0 | MD5
```

### Common Example Modes

| Hashcat Mode | Hash Type   |
| ------------ | ----------- |
| `0`          | MD5         |
| `100`        | SHA-1       |
| `1400`       | SHA-256     |
| `1700`       | SHA-512     |
| `3200`       | bcrypt      |
| `1800`       | sha512crypt |
| `1000`       | NTLM        |

Always verify the mode before running an attack because incorrect modes may produce errors or unsuccessful results.

---

# ⚔️ Dictionary Attack

## Step 12: Run a Basic Dictionary Attack

```bash
hashcat -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

### Command Explanation

| Option                 | Meaning                                 |
| ---------------------- | --------------------------------------- |
| `hashcat`              | Starts Hashcat                          |
| `-m 0`                 | Selects raw MD5                         |
| `-a 0`                 | Selects dictionary or straight attack   |
| `~/hashcat-hashes.txt` | File containing the target hash         |
| `~/rockyou-1000.txt`   | Wordlist containing password candidates |

Hashcat reads every password candidate from the wordlist, generates its MD5 hash and compares it with the target hash.

---

## Expected Successful Output

The terminal output may contain:

```text
Status...........: Cracked
Hash.Mode........: 0 (MD5)
```

It may also display:

```text
482c811da5d5b4bc6d497ffa98491e38:password123
```

The exact output may differ depending on the Hashcat version and hardware.

---

# ✅ Displaying Cracked Results

## Step 13: Show the Recovered Password

```bash
hashcat --show -m 0 ~/hashcat-hashes.txt
```

Expected output:

```text
482c811da5d5b4bc6d497ffa98491e38:password123
```

### Explanation

The `--show` option reads previously recovered results from Hashcat’s potfile.

The output format is generally:

```text
hash:password
```

Hashcat stores cracked results so it does not repeatedly crack the same hash.

---

# 🗃️ Hashcat Potfile

Hashcat stores recovered hashes and passwords inside a potfile.

A common location is:

```text
~/.local/share/hashcat/hashcat.potfile
```

The exact location can vary depending on the installation.

Search for the potfile:

```bash
find ~ -name "hashcat.potfile" 2>/dev/null
```

Display the stored entries:

```bash
cat ~/.local/share/hashcat/hashcat.potfile
```

Only inspect files created in your own authorized lab.

---

## Already Cracked Message

When the same attack is executed again, Hashcat may report:

```text
All hashes found in potfile!
```

This is not an error.

It means that the hash was previously recovered and saved.

Show the result using:

```bash
hashcat --show -m 0 ~/hashcat-hashes.txt
```

---

## Ignore the Potfile for a Test Run

For a temporary demonstration, you can prevent Hashcat from reading or writing the potfile:

```bash
hashcat --potfile-disable -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

### Explanation

The `--potfile-disable` option is useful for repeated demonstrations.

However, the recovered result will not be saved permanently when this option is used.

---

# 🎯 Mask Attack

## Step 14: Understand Mask Attacks

A mask attack is useful when you know the approximate pattern of a password.

Hashcat mask attack mode is:

```text
-a 3
```

Common mask symbols include:

| Mask | Character Type          |
| ---- | ----------------------- |
| `?l` | Lowercase letter        |
| `?u` | Uppercase letter        |
| `?d` | Digit                   |
| `?s` | Special character       |
| `?a` | Any printable character |
| `?b` | Any byte                |

---

## Step 15: Create a Suitable Mask Demo Password

The mask below:

```text
?l?l?l?l?d?d
```

represents:

* Four lowercase letters
* Followed by two digits

An example matching password is:

```text
test12
```

Generate its MD5 hash:

```bash
echo -n "test12" | md5sum | awk '{print $1}' > ~/hashcat-mask-hash.txt
```

Display it:

```bash
cat ~/hashcat-mask-hash.txt
```

---

## Step 16: Run the Mask Attack

```bash
hashcat -m 0 -a 3 ~/hashcat-mask-hash.txt '?l?l?l?l?d?d'
```

### Explanation

Hashcat tests every candidate matching this structure:

```text
aaaa00
aaaa01
aaaa02
...
test12
...
zzzz99
```

The password `password123` does not match the mask `?l?l?l?l?d?d`.

Therefore, the separate password `test12` is used for this mask demonstration.

---

## Step 17: Show the Mask Attack Result

```bash
hashcat --show -m 0 ~/hashcat-mask-hash.txt
```

Expected output:

```text
<generated-hash>:test12
```

---

# 🧮 Mask Keyspace

You can calculate the number of password candidates without performing the attack:

```bash
hashcat -m 0 -a 3 ~/hashcat-mask-hash.txt '?l?l?l?l?d?d' --keyspace
```

For four lowercase letters and two digits:

```text
26 × 26 × 26 × 26 × 10 × 10
```

This produces:

```text
45,697,600
```

possible candidates.

A larger mask may require significantly more time and computing power.

---

# 🔁 Wordlist and Rule-Based Attack

## Step 18: Check Hashcat Rule Files

```bash
ls -lh /usr/share/hashcat/rules
```

You may see rule files such as:

```text
best64.rule
rockyou-30000.rule
d3ad0ne.rule
toggles1.rule
```

Available files may differ depending on the installed Hashcat package.

---

## Step 19: Run a Rule-Based Attack

```bash
hashcat -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt -r /usr/share/hashcat/rules/best64.rule
```

### Explanation

The `-r` option applies a rule file to each wordlist entry.

The `best64.rule` file generates common password mutations such as:

```text
password
Password
PASSWORD
password1
password12
password123
Password123
```

The exact mutations depend on the rules inside the file.

---

# 🧪 Separate Rule-Based Demonstration

Create a hash for:

```text
Password123
```

Generate the hash:

```bash
echo -n "Password123" | md5sum | awk '{print $1}' > ~/hashcat-rules-hash.txt
```

Create a base wordlist:

```bash
echo "password" > ~/base-words.txt
```

Run the rule-based attack:

```bash
hashcat -m 0 -a 0 ~/hashcat-rules-hash.txt ~/base-words.txt -r /usr/share/hashcat/rules/best64.rule
```

Show the result:

```bash
hashcat --show -m 0 ~/hashcat-rules-hash.txt
```

Whether `Password123` is generated depends on the mutations included in the selected rule file.

---

# 📈 Hashcat Benchmark

## Step 20: Run a Complete Benchmark

```bash
hashcat -b
```

### Explanation

The benchmark tests the cracking speed of detected devices against multiple hash algorithms.

The output may display:

* Hash mode
* Algorithm name
* Speed
* Device number
* Kernel type
* Hardware performance

Example structure:

```text
Hashmode: 0 - MD5

Speed.#1.........: 1000.0 MH/s
```

Your speed will depend on:

* CPU model
* GPU model
* Driver support
* Virtual machine limitations
* Available memory
* Thermal conditions
* OpenCL or CUDA support

---

## Benchmark Only MD5

```bash
hashcat -b -m 0
```

This runs a benchmark only for raw MD5.

---

# 📊 Monitoring Hashcat Status

While Hashcat is running, press:

```text
s
```

to display status information.

Status information may include:

* Current speed
* Progress
* Recovered hashes
* Elapsed time
* Estimated remaining time
* Current password candidate
* Device temperature

Press:

```text
p
```

to pause the session.

Press:

```text
r
```

to resume it.

Press:

```text
q
```

to quit the running session.

---

# 💾 Hashcat Sessions

## Start a Named Session

```bash
hashcat --session=md5-lab -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

### Explanation

The `--session` option assigns a name to the cracking session.

This can help resume an interrupted operation.

---

## Restore an Interrupted Session

```bash
hashcat --session=md5-lab --restore
```

The restore file must exist for this command to work.

---

# 📤 Save Cracked Results to a File

Use the `-o` option:

```bash
hashcat -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt -o ~/cracked-results.txt
```

Display the output file:

```bash
cat ~/cracked-results.txt
```

The output normally follows this structure:

```text
hash:password
```

---

# 🛠️ Common Errors and Solutions

## Error 1: `No devices found/left`

Example:

```text
No devices found/left
```

### Possible Causes

* Missing OpenCL runtime
* Unsupported GPU
* Missing GPU drivers
* Virtual machine cannot access the host GPU
* Incorrect driver installation

### Solution

Check detected devices:

```bash
hashcat -I
```

Try using CPU mode:

```bash
hashcat -D 1 -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

Kali Linux running inside VirtualBox may not have direct access to the physical GPU.

---

## Error 2: `Token length exception`

Example:

```text
Token length exception
```

### Possible Causes

* Incorrect hash mode
* Extra spaces in the hash file
* Invalid hash format
* Hash contains labels or usernames

### Solution

Check the hash file:

```bash
cat -A ~/hashcat-hashes.txt
```

The file should contain only:

```text
482c811da5d5b4bc6d497ffa98491e38
```

Verify the mode:

```bash
hashcat --help | grep -i md5
```

Use:

```bash
-m 0
```

for raw MD5.

---

## Error 3: `All hashes found in potfile`

### Cause

The password was cracked in an earlier attempt.

### Solution

Display the stored result:

```bash
hashcat --show -m 0 ~/hashcat-hashes.txt
```

For a repeated lab demonstration, use:

```bash
hashcat --potfile-disable -m 0 -a 0 ~/hashcat-hashes.txt ~/rockyou-1000.txt
```

---

## Error 4: `Exhausted`

Example:

```text
Status...........: Exhausted
```

### Meaning

Hashcat tested all supplied password candidates, but none matched the target hash.

### Possible Causes

* Password is not in the wordlist
* Mask does not match the password structure
* Incorrect hash mode
* Incorrectly generated hash
* Rule file did not create the required variation

### Solution

Confirm the password exists:

```bash
grep -n "^password123$" ~/rockyou-1000.txt
```

Confirm the hash:

```bash
echo -n "password123" | md5sum
```

Confirm the correct mode:

```bash
hashcat --help | grep -i md5
```

---

## Error 5: `rockyou.txt: No such file or directory`

### Solution

Check the directory:

```bash
ls -lh /usr/share/wordlists
```

If compressed, extract it:

```bash
sudo gunzip /usr/share/wordlists/rockyou.txt.gz
```

Then confirm:

```bash
ls -lh /usr/share/wordlists/rockyou.txt
```

---

## Error 6: Rule File Not Found

Example:

```text
/usr/share/hashcat/rules/best64.rule: No such file or directory
```

### Solution

Find the rule file:

```bash
find /usr/share -name "best64.rule" 2>/dev/null
```

List all available Hashcat rules:

```bash
find /usr/share/hashcat -type f -name "*.rule" 2>/dev/null
```

Use the correct path returned by the system.

---

## Error 7: Separator Unmatched

This error may appear when Hashcat expects a specific structured hash format.

### Solution

For the raw MD5 lab, ensure the hash file contains only the 32-character hash:

```bash
cat ~/hashcat-hashes.txt
```

Do not include:

```text
username:hash
```

unless the selected mode and options expect that structure.

---

## Error 8: Hashcat Runs Very Slowly

### Possible Causes

* CPU-only execution
* Virtual machine limitations
* Missing optimized GPU drivers
* Low hardware resources
* Large mask keyspace
* Slow password-hashing algorithm

### Solution

Check devices:

```bash
hashcat -I
```

Run an MD5 benchmark:

```bash
hashcat -b -m 0
```

Use smaller wordlists and carefully targeted masks in educational labs.

---

# 🧹 Cleaning Up the Lab Files

Remove the files created during this lab:

```bash
rm -f ~/rockyou-1000.txt
rm -f ~/hashcat-hashes.txt
rm -f ~/hashcat-mask-hash.txt
rm -f ~/hashcat-rules-hash.txt
rm -f ~/base-words.txt
rm -f ~/cracked-results.txt
```

Verify the files were removed:

```bash
ls ~
```

---

# 📊 Observation Table

| Step                 | Command or Activity           | Observation                                        |
| -------------------- | ----------------------------- | -------------------------------------------------- |
| Package update       | `sudo apt update`             | Kali package information was refreshed             |
| Hashcat installation | `sudo apt install -y hashcat` | Hashcat was installed successfully                 |
| Device detection     | `hashcat -I`                  | Available CPU or GPU devices were displayed        |
| Wordlist creation    | `head -n 1000 ...`            | A small RockYou wordlist was created               |
| Password addition    | `echo "password123" >> ...`   | Demo password was added to the wordlist            |
| Hash generation      | `echo -n ... \| md5sum`       | Raw MD5 hash was generated                         |
| Hash identification  | `hashid`                      | The hash was identified as possible MD5            |
| Dictionary attack    | `hashcat -m 0 -a 0 ...`       | Hashcat tested wordlist candidates                 |
| Result display       | `hashcat --show -m 0 ...`     | The password was recovered                         |
| Mask attack          | `hashcat -m 0 -a 3 ...`       | Password candidates matching a pattern were tested |
| Rule attack          | `-r best64.rule`              | Mutated wordlist candidates were generated         |
| Benchmark            | `hashcat -b`                  | Device cracking performance was displayed          |

---

# ✅ Result

Hashcat was successfully installed and configured in Kali Linux.

A locally generated raw MD5 hash was tested using a small RockYou wordlist. The password `password123` was successfully recovered using a dictionary attack.

A targeted mask attack and a rule-based wordlist attack were also demonstrated. Hashcat device detection, potfile storage and benchmarking features were studied.

---

# 🆚 Hashcat and John the Ripper

| Feature           | Hashcat                     | John the Ripper                  |
| ----------------- | --------------------------- | -------------------------------- |
| Main Strength     | High-speed GPU cracking     | Flexible password auditing       |
| GPU Support       | Strong GPU optimization     | Available in supported builds    |
| CPU Support       | Yes                         | Yes                              |
| Dictionary Attack | Yes                         | Yes                              |
| Mask Attack       | Yes                         | Incremental and external modes   |
| Rule-Based Attack | Yes                         | Yes                              |
| Hash Selection    | Numeric mode such as `-m 0` | Format name such as `raw-md5`    |
| Results Storage   | Hashcat potfile             | John potfile                     |
| Best Use          | High-performance cracking   | Flexible format and rule testing |

---

# 🔐 Security Recommendation

MD5 should never be used to store real passwords.

MD5 is:

* Fast
* Outdated
* Vulnerable to rapid guessing
* Not designed for password storage
* Commonly used without salts

Modern applications should use dedicated password-hashing algorithms such as:

* Argon2id
* bcrypt
* scrypt
* PBKDF2

These algorithms are intentionally slower and make password-guessing attacks more expensive.

Applications should also use:

* Unique salts
* Strong password policies
* Multi-factor authentication
* Login rate limiting
* Secure password-reset procedures
* Credential breach monitoring

---

# 📚 References

* Hashcat official documentation
* Hashcat example hashes
* Hashcat attack-mode documentation
* Hashcat rule-based attack documentation
* Kali Linux Hashcat package
* Kali Linux RockYou wordlist
* Hash identification tools

---

> Use Hashcat responsibly, legally and only in controlled or explicitly authorized security environments.
