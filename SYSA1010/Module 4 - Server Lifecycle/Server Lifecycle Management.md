---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 4 - Server Lifecycle"
source: "Lesson 11a - Server Lifecycle Management (new).pptx"
tags: [SYSA1010, lifecycle, reliability, availability]
---
# Server Lifecycle Management
Back to [[SYSA1010]] · Prev: [[Server Documentation]] · Next: [[RAID]]

> [!NOTE]
> Server lifecycle management = **planning, deploying, maintaining and retiring** server infrastructure. Replacement starts the cycle again.

```mermaid
flowchart LR
    P[1. Plan] --> Pr[2. Procure] --> D[3. Deploy] --> M[4. Maintain] --> Mo[5. Monitor] --> R[6. Retire]
    R -. replacement .-> P
    M <--> Mo
```
* Maintenance and monitoring are often combined - the activities go hand in hand

## The six phases
| Phase | What it covers | Key question | Typical output |
| --- | --- | --- | --- |
| **Planning and Design** | Business requirements (future, not just today; upgrade or replace?), **capacity** for growth, architecture (bare metal vs virtual, single vs clustered), security/compliance/**data sovereignty**, budget (do we need - and can we afford - five nines?) | Will this server still meet our needs in **five years**? | Requirements, capacity plan, budget |
| **Procurement** | Vendor (Lenovo, Dell, HPE, SuperMicro, or procurement specialists like TD Synnex / Ingram Micro), **warranty/support** (4-hour vs 2 business days; who swaps parts?), licensing (Windows Server via **volume licensing**), lead time (**2-4 weeks**), assembled or not | Can we get the right hardware, with the right support, when we need it? | Quote, PO, support contract |
| **Deployment and Configuration** | Rack rails + mounting, **RAID or JBOD**, **out-of-band management** (IPMI, HP **iLO**, Dell **iDRAC**), firmware updates, OS install, **baseline** config (management tools, base security) | Is every server built, configured and secured the **same way**? | Built server, baseline config |
| **Maintenance** | Patching (OS, **firmware**, drivers), health checks (drive write limits, CPU hours), **backup/DR validation** (test restores!), capacity checks (maxed → back to planning) | Is it patched, healthy and **recoverable**? | Patch records, tested restores |
| **Monitoring** | Alerts on sustained high utilization / I/O, **predictive failure** analysis, **SLA** monitoring (uptime, response, data access times) | Will we know about a problem **before our users do**? | Alerts, SLA reports |
| **Decommissioning** | Migrate workloads first, migrate/archive/delete data (back up first), **secure wipe**, **destruction** + certificate, recycling/resale rules, lawful disposal | Is the data gone for good, and the hardware handled lawfully? | Certificate of destruction, updated inventory |

### Decommissioning details
* Secure wipe standards: **ITSP.40.006** (Canada - Canadian Centre for Cyber Security) or **NIST SP 800-88** (US). Is encryption-at-rest in use?
* Physical destruction: shredder, drill press, sledgehammer (wear goggles) → **certificate of destruction**
* Drives that held sensitive data **can't be resold** - archive or destroy per policy and law
* Computers contain toxic materials → follow local disposal laws, never the trash
* More in [[Decommissioning Windows Servers]]

## Reliability metrics
| Metric | Meaning | Applies to |
| --- | --- | --- |
| **MTTF** - Mean Time To Failure | Average time until a **non-repairable** part fails | SSDs, HDDs |
| **MTBF** - Mean Time Between Failures | Average run time of a **repairable** part between failures | RAID cards, RAM, PSUs, fans |
| **MTTR** - Mean Time To Repair | Average **downtime per repair** - incl. sourcing parts and vendor response | |

## Availability and the nines
**Availability = MTBF / (MTBF + MTTR)** - e.g. 10,000 / (10,000 + 4) = **99.96%**

| Availability | Name | Downtime / year |
| --- | --- | --- |
| 99% | Two nines | ~3.65 days (87.6 h) |
| 99.9% | Three nines | ~8.76 hours |
| 99.99% | Four nines | ~52.6 minutes |
| 99.999% | **Five nines** | ~5.26 minutes |

> [!IMPORTANT]
> Every extra nine costs more (redundancy, spares, support). **Shortening MTTR raises availability as much as lengthening MTBF** - that's what a good support contract buys.

## The bathtub curve
| Stage | Failure rate | Response |
| --- | --- | --- |
| **Early failures** | High - defective parts fail soon after install | **Burn-in** and test at deployment |
| **Useful life** | Low and steady | Patching and monitoring |
| **Wear-out** | Climbing as parts age | **Replace before** this point |

## Server lifespan
* Typically **5-8 years** (vendor reports vary; OEM guidance may differ from your experience)
* Vendor support availability drives lifespan - **no vendor support = long repairs**
* Don't run a **critical business function** on unsupported hardware - aim to replace before failure

## Tracking servers (asset inventory / CMDB)
* **Record:** hostname, role, owner (team/department), serial + asset tag, location (DC, rack, slot), OS/firmware/patch level, purchase date, **warranty and support expiry**, licensing
* **Why:** know when contracts end, budget replacements before failure, find the owner before changing/retiring, show patch/compliance status in audits, **prove which drives were wiped or destroyed**

## Scenario - the unsupported file server
> A 7-year-old department file server, out of warranty for 2 years. A PSU fails and the vendor has no spare.

* Missed phases: planning (lifespan), procurement (support contract), maintenance/monitoring (no replacement plan)
* A support contract would have capped **MTTR** (e.g. 4-hour parts)
* Replacement plan: new hardware sized for 5 years, support contract, migration plan ([[Migrating Roles and Services]]), decommissioning of the old box
