# Linux Basics, Hands On

Type every command yourself. Examples assume Ubuntu unless noted. Lines starting with `#` are comments.

---

# 1. File System

Linux has one tree, starting at `/`. There are no drive letters.

## /home/{user}

Your own space: documents, downloads, config. The shortcut is `~`.

```bash
echo $HOME          # /home/yourname
ls -a ~             # names starting with . are hidden config files
```

## /

The root of everything. (`/root` is different: it is the admin's home.)

```bash
ls /
```

## /bin and /usr/bin

Where programs live. On most modern distros `/bin` is just a link to `/usr/bin`.

```bash
ls -l /bin
which ls            # where is the ls program?
ls /usr/bin | wc -l # how many programs do you have?
```

## /etc

System-wide configuration, mostly plain text.

```bash
cat /etc/os-release   # which distro is this?
cat /etc/hostname
```

## /mnt

A place to manually mount disks. USB drives usually appear in `/media` or `/run/media` instead.

```bash
ls /mnt
lsblk                 # list disks and where they are mounted
```

## /var

Data that changes: logs, caches, databases.

```bash
ls /var/log
du -sh /var/cache 2>/dev/null
```

## /dev

Devices show up as files.

```bash
ls /dev
echo "gone forever" > /dev/null   # the black hole
head -c 16 /dev/urandom | base64  # random data
```

## /proc

A live view of the kernel and running processes. It is not stored on disk.

```bash
cat /proc/cpuinfo | head
cat /proc/meminfo | head -3
cat /proc/uptime
```

## /boot

The kernel and bootloader files. Look, don't touch.

```bash
ls -lh /boot
uname -r              # running kernel version
```

---

# 2. Command Line

## The Shell

The program that reads your commands and runs them. Common ones: `bash`, `zsh`, `fish`.

```bash
echo $SHELL           # your default shell
ls -l /tmp            # command  options  arguments
```

Keys: `Tab` completes, `Up` repeats, `Ctrl+C` stops, `Ctrl+L` clears.

## pwd

Print working directory: where am I?

```bash
pwd
```

## cd

Change directory.

```bash
cd /etc       # absolute path, starts with /
cd ..         # up one level
cd            # go home
cd -          # go back to the previous folder
```

## ls

List files.

```bash
ls
ls -l         # details
ls -a         # include hidden
ls -lh /var/log
```

## touch

Create an empty file, or update its timestamp.

```bash
mkdir -p ~/lab && cd ~/lab
touch a.txt b.txt
```

## file

Tells what a file really is. Extensions can lie.

```bash
file a.txt /usr/bin/ls /etc
cp /etc/os-release photo.jpg
file photo.jpg        # it is text, not a picture
```

## cat / bat

Print a file. `bat` adds colours and line numbers.

```bash
cat /etc/os-release
cat -n /etc/os-release
sudo apt install bat
batcat /etc/os-release   # Ubuntu calls it batcat, Arch calls it bat
```

## less

Read long files one screen at a time.

```bash
less /etc/services
```

`Space` next page, `/word` search, `n` next match, `q` quit.

## history

```bash
history
history | tail -5
!!            # run the last command again
```

`Ctrl+R` searches old commands.

## cp

```bash
echo "hello" > a.txt
cp a.txt copy.txt
mkdir backup
cp a.txt backup/
cp -r backup backup2    # -r for folders
```

## mv

Move and rename are the same command.

```bash
mv copy.txt renamed.txt
mv renamed.txt backup/
```

## mkdir

```bash
mkdir projects
mkdir -p projects/go/hello   # -p creates the parents too
```

## rm

There is no recycle bin. Check with `ls` first.

```bash
rm a.txt
rm -i b.txt       # ask before deleting
rm -r backup2     # delete a folder
```

## man

The manual, built in.

```bash
man ls            # q to quit
ls --help
man -k copy       # search manuals by keyword
```

## find

```bash
find ~/lab -name "*.txt"
find ~/lab -type d                      # folders only
find /var/log -size +1M 2>/dev/null     # bigger than 1 MB
find ~/lab -mmin -10                    # changed in last 10 minutes
```

**Try it:** make `~/lab/music/rock`, put 3 files in it, rename one, delete one, then list what is left with `find`.

---
