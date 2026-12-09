---
cssclasses: [sysa1010]
course: SYSA1010
module: "Module 4 - Server Lifecycle"
type: assignment
tags: [SYSA1010, assignment, migration, fsmo, dhcp, dns, file-shares]
---
# Assignment 4 - Server Lifecycle
Back to [[SYSA1010]]

> [!NOTE]
> **Objective**
> Migrate a Windows Server 2019 domain controller (**`YourInitials-SRV1`**) to a newer server (**`YourInitials-SRV2`**): AD DS + FSMO roles, DHCP, DNS and file shares, then prove each step with screenshots. Out of **80**, due Dec 4 2026.
> The Brightspace dropbox only carries the **rubric** - the steps are Module 4's exercises ([[Migrating Roles and Services]], [[File Copying with Robocopy]]).

## Document format (9)
* **Cover page:** assignment name, student name, section, course code, instructor name, due date
* **Structure:** correct file name + format, **Table of Contents** (entries for every item), cover page

## Active Directory migration (33)
| Screenshot | Must show |
| --- | --- |
| **Domain Controllers OU** | Domain `YourInitials-SYSA1010.assignment`, **only 2 DCs** (SRV1, SRV2), **both GC** (global catalog) |
| **Server OS** | SRV1 = **Windows Server 2019 Standard**; SRV2 = **2022 or 2025 Standard** (Datacenter loses a mark) |
| **Pre-transfer FSMO** | SRV1 holds **all five** roles (`netdom query fsmo`) |
| **Post-transfer FSMO** | SRV2 holds **all five** roles |
| **SRV1 Local Server** | Name, domain, **2 IP addresses** |
| **SRV2 Local Server** | Name, domain, IP **one above** one of SRV1's |
| **DHCP scope options** | **Only 3** options: Router `192.168.204.254`, DNS = **only SRV2's IP**, domain name `YourInitials-SYSA1010.assignment` |

## DHCP migration (20)
| Screenshot | Must show |
| --- | --- |
| **SRV1 before** | IPv4 enabled (authorized), **3 scopes**: `10.100.<ID>.<ID>` and `10.200.<ID>.<ID>` (named with your name), `192.168.204.0` named **Assignment Network** - **1 disabled, 2 enabled** |
| **SRV2 initial** | IPv4 enabled (authorized), **no scopes** |
| **Manage Authorized Servers** | **Only SRV2** listed (SRV1 deauthorized) |
| **SRV2 after** | Same 3 scopes, same enabled/disabled state, IPv4 enabled |
| **Workstation** | DHCP address in `192.168.204.0/24`, **DHCP server = SRV2** (`ipconfig /all`) |

## DNS migration (9)
| Screenshot | Must show |
| --- | --- |
| **SRV2 zones** | On SRV2: `_msdcs.YourInitials-SYSA1010.assignment` (AD-integrated), **`YourName.assignment`** (standard primary **or** AD-integrated), `YourInitials-SYSA1010.assignment` (AD-integrated) |
| **YourName.assignment** | **4 records**: SOA = SRV2, NS = SRV2, first **A** record in `10.100.<ID>.0/24`, last **A** record in `10.200.<ID>.0/24` |

## File share migration (6)
| Screenshot | Must show |
| --- | --- |
| **SRV1 shares** | **Only** `NETLOGON`, `SYSVOL` |
| **SRV2 shares** | **Only** `NETLOGON`, `SYSVOL`, **`YourInitialsShared`** - server name visible under volume |

> [!TIP]
> Order that matches the rubric: snapshot both → screenshots of SRV1 "before" → promote SRV2 → transfer FSMO → DHCP backup/unauthorize/restore/authorize → DNS zone (integrate or export/import, then fix SOA/NS to SRV2) → robocopy `/COPYALL` + recreate the share on SRV2, remove it from SRV1 → workstation `ipconfig /renew`.
