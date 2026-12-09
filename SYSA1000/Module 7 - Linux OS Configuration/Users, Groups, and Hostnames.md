---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 7 - Linux OS Configuration"
source: "SYSA1000 - Linux Config - Users, Groups, and Hostnames.pptx"
tags: [SYSA1000, linux, ubuntu, users, groups, hostname, systemctl, cron, ssh]
---
# Users, Groups, and Hostnames
Back to [[SYSA1000]] · Prev: [[Linux File System and Terminal Navigation]] · Next: [[File and Directory Permissions]]

## Hostname
* The machine's name, on **one line** in `/etc/hostname`
* Lowercase letters, digits, hyphens, ≤ 64 chars, **no dots** - e.g. `jlee42-a05-1234`
* Shows in the prompt after the `@`: `jordan-lee@jlee42-a05-1234`
* systemd keeps three: **static** (the one you set, `/etc/hostname`), **pretty** (display only, may have spaces, `/etc/machine-info`), **transient** (fallback from the network)

```bash
hostnamectl                                # status: name + OS, kernel, hardware
hostnamectl --static                       # just the static name
sudo hostnamectl set-hostname jlee42-a05-1234
```
* `set-hostname` changes `/etc/hostname` but **not** `/etc/hosts`
* An already-open terminal keeps the old name in its prompt - open a new one

### /etc/hosts and the 127.0.1.1 line
* One line per address: `IP  name  aliases`
* Ubuntu puts the machine's own name on a **`127.0.1.1`** line (a loopback address - lookups of its own name never leave the machine)
* After a rename, **fix the 127.0.1.1 line by hand** (`sudo nano /etc/hosts`)
* `getent hosts <name>` looks a name up the way every program does (old answers can linger a few seconds - systemd-resolved caches)

### nano
* `sudo nano /etc/hosts` - bottom two lines list commands; `^` = **Ctrl**
* **Ctrl+O, Enter** = save · **Ctrl+X** = exit
* You'll also meet `vi`/`vim` (on nearly every system) and `emacs` - pick what you're comfortable with

## Users are numbers (UID)
* Every account has a **UID**; files record their owner as a **number**, the name is just a label for people
* `/etc/passwd` - one line per account, **7 colon-separated fields**:
```
jlee42:x:1001:1001:Jordan Lee,,,:/home/jlee42:/bin/bash
name  :pw:UID :GID :comment (GECOS):home      :shell
```
* `root` = **UID 0** · first human account = **UID 1000**
* `x` in the password field → the hash is in **`/etc/shadow`** (root-only)

## Groups (GID)
* `/etc/group` - one line per group, 4 fields: `name:password:GID:members`
* Each account has **one primary group** (the GID in `/etc/passwd`) + any number of **supplementary** groups
* On Ubuntu each new account gets **its own group** with the same name
* Membership of the **`sudo`** group is what lets an account use `sudo`

## Windows comparison
| | Windows | Linux |
| --- | --- | --- |
| Account ID | **SID** (`S-1-5-21-...-1001`) | **UID** |
| Group ID | SID | **GID** |
| See yours | `whoami /user` | `id` |
| Reuse | A SID is **never** reused | A freed UID **can** be given to a new account |
* On both, people use the **name** and the system checks the **number**

## Managing accounts
```bash
sudo adduser jlee42                     # account + home + own group; asks password twice + details (Enter to skip)
sudo groupadd sysa1000-a05              # new empty group (letters, digits, _ -, ≤ 32 chars)
sudo usermod -aG sysa1000-a05 jlee42    # ADD to a supplementary group
sudo usermod -rG sysa1000-a05 jlee42    # remove from that group
id jlee42                               # uid=1001(jlee42) gid=1001(jlee42) groups=1001(jlee42),100(users),1002(sysa1000-a05)
```
* `adduser` copies `/etc/skel` into the new home and also adds the account to the **`users`** group
* `adduser` = Debian/Ubuntu friendly tool · `useradd` = low-level, every distro

> [!CAUTION]
> `usermod -G group user` **without `-a`** replaces the list - it takes the account **out of every group you didn't name** (including `sudo`).

> [!WARNING]
> `id` with **no name** shows the groups set **when you signed in** - a new group won't appear until you sign out and back in (same as Windows). `id <name>` shows the change at once. Still old after a new sign-in → restart.

## Services (systemctl)
* A **service/daemon** = background program that **systemd** manages (a `.service` **unit**)
```bash
sudo systemctl start ssh          # now
sudo systemctl enable ssh         # at every boot
sudo systemctl enable ssh --now   # both
systemctl status ssh              # enabled? running? (q to leave)
```

## cron (scheduled commands)
* `cron` daemon wakes **every minute** and runs due jobs; each user has a **crontab**
```bash
crontab -l               # list yours
crontab -e               # edit yours
systemctl status cron
```
```
.---------------- minute (0 - 59)
|  .------------- hour (0 - 23)
|  |  .---------- day of month (1 - 31)
|  |  |  .------- month (1 - 12)
|  |  |  |  .---- day of week (0 - 7, 0 and 7 = Sunday)
|  |  |  |  |
*  *  *  *  *  command to run

15 6 * * 1-5  /home/jlee42/report.sh    # 6:15 am, Monday-Friday
```
* `*` = every value · `1-5` = range

## ssh
* Encrypted terminal on another machine (see [[SSH]] in NETW1111)
```bash
sudo apt install ssh             # client + server on Ubuntu
ssh jlee42@192.168.202.130
```
* First connection shows the host key fingerprint and asks before trusting it
* Windows 11 / Windows Server already have the ssh **client**
