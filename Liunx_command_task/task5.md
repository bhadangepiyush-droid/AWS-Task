Task 5
1. Create → work/a/b/c in home directory
2. Inside c , create 4 files: report1.txt to report4.txt
3. Create backup folder in home
4. Copy all reports to backup
5. Delete all files inside c but keep the folder

# Task 5: Nested Folders, Backup and Cleanup on AWS EC2

Fifth exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers building a nested directory structure, creating report files, backing them up, and deleting the originals.

## Task Statement (Task 5 from the PDF)

1. Create → `work/a/b/c` in home directory
2. Inside `c`, create 4 files: `report1.txt` to `report4.txt`
3. Create `backup` folder in home
4. Copy all reports to `backup`
5. Delete the original reports from `c` (the PDF line for this step is not visible in the screenshots; this is based on the commands that were run)

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.28.196` |
| Public DNS | `ec2-54-160-215-175.compute-1.amazonaws.com` |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |

## Step 1: Create `work/a/b/c`

After connecting over SSH, each level was created one at a time, moving into it before creating the next:

```bash
ls
mkdir work
cd work
ls
mkdir a
cd a
mkdir b
cd b
mkdir c
cd ../../..          # back to the home directory
```

> A one-line alternative is `mkdir -p work/a/b/c`.

## Step 2: Verify with `tree`

`tree` is not installed by default on Amazon Linux 2023, so it was installed first:

```bash
sudo dnf install tree      # confirmed with "y"
tree
```

```
.
└── work
    └── a
        └── b
            └── c

4 directories, 0 files
```

## Step 3: Create the Report Files in `c`

```bash
cd work/a/b/c
touch report1.txt report2.txt report3.txt report4.txt
ls           # report1.txt  report2.txt  report3.txt  report4.txt
```

## Step 4: Create the `backup` Folder

```bash
cd ../../..          # up to work
cd ..                # up to home
mkdir backup
ls                   # backup  work
```

## Step 5: Copy All Reports to `backup`

```bash
cp work/a/b/c/*.txt backup
cd backup
ls           # report1.txt  report2.txt  report3.txt  report4.txt
```

The wildcard `*.txt` copies every `.txt` file in `c` in one command, and `cp` leaves the originals in place.

## Step 6: Delete the Original Reports

```bash
cd ..
rm work/a/b/c/*.txt
cd work/a/b/c
ls           # (empty)
```

The originals are gone from `c`, while the copies remain safe in `backup`.

> `rm` deletes permanently with no recycle bin, so running `ls` first to check what the wildcard matches is good practice.

## Final Directory State

```
/home/ec2-user
├── backup/
│   ├── report1.txt
│   ├── report2.txt
│   ├── report3.txt
│   └── report4.txt
└── work/
    └── a/
        └── b/
            └── c/        (empty)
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
| `rm <files>` | Delete files |

## Key Learnings

- Relative paths such as `../../..` let you jump several levels up in one command.
- Wildcards (`*.txt`) act on many files at once for both `cp` and `rm`.
- A backup copy should be verified with `ls` before the originals are deleted.
- `rm` is permanent, so wildcard deletes need care.

---
## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)