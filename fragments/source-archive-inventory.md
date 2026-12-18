# Denso SUBARU Multimedia 2023+ CCU source archive: inventory

**Artifact:** `sources/denso/Source-Code_CCU_2023.zip`  
**Size:** 756,711,817 bytes  
**SHA-256:** `0446095887f993bbbaaba25dc70b3b799e49aa71de9a3fa59d2523bd1e74ec79`  
**Retrieved:** 2026-12-18 from the Internet Archive Wayback capture `20261218154031` of Denso's official 2023+ source URL. Direct Denso download returned HTTP 403 (Akamai).  
**Integrity:** `unzip -t` reports no errors. The zip contains 193 entries (187 files, 6 directories) and 816,400,768 uncompressed bytes.  
**Local extraction:** `lab/source/` using `lab/scripts/extract_source_zip.py`; original-to-ASCII path map is in `lab/source/_extract_manifest.json`. The two non-UTF-8 CP932 top-level names are mapped to `Telema` and `IntegratedControlHyp`.

## Top-level layout

| Directory | Files | Size | Contents |
|---|---:|---:|---|
| `Linux/` | 174 | 452.3 MB | Linux 4.9.52 kernel source, ADIT AudioManager and plugins, GStreamer 1.10.2 and plugins/codecs, ALSA/PulseAudio/JACK, BlueZ, ConnMan, glibc, systemd, Python, Qt/WebKit-related libs, build tools, and many Yocto/OpenEmbedded component tarballs. |
| `Telema/` | 1 | 278.6 MB | `fj_opensource.20180712.tgz`, a large Qt 5.3.2 `qt-everywhere-opensource-src-5.3.2` source tree plus related third-party sources. |
| `IntegratedControlHyp/` | 7 | 75.3 MB | QNX SDP 7.0 NTP source, JPEG, gzip/tar, libiconv/elvis/dd patches, and QNX binary helpers (`bin_tar.zip`). |
| `Graphics/` | 2 | 5.4 MB | QNX `RE7_mediator_src_B57.zip` (DRM server / graphics mediator source and QNX build files) and Intel IPU4 capture driver source `src-capture-intel-ipu4-...tgz`. |
| `QNX-PF/` | 2 | 4.7 MB | `dlt-daemon.zip` (COVESA/BMW diagnostic log and trace daemon, CMake) and `sed_src.zip` (QNX sed source with QNX makefiles). |
| `TEL/` | 1 | 0.1 MB | `evo_bvd.zip` (telematics-related source bundle; small, contents not yet audited). |

## Notable components and build evidence

- **Linux kernel:** `Linux/Linux.tar.gz` is `linux/` source at version **4.9.52** (`Makefile`: VERSION 4, PATCHLEVEL 9, SUBLEVEL 52). It is not vanilla in behavior: `drivers/net/virtio_net.c` contains the vendor `virtionet=<mac>;<ifname>;<ip>;<mask>` command-line parser and `ic_setup_if` auto-configuration path that the public emulation work identified as mandatory for boot. The kernel tree also contains the `adit,errmem` binding and error-memory support. The exact delta against upstream Linux 4.9.52 has not yet been enumerated.
- **Audio middleware:** `Linux/AudioManager.zip` and `Linux/AudioManagerPlugins.zip` contain the GENIVI AudioManager v8 ADIT source (`audiomanager_g07-adit_v8.x_release_g27.5-HF1008`), with CMake, `AudioManagerCore`, tests, plugins, CommonAPI FIDL/FDEPL definitions, and a documented MIT/MPL-2.0 lineage. This is the most concrete multimedia build target in the drop.
- **GStreamer:** `Linux/gstreamer-1.10.2.tar.xz`, `gst-plugins-good.zip`, `gst-plugins-bad.tar.gz`, `gstreamer1.0-plugins-base.zip`, `gstreamer1.0-rtsp-server.zip`, `gst_sasken_plugin.tar.bz2`, `gstreamer-media-SDK.zip`, and `sasken-codecs-oss.tar.bz2`. Build systems are a mix of Autotools and custom makefiles; the GStreamer core `configure.ac` declares 1.10.2.
- **Audio plumbing:** ALSA lib/plugins/utils, `adit-alsa.tar.bz2`, PulseAudio, JACK2, `libsndfile`, `flac`, `sbc`, `bluez5` (5.41 lineage), and `ofono`. This gives a complete userspace audio-routing stack to study offline.
- **Graphics and camera:** `Graphics/RE7_mediator_src_B57.zip` contains QNX `recurse.mk`/`qconf` build files, a DRM server (`server-gp12-gold`), and Intel IPU4 capture code. `Linux/v4l-utils.zip` adds V4L2 userspace tools. None of this has been built or run in this pass.
- **Qt:** `Telema/fj_opensource.20180712.tgz` is dominated by Qt 5.3.2. The license inventory also lists Qt/WebKit license texts inside the proprietary `fbrws` browser package. The source drop does not make clear which Qt build is used by which production service.
- **QNX layer:** `IntegratedControlHyp` and `QNX-PF` include QNX SDP 7.0 NTP, DLT, sed, JPEG, tar, gzip, and helper binaries, with QNX-specific makefiles. These are useful for building QNX-side host tools, not for Linux guest work.
- **Build configuration:** source tarballs do not include the full Yocto/OE image `conf` or BitBake recipe set. The build configuration available in the firmware package is the qvm configuration (`NAVIHVOS/linux.config_1.._6`) and the Linux kernel tree. Per-component build flags must be reconstructed from each tarball's Autotools/CMake/make files and from the rootfs binaries.

## Resource requirements

- Extracted source tree: **779 MB** on disk (816.4 MB logical), 187 files.
- Full source + package + extracted images currently occupy **~13 GB** in `lab/`.
- Building the Linux kernel or Qt 5.3.2 needs a native x86-64 Linux environment with a full toolchain; cross-building on the arm64 Mac is not the recommended first step. Build individual userspace components (AudioManager, DLT, GStreamer) first.
- QNX-side `RE7_mediator` and `sed` need a QNX SDP 7.0 toolchain, which is not installed and is not required for the Linux-guest experiments.

## Provenance notes

- The ZIP's internal filenames for two top-level directories are CP932 and lack the UTF-8 flag. `unzip` fails on macOS with "Illegal byte sequence"; `extract_source_zip.py` decodes them deterministically.
- The source archive is a mixed vendor drop. It is not a Git repository and contains no commit metadata beyond embedded `adit-git-baseline.txt`-style files.
- Treat the archive as untrusted input: do not run build scripts or binaries from it on the host without review. Build in a disposable Linux VM/container and keep proprietary Denso components out of public redistribution.
