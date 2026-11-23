Task 7
1. Create → company/hr/finance/it
2. In finance , create 3 files: salary.txt , bonus.txt , tax.txt
3. Create folders → newHR , newFinance
4. Copy salary.txt into newHR
5. Move bonus.txt and tax.txt into newFinance

# Task 7: Company Folder Structure with `mkdir -p`, Copy and Move on AWS EC2

Seventh exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers creating a nested folder structure in one command with `mkdir -p`, creating files, and copying and moving them into new folders.

## Task Statement (Task 7 from the PDF)

1. Create → `company/hr/finance/it`
2. In `finance`, create 3 files: `salary.txt`, `bonus.txt`, `tax.txt`
3. Create folders → `newHR`, `newFinance`
4. Copy `salary.txt` into `newHR`
5. Move `bonus.txt` and `tax.txt` into `newFinance`

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.23.88` |
| Public DNS | `ec2-54-89-73-165.compute-1.amazonaws.com` |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |

## Step 0: Connect to the Instance

```bash
cd Downloads
ssh -i "demo.pem" ec2-user@ec2-54-89-73-165.compute-1.amazonaws.com
```

Type `yes` at the host authenticity prompt on the first connection. The post-quantum key exchange warning is informational only.

## Step 1: Create `company/hr/finance/it`

First attempt, creating the whole path in one command:

```bash
mkdir company/hr/finance/it
# mkdir: cannot create directory 'company/hr/finance/it': No such file or directory
```

**Why it failed:** `mkdir` creates only the last directory in a path and expects the parent folders to exist already. None of them did.

**Fix:** the `-p` (parents) option creates every missing folder along the path.

```bash
mkdir -p company/hr/finance/it
```

This is the one-command approach that earlier tasks did level by level.

## Step 2: Verify with `tree`

`tree` was installed with `sudo dnf install tree` (confirmed with `y`), then run from the home directory:

```bash
tree
```

```
.
└── company
    └── hr
        └── finance
            └── it

4 directories, 0 files
```

## Step 3: Create Three Files in `finance`

```bash
cd company/hr/finance/
ls                                   # it
touch salary.txt bonus.txt tax.txt
ls                                   # bonus.txt  it  salary.txt  tax.txt
```

## Step 4: Create `newHR` and `newfinance`

```bash
cd ../../..
mkdir newHR
mkdir newfinance
ls                                   # company  newHR  newfinance
```

> The PDF writes the second folder as `newFinance`, but it was created as `newfinance` (all lowercase). Linux file names are **case-sensitive**, so `newFinance` and `newfinance` would be two different folders. Use `mkdir newFinance` if the exact PDF spelling is required.

## Step 5: Copy `salary.txt` into `newHR`

```bash
cp company/hr/finance/salary.txt newHR/
cd newHR/
ls                                   # salary.txt
```

`cp` leaves the original `salary.txt` in `finance`.

## Step 6: Move `bonus.txt` and `tax.txt` into `newfinance`

```bash
cd ..
mv company/hr/finance/bonus.txt newfinance/
mv company/hr/finance/tax.txt newfinance/
cd newfinance/
ls                                   # bonus.txt  tax.txt
```

`mv` relocates the files, so they no longer exist in `finance`.

## Final Directory State

```
/home/ec2-user
├── company/
│   └── hr/
│       └── finance/
│           ├── it/
│           └── salary.txt        (original, copied to newHR)
├── newHR/
│   └── salary.txt                (copied)
└── newfinance/
    ├── bonus.txt                 (moved)
    └── tax.txt                   (moved)
```

## Commands Used

| Command | Purpose |
|---------|---------|
| `ssh -i "key.pem" user@host` | Connect to the EC2 instance |
| `mkdir -p <path>` | Create a full path including missing parent folders |
| `mkdir <dir>` | Create a single directory |
| `cd <dir>` / `cd ../../..` | Change directory / go up several levels at once |
| `ls` | List directory contents |
| `sudo dnf install tree` | Install the `tree` package |
| `tree` | Show the directory structure as a tree |
| `touch <files>` | Create empty files |
| `cp <src> <dest>` | Copy files |
| `mv <src> <dest>` | Move files |

## Key Learnings

- `mkdir -p` creates a whole nested path in one command, and fixes the "No such file or directory" error from a plain `mkdir`.
- Linux names are case-sensitive, so `newFinance` and `newfinance` are different.
- `cp` duplicates while `mv` relocates, which is why `salary.txt` remains in `finance` but `bonus.txt` and `tax.txt` do not.
- `cd ../../..` goes up three levels in one step.

---
## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)