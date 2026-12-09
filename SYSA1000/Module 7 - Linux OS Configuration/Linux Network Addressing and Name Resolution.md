---
cssclasses: [sysa1000]
course: SYSA1000
module: "Module 7 - Linux OS Configuration"
source: "SYSA1000 - Linux Config - Network Addressing and Name Resolution.pptx"
tags: [SYSA1000, linux, ubuntu, netplan, dns, resolvectl]
---
# Linux Network Addressing and Name Resolution
Back to [[SYSA1000]] · Prev: [[File and Directory Permissions]] · Windows version: [[Network Addressing and Name Resolution]]

## Same four values, different tools
| Value | Example | Windows | Ubuntu |
| --- | --- | --- | --- |
| Address + prefix | `192.168.202.34/24` | `ipconfig` | `ip -br addr` |
| Default gateway | `192.168.202.2` | `ipconfig` | `ip route` → `default via ...` |
| Name server | `192.168.202.2` | `ipconfig /all` | `resolvectl status` |

```bash
ip -br addr     # one line per interface: name, state, addresses (ens33 = Ethernet, lo = loopback)
ip route        # "default via 192.168.202.2 dev ens33 ..."
```

## DHCP on VMware NAT
* DHCP lends an address for a **lease** (DISCOVER → OFFER → REQUEST → ACK, see [[DHCP]])
* On VMware's NAT network (vmnet8) **VMware's own DHCP server** hands out addresses and gives **`.2` as gateway and DNS**
* The range is in **Virtual Network Editor → vmnet8 → DHCP Settings** - a **static address must sit outside it**

## netplan and renderers
* Ubuntu writes network settings in **netplan** YAML files; netplan hands them to a **renderer**
  * **NetworkManager** - Ubuntu Desktop
  * **systemd-networkd** - Ubuntu Server examples
* netplan is Ubuntu's own tool (Debian does it differently)

### Files, order, permissions
* Reads every `.yaml` in `/lib/netplan` (= `/usr/lib/netplan`), `/etc/netplan`, `/run/netplan`
* **Dictionary order** across all of them: `00` → `01` → `90` → `99`
  * A later **single value** replaces an earlier one; a later **list adds** to the earlier list (can add an address, can't remove one)
* Ubuntu Desktop 26.04 has `00-installer-config.yaml`, `01-network-manager-all.yaml` and a `90-NM-<id>.yaml` (NetworkManager's saved connection - still asks for DHCP)
* → name your static file **`99-...`** so it's read last. Numbered below 90, ens33 ends up with **both** the static and a DHCP address
* Files can hold secrets (VPN keys, Wi-Fi passwords) → **root, mode 600**
```bash
sudo chmod 600 /etc/netplan/99-1234.yaml
```
* Too open → warning (not error): *Permissions for /etc/netplan/99-1234.yaml are too open. Netplan configuration should NOT be accessible by others*

### YAML rules
* *YAML Ain't Markup Language* - **indentation is the structure**
* Indent with **spaces, never Tab**
* `key: value` needs colon **+ space**
* Lists: `- item` (dash + space) or `[a, b]`

## Static address file
```yaml
# sudo nano /etc/netplan/99-1234.yaml   (student ID ending 1234 -> .34)
network:
  version: 2
  renderer: NetworkManager
  ethernets:
    ens33:
      dhcp4: false
      dhcp6: false
      addresses:
        - 192.168.202.34/24
      routes:
        - to: default
          via: 192.168.202.2
      nameservers:
        addresses: [192.168.202.2]
```
* `dhcp4: false` is what makes the static address the **only** one
* `to: default` = every destination with no other route; `via:` lines up exactly with `to:`
* `gateway4:` (older guides) is **deprecated**

### More than one address
```yaml
      addresses:
        - 192.168.202.60/24
        - 192.168.202.61/24
      # or: addresses: [192.168.202.60/24, 192.168.202.61/24]
```
* Extra addresses are static - an interface gets only **one** DHCP address

## Applying
```bash
sudo netplan try      # applies, asks "Do you want to keep these settings?", 120 s countdown
                      # Enter -> "Configuration accepted"; nothing -> "Reverting."
sudo netplan apply    # applies at once, no way back
```
> [!TIP]
> Use `netplan try` on anything you reach over the network - a mistake can't lock you out. After a revert, check with `ip -br addr` (rollback isn't guaranteed). No need to `apply` after an accepted `try`.

* On Ubuntu Desktop three lines may print (*systemd-networkd is not running...*, *Failed to reload network settings...*, *Falling back to a hard restart...*) - a known netplan bug, **not an error**
* A YAML mistake names file:line:column (`99-1234.yaml:7:7: Invalid YAML: inconsistent indentation`) and **nothing** is applied

## Test in order
```bash
ping -c 4 192.168.202.2   # 1. gateway (own network)
ping -c 4 8.8.8.8         # 2. way out to the Internet
ping -c 4 dns.google      # 3. a name (needs DNS)
```
The **first test that fails** shows where the problem is. (`-c` = count; Linux ping otherwise runs forever)

## Name resolution
* Order set by the `hosts:` line of **`/etc/nsswitch.conf`**: `files mdns4_minimal [NOTFOUND=return] dns` → **`/etc/hosts` wins over DNS**
* **systemd-resolved** answers lookups and caches them; its **stub** listens on **`127.0.0.53`**
* `/etc/resolv.conf` is a **symlink** → `/run/systemd/resolve/stub-resolv.conf`, which names `nameserver 127.0.0.53`

> [!WARNING]
> `127.0.0.53` in resolv.conf is **not** a wrong DNS server - it's the local stub. The real servers are in `resolvectl status`. Editing resolv.conf by hand doesn't last; a lasting DNS server goes in the netplan file under `nameservers`.

```bash
resolvectl status            # DNS in use, global + per link
resolvectl status ens33      # DNS Servers: 192.168.202.2
resolvectl query nait.ca     # look up via systemd-resolved
getent hosts nait.ca         # look up like ordinary programs (incl. /etc/hosts)
resolvectl flush-caches      # empty the cache
```

## Back to automatic / what survives a reboot
```bash
sudo rm /etc/netplan/99-1234.yaml
sudo netplan apply           # 90-NM file takes over again -> DHCP
ls /etc/netplan
```
* netplan files **persist** - read every boot
* `sudo ip addr add ...` changes the **running** system only - a reboot undoes it
