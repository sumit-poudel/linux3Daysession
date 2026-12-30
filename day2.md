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
