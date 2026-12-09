---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 5 - Business Continuity and Backup Recovery"
type: assignment
tags: [SYSA1010, assignment, backups, veeam, truenas, bare-metal]
---
# Assignment 5 - Server Backups (Labs 5A + 5B)
Back to [[SYSA1010]] · Theory: [[Server Backups]], [[Business Continuity and Disaster Recovery]]

> [!NOTE]
> **Objective**
> Deploy a TrueNAS NAS and a workgroup **BACKUPS** server running **Veeam Backup & Replication**, back up your DC (`{Initials}-SRV2` from Assignment 4) encrypted to the NAS, then prove **granular** (AD object / file) and **bare metal** recovery. Take-home lab, **in-class sign-off**. Due Dec 14 2026.

## Sign-off (4 × 10 = 40, pass/fail)
| Criterion | Pass |
| --- | --- |
| **Backup Server** | BACKUPS is **not domain joined** |
| **Server Backups** | Server backs up **to the NAS** **and** backups are **encrypted** |
| **Granular Recovery** | AD object **or** file recovery demonstrated |
| **Bare Metal Restore** | Bare metal restore demonstrated |
* Missing sign-offs can be fixed before the last SYSA1010 class

## Before you start
* Any server in `192.168.204.0/24` works, but the **DHCP range must start at or above `.100`**
* RAM: ~**17 GB** for the lab VMs (22 GB during Part 6 of 5B) - close everything else
* **Defense in depth / secure by design:** the NAS **doesn't** use AD auth, and **every password is unique** (NAS, service accounts, encryption). Credentials for the NAS are in the lab doc

## Lab 5A - Configure Veeam
| Part | Do |
| --- | --- |
| 1 | Download the **TrueNAS** VM (SharePoint → Course Materials → SYSA1010 → Module 5; use the **8 GB** version - the 4 GB one breaks ZFS minimums). IP **`192.168.204.95`**, web UI `https://192.168.204.95` |
| 2 | DNS on SRV2: **A record `{Initials}-NAS` → .95**; check `https://{Initials}-NAS` and `\\{Initials}-NAS` (backups share, `veeam` account) |
| 3 | New Windows Server **`BACKUPS`**, ≥ 80 GB disk, all updates, static **`192.168.204.90/24`**, DNS → SRV2, **NOT domain joined**; add it to DNS on SRV2 |
| 4 | Local **service account** on BACKUPS, unique password, member of local **Administrators** |
| 5 | Install **Veeam B&R** (ISO: SharePoint → General Downloads → ISOs → BCDR) → *Customize Settings* → service account = Part 4's account (error if not an admin) → defaults for DB, data locations, ports (~15 min) |
| 6 | **Snapshot DC + NAS + BACKUPS with the same name**; start DC → NAS → BACKUPS. Veeam console → localhost → trust self-signed cert → **Backup Infrastructure → Backup Repositories → Add → Network attached storage → SMB share** `\\{Initials}-NAS.<fqdn>\backups` (**FQDN** - BACKUPS isn't domain joined), credentials `veeam` → yes to moving the config backup there |
| 7 | AD on SRV2: OU **Service Accounts** → user **Veeam Agent** (`VeeamAgent`), unique password, **Domain Admins** (image backup of a DC needs it; normally you'd also lock it down with GPOs) |
| 8 | **Backup Job → Windows computer** → Server, **Managed by agent** → add SRV2 by FQDN with the VeeamAgent creds → **Entire Computer** (image-based, no USB) → Veeam repository → backup server name must **resolve from SRV2** (`nslookup`) → NAS repo → **Advanced → Storage → enable encryption** (unique password - **unrecoverable** if lost, even by Veeam) → **Enable application-aware processing** (needed for AD and databases) → schedule daily at class start time. Then ☰ → **Configuration Backup** → to NAS, encrypted |
| 9 | Jobs → Backup → right-click → **Active Full** → watch *Running* → *Successful*; browse `\\{Initials}-NAS\Backups` |
| 10 | On SRV2: Settings → Apps → search *Veeam* (agent installed) |

## Lab 5B - Backup Recovery
| Part | Do |
| --- | --- |
| 1 | **Flag objects:** OU with your first name (**untick protect from deletion**), user named with your last name inside it, a folder with your name + a text file |
| 2 | Run an **incremental** (job → Start) |
| 3 | **Granular AD:** Backups → Disk → job → server → **Application Items → Microsoft Active Directory** → latest incremental → restore reason *"verifying backups - date - name"* → Browse. On SRV2 **delete the OU**, then **restore** it from BACKUPS (authenticate as `DOMAIN\user` or `user@domain` - BACKUPS isn't joined) → refresh ADUC |
| 4 | **Granular file:** **Restore Guest Files** → latest incremental → browse. **Shift+Del** the folder on SRV2 → restore with **Overwrite**. Edit the file, restore again → original contents back |
| 5 | **Recovery media:** Inventory → Physical and Cloud Infrastructure → Manually Added → server → **Recovery Media → ISO** (note the path). Home → Backups → Disk → server → **Create Recovery Token** (time-limited - do Part 6 within 1-2 h; save it on the host). Drag the ISO to the host |
| 6 | **Bare metal:** drop SRV2 to 2 GB RAM (keep it **on** so WinPE gets a DHCP address); new VM **`SRV2_Recovery`** with SRV2's hardware (4 GB), boot the ISO (WinPE) → check networking is automatic, `ipconfig /all` in Tools → **Bare Metal Recovery → Network Storage → Veeam backup repository** → BACKUPS by **IP** (DNS is down), **type** the token (no clipboard) → latest incremental → **Entire computer** → Restore. Then **gracefully shut down the original SRV2**. On first boot **don't log in** - let AD clean up and reboot. Shutdown Event Tracker → *Other (Unplanned)* (the backup was taken while running) |
| 7 | **Verify:** IP/DNS/gateway (re-enter if wrong), all drives present (Disk Management - bring extra disks online) |

## Check your work
* Why is BACKUPS **off the domain**? A compromised domain (ransomware with Domain Admin) can't reach or wipe the backups
* Why does the NAS have its **own** passwords instead of AD auth? Same reason - one breach shouldn't unlock everything
* Why must the backup server's name **resolve from SRV2**? The agent on SRV2 connects back to it by name
* Forgotten encryption password? Backups are **unrecoverable** - nobody can recover it
* Restoring an object that **already exists** overwrites it
* Why the **IP** of BACKUPS during bare metal? SRV2 (the DNS server) is the thing being recovered
* After bare metal: network settings and extra drives may need manual attention
