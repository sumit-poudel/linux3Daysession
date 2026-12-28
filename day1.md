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

# 3. Text-Fu

Make a practice file first:

```bash
cd ~/lab
printf "banana\napple\ncherry\napple\nmango\n" > fruits.txt
```

## stdout

Normal output. It goes to the screen unless you redirect it.

```bash
echo "hi" > out.txt     # overwrite
echo "again" >> out.txt # append
```

## stdin

Input a program reads.

```bash
sort < fruits.txt
cat                     # type something, then Ctrl+D
```

## stderr

A separate stream for errors.

```bash
ls /nope > out.txt      # error still shows on screen
ls /nope 2> err.txt     # now it goes to the file
ls /nope /etc > all.txt 2>&1   # both
```

## pipe and tee

A pipe `|` sends one program's output into the next. `tee` saves a copy while passing it on.

```bash
cat fruits.txt | sort | uniq -c
ls /etc | tee list.txt | wc -l
echo "127.0.0.1 mysite.test" | sudo tee -a /etc/hosts   # write a root file
```

## env

Environment variables are settings passed to programs.

```bash
env | head
echo $USER
echo $PATH                  # where the shell looks for programs
export GREETING="namaste"
bash -c 'echo $GREETING'    # child processes can see it
```

## head

```bash
head -n 3 fruits.txt
```

## tail

```bash
tail -n 2 fruits.txt
tail -f /var/log/syslog     # follow live, Ctrl+C to stop
```

No `syslog` on your system? Use `journalctl -f`.

## sort

```bash
sort fruits.txt
sort -r fruits.txt          # reverse
sort -u fruits.txt          # unique only
printf "10\n2\n33\n" | sort -n   # numeric
```

## tr

Translate or delete characters. It only reads stdin.

```bash
tr 'a-z' 'A-Z' < fruits.txt
echo "a b c" | tr ' ' '\n'
echo "phone: 98-00" | tr -d '-'
```

## grep

Search text.

```bash
grep apple fruits.txt
grep -n apple fruits.txt    # with line numbers
grep -v apple fruits.txt    # everything except
grep -i APPLE fruits.txt    # ignore case
grep -r "PermitRoot" /etc/ssh 2>/dev/null
```

**Try it:** find the most repeated fruit using one line.

```bash
sort fruits.txt | uniq -c | sort -rn | head -1
```

---

# 4. Permissions

```
-rw-r--r--  1 sumit sumit 120 notes.txt
│└┬┘└┬┘└┬┘
│ │  │  └ others
│ │  └ group
│ └ owner
└ type (- file, d folder)
```

`r` = 4 (read), `w` = 2 (write), `x` = 1 (run, or enter a folder).

## umask

Decides which permissions are removed from new files.

```bash
umask                 # often 0022 or 0002
umask 077
touch private.txt
ls -l private.txt     # -rw-------
umask 022             # put it back
```

## chmod

Change permissions.

```bash
echo 'echo it works' > hi.sh
./hi.sh               # Permission denied
chmod +x hi.sh
./hi.sh               # it works
chmod 600 private.txt # only me: read and write
chmod 755 hi.sh       # me: all, others: read and run
```

## chown

Change the owner. Needs `sudo`.

```bash
sudo chown root:root private.txt
cat private.txt                    # Permission denied
sudo chown $USER:$USER private.txt
```

---

# 5. Processes

A process is a running program. Each has an ID, the PID.

## top / btop

```bash
top                   # q to quit
sudo apt install btop
btop
```

## ps

```bash
ps                    # this terminal
ps aux | head
ps aux | grep bash
```

## kill

```bash
sleep 500 &           # & runs it in the background
jobs -l               # shows the PID
kill 12345            # polite stop (replace with your PID)
kill -9 12345         # force, last resort
```

## /proc

Every process has a folder named after its PID.

```bash
echo $$                         # PID of your shell
ls /proc/$$
cat /proc/$$/status | head
ls -l /proc/$$/cwd              # its current folder
```

---

# 6. Packages

## tar and gzip

`tar` bundles many files into one. `gzip` compresses.

```bash
cd ~
tar -czvf lab.tar.gz lab/        # create
tar -tzf lab.tar.gz              # list contents
mkdir restore
tar -xzf lab.tar.gz -C restore   # extract
gzip -k lab/fruits.txt           # compress one file, keep original
```

c = create, x = extract, t = list, z = gzip, v = verbose, f = file name.

## Package dependencies

Programs need other libraries. The package manager installs them for you.

```bash
apt depends curl
ldd /usr/bin/ls        # libraries that ls uses
```

## rpm, dpkg, pacman

| Task | Ubuntu / Debian | Arch | Fedora |
| --- | --- | --- | --- |
| Refresh and upgrade | `sudo apt update && sudo apt upgrade` | `sudo pacman -Syu` | `sudo dnf upgrade` |
| Install | `sudo apt install tree` | `sudo pacman -S tree` | `sudo dnf install tree` |
| Remove | `sudo apt remove tree` | `sudo pacman -Rs tree` | `sudo dnf remove tree` |
| List installed | `dpkg -l` | `pacman -Q` | `rpm -qa` |
| Which package owns a file | `dpkg -S /usr/bin/ls` | `pacman -Qo /usr/bin/ls` | `rpm -qf /usr/bin/ls` |

`apt` and `dnf` are the friendly tools. `dpkg` and `rpm` are the lower level underneath them.

## Compile from source

For when there is no package. The classic steps are configure, make, install.

```bash
sudo apt install build-essential wget
cd /tmp
wget https://ftp.gnu.org/gnu/hello/hello-2.12.1.tar.gz
tar -xzf hello-2.12.1.tar.gz
cd hello-2.12.1
./configure --prefix=$HOME/.local   # check your system
make                                # build
make install                        # copy into ~/.local
~/.local/bin/hello
```

Read a project's README before building it, and only build code you trust.
