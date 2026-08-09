# I Bypassed the Password 😱 — Binary Patching with Ghidra

---

# Practical Procedure

## Step 1: C Program Create Karna

Sabse pehle Kali Linux terminal open karo aur ek C file create karo:

```bash
nano mycode.c
```

Is file mein following code paste karo:

```c
#include <stdio.h>
#include <string.h>

void secret_access() {
    printf("\n[SUCCESS] System Hacked! Welcome Admin.\n");
}

int main() {
    char password[20];

    printf("Enter Admin Password: ");
    scanf("%s", password);

    if (strcmp(password, "KALI2026") == 0) {
        secret_access();
    } else {
        printf("\n[ERROR] Wrong Password. Police is on the way!\n");
    }

    return 0;
}
```

### Explanation

Is program mein ek simple password authentication banaya gaya hai.

- `password[20]` user ka entered password store karta hai.
- `scanf()` user se password leta hai.
- `strcmp()` entered password ko `KALI2026` ke saath compare karta hai.
- Agar password correct hai, `secret_access()` function execute hota hai.
- Agar password wrong hai, error message display hota hai.

Yaha hum intentionally password ko source code mein hardcode kar rahe hain, taaki reverse engineering aur binary patching ka concept practically samajh sakein.

---

## Step 2: Program Compile Karna

Source code ko executable binary mein convert karne ke liye:

```bash
gcc mycode.c -o my_secure
```

Ab files check karo:

```bash
ls
```

Aapko approximately ye files dikhengi:

```text
mycode.c
my_secure
```

### Explanation

`gcc` C compiler hai.

```text
mycode.c
   ↓
 GCC Compiler
   ↓
my_secure
```

`my_secure` ab compiled executable hai. Is file ke andar source code directly readable form mein nahi hota; compiler ne usse machine instructions mein convert kar diya hai.

---

## Step 3: Original Program Run Karna

Executable run karo:

```bash
./my_secure
```

Correct password enter karo:

```text
KALI2026
```

Output:

```text
[SUCCESS] System Hacked! Welcome Admin.
```

Ab dobara run karo:

```bash
./my_secure
```

Wrong password enter karo:

```text
123
```

Output:

```text
[ERROR] Wrong Password. Police is on the way!
```

### Explanation

Ab confirm ho gaya ki original program mein password checking properly work kar rahi hai.

```text
Correct Password → Success
Wrong Password   → Error
```

Ab isi compiled executable ko reverse engineer karke dekhna hai ki password check internally kaise implement hua hai.

---

# Step 4: Binary ke andar Strings Find Karna

Executable ke andar readable strings check karne ke liye:

```bash
strings my_secure
```

Output mein aapko kuch strings mil sakti hain:

```text
Enter Admin Password:
KALI2026
[SUCCESS] System Hacked! Welcome Admin.
[ERROR] Wrong Password. Police is on the way!
```

### Explanation

`strings` command binary file ke andar present printable/readable characters ko extract karta hai.

Important point ye hai ki program compile hone ke baad bhi kuch readable information binary ke andar available reh sakti hai.

Is example mein:

```text
KALI2026
```

password bhi visible ho sakta hai.

Ye demonstrate karta hai ki sensitive information ko directly binary ke andar hardcode karna secure approach nahi hai.

---

# Step 5: Ghidra Install Karna

Agar Kali Linux mein Ghidra installed nahi hai, to:

```bash
sudo apt update
```

Phir:

```bash
sudo apt install ghidra -y
```

Ghidra start karne ke liye:

```bash
ghidra
```

### Explanation

Ghidra ek reverse-engineering tool hai. Iska use compiled executable ko analyze karne ke liye kiya jata hai.

Is practical mein Ghidra ki help se hum:

- Binary ke functions identify karenge.
- Assembly instructions dekhenge.
- Decompiled C-like code dekhenge.
- Password-checking logic locate karenge.
- Conditional branch ko analyze karenge.
- Lab-created binary mein controlled patch perform karenge.

---

# Step 6: Ghidra Project Create Karna

Ghidra open hone ke baad:

```text
File → New Project
```

Select:

```text
Non-Shared Project
```

Project location select karo.

Project name example:

```text
ReverseEngineeringLab
```

Phir:

```text
Finish
```

### Explanation

Ghidra mein analysis ko project ke andar maintain kiya jata hai. Is project mein hum apne `my_secure` executable ko import karke analyze karenge.

---

# Step 7: `my_secure` Import Karna

Ghidra project ke andar:

```text
File → Import File
```

Ab apni file select karo:

```text
my_secure
```

Ghidra executable ka format automatically identify karega.

Detected format ko accept karke import complete karo.

Ab project ke andar:

```text
my_secure
```

file show hogi.

### Explanation

Yaha hum source file `mycode.c` import nahi kar rahe hain.

Hum directly compiled binary:

```text
my_secure
```

ko Ghidra mein analyze kar rahe hain.

Yahi reverse engineering ka main part hai.

---

# Step 8: `my_secure` Open Karna

Ghidra project mein:

**`my_secure` par double-click karo.**

CodeBrowser open hoga.

Ghidra agar analysis ke liye pooche:

```text
Do you want to analyze the file?
```

to:

```text
Yes
```

select karo.

Phir:

```text
Analyze
```

click karo.

Analysis complete hone do.

### Explanation

Ghidra automatically binary ke different parts ko identify karne ki koshish karta hai.

Analysis ke baad hum executable ko different views se inspect kar sakte hain.

---

# Step 9: Ghidra ke Main Analysis Views

Ghidra mein mainly teen important areas dekho:

## Symbol Tree

Yaha functions aur symbols dikhte hain.

Important function:

```text
main
```

## Listing / Disassembly

Yaha executable ki assembly instructions dikhengi.

Examples:

```text
MOV
CALL
CMP
TEST
JZ
JNZ
RET
```

## Decompiler

Decompiler compiled instructions ko C-like readable form mein represent karta hai.

### Explanation

Agar source code available nahi ho, to Decompiler analyst ko program ki logic samajhne mein help karta hai.

Is practical mein hum Decompiler ka use karke password-checking logic locate karenge.

---

# Step 10: `main()` Function Find Karna

Symbol Tree mein:

```text
main
```

function locate karo.

`main` par double-click karo.

Decompiler window mein program ki C-like representation dekho.

Original source mein password check:

```c
if (strcmp(password, "KALI2026") == 0) {
    secret_access();
} else {
    printf("\n[ERROR] Wrong Password. Police is on the way!\n");
}
```

Decompiler mein iska equivalent logic dikhai dega.

### Explanation

Source code mein hum directly dekh sakte hain:

```text
strcmp()
     ↓
Condition
     ↓
Success / Error
```

Lekin binary ke andar ye same logic assembly instructions aur conditional jumps ke form mein hota hai.

Yaha se reverse engineering start hoti hai.

---

# Step 11: Password Check Locate Karna

Decompiler mein:

```text
strcmp
```

search/locate karo.

Password comparison ke around jo condition hai usko identify karo.

Conceptually program ka flow:

```text
User Password
      ↓
   strcmp()
      ↓
Comparison Result
      ↓
Conditional Branch
    ↙       ↘
Success     Error
```

Condition par double-click karo.

Ghidra corresponding assembly instruction ko Listing view mein show karega.

### Explanation

Yaha hum source-code level se assembly level par move kar rahe hain.

Source code:

```c
if (strcmp(password, "KALI2026") == 0)
```

Compiler ke baad ye low-level comparison aur branch instructions mein convert ho jata hai.

---

# Step 12: Conditional Jump Samajhna

Password comparison ke baad conditional jump instruction identify karo.

Demonstration mein instruction is type ka ho sakta hai:

```text
JNZ
```

`JNZ` ka meaning:

```text
Jump if Not Zero
```

Related instruction:

```text
JZ
```

ka meaning:

```text
Jump if Zero
```

### Simple Understanding

Comparison ke baad processor result ke according decide karta hai ki program ko kis direction mein continue karna hai.

Concept:

```text
strcmp()
   ↓
Comparison
   ↓
Condition
   ↓
Conditional Jump
   ↙          ↘
Success       Error
```

Exact instruction aur address compiler, architecture aur compilation settings ke according different ho sakte hain.

Isliye apne binary mein actual instruction ko verify karna important hai.

---

# Step 13: Binary Patching Karna

Ab lab-created `my_secure` executable mein controlled binary patch perform karo.

Conditional branch locate karne ke baad:

1. Listing view mein instruction par double-click karo.
2. Instruction ko carefully check karo.
3. Dekho branch kis path par ja rahi hai.
4. Ghidra ke instruction editing/patching feature ka use karo.
5. Demonstrated lab pattern mein:

```text
JNZ
```

ko:

```text
JZ
```

mein change karo.
6. Modified instruction ko confirm karo.
7. Ghidra project save karo.

### Explanation

Binary patching ka matlab compiled executable ke instructions ko directly modify karna hai.

Hum original C file ko change nahi kar rahe.

Original:

```text
mycode.c
```

same rahega.

Hum compiled file ke andar control-flow instruction modify kar rahe hain:

```text
my_secure
```

Conceptually:

```text
Original Branch
      ↓
Wrong Password
      ↓
Error Path
```

Patch ke baad branch condition change hone se control flow different path follow kar sakta hai.

---

# Step 14: Patched Program Export Karna

Patch complete hone ke baad:

```text
File → Export Program
```

Select:

```text
Original executable format
```

Output filename:

```text
my_secure_patched
```

Original file ko overwrite mat karo.

Files:

```text
my_secure
my_secure_patched
```

### Explanation

Ghidra mein kiya gaya modification ab ek separate executable file ke form mein export kiya ja raha hai.

Original executable ko preserve karna important hai taaki patched aur original versions ko compare kiya ja sake.

---

# Step 15: Execute Permission Dena

Terminal mein exported file ke directory mein jao.

Run:

```bash
chmod +x my_secure_patched
```

Phir:

```bash
ls -l my_secure_patched
```

### Explanation

Linux mein executable file ko execute karne ke liye execute permission required hoti hai.

`chmod +x` file ko executable permission deta hai.

---

# Step 16: Patched Executable Run Karna

Patched program run karo:

```bash
./my_secure_patched
```

Ab intentionally wrong password enter karo:

```text
123
```

Demonstrated patch ke case mein modified control flow success path ko execute kar sakta hai:

```text
Enter Admin Password: 123

[SUCCESS] System Hacked! Welcome Admin.
```

### Explanation

Yaha important point ye hai ki:

```text
Source Code Change Nahi Hua
```

Original source:

```text
mycode.c
```

same hai.

Sirf compiled executable:

```text
my_secure
```

ko Ghidra mein modify karke:

```text
my_secure_patched
```

banaya gaya.

Isse demonstrate hota hai ki agar authentication logic completely user-controlled binary ke andar ho, to local executable ko modify karke us logic ko bypass kiya ja sakta hai.

---
