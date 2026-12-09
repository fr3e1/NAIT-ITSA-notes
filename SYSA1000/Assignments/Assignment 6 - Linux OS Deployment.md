---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 6 - Linux OS Deployment"
type: assignment
tags: [SYSA1000, assignment, linux, ubuntu, deployment]
---
# Assignment 6 - Linux OS Deployment
Back to [[SYSA1000]]

> [!NOTE]
> **Objective**
> Build an Ubuntu Desktop 26.04 VM to a stated spec, install it, bring it fully up to date, and **prove each requirement from the machine's own output**. You **keep this machine** - Modules 7 and 8 run on it.

**Prereqs:** [[Linux Distributions and the Ubuntu Installer]], [[Installing Ubuntu and First Boot Configuration]], [[Assignment 1 - Hardware Fundamentals|A1]], [[Assignment 2 - Virtualization Configuration|A2]]

## Submission
* **Your own** Word doc (not the assignment doc): `SYSA1000 - Assignment 6 - Linux OS Deployment - Your Name.docx`
* **Title page** (assignment, name, student ID, section) + a **descriptive heading per part** ("Updates and VMware Tools", not "Part 1") - worth **4 marks**
* Screenshots = **commands + output only**, cropped. Run `clear` before each set
* Late submissions not accepted; rubric is on the Brightspace dropbox page

## Part 1 - Build the VM (checked in Part 4)
1. Download **Ubuntu Desktop 26.04 LTS** (or SharePoint → Course Materials → General Downloads → ISOs → Linux)
2. Verify: `Get-FileHash <iso>` vs `SHA256SUMS` on releases.ubuntu.com
3. New VM → **Typical** → **I will install the operating system later** (pointing at the ISO triggers Easy Install - hides the installer, wrong name)
4. Linux / **Ubuntu 64-bit**, name **`Ubuntu 26.04`**
5. Disk **25 GB, single file**, exactly **one** disk (template's 20 GB is too small)
6. Settings:

| Setting | Value |
| --- | --- |
| Processors | **2 cores total** |
| Memory | **6 GB** |
| Network | **NAT** |
| CD/DVD | Ubuntu ISO |
| Options → Advanced → Firmware | **UEFI** |

> [!CAUTION]
> The Ubuntu template creates a **BIOS** VM. Switch to **UEFI before installing** - a BIOS install won't boot after switching, and the only fix is a reinstall.

## Part 2 - Install
| Screen | Answer |
| --- | --- |
| First screen | Install Ubuntu → **Interactive installation** |
| Internet | **Use wired connection** |
| Applications | **Default selection**, both third-party/media boxes **unticked** |
| Disk | **Erase disk and install Ubuntu**, LVM/ZFS **off** |
| Encryption | **No encryption** (encryption is a separate exercise) |
| Your name | Normal name |
| Computer's name | **`sysa1000-1234`** (last 4 of student ID, lowercase) |
| Username | **`firstname-lastname`** lowercase (e.g. `jordan-lee`) - installer only allows a-z, 0-9, `-`, `_` |
| Password | Keep **Require my password to log in** ticked |
| Time zone | **Edmonton** |

* Restart Now. Installer comes back → power off, untick **Connect at power on** for the CD/DVD

## Part 3 - Update + VMware Tools
```bash
ip -br addr                       # ens33 UP, 192.168.202.x
ping -c 4 dns.google              # 4 received, 0% loss
sudo apt update                   # Get:/Hit: lines, "N packages can be upgraded"
sudo apt upgrade                  # Y; "not upgraded" count is normal (phased updates)
sudo snap refresh                 # apt doesn't touch snaps (Firefox)
cat /var/run/reboot-required      # "No such file" = no reboot; else sudo reboot
sudo apt install open-vm-tools open-vm-tools-desktop   # may already be newest - fine
cat /var/run/reboot-required
```
* The graphical **Software Updater** does the same as update + upgrade

## Part 4 - Evidence (the marks) + snapshot
1. **Settings → System → About** screenshot (not marked)
2. **Hardware and OS** screenshot

| Command | Expect |
| --- | --- |
| `whoami` | `firstname-lastname` |
| `hostname` | `sysa1000-1234` |
| `lsb_release -a` | Ubuntu, Release **26.04** ("No LSB modules" is normal) |
| `nproc` | **2** |
| `free -h` | Mem total ≈ **3.3Gi** (≥ 3.0Gi OK - firmware/kernel reserve some) |
| `lsblk -f /dev/sda` | `sda1` **vfat** at `/boot/efi` (= UEFI) + `sda2` **ext4** at `/` (= not encrypted) |

3. **Configuration** screenshot

| Command | Expect |
| --- | --- |
| `whoami`, `hostname` | as above |
| `timedatectl` | `Time zone: America/Edmonton` |
| `grep AutomaticLogin /etc/gdm3/custom.conf` | **Two lines both starting `#`** (= auto login off) |
| `vmware-toolbox-cmd -v` | Version starting **13** |

4. **Network and Updates** screenshot

| Command | Expect |
| --- | --- |
| `whoami`, `hostname` | as above |
| `ip -br addr` | ens33 UP, `192.168.202.x` |
| `ping -c 4 dns.google` | 4 received, 0% loss |
| `sudo apt update` | **Hit:** lines + *All packages are up to date* |
| `sudo snap refresh` | *All snaps up to date.* |

> [!WARNING]
> "All packages are up to date" prints **even if every repo failed** - the **Hit:** lines are the proof. A screenshot with `Err:`/`Warning:` lines doesn't count. Address not 192.168.202.x → add a Virtual Network Editor screenshot of VMnet8's subnet.

5. Shut down → snapshot **`Clean updated install`** → screenshot the Snapshot Manager (VM name + snapshot). Take it **last** - it's your restore point for Modules 7 and 8.
