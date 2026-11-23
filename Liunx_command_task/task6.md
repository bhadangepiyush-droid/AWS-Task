Task 6
1. Create → music/2023/2024/2025
2. Inside 2024 , create 5 files: song1.txt to song5.txt
3. Create a folder playlist in home
4. Copy song3.txt , song4.txt into playlist
5. Move all files from playlist into 2025

# Task 6: Music Folder Structure, Copy and Move on AWS EC2

Sixth exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers building a nested folder structure, creating song files, and copying and moving them between folders.

## Task Statement (Task 6 from the PDF)

1. Create → `music/2023/2024/2025`
2. Inside `2024`, create 5 files: `song1.txt` to `song5.txt`
3. Create a folder `playlist` in home
4. Copy `song3.txt`, `song4.txt` into `playlist`
5. Move all files from `playlist` into `2025`

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.23.43` |
| Public DNS | `ec2-184-73-14-156.compute-1.amazonaws.com` |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |

## Step 0: Connect to the Instance

```bash
cd Downloads
ssh -i "demo.pem" ec2-user@ec2-184-73-14-156.compute-1.amazonaws.com
```

Type `yes` at the host authenticity prompt on the first connection. The post-quantum key exchange warning is informational only.

## Step 1: Create `music/2023/2024/2025`

Each level was created one at a time, moving into it before creating the next:

```bash
ls
mkdir music
cd music
mkdir 2023
cd 2023
mkdir 2024
cd 2024
mkdir 2025
cd 2025
```

> A one-line alternative is `mkdir -p music/2023/2024/2025`.

## Step 2: Verify with `tree`

`tree` was installed first with `sudo dnf install tree` (confirmed with `y`), then run from the home directory:

```bash
cd ../../..
cd ..
tree
```

```
.
└── music
    └── 2023
        └── 2024
            └── 2025

4 directories, 0 files
```

> Running `tree` inside `2025` showed `0 directories, 0 files`, because `tree` only lists what is *below* the current folder.

## Step 3: Reconnect After a Dropped Session

The SSH session was reset by the server:

```
Read from remote host ...: Connection reset by peer
Connection to ec2-184-73-14-156.compute-1.amazonaws.com closed.
```

Reconnecting with the same `ssh -i "demo.pem" ...` command restored the session, and the folder structure was still in place because it lives on the instance's disk, not in the terminal session.

## Step 4: Create Five Song Files in `2024`

```bash
cd music/2023/2024/
touch song1.txt song2.txt song3.txt song4.txt song5.txt
ls           # 2025  song1.txt  song2.txt  song3.txt  song4.txt  song5.txt
```

## Step 5: Create the `playlist` Folder

```bash
cd ~
mkdir playlist
ls           # music  playlist
```

## Step 6: Copy `song3.txt` and `song4.txt` into `playlist`

```bash
cp music/2023/2024/song3.txt playlist
cp music/2023/2024/song4.txt playlist
cd playlist/
ls           # song3.txt  song4.txt
```

`cp` leaves the originals in `2024`.

## Step 7: Move the Files from `playlist` into `2025`

```bash
cd ..
mv playlist/*.txt music/2023/2024/2025/
cd music/2023/2024/2025/
ls           # song3.txt  song4.txt
```

Back in `playlist`, `ls` shows nothing, confirming the files were moved rather than copied.

## Final Directory State

```
/home/ec2-user
├── music/
│   └── 2023/
│       └── 2024/
│           ├── 2025/
│           │   ├── song3.txt     (moved from playlist)
│           │   └── song4.txt     (moved from playlist)
│           ├── song1.txt
│           ├── song2.txt
│           ├── song3.txt
│           ├── song4.txt
│           └── song5.txt
└── playlist/                     (empty)
```

## Commands Used

| Command | Purpose |
|---------|---------|
| `ssh -i "key.pem" user@host` | Connect to the EC2 instance |
| `mkdir <dir>` / `mkdir -p <path>` | Create a directory / create a full path including parents |
| `cd <dir>` / `cd ..` | Change directory / go up one level |
| `ls` | List directory contents |
| `sudo dnf install tree` | Install the `tree` package |
| `tree` | Show the directory structure as a tree |
| `touch <files>` | Create empty files |
| `cp <src> <dest>` | Copy files |
| `mv <src> <dest>` | Move files |

## Key Learnings

- Files and folders on the instance survive a dropped SSH session, so reconnecting restores the same working state.
- `tree` shows only the contents below the current directory.
- Wildcards (`*.txt`) move several files in one command.
- `cp` duplicates while `mv` relocates, which is why `song3.txt` and `song4.txt` exist in both `2024` and `2025`, but `playlist` ends up empty.

---
## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)