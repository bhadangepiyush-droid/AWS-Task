Task 4
1. Create folder → school/class1/class2/class3
2. In class2 , create 6 files named day1.txt to day6.txt
3. Create folders in home → exam1 , exam2
4. Copy day1.txt , day2.txt into exam1
5. Move remaining .txt files into exam2

# Task 4: Nested Directories, Copy and Move on AWS EC2

Fourth exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers building a nested directory structure, installing the `tree` utility, creating files, and copying and moving them between folders.

## Task Statement (Task 4 from the PDF)

1. Create folder → `school/class1/class2/class3`
2. In `class2`, create 6 files named `day1.txt` to `day6.txt`
3. Create folders in home → `exam1`, `exam2`
4. Copy `day1.txt`, `day2.txt` into `exam1`
5. Move remaining `.txt` files into `exam2`

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.25.33` |
| Public DNS | `ec2-52-23-223-88.compute-1.amazonaws.com` |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |

## Step 0: Connect to the Instance

```bash
cd Downloads
ssh -i "demo.pem" ec2-user@ec2-52-23-223-88.compute-1.amazonaws.com
```

Type `yes` at the host authenticity prompt on the first connection. The post-quantum key exchange warning is informational only.

## Step 1: Create `school/class1/class2/class3`

First attempt, creating the whole path in one command:

```bash
mkdir school/class1/class2/class3
# mkdir: cannot create directory 'school/class1/class2/class3': No such file or directory
```

**Why it failed:** `mkdir` creates only the last directory in a path and expects the parent folders to exist already. None of them did.

**Fix used:** create each level one at a time, moving into it before creating the next.

```bash
mkdir school
cd school/
mkdir class1
cd class1/
mkdir class2
cd class2
mkdir class3
```

> A one-line alternative is `mkdir -p school/class1/class2/class3`, where `-p` creates all missing parent folders.

## Step 2: Verify with `tree`

Some typing mistakes happened while navigating back up and checking the structure:

```bash
tree         # -bash: tree: command not found
cd ...       # -bash: cd: ...: No such file or directory   (should be "cd ..")
cd ..
cd..         # -bash: cd..: command not found               (missing space)
cd ..
cd ..
```

`tree` is not installed by default on Amazon Linux 2023, so it was installed with `dnf`:

```bash
sudo dnf install tree      # confirmed with "y"
tree
```

```
.
└── school
    └── class1
        └── class2
            └── class3

4 directories, 0 files
```

## Step 3: Create Six Files in `class2`

```bash
cd school/class1/class2
touch day1.txt day2.txt day3.txt day4.txt day5.txt day6.txt
ls           # class3  day1.txt  day2.txt  day3.txt  day4.txt  day5.txt  day6.txt
```

## Step 4: Create the Exam Folders

```bash
cd ../../..
mkdir exam1 exam2
ls           # exam1  exam2  school
```

## Step 5: Copy `day1.txt` and `day2.txt` into `exam1`

```bash
cp school/class1/class2/day1.txt exam1
cp school/class1/class2/day2.txt exam1
cd exam1
ls           # day1.txt  day2.txt
```

`cp` leaves the originals in `class2`.

## Step 6: Move the Remaining Files into `exam2`

```bash
cd ..
mv school/class1/class2/day3.txt exam2
mv school/class1/class2/day4.txt exam2
mv school/class1/class2/day5.txt exam2
mv school/class1/class2/day6.txt exam2
cd exam2
ls           # day3.txt  day4.txt  day5.txt  day6.txt
```

`mv` relocates the files, so they no longer exist in `class2`.

## Final Directory State

```
/home/ec2-user
├── exam1/
│   ├── day1.txt          (copied)
│   └── day2.txt          (copied)
├── exam2/
│   ├── day3.txt          (moved)
│   ├── day4.txt          (moved)
│   ├── day5.txt          (moved)
│   └── day6.txt          (moved)
└── school/
    └── class1/
        └── class2/
            ├── class3/
            ├── day1.txt
            └── day2.txt
```

## Commands Used

| Command | Purpose |
|---------|---------|
| `ssh -i "key.pem" user@host` | Connect to the EC2 instance |
| `mkdir <dir>` / `mkdir -p <path>` | Create a directory / create a full path including parents |
| `cd <dir>` / `cd ..` | Change directory / go up one level |
| `ls` | List directory contents |
| `sudo dnf install tree` | Install the `tree` package on Amazon Linux 2023 |
| `tree` | Show the directory structure as a tree |
| `touch <files>` | Create empty files |
| `cp <src> <dest>` | Copy files |
| `mv <src> <dest>` | Move files |

## Key Learnings

- `mkdir` fails on a nested path unless the parent folders exist or `-p` is used.
- `cd ..` needs a space between `cd` and `..`, and has only two dots.
- Packages missing from the base image, such as `tree`, can be installed with `sudo dnf install`.
- `cp` duplicates a file while `mv` relocates it, which is why `class2` still holds `day1.txt` and `day2.txt` but not `day3.txt` to `day6.txt`.

---
## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)