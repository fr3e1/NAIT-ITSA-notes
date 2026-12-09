---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 4 - Server Lifecycle"
source: "Redundant Array of Independent Disks (RAID) - SYSA1010.pptx"
tags: [SYSA1010, raid, storage]
---
# RAID - Redundant Array of Independent Disks
Back to [[SYSA1010]] · Prev: [[Server Lifecycle Management]] · Next: [[Migrating Roles and Services]]

## What it is
* Several physical disks work together and the OS sees **one logical volume**
* **R**edundant (extra copies/calculated data survive a failure) · **A**rray (disks as one set) · **I**ndependent (ordinary separate disks - "Inexpensive" in the original 1987 Berkeley paper)
* **Fault tolerance** = how many disk failures the array survives and keeps working

## Why
| Goal | How | Best levels |
| --- | --- | --- |
| **Performance** | I/O spread across disks in parallel | RAID 0, 10 |
| **Availability** | Redundant data keeps the volume online through a disk failure | RAID 1, 5, 6, 10 |
| **Capacity** | Small disks become one big volume | RAID 0, 5, 6 |

> [!CAUTION]
> **RAID is not a backup.** It only protects against **disk failure** (up to its tolerance). Deletions, ransomware, corrupted files (written to every disk), controller/server/site loss (fire, theft) and too many failures all go straight through. *RAID keeps the system running; backups let you recover the data.* See [[Server Backups]].

## Building blocks
| Block | How | Trade-off |
| --- | --- | --- |
| **Striping** | Data split into blocks written across disks in turn | Fast, **no redundancy** |
| **Mirroring** | Every block written to two disks | Simple recovery, **half** the capacity |
| **Parity** | Calculated block (**XOR** of the data) rebuilds any one missing block | Redundancy at lower capacity cost, slower writes |

## Where it's implemented
| Type | How | Examples | Notes |
| --- | --- | --- | --- |
| **Hardware** | Dedicated controller card | Server RAID controllers | Offloads CPU; moving disks needs a compatible controller |
| **Software** | OS builds it from ordinary disks | Linux `mdadm`, Windows **Storage Spaces** | Flexible, cheap, uses CPU, easier to move |
| **Firmware** | Motherboard setup screen, OS driver does the work | Desktop/workstation boards | "**Fake RAID**" - least portable |

## The levels
*Examples use four 4 TB disks (16 TB raw); RAID 1 uses two; RAID 50 uses six.*

| Level | How | Min disks | Usable | Survives | Performance | Best for |
| --- | --- | --- | --- | --- | --- | --- |
| **RAID 0** | Striping | 2 | **N** (16 TB) | **0** - any failure kills all | Fastest | Scratch/render caches, easily recreated data |
| **RAID 1** | Mirroring | 2 | **N/2** (4 of 8 TB) | 1 per mirror | Fast reads, writes ≈ 1 disk | OS drives, small servers |
| **RAID 5** | Striping + **distributed parity** | **3** | **N−1** (12 TB) | 1 | Slower writes | File servers, read-heavy |
| **RAID 6** | Striping + **double parity** (P + Q) | **4** | **N−2** (8 TB) | **2** | Slowest writes | Large archives, backup storage, big drives |
| **RAID 10** (1+0) | **Stripe of mirrors** | 4 | **N/2** (8 TB) | 1 **per pair** | Fast reads + writes | Databases, VM hosts |
| **RAID 50** (5+0) | Stripe of RAID 5 sets | **6** | **N−2** (16 of 24 TB) | 1 per RAID 5 set | Faster writes than one big RAID 5 | Large arrays needing more capacity than RAID 10 |

* RAID 0 is really "AID" - no R. More disks = **more** risk
* RAID 5 parity **rotates** across disks so none is a bottleneck. A second failure during a long rebuild loses the array
* RAID 6's efficiency improves with more disks (8 disks → 6 usable)
* RAID 10 rebuilds only copy from the surviving partner (faster, less stress). Two failures **in the same pair** lose it

> [!TIP]
> **Typical matches** - scratch disk → **0** · small-server OS drive → **1** · departmental file server (mostly reads) → **5** · large archive on big drives → **6** · busy database / VM host → **10**. Justify with capacity, write speed, rebuild risk and cost - and you still need tested backups.

## When a disk fails
1. **Degraded** - array stays online, redundancy lost, performance may drop
2. **Replace** - swap the disk, or a **hot spare** (idle disk) joins automatically
3. **Rebuild** - missing data recalculated onto the new disk; **still vulnerable until it finishes**

> [!WARNING]
> A rebuild reads **every surviving disk** hard for hours - that stress (on disks of the same age/batch) is exactly when a second failure tends to happen. That's why RAID 6 exists for big drives, and why monitoring + hot spares matter.
