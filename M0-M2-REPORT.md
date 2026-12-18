# Project Granola Missile — M0-M2, container evaluation, and AudioManagerCore build

**Date:** 2026-12-18
**Scope:** Offline lab only; no cloud provisioning, hardware purchase, Denso form submission, or vehicle modification.
**Layer discipline:** every number below is from QEMU TCG or Rosetta translation on Honk (Apple M5 Pro arm64), **not physical Apollo Lake**. See individual reports for caveats.

## Bottom line

- **M0 harness is in place and reproducible.** `lab/scripts/harness/gm_lab.py` freezes artifacts (30/30 hashes match; tamper detected), records environment manifests, boots the factory guest with `snapshot=on` over timestamped serial, drives guest setup and `carplayd`, samples guest `/proc` + host QEMU resources, runs request matrices, enforces positive/negative controls, detects failures, and cleans up. Five baseline trials passed with startup **CV 2.8%** and guest CPU **CV 4.3%**.
- **M1 static inventory:** rootfs has **24,626 entries** (21,933 files, 2.16 GB, all **3,222 ELFs x86-64**), **227 systemd units**, **114 GStreamer plugin modules** (1.10.2; no software H.264/AAC/MP3 decoder plugin), **378 kernel modules**, and the full CarPlay/audio/Weston/HMI service set. `carplayd` has 7 direct NEEDED libs and a 175-ELF closure, all resolved. **Nine NEEDED libraries are genuinely absent** from the public rootfs (Nuance/speech `/opt/speech/lib/*`, Qt Qml/Quick/Svg, `../lib/bin/libkaren.so`). No opkg status database exists, so catalog reconciliation is limited to observable versions.
- **M2 baseline:** across 5 trials, `carplayd` spawn→TCP 7000 listener took **5.57 ± 0.16 s** guest time (host first RTSP 200 5.62 ± 0.16 s, listener→200 ~16 ms). Sequential OPTIONS **500/500** (100) and **5,000/5,000** (1000) succeeded, p50 ~2.0 ms, p95 3.6–6.8 ms. Concurrent fresh connections: **95% success at 5 clients, 91% at 10**, failures being connection resets, with p50 8.3/25.2 ms. Steady state **RSS 15.14 MB, PSS 14.43 MB, 14 fds after quiesce, 7–8 threads**; no leak or crash; ~2 ms guest CPU per requested transaction (approx). Host QEMU hit 107–114% CPU at boot and ~326 MB RSS, kept separate from guest metrics. DESCRIBE returns 501, SETUP 400, TEARDOWN/OPTIONS 200 without an MFi chain.
- **Apple Container evaluated:** native arm64 works for architecture-independent tooling (64 MiB SHA-256 32 ms; used for the M1 analysis image `gm-lab-tools:1.0`). Rosetta `linux/amd64` works for legacy x86-64 component builds (SHA-256 4.56× native; compile+link 21.5×; tight compute loop 1.07×; trivial startup 1.08×). QEMU TCG remains required for the factory 4.9.52 kernel/rootfs (prior 64 MiB SHA-256 2.564 s, ~80× native coreutils).
- **AudioManagerCore built and tested from Denso source** in a Rosetta amd64 Ubuntu 20.04 container: CMake build at version 8.0.0, **5/5 ctest executables passed (181 core cases)** plus **9/9 utility cases**, after one documented compatibility patch (`mFilename(NULL)` → `mFilename()` in two `CAmDltWrapper` constructors; all core tests segfaulted before the fix). CAPI/D-Bus wrappers disabled because CommonAPI is absent; DLT/systemd watchdog enabled. Artifact hashes recorded. Other OSS components assessed statically: AudioManagerPlugins is the next justified build (M7); full GStreamer stack is large and lacks the codecs in the public rootfs.

## Deliverables and evidence

| Area | Report | Raw evidence |
|---|---|---|
| M0 harness | [lab/measurements/m0/REPORT.md](lab/measurements/m0/REPORT.md) | `lab/measurements/manifests/`, `lab/measurements/m0/integrity/`, `m0/firewall-control/`, `m0/kill-control/` |
| M1 inventory | [lab/measurements/m1/REPORT.md](lab/measurements/m1/REPORT.md) | `lab/measurements/m1/inventory.csv`, `inventory.json`, `elf-deps.json`, `services.md`, `carplay-deps.*`, `gstreamer-plugins.csv`, `audio-configs.md`, `graphics.md` |
| M2 baseline | [lab/measurements/m2/REPORT.md](lab/measurements/m2/REPORT.md) | `lab/measurements/m2/run-*/`, `summary.json`, `summary.md`, `m2-strace/` |
| Apple Container | [lab/measurements/apple-container/REPORT.md](lab/measurements/apple-container/REPORT.md) | `lab/measurements/apple-container/results.json`, `raw/`, `lab/scripts/apple-container-eval.sh` |
| AudioManagerCore | [lab/measurements/audio-manager/REPORT.md](lab/measurements/audio-manager/REPORT.md) | `lab/measurements/audio-manager/logs/`, `artifacts.json`, `source-patches/`, `lab/build/audio-manager/` |
| Harness usage | [lab/scripts/harness/README.md](lab/scripts/harness/README.md) | `lab/scripts/harness/gm_lab.py`, `m1_inventory*.sh/.py`, `tools/Dockerfile` |
| Index | [lab/measurements/README.md](lab/measurements/README.md) | — |

## M0 — harness highlights

- **Integrity:** `lab/measurements/manifests/artifacts.json` freezes 30 artifacts; `verify` reports 30/30 match; tampered-manifest control is detected. Original images remain read-only; QEMU always uses `snapshot=on`.
- **Environment manifest:** host macOS 27.3/Darwin 27.3 arm64, M5 Pro 15 cores/48 GB, QEMU 11.2.0 TCG only, Python 3.9, Apple Container 1.8.0, script hashes, frozen QEMU args.
- **Timestamps:** serial lines are logged with `[+host_monotonic_s UTC]`; raw bytes preserved. Guest `sleep 1` measured 1.022 ± 0.005 s host wall.
- **Controls:** positive (kernel string, `carplayd`/plugin hashes 5/5, listener, first 200), negative (probe before start fails 5/5, firewall blocks before iptables rule in `firewall-control`, probe after stop fails 5/5, SIGKILL detected in `kill-control`), integrity tamper test.
- **Failures:** missing markers, hash mismatch, listener timeout, sequential request failures, stop failure, or sampler errors set `status: failed` with reasons. Automated cleanup stops QEMU via monitor and removes sockets.
- **Repeatability (5 runs):** startup CV 2.8%, guest CPU CV 4.3%, guest sampler count 19 per run (effective ~1.1 s); the only CV >10% is the 16 ms listener→200 interval (1.5 ms SD ≈ serial/probe scheduling). Host was shared with build containers (loadavg 6–8 recorded per run).

## M1 — inventory highlights

- **Services:** systemd only (227 unit files, 46 enabled symlinks). `carplay.service` runs `/bin/carplayd`; `carplay_ps.service` depends on `mdnsresponder`, `iap2-wrapper`, `carplayroutingadapter`; `audiomanager.service` runs `/usr/bin/AudioManager -T`; `weston.service` starts Weston 2.0 with `weston.ini`; `dlt.service`/`dlt-system`/`dlt-logstorage-ctrl` present.
- **Multimedia:** GStreamer 1.10.2 with 114 plugin modules (demux/parse, vorbis/opus/flac/theora/jpeg, ALSA/Pulse/Wayland sinks, Sasken audio codec/parser, `uvch264`); no avdec/faad/mpg123/vaapi plugin. Qt 5.3.2 under `/usr/etc/browsercommon/qt/lib`; Adobe AIR `AIRPlayer` and 3,670 `/usr/etc/hmi_contents` assets; ALSA ADIT virtual device configs under `/etc/asound.conf` and `/etc/alsa-brd-cfg/`; PulseAudio 9.0-era libs/config; GENIVI AudioManager v8 configs (`alsa.xml`, `dbus.xml`, `generic.xml`).
- **Dependencies:** `carplayd` direct NEEDED: `libcarplay-plugin-core.so`, `libcarplay-plugin.so`, `libdlt.so.2`, `libcarplay-audio-codec.so`, `libstdc++.so.6`, `libpthread.so.0`, `libc.so.6`. Closure 175 ELFs, 58 CarPlay/iAP roots. Missing libs: `/opt/speech/lib/{libdragondrivepromptercapi,libpal_core,libparsercreator,libsac,libtools_common}.so` (dir empty in public image), `libkaren.so` relative path, Qt Qml/Quick/Svg.
- **Catalog:** no `/var/lib/opkg/status`; observable versions agree with catalog (glibc 2.24, GStreamer 1.10.2, Qt 5.3.2, DLT 2.16, AudioManager v8 ADIT); full package-level diff not possible. One 0111 binary (`staprun`) could not be hashed.
- **Method:** native arm64 `gm-lab-tools:1.0` container (Alpine 3.22 + e2fsprogs/binutils/file), `debugfs` read-only extraction to `lab/work/rootfs-m1/rootfs`, static ELF/readelf parsing only; no guest code executed on host. Expect many `hmi`/`audio` path hits from HMI assets; subsystem counts are path/dependency heuristics, not a component list.

## M2 — baseline summary

| Metric | Result (5 runs) |
|---|---|
| spawn→listener (guest) | mean 5.57 s, median 5.51, SD 0.16, CV 2.8% |
| spawn→first RTSP 200 (host) | mean 5.62 s, CV 2.8% |
| listener→first 200 | median 15.8 ms (14.9–19.3) |
| sequential 100 / 1000 OPTIONS | 500/500, 5000/5000 success; p50 ~2.0 ms; p95 3.6–6.8 ms |
| concurrent 1 / 5 / 10 (fresh TCP) | 100% / 95.2% / 90.6%; p50 2.05 / 8.3 / 25.2 ms |
| methods | OPTIONS 200, TEARDOWN 200, DESCRIBE 501, SETUP 400 (all 5 runs) |
| steady state | RSS 15.14 MB, PSS 14.43 MB, 7–8 threads, 14 fds after quiesce |
| leak check | RSS/PSS post-quiesce equals max within 32 kB; fds return to 14; no crashes |
| guest CPU over run | median 3.53 s (CV 4.3%); ~2 ms per transaction (approx, 1 s samples) |
| host QEMU overhead | max 107–114% CPU during boot/init; median 12–27% over full run; RSS ~326 MB median |
| strace separate run | 3,542 syscalls, 64 ms traced; 448 open (107 err), 147 socket, 117 accept, 28 connect (27 err) |

Concurrent failures are `ConnectionResetError`/`BrokenPipeError` at connection setup under simultaneous fresh connects; not hidden, and persistent-connection behavior is untested. No MFi stub was present in the repo; no pairing/media session attempted.

## Apple Container result

- **Native arm64** container is appropriate for architecture-independent tooling: M1 inventory used `gm-lab-tools:1.0`; read-only mounts with spaces, `--network none`, resource limits, `container cp`, and cleanup all verified. Container guest kernel **6.18.35** is not the factory 4.9.52 kernel.
- **Rosetta linux/amd64** (`--platform linux/amd64 --rosetta`; auto-enabled in 1.8.0) is appropriate for legacy x86-64 standalone component builds: AudioManagerCore built and tested there. `container inspect` reports `architecture: amd64`, `rosetta: true`; `/proc/cpuinfo` shows `VirtualApple @ 2.50GHz` (no `sha_ni`). Measured ratios vs native arm64: SHA-256 64 MiB 4.56×, gcc hello compile+link 21.47×, 100M-iteration loop 1.07×, trivial startup 1.08×. Prior QEMU TCG 64 MiB SHA-256 2.564 s is 17.56× Rosetta / 80× native coreutils (implementations differ).
- **QEMU TCG** remains the only way to run the factory kernel/rootfs; no KVM/nested VMX locally. Do not equate Rosetta or TCG numbers with physical Apollo Lake performance.

## AudioManagerCore result

- Built `AudioManagerCore` and tests with CMake in Ubuntu 20.04 Rosetta container (gcc 9.4.0, cmake 3.16.3, glibc 2.31, libdlt-dev 2.18.4, libsystemd-dev 245.4, zlib1g-dev); static core lib `libAudioManagerCore.a` 7,897,298 B, utilities lib 1,382,828 B, daemon 4,679,456 B; full hashes in `lab/measurements/audio-manager/artifacts.json`.
- Tests: ctest **5/5** passed (181 core GoogleTest cases); manual utility tests 2/2 + 7/7 pass (9 cases). One source patch: `CAmDltWrapper.cpp` `mFilename(NULL)` → `mFilename()` in both constructors; without it every core test segfaulted at wrapper creation. Patch kept in `lab/measurements/audio-manager/source-patches/0001-fix-null-ofstream-init.patch`; archive hash unchanged.
- Build config: `WITH_TESTS=ON WITH_DLT=ON WITH_SYSTEMD_WATCHDOG=ON WITH_CAPI_WRAPPER=OFF WITH_DBUS_WRAPPER=OFF WITH_SHARED_CORE=OFF WITH_SHARED_UTILITIES=OFF WITH_TIMERFD=ON`. Bundled googleMock/gtest 1.7 used. Earlier failures documented: default CMake version fallback; CommonAPI required when CAPI wrapper ON; GCC 11 missing `<limits>` in `CAmGraph.h`; 1 GiB container OOM on `AmRouterTest`; missing `zlib1g-dev` link flag.
- Other OSS: AudioManagerPlugins (CMake, needs AudioManager + CAPI/DBus/ALSA plugins) is the next build for M7; GStreamer core/good/bad trees are complete enough for autotools but heavy and current rootfs lacks software H.264/AAC decoders; dlt-daemon is small/buildable but logging-only; alsa-lib/pulseaudio/bluez5/jack2/flac in the archive are partial source sets. Details in the audio-manager report.

## Limitations

- QEMU TCG/Rosetta are translation layers, not cycle-accurate or Apollo Lake models; all timings are lab-relative.
- No in-car behavior: QNX `qvm`/VMX (stage 3) still blocked; lab QNX image no-ops graphics/audio/network/guest startup. No MFi, Wi-Fi/BT, camera, display/audio hardware, CAN, or eMMC.
- Rootfs is 2017-era untrusted firmware data; original images untouched and hash-verified; extraction is derived local data. Do not redistribute proprietary binaries.
- Host shared with build/benchmark containers; run-start loadavg recorded in every `run.json`/manifest.
- AudioManager source bundle is a license-compliance source set; the build is a component-level study, not a production image or HMI rebuild.

## Next steps

1. **M3-M5** on the existing harness: boot timeline (`initcall_debug` + normal init), storage I/O on a bounded output disk (`/dev/vdb`), service CPU/RSS/fd profiles; keep the same layer labels and controls.
2. **AudioManagerPlugins** build in the Rosetta amd64 container (after installing/using AudioManager headers from the built tree), then exercise ALSA routing configs from M1 with virtual ALSA devices for M7. Keep any patches documented.
3. **M6** only after guest `gst-inspect-1.0` verification; remember no avdec/faad plugins are present, so do not assume H.264/AAC software decode. Cinemo SDK is not available in the public source drop.
4. **Stage 3** remains a short-lived x86-64 Intel KVM host/cloud task, not started here; no cloud provisioning was done.
5. Keep `gm-lab-tools:1.0` and `lab/measurements/` as the reproducible baseline; re-run `verify` after any script/source change (re-freeze artifact manifest intentionally).
