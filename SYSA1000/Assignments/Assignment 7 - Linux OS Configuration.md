---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 7 - Linux OS Configuration"
type: assignment
tags: [SYSA1000, assignment, linux, ubuntu, permissions, netplan, ssh]
---
# Assignment 7 - Linux OS Configuration
Back to [[SYSA1000]]

> [!NOTE]
> **Objective**
> Configure Ubuntu from the terminal - hostname, files/folders, accounts and groups, shared-folder permissions, a piece of server software (ssh) and a static address - and prove each change from the machine's own output.

**Prereqs:** [[Linux File System and Terminal Navigation]], [[Users, Groups, and Hostnames]], [[File and Directory Permissions]], [[Linux Network Addressing and Name Resolution]], [[Assignment 6 - Linux OS Deployment|A6]] (same VM)

## Submission
* Own Word doc `SYSA1000 - Assignment 7 - Linux OS Configuration - Your Name.docx`, title page, **descriptive heading per part** (4 marks)
* Screenshots cropped to commands + output **with the prompt in front**; `clear` first. **Pasted text isn't marked**
* After Part 1, every screenshot shows your **new hostname** in the prompt - that's how it's known to be yours

## Part 1 - Hostname
New name = **NAIT login - section - last 4 of ID**, lowercase, e.g. `jlee42-a05-1234`
```bash
hostnamectl                                   # Static hostname: sysa1000-1234
sudo hostnamectl set-hostname jlee42-a05-1234 # prints nothing; prompt still old
getent hosts sysa1000-1234                    # still answers 127.0.1.1 (from /etc/hosts!)
getent hosts jlee42-a05-1234                  # answers fe80:: (system worked it out itself)
```
**Before** screenshot → `sudo nano /etc/hosts`, change the name on the **127.0.1.1** line only → **new terminal**:
```bash
hostnamectl; cat /etc/hosts
getent hosts sysa1000-1234                    # nothing - old name gone
getent hosts jlee42-a05-1234                  # 127.0.1.1 from the file
```
**After** screenshot (still old/fe80 → wait a few seconds and rerun)

## Part 2 - Files and navigation
```bash
sudo apt install tree                         # Install screenshot ("Installing: 1")
cd ~
mkdir part2
mkdir part2/folder1 part2/folder2
touch part2/folder1/empty-1234.txt
echo "This file belongs to 1234" > part2/folder2/note-1234.txt
cat part2/folder2/note-1234.txt
tree part2                                    # 3 directories, 2 files  -> Build screenshot
cp part2/folder1/empty-1234.txt part2/folder2/
mv part2/folder2/note-1234.txt part2/folder1/
rm part2/folder2/empty-1234.txt
tree part2                                    # folder1 has both, folder2 empty: 3 dirs, 2 files
rm -r part2/folder1
tree part2                                    # 2 directories, 0 files  -> Change screenshot
```

## Part 3 - Users, groups, ssh
```bash
sudo adduser jlee42                           # 2nd account (standard user, no sudo); Enter through details, Y
sudo groupadd sysa1000-a05
sudo usermod -aG sysa1000-a05 jlee42
sudo usermod -aG sysa1000-a05 jordan-lee      # your own account
id jordan-lee                                 # includes sudo + section group
id jlee42                                     # users + section group, NOT sudo   -> Accounts screenshot
sudo apt install ssh                          # ssh + 4 deps: ncurses-term, openssh-server,
                                              # openssh-sftp-server, ssh-import-id = "Installing: 5"
sudo systemctl enable ssh --now               # "Created symlink" (perl: warning lines are harmless)
systemctl status ssh                          # Loaded: ...enabled  Active: active (running)  (q)
ip -br addr                                   # note the address   -> Service screenshot
```
* The server itself (`openssh-server`) arrives as a **dependency** of `ssh`

From **PowerShell on the laptop** (Remote Session screenshot, keep it open):
```powershell
hostname; whoami
ssh jlee42@192.168.202.130     # "yes" to the host key, then jlee42's password
whoami; hostname               # now jlee42 / jlee42-a05-1234
```

## Part 4 - Shared folders and permissions
```bash
sudo mkdir -p /srv/1234/jordan-public /srv/1234/lee-private   # firstname-public, lastname-private
sudo chown jordan-lee /srv/1234/jordan-public /srv/1234/lee-private
sudo chgrp sysa1000-a05 /srv/1234/jordan-public /srv/1234/lee-private
chmod u=rwx,g=rwx,o=rx /srv/1234/jordan-public               # you own them now - no sudo
chmod u=rwx,g=rx,o= /srv/1234/lee-private
stat -c "%A %a %n" /srv/1234/jordan-public /srv/1234/lee-private
chmod 775 /srv/1234/jordan-public
chmod 750 /srv/1234/lee-private
stat -c "%A %a %n" /srv/1234/jordan-public /srv/1234/lee-private
# drwxrwxr-x 775 ...jordan-public / drwxr-x--- 750 ...lee-private   -> Permissions screenshot
```
* Under the screenshot, show the conversion: `rwx = 4+2+1 = 7`, `r-x = 4+0+1 = 5`, `--- = 0`

```bash
echo "Private file of 1234" > /srv/1234/lee-private/private-1234.txt
```
In the **ssh session as jlee42** (Second Account screenshot):
| Command | Result | Why |
| --- | --- | --- |
| `echo ... > /srv/1234/jordan-public/from-jlee42.txt` | Works | Group has **w** |
| `ls -l /srv/1234/jordan-public` | File owned by jlee42 | |
| `cat /srv/1234/lee-private/private-1234.txt` | Prints text | Group has **r-x** |
| `echo ... > /srv/1234/lee-private/from-jlee42.txt` | **Permission denied** | Group has no **w** |

Then (Ownership screenshot):
```bash
sudo chown jlee42 /srv/1234/lee-private    # Ubuntu terminal
ls -ld /srv/1234/lee-private               # same perms, new owner
# ssh session: rerun the refused echo -> works; ls -l shows both files
```
> [!IMPORTANT]
> Nothing about the permissions changed - only the **owner** did, and the owner set has **w**.

## Part 5 - Static address
1. **DHCP Range** screenshot - Virtual Network Editor → VMnet8 → DHCP Settings
2. Address = `192.168.202.` + **last two digits of ID** (`00-09` → change first 0 to 1, so `07` → `17`)
3. `ip -br addr` + `resolvectl status` → **Before** screenshot
4. `sudo nano /etc/netplan/99-1234.yaml` (15 lines, **spaces only**, 2 per level):
```yaml
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.202.34/24
      routes:
        - to: default
          via: 192.168.202.2
      nameservers:
        addresses:
          - 192.168.202.2
```
5. Static File screenshot:
```bash
sudo chmod 600 /etc/netplan/99-1234.yaml
sudo cat /etc/netplan/99-1234.yaml
sudo netplan try          # Enter -> "Configuration accepted"
```
   * systemd-networkd "Falling back..." lines = not errors · line/column error = spacing · "too open" = missed chmod
6. **After:** `ip -br addr` (only the static address - two addresses = filename doesn't start with 99) + `resolvectl status` (DNS 192.168.202.2)
7. **Tests** (in order):

| Test | Good result | Proves |
| --- | --- | --- |
| `ping -c 4 192.168.202.2` | 4 received | Address works as far as the gateway |
| `ping -c 4 8.8.8.8` | 4 received | Gateway passes traffic to the Internet |
| `ping -c 4 dns.google` | 4 received | Name resolved, then reached |
| `resolvectl query nait.ca` | `nait.ca: <address>` | Name resolution without ping |

8. **Laptop** screenshot - PowerShell: `hostname`, `whoami`, `ping 192.168.202.34`
9. **Automatic Again** screenshot:
```bash
sudo rm /etc/netplan/99-1234.yaml
sudo netplan apply
ip -br addr        # back inside the DHCP range
ls /etc/netplan    # 99 file gone
```
* Leave it on DHCP - Assignment 8 (troubleshooting) needs a working network to start from
