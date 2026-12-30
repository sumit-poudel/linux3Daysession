# Editors, Services, Logs and Networking

---

# 1. Terminal Editor

Servers usually have no graphical editor, so you edit inside the terminal.

## nano

The easy one. The shortcuts are shown at the bottom, and `^` means `Ctrl`.

```bash
nano notes.txt
```

| Keys | Action |
| --- | --- |
| `Ctrl+O`, then `Enter` | save |
| `Ctrl+X` | exit |
| `Ctrl+W` | search |
| `Ctrl+K` | cut line |
| `Ctrl+U` | paste |

## vim (termEditor gifted by the GODS!)

```bash
sudo apt install vim
vim notes.txt
```

Vim has **modes**. This is what confuses everyone at first.

- **Normal** (you start here): keys are commands.
- **Insert** (press `i`): keys type text. `Esc` goes back.
- **Command** (press `:`): save, quit, replace.

| Keys | Action |
| --- | --- |
| `:w` | save |
| `:q` | quit |
| `:wq` | save and quit |
| `:q!` | quit without saving |
| `h j k l` | left, down, up, right |
| `dd` | delete (cut) line |
| `yy` | copy line |
| `p` | paste |
| `u` | undo |
| `Ctrl+R` | redo |
| `/word` then `n` | search, next match |
| `gg` / `G` | top / bottom |
| `:%s/old/new/g` | replace everywhere |

**Practice:** run `vimtutor`. It takes about 30 minutes.

**Try it:** write 5 lines, copy the first to the bottom (`gg yy G p`), then save and quit.

---

# 2. Services

A service is a program that runs in the background. `systemd` manages them, and `systemctl` is how you talk to it.

We will practise on a web server:

```bash
sudo apt update && sudo apt install nginx curl
```

## systemctl status

Is it running? Why not?

```bash
systemctl status nginx              # q to quit
systemctl --failed                  # everything that is broken
systemctl list-units --type=service
```

Look for `Active: active (running)` and the last log lines at the bottom.

## systemctl enable / disable

Controls whether it starts **at boot**.

```bash
sudo systemctl enable nginx
sudo systemctl disable nginx
systemctl is-enabled nginx
sudo systemctl enable --now nginx   # enable and start together
```

## systemctl start / stop

Controls it **right now**.

```bash
sudo systemctl stop nginx
curl http://localhost               # fails
sudo systemctl start nginx
curl http://localhost               # works again
sudo systemctl restart nginx        # stop, then start
sudo systemctl reload nginx         # reread config without stopping
```

---

# 3. Logs

When something breaks, read the logs before guessing.

## journalctl

Reads the logs collected by systemd.

```bash
sudo journalctl -u nginx              # one service
sudo journalctl -u nginx -n 20        # last 20 lines
sudo journalctl -u nginx -f           # follow live
sudo journalctl -b                    # since this boot
sudo journalctl -p err -b             # only errors
sudo journalctl --since "10 min ago"
```

## dmesg

Messages from the kernel: hardware, drivers, USB, disks.

```bash
sudo dmesg | tail -20
sudo dmesg -T              # readable times
sudo dmesg -w              # watch live, then plug in a USB drive
sudo dmesg | grep -i usb
```

---

# 4. Networking

## ifconfig

The old tool for showing network interfaces. It is not installed by default on many distros.

```bash
sudo apt install net-tools
ifconfig
```

The modern replacement is `ip`. Learn this one:

```bash
ip a                  # interfaces and IP addresses
ip r                  # routes, "default via" is your router
ping -c 4 1.1.1.1     # is the internet reachable?
ping -c 4 google.com  # does DNS work?
ss -tlnp              # which ports are listening
```

`lo` is your own machine (`127.0.0.1`). Names like `eth0` or `enp3s0` are wired, `wlan0` or `wlp2s0` are Wi-Fi.

## NetworkManager

The service that manages connections on most desktops. Control it with `nmcli` or the menu-based `nmtui`.

```bash
systemctl status NetworkManager
nmcli device status
nmcli connection show
nmcli device wifi list
nmcli device wifi connect "WIFI_NAME" --ask   # asks for the password
nmtui
```

Ubuntu Server and WSL usually don't use NetworkManager, so these may not work there.

---
