---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 6 - Linux OS Deployment"
source: "SYSA1000 - Linux Deploy - Installing Ubuntu and First Boot Configuration.pptx"
tags: [SYSA1000, linux, ubuntu, terminal, apt]
---
# Installing Ubuntu and First Boot Configuration
Back to [[SYSA1000]] · Prev: [[Linux Distributions and the Ubuntu Installer]]

## Why a terminal?
* Text in, text out - output can be read, saved, searched, compared
* Works with no screen, over a network, or in a script
* GUI tools change between releases; the commands underneath rarely do

## Reading the prompt
```
user@hostname:~$
```
| Part | Meaning | Command |
| --- | --- | --- |
| `user` | Who you are | `whoami` |
| `hostname` | Machine name | `hostname` |
| `~` | Where you are (`~` = home) | `pwd` |
| `$` / `#` | Ordinary user / **root** | |

## sudo
* "superuser do" / "substitute user do" - both right
* Ubuntu has **no root login**; the first account runs single commands as root with `sudo`
* Asks for **your own** password (shows nothing as you type); remembered **15 minutes** per terminal
* Changing the system needs sudo; only reading it doesn't

## Package managers
* **Package** = program + what it needs, one file with a name and version
* **Dependency** = another package it needs first
* The package manager installs/removes/updates, resolves dependencies, fetches from **repositories**, **checks signatures**, tracks what's installed

### apt (Advanced Package Tool)
```bash
sudo apt update            # refresh the list of what repos offer - installs nothing
sudo apt upgrade           # install newer versions of installed packages
sudo apt install htop
sudo apt remove htop
apt list --installed
```
* "All packages are up to date" when done; **phased updates** may show as *kept back* - normal

### snap
* Some apps (e.g. **Firefox**) are **snaps** - dependencies bundled inside
* `snapd` checks for updates **4×/day** on its own
```bash
sudo snap refresh          # "All snaps up to date"
snap list
```
> [!IMPORTANT]
> apt and snap don't see each other - "fully up to date" means **both**

## cat, grep and pipes
```bash
cat /etc/hostname                         # machine's name
cat /etc/os-release                       # release details
less /var/log/syslog                      # long files (q to quit)
grep AutomaticLogin /etc/gdm3/custom.conf # only matching lines
grep -i -n error file.txt                 # -i ignore case, -n line numbers, -v invert
cat /etc/gdm3/custom.conf | grep AutomaticLogin
lsblk -f | grep -v loop                   # drop loop devices - where pipes shine
```
* `cat` = con**cat**enate (join files end to end and print)
* `grep` = from ed's `g/re/p` - **g**lobal **r**egular **e**xpression **p**rint
* `|` (pipe) sends one command's output into the next - commands are built to be joined

## Getting help
```bash
grep --help
man grep         # q to leave
man -k network   # search manuals by keyword
```
* Man sections: **1** user commands, **5** file formats, **8** admin commands

## Reading the machine
```bash
lsb_release -a        # distro + release
nproc                 # CPU cores available
free -h               # memory (total < what the VM was given - kernel reserves some)
lsblk -f /dev/sda     # partitions, FS, mount points
timedatectl           # time zone + clock sync status
ip -br addr           # interfaces, state, addresses - one line each
ping -c 4 dns.google  # 4 echo requests (Linux ping runs forever without -c)
```
* In config files, a line starting with `#` is a **comment** - not in effect

## Snapshot
* Take a snapshot of the **updated** install and verify it restores (see [[Virtual Machine Operations#Snapshots]])

## Exercise - Secure Boot and Disk Encryption on Ubuntu Desktop (not marked, ~90 min)
> [!CAUTION]
> Use a **separate scratch VM**, never your assignment machine (it must stay unencrypted for Modules 7-8). **Write both passwords down** - a forgotten VMware encryption password makes the VM unopenable, no reset.

### Terms
| Term | Meaning |
| --- | --- |
| **Secure Boot** | Firmware checks the boot loader is signed by a trusted key. Ubuntu's **shim** is signed with a Microsoft key nearly every firmware trusts → works with no extra effort |
| **TPM / PCRs** | Chip that keeps secrets and records a fingerprint of each boot stage into **PCRs**. **PCR 7** = Secure Boot configuration (on/off, keys, revocation lists) |
| **Hardware-backed encryption** | Ubuntu's TPM-backed FDE - disk key **sealed** to the PCRs, unlocks itself at boot; boot config changes → recovery key needed |
| **Encrypt with a passphrase** | Classic **LUKS** - type a passphrase every boot, no TPM involved |
| **Virtual TPM** | Software, its secrets are files on your laptop → VMware requires the VM to be **encrypted** before adding one |

### Steps
1. **Build** `Scratch - Secure Boot` like the A6 VM (UEFI). **Options → Access Control → Encrypt** (only the files needed for a TPM), then **Hardware → Add → Trusted Platform Module**
2. **Observe:** Firmware type greyed out (can't change with a TPM) and **Enable secure boot greyed out** - that's a **Workstation policy for the Ubuntu 64-bit guest profile**, not a firmware or Ubuntu limit (a Windows 11 profile shows the box)
3. **Force Secure Boot on:** VM off → *Open VM directory* → edit the `.vmx` in Notepad, keep `guestOS = "ubuntu-64"` (a Windows profile = black screen), add:
```
uefi.secureBoot.enabled = "TRUE"
```
4. **Install** with **Use hardware-backed encryption** → VM warning (less secure - the vTPM is just files) → installer refuses:
```
PCR_UNUSABLE
error with secure boot policy (PCR7) measurements: generating secure boot
profiles for systems with timestamp revocation (dbt) support is currently not supported
```
   * To seal to PCR 7 the installer must **predict** PCR 7 on every future boot; VMware's firmware has a **dbt** (revoked timestamps) database and Ubuntu's installer can't predict PCR 7 with one yet → it refuses rather than seal to a value it can't promise. Same error on physical laptops with dbt - an **Ubuntu installer limitation**, not VMware's
5. **Back → Encrypt with a passphrase**, hostname `scratch-secureboot`, install. Passphrase prompt at every boot = the trade-off hardware-backed FDE removes
```bash
mokutil --sb-state                                  # SecureBoot enabled
lsblk -f /dev/sda                                   # crypto_LUKS partition, ext4 / inside it
test -d /sys/firmware/efi && echo UEFI || echo BIOS # UEFI
```
6. **Test:** shut down, open Settings, change nothing, **OK**, boot, `mokutil --sb-state` again - did Workstation drop the `.vmx` line?

> [!IMPORTANT]
> Don't write "Linux doesn't support Secure Boot" (it does) or "the TPM is broken" (it isn't). Finding 1 is about **prediction** (PCR 7 couldn't be predicted). Finding 2 is about **trust**: a virtual TPM is only as strong as the password on the files holding it.

* Clean up: delete the scratch VM; check the assignment VM still boots without a passphrase and its firmware type is still changeable (no TPM)
