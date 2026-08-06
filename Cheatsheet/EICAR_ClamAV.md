# EICAR Test File and ClamAV Malware Scanning in Kali Linux

## What Is the EICAR Test File?

The EICAR test file is a harmless file used to check whether antivirus software is working correctly. EICAR stands for European Institute for Computer Antivirus Research. The file contains a special text string that antivirus programs recognize as a test threat. It is not real malware and cannot damage the computer.

## Purpose of EICAR in Cyber Security

EICAR is used to test antivirus installation, signature detection, alerts, quarantine functions, and scanning commands. It lets students and security professionals perform safe malware-detection experiments without using real malicious files.

## Kali Linux Malware Testing Basics

Kali Linux can be used for defensive security testing, malware scanning, log analysis, and incident-response practice. Always use a controlled lab folder and never download unknown malware. The EICAR file is enough for beginner antivirus testing.

## What Is ClamAV?

ClamAV is a free, open-source antivirus toolkit. It detects known viruses, trojans, malicious documents, archives, and suspicious files. Its main scanning command is `clamscan`, while `freshclam` updates the malware-signature database.

## Why ClamAV Is Used

ClamAV is free, lightweight, command-line based, and easy to automate. It can scan individual files, complete folders, email attachments, web uploads, and shared server directories.

ClamAV knowledge is useful for Linux administrators, SOC analysts, DevSecOps engineers, cloud security engineers, and incident-response teams.

## Installing ClamAV in Kali Linux

Update packages:

```bash
sudo apt update
```

Install ClamAV:

```bash
sudo apt install clamav clamav-freshclam -y
```

Verify the version:

```bash
clamscan --version
```

Update signatures:

```bash
sudo freshclam
```

If FreshClam reports a locked database:

```bash
sudo systemctl stop clamav-freshclam
sudo freshclam
sudo systemctl start clamav-freshclam
```

## Creating the EICAR Test File

Create a test folder:

```bash
mkdir -p ~/clamav-lab
cd ~/clamav-lab
```

Create the harmless EICAR file:

```bash
printf '%s' 'X5O!P%@AP[4\PZX54(P^)7CC)7}$EICAR-STANDARD-ANTIVIRUS-TEST-FILE!$H+H*' > eicar.com
```

Check its size:

```bash
wc -c eicar.com
```

The expected size is 68 bytes.

Create a normal file for comparison:

```bash
echo "This is a safe test file." > safe-file.txt
```

The EICAR file can also be downloaded from its official website, although browsers or antivirus tools may block it because they recognize the test signature.

## Scanning a Single File

Scan the EICAR file:

```bash
clamscan eicar.com
```

Expected result:

```text
eicar.com: Win.Test.EICAR_HDB-1 FOUND
```

The signature name may differ.

Scan the safe file:

```bash
clamscan safe-file.txt
```

Expected result:

```text
safe-file.txt: OK
```

## Recursive Folder Scanning

Scan the test folder and all subfolders:

```bash
clamscan -r ~/clamav-lab
```

Display only detected files:

```bash
clamscan -r -i ~/clamav-lab
```

Save results:

```bash
clamscan -r ~/clamav-lab --log=scan-result.log
```

Read the log:

```bash
cat scan-result.log
```

## Understanding Scan Results

`FOUND` means the file matched a known malware or test signature. Here, ClamAV detected the harmless EICAR signature.

`OK` means no matching signature was found. However, it does not prove that a file is completely safe because new or modified malware may not have an available signature.

The scan summary shows scanned files, directories, infected files, loaded signatures, and scanning time.

## Practical Result

ClamAV was installed in Kali Linux and its signature database was updated. The safe file produced an `OK` result, while the EICAR file produced a `FOUND` result. Recursive scanning also detected EICAR inside the selected folder. This experiment demonstrated safe signature-based malware testing without using real malware.

## Safety Reminder

Use ClamAV only on files and systems you own or have permission to test. Avoid automatic deletion options because false positives may remove legitimate files.
