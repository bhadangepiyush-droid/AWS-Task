Task 9
1. Create → sports/cricket/football/hockey
2. In football , create 5 files: match1.txt to match5.txt
3. Create a folder tournament in home
4. Copy all football match files into tournament
5. Delete the folder football (after copying)

# Task 9: Linux Basic Commands on AWS EC2

Ninth exercise from the **"Basic commands task"** PDF, performed on an **Amazon Linux 2023** EC2 instance over SSH from Git Bash (MINGW64) on Windows. It covers creating nested directories, creating several files at once, copying with a wildcard and cleaning up.

## Task Statement (Task 9 from the PDF)

1. Create `sports/cricket/football/hockey`
2. In `football`, create 5 files: `match1.txt` to `match5.txt`
3. Create a folder `tournament` in home
4. Copy all football match files into `tournament`
5. Delete the folder `football` (after copying)

## Environment

| Item | Details |
|------|---------|
| Cloud provider | AWS EC2 |
| Operating system | Amazon Linux 2023 |
| Login user | `ec2-user` |
| Instance private IP | `172.31.21.226` |
| Public DNS | not shown in screenshots |
| Key pair | `demo.pem` |
| Local terminal | Git Bash (MINGW64) on Windows |
| Extra package | `tree` 1.8.0-6 (`sudo dnf install tree`) |

## Step 1: Create the Nested Directories

```bash
ls
mkdir -p sports/cricket/football/hockey
tree
```

Output of `tree`:

```
.
└── sports
    └── cricket
        └── football
            └── hockey

4 directories, 0 files
```

> The `-p` flag creates every missing parent directory in a single command. Without it, `mkdir` would fail because `sports` and `cricket` do not exist yet.

## Step 2: Create 5 Files Inside `football`

```bash
cd sports/cricket/football/
ls                       # hockey
touch match1.txt match2.txt match3.txt match4.txt match5.txt
```

## Step 3: Create the `tournament` Folder in Home

The terminal was moved back to the home directory with relative paths, overshooting once along the way:

```bash
cd ../../../..           # lands in /home (one level too far)
cd ..                    # lands in /
cd ~                     # back to /home/ec2-user
mkdir tournament
```

> `football` is three levels below `sports`, so `cd ../../..` would have reached `~` from `football`. The extra `..` went up to `/home`. The shortcut `cd ~` (or just `cd`) always returns to the home directory from anywhere.

## Step 4: Copy the Match Files into `tournament`

```bash
cp sports/cricket/football/*.txt tournament/
cd tournament/
ls                       # match1.txt  match2.txt  match3.txt  match4.txt  match5.txt
```

The `*.txt` wildcard copied all five files with a single command, and `hockey` (a directory) was left out because it does not match.

## Step 5: Clean Up `football`

```bash
cd ..
rm sports/cricket/football/*.txt
cd sports/cricket/football/
ls                       # hockey
```

> **Note on the task wording:** The task says to delete the folder `football`. The screenshots show only the five `.txt` files being removed with `rm`. The `football` folder still exists and still contains `hockey`. To delete the folder itself after copying, run:
>
> ```bash
> rm -r ~/sports/cricket/football
> ```
>
> This also deletes `hockey` inside it. `rm` without `-r` cannot remove directories.

## Final Directory State

```
/home/ec2-user
├── sports/
│   └── cricket/
│       └── football/
│           └── hockey/
└── tournament/
    ├── match1.txt     (copied from football)
    ├── match2.txt
    ├── match3.txt
    ├── match4.txt
    └── match5.txt
```

## Commands Used

| Command | Purpose |
|---------|---------|
| `ls` | List directory contents |
| `tree` | Display the directory hierarchy |
| `cd <dir>` / `cd ..` / `cd ~` | Change directory / go up one level / go to home |
| `mkdir <dir>` | Create a directory |
| `mkdir -p a/b/c` | Create a nested directory path in one command |
| `touch <files>` | Create empty files |
| `cp dir/*.txt dest/` | Copy every `.txt` file using a wildcard |
| `rm <files>` / `rm -r <dir>` | Delete files / delete a directory and its contents |

## Key Learnings

- `mkdir -p` builds a whole nested path in one command.
- `touch` accepts several file names at once, and `*.txt` lets `cp` and `rm` act on many files in one command.
- `cd ~` is a safe way to return home, instead of counting `..` levels.
- `cp` keeps the originals, so removing them is a separate step.
- `rm` only deletes files. Deleting a folder needs `rm -r`.
- `tree` makes it easy to confirm the structure.

---
## Author

**Piyush Bhadange**
BE in Electronics and Telecommunication Engineering, cloud computing intern
GitHub: [bhadangepiyush-droid](https://github.com/bhadangepiyush-droid)