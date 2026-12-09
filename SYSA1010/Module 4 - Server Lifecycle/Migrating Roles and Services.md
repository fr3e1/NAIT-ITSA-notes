---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 4 - Server Lifecycle"
source: "Lesson11b-Migrating-Roles-and-Services (Bills Update).pptx + Exercises 11b, 12b, 12c"
tags: [SYSA1010, migration, dns, dhcp, fsmo, active-directory]
---
# Migrating Roles and Services
Back to [[SYSA1010]] · Prev: [[RAID]] · Next: [[File Copying with Robocopy]]

> [!NOTE]
> Migration = moving the roles an old server provides (DNS, DHCP, file shares, AD DS) to a new server so the old one can be retired. Covers the **Deploy** and **Maintain** phases of [[Server Lifecycle Management]].

## Planning
* **Which roles**, from what server, to what server
* **Type of migration:** export/import, or reconfigure from documentation (some roles need no export at all)
* **Data:** migrate, archive or purge?
* **Schedule** a maintenance window outside business hours

## Workflow
```mermaid
flowchart LR
    I[1. Inventory<br>roles, data, deps] --> P[2. Prepare<br>back up old + new] --> N[3. Notify] --> M[4. Migrate<br>each role its own way] --> V[5. Validate<br>from a client] --> R[6. Retire<br>after sign-off]
```
> [!IMPORTANT]
> The old server stays **intact and untouched** until users confirm everything works - "powered off but untouched" **is** your rollback plan.

## Maintenance windows
* Outside business hours (evenings/weekends)
* **Longer than you think** - a 4-hour job gets a **6-8 hour** window
* Talk to stakeholders **before** scheduling (conflicts) and before starting

### Notifications
| When | What |
| --- | --- |
| **2 weeks** before | Notify when scheduled |
| **1 week** before | Reminder |
| Daily before | Reminders |
| Day of | Several reminders |
| Start / during / end | Starting now · progress + changes of plan · service is back + who to contact |
* Follow the **IT notification policy** (email, notice board, intranet); warn about possible data loss if ignored
* **Plain English:** not *"The file shares on server SRV12 will be affected"* but *"The **P drive** will be unavailable while the backend server is being maintained."*
* Every notice answers: **What** is affected? **When** (start-end)? **What should I do / what could be lost?** **Who** do I contact?

## Import/export limitations
| Role | What the tool moves | Catch |
| --- | --- | --- |
| **DNS** | One **whole zone** with all records | Can't pick records |
| **DHCP** | The **entire server config** | Options, scopes, scope options and leases all move |
| **File shares** | Nothing built in | Robocopy copies data + NTFS perms; **recreate shares by hand** |
| **AD DS** | Replication built in | **Add and promote** a new DC - no export/import |

## DNS
* **AD-integrated zone** → install DNS on the new DC and let **replication** do it. Nothing to export
* **Not integrated** → export (lands in **`C:\Windows\System32\dns`**), copy to the same folder on the new server, import
```powershell
# OLD server
Export-DnsServerZone -Name "corp.example.com" -FileName "corp.example.com.dns"
dnscmd /ZoneExport corp.example.com corp.example.com.dns          # older alternative
# NEW server (file must be in C:\Windows\System32\dns)
Add-DnsServerPrimaryZone -Name "corp.example.com" -ZoneFile "corp.example.com.dns" -LoadExisting
dnscmd . /zoneadd "corp.example.com" /primary /load /file "corp.example.com.dns"
Resolve-DnsName -Name dc1.corp.example.com -Server NEW-SRV
```

## DHCP
1. **Lower the lease time** days before (clients renew often) - lease must be **longer than the window**
2. **Export** (GUI Backup, PowerShell or netsh - any export imports with any method)
3. **Stop the old server** - disable scopes / **deauthorize** it
4. **Import** on the new server
5. **Authorize** the new server in AD
6. Start and verify clients get leases
* DHCP **backs itself up hourly** to `C:\Windows\System32\dhcp\backup`
* **Rogue DHCP detection:** an unauthorized DHCP server stops itself → authorize before starting the service
```powershell
Export-DhcpServer -ComputerName OLD-SRV -File C:\Temp\dhcp.xml -Leases
Remove-DhcpServerInDC -DnsName OLD-SRV.corp.example.com           # deauthorize old
Import-DhcpServer -ComputerName NEW-SRV -File C:\Temp\dhcp.xml -BackupPath C:\Temp\dhcpbak\ -Leases
Add-DhcpServerInDC -DnsName NEW-SRV.corp.example.com              # authorize new
Start-Service DHCPServer
netsh dhcp server export C:\Temp\dhcp.txt all                     # netsh alternative
```

## File shares
* Before: review data (migrate/archive/purge); **disable access** (unless moving virtual storage)
* Options:
  * **Copy data** - **Robocopy** (built in since XP/2003), or Beyond Compare, Secure Copy, Syncovery → see [[File Copying with Robocopy]]
  * **DFS** (Distributed File System) - syncs data sets, hides incomplete ones; complex - leave it in place once set up
  * **Move virtual storage** - detach the virtual disk from the old VM, attach to the new; **NTFS permissions travel with the disk**. Can't detach while the old VM is on (can attach to a running VM). Drive letter kept unless taken
* After: **recreate the shares**, update GPOs (drive maps) as required
```powershell
robocopy \\OLD-SRV\D$\Shares D:\Shares /MIR /COPYALL /DCOPY:DAT /R:1 /W:1 /LOG:C:\Temp\robocopy.log
New-SmbShare -Name "Finance" -Path "D:\Shares\Finance" -FullAccess "CORP\Finance-Admins"
```

## AD DS - there is no migrating AD DS
* Old export/import tools were undocumented (Microsoft Support only) and a **security risk**
1. New server **joins** the domain as a member
2. **Promote** to DC
3. **Transfer the five FSMO roles**
4. **Demote** the old DC
5. Keep as member server or decommission

### The five FSMO roles
*Flexible Single Master Operations - only one DC holds each at a time*

| Role | Scope | Does | Needs |
| --- | --- | --- | --- |
| **Schema Master** | Forest | Changes to the AD schema (object classes, attributes, relationships) | **Schema Admins** + Enterprise Admins |
| **Domain Naming Master** | Forest | Adds/removes domains | **Enterprise Admins** |
| **RID Master** | Domain | Hands out RID pools so every **SID** is unique | Domain Admins |
| **PDC Emulator** | Domain | Password changes, account lockout (and time) | Domain Admins |
| **Infrastructure Master** | Domain | Keeps cross-domain references up to date | Domain Admins |

```powershell
Get-ADForest | Select-Object SchemaMaster, DomainNamingMaster
Get-ADDomain | Select-Object PDCEmulator, RIDMaster, InfrastructureMaster
netdom query fsmo                                   # all five at once - must match on every DC
Move-ADDirectoryServerOperationMasterRole -Identity "DC2" `
  -OperationMasterRole SchemaMaster,DomainNamingMaster,PDCEmulator,RIDMaster,InfrastructureMaster
# enumeration: 0 PDCEmulator, 1 RIDMaster, 2 InfrastructureMaster, 3 SchemaMaster, 4 DomainNamingMaster
```

### Demoting the old DC
* **Graceful** (preferred): `Uninstall-ADDSDomainController`, then remove the role
* **Forceful removal** → delete the computer object (starts cleanup), remove it from **DNS** and **Sites and Services** by hand - or **metadata cleanup** in ntdsutil (does those two but leaves the computer object)

## Windows Server Migration Tools
* Built-in feature, **command-line only**, still on Server 2025 but poorly maintained, little control over what moves → works, but **not best practice**

## Validate before retiring
| Role | Check | Example |
| --- | --- | --- |
| DNS | Names resolve from the new server | `Resolve-DnsName` |
| DHCP | Clients get leases from the new server | `ipconfig /renew` |
| File shares | Share opens; permissions + file counts match | `Get-SmbShare` |
| AD DS | Replication healthy, roles on new DC | `dcdiag`, `repadmin` |

---

## Exercise 11b - Transfer FSMO Roles
* **Setup:** new Windows Server 2025 `{Initials}-SRV2` on **VMnet4**, updates done, static IP **one higher** than SRV1 (e.g. `192.168.204.11`), DNS → SRV1, join domain, **promote** (add DC to existing domain). Router VM on for Internet
* **Migration Admin** account in OU `{LastName}\Service Accounts`, member of **Domain Admins + Domain Users only** (to show the forest-role permission problem)
* Shut down both DCs and snapshot them **with the same name** before moving roles

**ntdsutil** (one role at a time):
```
ntdsutil
roles
connections
connect to server localhost      # bind to the DC receiving the role (avoid "connect to domain")
q
transfer PDC                     # Yes to confirm
transfer schema master           # fails - not in Schema Admins
q
q
```
* **Transfer** = both DCs online and synced. **Seize** = holder unreachable
> [!CAUTION]
> A DC a role was **seized** from must **never** reconnect to AD - two holders of one role can corrupt AD (restore from backup or rebuild).

* Schema Master fails until Migration Admin is in **Schema Admins** - and **still fails** after adding it, because group membership is only read **at sign-in** (check with `gpresult /r`) → sign out/in, retry
* `netdom query fsmo` on every DC must match (if not: replication - `repadmin`, `dcdiag`)

**PowerShell** (several at once): type `move*role*` + **Tab** to find the cmdlet; `get-help <cmd> -Online`
```powershell
Move-ADDirectoryServerOperationMasterRole -Identity SRV2 -OperationMasterRole 1,2,4
```
* Then add SRV2 to DHCP **option 006 DNS Servers**, copy SRV1's **forwarders** to SRV2, verify from a VMnet4 client with `nslookup <domain> <server>` against each DNS server

## Exercise 12b - Transfer DNS Zones
1. On SRV1 create two **non-AD-integrated** zones (`Discworld.com`, `Discworld.org`, no dynamic updates, 3 A records each) - confirm they're **not** on SRV2
2. **Method 1 - integrate:** Discworld.com → Properties → Type **Change** → tick *Store the zone in Active Directory* → appears on SRV2 after replication (refresh / reopen DNS Manager)
3. **Method 2 - export/import:**
```powershell
Export-DnsServerZone -ZoneName discworld.org -FileName C:\ZoneExports\discworld.org  # FAILS - only System32\dns allowed
Export-DnsServerZone -ZoneName "discworld.org" -FileName "discworld.org"             # -> C:\Windows\System32\dns
```
4. Copy via the **administrative share** `\\SRV1\C$\Windows\System32\dns` → same folder on SRV2
   * Admin shares end in **`$`** (hidden when browsing); every **fixed** drive gets one in a domain (not USB). `net share` / `Get-SmbShare` lists them
5. Import: `dnscmd . /zoneadd "discworld.org" /primary /load /file "discworld.org"`
   * `.` = this server · `/primary` = primary zone · `/load` = load existing file · `/file` = file name in System32\dns

## Exercise 12c - Transfer DHCP Services (GUI)
1. On SRV1 drop the lease from **8 days → 2 hours** (exercise ~1 h + buffer). Add scopes 172.16.0.0 (activate) and 10.0.0.0 (leave inactive) to show the limitations
2. **Backup** to `C:\DhcpExport` (DhcpCfg + folder) → **Unauthorize** SRV1 (IPv4/IPv6 show disabled) so rogue detection doesn't stop both servers
3. On SRV2 install DHCP → *Complete DHCP configuration* → **Commit**; copy the export via `\\SRV1\C$`
4. **Restore** from `C:\DhcpExport` → **error** (limitation 1: restore only works from **`C:\Windows\System32\dhcp\backup`**) → move the files there → Restore again with the default folder → service restarts, database restored
5. Scopes come back in **exactly the state they were backed up** (limitation 2 - an old backup restores old/unwanted states). Delete the demo scopes, restore the original lease time
6. Client on VMnet4: `ipconfig /release`, `/renew`, `/all` → leases from `192.168.204.11`
