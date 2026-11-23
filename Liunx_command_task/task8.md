Task 8
1. Create → lab/exp1/exp2/exp3/exp4
2. In exp2 , create 8 files: data1.txt to data8.txt
3. Create folders result1 and result2 in home
4. Copy first 4 files into result1
5. Move last 4 files into result2

# Task 8: Lab Folder Structure, Copy and Move Data Files on AWS EC2

Eighth exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers creating a deep folder structure with `mkdir -p`, creating eight data files, and splitting them between two result folders by copying four and moving four.

## Task Statement (Task 8 from the PDF)

1. Create → `lab/exp1/exp2/exp3/exp4`
2. In `exp2`, create 8 files: `data1.txt` to `data8.txt`
3. Create folders `result1` and `result2` in home
4. Copy first 4 files into `result1`
5. Move last 4 files into `result2`

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.25.244` |
| Public DNS | `ec2-54-235-45-58.compute-1.amazonaws.com` |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |

## Step 0: Connect to the Instance

```bash
cd Downloads
ssh -i "demo.pem" ec2-user@ec2-54-235-45-58.compute-1.amazonaws.com
```

Type `yes` at the host authenticity prompt on the first connection. The post-quantum key exchange warning is informational only.

## Step 1: Create `lab/exp1/exp2/exp3/exp4`

The whole path was created in one command using the `-p` (parents) option:

```bash
ls
mkdir -p lab/exp1/exp2/exp3/exp4
ls           # lab
```

Without `-p`, `mkdir` fails on a nested path because the parent folders do not exist yet.

## Step 2: Verify with `tree`

`tree` was installed with `sudo dnf install tree` (confirmed with `y`), then run from the home directory:

```bash
tree
```

```
.
└── lab
    └── exp1
        └── exp2
            └── exp3
                └── exp4

5 directories, 0 files
```

## Step 3: Create Eight Data Files in `exp2`

```bash
cd lab/exp1/exp2/
touch data1.txt data2.txt data3.txt data4.txt data5.txt data6.txt data7.txt data8.txt
ls           # data1.txt ... data8.txt  exp3
```

`exp3` appears in the listing because it is the next folder in the chain and lives inside `exp2`.

## Step 4: Create `result1` and `result2`

```bash
cd ../../..
mkdir result1
mkdir result2
ls           # lab  result1  result2
```

## Step 5: Copy the First Four Files into `result1`

```bash
cp lab/exp1/exp2/data1.txt result1
cp lab/exp1/exp2/data2.txt result1
cp lab/exp1/exp2/data3.txt result1
cp lab/exp1/exp2/data4.txt result1
cd result1
ls           # data1.txt  data2.txt  data3.txt  data4.txt
```

`cp` leaves the originals in `exp2`.

## Step 6: Move the Last Four Files into `result2`

A small slip happened first: running `cd result1` while already inside `result1` gave an error.

```bash
cd result1
# -bash: cd: result1: No such file or directory
```

**Why it failed:** `cd result1` is a relative path, so it looked for a `result1` folder *inside* `result1`, which does not exist. Going up one level fixes it:

```bash
cd ..
mv lab/exp1/exp2/data5.txt result2
mv lab/exp1/exp2/data6.txt result2
mv lab/exp1/exp2/data7.txt result2
mv lab/exp1/exp2/data8.txt result2
cd result2
ls           # data5.txt  data6.txt  data7.txt  data8.txt
```

`mv` relocates the files, so they no longer exist in `exp2`.

## Final Directory State

```
/home/ec2-user
├── lab/
│   └── exp1/
│       └── exp2/
│           ├── exp3/
│           │   └── exp4/
│           ├── data1.txt
│           ├── data2.txt
│           ├── data3.txt
│           └── data4.txt
├── result1/
│   ├── data1.txt      (copied)
│   ├── data2.txt      (copied)
│   ├── data3.txt      (copied)
│   └── data4.txt      (copied)
└── result2/
    ├── data5.txt      (moved)
    ├── data6.txt      (moved)
    ├── data7.txt      (moved)
    └── data8.txt      (moved)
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

- `mkdir -p` builds a deep structure like `lab/exp1/exp2/exp3/exp4` in a single command.
- `cd <name>` is relative to the current folder, so check where you are (the prompt shows it) before using it.
- `cp` duplicates while `mv` relocates, which is why `data1.txt` to `data4.txt` exist in both `exp2` and `result1`, but `data5.txt` to `data8.txt` now exist only in `result2`.
- Typing each full path, such as `lab/exp1/exp2/data1.txt`, lets you copy or move files from anywhere without changing directory.
---
## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)