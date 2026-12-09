---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 5 - Business Continuity and Backup Recovery"
source: "Lesson14a_BCDR_NAIT.pptx"
tags: [SYSA1010, bcdr, disaster-recovery, backups, rpo, rto]
---
# Business Continuity and Disaster Recovery
Back to [[SYSA1010]] · Prev: [[Decommissioning Windows Servers]] · Next: [[Server Backups]]

## What is BCDR?
**Business Continuity + Disaster Recovery** - one combined strategy to:
* Keep essential business operations running
* Recover IT systems and data
* Minimize downtime, prevent data loss, keep customer trust
* **Owned by business leaders**; sysadmins play critical roles in it

## Why businesses need it
* **Cyberattacks** (ransomware) · **human error** (Rogers outage, cloud provider outages) · system failures · power/utility outages · supply chain disruptions · **natural disasters** (Edmonton's *Black Friday* tornado, 1987) · health crises

## BC vs DR
| | Business Continuity | Disaster Recovery |
| --- | --- | --- |
| Nature | Keep operations running **during and after** a disruption | **Reactive** - restore IT systems, apps and data after an incident |
| Plans include | **Alternate work locations** (other offices, remote/WFH), **manual processes** (agreed with leadership), **communication plans** (secondary system if phones go down) | **Failover** systems/sites, **backup restoration**, **rebuilding from documentation** (e.g. AD from scratch, maybe with no Internet) |
| Foundation | **Business Impact Analysis** - identifies critical processes and resources; document roles + responsibilities | Documented backup and recovery processes |
| Sysadmin role | Supporting (e.g. remote connectivity) | **Critical** |

## What is a disaster?
An event causing **significant disruption** to IT systems and/or business operations.
| Disaster | Not a disaster (minor incident) |
| --- | --- |
| Data center fire or flood | Single server failure |
| Enterprise-wide ransomware | Short network/application outage |

## Recovery targets
```
 last good backup        disaster          service restored
        |<------ RPO ------->|<------ RTO ------->|
          data you could lose    time you are down
```
* **RPO - Recovery Point Objective:** how much data can we afford to lose? → drives **how often** backups run (hourly backups = up to 1 h lost)
* **RTO - Recovery Time Objective:** how long can we be down? → drives the **method** (failover, restore, rebuild). A 4-hour RTO rules out rebuilding from documentation
* **The business sets the targets; sysadmins make them achievable**

## Backup locations
| | Onsite | Offsite | Cloud |
| --- | --- | --- | --- |
| Protection | Vulnerable to local disasters | Protects against site-specific events | Less control over the hosting environment; may be geo-redundant |
| Recovery speed | **Fastest** | Slower (Internet speed) | **Slowest** - cold storage takes time |
| Cost | **Cheapest** (NAS) | Needs connectivity + extra storage | **Highest**, monthly; cold → hot can cost a lot more |

## 3-2-1 and 3-2-1-1-0
| Digit | Meaning |
| --- | --- |
| **3** | Three copies of the data |
| **2** | Two different media / two geographically separate locations |
| **1** | At least one **offsite or in the cloud** |
| **1** | One **offline, air-gapped or immutable** copy - ransomware goes after backups first and can't encrypt/delete what it can't reach |
| **0** | **Zero errors** after recovery verification - a backup is only useful if it restores |

* Goal: recovery without having to rebuild from documentation (imagine docs that are just screenshots you can't copy-paste...)

## Verify backups and processes
> [!WARNING]
> Never just trust it will work when needed. A backup that **can't be decrypted** (wrong/miscopied password in the docs) may be worse than none - it gives false hope.

* Verify backups run on schedule
* **Test restores**
* Run **tabletop** BC/DR simulations (e.g. *Backdoors & Breaches* by Black Hills Information Security)
* Revisit documented policies and processes regularly - and repeat
