# Wazuh Deployment Log (Phase 2)

Running record of every change made to build the Wazuh VM, so the lab can be rebuilt identically. Each step was approved by the owner before it was carried out.

| Step | Date | What | Status |
|---|---|---|---|
| 1 | 2026-11-12 | Download Ubuntu Server ISO | ✅ Done |
| 2 | 2026-11-12 | Create SOCForge host-only network | ✅ Done |
| 3 | 2026-11-12 | Create `socf-wazuh` VM | ✅ Done |
| 4 | 2026-11-12 | Install Ubuntu Server | ✅ Done |
| 4b | 2026-11-20 | Snapshot `01-ubuntu-clean-updated` (VM powered off) | ✅ Done |
| 5 | 2026-11-20 | Install Wazuh 4.14 all-in-one (`wazuh-install.sh -a`) | ✅ Done |
| 6 | 2026-12-17 | Health check (CLI) ✅ · dashboard login ⏳ | 🔄 In progress |
| 7 | — | Snapshot | — |

---

## Step 1 — Ubuntu Server ISO

- **File:** `ubuntu-24.04.5-live-server-amd64.iso` (4,080,486,400 bytes)
- **Source:** https://releases.ubuntu.com/24.04/
- **Stored at:** `D:\SOCForge-VMs\ISO\`
- **Integrity:** SHA256 `97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8`, which **matches** the official `SHA256SUMS` file.
- **Note:** the campus network blocked certificate-revocation servers, so curl needed `--ssl-revoke-best-effort`. Integrity was confirmed by the checksum match.

## Step 2 — Host-only network

Created through VirtualBox → File → Tools → Network Manager → Host-only Networks → Create.

| Setting | Value |
|---|---|
| Adapter | `VirtualBox Host-Only Ethernet Adapter #2` |
| Host IP | 192.168.60.1 |
| Mask | 255.255.255.0 |
| DHCP server | Disabled |

The existing `192.168.56.0/24` adapter (used by other projects) was not modified.

**Equivalent CLI** (admin prompt expected on Windows):
```
VBoxManage hostonlyif create
VBoxManage hostonlyif ipconfig "VirtualBox Host-Only Ethernet Adapter #2" --ip 192.168.60.1 --netmask 255.255.255.0
```
**Rollback:** Network Manager → select adapter → Remove.

## Step 3 — `socf-wazuh` VM

Created through the VirtualBox "New Virtual Machine" wizard. Unattended installation was **disabled** so the OS install is done by hand.

| Setting | Value |
|---|---|
| OS type | Ubuntu 24.04 LTS (64-bit) |
| Config file | `D:\SOCForge-VMs\socf-wazuh\socf-wazuh.vbox` |
| vCPU / RAM | 4 / 8192 MB |
| Firmware | BIOS |
| Disk | `socf-wazuh.vdi`, 50 GB dynamically allocated, SATA port 0 |
| Optical | Ubuntu ISO on IDE primary |
| NIC 1 | Host-only → `VirtualBox Host-Only Ethernet Adapter #2` |
| NIC 2 | NAT (**connected only during Phase 2 installs**) |
| Audio | Off |

**Equivalent CLI** (for rebuilding):
```
VBoxManage createvm --name socf-wazuh --ostype Ubuntu24_LTS_64 --basefolder "D:\SOCForge-VMs" --register
VBoxManage modifyvm socf-wazuh --cpus 4 --memory 8192 --audio-driver none --usb off \
  --nic1 hostonly --hostonlyadapter1 "VirtualBox Host-Only Ethernet Adapter #2" --nic2 nat
VBoxManage createmedium disk --filename "D:\SOCForge-VMs\socf-wazuh\socf-wazuh.vdi" --size 51200 --variant Standard
VBoxManage storagectl socf-wazuh --name SATA --add sata --controller IntelAhci
VBoxManage storageattach socf-wazuh --storagectl SATA --port 0 --device 0 --type hdd --medium "D:\SOCForge-VMs\socf-wazuh\socf-wazuh.vdi"
VBoxManage storagectl socf-wazuh --name IDE --add ide
VBoxManage storageattach socf-wazuh --storagectl IDE --port 0 --device 0 --type dvddrive --medium "D:\SOCForge-VMs\ISO\ubuntu-24.04.5-live-server-amd64.iso"
```
These CLI equivalents were not executed. The `--ostype` identifier should be confirmed with `VBoxManage list ostypes` before reuse.

**Rollback:** VirtualBox → right-click `socf-wazuh` → Remove → Delete all files.

### Issue observed during Step 3/4 — host memory commit limit

The first VM start failed (`VERR_UNRESOLVED_ERROR`). `VBox.log` showed Windows error **1455** (paging file too small) while registering guest RAM. With the Windows hypervisor active, VirtualBox must commit all guest RAM (8 GiB) up front. At the time, the host had ~1.1 GiB of RAM free and ~7.4 GiB of commit headroom. Windows then auto-grew `C:\pagefile.sys` to ~22.8 GB, leaving C: with ~0.1 GB free.

- **Resolution (2026-11-20):** a page file on D: was configured but Windows never created it (no boot error logged; cause unknown). Final setting: `C:\pagefile.sys` custom 8192–12288 MB, which raised the commit limit from ~17 GB to ~23 GB (growable to ~27 GB). Close heavy desktop apps before running the lab.
- **Relevance:** this confirms the RAM constraint predicted in the Phase 0 inventory, and is recorded as a resource limitation for the evaluation.

## Step 4 — Ubuntu Server 24.04.5 install

Manual install (no unattended setup).

| Choice | Value |
|---|---|
| Install type | Ubuntu Server (not minimized) |
| `enp0s3` (host-only) | Static `192.168.60.10/24`, **no gateway**, no DNS |
| `enp0s8` (NAT) | DHCP (observed `10.0.3.15`) — used for internet during installs |
| Disk | Entire disk, **LVM disabled**, ext4 `/` ≈ 50 GB (observed `/` = 48.91 GB) |
| Hostname | `socf-wazuh` |
| OpenSSH server | Installed |
| Ubuntu Pro / snaps | Skipped / none |

**Verified from the host (2026-11-12):** ICMP to 192.168.60.10 replies in 1–2 ms; TCP 22 open; installer ISO detached (`emptydrive`).

### Housekeeping — installer ISO removed (2026-12-17)

`ubuntu-24.04.5-live-server-amd64.iso` (3.8 GB) was deleted from `D:\SOCForge-VMs\ISO\` and unregistered from VirtualBox (`VBoxManage closemedium dvd`) to free space. No VM referenced it. To rebuild, re-download from https://releases.ubuntu.com/24.04/ and verify against SHA256 `97f3d7ffb032c3eb3b23d2c8be9cc76e60c2c1f2c0146ba5ba9fe01cafae0fd8`.

## Step 5 — Wazuh 4.14 all-in-one install (2026-11-20)

Installed with the official installer from `https://packages.wazuh.com/4.14/wazuh-install.sh`, run as `sudo bash ./wazuh-install.sh -a` on `socf-wazuh`. The generated admin credentials were stored privately and are **not** in this repository.

**Incident:** shortly after the install finished, the VM froze with Windows error 1455 (host out of commit memory at 8 GiB RAM, with desktop apps open). The VM was powered off and its RAM reduced to **6 GiB** (`VBoxManage modifyvm socf-wazuh --memory 6144`). With 6 GiB the VM idles at ~2.5 GiB used and ~3.3 GiB available.

## Step 6 — Health check (2026-12-17)

| Check | Result |
|---|---|
| `wazuh-manager`, `wazuh-indexer`, `wazuh-dashboard`, `filebeat` | all `active` |
| Listening ports (VM) | 1514, 443 on all interfaces; 9200 on 127.0.0.1 only |
| Ports reachable from host | 22, 443, 1514, 1515, 55000 open; 9200 not reachable (expected: loopback only) |
| Manager log after restart | indexer-connector warnings ("initialization failed, retrying") turned into "initialized successfully" once the indexer finished starting |

### Finding: default install footprint ≈ 23 GB

`/` showed 23 GB used of 49 GB. Breakdown (`du`): `/var/ossec` 12 GB (`queue/vd` 9.9 GB, `queue/vd_updater` 0.7 GB), `/usr` 4.5 GB, `/var/cache` 1.8 GB, plus a 4 GB swap file. Alert data was negligible (`/var/lib/wazuh-indexer` 3.4 MB). `queue/vd` belongs to Wazuh's **vulnerability detection** module, which was enabled by default (`feed-update-interval` 60m).

### Change: vulnerability detection disabled

SOCForge detects behaviour in logs, not vulnerable software, so the module was disabled to save CPU, RAM and disk.

- Snapshot `02-wazuh-installed-before-vd-off` taken first (VM powered off).
- Backup: `/var/ossec/etc/ossec.conf.bak-20261217`.
- Edit: in the `<vulnerability-detection>` block, `<enabled>yes</enabled>` → `<enabled>no</enabled>`; manager restarted and verified `active`.
- **Rollback:** `sudo cp -p /var/ossec/etc/ossec.conf.bak-20261217 /var/ossec/etc/ossec.conf && sudo systemctl restart wazuh-manager`, or revert the snapshot.
- Open item: the existing ~10 GB under `queue/vd` is not removed by disabling the module. Do not delete it manually until the official documentation confirms a safe method.

### Operational notes

- GRUB menu appears (25 s timeout) after an unclean shutdown; it clears after a full boot and a clean `sudo shutdown now`.
- Boot is slow on this host (Windows hypervisor layer active, laptop on battery); expected, not a fault.
