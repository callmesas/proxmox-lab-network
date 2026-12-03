# Isolated Lab Network on Proxmox VE with pfSense

A record of how a separate, firewalled lab network was built on a single Proxmox VE server for security practice.

> **Result:** four lab networks behind a pfSense firewall. Tests from inside the lab reached the internet but not the home network or the Proxmox host, and the setup survived a server reboot.

Home network addresses shown here are examples. In this project the home network is written as `192.168.50.0/24`, because `192.168.1.0/24` is used inside the lab.

## Contents

1. [Environment](#1-environment)
2. [Network design](#2-network-design)
3. [Proxmox bridges](#3-proxmox-bridges)
4. [pfSense virtual machine](#4-pfsense-virtual-machine)
5. [pfSense installation](#5-pfsense-installation)
6. [Management machine](#6-management-machine)
7. [VLANs, interfaces and DHCP](#7-vlans-interfaces-and-dhcp)
8. [Firewall rules](#8-firewall-rules)
9. [Testing](#9-testing)
10. [Startup and backups](#10-startup-and-backups)

## 1. Environment

| Item | Detail |
|------|--------|
| Host | Proxmox VE 9.2, from [proxmox-setup-guide](https://github.com/callmesas/proxmox-setup-guide) |
| Windows template | From [proxmox-windows-template](https://github.com/callmesas/proxmox-windows-template) |
| Firewall | pfSense CE 2.9.2 |

The layout follows the [GOAD on Proxmox guide by Mayfly](https://mayfly277.github.io/posts/GOAD-on-proxmox-part1-install/), adapted for a server behind a home router.

## 2. Network design

```
Internet
   |
Home router (192.168.50.1)
   |
Home network, vmbr0 ------ PC, Proxmox host (192.168.50.210)
   |
pfSense firewall (WAN 192.168.50.220)
   |
   |-- vmbr2 ............ Management   192.168.1.0/24
   |-- vmbr3, VLAN 10 ... Victims      192.168.10.0/24
   |-- vmbr3, VLAN 20 ... Attack       192.168.20.0/24
   |-- vmbr3, VLAN 30 ... Monitoring   192.168.30.0/24
```

pfSense is `.1` on every lab network.

| From | Home network | Internet | pfSense settings page | Other lab networks |
|------|--------------|----------|-----------------------|--------------------|
| Management | Blocked | Allowed | Allowed | Allowed |
| Victims | Blocked | Allowed | Blocked | Attack only |
| Attack | Blocked | Allowed | Blocked | Victims only |
| Monitoring | Blocked | Allowed | Blocked | Blocked |

Victims and Attack can reach each other because many attack exercises need connections in both directions.

## 3. Proxmox bridges

Two bridges were added under **pve01 -> System -> Network -> Create -> Linux Bridge**, followed by **Apply Configuration**.

| Bridge | Comment | VLAN aware | Ports and addresses |
|--------|---------|------------|---------------------|
| `vmbr2` | Lab management | No | None |
| `vmbr3` | Lab VLANs | Yes (`2-4094`) | None |

`vmbr1` was skipped so that the bridge names match the guide.

Each new bridge still received an automatic IPv6 address, which would have let lab machines reach the host. This was disabled by adding a line to each bridge's block in `/etc/network/interfaces`:

```
post-up echo 1 > /proc/sys/net/ipv6/conf/vmbr2/disable_ipv6
```

```
post-up echo 1 > /proc/sys/net/ipv6/conf/vmbr3/disable_ipv6
```

The change was applied and checked:

```bash
ifreload -a
ip addr show vmbr2; ip addr show vmbr3
```

Neither bridge showed an `inet6` line.

> **Watch out**
> - The space in `echo 1 >` matters. Written as `echo 1>`, the value `1` is never saved.
> - A mistake in the `vmbr0` block can cut off access to the web interface.

## 4. pfSense virtual machine

The **Netgate Installer** (AMD64 ISO) was downloaded through [pfsense.org/download](https://www.pfsense.org/download/) and uploaded under **local -> ISO Images**.

| Setting | Value |
|---------|-------|
| VM ID and name | `200`, `pfsense` |
| Guest OS type | Other |
| Machine and BIOS | `i440fx`, SeaBIOS |
| SCSI controller | VirtIO SCSI single |
| Disk | **SCSI**, 32 GiB, Discard and IO thread |
| CPU | type `host`, 4 cores for the install, 2 afterwards |
| Memory | 8192 MiB for the install, 4096 MiB afterwards |

| Network device | Bridge | pfSense name | Role |
|----------------|--------|--------------|------|
| `net0` | `vmbr0` | `vtnet0` | WAN |
| `net1` | `vmbr2` | `vtnet1` | LAN (management) |
| `net2` | `vmbr3` | `vtnet2` | Carries the VLANs |

The Proxmox **Firewall** box was unticked on all three.

> **Watch out**
> - With the guest type **Other**, the disk defaults to **IDE** and has to be changed to SCSI.
> - The order of the network devices decides which one pfSense calls what.

## 5. pfSense installation

| Installer screen | Choice |
|------------------|--------|
| WAN | `vtnet0`, DHCP |
| LAN | `vtnet1`, `192.168.1.1/24`, DHCP `.100` to `.199` |
| Subscription check | **Install CE** |
| File system | ZFS, GPT, stripe on the single disk |
| Version | 2.9.2 |

> **Watch out:** the installer runs from the CD, so the disc should be removed only **after** the VM has restarted or been stopped.

## 6. Management machine

pfSense's web page is reached from the lab side, so a VM was needed there. The Windows template was full-cloned (VM `102`, `mgmt-win`) and its network device moved to `vmbr2` before the first start. It received an address from pfSense, and `https://192.168.1.1` was opened in its browser.

The setup wizard was completed with these values:

| Setting | Value |
|---------|-------|
| Hostname and domain | `pfSense`, `home.arpa` |
| DNS server | `1.1.1.1` |
| WAN | DHCP |
| Block RFC1918 Private Networks (WAN) | Unticked |
| Admin password | Changed from the default |

The WAN sits on a private home network, which is why RFC1918 blocking was unticked. Incoming WAN traffic is still blocked by default.

Two further changes were made:

- **System -> Advanced -> Networking:** **Disable hardware checksum offload** was ticked, for the VirtIO network cards.
- **Interfaces -> WAN:** **IPv6 Configuration Type** was set to **None**.

### Fixed WAN address

The WAN was then moved from DHCP to a fixed address above the router's DHCP range, using option **2** (*Set interface(s) IP address*) in the pfSense console:

| Prompt | Answer |
|--------|--------|
| Interface | WAN |
| IPv4 via DHCP | No |
| Address | `192.168.50.220/24` |
| Upstream gateway | `192.168.50.1`, set as default |
| IPv6 via DHCP6, and IPv6 address | No, and left blank |
| DHCP server on WAN | **No** |

Internet access, name lookup and the home network block were checked again afterwards.

> **Watch out**
> - A DHCP server on the WAN would compete with the home router's.
> - The web page can refuse a gateway address that the earlier DHCP setup already holds. The console option sets it.

## 7. VLANs, interfaces and DHCP

Three VLANs were created on `vtnet2` under **Interfaces -> Assignments -> VLANs**, then assigned and enabled as interfaces.

| VLAN tag | Interface | IPv4 address | IPv6 | DHCP range |
|----------|-----------|--------------|------|------------|
| 10 | `VICTIMS` | `192.168.10.1/24` | None | `192.168.10.100` to `.199` |
| 20 | `ATTACK` | `192.168.20.1/24` | None | `192.168.20.100` to `.199` |
| 30 | `MONITOR` | `192.168.30.1/24` | None | `192.168.30.100` to `.199` |

> **Watch out:** the address mask defaults to `/32` and has to be changed to `/24`.

## 8. Firewall rules

pfSense reads rules from the top down on the interface where traffic arrives, and the first match wins.

An alias named `PRIVATE_NETS` was created under **Firewall -> Aliases** with `10.0.0.0/8`, `172.16.0.0/12` and `192.168.0.0/16`.

### LAN (management)

- A rule was added at the top: **Block**, any protocol, from LAN subnets to the home network (`192.168.50.0/24`).
- The default **IPv6** allow rule was disabled.
- The anti-lockout rule and the default IPv4 allow rule were kept.

### VICTIMS

| # | Action | Protocol | Destination | Description |
|---|--------|----------|-------------|-------------|
| 1 | Pass | TCP/UDP | VICTIMS address, port 53 | Allow DNS |
| 2 | Pass | UDP | VICTIMS address, port 123 | Allow time sync |
| 3 | Pass | ICMP | VICTIMS address | Allow ping to firewall |
| 4 | Block | Any | This Firewall (self) | Block firewall access |
| 5 | Pass | Any | ATTACK subnets | Allow to attack network |
| 6 | Block | Any | `PRIVATE_NETS` | Block private networks |
| 7 | Pass | Any | Any | Allow internet |

The source of every rule is the interface's own subnet.

### ATTACK and MONITOR

**ATTACK** has the same seven rules, with its own address and subnet, and rule 5 pointing to **VICTIMS subnets**.

**MONITOR** has the same rules without rule 5.

> **Watch out**
> - The **Allow internet** rule must stay last.
> - An allow rule with its destination left as **Any**, placed above the blocks, opens everything including the home network.
> - For an alias, the destination type is **Address or Alias**, not **Network**.

## 9. Testing

The management machine was moved onto each network in turn by changing the bridge and VLAN tag on its network device, followed by:

```powershell
ipconfig /release; ipconfig /renew
ping 192.168.50.1; ping 192.168.50.210; ping 1.1.1.1
Test-NetConnection 192.168.10.1 -Port 443
```

The last address was changed to match the network being tested.

| Check | Management | Victims | Attack | Monitoring |
|-------|------------|---------|--------|------------|
| Address received from DHCP | Yes | Yes | Yes | Yes |
| Home router | Blocked | Blocked | Blocked | Blocked |
| Proxmox host | Blocked | Blocked | Blocked | Blocked |
| Internet | Works | Works | Works | Works |
| pfSense settings page | Opens | Blocked | Blocked | Blocked |

From the victim network, the management address `192.168.1.1` did not respond, and name lookup through pfSense worked.

> **Watch out**
> - Traffic **between** the victim and attack networks has not been tested, as it needs a machine on each.
> - `vmbr0` is still the home network. Anything vulnerable belongs on `vmbr3`.

## 10. Startup and backups

- **200 -> Options -> Start at boot** was enabled, because the lab has no network without the firewall.
- The server was rebooted. pfSense started by itself, the bridges still had no IPv6 address, and the lab behaved as before.
- The pfSense VM was backed up under **200 -> Backup -> Backup now** (Snapshot mode, ZSTD). The file was about 1.1 GB.
- A new [host configuration backup](https://github.com/callmesas/proxmox-setup-guide#8-host-configuration-backup) was made, which includes the bridge settings.
- Both were copied off the server.

> **Watch out**
> - Both backups contain passwords or secrets and should never be uploaded anywhere public.
> - A restore of the pfSense backup has not been tested.
