---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 8 - Linux OS Troubleshooting"
type: assignment
tags: [SYSA1000, assignment, troubleshooting, linux, ubuntu]
---
# Assignment 8 - Linux OS Troubleshooting
Back to [[SYSA1000]]

> [!NOTE]
> **Objective**
> Work a help desk ticket for **Norm Scully** (ITSA Police Services Precinct 99), whose Ubuntu laptop has several problems. Find each from the terminal, fix it **one change at a time**, and prove each fix with screenshots. Linux version of [[Assignment 5 - Windows OS Troubleshooting]].

**Prereqs:** all of Module 7 + [[Assignment 7 - Linux OS Configuration|A7]]

## Submission
* Own Word doc `SYSA1000 - Assignment 8 - Linux OS Troubleshooting - Your Name.docx`, title page, heading per part (**Hostname, Network, Updates, Time, Folder, Schedule, Least Privilege**) - 4 marks
* **Build the report as you go** - paste each screenshot when you take it
* Label screenshots (*Before 1*, *Clean Update*...) - optional, helps the marker
* Every screenshot: `clear` first, prompt + commands + output + the **empty prompt at the end**, plus your **identity line** (command/rules in the Instructions doc). Pasted text isn't marked

## Setup
* **SharePoint → Course Materials → SYSA1000 - Computer Fundamentals → `SYSA1000-A8-Norm.zip`** (zip password in the handout)
* Verify: `Get-FileHash SYSA1000-A8-Norm.zip` = `70B94D3BEDAC4219B10328A53EC671EEABA3675834DA4728100AD5883492988E`
* Zipped folder (not OVA) → extract → **File → Open** the `.vmx` → *I Moved It*
* Check the **Broken** snapshot exists and the adapter is **NAT (VMnet8)**

### Opening steps (every student, not marked)
Norm is a **standard user**, signs in automatically, and doesn't remember his password.
```bash
sudo true                          # as Norm: refused, no password asked
```
1. **Sign out** (not *Switch User*) → sign in as **Student** (password in the handout)
2. `history` - the help desk's record of how the laptop was set up. **Clues for several parts**
```bash
sudo passwd norm-scully            # BAD PASSWORD = warning only; "updated successfully"
sudo usermod -aG sudo norm-scully
```
3. Sign out → sign in as Norm → `sudo true` now asks for Norm's password and prints nothing
* Do **Parts 1-6 as Norm**. A restart auto-signs-in Norm - that's intended, not a fault

## Part 1 - Hostname
* **Records:** was `car-e07` (marked car E07); renamed to **`ghost-s10`** with **one command** and nothing else. New name is right - **don't rename**
* **Before 1:** `hostnamectl`
* **Before 2:** `cat /etc/hosts`, `getent hosts car-e07`, `getent hosts ghost-s10`
* **Likely cause:** `hostnamectl set-hostname` doesn't touch `/etc/hosts` → the **127.0.1.1** line still says `car-e07` (see [[Users, Groups, and Hostnames#/etc/hosts and the 127.0.1.1 line]])
* Fix with `sudo nano /etc/hosts` → **After:** same three commands (output, never the file open in the editor)

## Part 2 - Network (two layers)
* **Norm:** *"It has not connected to a network in a while."*
* **Layer 1 - the service.** Top bar / Settings → Network, then:
```bash
ip -br addr
systemctl --lines 0 status NetworkManager     # Service Stopped screenshot
sudo systemctl enable NetworkManager --now    # must end enabled + active (running)
```
  * **Service Running** screenshot. Running but **not enabled** = stops again next boot
* **Layer 2 - the address.** Pings still fail → compare the netplan file (`sudo cat /etc/netplan/...`) with **Virtual Network Editor → VMnet8** (subnet, NAT Settings → gateway)
  * **File and Editor** screenshot: taken on the laptop, VM terminal with the netplan file **beside** the editor, identity line in frame
  * Make them agree (more than one correct way - e.g. fix the static address/gateway to VMnet8's subnet, or switch to DHCP), then `sudo netplan apply` ("Falling back" lines are expected)
* **Three Pings** (2 replies each is enough):
```bash
ping -c 2 GATEWAY     # NAT Settings gateway, usually .2
ping -c 2 8.8.8.8
ping -c 2 dns.google
```

## Part 3 - Updates
* **Norm:** *"I tried to update it. It showed errors and I stopped."* - do this **after** the network works
* **Failed Update:** `sudo apt update` - the important line is **above the end** and names an **address**
* Find which file in `/etc/apt/sources.list.d/` holds that address (`ls`, `cat`) - see [[Linux File System and Terminal Navigation#Repositories]]
* Stop apt reading **that one source only** (e.g. `sudo rm` that file); leave every other source alone - **read the rubric row first**, some changes score zero
* **Clean Update:** `Hit:`/`Get:` lines for Ubuntu's sources, **no `Err:`/`W:` lines** in frame

## Part 4 - Time
* **Norm:** *"The clock is wrong, so I use my watch."* Norm works in **Edmonton**
* Compare with your laptop, read **every** line of `timedatectl` - is the **time** wrong, or the **time zone**? (Same idea as [[Assignment 5 - Windows OS Troubleshooting|A5 Part 2]])
* **Time Zone** screenshot (wide terminal, one shot):
```bash
timedatectl
sudo timedatectl set-timezone America/Edmonton   # timedatectl list-timezones to browse (q)
timedatectl
```
* Your identity-line time changes after this - expected, not marked against you

## Part 5 - Folder (two layers)
* **Norm:** *"I cannot get into the shift notes folder any more. Before that, my own notes file would not save my changes."*
* Shared folders live under **`/srv`**. **Test as Norm, never with sudo** (root ignores permissions) - sudo only for the fix
* **Refused:** `id`, `ls -ld <folder>`, then `cat` the notes file and `cd` into the folder (plain `ls` can still list names in a folder you can't enter)
* **Layer 1:** compare `id` (Norm's groups) with `ls -ld` (folder's owner/group/perms). One change - e.g. the right **group** on the folder, or Norm into the folder's group - **without opening it to others**
* **Second Layer:** `cat` works, `ls -l`, `touch <file>` refused
* **Layer 2:** read `ls -l` for **Norm's own notes file** → one change so Norm can write (owner and/or `u+w`)
* **Write Works:** `ls -l`, `touch` prints nothing. Tools: `chown`, `chgrp`, `chmod`, `usermod -aG` (see [[File and Directory Permissions]])

## Part 6 - Schedule
* **Norm:** *"A co-worker set up a check-in file for me. It should get one line each morning at 6. It has a line for every minute."*
* As Norm, no sudo - it's **his** crontab
* **Growing:** `crontab -l`, `wc -l FILE` and `tail -n 3 FILE`, wait ~1 min, `wc -l FILE` again
* Five fields of `* * * * *` = every minute → **once a day at 6 am** = **`0 6 * * *`**
* `crontab -e` - change **only** the time fields; **don't delete** the line
* **Stopped:** `crontab -l`, `date` + `wc -c FILE`, wait **≥ 2 min**, `date` + `wc -c FILE` again (both pairs in frame)

## Part 7 - Least Privilege (do LAST)
> [!IMPORTANT]
> **IT Policy 4.2:** non-IT users must not be in `sudo`/`wheel` (only exception: Captain Raymond Holt). Troubleshooting access is **temporary** and removed before the ticket closes; analyst **restarts**, signs in as the user, runs `id` and records it. Your marker is the supervisor who verifies.

> [!CAUTION]
> If Part 7's screenshots are timestamped **earlier** than any other part's, **Part 7 scores zero**.

**Removal** (as **Student**, one screenshot):
```bash
grep sudo /etc/group
id norm-scully
sudo usermod -rG sudo norm-scully
grep sudo /etc/group
id norm-scully
```
**After Restart** (as Norm, auto sign-in):
```bash
id             # no sudo group (still listed -> restart again; sign-out isn't always enough)
sudo true      # refused
```

> [!TIP]
> Restoring the **Broken** snapshot to retry a part costs nothing - a snapshot is a tool, not a failure.
