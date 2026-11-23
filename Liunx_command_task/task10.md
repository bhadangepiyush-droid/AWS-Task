Task 10
1. Create → research/part1/part2/part3
2. In part1 , create 3 files: draft1.txt , draft2.txt , draft3.txt
3. Create review and final folders in home
4. Copy draft1.txt to review
5. Move draft2.txt and draft3.txt to final

# Task 10: Linux Basic Commands on AWS EC2

Tenth exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers creating nested directories, copying one file, moving two files and recovering from a `cd` error.

## Task Statement (Task 10 from the PDF)

1. Create `research/part1/part2/part3`
2. In `part1`, create 3 files: `draft1.txt`, `draft2.txt`, `draft3.txt`
3. Create `review` and `final` folders in home
4. Copy `draft1.txt` to `review`
5. Move `draft2.txt` and `draft3.txt` to `final`

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.30.157` |
| Public DNS | `ec2-13-222-0-218.compute-1.amazonaws.com` |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |
| Extra package | `tree` 1.8.0-6 (`sudo dnf install tree`) |

## Step 0: Connect to the Instance

```bash
cd Downloads
ssh -i "demo.pem" ec2-user@ec2-13-222-0-218.compute-1.amazonaws.com
```

On the first connection, SSH asked to confirm the host fingerprint (answered `yes`), which adds the host to the list of known hosts. The post-quantum key exchange warning is informational only. The prompt `[ec2-user@ip-172-31-30-157 ~]$` confirms a successful login.

## Step 1: Create the Nested Directories

```bash
ls
mkdir -p research/part1/part2/part3
tree
```

Output of `tree`:

```
.
└── research
    └── part1
        └── part2
            └── part3

4 directories, 0 files
```

> The `-p` flag creates every missing parent directory in a single command.

## Step 2: Create 3 Files Inside `part1`

```bash
cd research/part1/
ls                       # part2
touch draft1.txt draft2.txt draft3.txt
```

## Step 3: Create `review` and `final` in Home

```bash
cd ../..
mkdir review
mkdir final
ls                       # final  research  review
```

## Step 4: Copy `draft1.txt` into `review`

```bash
cp research/part1/draft1.txt review
cd review
ls                       # draft1.txt
```

`cp` keeps the original, so `draft1.txt` now exists in both `part1` and `review`.

## Step 5: Move `draft2.txt` and `draft3.txt` into `final`

First, two failed attempts:

```bash
cd review
# -bash: cd: review: No such file or directory
cd review
# -bash: cd: review: No such file or directory
```

**Why it failed:** the shell was already inside `~/review`, and there is no `review` folder nested inside it. `cd` resolves relative paths from the current directory.

**Fix:** go back up to home, then move the files with their full paths.

```bash
cd ..
mv research/part1/draft2.txt final
mv research/part1/draft3.txt final
cd final/
ls                       # draft2.txt  draft3.txt
```

Unlike `cp`, `mv` removes the file from the original location, so `part1` now holds only `draft1.txt` and `part2`.

## Final Directory State

```
/home/ec2-user
├── research/
│   └── part1/
│       ├── draft1.txt         (original, still here)
│       └── part2/
│           └── part3/
├── review/
│   └── draft1.txt             (copied from part1)
└── final/
    ├── draft2.txt             (moved from part1)
    └── draft3.txt             (moved from part1)
```

## Commands Used

| Command | Purpose |
|---------|---------|
| `ssh -i "key.pem" user@host` | Connect to the EC2 instance |
| `ls` | List directory contents |
| `tree` | Display the directory hierarchy |
| `cd <dir>` / `cd ..` | Change directory / go up one level |
| `mkdir <dir>` | Create a directory |
| `mkdir -p a/b/c` | Create a nested directory path in one command |
| `touch <files>` | Create empty files |
| `cp <src> <dest>` | Copy a file (original is kept) |
| `mv <src> <dest>` | Move a file (original is removed) |

## Key Learnings

- `mkdir -p` builds a whole nested path in one command.
- `cp` duplicates a file, while `mv` relocates it. Check the source folder afterwards to see the difference.
- Relative paths depend on the **current directory**. `cd review` failed because the shell was already in `review`.
- Reading the error message (`No such file or directory`) points at the wrong path.
- Full relative paths such as `research/part1/draft2.txt` let you move files from the home directory without changing folders.


---

## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)
