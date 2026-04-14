---
title: Linux & Bash
type: entity
tags: [linux, bash, shell, scripting, devops]
sources: [linux-notes]
created: 2026-04-14
updated: 2026-04-14
---

# Linux & Bash

See [[topics/sdlc]], [[entities/docker]] (Linux containers), [[entities/kubernetes]].

---

## Linux Basics

**Package managers:** `apt` (Debian/Ubuntu .deb), `yum` (RHEL/CentOS .rpm)

**File system layout:**
- `/` — root
- `/bin` — system binaries
- `/usr` — user programs
- `/home` — personal files
- `/boot` — boot files
- `/media` — removable media
- `~` — home dir, `.` — current dir, `..` — parent dir

**Kernel** — core OS component managing memory, processes, security, hardware interaction.

---

## Shell & Variables

```bash
GREETING="Hello"          # no spaces around =
echo $GREETING
unset GREETING
export GREETING           # make it an env variable
env | grep "GREET"        # check env vars

set                       # list all env variables
```

---

## I/O Redirection

```bash
>    # redirect stdout to file (overwrite)
>>   # append stdout to file
2>   # redirect stderr to file
2>>  # append stderr
<    # redirect file to stdin
|    # pipe: output of cmd1 → input of cmd2
ls | sort -r              # reverse-sorted directory listing

HERE=$(pwd)               # capture command output to variable
```

---

## Control Flow & Scripting

```bash
#!/bin/bash               # shebang

# Arithmetic
result=$((5 + 3))

# Conditionals
if [ $# -gt 0 ] && [ "$1" == "hello" ]; then
    echo "hi"
fi

# Loops
for item in ${my_array[@]}; do echo $item; done
for i in {0..5}; do echo $i; done
for (( i=0; i<=$N; i++ )); do echo $i; done

# Arrays
my_array=(1 2 "three" "four")
declare -a empty_array
my_array+=("five")
echo ${my_array[0]}        # index
echo ${my_array[@]}        # all elements
```

---

## Useful Commands

```bash
ls -l                      # long listing with permissions
ls file_2021-06-??.json    # wildcard glob
cat file | wc -l           # count lines
cut -d "," -f 1 file.csv   # cut CSV column 1
paste -d "," file1 file2   # merge files column-wise
sudo cp file /usr/local/bin/
crontab -l                 # list cron jobs
crontab -e                 # edit cron jobs
```

---

## Cron

```bash
# Format: minute hour day-of-month month day-of-week command
0 0 * * * /usr/local/bin/backup.sh /home/project /home/project
```

---

## Example: CSV Processing Script

```bash
#!/bin/bash
csv="./data.csv"
arr1=($(cut -d "," -f 1 $csv))
arr2=($(cut -d "," -f 2 $csv))
n=$(cat $csv | wc -l)

col_3=("column_3")
for (( i=1; i<$n; i++ )); do
    col_3[$i]=$((arr2[$i] - arr1[$i]))
done

touch report.csv
paste -d "," $csv <(printf '%s\n' "${col_3[@]}") > report.csv
```

---

---

## System & Process Commands

| Command | Description |
|---------|-------------|
| `uname -s -r` | OS name and version |
| `uname -v` | Detailed OS info |
| `ps -e` | List all running processes |
| `top -n 3` | Top 3 running tasks by resource usage |
| `df -h` | Mounted file systems (human-readable) |
| `df -h ~` | Disk usage of home drive |
| `date "+%Y-%m-%d"` | Current date formatted |
| `date -r file` | Last modification time of file |
| `hostname` | Print hostname |
| `hostname -i` | Print host IP addresses |

**Date format codes:** `%d` day, `%h` abbreviated month, `%m` month, `%Y` year, `%T` HH:MM:SS, `%H` hour.

---

## File & Directory Commands

| Command | Description |
|---------|-------------|
| `cp -r src dest` | Copy files recursively |
| `mv src dest` | Move/rename file |
| `rmdir dir` | Remove empty directory |
| `find . -name "a.txt"` | Find file by name |
| `find . -iname "a.txt"` | Case-insensitive find |
| `wc -l file` | Count lines in file |
| `chmod +x file` | Add execute permission |
| `chmod u+r,g-w file` | Grant user read, revoke group write |

**`chmod` notation:**
- Subjects: `u` (user), `g` (group), `o` (others)
- Permissions: `r` (read), `w` (write), `x` (execute)
- Ops: `+` (grant), `-` (revoke)

**`ls` flags:** `-a` all (hidden), `-d` dirs only, `-h` human sizes, `-l` long, `-S` by size, `-t` by time, `-r` reverse sort.

---

## Text Processing

| Command | Description |
|---------|-------------|
| `grep "pattern" file` | Lines matching pattern |
| `grep -i "pattern"` | Case-insensitive |
| `grep -n "pattern"` | Include line numbers |
| `grep -c "pattern"` | Count matching lines |
| `grep -v "pattern"` | Lines NOT matching |
| `grep -w "word"` | Match whole words only |
| `cut -d "," -f 2 file` | Cut CSV column 2 |
| `paste -d "," f1 f2` | Merge files with comma delimiter |

---

## Archive & Compression

```bash
tar -czf archive.tar.gz directory/    # create compressed archive
tar -xzf archive.tar.gz               # extract compressed archive
tar -cf archive.tar files/            # create uncompressed archive
tar -xf archive.tar                   # extract uncompressed
zip -r archive.zip directory/         # zip directory recursively
unzip archive.zip                     # extract zip
```

---

## Networking Commands

| Command | Description |
|---------|-------------|
| `ping url` | Send ICMP packets, check connectivity |
| `ifconfig` | Display/configure network interfaces |
| `ip a` | Display all network interface info |
| `ip addr show eth0` | Show specific interface config |
| `curl -o file url` | Download URL to file |
| `wget url` | Download file from URL |
| `curl -X GET -H "Accept: application/json" url` | HTTP GET with header |

---

> [!gap] No notes on: `awk`, `sed`, `ssh` tunneling, `systemctl`/`journalctl`, `netstat`/`ss`, or `iptables` firewall rules.
