---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 4 - Server Lifecycle"
source: "Lesson 12a - Decommissioning Windows Servers.pptx"
tags: [SYSA1010, decommissioning, compliance, archival, storage-tiers]
---
# Decommissioning Windows Servers
Back to [[SYSA1010]] · Prev: [[File Copying with Robocopy]] · Next: [[Business Continuity and Disaster Recovery]]

## Why it matters
* **Security** - old hardware/OS carry unpatched or undisclosed vulnerabilities
* **Cost** - old gear is less power-efficient and less dense (3.5" HDDs vs 2.5" SSD/M.2). E.g. 25 × 2U servers = 50U = **2 racks** of co-lo space; 25 × 1U = 25U = **1 rack** (typical rack = 42U)
* New hardware: similar specs for less, or more for the same budget
* **Compliance** with lifecycle policies · **modernizes** the environment
* Prevents **shadow IT** - unmanaged or forgotten systems

## Preparation
* **Inventory** hardware and software - roles, configs, data locations, third-party installs
* **Notify** stakeholders (+ reminders) per the IT notification policy, in **their** language (see [[Migrating Roles and Services#Notifications]])
* **Schedule** downtime
* **Back up** critical data, configurations and roles
* **Plan for rollback** - an exit plan, because things don't always go smoothly

## The process
1. **Migrate** data (to archive or active storage), roles and configurations
2. **Remove roles and features** - Server Manager, PowerShell or DISM
3. **Demote** domain controllers
4. **Securely erase** disks and dispose of hardware (see [[Server Lifecycle Management#Decommissioning details]])
5. **Update configurations** - continuously, as each role moves
6. **Document** changes - continuously, not at the end (budget the time into the work)

## Compliance and retention
| Law / framework | Covers |
| --- | --- |
| **CRA** | Financial records kept **at least 6 years** |
| **PIPEDA** (federal) | Personal info in private organizations - except provinces with substantially similar laws (**AB, BC, QC**) |
| **PIPA** (Alberta) | Alberta's substantially similar private-sector privacy law |
| **GDPR** (EU) | Applies to data about EU citizens, even in Canada |
| **PCI-DSS** | Organizations handling credit cards |
| **NIST CSF** | Flexible cybersecurity framework; aligns well with PIPEDA/PIPA |
* Privacy laws: keep personal information **only as long as the business needs it**

## Data archival
* Reduces data on production servers → faster migrations and audits
* Meets compliance; usually lower-cost **cold** storage
* Archived data must be **indexed and documented**, follow retention policies and data governance, and be reviewed periodically

## Storage tiers
| Tier | Media | Cost / latency | Use |
| --- | --- | --- | --- |
| **Hot** | Fast SSDs, premium cloud | Highest cost/GB, lowest latency | Frequently accessed/real-time data; **hypervisors, AD, databases** |
| **Warm** | HDDs, hybrid SSD-HDD, mid-tier cloud | Balanced | Occasionally accessed, too important to archive |
| **Cold** | Tape, archival cloud | Lowest cost, highest latency (hours-days) | Rarely accessed, archives, compliance. May be **offline** (vault) |
