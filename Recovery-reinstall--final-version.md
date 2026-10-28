# 7. How to reinstall. "DPU Host 5"

## 1. Prerequisites and setup

**How**

1. Connect the **F5 VPN** into `172.22.0.0/16`. If every `172.22` address times out, reconnect F5. Use `ssh -o ServerAliveInterval=30` — the link drops.
2. Get passwords from **1Password only** (iDRAC `root`, host `opi`, BF3 `ubuntu`, BF3 BMC `root`, management `root` — all different).
3. Clone [opiproject/lab](https://github.com/opiproject/lab).
4. A browser that allows pop-ups, for the iDRAC Virtual Console.

**Chassis:** rack label **SERVER DPU HOST ?** = **dh5**, PowerEdge **R760xa**, service tag **7GDGN34**, iDRAC `https://172.22.2.5/`. (`hardware/dh5/README.md` still says "R760ax" / "Blue Filed 3".)

**Known-good pin — what I read back after this rebuild (TESTED 2026-10-27):**

| Side | Pin |
| --- | --- |
| Host OS | Ubuntu **22.04.5**, kernel `5.15.0-198-generic` (what the 22.04.5 install booted here, before any `apt`), hostname `dh5`, user `opi` |
| Host DOCA (userspace) | `doca_caps` **3.5.0098**, `ofed_info -s` **OFED-internal-26.07-0.7.7** |
| Host NIC | inbox `mlx5_core`, firmware **32.50.1002**, BDF `0000:0d:00.0` / `.1`, both ports Link up |
| DPU OS | Ubuntu **24.04** (point release `24.04.4` per 2026-10-25), hostname `dh5bf3` (not reflashed) |
| DPU bundle | `bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod` |
| DPU `bfver` | ATF **4.16.0-8**, UEFI **4.16.0-48**, BSP **4.16.0.14075** |

Repo docs pin host Ubuntu **22.04** — that is what I installed. DOCA-Host must match the **Dell** OS, not the Arm OS. Coordinate DOCA **3.5 vs 3.2** with Anssi before any `bfb-install`. Yash backed up OVS/SFs (`bp-003-ovs-working`); a BF-Bundle flash wipes those.

---

## 2. Network and management access

**Host, iDRAC, and rshim rows TESTED 2026-10-27 after the rebuild.** On 10-27 I reached the DPU over **rshim** (`192.168.100.2`); the BF3 OOB (`172.22.3.5`) and BMC (`172.22.222.2`) rows are from earlier sessions and were **not** re-tested on 10-27.

| Role | Planned | Live | Notes |
| --- | --- | --- | --- |
| DH5 Ubuntu | `172.22.1.5` | `eno12399np0` **172.22.1.5/16** | DHCP. **No** `host dh5` in repo `dhcpd.conf`. After a wipe it may come back as `172.22.222.x` (was `.222.14` once). This rebuild came back as `1.5`. |
| DH5 iDRAC | `172.22.2.5` | **172.22.2.5** | Stays up if the host disk is wiped. No `dh5bmc` in inventory. |
| BF3 Ubuntu OOB | `172.22.3.5` | **172.22.3.5/16**, hostname `dh5bf3` | Old `172.22.222.3` is unused. |
| BF3 BMC | `172.22.4.5` | **172.22.222.2** (`dpu-bmc`) | Planned `4.5` does not answer. |
| rshim | — | host `192.168.100.1/30`, DPU `192.168.100.2/30` | PCIe, not DHCP. Answers only from dh5. |
| Mgmt | `172.22.0.1` | `root@mgmt` | Collector / Prometheus / Grafana. |

**How to log in** (host + rshim verified 2026-10-27; OOB carried over):

```bash
ssh -o ServerAliveInterval=30 opi@172.22.1.5   # Dell host
# https://172.22.2.5/                          # iDRAC (root)
ssh ubuntu@192.168.100.2                        # DPU, from dh5 over rshim
ssh ubuntu@172.22.3.5                           # DPU, OOB
```

**What I found:** host keys regenerate after a wipe. The new host key is `SHA256:G8PuiYskvBiK1YyNZBls9r76Fngz7kvIXB1aXPbChGo`; the DPU key (after its own earlier reinstall) is `SHA256:LeMk+6BdDnxX+/8ZIrB0y8/fw+bvr2M0Hlq+jWO1Jc4`. Clear the stale entry with `ssh-keygen -R 172.22.1.5` (and `-R 192.168.100.2` for the DPU).

---


## 4. Install method — what I tried and what actually worked

I tried four paths. **Only path 4 completed the wipe.**

| # | Path | Result |
| --- | --- | --- |
| 1 | iDRAC **Virtual Media** (laptop ISO) | **TESTED, FAILED** over the VPN — see §5 |
| 2 | iDRAC **Remote File Share** vs the lab web server | **TESTED 2026-10-26: unavailable** — `apache2`/`nginx` inactive on mgmt, nothing on 80/8080, the three ISO URLs reset |
| 3 | **Ansible** `install_os.yml` | **REPO only** — no `dh5bmc`; `os_name: RHEL`/`os_version: 9` is the Dell-module workaround ([issue 780](https://github.com/dell/dellemc-openmanage-ansible-modules/issues/780)) |
| 4 | **ISO on mgmt + nginx + iDRAC Redfish** pulling over the LAN | **TESTED, WORKED** — see §6 |

---

## 5. Why laptop Virtual Media failed (so you skip it)

**How:** mount the laptop ISO through the iDRAC Virtual Console, boot it.

**What I found (TESTED, FAILED):** the live installer mounted, then the virtual CD degraded mid-install and the kernel panicked:

```
blk_update_request: I/O error, dev loop1, sector 591980 op 0x0:(READ)
SQUASHFS error: Failed to read block 0x121d08f6c: -5
VFS: Unable to mount root fs
```

`loop1` is the live filesystem on the mapped CD; `-5` is EIO. The ISO checksum was fine — the **transport** (laptop viewer over the VPN) was not. This recurs; do not use laptop Virtual Media for this host.

---

## 6. Working install path (TESTED 2026-10-26)

### 6a. Put the ISO on mgmt

**How:** download the ISO **on mgmt** (it has public internet). A `scp` of 2 GB through the VPN stalled at 0 KB/s.

```bash
# on root@172.22.0.1
wget https://releases.ubuntu.com/22.04/ubuntu-22.04.5-live-server-amd64.iso
sha256sum ubuntu-22.04.5-live-server-amd64.iso   # compare to SHA256SUMS
```

**What I found:** a leftover stalled `scp` left a 14 MB partial file while `wget` saved the real 2.0 GB file as `…iso.1`, so the first `sha256sum` **FAILED**. Verify the 2.0 GB file, then `cp` it to `ubuntu.iso`.

### 6b. Serve it with nginx (not `python3 -m http.server`)

**How:** iDRAC virtual media needs **HTTP range** support. `python3 -m http.server` returns `204` on `InsertMedia` but `Inserted: False` and logs `ConnectionResetError`. nginx answers `206 Partial Content` and the mount holds.

```bash
# on mgmt
apt-get install -y nginx
cp ubuntu.iso /var/www/html/ubuntu.iso
systemctl restart nginx
# from the Mac — must say 206
curl -sI -r 0-1 http://172.22.0.1/ubuntu.iso
```

**What I found:** `HTTP/1.1 206 Partial Content` from nginx. That is the fix.

### 6c. Boot the installer over Redfish

**How:** insert the LAN ISO, confirm it mounted, set a one-time CD boot, reset. Run each `curl` **one line at a time** — if you paste the next line with it, the password prompt eats it.

```bash
# 1. insert
curl -sk -u root -X POST -H 'Content-Type: application/json' \
  https://172.22.2.5/redfish/v1/Managers/iDRAC.Embedded.1/VirtualMedia/CD/Actions/VirtualMedia.InsertMedia \
  -d '{"Image":"http://172.22.0.1/ubuntu.iso","Inserted":true,"WriteProtected":true,"TransferProtocolType":"HTTP"}'

# 2. verify (must say Inserted: True)
curl -sk -u root https://172.22.2.5/redfish/v1/Managers/iDRAC.Embedded.1/VirtualMedia/CD \
  | python3 -c 'import sys,json;d=json.load(sys.stdin);print("Inserted:",d.get("Inserted"),"Image:",d.get("Image"))'

# 3. one-time CD boot
curl -sk -u root -X PATCH -H 'Content-Type: application/json' \
  https://172.22.2.5/redfish/v1/Systems/System.Embedded.1 \
  -d '{"Boot":{"BootSourceOverrideTarget":"Cd","BootSourceOverrideEnabled":"Once"}}'

# 4. reboot
curl -sk -u root -X POST -H 'Content-Type: application/json' \
  https://172.22.2.5/redfish/v1/Systems/System.Embedded.1/Actions/ComputerSystem.Reset \
  -d '{"ResetType":"ForceRestart"}'
```

**What I found:** step 2 printed `Inserted: True Image: http://172.22.0.1/ubuntu.iso`. The first attempt (no `TransferProtocolType`, pasted with the password line) gave `Inserted: False Image: None` and the box rebooted off disk into the **old** system — adding `"TransferProtocolType":"HTTP"` and running one line at a time fixed it.

### 6d. Installer choices (TESTED)

In the Virtual Console: GRUB → **Try or Install Ubuntu Server**. Then: DHCP; **OpenSSH server on**; storage **entire disk, LVM unchecked**; profile user/host `opi` / `dh5`; no extra snaps. (iDRAC pages say disable LVM; `server-setup.md` says optional; repo autoinstall `user-data` sets `lvm` — I followed the iDRAC page.) Do **not** apply the sample netplan. Eject the media before the post-install reboot:

```bash
curl -sk -u root -X POST -H 'Content-Type: application/json' \
  https://172.22.2.5/redfish/v1/Managers/iDRAC.Embedded.1/VirtualMedia/CD/Actions/VirtualMedia.EjectMedia -d '{}'
```

**What I found (TESTED):** first login banner `Ubuntu 22.04.5 LTS dh5` on **kernel** `5.15.0-198-generic`, user `opi`, one 3.5 TB NVMe (ext4 `/` + EFI, no LVM), management on `eno12399np0` **172.22.1.5/16**.

**BIOS:** README says power always on. `bios.yml` has never run here (no `dh5bmc`). Confirm `AcPwrRcvry = On` and `ProcVirtualization = Enabled` in iDRAC.

---

## 7. NVIDIA / DOCA host components


```bash
curl -fsSL https://linux.mellanox.com/public/repo/doca/3.5.0/ubuntu22.04/x86_64/doca_keyring.gpg \
  | sudo tee /usr/share/keyrings/doca.gpg >/dev/null
echo "deb [signed-by=/usr/share/keyrings/doca.gpg] https://linux.mellanox.com/public/repo/doca/3.5.0/ubuntu22.04/x86_64/ ./" \
  | sudo tee /etc/apt/sources.list.d/doca.list
sudo apt-get update
sudo apt-get -y install linux-headers-$(uname -r)
sudo apt-get -y install doca-all      # userspace installs; the OFED DKMS fails on 5.15.0-198 (below)
sudo reboot
sudo systemctl enable --now rshim
sudo systemctl restart rshim          # needed once so /dev/rshim0 appears
```

**What I found:**

| Check | Command | Result |
| --- | --- | --- |
| DOCA userspace | `doca_caps --version` | `DOCA Version: 3.5.0098` — **TESTED** |
| OFED string | `ofed_info -s` | `OFED-internal-26.07-0.7.7` — **TESTED** |
| OFED kernel DKMS | `dkms status` | `doca-all` / `doca-ofed` **unconfigured** — build failed on `5.15.0-198` |
| rshim | `systemctl status rshim` | active; `/dev/rshim0` appears only **after** `systemctl restart rshim` |
| NIC firmware | `dmesg \| grep mlx5` | `32.50.1002`, both ports Link up |

`modprobe rshim` fails here (**TESTED** earlier) — rshim is a userspace service, not a kernel module.

**The OFED DKMS failure (recorded for the lab):**

```
en_rx.c: error: 'struct skb_shared_info' has no member named 'xdp_frags_size'
en_rx.c: error: implicit declaration of function 'xdp_buff_set_frag_pfmemalloc'
```

The 22.04.5 install booted `5.15.0-198-generic`, whose XDP multi-buffer symbols differ from what `mlnx-ofed-kernel 2607.0.100` expects (the headers for `-198` were present — this is an API mismatch, not missing headers). `kernel-mft-dkms` and `xpmem` built fine. **Inbox** `mlx5` **covers detection, rshim, ping, and SSH, so this does not block the host rebuild.** For a full OFED/`doca-all`: boot a kernel OFED 26.07 supports (see the DOCA 3.5 release notes for the supported 22.04 kernel) and `dkms autoinstall` — **NOT TESTED.**

---

## 8. BF3 reinstallation (BF-Bundle)

**REPO + NVIDIA. I did not run** `bfb-install`**.** The live bundle was already on the card and stayed after the host wipe.

**How:** use **BF-Bundle** (`bf-bundle-*.bfb`), not BF-FW-Bundle, and not the lab BF2 file `bf-bundle-2.7.0-33_…`. On `opi@dh5` after DOCA + rshim:

```bash
doca_caps --version
systemctl enable --now rshim
sudo cat /dev/rshim0/misc
bfb-install --rshim rshim0 --bfb /root/bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod.bfb --config /root/bf.cfg
sudo cat /dev/rshim0/misc     # wait for: Linux up / DPU is ready
```

**What to know:** a flash wipes OVS `ovsbr1` / `ovsbr2` and SFs `en3f0pf0sf0` / `en3f1pf1sf0` (dumped 2026-10-26, OVS 3.5.0052). OOB and the `ubuntu` password can change. Record the BFB SHA256. **Do not flash until Anssi picks DOCA 3.5 vs 3.2.**

---

## 9. DH5 / BF3 connectivity (TESTED 2026-10-27)

**How:** confirm the card on PCIe, attach rshim, bring up the point-to-point link, ping, SSH.

```bash
# 1. card present
lspci | grep -i bluefield

# 2. rshim (restart once, after mlx5 is up)
sudo systemctl restart rshim
sudo cat /dev/rshim0/misc        # plain cat = Permission denied; use sudo

# 3. link + ping
sudo ip link set tmfifo_net0 up
sudo ip addr add 192.168.100.1/30 dev tmfifo_net0
ping -c 2 192.168.100.2

# 4. SSH the DPU and read its version
ssh ubuntu@192.168.100.2 'hostname; cat /etc/mlnx-release; sudo bfver'
```

**What I found:**

```
lspci:  0d:00.0  BlueField-3 integrated ConnectX-7
        0d:00.1  BlueField-3 integrated ConnectX-7
        0d:00.2  BlueField-3 SoC Management Interface

rshim:  Probing pcie-0000:0d:00.2(uio) … rshim0 attached   (via inbox uio_pci_generic + mlx5_core)

ping:   2 packets transmitted, 2 received, 0% packet loss   (~9 ms)

ssh:    dh5bf3
        bf-bundle-3.5.0-89_26.07_ubuntu-24.04_64k_prod
        ATF 4.16.0-8 / UEFI 4.16.0-48 / BSP 4.16.0.14075
```

The DPU is untouched by the host reinstall, exactly as expected. Note: `systemctl enable --now rshim` alone raced ahead of `mlx5` on first boot and left **no** `/dev/rshim0` — the `restart` after `mlx5` is up is what attaches it. `192.168.100.2` answers only from dh5.

---

## 10. Time synchronisation (TESTED 2026-10-27)

**How:**

```bash
timedatectl
timedatectl timesync-status
ssh ubuntu@192.168.100.2 'timedatectl; timedatectl timesync-status 2>/dev/null; chronyc tracking 2>/dev/null'
```

**What I found:**

- **dh5:** `System clock synchronized: yes`, `NTP service: active`, `Etc/UTC`, source `91.189.91.157 (ntp.ubuntu.com)`, stratum 2, offset ~−18 ms. (Live source, not invented.)
- **DPU (dh5bf3):** `System clock synchronized: yes`, UTC, clock matches the host, but `NTP service: n/a` — no `systemd-timesyncd`/chrony daemon and `chronyc` not installed. Clock is correct; there is just no live NTP daemon.

If the host clock is off: `sudo timedatectl set-ntp true` then `sudo systemctl restart systemd-timesyncd`.

---

## 11. Verification checklist

| Check            | Expect                                        | Status                                |
| ---------------- | --------------------------------------------- | ------------------------------------- |
| Host OS          | Ubuntu 22.04.5, `opi@dh5`                     | **TESTED** 2026-10-26                 |
| Host IP          | DHCP; this run `172.22.1.5`                   | **TESTED** (not guaranteed next time) |
| iDRAC            | `https://172.22.2.5/`, tag 7GDGN34            | **TESTED**                            |
| DOCA userspace   | `doca_caps` 3.5.0098, OFED 26.07-0.7.7        | **TESTED**                            |
| OFED kernel DKMS | `doca-all` configured                         | **FAILED** on `5.15.0-198`            |
| PCIe             | `0d:00.0` / `.1` / `.2`                       | **TESTED**                            |
| rshim            | `/dev/rshim0` after `systemctl restart rshim` | **TESTED**                            |
| rshim ping / SSH | `192.168.100.2` 2/2; `dh5bf3`                 | **TESTED**                            |
| DPU bundle       | `bf-bundle-3.5.0-89_…`                        | **TESTED** (not reflashed)            |
| Host clock       | synced via `ntp.ubuntu.com`                   | **TESTED**                            |
| DPU clock        | synced; NTP daemon n/a                        | **TESTED**                            |
| Install method   | mgmt nginx + Redfish `InsertMedia`            | **TESTED**                            |                   |
|                  |                                               |                                       |
|                  |                                               |                                       |

---

## 12. Troubleshooting (symptoms I actually hit)

| Symptom | Fix |
| --- | --- |
| All `172.22` time out | Bounce F5 VPN. |
| SSH host key changed | `ssh-keygen -R 172.22.1.5` (normal after a wipe). |
| Laptop Virtual Media squashfs `-5` / panic | Expected over this VPN. Host the ISO on mgmt with **nginx**. |
| `InsertMedia` → `Inserted: False` | Add `"TransferProtocolType":"HTTP"`; server must do HTTP range (nginx `206`), not `python3 -m http.server`. |
| Rebooted into the old OS | The ISO never inserted — see the line above; confirm `Inserted: True` before the reset. |
| `scp` of the ISO to mgmt stalls | Download on mgmt with `wget` instead; delete the partial file. |
| `sha256sum` FAILED | A stalled `scp` left a 14 MB partial; verify the 2.0 GB `wget` file. |
| Redfish `curl` "no answer" | Don't paste `read`/`curl` together — the password prompt eats the next line. One call at a time. |
| Host not on `1.5` after wipe | No DHCP reservation. Hunt `172.22.222.x` or use the Virtual Console. |
| `modprobe rshim` fails | `systemctl enable --now rshim` (userspace service). |
| No `/dev/rshim0` after `enable --now` | `systemctl restart rshim` once `mlx5` is up. |
| `cat /dev/rshim0/misc` Permission denied | Use `sudo`. |
| `doca-all` dpkg error 1 | OFED DKMS vs kernel `5.15.0-198`; inbox `mlx5` is enough for detect/rshim. |
| `172.22.222.3` down | Current OOB is `172.22.3.5`. |

---
