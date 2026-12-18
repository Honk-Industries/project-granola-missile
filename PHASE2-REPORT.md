# Project Granola Missile, Phase 2

## Source acquisition, CP1.5 emulation reproduction, compute assessment, and OSS catalog

**Date:** 2026-12-18  
**Status:** Offline public-source/bench research only. No hardware purchased. No vehicle accessed.  
**Scope:** 2024 Subaru Crosstrek Sport, Denso CP1.5, 11.6-inch STARLINK Multimedia Plus.

---

## 0. Bottom line

- **Denso's 2023+ Subaru CCU source archive was obtained.** The direct Denso URL returned HTTP 403 from this network, but the Internet Archive Wayback Machine has a raw capture of the exact official URL. The downloaded ZIP is **756,711,817 bytes**, SHA-256 `0446095887f993bbbaaba25dc70b3b799e49aa71de9a3fa59d2523bd1e74ec79`, passes `unzip -t`, and contains **193 entries (187 files, 6 directories)** and **816,400,768 uncompressed bytes**. The matching license archive is **583,540 bytes**, SHA-256 `add749db24471590fcf7de68c7f32ee118500c9238289c588d815e7be5ad7798`. [58][93][94]
- **Stage 1 and stage 2 of the public emulation work were independently reproduced on Honk.** The factory Linux guest boots in about **2.3 s** under QEMU TCG, `carplayd` starts, and the RTSP service returns **`RTSP/1.0 200 OK`**. The public QNX lab host also boots to a QNX shell. [9][10]
- **Stage 3 is blocked on this host.** QNX `qvm` responds **`QVM disabled: VMX not supported`** under QEMU TCG. The nested QNX-to-Linux stage requires an x86-64 Intel KVM host with nested virtualization. No local machine has that: Honk and mini are arm64; lando2 is FreeBSD and cannot pass VMX through bhyve. The practical path is a short-lived Intel cloud instance or a bare-metal Linux x86 host. [93][9]
- **The source drop is a license-compliance source bundle, not a buildable replacement for Subaru's firmware.** It is a component tarball collection: 187 files including Linux 4.9.52 kernel source with Denso's `virtionet=` and `errmem` patches, GENIVI AudioManager v8 with CMake and tests, GStreamer 1.10.2 and plugins, QNX DRM/mediator and IPU4 camera source, Qt 5.3.2, DLT, and QNX SDP 7.0 components. It does **not** contain the proprietary HMI (`HmiProduct`, `fbrws`, Adobe AIR `Director20FHI.swf`), Denso platform packages, Cinemo or Nuance, complete Yocto/OpenEmbedded metadata, production image build configuration, cross-toolchain, or signed vendor blobs. It can rebuild selected OSS components, not the production rootfs or HMI.
- **The license catalog has 813 package records** (766 ipk/OpenEmbedded packages and 47 Denso RPM identities), plus 50 embedded third-party components, across 40 ecosystems. The Linux layer is overwhelmingly GPL/LGPL; the Denso RPM layer is mostly proprietary. Versions are old: Linux 4.9.52, glibc 2.24, OpenSSL 1.0.2l, BusyBox 1.24.1, systemd 230, GStreamer 1.10.2, BlueZ 5.41, Python 2.7.12/3.5.2.
- **The first multimedia research program should be measurement, not modification:** an M0 harness, M1 static stack inventory, and M2 `carplayd`/RTSP baseline. The buildable AudioManager and GStreamer sources make M6/M7 feasible later, but only after the lab is instrumented.

---

## 1. Source acquisition

### 1.1 Official path

The Denso page is live and public, but the direct download path is blocked from this network:

| Request | Result |
|---|---|
| `https://www.denso.com/global/en/opensource/ivi/subaru/` | HTTP 403 AkamaiGHost |
| Official `Source-Code_CCU_2023.zip` URL | HTTP 403, 522-byte HTML |
| Official `License-Information_CCU_2023.zip` URL | HTTP 403, 530-byte HTML |
| Wayback raw source capture `20261218154031` | HTTP 200, `application/x-zip-compressed` |
| Wayback raw license capture `20261213135542` | HTTP 200, `application/x-zip-compressed` |

The page content itself was readable through `r.jina.ai`, confirming the 2023+ entry and exact links. The direct URLs were not guessed. [58]

### 1.2 Obtained artifacts

| Artifact | Size | SHA-256 |
|---|---:|---|
| `sources/denso/Source-Code_CCU_2023.zip` | 756,711,817 | `0446095887f993bbbaaba25dc70b3b799e49aa71de9a3fa59d2523bd1e74ec79` |
| `sources/denso/License-Information_CCU_2023.zip` | 583,540 | `add749db24471590fcf7de68c7f32ee118500c9238289c588d815e7be5ad7798` |

Verification performed:

- `shasum -a 256` matches the values above.
- `unzip -t` reports no errors.
- Source ZIP contains 193 entries, 187 files, 816,400,768 uncompressed bytes.
- Wayback CDX SHA-1 base32 digest matches the downloaded payload for both files.
- The license ZIP contains one 7,987,645-byte text file with 156,070 lines; SHA-256 `976e66a8a7ea678e10120d68ef9ce9a3f8b74d370738759a21b53e7edb9d128f`.

The source ZIP has two top-level directories whose names are CP932 but lack the UTF-8 flag. macOS `unzip` fails with "Illegal byte sequence". `lab/scripts/extract_source_zip.py` decodes them deterministically and maps them to `Telema` and `IntegratedControlHyp`. The original-to-ASCII path map is in `lab/source/_extract_manifest.json`. [93]

### 1.3 Direct source-code request

A precise request letter was drafted with the GPL/LGPL rationale, exact product and part numbers, the HTTP 403 evidence, and a fallback request for the license archive. The only verified Denso channel is the Global "Other Inquiries" form at `https://contact-us.denso.com/form/global/en/contact-us/others`.

The form requires a real postal address and phone number. Those were not available and were not invented, so **the form was not submitted**. The draft is in `fragments/source-request.md`. If an official-channel copy is desired beyond the Internet Archive capture, provide the address and phone and the form can be submitted. No dedicated OSS/licensing email address was found; the US/Canada contact page routes OEM product inquiries to the car manufacturer, and the FCC responsible-party contact is for radio certification, not OSS.

---

## 2. Emulation reproduction

### 2.1 Environment

- Host: Honk, Apple M5 Pro, 15 cores, 48 GB RAM, macOS 27.3 arm64.
- QEMU: 11.2.0 from Homebrew. x86-64 accelerators available: `tcg` only. `-accel hvf` and `-accel kvm` are invalid for `qemu-system-x86_64` on this host.
- Python 3.9 at `/usr/bin/python3`; `gdown 5.2.2`; `dissect.qnxfs`; `7z`; Homebrew `lzo` and `ucl`; `ifsdump` built from `qnx_dumpers` commit `68424a67efbcc0ff0f63e45223a530a0f3bde3fe`.

### 2.2 Public package

The June 2024 public update ZIP was downloaded and verified:

- ZIP: `FM1WxM073-980.zip`, 3.8 GiB, SHA-256 `11186791da794ba34e23f505b071839c93b5c2949cf09697787cffdf57b78d59`.
- MID package: `FM1WMM/ALLUPD-NAVI.pkg`, 4,667,449,176 bytes, SHA-256 `c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab`.
- Package groups: `NAVIQRFS`, `NAVILRFS`, `NAVIHVOS`, `NAVIVR`, version `FM1WMM073-980`.
- All 25 `HASHLISTEX.DAT` records across the four groups verify with CRC-32 after extraction.

The package is a full replacement for one storage partition, not a small patch. It contains the Linux kernel, Linux rootfs, QNX rootfs, voice data, six `linux.config_*` qvm definitions, and signed config files.

### 2.3 Stage 1: factory Linux guest

Command (simplified from `lab/scripts/run_stage1_stage2.sh`):

```bash
qemu-system-x86_64 -machine pc -accel tcg -cpu max -m 2048 -smp 2 \
  -kernel extracted/mid/pkg/NAVIHVOS/bzImage \
  -drive file=extracted/mid/pkg/NAVILRFS/Linux_rfs.img,format=raw,if=virtio,snapshot=on \
  -append 'root=/dev/vda rootfstype=ext4 rw rootwait console=ttyS0,115200 init=/bin/sh virtionet=a0:b0:c0:d0:e0:f1;eth_inter;10.0.2.15;255.255.255.0' \
  -netdev user,id=n0,hostfwd=tcp:127.0.0.1:27000-:7000 \
  -device virtio-net-pci,netdev=n0,mac=a0:b0:c0:d0:e0:f1 \
  -serial tcp:127.0.0.1:27001,server=on,wait=off -display none -no-reboot
```

Result: the kernel reaches `sh-3.2#`. Inside the guest:

- `uname -a` → `Linux (none) 4.9.52-i915-gvt_qnx-gdecfd5b #1 SMP PREEMPT Mon Feb 19 10:50:24 JST 2024 x86_64 GNU/Linux`
- `/etc/os-release` → `ID="mel-automotive-adit"`, `NAME="ADIT embedded Linux Platform - Genivi6 - MGC drop COS2"`, `VERSION="inte-qnx_g27.5-G3-MC0 - Hotfix: '2403'"`, `VERSION_ID="2017.02"`
- Boot to shell: approximately **2.3 s** on Honk with 2 vCPU and 2 GB RAM.

The `virtionet=` argument is mandatory. The vendor kernel's `drivers/net/virtio_net.c` parses it and panics in network setup if it is missing. This is one of the Denso patches visible in the source archive.

### 2.4 Stage 2: `carplayd` and RTSP

After mounting `/proc` and `/sys`, creating the volatile directories, and bringing up loopback, start the factory service:

```sh
export XDG_RUNTIME_DIR=/tmp
export LD_LIBRARY_PATH=/usr/lib64
/bin/carplayd >/tmp/carplayd.log 2>&1 &
```

The process stays alive and logs expected missing hardware errors (`/dev/media0`, camera graph settings) but no fatal failure. The listener is on TCP 7000. The default firewall drops it, so the lab adds:

```sh
iptables -I INPUT 1 -i eth_inter -p tcp --dport 7000 -j ACCEPT
```

Host probe `python3 scripts/probe_rtsp.py --port 27000 --wait 30` returns:

```text
RTSP/1.0 200 OK
Public: ANNOUNCE, SETUP, RECORD, PAUSE, FLUSH, TEARDOWN, OPTIONS, POST, GET, PUT, GET_PARAMETER
Server: AirTunes/365.10.3
CSeq: 1
```

This independently reproduces the public stage-2 result. It proves the factory Linux kernel, rootfs, `carplayd`, network stack, firewall rule, and host port forward all work together under QEMU TCG. It does not prove real CarPlay pairing, MFi authentication, Wi-Fi, or media playback.

### 2.5 Stage 3: QNX host and `qvm`

The QNX host image was built from the factory ELF:

1. Extract `hvImage_abl_emmc` from the ext2 wrapper (`7z`).
2. Strip the 36-byte `ipk.` prefix to get `hv-original.elf`; SHA-256 `09f7615b921259dbebeece2c6ca0c37b7d897bacb903c45d162b33a8799d22bc`.
3. Run `ifsdump` on the ELF, uncompress to `hv-uncompressed.img`, extract `FHI-sd.ifs`, and take `sbin/devc-ser8250` and `lib/dll/pci/pci_hw-Intel_x86.so.2.0`.
4. Run `prepare_qnx_host.py` with the factory `bzImage`, `examples/linux-qvm.conf`, and the extracted drivers. Output `work/hv-lab.elf`; SHA-256 `c72364d4a2ab3e6d461f4a7ce43d99485399781357c34c78155a03453bac6f49`.

Boot:

```bash
qemu-system-x86_64 -machine pc -accel tcg -cpu max -m 8192 -smp 4 \
  -kernel work/hv-lab.elf -display none \
  -serial tcp:127.0.0.1:17002,server=on,wait=off \
  -monitor unix:work/qnx-lab-monitor.sock,server=on,wait=off -no-reboot
```

Result: QNX reaches a `#` shell. `/bin` includes `qvm`; `/sbin/qvm` exists. Running `/sbin/qvm -h` returns:

```text
QVM disabled: VMX not supported
```

That is the hard boundary of the arm64 TCG host. `qvm` is the QNX hypervisor VMM and requires Intel VT-x/EPT. QEMU TCG does not expose VMX, so the nested Linux guest cannot start. Stage 3 requires an x86-64 Linux host with KVM and nested virtualization enabled.

### 2.6 What was and was not reproduced

| Capability | Status on Honk |
|---|---|
| Extract and verify update package | Yes |
| Boot factory Linux 4.9.52 guest | Yes |
| Run `carplayd`, accept RTSP OPTIONS | Yes |
| Boot QNX lab host to shell | Yes |
| Run `qvm` and boot nested Linux | No; VMX unavailable under TCG |
| Boot full factory QNX image with graphics/audio/CAN | No; lab image no-ops those services |
| MFi authentication, real iPhone CarPlay session | No |
| Display/LVDS, touch, camera, audio amplifier | No |
| Vehicle CAN, climate, DCM, update installer | No |

### 2.7 Local source patches and gotchas

- `ifsdump.c` defines a seven-byte `signature` array followed by `uint8_t flags`, forming an 8-byte field. The original `strcpy(ihdr.signature, "imagefs")` writes 8 bytes and intentionally or accidentally zeroes the flags byte. Changing the array to eight bytes shifts every later field and breaks parsing. The working build keeps the seven-byte array and uses `memcpy(..., 7)` to avoid the overflow warning without changing layout.
- macOS `unzip` cannot create the CP932-named top-level directories. Use `extract_source_zip.py`.
- `gdown` must be run with `/usr/bin/python3`; the default `python3` may resolve to a Homebrew 3.15 interpreter without the package.
- `hvImage_abl_emmc.img` has three layers: ext2 -> `hvImage_abl_emmc` file -> 36-byte `ipk.` prefix -> ELF32 Multiboot. The ELF starts at offset `0x24`, not `0x2c`.
- The QNX rootfs is QNX6 and not mountable on macOS. `dissect.qnxfs` extracts `/dos/FHI-sd.ifs`; the `QNX_rfs.img` boot sector is DOS/MBR-style, and `7z` does not read it.

---

## 3. Compute assessment

### 3.1 Local x86-64 options

| Host | CPU / OS | RAM / free disk | x86-64 virtualization | Verdict |
|---|---|---|---|---|
| **Honk** | Apple M5 Pro, 15 cores; macOS 27.3 arm64 | 48 GB; about 395 GB free now | QEMU 11.2; x86 targets TCG only | Stage 1/2 yes; stage 3 no |
| **mini** | Apple M4, 10 cores; macOS 27.2.1 arm64 | 16 GB; 37 GB free | No QEMU; TCG only for x86 | No advantage |
| **lando2** | Intel i5-8265U, 4C/8T; FreeBSD 15.2 amd64 | 8 GB; 215 GB free | VMX present; bhyve in base; `vmm.ko` not loaded; no QEMU; root required | Stage 1 via bhyve with root; stage 3 no (no nested VMX, 8 GB tight) |
| **muse** | unknown | unknown | offline 11 days | Not assessable |

Honk is sufficient for stage 1 and 2. CPU-heavy guest work is about **15-18x slower** than native in a 64 MB SHA-256 probe (2.564 s in guest vs 0.141 s on host). Boot is fast because it is device initialization. Longer service traces, builds, or fuzzing will feel the per-instruction cost.

### 3.2 Stage 3 cloud path

The practical stage-3 environment is a short-lived Intel cloud VM with nested virtualization explicitly enabled:

- AWS EC2 C7i/C8i/M7i/M8i/R7i/R8i/X8i/I7i families; `c7i.2xlarge` (8 vCPU, 16 GB) about **$0.357/hr**, `m7i.2xlarge` (8 vCPU, 32 GB) about **$0.403/hr** in us-east-1, December 2026. Enable with `--cpu-options "NestedVirtualization=enabled"` or the launch wizard.
- Google Compute Engine N1/N2/N4; `n2-standard-8` (8 vCPU, 32 GB) about **$0.389/hr** in us-central1, with `--enable-nested-virtualization`.
- Azure Dv3/Dsv3, Ev3/Esv3, Dv4/Dsv4, Ev4/Esv4, Dv5/Dsv5, Ev5/Esv5, Fsv2, M-series; check current pricing.

A 10-hour session is roughly **$4 compute plus $1-3 disk**. Stop or delete the instance after copying logs. Verify `/dev/kvm`, `nested=Y`, `enable_apicv=Y`, and `enable_shadow_vmcs=Y` before copying the lab. The agent's configured AWS CLI can describe nested-capable instance types but its current role returned `AuthFailure` for listing instances and images; launch permission is unproven.

### 3.3 Recommendation

1. Use Honk for stage 1, stage 2, static source work, AudioManager/GStreamer builds, and all measurement harness work.
2. Use a short-lived cloud Intel VM with nested virtualization for stage 3 only. Do not leave it running.
3. Do not re-image lando2 to Linux without the owner's approval. Even then, 8 GB RAM is marginal for an 8 GB guest plus nested Linux.
4. Do not buy hardware yet. The local arm64 host is adequate for the software-first program.

---

## 4. Open-source catalog

### 4.1 License bundle

The license bundle is one 7,987,645-byte text file, 156,070 lines, 169 license sections. The parser produced:

- **813 package records:** 766 Yocto/OpenEmbedded ipk packages and 47 Denso RPM identities (29 distinct names).
- **50 embedded third-party components** disclosed inside Denso RPM packages.
- **863 total CSV rows** across 40 ecosystems.
- Ownership: 766 OSS, 44 proprietary, 3 mixed.
- Linux ipk license counts: GPL-2.0 367, PSF-2.0 68, LGPL-2.1 56, MIT 55, BSD-3-Clause 45, LGPL-2.0 34, MPL-2.0 29, BSL-1.0 25, Artistic-1.0/GPL-1.0+ 20, ISC 12, Apache-2.0 6, OpenSSL 5.
- Denso RPM layer: 43 of 47 proprietary, 3 mixed (`alap_bt`, `alap_wifi`, `tel_wifi_pkg`), 1 OSS (`smartDeviceLinkCore_content_pkg` 0.1.0, BSD-3-Clause). Proprietary packages disclose embedded OSS: Qt/QtWebKit inside `fbrws`, Starling/Feathers/ActionScript libraries inside `HmiProduct`, plus libtiff, libjpeg, libpng, zlib, OpenSSL, curl, jansson, yajl, Boost, WebRTC, Expat, FreeType, PCRE2, cJSON, c-ares, and Wapiti.
- **Cinemo SDK** and **Nuance Dragon Drive Framework** are proprietary, not OSS.

The "license" column is Denso's section-level grouping, not an upstream SPDX audit. A few GPL-2.0 section assignments cover LGPL components (systemd, glibc-gconv, some GStreamer plugins). Verify against upstream metadata and the source archive before relying on a row for compliance.

### 4.2 Source archive

The source archive is 187 files across six top-level directories:

| Directory | Files | Size | Notable contents |
|---|---:|---:|---|
| `Linux/` | 174 | 452.3 MB | Linux 4.9.52 kernel source; AudioManager v8 + plugins; GStreamer 1.10.2 + plugins + Sasken codecs; ALSA, PulseAudio, JACK2; BlueZ 5.41; ConnMan; glibc 2.24; systemd 230; Qt/WebKit-related libraries; build tools; many Yocto/OE component tarballs. |
| `Telema/` | 1 | 278.6 MB | `fj_opensource.20180712.tgz`, dominated by Qt 5.3.2 `qt-everywhere-opensource-src`. |
| `IntegratedControlHyp/` | 7 | 75.3 MB | QNX SDP 7.0 NTP, JPEG, gzip/tar, libiconv/elvis/dd patches, QNX binary helpers. |
| `Graphics/` | 2 | 5.4 MB | QNX `RE7_mediator_src_B57.zip` (DRM server / graphics mediator, QNX recurse.mk) and Intel IPU4 capture driver source. |
| `QNX-PF/` | 2 | 4.7 MB | DLT daemon (CMake) and QNX sed. |
| `TEL/` | 1 | 0.1 MB | `evo_bvd.zip`, telematics-related source bundle. |

Key build evidence:

- **Linux kernel:** `Linux/Linux.tar.gz` is Linux **4.9.52** and includes Denso's `virtionet=` parser and `ic_setup_if` path in `drivers/net/virtio_net.c`, plus the `adit,errmem` binding and error-memory support. Exact delta vs upstream is not yet enumerated.
- **AudioManager:** `Linux/AudioManager.zip` and `AudioManagerPlugins.zip` are the GENIVI AudioManager v8 ADIT source (`audiomanager_g07-adit_v8.x_release_g27.5-HF1008`), with CMake, core library, tests, CommonAPI FIDL/FDEPL, and MPL-2.0/MIT lineage. This is the most concrete multimedia build target.
- **GStreamer:** core 1.10.2, plugins good/bad/base, RTSP server, Sasken plugin/codecs, and a Denso media SDK. Autotools and custom makefiles.
- **Audio plumbing:** ALSA lib/plugins/utils, `adit-alsa`, PulseAudio, JACK2, libsndfile, FLAC, SBC, BlueZ 5.41, oFono.
- **Graphics/camera:** `RE7_mediator` QNX DRM server, `server-gp12-gold`, Intel IPU4 capture driver, `v4l-utils`.
- **Qt:** Qt 5.3.2 in `Telema`; Qt/QtWebKit license texts inside `fbrws`. Which Qt build maps to which production service is not established.
- **Build configuration:** the source drop does not include the full Yocto/OE `conf` or BitBake recipe set. The firmware package supplies the six qvm configs and the kernel tree; per-component build flags must be reconstructed from Autotools/CMake/make files and the rootfs binaries.

### 4.2.1 What is missing

This is the critical limitation: **the source drop cannot rebuild Subaru's production firmware image or HMI.**

Verified absent from the extracted tree:

- No `HmiProduct` source, no `fbrws` browser source, no `Director20FHI.swf`, and no other `.swf` HMI assets.
- No Denso proprietary platform packages (`ddfw_pkg`, `hydra_*`, `alap_*`, `tel_*`, `fbrws_20sbr`, etc.) and no Cinemo or Nuance source.
- No Yocto/OpenEmbedded metadata: zero `.bb`, `.bbappend`, `.inc`, `layer.conf`, `bblayers.conf`, or `local.conf` files; no `meta-*` layers, no image recipe, no build directory.
- No production image assembly script, cross-toolchain, sysroot, packaging manifest, signing keys, or signed proprietary blobs.
- No complete rootfs build graph. The rootfs package inventory and the six qvm configs come from the firmware package, not from the source archive.

What the source drop does provide is the upstream and vendor-patched source for the license-covered components that Denso chose to publish. It is sufficient to rebuild or study **individual OSS components** such as AudioManager, GStreamer, the Linux kernel, DLT, or Qt, and to compare them with the binaries in the production rootfs. It is not sufficient to produce a bootable replacement CCU image, a replacement HMI, or a complete Yocto build.

Any plan that says "build the firmware from Denso's source" is therefore wrong. The correct plan is: use the source drop for component-level study and reproducible component builds; use the factory update package and rootfs for the integration baseline; keep the missing proprietary HMI and platform layer as a hard boundary.

### 4.3 Resource requirements

- Source tree: **779 MB** extracted, 187 files.
- Full lab currently: **about 13 GB** (package zip, extracted images, source tree, work images).
- Building the Linux kernel or Qt 5.3.2 needs a native x86-64 Linux toolchain. Build individual userspace components first.
- QNX-side `RE7_mediator` and `sed` need QNX SDP 7.0, not installed and not required for Linux-guest work.

---

## 5. Architecture summary

The CP1.5 is a stacked multi-OS system:

- **Apollo Lake** boots a QNX host from `hvImage_abl_emmc.img` (ext2 -> 36-byte `ipk.` wrapper -> ELF32 Multiboot -> QNX startup/kernel/IFS).
- **QNX** owns boot, eMMC/QNX6 storage, GPU/audio virtualization, some native services, and `qvm`.
- **`qvm`** boots an Intel VMX-accelerated Linux guest. The original configs define three vCPUs on QNX CPUs 2-3, 11 virtio block devices, two virtio-net links, virtio-audio, vGPU GVT-g, and PCI passthrough for USB, I2C, SPI, SDIO, UART, GPIO, CSE, and Wi-Fi/Bluetooth.
- **Linux 4.9.52** is the application guest: systemd, Weston/Wayland/Mesa, Adobe AIR HMI, GENIVI AudioManager + JACK/ALSA over `virtio-audio`, `carplayd` + iAP2/iPod + GStreamer/ALSA, MFi via I2C, networking over `eth_inter`.
- The public lab replaces the APL PCI module and serial driver, no-ops graphics/audio/network/guest startup scripts, and leaves `qvm` untouched.

The full diagram and artifact-level boot flow are in `fragments/software-architecture.md`.

---

## 6. Multimedia and performance research opportunities

All work is offline and headless. The M0-M9 experiment menu is in `fragments/multimedia-opportunities.md`; the short version:

| Rank | Experiment | Metric | Feasibility |
|---:|---|---|---|
| 1 | M0 measurement harness and instrumentation | repeatability CV, timestamp coverage | High |
| 2 | M1 static multimedia stack inventory | service/library/plugin coverage | High |
| 3 | M2 CarPlay/RTSP service path baseline | ready time, latency, leaks | High |
| 4 | M3 boot and startup timeline | stage durations, initcall time | High |
| 5 | M4 storage I/O characterization | IOPS, throughput, latency percentiles | High |
| 6 | M5 service CPU/RSS/fd profiling | CPU ms, PSS/RSS, threads, fds | High |
| 7 | M6 GStreamer/Cinemo software video decode | CPU-seconds/clip, frame cost, RSS | Medium |
| 8 | M7 userspace audio routing with virtual ALSA | routing latency, xruns, CPU/stream | Medium |
| 9 | M8 headless graphics/compositor baseline | startup, CPU/frame, frame interval | Medium-low |
| 10 | M9 HMI/UI rendering workload | dropped frames, CPU/frame, PSS | Low-medium |

Recommended order: **M0 -> M1 -> M2 -> M3 -> M4 -> M5**. Stop there for a defensible baseline. Attempt M6/M7 only after the rootfs inventory confirms the libraries and plugins. Attempt M8/M9 only with an x86-64 KVM host and Intel graphics.

Concrete high-value targets from the source drop:

- **AudioManager:** build the core and tests on x86-64 Linux, exercise the routing graph and CommonAPI/D-Bus interfaces with virtual sinks, and measure routing changes. This is a real, contained multimedia component with a build system.
- **GStreamer:** inventory actual plugins in the rootfs, then benchmark software H.264/AAC decode and RTSP serving against the lab's `carplayd` path.
- **CarPlay service:** use the RTSP OPTIONS path as a repeatable liveness and latency probe. Do not attempt real MFi/phone sessions in the lab.
- **Linux kernel delta:** enumerate Denso patches vs upstream 4.9.52 (`virtionet`, `errmem`, GVT-g, ABL, audio), then measure boot and service effects in A/B runs.
- **Graphics/camera:** `RE7_mediator` and IPU4 are QNX-side and need QNX SDP plus an x86 KVM host. Treat as a later project, not a first build.

---

## 7. Limitations and risks

- **Not a buildable replacement:** the source archive is a license-compliance bundle of component tarballs. It lacks the proprietary HMI (`HmiProduct`, `fbrws`, AIR SWF), Denso platform packages, complete Yocto/OpenEmbedded metadata, production image build configuration, cross-toolchain, and signed vendor blobs. It can rebuild selected OSS components, not the production rootfs or HMI.
- **Source provenance:** the source and license archives came from Internet Archive captures of Denso's public links, not a Denso-issued session. They hash-match and pass ZIP tests, but the official request was not submitted. If an official-channel copy matters, submit the drafted request with a real address and phone.
- **No stage-3 reproduction:** `qvm` cannot run under TCG. Nested Linux is unverified on this host. The QNX lab image boots, but it is not the factory runtime: graphics, audio, network, and guest startup scripts are no-oped.
- **No hardware:** no salvage CCU/CID, no display, no audio, no CAN, no DCM. Bench behavior is not established.
- **Old software:** the Linux guest is a 2017-era ADIT/Genivi6 image with 2016-2017 libraries. Treat the firmware, rootfs, and source build scripts as untrusted. Build in a disposable Linux VM or container, not on the daily-driver host.
- **License:** the source drop includes GPL/LGPL code and proprietary Denso components. Keep the archives private, observe license terms, and do not redistribute proprietary Denso binaries or keys. The "license" column in the catalog is Denso's grouping, not a legal audit.
- **Safety:** all work remains offline. Do not install `hv-lab.elf` or any modified guest in a vehicle. Keep QNX, `qvm`, vehicle bus, display, camera, climate, and safety functions out of experiments.

---

## 8. Next steps

1. **Verify the source archive inventory** against the license list and record which source tarballs are present, missing, or version-mismatched. Start with `Linux/AudioManager.zip`, `Linux/Linux.tar.gz`, `Linux/gstreamer-1.10.2.tar.xz`, `Graphics/RE7_mediator_src_B57.zip`, and `Telema/fj_opensource.20180712.tgz`.
2. **Build AudioManager** in a disposable x86-64 Linux VM/container. Record dependencies, build flags, test results, and binary hashes. Do not run build scripts on Honk.
3. **Run M0-M2** on the existing stage-1/stage-2 harness: freeze inputs, timestamp serial output, sample `/proc`, repeat `carplayd` start and RTSP probe, and compute baseline distributions.
4. **Run M3-M5:** boot timeline, storage I/O, and service CPU/RSS/fd profiles. Tag every result `tcg`; do not compare with car timings.
5. **Stage 3 on cloud:** launch a nested-capable Intel VM for a short session, verify `/dev/kvm` and nested flags, boot `hv-lab.elf` with `-enable-kvm -cpu host`, and attempt the nested Linux guest. Copy logs, stop the instance.
6. **Official request:** if desired, provide a postal address and phone for the Denso Global form and submit the draft. Keep any response with the acquisition record.
7. **Decide on hardware:** only after the software lab produces a reproducible baseline and the cloud stage-3 run works. A salvage CCU/CID remains optional.

---

## 9. Artifact index

| Path | Purpose |
|---|---|
| `sources/denso/Source-Code_CCU_2023.zip` | Denso 2023+ CCU source archive |
| `sources/denso/License-Information_CCU_2023.zip` | Denso 2023+ CCU license archive |
| `lab/SHA256SUMS` | Artifact hashes for this phase |
| `lab/scripts/run_stage1_stage2.sh` | Reproducible stage 1/2 run |
| `lab/scripts/extract_source_zip.py` | CP932-safe source extraction |
| `lab/scripts/catalog_source_archive.py` | Source tree inventory |
| `lab/source-inventory.json` | 187-file source inventory with hashes |
| `lab/source/` | Extracted source tree (779 MB) |
| `lab/logs/stage2-*.log/txt` | Stage 1/2 evidence |
| `lab/logs/qnx-qvm-probe.txt` | `QVM disabled: VMX not supported` evidence |
| `lab/README.md` | Lab reproduction instructions |
| `fragments/source-acquisition.md` | Full acquisition trail and URLs |
| `fragments/source-request.md` | Draft official request |
| `fragments/oss-catalog.md` | OSS/license catalog write-up |
| `fragments/source-archive-inventory.md` | Source archive inventory |
| `fragments/software-architecture.md` | Architecture and boot flow |
| `fragments/compute-resources.md` | Compute assessment |
| `fragments/multimedia-opportunities.md` | M0-M9 experiment menu |

---

## Sources

[9] https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation - Sparktour: Building a Subaru DENSO head unit debug environment with QEMU/KVM
[10] https://github.com/sparkcyf/subaru-denso-tools - sparkcyf/subaru-denso-tools
[58] https://www.denso.com/global/en/opensource/ivi/subaru - DENSO: SUBARU Open Source Software Website (source code and license links, 2020-2026)
[93] https://web.archive.org/web/20261218154031id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859 - Internet Archive capture of Denso SUBARU Multimedia 2023+ CCU source ZIP
[94] https://web.archive.org/web/20261213135542id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322 - Internet Archive capture of Denso SUBARU Multimedia 2023+ CCU license ZIP
