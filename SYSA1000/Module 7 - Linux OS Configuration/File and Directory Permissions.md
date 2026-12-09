---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 7 - Linux OS Configuration"
source: "SYSA1000 - Linux Config - File and Directory Permissions.pptx"
tags: [SYSA1000, linux, ubuntu, permissions, chmod, chown]
---
# File and Directory Permissions
Back to [[SYSA1000]] · Prev: [[Users, Groups, and Hostnames]] · Next: [[Linux Network Addressing and Name Resolution]]

## The model
* Three permissions: **r**ead, **w**rite, e**x**ecute
* Kept three times: **owner (u)**, **group (g)**, **others (o)** = 9 bits
* Linux checks **one set only**: owner first → else group → else others (the owner doesn't fall through to the group's rights)

## Reading `ls -l`
```
drwxr-x---  2 jordan-lee sysa1000-a05 4096 Nov 25 10:12 lee-private
│└┬┘└┬┘└┬┘    owner      group
│ u  g  o
└ type: d = directory, - = file, l = symlink
```
* `ls -ld <dir>` shows the directory **itself**, not its contents

## File vs directory
| | On a file | On a directory |
| --- | --- | --- |
| **r** | Read it | **List** the names in it |
| **w** | Change it | **Create, rename, delete** files in it |
| **x** | Run it | **Enter / pass through** it (called *search*) |

> [!IMPORTANT]
> Deleting a file needs **write on its directory**, not on the file. And to reach any file you need **x on every directory** along the path.

## Octal
* **r = 4, w = 2, x = 1** - add them per class; three digits = owner, group, others

| Octal | Letters | Typical use |
| --- | --- | --- |
| 755 | `rwxr-xr-x` | Programs, public folders |
| 775 | `rwxrwxr-x` | Shared folder - group can write |
| 750 | `rwxr-x---` | Group can read, others shut out (Ubuntu home dirs) |
| 644 | `rw-r--r--` | File anyone can read |
| 600 | `rw-------` | Owner only (secrets, keys) |

## chmod
```bash
chmod u=rwx,g=rx,o= /srv/1234/lee-private   # letters - sets all three classes
chmod g+w file                               # letters - change one bit only
chmod 775 /srv/1234/jordan-public            # number - sets all 9 bits, clears the rest
chmod u+x script.sh
```
* **u** = owner (user), **g** = group, **o** = others, **a** = all
* `+` add · `-` remove · `=` set exactly (clears the rest of that class)
* Only the **owner** or **root** can change permissions

> [!WARNING]
> **o is others, not owner.** The owner is **u**.

## Execute and scripts
* `bash script.sh` - bash **reads** the file → only **r** needed
* `./script.sh` - Linux runs the file itself → needs **x**
* First line `#!/bin/bash` (the *shebang*) names the program that runs it

## stat - both notations at once
```bash
stat -c "%A %a %U %G %n" /srv/1234/*
# drwxrwxr-x 775 jordan-lee sysa1000-a05 /srv/1234/jordan-public
```
`%A` letters · `%a` octal · `%U` owner · `%G` group · `%n` name

## Ownership
```bash
sudo mkdir -p /srv/1234/jordan-public       # made by root -> root owns it
sudo chown jordan-lee /srv/1234/jordan-public
sudo chgrp sysa1000-a05 /srv/1234/jordan-public
sudo chown jordan-lee:sysa1000-a05 FOLDER   # both at once
```
* A new file is owned by whoever made it. Only **root** can give a file to another owner

## Sharing through a group
* Linux has **one owner** and **one group** per file (no list of extra users like a Windows ACL) → to share with several people, put them in a group and give the folder to it
* `sudo usermod -aG sysa1000-a05 jlee42` - counts from the next sign-in
* Ubuntu's **umask is 002** → new files are `-rw-rw-r--` (664), new dirs 775
* `chmod g+s FOLDER` (**setgid**) - new files inside take the **folder's group**

## Where shared folders go
* **`/srv`** = data this machine serves to others (FHS) → shared folders
* One user's own data → their **home directory**
* In practice shared folders turn up anywhere (Windows has no firm rule either)

## Test as another account
* **Root ignores permissions** - a test with `sudo` proves nothing
* Testing as the owner proves nothing about group/others
```bash
ssh jlee42@HOST                    # cleanest test - a real second sign-in
sudo -u jlee42 ls /srv/1234/lee-private
# ls: cannot open directory ...: Permission denied
```

## Files only the administrator should read
| File | Why |
| --- | --- |
| `/etc/shadow` | Password **hashes** - normal users must not read it |
| `~/.ssh/id_*` private key | ssh **ignores** a private key others can read |
| `/etc/netplan/*.yaml` | **600 root** - netplan warns if group/others can read (even 640) |
| `/home/<user>` | Ubuntu home dirs are **750** - other accounts can't enter |
