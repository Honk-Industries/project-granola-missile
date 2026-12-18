# Software architecture — Subaru Denso CP1.5 (2024 Crosstrek, 11.6-inch)

**Scope:** CP1.5 software stack for the 2024 Crosstrek / 11.6-inch STARLINK family, based on the public Sparktour QEMU/KVM write-up, the `subaru-denso-tools` repo, and the June 2024 public update package (`FM1WxM073-980.zip` → `FM1WMM/ALLUPD-NAVI.pkg`). Research date: 2026-12-18.

**Evidence labels used below:**
- **Demonstrated (lab):** executed in the public QEMU/KVM lab and reported with commands/output in the blog/repo.
- **Demonstrated (artifact):** read directly from the update package or repo source in this pass (hashes verified; package artifact inspection).
- **Inferred:** supported by filenames/configuration but not executed or stated by the vendor.
- **Unknown:** not established by public sources.

## Bottom line

- The CP1.5 CCU is a **stacked multi-OS system, not a bare Linux head unit**. An **Intel Apollo Lake** SoC boots a **QNX Hypervisor / QNX Neutrino 7** host; QNX owns boot, storage, GPU/audio virtualization and some native services, and its **`qvm`** hypervisor starts an **Intel VMX-accelerated Linux guest** (`4.9.52-i915-gvt_qnx-gdecfd5b`, ADIT/Genivi6) which runs the HMI, networking, phone projection and most user-facing services. [1 §1.1][3 `NAVIHVOS/linux.config_*`]
- **Boot chain:** Apollo Lake boot firmware/ABL loads the QNX host image from `hvImage_abl_emmc.img` (ext2 → `ipk.`-wrapped ELF32 Multiboot → QNX `startup`/kernel/IFS). QNX mounts its QNX6 rootfs, runs host setup scripts, then `qvm` loads `/mnt/vm/linux/bzImage`, creates a VM with virtio and passthrough PCI devices, and boots the Linux guest. [1 §7–8][3 `NAVIHVOS/linux.config_2`]
- **The update package is a plain, parseable hierarchy** (ZIP → trim-specific `ALLUPD-NAVI.pkg` → four groups: `NAVIHVOS`, `NAVILRFS`, `NAVIQRFS`, `NAVIVR`). The Mid package inspected here is 4,667,449,176 bytes, SHA-256 `c95d1b43…8b9ab`, group version `FM1WMM073-980`; all 21 `HASHLISTEX.DAT` records across the four groups verify via CRC-32. [1 §2–3][3]
- **Linux userspace is systemd-based** with an ADIT/Genivi6 service graph: HMI is an **Adobe AIR** application (`Director20FHI.swf` via `AIRPlayer`) on **Weston/Wayland/Mesa**; audio is **GENIVI AudioManager + ALSA/JACK** over `virtio-audio` (`snd-virtio-qnx`); phone projection is **`carplayd` + iAP2/iPod services + GStreamer/ALSA**, with MFi authentication over `/dev/i2c-1`; networking uses a **virtio-net `eth_inter` link to QNX** (`172.16.21.3` ↔ `172.16.21.2`) plus Wi-Fi/Bluetooth/USB/DCM paths. [3 `NAVILRFS/Linux_rfs.img`]
- **The public QEMU lab is a useful but partial reproduction.** It boots the factory Linux guest (standalone, and nested under QNX+qvm on an Intel KVM host), runs `carplayd` to an RTSP `200 OK`, and builds a trimmed QNX host with serial shell. It **does not** reproduce Apollo Lake firmware boot, QNX factory boot scripts, graphics/GPU, audio, CAN/vehicle bus, Wi-Fi/Bluetooth, MFi chip, camera, CID/touch, full eMMC partitions, or the update installer. [1 §4–9][2]

---

## 1. Evidence base and local verification

| Source | What it establishes | Verification |
|---|---|---|
| Sparktour blog, 2026-10-19 (last mod 2026-11-16) [1] | Stage-1/2/3 QEMU lab; image structure; qvm/nested boot; CarPlay/RTSP; MFi stub | Read full local capture; commands/output quoted |
| `sparkcyf/subaru-denso-tools` commit `2858f41` [2] | ALLUPD parser, HASHLISTEX verifier, QNX IFS lab builder, qvm example, serial/RTSP probes | Cloned repo read in full |
| June 2024 update `FM1WxM073-980.zip` (from Google Drive folder linked by Gen6 Firmware) [3] | Outer ZIP layout; Mid package `FM1WMM/ALLUPD-NAVI.pkg`; six qvm configs; Linux rootfs; QNX rootfs | Downloaded; ZIP SHA-256 `11186791…78d59`; APKG SHA-256 `c95d1b43…8b9ab` matches blog; `unpack_pkg.py` + 7-Zip ext4 listing + script extraction |
| Subaru TSB 15-305-22R (June 2024 revision in same folder; Aug 2026 revision on NHTSA) [4] | USB update shipped as ZIP; 3 folders + 2 files; SSM5-R/Dealership Mode; USB authentication/verification; 15–20 min | Text read from downloaded PDF/TSB text |

Key local artifacts verified (all from the Mid package, group `FM1WMM073-980`):

- `NAVIHVOS/bzImage`: Linux x86 bzImage, **`4.9.52-i915-gvt_qnx-gdecfd5b`**, `#1 SMP PREEMPT Mon Feb 19 10:50:24 JST 2024`, built by `ivilinux@hcuuser-VirtualBox`. [3]
- `NAVILRFS/Linux_rfs.img`: ext4, 2,709,520,384 bytes, UUID `fa715850-915e-4e8b-8b16-d6da6c022a40`; 23,227 files; `/etc/os-release` = `ID="mel-automotive-adit"`, `NAME="ADIT embedded Linux Platform - Genivi6 - MGC drop COS2"`, `VERSION="inte-qnx_g27.5-G3-MC0 - Hotfix: '2403'"`, `VERSION_ID="2017.02"`. [3]
- `NAVIHVOS/hvImage_abl_emmc.img`: ext2, 29,360,128 bytes; single file `hvImage_abl_emmc` (20,916,996 bytes) = 36-byte `ipk.` wrapper + ELF32 Multiboot boot wrapper. [1 §7.1][3]
- `NAVIQRFS/QNX_rfs.img`: 450,887,680-byte QNX6 image (boot-sector-style header); contains `/dos/FHI-sd.ifs` per blog. [1 §7.3][3]
- `NAVIVR/Linux_vr.img`: ext4, 1,471,152,128 bytes (voice data; not connected in the public lab). [1 §3.1][3]

---

## 2. Architecture at a glance

*(Mermaid source of this stack diagram: `fragments/software-architecture.mmd`.)*

```text
Apollo Lake SoC (4 cores; A3900-class)
└─ Apollo Lake boot firmware / Automotive Boot Loader (ABL)
   └─ eMMC: hvImage_abl_emmc.img (ext2) ── hvImage_abl_emmc (ipk. + ELF32 Multiboot)
      └─ QNX startup → QNX Neutrino 7 kernel + IFS (startup, kernel, scripts, drivers, qvm)
         ├─ QNX6 partitions /dev/hda6 | /dev/hda7 → /mnt2 (mount_qnxrootfs_*.sh)
         ├─ QNX host services/drivers: devb-sdmmc, devc-ser*, graphics-setup,
         │  audio-setup, network-setup, ocpbridge-setup, qnxapp-start, metermid-setup,
         │  guestos-setup
         └─ qvm (Intel VMX hypervisor in QNX)
            └─ guest_vm (original config: 3 vCPU, runmask 2,3)
               ├─ virtio-blk ×11 (rootfs, data, pdm, log, sdc, gracenote, speech, ramdisk)
               ├─ virtio-net ×2 (p2p_1→eth_inter, p2p_2), virtio-audio, vgpu-gvtg
               ├─ PCI passthrough: USB xHCI/xDCI, I2C ×3, SPI, SDIO, UART, CSE-HECI, BT/Wi-Fi, GPIO
               └─ Linux 4.9.52 guest (ADIT Genivi6)
                  ├─ systemd → mounts /data /pdm /log /sdc /ramdisk /opt/speech
                  ├─ Weston/Wayland + Mesa → Adobe AIR HMI (Director20FHI.swf) + ViewManager
                  ├─ GENIVI AudioManager + JACK/ALSA (snd-virtio-qnx) + AudioApp
                  ├─ carplayd + carplay_ps/iap2/ipod + GStreamer/ALSA + MFi via I2C
                  └─ bus_proxy / TCF telematics / Wi-Fi AP / TCF network manager
```

**The core architectural split:** QNX is the *platform owner* (boot, eMMC/QNX6, GPU virtualization, audio PCM endpoints, hypervisor, vehicle-side services); Linux is the *application guest* (HMI, audio middleware, CarPlay/Android Auto, telematics client, networking stacks). The boundary is made explicit by `linux.config_*`: a mix of **virtio devices** (block/net/audio/vGPU) and **PCI/MMIO/IRQ passthrough** (USB, I2C, SPI, SDIO, UART, GPIO, CSE, Wi-Fi/BT). [3 `NAVIHVOS/linux.config_2`]

---

## 3. Boot flow

### 3.1 Apollo Lake firmware → QNX host image (demonstrated structure; vendor boot steps inferred)

- **Demonstrated (lab/artifact):** the CP1.5 is Intel x86 Apollo Lake; "Apollo Lake boot code and drivers can be found in the firmware"; the boot image filename is `hvImage_abl_emmc.img`; it is an ext2 filesystem containing a single `hvImage_abl_emmc` file; that file begins with a 36-byte `ipk.` wrapper followed by an ELF32 Multiboot image; QEMU can direct-kernel boot the extracted ELF and reaches QNX's high-address region / `HLT` in early experiments. The Linux rootfs also contains an Apollo Lake SBI module (`sbi_apl.ko`) and an ABL-dependent Broxton/Apollo audio unit (`ConditionKernelCommandLine=ABL.version`). [1 §1.1, §7.1–7.2][3 `hvImage_abl_emmc.img`, `Linux_rfs.img` modules/systemd]
- **Inferred:** the production Apollo Lake boot chain (boot ROM / ABL) locates the ext2 `hvImage_abl_emmc.img` partition, reads `hvImage_abl_emmc`, strips the `ipk.` wrapper and starts the ELF32 Multiboot `startup`, which enters 64-bit QNX. The name "abl_emmc" and ABL references make this likely, but the vendor boot menu/ABL code was not publicly decompiled. [1][3]

### 3.2 QNX IFS and host boot

- **Demonstrated (blog/repo):** QNX packs `startup`, the kernel, boot scripts, drivers, and initial programs into an **IFS (Image Filesystem)**; the IFS builds the base runtime and then mounts later QNX6 filesystems. `ifsdump` on the extracted `hvImage` yields the IFS; the lab script `prepare_qnx_host.py` operates directly on the uncompressed startup + imagefs and requires these original imagefs entries (proving they exist in this build): [1 §7.1–7.4][2 `scripts/prepare_qnx_host.py`]
  - `scripts/emmc-setup.sh`
  - `scripts/mount-setup`
  - `scripts/qnxapp-start`
  - `scripts/graphics-setup`
  - `scripts/ocpbridge-setup`
  - `scripts/guestos-setup`
  - `scripts/network-setup`
  - `scripts/audio-setup`
  - `scripts/metermid-setup`
  - `sbin/devc-serpci`, `sbin/i2c-baytrail`, `lib/dll/pci/pci_hw-Intel_x86_APL.so.2.1`, `lib/dll/screen-debug.so`
- **Inferred boot order from names (not publicly listed as an ordered script):** `mount-setup`/`emmc-setup` establish storage; `qnxapp-start` starts host apps; `graphics-setup`, `audio-setup`, `network-setup` bring up platform services; `ocpbridge-setup` and `metermid-setup` start vehicle/meter bridges; `guestos-setup` starts the guest (`qvm`). The public lab **no-ops all of these except `emmc-setup.sh`**, replacing it with a serial-shell setup, precisely because it wants manual control of storage/guest startup. [1 §7.4][2]
- **QNX-side filesystem mounts (artifact):** `NAVIHVOS/mount_qnxrootfs_1.sh` = wait `/dev/hda6`, `mount -tqnx6 -r /dev/hda6 /mnt2`; `mount_qnxrootfs_2.sh` = same with `/dev/hda7`. This is the QNX6 rootfs A/B pair; QNX mounts it read-only when selected. [3]
- **QNX storage driver (demonstrated lab):** `devb-sdmmc blk cache=16m,maxio=1024,naming="a0#" cam quiet,pnp disk maxio=1024 sdio verbose=0 sdmmc verbose=0 &` binds the factory SD/eMMC driver. In the car's script it filters `idx=0,vid=0x8086,did=0x5acc` (Apollo Lake eMMC); QEMU's SDHCI is `1b36:0007`, so the lab removed the filter and got `/dev/hda`. [1 §8.4]
- **QNX IFS lab modifications (demonstrated, for boundary understanding):** the lab swaps the APL-specific PCI module for the generic x86 module (from `QNX_rfs.img:/dos/FHI-sd.ifs`), replaces the serial driver with `devc-ser8250` to use PC UARTs, inserts Linux `bzImage` and a trimmed qvm config into unused IFS slots, and **leaves `qvm` untouched**. This shows the lab changes *driver selection, init scripts and layout*, not hypervisor code. [1 §7.3–7.4][2]

### 3.3 `qvm` and the original Linux guest definition

Original qvm configurations are `NAVIHVOS/linux.config_1` … `_6` (4,559–4,622 bytes each; six variants; plus 256-byte `*.sign` files). All six share the same device/passthrough set; they differ only in which QNX rootfs partition is exported and whether the Linux root is `/dev/vda` or `/dev/vdb`: [3]

| Config | QNX rootfs virtio-blk | Linux cmdline root |
|---|---|---|
| `linux.config_1` | `/dev/hda7` ("QNX rootfs(2)") | `/dev/vda` |
| `linux.config_2` | `/dev/hda6` ("QNX rootfs(1)") | `/dev/vdb` |
| `linux.config_3` | `/dev/hda6` | `/dev/vda` |
| `linux.config_4` | `/dev/hda7` | `/dev/vdb` |
| `linux.config_5` | none | `/dev/vda` |
| `linux.config_6` | none | `/dev/vdb` |

**Core VM definition in every original config (demonstrated artifact):**
- `system guest_vm`; **three `cpu` blocks**, each `sched 11r`, `runmask 2,3` → 3 guest vCPUs restricted to QNX CPUs 2–3 (outer QNX has CPUs 0–3; CPU 0/1 left for QNX/shell). The blog's trimmed lab config drops this to **one** CPU because the 2-vCPU guest hung in Linux SMP bring-up. [1 §8.5–8.6][3]
- Memory: `pass loc 0x0,$asinfo_length{linuxram_low},m=$asinfo_start{linuxram_low}`, `reserve loc 0x7afe0000,0x20000` (128 KB USB-controller hole), `pass loc 0x100000000,$asinfo_length{linuxram_high},m=$asinfo_start{linuxram_high}`; these named regions come from QNX/startup BSP `asinfo` and must match the platform. [1 §8.5][3]
- Kernel: `load /mnt/vm/linux/bzImage`; original cmdline includes `root=/dev/vd{a|b} rootfstype=ext4 rootwait virtio_blk.queue_depth=64 … virtionet=a0:b0:c0:d0:e0:f1;eth_inter;172.16.21.3;255.255.255.0 … crashkernel=96M`. **`virtionet=` is vendor kernel ABI**, not standard Linux: missing it causes `do_setup_if → ic_setup_if_routes → mac_pton(NULL)` panic before userspace. [1 §4.2][3]
- Graphics cmdline: `drm_cpu=1 drmcpu_addrequest=0 video=DP-1:d video=DP-2:d video=DP-3:d video=HDMI-A-1:e video=HDMI-A-2:e i915.enable_guc_loading=0 i915.nuclear_pageflip=1 i915.fastboot=1 i915.avail_planes_per_pipe=0x000102 i915.enable_hangcheck=0 drm.edid_firmware=edid/EDID_CID.bin`. This is the CID/display contract. [3]
- Virtual devices: `ioapic` (`0xf8000000`), `ser8250` (I/O 0x3f8, IRQ 4), `timer8254`, `mc146818` RTC, `hpet` (0xf8008000), two `8259`, **two `virtio-net`** (`p2p_1` MAC …:f1 peer `/dev/vp0`, peerfeats `0x7fc3`; `p2p_2` MAC …:f2 peer `/dev/vp1`), **eleven `virtio-blk`**, **`virtio-audio`** (PCM endpoints), **`vgpu-gvtg vm_id 2`**, `pci-dummy` at PCI 0:24.0. [3]
- Virtual block backends (comments in config): `/dev/hda6` or `/dev/hda7` QNX rootfs(1/2); `/dev/ramex0` RAM disk for Linux; `/dev/hda14`/`hda13` voice recognition (2)/(1); `/dev/hda20` secure data; `/dev/hda18` Linux logging; `/dev/hda17` Linux backup; `/dev/hda16` Linux application data; `/dev/hda15` Gracenote; `/dev/hda12` Linux rootfs(2); `/dev/hda11` Linux rootfs(1). [3]
- PCI/MMIO passthrough: SDIO `8086:5ad0`, SPI `8086:5ac2`, UART `8086:5abe`, I2C0/1/2 `8086:5aac/5aae/5ab0`, USB xDCI `8086:5aaa`, xHCI `8086:5aa8`, CSE-HECI1 `8086:5a9a` (+ `0xfed01000` MMIO), BT/Wi-Fi `168c:003e`, GPIO north/southwest memories `0xF8C50000`/`0xF8C00000` and GPIO IRQ 14, plus ACPI SSDT `/etc/system/acpi/apl_ssdt.aml` describing GPIOs. [3]

**Guest disk naming (inferred from matching guest scripts to config order):** Linux's `vda…vdj` ordering corresponds to the **reverse** of the qvm `virtio-blk` declaration order. For example `linux.config_2` reversed gives `vda=hda11 (Linux rootfs1)`, `vdb=hda12 (Linux rootfs2)`, `vdc=hda15 (Gracenote)`, `vdd=hda16 (app data)`, `vde=hda17 (backup)`, `vdf=hda18 (log)`, `vdg=hda20 (secure)`, `vdh=hda13 (VR1)`, `vdi=hda14 (VR2)`, `vdj=ramex0`, `vdk=hda6 (QNX rootfs)`. This exactly matches the guest mount scripts (`vdc→/usr/etc/audio/gracenote`, `vdd→/data`, `vde→/pdm`, `vdf→/log`, `vdg→/sdc`, `vdh|vdi→/opt/speech`, `vdj→/ramdisk`, and `root=/dev/vdb`→`hda12`). Treat the reverse-order mechanism as inferred; the guest device expectations are directly demonstrated in the scripts. [3]

### 3.4 Linux guest boot and systemd

- Kernel has built-in **virtio-blk, virtio-net, ext4 and serial console** support; no initramfs is used in the lab; root is mounted directly and `init=/bin/sh` is used for manual control. In production, `/sbin/init` is systemd (systemd 230-era; rootfs has full systemd, units, targets). [1 §3.3, §4.1][3]
- Default target is **`multi-user.target`** (`/etc/systemd/system/default.target` → multi-user.target). Target chain: `basic.target` → `multi-user.target`, with `startup.target` and `graphics.target` in the `multi-user.target.requires` set. [3 `Linux_rfs.img` systemd files]
- Linux boot order (demonstrated from unit dependencies):

```text
systemd (multi-user.target)
├─ basic.target
│  ├─ volatile-fs.target  (tmpfiles-setup, sysmount-helper)        [/tmp,/var volatile]
│  ├─ persistent-partition.target (mount-data /data, mount-pdm /pdm, mount-log /log)
│  ├─ early-devices-setup (rtc_cmos, i915; DRM nodes) + setup-gpio + setup-uinput + usb-setup
│  └─ service_manager, bus_proxy, key, ntpd, spi-dev-setup, ivs_routing_adapter, ...
├─ startup.target
│  ├─ prcm (power/resource/mode coordinator)
│  ├─ adobeair  → Adobe AIR HMI (Director20FHI.swf)   [needs /data,/pdm, service_manager]
│  └─ sxedl
├─ graphics.target → weston.service (Weston/Wayland, Mesa, tty=1)
├─ multi-user.wants: audiomanager, DcmMuteService, dlt, setup-gpio, acpid, zram,
│                   unlzma-air (LZ4 HMI hibernation→/tmp), ca-cert-decryption
├─ multi-user.wants (via unit install): carplay.service
│  └─ requires ipod-auth.target (i2c-dev-setup) + weston + mdnsresponder +
│     early-devices-setup + persistent-partition + volatile-fs
└─ late-services.target (via late-services-helper) → jhi.service (Intel DAL/HECI)
```

- Network-less lab note: with `init=/bin/sh`, the blog manually mounts `/proc`, `/sys`, creates `/var/volatile/tmp`, `/var/volatile/log`, `/run`, `/data/tel`, and brings `lo` up; missing loopback made `carplayd`'s CoreFoundation event loop bind to `127.0.0.1` fail and return NULL → crash in `CFRunLoopAddSource`. [1 §4.3, §5.2]
- `carplay.service` is `Restart=always`, runs `/bin/carplayd` as root with supplementary groups `audio dlt graphics vpu i2c gpio adit-persistent`; environment sets `XDG_RUNTIME_DIR=/tmp`, `LD_LIBRARY_PATH=/usr/lib/gstreamer-1.0`, GStreamer registry under `/data/tel`. [3 `carplay.service`]

### 3.5 Three lab boot stages (demonstrated)

| Stage | Host | What runs | Key observations |
|---|---|---|---|
| Standalone Linux | Any x86-64 Linux, QEMU TCG | Factory `bzImage` + `Linux_rfs.img` as virtio disk | `init=/bin/sh`; manual env; `carplayd` RTSP 200; serial monitor; cores via second disk |
| QNX boot | QEMU TCG | Modified `hv-lab.elf` (IFS builder) | QNX serial shell on legacy UART; manual `devb-sdmmc`; no factory scripts/graphics/audio |
| Nested Linux | Intel x86-64 with KVM, `-enable-kvm -cpu host` | QNX HV in QEMU/L1 → `qvm` → Linux L2 | Requires nested VMX + APICv + shadow VMCS; qvm fails with `secondary procbased controls can not turn on 0x1` when APICv/shadow VMCS disabled; 1 vCPU works, 2-vCPU Linux hung at SMP bring-up |

[1 §4–8]

---

## 4. Update package layout

### 4.1 Outer ZIP / USB update structure (artifact + TSB)

The June 2024 community ZIP `FM1WxM073-980.zip` (4,032,953,363 bytes; SHA-256 `11186791da794ba34e23f505b071839c93b5c2949cf09697787cffdf57b78d59`) expands to `FM1WxM073-980/` with **3 folders + 2 CSV files**, matching the TSB statement "The update contains 3 folders and 2 files … all files must be replaced." [3][4]

```text
FM1WxM073-980/
├─ CID/                    CID (display) firmware
│  ├─ F61GBC/  HASHLIST.DAT (32 B) + LOADING_CID.KWI (66,560 B)
│  └─ F61GHC/  HASHLIST.DAT (32 B) + LOADING_CID.KWI (66,560 B)
├─ MSOC/                   Main SoC update packages (Base/Mid/High)
│  ├─ FM1WBM/ALLUPD-NAVI.pkg   4,667,448,942 B  (Base)
│  ├─ FM1WHM/ALLUPD-NAVI.pkg   6,260,236,474 B  (High, nav)
│  └─ FM1WMM/ALLUPD-NAVI.pkg   4,667,449,176 B  (Mid, inspected)
├─ VCPU/                   Voice/VCP images (four model variants)
│  ├─ F71SHV/  HASHLIST.DAT + LOADING_VCP.KWI (~500 KB)
│  ├─ F91WHV/  HASHLIST.DAT + LOADING_VCP.KWI
│  ├─ FC7WHV/  HASHLIST.DAT + LOADING_VCP.KWI
│  └─ FK1WHV/  HASHLIST.DAT + LOADING_VCP.KWI
├─ REPRO_MNG.csv           assembly/trim → MSOC/VCPU/CID mapping table
└─ ssm_repro.csv           SSM reprogramming manifest (A1.PKG…A12.PKG etc.)
```

- `REPRO_MNG.csv` directly maps assembly/model codes (e.g. `468700452*`) to a trim (`FM1WMM`, `FM1WHM`, `FM1WBM`), a **VCPU** variant (`F71SHV`, `FK1WHV`, `F91WHV`, `FC7WHV`), and a **CID** variant: **`F61GHC` for Mid/High**, **`F61GBC` for Base**. This is why the user must choose the matching `MSOC/FM1W*` folder and why a Base package on a Mid unit gives "Software Loading Unsuccessful". [3][4]
- TSB 15-305-22R describes the extracted USB folder as 3 folders + 2 files and illustrates an example `F91WxM053-880` with different names (`CD`, `MGDC`, `VPH`; `REFBO_MMG.csv`, `sem_mpro.csv`). The downloaded June 2024 concrete archive uses `CID`, `MSOC`, `VCPU`, `REPRO_MNG.csv`, `ssm_repro.csv`; exact folder names vary by release/illustration, but the 3+2 rule matches. [4]
- `HASHLIST.DAT` in the ZIP folders is a smaller 32-byte manifest: 16-byte header + a 12-byte NUL-padded filename (`LOADING_CID.` / `LOADING_VCP.`) + 4-byte CRC-32 (e.g. `65ab d71c`, `5234 0961`). Separate from `HASHLISTEX.DAT` inside ALLUPD. [3]
- Other TSB-documented update behavior: USB NTFS ≥64 GB, dedicated/empty, no renames; installation via Dealership Mode / SSM5-R; 15–20 min; "USB authentication check" timeout and "USB verification failure due to data mismatch" failure modes; RC7 notes "Security for update have been strengthened." These gates are **not** publicly reversed. [4]

### 4.2 `ALLUPD-NAVI.pkg` container (artifact)

`scripts/unpack_pkg.py` parses a big-endian indexed container. Verified on `FM1WMM/ALLUPD-NAVI.pkg`: [2][3]

| Field | Value |
|---|---|
| Package size | 4,667,449,176 bytes |
| Header size | 4,212 bytes |
| `platform` (32-byte field at 0x08) | `NAVI` |
| `release` (counted string 0x2C/0x30) | `2000-01-01-01` (placeholder-looking) |
| `format_tag` (0x54..0x58) | `TIFF` |
| Group count (0x58) | 4 |
| Groups (name / version / entries) | `NAVIQRFS` / `FM1WMM073-980` / 2; `NAVILRFS` / `FM1WMM073-980` / 2; `NAVIHVOS` / `FM1WMM073-980` / 19; `NAVIVR` / `FM1WMM073-980` / 2 |
| Total entries | 25 (all `entry_type=2`) |

Format details (from parser): group header name (max 32) + version (max 32) + entry_count at +0x48, entries start +0x4C and are 152 bytes each: 128-byte counted name, `entry_type` at +0x84, 64-bit `size` at +0x88, 64-bit `offset` at +0x90. Entry offsets/sizes are bounds-checked against the package. [2]

### 4.3 Complete `ALLUPD-NAVI.pkg` file inventory (Mid)

| Group | File | Size (bytes) | Role / notes |
|---|---|---:|---|
| `NAVIHVOS` | `bzImage` | 6,491,568 | Linux 4.9.52-i915-gvt_qnx-gdecfd5b guest kernel |
| | `bzImage.sign` | 256 | detached signature/hash blob (format unknown) |
| | `linux.config_1`…`_6` | 4,622×4, 4,559×2 | six original qvm configs (see §3.3) |
| | `linux.config_1.sign`…`_6.sign` | 256 each | detached blobs; one per config |
| | `hvImage_abl_emmc.img` | 29,360,128 | ext2 containing `hvImage_abl_emmc` (QNX boot image) |
| | `mount_qnxrootfs_1.sh` | 110 | waits `/dev/hda6`, mounts QNX6 read-only at `/mnt2` |
| | `mount_qnxrootfs_2.sh` | 110 | waits `/dev/hda7`, mounts QNX6 read-only at `/mnt2` |
| | `hmvup.sh` | 34 | `#!/bin/sh` + `/usr/bin/hv_soft_vup &` (purpose inferred: hypervisor software "VUP" hook) |
| | `HASHLISTEX.DAT` | 2,896 | 16-byte header + **18** records (record size 160) |
| `NAVILRFS` | `Linux_rfs.img` | 2,709,520,384 | ext4 Linux rootfs (23,227 files) |
| | `HASHLISTEX.DAT` | 176 | 16-byte header + 1 record (record 160) |
| `NAVIQRFS` | `QNX_rfs.img` | 450,887,680 | QNX6 filesystem image (contains `/dos/FHI-sd.ifs`) |
| | `HASHLISTEX.DAT` | 176 | 16-byte header + 1 record |
| `NAVIVR` | `Linux_vr.img` | 1,471,152,128 | ext4 voice recognition data (not used in public lab) |
| | `HASHLISTEX.DAT` | 176 | 16-byte header + 1 record |

- **Integrity:** `verify_hashlistex.py` accepts header `>4H` (`header_size=16`, `count`, `record_size>=132`, `flags=0x8000`) and records of 128-byte NUL-padded filename + big-endian CRC-32. In this package `record_size=160`; all 21 records across 4 `HASHLISTEX.DAT` files verify OK (`exit 0`). This is a **CRC-32 integrity manifest, not an auth signature**. [2][3]
- **Signatures:** the 256-byte `.sign` files next to `bzImage` and each `linux.config_*` are random-looking detached blobs; no public code verifies them, and their algorithm/key is unknown. `hvImage_abl_emmc.img` has **no separate `.sign`** file, and `hmvup.sh`/mount scripts have none. Whether production boot/update enforces these signatures is unknown (the lab modified the QNX image without hitting a signature gate, but that does not prove production is unverified). [2][3][4]

### 4.4 Partition / filesystem map

| Role | QNX device | Linux device | Linux mount / script |
|---|---|---|---|
| QNX rootfs 1 / 2 | `/dev/hda6`, `/dev/hda7` | `vdk` (when exported) | QNX mounts `/mnt2` read-only (`mount_qnxrootfs_*`) |
| Linux rootfs 1 / 2 | `/dev/hda11`, `/dev/hda12` | `vda` or `vdb` | Linux `/` (cmdline `root=`) |
| Gracenote | `/dev/hda15` | `vdc` | `/usr/etc/audio/gracenote` (ro) |
| Application data | `/dev/hda16` | `vdd` | `/data` (`blockmount_data.sh`) |
| Backup / PDM | `/dev/hda17` | `vde` | `/pdm` (`blockmount_pdm.sh`, journaled) |
| Logging | `/dev/hda18` | `vdf` | `/log` (`blockmount_log.sh`) |
| Secure data | `/dev/hda20` | `vdg` | `/sdc` (ro; `blockmount_sdc.sh`) |
| Voice recognition 1 / 2 | `/dev/hda13`, `/dev/hda14` | `vdh` or `vdi` | `/opt/speech` (ro; selected by `root=/dev/vda` vs `vdb`) |
| RAM disk | `/dev/ramex0` | `vdj` | `/ramdisk` (`mount-ramdisk.sh`) |

QNX→Linux `vdX` mapping is **inferred** (reverse declaration order) but matches every guest blockmount script; Linux mount points/options are **demonstrated artifacts**. [3]

---

## 5. Userspace services and init

### 5.1 Display / graphics path

**Demonstrated (artifact + blog):**
- The GPU is **Apollo Lake integrated graphics** using the **i915** driver and **GVT-g** virtualization interface; the Linux kernel build string is `4.9.52-i915-gvt_qnx-gdecfd5b`, and the guest cmdline contains extensive i915/GVT-g and CID EDID options (`drm_cpu=1`, `drm.edid_firmware=edid/EDID_CID.bin`, `i915.avail_planes_per_pipe=0x000102`, `i915.nuclear_pageflip=1`, etc.). [1 §1.3, §3.3][3]
- qvm creates **`vgpu-gvtg` with `vm_id 2`**; QNX side runs `graphics-setup`; QNX passes GPIO + ACPI SSDT used by display/GPIO. [3][2]
- Linux display stack: `early-devices-setup` loads i915; `weston.service` starts `/usr/bin/weston --tty=1` as user `ivilinux` with Mesa DRI path `/usr/lib64/mesadri`, XDG runtime `/tmp`, DLT logging; `graphics.target` synchronizes graphics consumers. [3]
- HMI: `adobeair.service` runs `/usr/bin/adobeair.sh` → `AIRPlayer /usr/etc/hmi_contents/Director20FHI-app.xml -extdir /usr/etc/hmi_contents/extdir`. Main content is **`Director20FHI.swf` (155,191,542 bytes)**; extension dir contains ANEs including `ServiceContainer.ane` (`libHMIsvcontainer.so`), `SystemdAdapter.ane`, and many HMI service libs. `unlzma-air.service` LZ4-decompresses `air_hibernation.dat.lz4` to `/tmp/air_hibernation.dat` for fast HMI resume. [3]
- Surface management: `ViewManager.service` starts after `service_manager` + `weston` + `key`; its strings include meter/HMI/CarPlay-map surface handling (`surfaceChangedProcessingMeterMap`, `surfaceChangedProcessingMeterHmi`, `surfaceChangedProcessingMeterCarPlayMap`, `switchLayer`). `volumedisplay.service`, `rvc.service` (rear camera) and `audioapp.service` also run as separate graphics consumers. [3]
- CarPlay display contract: `/etc/pfcfg/carplay.cfg` sets `display-width 1080`, `display-height 1172`, `display-fps 30`, `display-uuid`, input capabilities. Physical CID is 1080×1920 portrait; CarPlay uses a 1080×1172 region. CarPlay smoketests expect the phone screen on "LVDS0" (ADIT reference board naming; CP1.5 drives the CID over LVDS per project hardware notes). [3][1 §1.3]

**Inferred:** QNX owns the physical Apollo Lake display pipeline/CID output; Linux i915-GVT-g renders into a virtual GPU that QNX composes/scans out. The blog's statement "getting a picture also involves drivers, graphics libraries and application configuration" and the presence of `graphics-setup` + `vgpu-gvtg` support this, but the QNX display service was not run in the lab. [1 §1.3][3]

### 5.2 Audio path

**Demonstrated (artifact):**
- qvm original config defines **`vdev virtio-audio`** mapping guest audio to QNX PCM endpoints `pcmC0D0p`, `pcmC0D1p`, `pcmC0D3c…D8c`, `pcmC0D9p` (one capture endpoint `D2c` commented out), with `flow_control 1` and `data_sched_prio 12`. QNX has `audio-setup` in its boot scripts. [3]
- Linux guest loads **`snd-virtio-qnx.ko`** via `audio-setup-virtio.service` (`ConditionVirtualization=vm`), and `/etc/alsa-brd-cfg/virtio/kmodules_loader.conf` explicitly says the ALSA PCM devices "need to be aligned with the devices configured in the qvm configuration (vdev virtio-audio)". [3]
- Linux audio middleware: **GENIVI AudioManager** (`audiomanager.service`, `/usr/bin/AudioManager -T`), **JACK** (`jack.service`, `jackd -R -P 99 -d alsa -p 96 -n 2` after `audio-setup.target`), `audioapp_ps`, `soundsetting_ps`, `DcmMuteService` (runs before `startup.target`), `externalinaudio_ps`, `btaudio_ps`, `a2dpplayer`, `voiceout`, `interruptvoiceservice`. [3]
- QNX side boots with audio virtualization script; lab **no-ops `audio-setup.sh`** and doesn't attach a QEMU audio backend, so no sound is reproduced. [2]
- CarPlay audio plugins: `libcarplay-alsa.so`, `libcarplay-audio-codec.so`, `libcarplay-gstreamer.so`, `libcarplay_composite.so`; `carplay.cfg` declares supported formats (PCM 16/24/48 kHz, AAC-LC 44.1/48 kHz, Opus) and an AAC decoder (`sasken_eaacdec`). [3]

**Inferred:** physical codec/amplifier/tuner hardware is owned by QNX; the Linux guest sees only virtio-audio PCM endpoints. The `audio-setup-x86-broxton-gpmrb.service` references `snd-soc-bxt_gpmrb`, `snd-soc-skl`, `snd-soc-tdf8532` and `dirana-init /dev/i2c-4 1C`, which are ADIT reference-board audio bring-up artifacts, not necessarily the CP1.5 production path. [3]

### 5.3 Network path

**Demonstrated (artifact + lab):**
- Original config has **two virtio-net pairs**: `p2p_1` MAC `a0:b0:c0:d0:e0:f1`, `peer /dev/vp0`, `peerfeats 0x00007fc3`; `p2p_2` MAC `a0:b0:c0:d0:e0:f2`, `peer /dev/vp1`. Kernel cmdline binds `eth_inter` to `a0:b0:c0:d0:e0:f1;172.16.21.3;255.255.255.0`. `bus_proxy` runs with `--nic=eth_inter --dscvrtxaddr=172.16.21.2`; `ntpd` binds `-I eth_inter`. The production firewall file comments `# Linux-Hypervisor` on `eth_inter` rules: BusProxy TCP 65432–65442, UDP 54321; Diag UDP 54008; Navi TCP 56000; Mode TCP 64506; NTP UDP 57001–57002; ICMP. [3]
- Guest Wi-Fi path: `wifi-setup.service` loads modules (`kmodule_loader` config names `mwifiex_pcie`) and renames `mlan0`→`wlan0`; `wlan_load.service` runs `start_wlan_ko.sh`; `cfg80211_load.service`; `aautowifi-*`/`cplay-hostapd`/`cplay-dhcpd` bring up AP/DHCP. `cplay-hostapd.conf` SSID `CarPlay-WiFi`, 2.4 GHz channel 6, Apple vendor elements/interworking; `cplay-dhcpd` uses `wlan0` 10.0.0.1/24. [3]
- Guest Wi-Fi hardware passthrough: qvm passes PCI `168c:003e` (Qualcomm Atheros class) to the guest; USB xHCI/xDCI are passed too, and Bluetooth uses BlueZ (`iap2_bluetooth.service` runs `bluetoothd`). Note: the rootfs `wifi-setup.conf` names `mwifiex_pcie` (Marvell), and no matching `.ko` was found in this package's module list; driver may be built-in/absent/board-generic — **open discrepancy**. [3]
- Firewall: default `INPUT/FORWARD DROP`; dev rule set (`ipt_rules.v4`) allows `lo`, `wlan+` CarPlay ports **5001,6030,7000 TCP** and **5020,6000,6003,6011,6020,5353 UDP**, DHCP/DNS, `usb+` mirrorlink, `eth0` SSH/DLT/VNC. The production `ipt_rules_dn.v4` adds the `eth_inter` Linux-hypervisor rules above. Public lab used `eth_inter` but the dev rules had no inbound 7000 on it, so the blog adds `iptables -I INPUT 1 -i eth_inter -p tcp --dport 7000 -j ACCEPT`. [1 §5.3][3]
- Telematics/DCM client: guest modules `net_adp.ko` and `cdc_dcm.ko`; services `tcf_network_manager`, `tcf_dcmbridge`, `tcf_telematics_utility`, `tcf_telematics_arbitrator`, `tcf_smartphone_networkmanager`, `pppd`, `tel` (`start_tel_service.sh`), `telwifi`, `dhcpd-telwifi`. DCM 4G/FOTA is a separate vehicle module (not in package). [3]
- Lab path: QEMU user net `hostfwd 127.0.0.1:17000 → guest :7000`; guest `carplayd` listens on `:7000` (hex `1B58`); `probe_rtsp.py` sends `OPTIONS * RTSP/1.0` and gets `RTSP/1.0 200 OK`. Lab adds a virtio-net only in stage 1; nested stage does not add virtio-net (blog notes it can be added later). [1 §4–5, §8.5][2]

**Inferred:** `/dev/vp0` and `/dev/vp1` are QNX-side endpoints of the two virtio-net links; `eth_inter` (`172.16.21.3`) is the guest side of the internal Linux↔QNX network, `172.16.21.2` is the QNX-side peer used by `bus_proxy`/service discovery; the second link `p2p_2` likely serves a second QNX/guest network function but is not documented publicly. QNX `network-setup` is the host-side network bring-up. [1][2][3]

### 5.4 CarPlay / iAP2 path

**Demonstrated (blog + artifact):**
- Phone link layers: USB via guest xHCI/xDCI passthrough + iAP2 USB plugins (`libipod-iap2_usb_*`, `libipod-iap2-usb-*`); wireless via `cplay-hostapd`/`cplay-dhcpd` + `iap2-wireless` (`iAP2WirelessCore.out`) + Bluetooth (`bluetoothd`, `libipod-bt*`, `iap2_bluetooth`). `carplay-wifi-smoketest.sh` requires iPhone, Bluetooth dongle, wireless adapter, Apple auth chip. [3]
- Core daemons/units: `carplay.service` (`/bin/carplayd`), `carplay_ps.service` (`/usr/bin/carplay_ps`), `carplayroutingadapter.service` (`/usr/bin/carpampl_ps`), `iap2_service.service` (`/bin/iap2_service`), `iap2-wrapper.service` (`/usr/bin/iAP2WrapperCore`), `iap2-wireless.service` (`/usr/bin/iAP2WirelessCore.out`), `ipod.service` (`ipod_ps`), `ipod-player.service` (`/bin/iPodPlayerCore.out`), `mdnsresponder.service`. [3]
- Libraries: `libcarplay-plugin-core.so`, `libcarplay-plugin.so`, `libcarplay-gstreamer.so`, `libcarplay-alsa.so`, `libcarplay-audio-codec.so`, `libcarplay-wl-touch.so`, `libcarplay-msgq-manager.so`, `libcarplay-script-control.so`, `libcarplay-test-*`, `libcarplay_composite.so`; `libipod-auth.so`, `libipod-auth-com.so`, `libipod-prot.so`, `libipod-iap2-*`, `libipod-usb-host_hidapi.so`. [3]
- Auth: `libipod-auth.so` calls `MFiPlatform_Initialize`, `MFiPlatform_CopyCertificate`, `MFiPlatform_CreateSignature`, etc.; underneath is an MFi authentication chip on **`/dev/i2c-1`** (register 16, `IPOD_AUTH_CP_AUTODETECT=1`; reset/ready GPIOs disabled `-1` in `IPOD_AUTH.cfg`; blog describes I²C/GPIO). Without the chip, session setup returns **403 Forbidden**; the lab stubs the symbols via `LD_PRELOAD`. A 16-bit vs 64-bit output-length ABI mismatch in the stub showed the original function zero-extends a 16-bit length into a 64-bit output field. [1 §5.4][3 `etc/pfcfg/IPOD_AUTH.cfg`]
- `carplay.cfg`: `core-model SUBARU`, `core-manufacturer DENSO`, `core-osInfo GNU/Linux`, display 1080×1172@30, input capabilities, extended feature `vocoderInfo` (required for wireless CarPlay), audio format masks, `CP_TBT_METER_DISP_ON=yes` / `CP_TBT_ROUTE_GUIDANCE_UPDATE=yes` in `carplay_ps.service` (turn-by-turn to meter). [3]
- RTSP endpoint: `carplayd` binds TCP 7000 (visible in `/proc/net/tcp` as `1B58`, state `0A` LISTEN) and answers `OPTIONS * RTSP/1.0` with `RTSP/1.0 200 OK`; firewall allows 7000 on `wlan+`. [1 §5.3][3]

**Inferred:** the video path is CarPlay → GStreamer → Wayland surface (layer managed by ViewManager/Weston) → i915/vGPU → QNX graphics → CID; the audio path is CarPlay → GStreamer/ALSA → virtio-audio → QNX PCM endpoints → physical audio. `carplay_ps`/`carpampl_ps` manage phone state and meter map routing. None of the video/audio paths were exercised beyond RTSP in the public lab. [1][3]

### 5.5 Other cross-boundary services

- **`bus_proxy`** (Linux) with `--nic=eth_inter --dscvrtxaddr=172.16.21.2` plus `IVSRoutingAdapter` (`usr/bin/IVSRoutingAdapter`) carry vehicle info/mode data between Linux HMI services (HMI ANEs `libVehicleInformationServicesvcontainer.so`, `libVehicleParametersvcontainer.so`, `libVehicleCustomizationsvcontainer.so`) and a QNX-side service bus; `--nic=eth_inter` + firewall port list (`BusProxy`, `Mode`, `Navi`, `Diag`) show the boundary. [3]
- **Intel JHI/DAL**: `jhi.service` = "Intel Dynamic Application Loader Host Interface (JHI)", runs `/usr/sbin/jhid` in `late-services.target`, set up by `jhi-setup.service` + `jhi-dal-vm-reset.service`; matches qvm CSE-HECI1 PCI passthrough `8086:5a9a`/`0xfed01000`. [3]
- **Vehicle CAN**: no CAN interface/device in the qvm config or Linux network rules; project hardware research places HS-CAN on the QNX platform side. Linux sees vehicle data through the QNX service boundary, not a raw CAN controller. [3][project hardware fragment]

---

## 6. QNX ↔ Linux boundary summary

| Resource | QNX host side | Linux guest side | Evidence |
|---|---|---|---|
| Firmware/boot/hypervisor | ABL image, QNX startup/kernel/IFS, `qvm` | Linux kernel loaded from `/mnt/vm/linux/bzImage`; `qvm` creates VM | [1][3] |
| Storage | `devb-sdmmc` owns eMMC; QNX6 `hda6/hda7`; QNX6 rootfs mounted `/mnt2` | virtio-blk ext4 partitions; systemd mounts `/data /pdm /log /sdc /opt/speech /ramdisk` | [1 §8.4][3] |
| GPU/display | `vgpu-gvtg vm_id 2`, `graphics-setup`, physical display | i915-gvt_qnx + Weston + AIR HMI + ViewManager | [1][3] |
| Audio | `audio-setup`, PCM endpoints | `virtio-audio` + `snd-virtio-qnx` + AudioManager/JACK | [3] |
| Internal net | `/dev/vp0`, `/dev/vp1`, `network-setup` | `eth_inter` 172.16.21.3 (peer .2), `bus_proxy`, `ntpd` | [1][3] |
| USB/I2C/SPI/SDIO/UART/GPIO/Wi-Fi/BT | PCI/MMIO passthrough configured by qvm | Linux owns devices; MFi chip on `/dev/i2c-1`, USB phone link | [3] |
| Telematics | (QNX side not public) | `cdc_dcm.ko`, `net_adp.ko`, TCF/PPP/tel services | [3] |
| Vehicle bus | QNX side (HS-CAN; `ocpbridge-setup`, `metermid-setup`) | no raw CAN; `bus_proxy`/IVS adapter to QNX | inferred / [3] |

**Why this matters:** the boundary is both a **virtio device boundary** (storage/network/audio/vGPU) and a **PCI passthrough boundary** (USB/I2C/SPI/Wi-Fi/BT/GPIO). "Keep QNX untouched and modify Linux" protects the hypervisor/host boot/vehicle side but does **not** isolate the things passed through to Linux (USB, Wi-Fi, BT, I2C including MFi, GPIO, display rendering). [3]

---

## 7. What the offline lab reproduces — and what it does not

### Demonstrated in the public lab

- Unpack `ALLUPD-NAVI.pkg`, verify `HASHLISTEX.DAT`, identify image layers, boot **factory Linux kernel + ext4 rootfs** under QEMU (TCG or KVM), reach a PID-1 shell. [1 §3–4]
- Fill a minimal runtime (`/proc`, `/sys`, volatile dirs, loopback, firewall rule) and start **factory `carplayd`**; verify TCP 7000 LISTEN and **RTSP `OPTIONS` → `200 OK`** end-to-end from host through QEMU user-net forwarding → virtio-net → guest firewall → app. [1 §5.1–5.3][2]
- Handle MFi hardware dependency with **`LD_PRELOAD` symbol stubs** (`MFiPlatform_*`) and demonstrate the 64-bit output-length ABI issue. [1 §5.4]
- Serial control channel over TCP (`serial_cmd.py` with random exit-code marker), QEMU monitor socket, GDBstub; persistent second disk for tools/logs/cores; core collection + offline GDB with matching sysroot. [1 §6][2]
- Boot a **modified QNX host image** in QEMU: generic `devc-ser8250` on legacy PC UARTs, generic x86 PCI module, serial shell; manual `devb-sdmmc` binding to QEMU SDHCI after removing `vid/did` filter. [1 §7–8.4][2]
- On an **Intel KVM host with nested VMX + APICv + shadow VMCS**, run **original `qvm`** and boot nested Linux with single vCPU, virtio-blk root, and second serial port. (In a virtualized L0 without APICv/shadow VMCS, qvm rejects VMX setup; 2-vCPU Linux hung in SMP bring-up.) [1 §8.1, §8.5–8.6]

### Not reproduced by the public lab

- **Apollo Lake boot ROM/ABL and production boot flow**: QEMU direct-boots Linux bzImage or extracted QNX ELF; no full eMMC partition table, no ABL execution, no verified/signed boot gate, no full multi-partition disk layout (single ext4 SD slice in nested lab; multi-partition work in §8.7 not published as scripts). [1 §7–8]
- **QNX factory services/scripts**: all of `mount-setup`, `qnxapp-start`, `graphics-setup`, `ocpbridge-setup`, `guestos-setup`, `network-setup`, `audio-setup`, `metermid-setup` are replaced with no-ops; QNX6 rootfs is not mounted/used except extracting `FHI-sd.ifs` drivers. [2][1 §7.4]
- **Display/GPU**: headless (`-display none`); no GVT-g/vgpu-gvtg, no Weston/AIR output, no CID/LVDS panel, no touch/camera/ViewManager surfaces. [1 §1.3, §9.2][3]
- **Audio**: no QNX audio setup, no virtio-audio/PCM, no AudioManager/JACK/amps/codec. [1][2]
- **Vehicle bus/CAN**, radio/tuners, NFC, SiriusXM, Gracenote, rear camera, DCM/telematics, Wi-Fi/Bluetooth radio, SDIO. [1 §1.3][3]
- **Full original qvm config**: lab trims to 1 vCPU, 1 virtio-blk, serial, no virtio-net/virtio-audio/vgpu/PCI passthrough; original 3-vCPU + 11-block + PCI-passthrough layout is not exercised. [1 §8.5][2]
- **Production init**: `init=/bin/sh` bypasses systemd; systemd units/mounts/D-Bus/service management are not run. [1 §4.3][3]
- **Update installer / trust boundary**: USB authentication check, update verification, `.sign` enforcement, FOTA/DCM path are not exercised. [4][3]
- **MFi chip**: replaced by stubs; no real authentication; no iAP2/CarPlay session beyond RTSP OPTIONS. [1 §5.4]

---

## 8. Demonstrated vs inferred vs unknown

**Demonstrated (lab):** factory Linux boot; `carplayd` RTSP 200; `virtionet=` kernel dependency; missing loopback crash; MFi stub + ABI; QNX IFS lab boot and serial shell; `devb-sdmmc` filter issue; nested qvm boot requiring APICv/shadow VMCS; 2-vCPU Linux SMP hang; headless/partial scope. [1][2]

**Demonstrated (artifact, this pass):** package hashes/layout; four groups and 25 entries; six qvm configs and their differences; qvm device topology (3 vCPU, 2 virtio-net, 11 virtio-blk, audio, vgpu, PCI pass); systemd target/service graph; HMI AIR/Weston stack; audio and network service configs; firewall port maps; CarPlay/iAP2 service set and I2C auth config; Linux partition mount scripts; HASHLISTEX records pass. [3]

**Inferred:** ABL loads `hvImage_abl_emmc`; QNX script execution order and roles; QNX display composition/Gvt-g and audio PCM ownership; `vp0/vp1` ↔ `eth_inter`/second link roles; reverse virtio-blk ordering map; which of the six `linux.config_*` applies to which trim; `hmvup.sh` = hypervisor soft version-up; VCPU = voice/audio coprocessor family; ViewManager/`metermid` meter linkage; vehicle CAN stays in QNX. [1][3]

**Unknown:** QNX boot script contents/order; QNX Neutrino exact version/patch; `/mnt/vm` mount/selection logic; how a config variant is chosen; signature algorithm/key and enforcement; update auth; Wi-Fi driver identity (config says `mwifiex_pcie` but no module found); QNX-side network/vehicle service internals; whether the six configs correspond to trims, board revisions or A/B slots; physical DCM/FOTA interaction. [3][4]

---

## 9. Open questions for follow-up

1. Extract and read the QNX IFS scripts (`emmc-setup.sh`, `guestos-setup`, `ocpbridge-setup`, `metermid-setup`, etc.) to confirm boot order, `/mnt/vm` mount, config selection and QNX-side services. `prepare_qnx_host.py` proves their names/entries; `ifsdump` on a decompressed image would expose contents.
2. Reverse the 256-byte `*.sign` files' role (per-file signature vs hash) and whether production boot/update verifies them; inspect `hvImage` wrapper signature area and USB auth path.
3. Determine which `linux.config_1…6` is selected on a 2024 Crosstrek Mid and what the QNX-rootfs export variants (`hda6`/`hda7`/none, `vda`/`vdb`) mean (A/B slots? trim/board?).
4. Map QNX `virtio-audio` PCM endpoints to physical codec/amplifier paths; confirm whether `audio-setup-x86-broxton-gpmrb` is reference-only.
5. Map QNX `graphics-setup`/display pipeline and GVT-g vGPU output to the CID; confirm ViewManager / `metermid` meter-display sharing.
6. Resolve Wi-Fi driver mismatch (`mwifiex_pcie` vs `168c:003e` passthrough) and whether QNX or Linux owns the radio firmware.
7. Run the full 3-vCPU original qvm config on a bare-metal Intel KVM host (and with virtio-net/audio/vgpu) to see which parts of the factory topology work under emulation.

---

## Sources

[1] **Sparktour — "From bzImage to Nested VMs: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM"** (2026-10-19, last mod 2026-11-16)
https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation/
- §1.1: "Apollo Lake boot code and drivers can be found in the firmware… QNX Hypervisor/QNX Neutrino together with Linux: QNX handles low-level boot, drivers and some user-space services, and qvm creates a virtual machine in that environment to run the Linux kernel and its applications."
- §3.1: package fingerprint `ALLUPD-NAVI.pkg`, 4,667,449,176 bytes, SHA-256 `c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab`, group `FM1WMM073-980`; image table (`NAVIHVOS/bzImage`, `NAVILRFS/Linux_rfs.img`, `NAVIQRFS/QNX_rfs.img`, `NAVIHVOS/hvImage_abl_emmc.img`, `NAVIHVOS/linux.config_*`, `NAVIVR/Linux_vr.img`).
- §3.3: `ID="mel-automotive-adit"`, `NAME="ADIT embedded Linux Platform - Genivi6  - MGC drop COS2"`, `VERSION_ID="2017.02"`; kernel `4.9.52-i915-gvt_qnx-gdecfd5b`; built-in virtio-blk/net/ext4/serial.
- §4.2: `virtionet=<MAC>;<interface name>;<IPv4 address>;<netmask>`; panic chain `do_setup_if → ic_setup_if_routes → mac_pton(NULL)`.
- §5.3: port `1B58` = 7000 LISTEN; `iptables -I INPUT 1 -i eth_inter -p tcp --dport 7000 -j ACCEPT`; `RTSP/1.0 200 OK`.
- §5.4: MFi functions `MFiPlatform_Initialize`, `MFiPlatform_CopyCertificate`, `MFiPlatform_CreateSignature`; 403 without chip; 16-bit vs 64-bit length ABI.
- §7.1: `hvImage_abl_emmc` 36-byte `ipk.` wrapper + ELF32 Multiboot; QNX IFS of startup/kernel/boot scripts/drivers/programs.
- §7.4: IFS lab adjustments: generic `devc-ser8250`, generic PCI module, serial shell, "suspend graphics, audio and factory auto-mount services", Linux kernel/qvm config in IFS, "qvm stays original".
- §8.4: car script filter `idx=0,vid=0x8086,did=0x5acc`; QEMU SDHCI `1b36:0007`.
- §8.5–8.6: one cpu block/runmask 2,3; `secondary procbased controls can not turn on 0x1`; nested/APICv/shadow VMCS table; 2-vCPU SMP hang.
- §9.2 table: "Graphics, audio and CAN are not yet connected" / "QNX user space … suspend several factory autostart services"; "qvm Single vCPU, single root disk, serial configuration".

[2] **sparkcyf/subaru-denso-tools** (commit `2858f414c7bfc5c299b3d2b27d887baaa5e9ed8f`, 2026-10-20)
https://github.com/sparkcyf/subaru-denso-tools
- `scripts/unpack_pkg.py`: "List or extract the big-endian Subaru ALLUPD package container." Constants `GROUP_NAME_SIZE=32`, `GROUP_VERSION_SIZE=32`, `ENTRY_NAME_SIZE=128`, `ENTRY_SIZE=152`; fields platform at `header[8:40]`, release at `0x2C/0x30`, format tag at `0x54`, group count at `0x58`, group offsets at `0x5C`; entry type at `+0x84`, size `>Q` at `+0x88`, offset `>Q` at `+0x90`.
- `scripts/verify_hashlistex.py`: "Verify Subaru HASHLISTEX.DAT CRC-32 records against sibling files." Header `>4H`; requires `header_size==16`, `flags==0x8000`, 128-byte name + big-endian CRC-32; `zlib.crc32`.
- `scripts/prepare_qnx_host.py`: "Build an offline, headless QNX lab image from the FM1 update's own files. Does not modify inputs, qvm, authentication code, or any physical device." Replaces `sbin/devc-serpci` with `devc-ser8250`, `lib/dll/pci/pci_hw-Intel_x86_APL.so.2.1` with `pci_hw-Intel_x86.so.2.0`; rewrites `scripts/emmc-setup.sh`; no-ops `mount-setup`, `qnxapp-start`, `graphics-setup`, `ocpbridge-setup`, `guestos-setup`, `network-setup`, `audio-setup`, `metermid-setup`; stores bzImage/config as `scripts/bzImage` / `scripts/linux.config`; renames/rechecks imagefs; manifest `"purpose": "offline headless QNX lab; qvm unchanged"`.
- `examples/linux-qvm.conf`: "A lab configuration: one vCPU, serial console, one Linux root disk." / "No QNX filesystem is exported to the guest." qvm `cmdline "root=/dev/vda … init=/bin/sh console=ttyS0,115200n8"`.
- `scripts/serial_cmd.py`: sends command + `echo <marker>_RC_$?`, waits for marker; `scripts/probe_rtsp.py`: sends `OPTIONS * RTSP/1.0`, expects `RTSP/1.0 200`.

[3] **June 2024 CP1.5 update package** — `FM1WxM073-980.zip`, inner `FM1WMM/ALLUPD-NAVI.pkg` (group `FM1WMM073-980`)
Source folder: https://drive.google.com/drive/folders/1934DeFCbt_HCfl5JaINI8qkyyYCvcT8G (linked from https://www.gen6firmware.com/)
- ZIP SHA-256 `11186791da794ba34e23f505b071839c93b5c2949cf09697787cffdf57b78d59`; package SHA-256 `c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab` (matches [1]).
- ZIP contents: `FM1WxM073-980/CID/{F61GBC,F61GHC}`, `FM1WxM073-980/MSOC/{FM1WBM,FM1WHM,FM1WMM}`, `FM1WxM073-980/VCPU/{F71SHV,F91WHV,FC7WHV,FK1WHV}`, plus `REPRO_MNG.csv` and `ssm_repro.csv` (30 files total).
- `NAVIHVOS/linux.config_2` quoted values: `system guest_vm`; `pass loc 0x0,$asinfo_length{linuxram_low}…`; `reserve loc 0x7afe0000,0x20000`; `pass loc 0x100000000,$asinfo_length{linuxram_high}…`; three `cpu` blocks `sched 11r` / `runmask 2,3`; `load /mnt/vm/linux/bzImage`; `cmdline "root=/dev/vdb rootfstype=ext4 rootwait virtio_blk.queue_depth=64 drm_cpu=1 drmcpu_addrequest=0 video=DP-1:d … drm.edid_firmware=edid/EDID_CID.bin virtionet=a0:b0:c0:d0:e0:f1;eth_inter;172.16.21.3;255.255.255.0 … crashkernel=96M"`; vdevs and PCI passthrough listed in §3.3.
- `NAVIHVOS/mount_qnxrootfs_1.sh`: `waitfor /dev/hda6` / `mount -tqnx6 -r /dev/hda6 /mnt2`; `_2.sh` same `/dev/hda7`. `hmvup.sh`: `/usr/bin/hv_soft_vup &`.
- `NAVILRFS/Linux_rfs.img`: 23,227 files; `/etc/os-release` `VERSION="inte-qnx_g27.5-G3-MC0 - Hotfix: '2403'"`; systemd units `carplay.service`, `carplay_ps.service`, `carplayroutingadapter.service`, `iap2_service.service`, `iap2-wrapper.service`, `ipod-player.service`, `weston.service`, `adobeair.service`, `ViewManager.service`, `rvc.service`, `audiomanager.service`, `jack.service`, `audio-setup-virtio.service`, `bus_proxy.service`, `firewall.service`, `tcf_network_manager.service`, `tel.service`, `jhi.service`; `/usr/bin/adobeair.sh`; `/etc/pfcfg/IPOD_AUTH.cfg` (`IPOD_AUTH_DEV_NAME /dev/i2c-1`, `IPOD_AUTH_IOCTL_REG 16`); `/etc/pfcfg/carplay.cfg` (display 1080×1172@30); `/etc/network/ipt_rules.v4` and `ipt_rules_dn.v4` (`# Linux-Hypervisor` eth_inter rule block); `/etc/alsa-brd-cfg/virtio/kmodules_loader.conf` (`snd_virtio_qnx sg=1`); `/etc/hostapd/cplay-hostapd.conf` (`ssid=CarPlay-WiFi`); blockmount scripts.
- `NAVIHVOS/hvImage_abl_emmc.img`: ext2; `hvImage_abl_emmc` starts `ipk.` + ELF32 at `0x24`; `readelf`/QEMU evidence in [1].

[4] **Subaru TSB 15-305-22R — Gen 4.5 Denso CP1.5 infotainment reprogramming**
- June 2024 revision (in package folder): `15-305-22R_061124.pdf`; Aug 2026 NHTSA revision: https://static.nhtsa.gov/odi/tsbs/2026/MC-11036803-0001.pdf
- "The update contains 3 folders and 2 files. When performing an update, the USB must contain the matching number of folders and files and all files must be replaced. NEVER reuse or combine files from a prior update with a newer version."
- "Files downloaded from Subarunet will be .zip files and must be unzipped before they can be used."
- "in rare cases when the CCU does not complete the USB authentication check"; "This is not to be confused with a typical USB verification failure due to data mismatch."
- RC7 release notes: "Security for update have been strengthened."
- Reprogramming by SSM5-R and USB applicable for 2024–26MY Crosstrek (Dealership Mode → Software Update); ~15–20 min.

*Project cross-reference:* vehicle hardware split (CCU/CID/LVDS/HS-CAN, Apollo Lake core counts) is covered in `fragments/platform-hardware.md`; update distribution/signing gaps in `fragments/firmware-updates.md`; bench constraints in `fragments/bench-recovery.md`.
