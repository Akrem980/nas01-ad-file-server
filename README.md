# nas01: a domain-joined NAS for an Active Directory lab

A small file server (NAS) built on an Ubuntu VM and attached to the `akrem.local` Active Directory lab. The goal is for AD users and groups to control access to the shared folders.

> **Status: work in progress.** The network, DNS, time sync and storage layers are built and verified. The Samba domain join, the shares and the client tests are still in progress (see [Status](#status)). This README only claims results that were actually checked.

**Companion repo:** the Active Directory lab itself (domain controller, client, domain join) is documented in [the AD lab repo](https://github.com/Akrem980/active-directory-home-lab). Replace this link with the real one.

---

## Lab overview

| Machine | Role | OS | Host-only address |
|---|---|---|---|
| `DC01` | Domain controller, DNS | Windows Server | 192.168.56.10 |
| `client1` | Domain client | Ubuntu | 192.168.56.101 |
| `nas01` | File server (this repo) | Ubuntu 22.04 LTS | 192.168.56.2 |

- Hypervisor: VirtualBox.
- Domain: `akrem.local` (NetBIOS name `AKREM`).
- Every VM has **two adapters**: a host-only adapter (the lab network, `192.168.56.0/24`) and a NAT adapter for internet access. The NAT addresses (`10.0.3.x`) are private to each VM and are **not reachable from other VMs**. Several problems in this project came from forgetting that (see [Troubleshooting log](#troubleshooting-log)).

```
            VirtualBox host-only network 192.168.56.0/24
   +-----------+          +-------------+          +-----------+
   |   DC01    |          |   client1   |          |   nas01   |
   | .10  AD   |<-------->|    .101     |<-------->|    .2     |
   | DNS, KDC  |          |  domain PC  |          | Samba     |
   +-----+-----+          +------+------+          +-----+-----+
         |                       |                       |
        NAT                     NAT                     NAT   (internet only,
      10.0.3.x                10.0.3.x                10.0.3.x     private per VM)
                                                          |
                                                    /dev/sdb1 -> /srv/nas
```

## Status

| Layer | State |
|---|---|
| VM, hostname, static addressing | Done |
| DNS: one resolver, correct A records | Done |
| DNS: SRV records (`_ldap._tcp`) seen from nas01 | **In progress** (blocks the Samba join) |
| Time sync (needed for Kerberos) | Working; DC01 drifts after "save machine state" (see lessons) |
| Storage: ext4 disk at `/srv/nas`, mounted via `fstab`, reboot-tested | Done |
| Samba configuration (`smb.conf` `[global]`, checked with `testparm`) | Done |
| Domain join with Samba (`net ads join`) | **In progress** |
| Winbind identity lookups (`nsswitch.conf`) | Not started |
| Shares and permissions tied to AD users and groups | Not started |
| Firewall | Not started |
| Tests from `client1` and `DC01` | Not started |

---

## 1. Network

`nas01` has a static address on the host-only adapter, DNS pointing only at `DC01`, and a NAT adapter that is **not allowed to supply DNS servers**.

```yaml
# /etc/netplan/01-netcfg.yaml  (example; check your interface names with `ip a`)
network:
  version: 2
  ethernets:
    enp0s3:                 # host-only: the lab network
      dhcp4: false
      addresses:
        - 192.168.56.2/24
      nameservers:
        addresses:
          - 192.168.56.10   # DC01
        search:
          - akrem.local
    enp0s8:                 # NAT: internet only
      dhcp4: true
      dhcp4-overrides:
        use-dns: false      # without this, the NAT DHCP server adds its own DNS
```

Checks: `ip a`, `ip route` (exactly one default route, via the NAT adapter), `resolvectl status` (only `enp0s3` lists a DNS server), `ping 192.168.56.10`.

The hostname is `nas01`. Windows computer names (NetBIOS) are limited to 15 characters, and the default VirtualBox hostname (`nas01-VirtualBox`) is 16.

## 2. DNS

The DC must publish **only** its host-only address.

- On `DC01`, the NAT adapter must have *Register this connection's addresses in DNS* unticked.
- Remove any leftover `10.0.3.x` A records and the matching IPv6 AAAA records from the `akrem.local` zone, `DomainDnsZones` and `ForestDnsZones`.
- A manual A record for `nas01` (192.168.56.2) exists in the `akrem.local` zone.

Verify from nas01 (the second command bypasses nas01's local resolver):

```bash
resolvectl flush-caches
nslookup akrem.local 192.168.56.10      # should return only 192.168.56.10
nslookup nas01.akrem.local              # should return only 192.168.56.2
```

## 3. Time (Kerberos)

Kerberos rejects tickets when two machines' clocks differ by more than about 5 minutes. Compare in **UTC**, never in the wall-clock time shown on each screen:

```bash
date -u '+%F %T'                        # on Linux
timedatectl                             # synchronized: yes, NTP service: active
```
```powershell
(Get-Date).ToUniversalTime()            # on the Windows DC
```

Notes:
- `DC01` was set to the Pacific time zone while showing Tunisian local time, so its UTC was 9 hours off. Fix: set the zone to `W. Central Africa Standard Time` (UTC+1, no daylight saving), then set the clock. `Set-Date` takes **local** time.
- `DC01`'s time source is its local CMOS clock, so nothing corrects it after a VM is paused or saved.
- `client1` runs `chrony`. The default `makestep 1 3` only allows stepping the clock during the first 3 updates after chrony starts, so a big error stays. One-off fix: `sudo chronyc makestep`.

## 4. Storage

A second 10 GiB virtual disk holds the shared data, separate from the OS disk.

```bash
lsblk -f                                # confirm the empty disk is /dev/sdb (never touch /dev/sda)
sudo fdisk /dev/sdb                     # new GPT table, one partition using the whole disk
sudo mkfs.ext4 -L nasdata /dev/sdb1     # format the partition, not the whole disk
sudo mkdir -p /srv/nas
sudo mount /dev/sdb1 /srv/nas
```

Make the mount permanent with the partition's UUID (`sudo blkid /dev/sdb1`) in `/etc/fstab`:

```
UUID=<uuid-of-sdb1>  /srv/nas  ext4  defaults,nofail  0  2
```

`nofail` lets the machine boot even if the data disk is missing. Test before rebooting:

```bash
sudo umount /srv/nas
sudo mount -a                           # must print nothing
findmnt --verify
df -h /srv/nas
```

Reboot test: after a normal restart, `/srv/nas` is mounted without any manual step.

## 5. Samba configuration

Design choice: **Samba with Winbind** as the domain member, using the `rid` idmap backend, instead of keeping the `sssd` setup used on `client1`. Reasons: it is the documented route for a file server, and it keeps a single source of Unix user IDs on the server. Running `sssd` and `winbind` side by side would give the same AD user two different UIDs.

```ini
# /etc/samba/smb.conf  ([global] only; no shares yet)
[global]
   workgroup = AKREM
   realm = AKREM.LOCAL
   security = ads
   server role = member server

   # default domain: must not overlap with the AKREM range
   idmap config * : backend = tdb
   idmap config * : range = 3000-7999

   # AD domain: deterministic IDs computed from the account RID
   idmap config AKREM : backend = rid
   idmap config AKREM : range = 100000-999999

   winbind use default domain = yes
   template shell = /bin/bash
   template homedir = /home/%D/%U
```

`testparm` reports `Loaded services file OK` and `Server role: ROLE_DOMAIN_MEMBER`.

Planned domain join (not yet verified in this repo; see Status):

```bash
sudo net ads join -U Administrator --no-dns-updates
sudo net ads testjoin                   # expected: Join is OK
```

`--no-dns-updates` is used because `nas01` has two adapters and the NAT address must never be published in DNS.

---

## Troubleshooting log

| # | Symptom | Cause | Fix |
|---|---|---|---|
| 1 | First netplan draft would not work | `nas01` had `DC01`'s address; DNS and a default route pointed at `192.168.56.1` | Static `192.168.56.2/24`, DNS `192.168.56.10`, no gateway on the host-only adapter |
| 2 | `ping dc01.akrem.local` "worked" | The name resolved to `10.0.3.15`, `nas01`'s own NAT address: it pinged itself | Look at the reply's source address and time (about 0.02 ms is a giveaway) and ping the IP directly |
| 3 | `nslookup akrem.local` returned three addresses | `DC01`'s NAT adapter registered itself in DNS | Untick *Register this connection's addresses in DNS* on the NAT adapter; delete the stale A/AAAA records in all zones |
| 4 | `resolvectl status` showed a second DNS server on the NAT interface | `dhcp4-overrides` missing from the netplan file in use | Added `dhcp4-overrides: use-dns: false` under the NAT interface |
| 5 | Domain join failed with a generic permissions error | Clock skew: `DC01` was 9 hours off (wrong time zone) | Corrected the zone, then the clock |
| 6 | `client1` clock 10 hours behind, "synchronized: no" | `chrony` running with `makestep 1 3` | `sudo chronyc makestep` |
| 7 | Join failed again with `Clock skew too great` after the VMs had been saved for days | "Save the machine state" freezes the guest clock; `DC01` has no external time source | Set `DC01`'s clock again; shut VMs down normally instead of saving state |
| 8 | Hostname too long for NetBIOS | `nas01-VirtualBox` is 16 characters | `hostnamectl set-hostname nas01` and update the `127.0.1.1` line in `/etc/hosts` |
| 9 | `apt --fix-broken install` refused to run | An interrupted package operation left `perl-modules-5.34` half installed | `sudo dpkg --configure -a`, then reinstall the broken package |
| 10 | `net ads join` said the host is not a member server | `server role` was set to `ROLE_DOMAIN_MEMBER` (the label `testparm` prints), which is not a valid value; later `workgroup`, `realm` and `security` lines were missing | Use `member server`; restore the three lines inside `[global]`; recheck with `testparm` |
| 11 | `realm leave` printed nothing and the realm stayed configured | The realm name was not given | `sudo realm leave -v akrem.local` |

---

## Verification checklist

```bash
# network
ip a; ip route; resolvectl status
nslookup akrem.local 192.168.56.10
# time
timedatectl; date -u '+%F %T'
# storage
lsblk -f; df -h /srv/nas; findmnt --verify
# samba (once the join works)
testparm -s
sudo net ads testjoin
wbinfo -u | head
id <domain-user>
```

## Roadmap

- [ ] Fix SRV record resolution from `nas01`, then complete the Samba join
- [ ] Add `winbind` to `nsswitch.conf` and start `smbd`, `nmbd` and `winbind`
- [ ] Shares: one personal folder per user and one shared folder per group
- [ ] Permissions tied to AD groups (POSIX ACLs on `/srv/nas`)
- [ ] Firewall: only the ports a file server needs
- [ ] Tests from `client1` and `DC01`: an allowed user reads and writes; a user without rights is refused
- [ ] Make `DC01` take its time from an external source

## Lessons learned

- Compare clocks in UTC.
- Read ping replies: the source address and the latency show whether a packet left the VM.
- After changing DNS, flush the cache **and** query the DNS server directly, so you know which side is wrong.
- A VM with a NAT adapter and a host-only adapter needs care in three places: what it registers in DNS, which DNS servers DHCP gives it, and its default routes.
- "NTP service: active" does not mean synchronized.
- Shut the VMs down normally. "Save machine state" leaves guest clocks stale on resume.
- Take a VirtualBox snapshot before risky changes such as a domain rejoin.

## Suggested repo layout

```
nas01/
├── README.md
├── configs/
│   ├── netplan-01-netcfg.yaml
│   ├── smb.conf
│   └── fstab.snippet
└── docs/
    └── troubleshooting.md
```
