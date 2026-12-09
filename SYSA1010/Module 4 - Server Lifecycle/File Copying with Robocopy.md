---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 4 - Server Lifecycle"
source: "Lesson 12a - File Copying with Robocopy.pptx + Exercise 13a - File Share Migrations"
tags: [SYSA1010, robocopy, file-shares, migration, ntfs]
---
# File Copying with Robocopy
Back to [[SYSA1010]] · Prev: [[Migrating Roles and Services]] · Next: [[Decommissioning Windows Servers]]

## Why not drag and drop?
| Action | Permissions end up as |
| --- | --- |
| **Copy** (File Explorer) | **Inherited from the destination folder**; owner = whoever copied |
| **Move, same volume** | Travel with the file (data never leaves the volume) |
| **Move, other volume** | = copy + delete → **inherited from the destination** |

> [!WARNING]
> Permissions are part of the data. A share copied without its NTFS ACLs gives the **wrong people access**. See also [[File Permissions and Network Shares]].

## Robocopy (Robust File Copy)
* Built-in CLI (Vista / Server 2008 onward; earlier via Resource Kits)
* **Preserves** data, attributes, timestamps, NTFS permissions, owner, auditing · **Recovers** (retries, restartable) · **Scales** (multithreaded) · **Reports** (logs)
* Copies **folders**, not single files (name files only for a subset)
```
robocopy <source> <destination> [file ...] [options]
robocopy "D:\Shares" "E:\Shares" /E
```
* **Source first** - swapped = copy the wrong way. Quote paths with spaces, **no trailing `\`** inside the quotes. The destination is created if missing
* Use **Command Prompt (admin)** while learning - Robocopy doesn't accept PowerShell-style relative paths

## What to copy
| Switch | Does |
| --- | --- |
| `/E` | All subfolders, **including empty** |
| `/S` | Subfolders, skipping empty |
| `/MIR` | **Mirror** = `/E` + `/PURGE` (deletes extras at destination) |
| `/PURGE` | Deletes destination files no longer in the source |
| `/XD` `/XF` | Exclude folders / files by name or pattern |
| `/MOVE` | Deletes source files after copying |

> [!CAUTION]
> `/MIR`, `/PURGE` and `/MOVE` all **delete**. `/MIR` pointed the wrong way, or at a folder that already holds data, **wipes it**. Dry run first.

## /COPY flags
| Flag | D | A | T | S | O | U |
| --- | --- | --- | --- | --- | --- | --- |
| Copies | Data | Attributes | Timestamps | **Security (NTFS ACLs)** | Owner | Auditing |
* Default **`/COPY:DAT`** - **no permissions!**
* `/SEC` = `/COPY:DATS` · **`/COPYALL` = `/COPY:DATSOU`**
* `/DCOPY:DAT` = same for folders (default `/DCOPY:DA` - folder timestamps not kept). No `S` for folders - folder ACLs come from `/SEC`/`/COPYALL`
* S, O, U need an **elevated** prompt (else it fails or drops permissions)

## Repeat runs
* Running the same command again = **delta copy** (compares size + timestamps → only new/changed files)
* `/SEC` on a re-run **skips** files that already exist → their permissions aren't fixed
* **`/SECFIX`** fixes security on **all** files, even skipped ones
```
robocopy "M:\Company Data" "C:\Company Data" /MIR /SEC /SECFIX
```

## Retries, speed, restart
| Switch | Does | Default |
| --- | --- | --- |
| `/R:n` `/W:n` | Retries / wait seconds per failed file | **1,000,000** retries, **30 s** |
| `/MT:n` | Threads (1-128) | 8 |
| `/Z` | Restartable mode (resume a partial file) | |
| `/B` | Backup mode (read files you lack rights to, with the backup right) | |

> [!TIP]
> **Always set `/R` and `/W`** - with the defaults one locked file can stall a copy for weeks. `/R:1 /W:1` in the lab.

## Dry runs and logging
| Switch | Does |
| --- | --- |
| **`/L`** | **List only** - shows what would be copied/skipped/deleted, does nothing |
| `/LOG:file` / `/LOG+:file` | Write log (replace / append) |
| `/TEE` | Screen **and** log |
| `/NP` `/NFL` `/NDL` | Hide % / file names / dir names |

Mirror routine: **1.** dry run with `/L` → **2.** read the log for **`*EXTRA File`** lines (deleted by a real run) → **3.** double-check source vs destination → **4.** real run, keep the log

## Exit codes (they add up)
| Code | Meaning |
| --- | --- |
| 0 | Nothing to copy, no failures |
| 1 | Files copied |
| 2 | Extra files at destination |
| 4 | Mismatches |
| 8 | **Some files failed** |
| 16 | **Fatal** - nothing copied |
* `3` = copied + extras. **≥ 8 = at least one failure.** (0 is **not** "success" like other tools)
```powershell
robocopy "D:\Shares" "E:\Shares" /E
$LASTEXITCODE
```

## Examples
```
:: 1. dry run of a full migration
robocopy "\\OLD-SRV\D$\Shares" "D:\Shares" /MIR /COPYALL /DCOPY:DAT /R:1 /W:1 /L /LOG:C:\Temp\dry.log
:: 2. real copy
robocopy "\\OLD-SRV\D$\Shares" "D:\Shares" /MIR /COPYALL /DCOPY:DAT /R:1 /W:1 /MT:16 /LOG:C:\Temp\copy.log
:: 3. one department, skip temp files
robocopy "M:\Company Data\Finance" "C:\Finance" /E /COPYALL /XF *.tmp /XD Temp
```
* Run on the **new** server and **pull** via the **UNC** admin share (`\\OLD-SRV\D$`) - admin rights on the old server needed

## Migration pattern: seed, then sync
1. **Seed copy** days before - bulk of the data while users keep working
2. **Final sync** in the window - disable access, rerun `/MIR` (only changes move, so it's short)
3. **Shares and checks** - recreate shares, validate, let users back in

## Shares are not copied
Record them on the **old** server first (share permissions ≠ NTFS permissions):
```powershell
Get-SmbShare -Special $false | Select-Object Name, Path          # no hidden admin shares
Get-SmbShare -Special $false | Get-SmbShareAccess |
    Export-Csv C:\Temp\share-permissions.csv -NoTypeInformation
```
Recreate and validate on the new one:
```powershell
New-SmbShare -Name "Finance" -Path "D:\Shares\Finance" -ChangeAccess "CORP\Finance-Users" -FullAccess "CORP\Finance-Admins"
```
| Check | Tool |
| --- | --- |
| Shares + share permissions match the list | `Get-SmbShare`, `Get-SmbShareAccess` |
| NTFS permissions match | `icacls <folder>` |
| Nothing missed | `robocopy ... /L`, compare file counts |
| A normal user can open it | Test from a client |

---

## Exercise 13a - File Share Migrations
1. **Add storage** to SRV1: new **SCSI** 20 GB disk, single file → Server Manager → File and Storage Services → Disks → bring the SAS disk **online** → New Volume, letter **M**, NTFS, label *Company Data*
2. Download **`Create-CompanyData.ps1`** (SharePoint → Course Materials → SYSA1010) to M:, *Run with PowerShell*. It creates `Company Data` (shared, Authenticated Users full), random department folders, an OU **Department Security Groups** with a group per folder, and explicit ACLs (you = Full Control, dept group = Modify, inheritance removed)
3. **Show the problem:** make `C:\Company Data` with only *Everyone: Full Control*, copy a department folder there in File Explorer → its explicit permissions are **gone** (inherited from C:). Delete it
4. **Robocopy** (admin CMD):
```
robocopy "M:\Company Data" "C:\Company Data" /MIR          :: initial copy, then rerun = delta
:: rerun the script to change data -> delta shows new + newer files
:: delete some dept folders on M: -> /MIR removes the extras on C:
robocopy "M:\Company Data" "C:\Company Data" /MIR /SEC     :: perms still not copied (files skipped)
robocopy "M:\Company Data" "C:\Company Data" /MIR /SEC /SECFIX   :: now they apply
```
5. Build an **M drive on SRV2** the same way, then copy over the network: `"\\SRV2\M$\Company Data"` as the destination
6. **Move the virtual disk instead** (server being decommissioned): shut down both, **delete SRV1's snapshots**, remove the SCSI disk from SRV1 (note the `.vmdk` name), move the `.vmdk` **and its `.scoreboard`** file to SRV2's folder, **Add → Hard Disk → SCSI → Use an existing virtual disk** on SRV2, power on, bring it online
   * Drive letter may change if taken; the SMB share sometimes follows the folder, sometimes must be recreated
