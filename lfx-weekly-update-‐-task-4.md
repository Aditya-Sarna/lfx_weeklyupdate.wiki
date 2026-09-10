# 4. Verify the BlueField-3 host and DPU setup

I checked the lab repository first, then verified the live Dell host (`dh5`) and the BlueField-3 over rshim. I did not flash a BF-Bundle, reinstall packages, or reboot. BlueField-3 out-of-band Ethernet / `172.22.3.5` is not on the lab management network. This section uses the host PCIe path and rshim only.

<table>
<tr>
<th>Check</th>
<th>Status</th>
</tr>
<tr>
<td>Host DOCA and NVIDIA drivers</td>
<td>Done. DOCA 3.4.0112, OFED 26.04-0.8.6</td>
</tr>
<tr>
<td>Host NIC firmware</td>
<td>Done from the host. <code>ethtool</code> reports 32.40.1000 on <code>0000:0d:00.0</code>. That is not a DPU <code>bfver</code> / <code>flint</code> reading</td>
</tr>
<tr>
<td>DPU DOCA / BF-Bundle</td>
<td>Done earlier over rshim. <code>/etc/mlnx-release</code> is <code>DOCA_2.6.0_BSP_4.6.0_Ubuntu_22.04-5.24-01.prod</code></td>
</tr>
<tr>
<td>DPU <code>bfver</code> / DPU <code>dpkg</code> / sample path</td>
<td>Not captured. The 2026-09-09 probe stopped after <code>mst</code></td>
</tr>
<tr>
<td>Which versions belong together</td>
<td>Live 3.4 host (<code>doca-all</code>) + 2.6 DPU is <strong>not</strong> in-policy. Same-minor is sufficient, not required (Level 2)</td>
</tr>
<tr>
<td><code>lspci</code> / <code>mst</code> / mlx5</td>
<td>Done. Host detects BlueField-3</td>
</tr>
<tr>
<td>Host-to-DPU management</td>
<td>Done over rshim (<code>192.168.100.1</code> ↔ <code>192.168.100.2</code>). Not <code>172.22.3.5</code></td>
</tr>
<tr>
<td><code>doca_dma_copy</code></td>
<td>Not run</td>
</tr>
</table>

---

## Host DOCA and NVIDIA driver versions

On `root@dh5` (Ubuntu 24.04.3, kernel `6.8.0-138-generic`):

```
ofed_info -s
doca_caps --version
dpkg -l | grep -iE 'rshim|mft|mlnx-ofed|doca-ofed'
ethtool -i enp13s0f0np0
```

Expected: a DOCA-Host version, an OFED/mlnx driver version, and a NIC firmware line.

Result:

<table>
<tr>
<th>Item</th>
<th>Live</th>
<th>When recorded</th>
</tr>
<tr>
<td>Apt source</td>
<td><code>https://linux.mellanox.com/public/repo/doca/3.4.0/ubuntu24.04/x86_64/</code></td>
<td>2026-09-07</td>
</tr>
<tr>
<td><code>doca_caps</code></td>
<td>DOCA 3.4.0112</td>
<td>2026-09-09</td>
</tr>
<tr>
<td><code>ofed_info -s</code></td>
<td>OFED-internal-26.04-0.8.6</td>
<td>2026-09-09</td>
</tr>
<tr>
<td><code>doca-ofed</code></td>
<td>3.4.0-085000</td>
<td>2026-09-09</td>
</tr>
<tr>
<td><code>doca-all</code> / <code>doca-devel</code> / <code>doca-runtime</code></td>
<td>3.4.0-085000</td>
<td>2026-09-07 <code>dpkg</code> (listing truncated at <code>doca-sdk-mgmt</code>)</td>
</tr>
<tr>
<td><code>doca-sdk-dma</code> / <code>doca-samples</code></td>
<td>3.4.0112-1</td>
<td>2026-09-07 <code>dpkg</code></td>
</tr>
<tr>
<td><code>mlnx-ofed-kernel-dkms</code></td>
<td>26.04.OFED.26.04.0.8.6.1-1</td>
<td>2026-09-09</td>
</tr>
<tr>
<td>MFT (<code>mst</code>)</td>
<td>4.36.0-147</td>
<td>2026-09-09</td>
</tr>
<tr>
<td>rshim</td>
<td>2.7.3-0.g17aaf11.2604086</td>
<td>2026-09-09</td>
</tr>
<tr>
<td><code>mlx5_core</code></td>
<td>26.04-0.8.6</td>
<td>2026-09-09 <code>ethtool</code></td>
</tr>
<tr>
<td>NIC firmware</td>
<td>32.40.1000 (<code>MT_0000000884</code>), bus <code>0000:0d:00.0</code></td>
<td>2026-09-09 <code>ethtool -i enp13s0f0np0</code></td>
</tr>
</table>

Problems: `modprobe rshim` fails; rshim is a userspace service, not a kernel module.

---

## DPU DOCA / BF-Bundle and firmware

Working login is `ssh ubuntu@192.168.100.2` from the host. On that login I recorded `/etc/mlnx-release`:

```
DOCA_2.6.0_BSP_4.6.0_Ubuntu_22.04-5.24-01.prod
```

<table>
<tr>
<th>Item</th>
<th>Live</th>
</tr>
<tr>
<td>OS</td>
<td>Ubuntu 22.04.3, <code>5.15.0-1035-bluefield</code>, aarch64</td>
</tr>
<tr>
<td>Hostname</td>
<td><code>localhost.localdomain</code></td>
</tr>
<tr>
<td>BF-Bundle / DOCA</td>
<td>DOCA 2.6.0, BSP 4.6.0, Ubuntu 22.04</td>
</tr>
<tr>
<td>rshim</td>
<td><code>tmfifo_net0</code> 192.168.100.2/30</td>
</tr>
<tr>
<td>Data interfaces</td>
<td><code>enp3s0f0s0</code> 172.16.3.92, <code>enp3s0f1s0</code> 172.16.3.107 (from an earlier <code>ip -br a</code>)</td>
</tr>
<tr>
<td><code>bfver</code> / DPU <code>dpkg</code> / <code>flint</code> on the DPU</td>
<td>Not captured</td>
</tr>
</table>

Expected: `/etc/mlnx-release` identifies the BF-Bundle. `bfver` / `flint` on the DPU should match that BSP.

Problems: the 2026-09-09 host probe did not continue into the DPU `ssh`. Host `ethtool` firmware 32.40.1000 is the ConnectX-7 NIC firmware seen from `dh5`. Planned OOB address 172.22.3.5 does not answer from the VPN.

---

## Which DOCA-Host and BF-Bundle versions belong together

NVIDIA ships both packages per release on the [DOCA Downloads](https://developer.nvidia.com/doca-downloads) page. Install or upgrade DOCA on the host before installing BF-Bundle on the BlueField ([installation guide](https://networking-docs.nvidia.com/doca/sdk/doca-installation-guide-for-linux), [BF-Bundle install](https://networking-docs.nvidia.com/doca/sdk/bf-bundle-installation-and-upgrade)).

NVIDIA does **not** require the two sides to be the same minor version in every case. The [DOCA Dependency Compatibility Policy](https://networking-docs.nvidia.com/doca/sdk/doca-dependency-compatibility-policy) (updated 2026-09-01) assigns levels:

<table>
<tr>
<th>Upper layer</th>
<th>Lower layer</th>
<th>Level</th>
</tr>
<tr>
<td>DOCA-Host: DOCA-OFED profile</td>
<td>BF-Bundle</td>
<td>Level 1 – Perpetual</td>
</tr>
<tr>
<td>DOCA-Host: OTHER profiles (Networking, <strong>All</strong>)</td>
<td>BF-Bundle</td>
<td><strong>Level 2 – Limited</strong></td>
</tr>
</table>

This host has **`doca-all`**, so host vs BF-Bundle is Level 2. NVIDIA’s text:

```
Compatibility is guaranteed for all releases within a single annual cycle (October through July).
The July release is fully compatible with the preceding April, January, and October releases of the same cycle. However, it may not be compatible with the next October release.
```

<table>
<tr>
<th>Pair</th>
<th>Under that policy</th>
</tr>
<tr>
<td>Live: DOCA-Host 3.4.0 (<code>doca-all</code>) + DPU 2.6.0</td>
<td><strong>No.</strong> 2.6.0 is January 2024 — outside the 3.x Oct–Jul cycle</td>
</tr>
<tr>
<td>DOCA-Host 3.4.0 + BF-Bundle 3.4.0</td>
<td><strong>Yes.</strong> Matched release. Host is already 3.4.0. Not installed on the DPU</td>
</tr>
<tr>
<td>DOCA-Host 3.4.0 + BF-Bundle 3.5.0</td>
<td><strong>Yes, Level 2.</strong> April 2026 + July 2026 are in the same annual cycle. Not installed</td>
</tr>
<tr>
<td>DOCA-Host 3.5.0 + BF-Bundle 3.5.0</td>
<td><strong>Yes.</strong> Matched release. Would also require upgrading the host. Not installed</td>
</tr>
<tr>
<td>Lab BlueField-2 file <code>bf-bundle-2.7.0-33_…</code></td>
<td><strong>No.</strong> Wrong DOCA generation and wrong card line</td>
</tr>
</table>

I have not flashed a bundle to align the versions.

---

## Host PCIe detection (`lspci`, `mst`, mlx5)

### lspci

Live `lspci` on `dh5`:

<table>
<tr>
<th>PCI</th>
<th>Function</th>
</tr>
<tr>
<td>0d:00.0</td>
<td>BlueField-3 integrated ConnectX-7</td>
</tr>
<tr>
<td>0d:00.1</td>
<td>BlueField-3 integrated ConnectX-7</td>
</tr>
<tr>
<td>0d:00.2</td>
<td>BlueField-3 SoC Management Interface</td>
</tr>
</table>

`/dev/rshim0/misc` reports BlueField-3 (Rev 1) at `pcie-0000:0d:00.2`.

### mlx5 interfaces

```
ethtool -i enp13s0f0np0
mst start
mst status -v
```

<table>
<tr>
<th>Interface</th>
<th>PCI</th>
<th>RDMA</th>
<th>Driver</th>
</tr>
<tr>
<td>enp13s0f0np0</td>
<td>0d:00.0</td>
<td>mlx5_0</td>
<td>mlx5_core 26.04-0.8.6</td>
</tr>
<tr>
<td>enp13s0f1np1</td>
<td>0d:00.1</td>
<td>mlx5_1</td>
<td>mlx5_core (from <code>mst</code>; <code>ethtool</code> was run on f0 only)</td>
</tr>
</table>

Host-side data addresses (earlier `ip`): `enp13s0f0np0` 172.16.3.65, `enp13s0f1np1` 172.16.3.66.

### mst

Both rows are BlueField3 (rev 1):

<table>
<tr>
<th>MST device</th>
<th>PCI</th>
<th>NET</th>
</tr>
<tr>
<td>/dev/mst/mt41692_pciconf0</td>
<td>0d:00.0</td>
<td>net-enp13s0f0np0</td>
</tr>
<tr>
<td>/dev/mst/mt41692_pciconf0.1</td>
<td>0d:00.1</td>
<td>net-enp13s0f1np1</td>
</tr>
</table>

Expected: `mst` names BlueField-3 and binds mlx5 netdevs to `0d:00.0` and `0d:00.1`.

Problems: `mst` warned that `mst_pciconf` was already loaded. It printed that the MST PCI module was not loaded while the PCI configuration module was loaded. Devices were still listed. `0d:00.2` is rshim, not a third mlx5 netdev.

The host detects the BlueField-3 correctly over PCIe.

---

## Host-to-DPU management connectivity

```
systemctl start rshim
ip link set tmfifo_net0 up
ip addr add 192.168.100.1/30 dev tmfifo_net0
ping -c 2 192.168.100.2
ssh ubuntu@192.168.100.2
```

Expected: ping and SSH over rshim.

Result: ping succeeds. SSH succeeds. The DPU prompt is `ubuntu@localhost`. Inventory lists `bf3` as `ansible_user=root` at 172.22.3.5; that address does not answer. The working login is `ubuntu` over rshim.

Problems: the rshim service was not running until started. Planned LAN `172.22.3.5` is unused.

---

## doca_dma_copy

Not run.

NVIDIA documents the application under `/opt/mellanox/doca/applications/dma_copy/` ([DOCA 3.4 DMA Copy](https://networking-docs.nvidia.com/doca/archive/3-4-0/doca-dma-copy-application-guide)). Build on host and DPU; start the DPU side first. PCI addresses must be the live BDFs from `lspci` / `mst`.

Expected: DPU opens the comm channel; host copies a file using DMA.

Problems: host SDK is 3.4 and DPU image is 2.6, so a cross-version run may fail. I have not confirmed the sample tree on the DPU.

