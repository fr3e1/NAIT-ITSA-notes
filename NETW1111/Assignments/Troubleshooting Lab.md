---
cssclasses: [netw1111]
course: NETW1111
module: "Module 4 - Secure Connections"
type: assignment
weight: "/20"
tags: [NETW1111, assignment, troubleshooting, pfsense, nat, dns, ftps, https, lab]
---
# Troubleshooting Lab
Back to [[NETW1111]]

> [!NOTE]
> **Overview**
> **20%**, M4 Days 4-6, due **Dec 15 2026**. The company ran out of addresses on its class C network (`192.168.1.0`), so the manager ("Nait") moved the router and DHCP to a **class B** network (**`172.24.0.0`**), broke access to the server, tried to fix it himself and "rage quit". Give the server a new address and fix every disrupted service - **inside and outside**.
> Builds on the [[Firewall Lab]] (NAT port forwarding on pfSense).

## Setup
* VMs from **SharePoint → Course Materials → NETW1111 → Labs → TSLab** (the zips have their **own extract password** - see the dropbox note; VM passwords are in the handout)
* pfSense router, Windows Server (`web.angrymonkey.com`), Windows client
* Install **nmap** on the Windows client yourself (`nmap.org/download#windows`) for Part 5
* **Don't change the router's WAN/LAN interface IPs.** Other router settings may change
* Expect the manager's "fixes" to have broken extra things along the way

## Addressing (identification - marks lost if wrong)
* **Server:** `172.24.1.X` where **X = last two digits of student ID + 100** (ID …56 → `172.24.1.156`)
* **Client:** statically use the **same 4th octet** on whatever network it's on (`172.24.0.X` on vmnet4)

## Parts and marks
| Part | Deliverable | Marks |
| --- | --- | --- |
| **1 - IP + networking** | Server static IP (1) + `ipconfig` and **`tracert 149.112.121.10`** reaching the Internet (2; 1 if only the gateway) | 3 |
| **2 - Internal services** (client on **vmnet4**) | **HTTPS** `https://web.angrymonkey.com/showmyip.aspx` shows the client's internal IP · **FTPS** FileZilla to `web.angrymonkey.com`, **active** mode, hostname visible in the log, a **transfer** · **DNS** `nslookup web.angrymonkey.com` → `172.24.1.X` | 2 + 2 + 2 |
| **3 - External services** (client on **vmnet8**, DHCP + **static DNS = router WAN IP**) | **`ipconfig /all`** · **HTTPS** `https://www.angrymonkey.com/showmyip.aspx` shows the vmnet8 IP · **FTPS** to `www.angrymonkey.com`, **passive** mode visible, a transfer · **DNS** `nslookup www.angrymonkey.com` → the server's **external** IP | 2 + 2 + 2 + 2 |
| **4 - NAT rules** | pfSense NAT summary with **HTTPS, FTPS, DNS** all redirected; each rule **described with your NAIT username** | 3 |
| **5 - Scanning** | `nmap -sV <router WAN IP>` from the vmnet8 client showing the services + versions | 1 |

* Partial credit: HTTPS by IP but not URL = 1; FTPS connects but transfer fails = 1; DNS answers but wrong record = 1
* Submit with the **Troubleshooting Lab Submission** template (one heading per screenshot: Tracert, HTTPS, FTPS, DNS, IPconfig, HTTPS-ext, FTPS-ext, DNS-ext, NAT, Scanning)

## Where to look
*Study checklist built from the scenario - not part of the handout.*

| Symptom | Check |
| --- | --- |
| Server unreachable / no Internet | Static IP, **mask** (`/16` for class B), **gateway** = router LAN IP, DNS server |
| URL fails but IP works | DNS **A record** for `web` in `angrymonkey.com` still points at the old `192.168.1.x` |
| HTTPS cert/name errors | IIS **site bindings** (IP-specific binding on the old address?), certificate name |
| FTPS fails | IIS FTP site binding/IP, **passive port range** + **external IP** for passive, SSL settings, Windows Firewall |
| External access fails | pfSense **NAT port forwards** (443, 21 + passive range, 53) still targeting the **old** internal IP, linked firewall rules, WAN rules |
| External name wrong | External zone/record for **`www`** must resolve to the router's **WAN** address |

```powershell
ipconfig /all
tracert 149.112.121.10
nslookup web.angrymonkey.com
Test-NetConnection web.angrymonkey.com -Port 443
nmap -sV <WAN-IP>
```
See also [[DNS]], [[FTP]], [[HTTP]], [[TLS]], [[Firewalls]], [[Subnetting]]
