---
cssclasses: [netw1111]
course: NETW1111
module: "Module 4 - Secure Connections"
type: assignment
weight: "/10"
tags: [NETW1111, assignment, wireless, tls, ssh, sftp]
---
# Wireless Assessment
Back to [[NETW1111]]

> [!NOTE]
> **Overview**
> Final assessment for Module 4 (**M4 Day 7**), out of **10**, dropbox closes **Dec 10 2026, 2:50 PM** (end of that class). The handout is given in class - the questions below come from the **Brightspace rubric**, so you know what to prove.

## What the rubric checks
| # | Deliverable | Pass = |
| --- | --- | --- |
| Q1 | `ipconfig /all` screenshot on the **host** | An IP in the wireless AP's range (you're connected to the class AP) |
| Q2 | 802.11 / security protocol | Image clearly shows the **security protocol** the client uses (e.g. WPA2/WPA3 - `netsh wlan show interfaces`) |
| Q3 | Radio frequency | Correct band (**2.4 GHz vs 5 GHz** - see channel / radio type) |
| Q4 | Symmetric encryption | Correct cipher (**AES-CCMP** for WPA2/WPA3 vs TKIP) |
| Q5 | TLS certificate | Image of the certificate details **+ its expiration date** |
| Q6a | Certificate transferred | Certificate downloaded to your machine |
| Q6b | …using **SCP** | The transfer used `scp` (not another method) |
| Q7 | Cert installed | Certificate installed so the **browser** trusts it |
| Q8 | SFTP upload | A **self-named** copy of the cert uploaded to the router with **SFTP + FileZilla** |
| Q9 | Remote `whoami` | A remote `whoami` executed on the router (e.g. `ssh user@router whoami`) |

## Commands worth having ready
```powershell
ipconfig /all
netsh wlan show interfaces        # SSID, radio type (802.11ac/ax), band/channel, authentication, cipher
scp user@ROUTER:/path/cert.crt .  # Q6
certmgr.msc / certlm.msc          # Q7 - import into Trusted Root Certification Authorities
ssh user@ROUTER whoami            # Q9
```

Study: [[Wireless]], [[TLS]], [[SSH]] (SCP/SFTP, keys, remote commands)
