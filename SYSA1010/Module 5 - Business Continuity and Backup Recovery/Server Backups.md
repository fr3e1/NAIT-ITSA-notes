---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 5 - Business Continuity and Backup Recovery"
source: "Lesson14b_Server_Backups_NAIT.pptx"
tags: [SYSA1010, backups, rpo, rto, veeam]
---
# Server Backups
Back to [[SYSA1010]] · Prev: [[Business Continuity and Disaster Recovery]] · Lab: [[Assignment 5 - Server Backups]]

## Why backups matter
* Critical part of **BCDR** - speed up recovery, avoid rebuilding infrastructure from documentation, reduce downtime and data loss
* Must meet the **recovery objectives**

## Recovery objectives
| | RTO - Recovery **Time** Objective | RPO - Recovery **Point** Objective |
| --- | --- | --- |
| Question | How long can we be down? | How much data can we lose? |
| Measured as | Max time to restore service | Max data loss, **in time** |
| Example | 4 h outage OK → recover within 4 h | 4 h loss OK → back up at least every 4 h |
* Critical apps → shorter RTO; critical data → shorter RPO (**financial data ≈ zero RPO**)
* Each system/service gets its own RTO/RPO, set by business leaders

> [!IMPORTANT]
> Every step **toward zero** RTO/RPO costs more - roughly **exponentially**.

## Backup types
| Image-based | File-based |
| --- | --- |
| Whole disk/system state - OS, apps, config | Selected files and folders |
| **Fastest whole-server recovery** (bare metal) | **Fastest single-file recovery** (granular) |

## Backup methods
| Method | Backs up | Storage | Backup speed | Restore speed | Restore needs |
| --- | --- | --- | --- | --- | --- |
| **Full** | Everything, every time | Highest | Slowest | **Fastest** | Just the full |
| **Differential** | Changes since the last **full** | Middle (grows until next full) | Middle | Middle | Full + latest diff |
| **Incremental** | Changes since the last **backup** (any) | **Lowest** | **Fastest** | Slowest | Full + **every** incremental since |
| **Synthetic** | Combination (e.g. synthetic full/differential that also anchors later incrementals) | | | | Used by most vendor tools, often unnamed |
* The **first** backup is always a full; also take one before major maintenance

### Backup chain example
```
1 Full  2 Incr  3 Incr  4 Incr  5 Diff  6 Incr  7 Incr  8 Diff  9 Incr  10 Incr
```
* **Incrementals chain** - delete #3 and #4 onward stop working
* **Differentials stand alone** - delete #5 and #8 still works
* Delete the **full** and **everything** breaks

## Scheduling
* Align frequency with business goals and recovery objectives
* Limited by storage and network capacity - **higher frequency = shorter retention**
* Retention must meet data governance and regulatory requirements (see [[Decommissioning Windows Servers#Compliance and retention]])

## Recovery types
| Granular | Bare metal |
| --- | --- |
| Restore only what was lost - a file/folder, an AD user/group/OU | Restore the whole system - OS, apps, settings, data |
| Fast, leaves the rest of the server alone | Boot recovery media → restore to same/new hardware or a VM |
| Pairs with **file-based** (and application-aware) backups | Pairs with **image-based** backups |

## Protecting your backups
Attackers (ransomware) go after the backups **first**.
* **Encrypt** - a stolen backup stays unreadable; **lose the password and it can't be restored**
* **Keep the backup server off the domain** - a compromised domain can't reach it (Lab 5a: BACKUPS is a workgroup server)
* **Unique passwords + a service account** - NAS, service account and encryption each get their own; no reused admin passwords
* Keep an **offline / air-gapped / immutable** copy (3-2-1-1-0 - see [[Business Continuity and Disaster Recovery#3-2-1 and 3-2-1-1-0]])

## Backup software examples
| Product | Known for |
| --- | --- |
| **Veeam Backup & Replication** | Virtualization-centric - backs up VMs straight from hypervisors (free up to 10 endpoints, not for MSP use) |
| Acronis Cyber Backup | Built-in ransomware protection |
| Commvault | Enterprise automation + compliance |
| Veritas NetBackup | Large hybrid (on-prem + cloud) environments |
| Nakivo Backup & Replication | Cost-effective for SMBs, cloud hosting |
| Backblaze | Unlimited cloud storage, personal + business |
