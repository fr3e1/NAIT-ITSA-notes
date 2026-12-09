---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 7 - Linux OS Configuration"
source: "SYSA1000 - Linux Config - Linux File System and Terminal Navigation.pptx"
tags: [SYSA1000, linux, ubuntu, filesystem, terminal, apt]
---
# Linux File System and Terminal Navigation
Back to [[SYSA1000]] · Prev: [[Installing Ubuntu and First Boot Configuration]] · Next: [[Users, Groups, and Hostnames]]

## One tree, no drive letters
* Every file lives in **one tree** starting at `/` (the **root directory**)
* Other disks and devices appear **inside** that tree (mounted on a directory), never as `D:`
* `/` separates path parts: `/home/student/notes.txt` (Windows: `C:\Temp\notes.txt`)
* Names are **case-sensitive** - `Notes.txt` ≠ `notes.txt`
* Layout comes from the **Filesystem Hierarchy Standard (FHS 3.0)** - same on every distro. `man hier` describes it

## Top-level directories
| Directory | Holds |
| --- | --- |
| `/home` | Each user's home (`/home/student`) - settings in hidden **dot files** |
| `/etc` | System **configuration** files (no programs) |
| `/var` | Files that change size - **logs** (`/var/log`) |
| `/tmp` | Temporary files - can be wiped any time, including at boot |
| `/usr` | Shared, read-only files; `/usr/bin` = most programs |
| `/bin`, `/sbin`, `/lib`, `/lib64` | On Ubuntu, **links into `/usr`** (usr-merge) |
| `/boot` | What the boot loader needs (kernel, initrd) |
| `/dev` | Device files |
| `/proc`, `/sys` | Live information from the kernel |
| `/root` | The root user's home (not `/home/root`) |
| `/opt` | Add-on software |
| `/media`, `/mnt` | Removable media / mounting by hand |

## Symbolic links
* A **symlink** is a tiny file that holds another path - opening it opens the target
* `ls -l` shows it with a leading **`l`** and an arrow: `bin -> usr/bin`
* `ln -s <target> <linkname>` makes one; `rm <link>` removes **only the link**
* Windows equivalent: `mklink`

## Mounting (what replaces a drive letter)
* **Mounting** attaches a disk's file system to a directory - the **mount point**
* While mounted, the directory's old contents are hidden; `umount` detaches it
* `findmnt` - what is mounted where · `lsblk` - disks and partitions

## Paths
| | Example | Meaning |
| --- | --- | --- |
| Absolute | `/home/student/docs/report.txt` | Starts with `/` - same from anywhere |
| Relative | `docs/report.txt` | From the current directory |
| `.` / `..` | `../shared` | This directory / the one above |
| `~` | `~/docs` | Your home - the shell expands it |

## Navigation and file commands
```bash
pwd                 # print working directory
cd /etc             # absolute
cd ..               # up one
cd                  # home
cd -                # back to the previous directory (prints it)
ls -la              # -a hidden files, -l long form
mkdir -p a/b/c      # -p makes missing parents
touch notes.txt     # empty file if it doesn't exist (really: update timestamps)
echo "hello" > f    # write (overwrites)
echo "more" >> f    # append
cat f
cp f f.bak          # copy - original stays
cp -r dir1 dir2     # directories need -r (recursive)
mv f newname        # move = rename
mv a b c dir/       # last name is a directory -> files go inside
rm f                # remove file
rm -r dir           # remove directory and everything in it
```
* **Tab** completes names
* `-i` makes `cp`/`mv`/`rm` ask first; `rm -f` never asks
* On Ubuntu 26.04 `ls`, `cp` etc. come from **uutils** (core utilities rewritten in Rust) - man pages read a little differently from older guides

> [!CAUTION]
> `rm` has **no undo and no recycle bin** - removed files don't show in the Files app's Trash. Take a VM snapshot before risky work.

## Installing software (apt)
* Ubuntu packages are **`.deb`** files; `apt` (Advanced Package Tool) sits on top of **`dpkg`** and adds downloading + dependency handling
```bash
sudo apt update             # refresh package lists from every repository
sudo apt install tree       # install
tree ~                      # draw a directory tree
sudo apt remove tree        # remove
apt show tree               # details + dependencies
apt list --installed
sudo apt autoremove         # remove dependencies nothing needs any more
```
* A **dependency** is another package a program needs. apt installs it and marks it **automatically installed**; the one you asked for is **manually installed**

## Repositories
* A **repository** = a server holding packages. apt only uses the ones listed in its sources files, and **checks signatures** before installing
* Ubuntu's own (since 24.04): `/etc/apt/sources.list.d/ubuntu.sources` (older: `/etc/apt/sources.list`)
* Each entry (deb822 format) has **Types, URIs, Suites, Components, Signed-By**
  * **Suite** = release name + pocket, e.g. `resolute-updates` (26.04 = *Resolute*)
  * **Components:** `main` + `restricted` (Canonical) · `universe` (community) · `multiverse`
* After editing a sources file → `sudo apt update`
* `http://` → `https://` encrypts the download (signature check works either way; some networks block plain http until you sign in → `Err:` lines)
* A **third-party repo** = one file in `/etc/apt/sources.list.d/` + its signing key, e.g. VS Code's `vscode.sources` with Microsoft's key in `Signed-By`

> [!WARNING]
> `apt-key` is **removed** in 26.04 - a guide that uses it is out of date.

## Exercise - Repositories on Ubuntu Desktop (not marked, ~45 min)
> [!TIP]
> Snapshot first (**VM → Snapshot → Take Snapshot**, name it *Before repositories*).

* **Stanza** = one entry in a `.sources` file (blank line between stanzas)
* **Pockets:** `resolute-security` (security fixes) · `resolute-updates` (other fixes) · `resolute-backports` (newer software, **no** security-support promise)

1. **Read** - `cat /etc/apt/sources.list.d/ubuntu.sources`; note each field, count the stanzas, check if the security suite uses a different address
2. **http → https** - `sudo nano` the file, change only the `URIs:` lines, `sudo apt update`. An `Err:` line = that server unreachable over https → change it back
3. **Add VS Code's repo by hand** (Microsoft's own steps):
```bash
sudo apt install wget gpg
wget -qO- https://packages.microsoft.com/keys/microsoft.asc | sudo gpg --dearmor -o /usr/share/keyrings/microsoft.gpg
sudo nano /etc/apt/sources.list.d/vscode.sources
```
```
Types: deb
URIs: https://packages.microsoft.com/repos/code
Suites: stable
Components: main
Architectures: amd64,arm64,armhf
Signed-By: /usr/share/keyrings/microsoft.gpg
```
```bash
sudo apt update          # should show a Hit:/Get: line for packages.microsoft.com
sudo apt install code    # ~300 MB
```
4. **Take it back out** - `sudo apt remove code`, check `ls /etc/apt/sources.list.d/` and `ls /usr/share/keyrings/`, `sudo rm` whatever is left, `sudo apt update` (Microsoft should be gone)
5. **Record:** stanza count, security vs backports, what Signed-By prevents, what https hides (contents) vs not (which server), why a per-repo `Signed-By` key beats one global trusted keyring (a key then only vouches for **its own** repo)
