# Ransomware Attacks — Concept and Safe Local Simulation

## Aim

To understand how ransomware attacks are delivered and executed, how files become inaccessible, how ransom notes are displayed, and why awareness and backups are important.

This practical uses a **safe local simulation**. It does not use real encryption, does not communicate with an attacker, and works only inside a folder named `demo_files`.

---

## Ethical and Safety Warning

> This practical is for cybersecurity awareness and education only.

Do not run ransomware-like scripts on another person's computer, college network, company system, cloud server, shared folder, or production machine.

The demonstration below only reverses file bytes and adds a `.locked` extension. Real ransomware may use strong encryption, delete backups, steal information, spread through networks, and permanently damage data.

Always perform this experiment inside an isolated test folder or virtual machine.

---

## 1. How Ransomware Attacks Are Executed Conceptually

Ransomware is a type of malicious software that prevents users from accessing their files or systems and then demands payment.

A ransomware attack commonly follows these stages:

1. **Delivery** — The malicious file reaches the victim.
2. **Execution** — The victim opens it or a vulnerability runs it automatically.
3. **File discovery** — The malware searches for documents, images, databases, backups, and other important files.
4. **File locking** — The files are encrypted or modified so they cannot be opened normally.
5. **Extension change** — The malware may rename files by adding extensions such as `.locked`, `.encrypted`, or another attacker-controlled extension.
6. **Ransom note** — A message appears explaining that the files are locked and demanding payment.
7. **Extortion** — Attackers may threaten permanent data loss or publication of stolen information.

The safe script in this practical demonstrates only file discovery, byte modification, extension changes, and creation of a ransom note.

---

## 2. How Users Are Tricked During Ransomware Delivery

Attackers often use social engineering to convince users to open malicious files or links.

Common delivery methods include:

- Fake invoice or payment emails
- Job offer attachments
- Fake courier or delivery messages
- Pirated software and cracked applications
- Fake software updates
- Malicious Microsoft Office documents
- Password-protected archive files
- Phishing links
- Compromised websites
- Remote Desktop or weak-password attacks
- USB devices containing malicious files

For example, a user may receive an email named `Salary_Report.pdf.exe`. Because file extensions are sometimes hidden, the victim may think it is a PDF document.

The safest approach is to verify the sender, inspect the file extension, avoid unknown links, and scan attachments before opening them.

---

## 3. What Happens When Ransomware Runs on a System

When ransomware is executed, it may perform the following actions:

1. Check the operating system and user permissions.
2. Search connected drives and folders.
3. Identify valuable file types.
4. Modify or encrypt the selected files.
5. Rename the affected files.
6. Delete temporary files or backups.
7. Create a ransom note.
8. Change the desktop wallpaper.
9. Attempt to spread to shared network folders.
10. Communicate with an attacker-controlled server.

Some advanced ransomware also steals data before encrypting it. This is called **double extortion** because attackers demand money both for file recovery and for preventing data publication.

---

## 4. How Files Get Locked and Extensions Change

Real ransomware usually uses encryption algorithms to transform readable data into unreadable ciphertext. Without the correct decryption key, recovering the original files may be extremely difficult.

In this educational simulation:

- The script reads the file as binary data.
- It reverses the byte order.
- It writes the reversed bytes back to the file.
- It renames the file by adding `.locked`.

Example:

```text
assignment.txt
```

becomes:

```text
assignment.txt.locked
```

The content is no longer readable in its normal form. The recovery script reverses the bytes again and removes the `.locked` extension.

This method is intentionally simple and is **not real encryption**.

---

## 5. How Ransom Notes Appear from the Attacker Side

After locking the files, ransomware usually creates a text, HTML, or image file containing instructions.

Typical ransom notes may include:

- A warning that files are encrypted
- A payment demand
- A cryptocurrency wallet address
- A time limit
- A contact email
- Threats about file deletion
- Instructions for purchasing cryptocurrency
- A victim identification number

In this simulation, the script creates a file named:

```text
README.txt
```

The note is only a demonstration and does not request real payment.

---

## 6. How Malware Scripts Automate File-Locking Behaviour

A malicious script can automate repetitive actions by:

- Listing files in a folder
- Ignoring selected files
- Reading file contents
- Modifying or encrypting data
- Renaming files
- Printing attack progress
- Creating a ransom note

Python functions such as `os.listdir()`, `open()`, `os.path.isfile()`, and `os.rename()` make file operations easy to automate.

Because file automation can damage important data, the safe demonstration below is restricted to the `demo_files` directory.

---

# Safe Practical Demonstration

## Project Structure

Create the following folder structure:

```text
ransomware-awareness-lab/
│
├── malware.py
├── decryptor.py
└── demo_files/
    ├── assignment.txt
    ├── notes.txt
    └── sample.txt
```

Only files inside `demo_files` will be modified.

---

## Step 1: Create the Lab Folder

```bash
mkdir ransomware-awareness-lab
cd ransomware-awareness-lab
mkdir demo_files
```

Create sample files:

```bash
echo "This is my assignment." > demo_files/assignment.txt
echo "These are cybersecurity notes." > demo_files/notes.txt
echo "This is a safe test file." > demo_files/sample.txt
```

Check the files:

```bash
ls demo_files
```

---

## Step 2: Create `malware.py`

```python
import os

LAB_FOLDER = "demo_files"
RANSOM_NOTE = "README.txt"

ransom_text = """
====================================================
       RANSOMWARE AWARENESS LAB SIMULATION
====================================================
Your demonstration files have been locked.

This is only a safe educational simulation.
No real encryption or payment is involved.

Run decryptor.py to recover the demonstration files.
====================================================
"""


def perform_attack():
    if not os.path.isdir(LAB_FOLDER):
        print(f"[X] Lab folder not found: {LAB_FOLDER}")
        return

    files = [
        file
        for file in os.listdir(LAB_FOLDER)
        if os.path.isfile(os.path.join(LAB_FOLDER, file))
    ]

    for file in files:
        if file == RANSOM_NOTE or file.endswith(".locked"):
            continue

        file_path = os.path.join(LAB_FOLDER, file)

        with open(file_path, "rb") as f:
            data = f.read()

        with open(file_path, "wb") as f:
            f.write(data[::-1])

        locked_path = file_path + ".locked"
        os.rename(file_path, locked_path)

        print(f"[+] Locked: {file}")

    note_path = os.path.join(LAB_FOLDER, RANSOM_NOTE)

    with open(note_path, "w", encoding="utf-8") as f:
        f.write(ransom_text)

    print(f"[+] Ransom note created: {note_path}")


if __name__ == "__main__":
    perform_attack()
    print("\n[!] SAFE SIMULATION COMPLETE")
```

### Code Explanation

- `LAB_FOLDER` limits the script to `demo_files`.
- `os.path.isdir()` checks whether the test folder exists.
- `os.listdir()` lists files inside the folder.
- `os.path.isfile()` prevents directories from being modified.
- `data[::-1]` reverses the file bytes.
- `.locked` is added to the filename.
- `README.txt` is created as the simulated ransom note.
- Already locked files are skipped.

---

## Step 3: Run the Safe Attack Simulation

```bash
python malware.py
```

On some Linux systems, use:

```bash
python3 malware.py
```

Expected output:

```text
[+] Locked: assignment.txt
[+] Locked: notes.txt
[+] Locked: sample.txt
[+] Ransom note created: demo_files/README.txt

[!] SAFE SIMULATION COMPLETE
```

Check the folder:

```bash
ls demo_files
```

Expected files:

```text
README.txt
assignment.txt.locked
notes.txt.locked
sample.txt.locked
```

Display the ransom note:

```bash
cat demo_files/README.txt
```

---

## Step 4: Create `decryptor.py`

```python
import os

LAB_FOLDER = "demo_files"
RANSOM_NOTE = "README.txt"


def recover_files():
    if not os.path.isdir(LAB_FOLDER):
        print(f"[X] Lab folder not found: {LAB_FOLDER}")
        return

    files = [
        file
        for file in os.listdir(LAB_FOLDER)
        if file.endswith(".locked")
        and os.path.isfile(os.path.join(LAB_FOLDER, file))
    ]

    for file in files:
        locked_path = os.path.join(LAB_FOLDER, file)

        with open(locked_path, "rb") as f:
            reversed_data = f.read()

        with open(locked_path, "wb") as f:
            f.write(reversed_data[::-1])

        original_name = file.removesuffix(".locked")
        original_path = os.path.join(LAB_FOLDER, original_name)

        os.rename(locked_path, original_path)

        print(f"[*] Recovered: {original_name}")

    note_path = os.path.join(LAB_FOLDER, RANSOM_NOTE)

    if os.path.exists(note_path):
        os.remove(note_path)
        print(f"[*] Removed ransom note: {RANSOM_NOTE}")


if __name__ == "__main__":
    recover_files()
    print("\n[V] RECOVERY SUCCESSFUL!")
```

### Code Explanation

- The script selects only files ending in `.locked`.
- It reads the reversed bytes.
- It reverses the bytes again to restore the original content.
- It removes the `.locked` extension.
- It deletes the simulated ransom note.

---

## Step 5: Recover the Files

```bash
python decryptor.py
```

Or:

```bash
python3 decryptor.py
```

Expected output:

```text
[*] Recovered: assignment.txt
[*] Recovered: notes.txt
[*] Recovered: sample.txt
[*] Removed ransom note: README.txt

[V] RECOVERY SUCCESSFUL!
```

Verify the recovered files:

```bash
ls demo_files
cat demo_files/assignment.txt
```

---

## 7. Real Impact of Ransomware on User Data

A real ransomware attack can cause:

- Loss of personal documents and photographs
- Interruption of college or office work
- Loss of customer or business information
- Hospital and emergency-service disruption
- Financial loss
- Data leakage
- Identity theft
- Legal and regulatory problems
- Reputation damage
- Long recovery periods
- Permanent loss of files

Paying the ransom does not guarantee recovery. Attackers may provide a faulty key, demand additional payment, or publish stolen data even after payment.

---

## 8. Why Awareness and Backups Are Critical

### Security Awareness

Users should learn to:

- Avoid unknown attachments
- Verify suspicious emails
- Check actual file extensions
- Avoid pirated software
- Use strong and unique passwords
- Enable multi-factor authentication
- Install software only from trusted sources
- Report suspicious activity quickly
- Keep operating systems and applications updated

### Backup Strategy

A strong backup strategy reduces the impact of ransomware.

The **3-2-1 backup rule** recommends:

- Keep **3 copies** of important data.
- Store them on **2 different types of media**.
- Keep **1 copy offline or off-site**.

Backups should also be tested regularly. A backup that cannot be restored is not useful.

Offline or immutable backups are especially valuable because ransomware may attempt to encrypt connected backup drives and shared folders.

---

## Observation

Before running `malware.py`, files had their original names and readable contents.

After running the script:

- File bytes were reversed.
- The `.locked` extension was added.
- The files became unreadable.
- A simulated ransom note appeared.

After running `decryptor.py`:

- File bytes were restored.
- The `.locked` extension was removed.
- The ransom note was deleted.
- The original files became readable again.

---

## Result

The safe ransomware simulation successfully demonstrated how an automated script can discover files, modify their contents, rename them with a `.locked` extension, and create a ransom note. The recovery script restored the original files by reversing the demonstration process.

The practical also showed that user awareness, software updates, strong authentication, network security, and tested offline backups are essential for reducing ransomware risk.

---

## Important Limitation

This lab does not represent the full capability of real ransomware.

It does not:

- Use cryptographic encryption
- Steal information
- Spread over a network
- Delete system backups
- Disable antivirus software
- Contact a command-and-control server
- Demand real payment
- Modify files outside `demo_files`

These limitations make the practical suitable for a controlled cybersecurity awareness demonstration.
