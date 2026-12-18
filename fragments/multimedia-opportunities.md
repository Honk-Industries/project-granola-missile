# Multimedia Development and Performance Research Opportunities — CP1.5 Offline Lab

**Scope:** 2024 Subaru Crosstrek Sport, Denso CP1.5 (QNX Hypervisor + Linux 4.9.52 guest), 11.6-inch 1080×1920 display, 6 speakers, wireless CarPlay/Android Auto, no factory navigation. This fragment covers only work possible in the isolated, offline, headless QEMU lab. No vehicle access, no hardware purchase, and no live-unit modification. Research date: 2026-12-18.

**Read this first:** every experiment below is a *design* with a baseline to be measured, not a result. No numeric performance figure should be quoted for CP1.5 until it comes out of the lab harness. Absolute timings from the current arm64 Mac host (x86-64 TCG) are **not** car-representative; they are only useful for paired, relative A/B comparisons.

## Bottom line

- **Best return, highest feasibility:** instrumentation harness, static multimedia-stack inventory, `carplayd`/RTSP service characterization, boot-stage timing, storage I/O, and service CPU/memory profiling. These run on the already-proven standalone Linux guest path (`bzImage` + `Linux_rfs.img`), need no graphics or audio hardware, and produce real numbers today.
- **Medium feasibility:** userspace audio routing with virtual ALSA/PulseAudio devices, and GStreamer/Cinemo software video-decode pipelines. Both depend on which kernel modules, plugins, and libraries are actually present in the 2024 rootfs.
- **Lower feasibility in the current host:** graphics-stack bring-up and HMI/UI rendering. The published lab deliberately disables graphics/audio in its QNX host image, the Linux guest uses an Apollo Lake `i915-gvt_qnx` kernel, and the current host is arm64 (no KVM, no Intel GVT-g). Start with static inventory and a software/headless compositor baseline; do not promise GPU or real-panel results.
- **Hard limits of the lab:** it does not prove in-car behavior, eMMC performance, hardware video decode, audio amplifier/DAC behavior, CAN-dependent UI, wireless CarPlay throughput, or any boot-chain/deployment path. Keep every result tagged with the layer tested (`Linux guest standalone`, `Linux guest under nested QNX`, or `physical bench`).
- **Boundary that does not move:** keep the QNX host, hypervisor, vehicle bus, boot chain, and all safety/display/camera/chime functions out of the experiment. All changes happen on disposable Linux-guest copies.

## Lab readiness and constraints (verified in this pass)

- `lab/subaru-denso-tools` is present at commit `2858f41` with `unpack_pkg.py`, `verify_hashlistex.py`, `prepare_qnx_host.py`, `serial_cmd.py`, `probe_rtsp.py`, and `examples/linux-qvm.conf`.
- QEMU `11.2.0` is installed at `/opt/homebrew/bin/qemu-system-x86_64` on an arm64 macOS host. There is no `/dev/kvm` for x86-64 guests on this host; nested QNX/qvm needs an existing x86-64 Linux host with KVM and nested virtualization enabled.[1][6] Do not buy a host for this project; use one only if already available.
- The public 2024 package (`ALLUPD-NAVI.pkg`, group `FM1WMM073-980`, 4,667,449,176 bytes, SHA-256 `c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab`) is **not yet downloaded** in the lab; `lab/downloads/gdown.log` shows `gdown` was unavailable. The Denso source archive also returned an Akamai `Access Denied` page. Obtain and hash both before running anything.
- The published Linux boot uses `-machine pc -accel tcg -cpu max -m 2048 -smp 2`, `root=/dev/vda`, `init=/bin/sh`, `snapshot=on`, and user-mode networking with host forwarding `127.0.0.1:17000 → guest:7000`.[1] That is the safe default for all work below.
- `examples/linux-qvm.conf` starts a trimmed guest with **one vCPU**, serial console only, a virtio block device, and no graphics/audio vdevs. `prepare_qnx_host.py` replaces the graphics, audio, QNX app, network, and auto-mount startup scripts with no-ops. Treat that QNX lab image as a disposable research artifact, not a deployable image.
- The 2024 package sample is a **NAVI** package; the MID group must be selected deliberately for a MID unit. Never assume NAVI files match the Sport's MID head unit.[1][9]

## Platform targets relevant to multimedia work

| Layer | What is documented | What it means for experiments |
|---|---|---|
| Host | QNX Hypervisor / QNX Neutrino 7.0-class host on Intel Apollo Lake x86; qvm starts Linux guest | Lab host-side timing and vCPU layout are not the same as standalone QEMU; reproduce only under nested QNX on x86 KVM if a conclusion matters. |
| Linux guest | Kernel `4.9.52-i915-gvt_qnx`, ADIT/Genivi6 2017.02, ext4 rootfs, glibc 2.24 | Old userspace; static measurement binaries; no modern io_uring/eBPF assumptions; `perf`/`ftrace` availability must be checked. |
| Display/UI | 1080×1920 portrait panel over LVDS; HMI reportedly uses Adobe AIR, Qt/WebKit, Wayland/Weston, Mesa | QEMU has no CID or LVDS. Graphics tests are stack/CPU experiments only, not panel or touch validation. |
| Video/media | GStreamer 1.10.2 and Cinemo SDK listed in the Denso FOSS inventory | Verify actual plugins/binaries in the extracted rootfs before designing a pipeline; VAAPI/hardware decode is unproven under QEMU. |
| Audio | ALSA/PulseAudio in inventory; 6-speaker non-premium system; front-speaker path can involve DCM[11] | Guest audio routing can be studied with virtual devices; analog output, DCM path, and speaker tuning cannot. |
| CarPlay | `carplayd` listens on TCP 7000; RTSP OPTIONS returned `RTSP/1.0 200 OK` with an MFi stub; `libipod-auth.so` normally talks to the MFi chip over I²C/GPIO[1] | Network/service experiments are feasible; real phone pairing, MFi authenticity, Wi-Fi/Bluetooth, and CarPlay media sessions are not. |
| Storage | 64 GB eMMC (secondary source; treat as unconfirmed); guest root is ext4; QNX side includes QNX6 images | fio measurements apply to virtio-on-host-storage, not eMMC. |

## Ranked experiment menu

Feasibility assumes the package is unpacked and the Linux guest boots. Effort is rough person-time for one researcher already familiar with the scripts. "Vehicle risk" is none for every row because all work is offline; the real risks are host/disk and IP/handling boundaries.

| Rank | ID | Experiment | Primary metric family | Feasibility | Effort | Prerequisite |
|---:|---|---|---|---|---|---|
| 1 | M0 | Measurement harness and instrumentation | Reproducibility CV, timestamp coverage | High | 1–2 days | Package + booting guest |
| 2 | M1 | Static multimedia stack inventory | Service/library/plugin/config coverage | High | 0.5–1 day | Extracted rootfs |
| 3 | M2 | CarPlay/RTSP service path baseline | Ready time, request latency, leaks | High | 1–2 days | M0, working `carplayd` |
| 4 | M3 | Boot and startup timeline | Stage durations, per-unit/initcall time | High | 1–2 days | M0, normal init path |
| 5 | M4 | Storage I/O characterization | IOPS, throughput, latency percentiles | High | 1 day | M0, output disk |
| 6 | M5 | Service CPU/RSS/fd profiling | CPU ms, PSS/RSS, threads, fds | High | 1–2 days | M0, M1, M2 |
| 7 | M6 | Video decode pipeline benchmark | CPU-seconds/clip, frame cost, RSS | Medium | 1–2 days | M1, clip corpus |
| 8 | M7 | Audio routing userspace lab | Routing latency, xruns, CPU/stream | Medium | 2–3 days | M1, virtual ALSA modules |
| 9 | M8 | Graphics stack + headless compositor baseline | Startup, CPU ms/frame, frame interval | Medium-low | 3–5 days | M1, Weston backend present |
| 10 | M9 | HMI/UI rendering workload | Dropped frames, CPU/frame, PSS | Low-medium | 1–2 weeks | M8; factory HMI or proxy workload |

**Recommended order:** M0 → M1 → M2 → M3 → M4 → M5; only then M6/M7; attempt M8/M9 last or when an x86-64 KVM host with Intel graphics is already available. Stop after M0–M5 if the goal is a defensible baseline; that is already a publishable lab characterization.

---

## M0 — Measurement harness and instrumentation

**Question:** Can every experiment be run reproducibly, timestamped, and compared without mistaking emulator noise for a real effect?

**Design**

1. **Freeze the substrate.** Record SHA-256 of the package, `bzImage`, `Linux_rfs.img`, each script, `examples/linux-qvm.conf`, QEMU version, host kernel, and CPU model. Start every run from `snapshot=on` on the root image and a small persistent output disk (`/dev/vdb`) with the blog's ext4 feature workaround (`^metadata_csum_seed,^orphan_file`).[1]
2. **Move serial to a timestamped channel.** Launch QEMU with a serial socket/chardev plus logfile, and attach a host-side Python listener that writes each line with `time.monotonic_ns()` and UTC. Keep `serial_cmd.py`'s completion-marker/exit-code protocol for scripted commands. Do not rely on `-serial stdio` for timed runs.
3. **Instrument the guest.** In the guest, use `/proc/uptime` for monotonic guest time and `/proc/stat`, `/proc/<pid>/stat`, `/proc/<pid>/status`, `/proc/<pid>/smaps`, `/proc/<pid>/fd`, `/proc/<pid>/task` for resource samples. Linux 4.9 has no `smaps_rollup`; parse `smaps` for PSS. Check whether `strace`, `perf`, `ftrace`/debugfs, and `gdb`/`gdbserver` exist in the rootfs before promising them.
4. **Add a guest supervisor.** A small init script (or shell loop for one-service runs) starts each test process with a fresh environment, logs PID/start/exit/restart times, enforces timeouts, and triggers the blog's core-dump workflow (`ulimit -c unlimited`, `core_pattern` to the output disk).[1]
5. **Define an A/B protocol.** Alternate stock/variant runs on the same host in the same session; use at least five repeats for timing, report median and min–max, and treat a change as real only if it exceeds the baseline run-to-run spread (for example 3× the baseline SD or non-overlapping min–max ranges). Warm up CPU/disk before the first timed interval.
6. **Choose the timebase honestly.** On TCG, host wall time is dominated by emulator speed. For relative comparisons prefer guest CPU time (utime+stime jiffies), request counts, memory/fd counts, and—if QEMU's TCG plugin works on this build—instruction-retired counts from a plugin such as `libinsn`. Label every row `tcg` or `kvm`; never pool them.
7. **Optional deep channels.** QEMU monitor over Unix socket for VM state/registers; `-gdb tcp:127.0.0.1:1234 -S` for kernel-level gdbstub debugging; guest GDB with host-mounted rootfs as `sysroot` for core analysis.[1]

**Metrics**

- Harness overhead: wall-clock difference between uninstrumented and instrumented run (target <1% for serial log only).
- Timestamp sanity: discrepancy between a guest `sleep 1` marker and host-measured duration (report and bound).
- Repeatability: CV = SD/mean for each repeated metric; number of repeats; outliers retained.
- Artifact completeness: package hash, image hashes, run ID, variant, exit code, logs, raw per-sample CSV, summary JSON.

**Baseline and comparison**

No numeric baseline is published. The first five identical stock runs define the baseline distribution. Store raw samples, not only summaries. If repeatability CV is unacceptable (for example >10% for a metric expected to be stable), fix measurement noise before running any optimization experiment.

**Safety boundary**

Offline only; guest binaries are never executed on the host; firmware and images are treated as untrusted; root disk is always `snapshot=on`; output disk is size-capped; networking is limited to user-mode `hostfwd` bound to `127.0.0.1`; no LAN bridge, no internet, no cellular hardware. Clean overlays and cores after extraction; cores can contain sensitive data.

---

## M1 — Static multimedia stack inventory

**Question:** Which exact binaries, libraries, plugins, services, configs, and assets make up the multimedia stack in the 2024 rootfs?

**Design**

- Mount `Linux_rfs.img` read-only (`debugfs` or loop with `ro,noload`) and inventory without running guest code:
  - **Services/startup:** systemd units, SysV/init scripts, `carplayd`, audio service, HMI launcher, Weston, PulseAudio, BlueZ, ConnMan, service manager/bus proxy. Record unit dependencies, exec paths, and hashes.
  - **Libraries:** EGL/GLES/GBM/Mesa, Wayland/Weston backends, Qt/WebKit, GStreamer core + `libgst*` plugins, Cinemo libraries, ALSA/PulseAudio modules, glibc. Use `readelf -d`, `strings`, and `file` statically; do not run guest loaders on the host.
  - **Plugin capability:** enumerate `libgst*.so` and check for elements relevant to the lab: file/transport demux, H.264/AAC decode, ALSA/Pulse sinks, Wayland sinks, VAAPI/V4L2 hardware decode. Record element availability from symbols/configs and verify later with `gst-inspect-1.0` in the guest.
  - **Audio config:** `/etc/asound.conf`, PulseAudio `default.pa`/system config, audio router/policy files, D-Bus service definitions, expected sink/source names, routing priorities.
  - **Graphics config:** Weston ini/backend modules, DRM/device permissions, compositor startup scripts, HMI assets (image atlases, animation/frame-rate config, QML/HTML/AIR bundles).
  - **Offline media assets:** sample clips, tones, UI media; note codecs and sizes.

**Deliverable:** `inventory.csv` with path, SHA-256, ELF class/arch, size, package version if recoverable, guessed role, and experiment ID that uses it. Plus a one-page stack diagram.

**Metrics**

- Coverage: percentage of ELF files classified; counts of units, services, libraries, GStreamer plugins, audio configs, graphics backends.
- Discrepancies between the license inventory and observed files (missing/extra components).
- No timing metrics in this experiment.

**Baseline and comparison**

The stock extracted image is the baseline. Any later candidate change (disabling a service, replacing a pipeline element) is diffed against this manifest.

**Safety boundary**

Read-only mounts; copy before any modification; do not redistribute proprietary Denso/third-party binaries; do not upload firmware to public services. Treat the image as untrusted data.

---

## M2 — CarPlay/RTSP service path baseline

**Question:** How long does `carplayd` take to become ready, how does it behave under ordinary RTSP requests, and does it leak or crash over bounded sessions?

**Design**

1. Start with the published environment (`XDG_RUNTIME_DIR`, `LD_LIBRARY_PATH`, loopback up, iptables accept on the lab interface for TCP 7000, supervisor running `carplayd`).[1]
2. Measure **time-to-ready**: spawn timestamp → first `:1B58` LISTEN in `/proc/net/tcp` → first valid `RTSP/1.0 200` from host-side `scripts/probe_rtsp.py --wait 30`. Poll at 50 ms; record all three timestamps.
3. Run a bounded request matrix with synthetic RTSP only: 100 and 1000 sequential `OPTIONS`, then 1/5/10 concurrent clients. A small script should record request started, response code, and latency for each. Do not attempt malformed flooding or unbounded fuzzing.
4. Probe deeper methods only as state-machine observation: `DESCRIBE`, `SETUP`, `TEARDOWN` with synthetic headers; record status codes and timing. Expect authentication/session refusal without a valid MFi chain; document the boundary rather than treating it as a bug. Repeat with the blog's `LD_PRELOAD` MFi stub to see how far the path proceeds, and keep the stub explicitly lab-only.[1]
5. Run **leak checks**: 10-minute idle, then 1000 requests; sample RSS/PSS, fd count, thread count, and CPU each second. Kill and restart the service 10 times under the supervisor; record restart time, core files, and listener recovery.
6. Capture `strace -c` syscall mix and `strace -f -tt -s 128 -e trace=network,file` for one startup and one request window on a separate run.

**Metrics**

- Spawn→listener-ready, listener-ready→first 200 (ms, guest monotonic + host wall).
- Request latency p50/p95/p99/max and success rate; concurrent-client response behavior.
- RSS/PSS growth per 1000 requests (MB and %), fd/thread slope, CPU ms per request, crash/restart count.
- Syscall mix and blocked-file/device dependencies from strace.

**Baseline and comparison**

Stock `carplayd` + stock libraries + documented stub is the baseline. Record exact hashes of `/bin/carplayd` and `libcarplay-plugin-core.so`. Variants (firewall rule absent, stub on/off, env/config changes) are compared only after the stock baseline is stable.

**Expected signal / falsification**

A healthy baseline should show a finite ready time, stable RSS/fd counts over 1000 requests, and zero unexpected crashes. If RSS grows linearly or fds accumulate, that is a finding to investigate; if results vary wildly between repeats, report the spread before attributing anything to a change.

**Safety boundary**

Loopback-only observation; hostfwd stays bound to `127.0.0.1`; never expose guest ports to LAN/Internet; no real phone, no pairing, no Wi-Fi/BT; MFi stub is a lab instrument, not a deliverable auth bypass; do not publish it as a tool for use against production devices; bounded request counts and concurrency.

---

## M3 — Boot and startup timeline

**Question:** Where does Linux-guest boot time go, and which kernel initcalls and user-space units dominate?

**Design**

1. **Stage A — kernel attribution (shell init).** Boot with the published `init=/bin/sh` command plus `initcall_debug` and unrestricted console log level. Capture serial lines with host timestamps. Parse dmesg for per-initcall start/duration and rank the top 20. Treat `initcall_debug` as attribution mode only; it adds overhead, so do not use it for absolute boot timing.
2. **Stage B — normal init.** Boot the stock init path (systemd if present in the rootfs; confirm from M1) with the serial console. If systemd is present, run `systemd-analyze time`, `systemd-analyze blame`, and `systemd-analyze critical-chain`; if not, timestamp init scripts from the serial log and via shell wrappers on a disposable overlay.
3. **Milestones:** QEMU launch → first kernel line → root filesystem mounted → init started → `carplayd` TCP 7000 listening → audio/UI service markers (only those observable headless) → "all observed services ready". Measure each in guest monotonic time and host wall time.
4. **Disable-one experiment (disposable overlay only).** Pick nonessential units from M3 blame output one at a time (logging/telemetry, unused connectivity services, etc.) and measure the delta. Never disable QNX services, firewall protections, or anything safety/display/camera related. Do not claim boot-time savings on the vehicle.
5. **vCPU sensitivity:** on a copy of the QEMU config, compare 1 vCPU (as `examples/linux-qvm.conf`) vs 2 and 4 vCPUs for the same guest; report separately and never mix with the 1-vCPU baseline.

**Metrics**

- Stage durations (ms) and share of total; median/min–max over 5 runs.
- Top initcall durations (ms) and top systemd units (ms).
- Boot success rate; time to serial shell; listener-ready time (cross-check with M2).
- Run-to-run CV; label `tcg`/`kvm`.

**Baseline and comparison**

Stock kernel + stock rootfs + fixed QEMU args + 1 vCPU, 5 runs. The first run's absolute seconds are an emulator artifact; optimization candidates are judged against the baseline distribution. A change must beat the baseline spread and preserve boot success across 5/5 runs.

**Safety boundary**

Do not modify the QNX host image for this experiment. Rootfs modifications go on a qcow2/overlay copy; keep the original images read-only. Do not change boot chain or security partitions. A guest kernel panic is contained by `-no-reboot`; capture the serial log and discard the overlay.

---

## M4 — Storage I/O characterization

**Question:** What does the guest see for disk latency/throughput on virtio storage, and how much do snapshot/COW layers and fsync-heavy workloads distort it?

**Design**

- Prepare a static fio binary for the old guest (glibc 2.24; the blog shows the static-binary pattern) or fall back to bounded `dd`/`time` if fio cannot run.[1][8]
- Use a dedicated output disk (`/dev/vdb`, ext4 on a raw image) as the target, with bounded files (≤256 MiB) and bounded runtimes (≤60 s per job).
- Job matrix:
  - 4 KiB random read and write, QD1 and QD32 (`libaio`, direct or buffered—record which);
  - 128 KiB sequential read and write;
  - fsync-heavy small-file/config writes (simulates logs/databases/settings);
  - 70/30 mixed random;
  - file create/unlink batch.
- Compare storage paths with identical guest workload: rootfs `snapshot=on` overlay vs qcow2-with-backing vs raw persistent output disk; empty output disk baseline. Host page cache state (`drop_caches` not needed; record run order and repeat alternated) should be held as consistent as practical on APFS.
- Monitor host-side QEMU disk usage and CPU during each run; delete overlays after extracting results.

**Metrics**

- Latency p50/p95/p99/max (µs/ms), IOPS, bandwidth MiB/s, CPU user/sys %, QEMU host CPU %, overlay growth (MiB).
- fsync latency distribution and small-file write throughput.
- Repeatability across 3 runs per job.

**Baseline and comparison**

Raw ext4 output disk on host storage with stock ext4 options is the baseline. Snapshot/qcow2 numbers are compared to it to quantify lab-layer overhead, not to characterize eMMC. Explicitly state that host SSD/APFS caching and virtio make these numbers non-transferable to the car's eMMC.

**Safety boundary**

Bounded file sizes and runtimes; keep total artifacts under a few GiB; never write to original images; never attach a physical CCU/eMMC to this workflow; stop before the host volume is heavily filled (leave >50 GiB free).

---

## M5 — Service CPU, memory, and descriptor profiling

**Question:** What is the idle and working-set cost of `carplayd` and the other runnable Linux-guest services, and do they leak?

**Design**

- Use the M1 list to pick services that can start in the lab without graphics/audio/CAN. For each, run under the M0 supervisor with the same clean environment as M2.
- Sample every 1 s for a 60 s idle window, then a defined workload window:
  - `carplayd`: 1000 OPTIONS (from M2), plus 10-minute soak at low request rate;
  - other services: start/idle/stop, plus their natural request path if known (or just idle/startup if not).
- Collect `/proc/<pid>/status` (VmRSS, VmPeak, Threads), `smaps` (Pss, Private_Dirty), fd count, `/proc/<pid>/stat` utime/stime, page faults, voluntary/involuntary context switches, and `wchan` per thread. Record process start/finish and exit status.
- On a separate run, use `strace -c` to get syscall mix; use `top`-style host sampling only as a sanity check, never as the primary CPU metric.

**Metrics**

- Idle RSS/PSS, peak RSS/PSS, threads, fds, CPU% over wall time (jiffies delta), context switches.
- CPU ms per request or per unit of work; startup time; memory slope (MB/min) over soak; fd slope.
- Service availability/restart count under supervisor.

**Baseline and comparison**

Stock binary and stock config for each service define the baseline. For `carplayd`, baseline includes the documented MFi stub; report stub-on vs stub-off as separate variants. Compare candidates only after M0 repeatability is established. Conclusion for a candidate: no regression in RSS/fd/CPU beyond baseline spread, and improvement in the targeted metric.

**Safety boundary**

No unbounded request loops; bounded concurrency; kill cleanly so output disk is unmounted; core/log files stay inside the lab workspace; do not connect any guest service to real networks. Do not test proprietary auth paths beyond the documented stub.

---

## M6 — Video decode and media pipeline benchmark

**Question:** What does decoding and converting video cost in the guest, and which pipeline stage dominates?

**Design**

- Build an offline clip corpus on the host (no network): H.264 baseline/main/high at 720p30, 1080p30, and (optional) 1080×1920 portrait; 10 s clips, 1–2 bitrates, AAC audio separate. Keep each clip ≤100 MB. If no encoder is available, use the smallest existing sample media from the rootfs and document its properties.
- From M1/M2, verify available GStreamer elements (`gst-inspect-1.0`) and Cinemo binaries/plugins. Do not assume `avdec_h264`, `vaapih264dec`, or `waylandsink` exist.
- Pipeline matrix (run 10 s clip with `sync=false`, `fakesink` first so no display is required):
  1. demux + parse + decode + `fakesink` (pure decode);
  2. demux + parse + decode + `videoconvert`/`videoscale` + `fakesink`;
  3. audio-only path (AAC decode to `fakesink`);
  4. software vs any hardware/accelerated decoder actually present.
- Record guest CPU time for the whole clip and per decoded frame, wall time, max RSS/PSS, and startup-to-first-buffer if the app/GStreamer timestamps make it observable. Repeat each pipeline 3 times.
- If only a Cinemo SDK library is present with no runnable sample, stop at static/API inventory; do not invent a benchmark.

**Metrics**

- CPU-seconds per 10 s clip, CPU ms per frame, max RSS/PSS, pipeline startup ms, throughput (fps), decode errors/dropped buffers.
- Relative ranking of pipeline stages (decode vs color conversion/scale vs sink).
- Label TCG vs KVM; never quote TCG fps as hardware performance.

**Baseline and comparison**

Software decode of 1080p30 H.264 to `fakesink sync=false` is the baseline. Compare codecs, resolutions, converter chain, and any available accelerated element against it. A “hardware decode” claim requires an actual accelerated element and measured CPU delta, not merely the presence of an i915 kernel string.

**Safety boundary**

Only synthetic/local clips; no DRM/HDCP content; no network streaming; bounded clip sizes and runtimes; no display/video-in-motion work; no playing content in a vehicle. Keep codec corpora in the lab workspace.

---

## M7 — Audio routing userspace lab

**Question:** What routing topology does the Linux guest expose, and can it be exercised with virtual ALSA/PulseAudio devices without the QNX audio path?

**Design**

- Start with M1: map sources (media, CarPlay/phone audio, microphone, voice, alerts/chimes as documented in configs) to sinks (speakers by channel, headphone/USB, null), including PulseAudio profiles, ALSA config, and audio-service policy. Mark expected front/rear and DCM-related paths; note that the Sport has 6 speakers and no external factory amp.
- Check guest kernel config/modules for `snd-dummy`, `snd-aloop`, `snd-seq`, and PulseAudio null-sink/loopback modules. If unavailable, restrict to static config analysis and explicitly report the block.
- With virtual devices on a disposable guest, run:
  1. single-tone playback to a null/dummy sink and measure audio-service startup/CPU;
  2. two concurrent 48 kHz streams routed to separate sinks;
  3. routing/volume changes (`pactl`-equivalent or audio-service API) and measure switch latency;
  4. loopback latency/drift test using ALSA loopback or PulseAudio loopback (timestamped sine correlation);
  5. underrun test under guest CPU load, counting xruns.
- Do not attempt to emulate QNX audio drivers or patch the guest kernel unless the module is already present; a missing module is a documented limitation.

**Metrics**

- Audio service startup time, routing-switch latency, xrun/underrun counts, CPU per stream, RSS/PSS.
- Loopback measured latency (samples/ms) and drift over 60 s, where loopback is available.
- Matrix coverage of configured routes and which routes cannot be exercised without QNX/hardware.

**Baseline and comparison**

Stock configs + virtual null/dummy sink is the baseline. Comparisons are userspace-routing only; no claim about amplifier/DAC/speaker or DCM path quality. If later a physical bench exists, that is a separate experiment with fused supply, low volume, and dummy load—not part of this offline lab.

**Safety boundary**

No physical speaker in the lab; do not reroute safety chimes, voice/emergency paths, or DCM/front-speaker paths; do not modify QNX audio setup; do not disable audio safety functions. Keep volume/power assumptions out of the lab claims.

---

## M8 — Graphics stack bring-up and headless compositor baseline

**Question:** Can the guest produce a Wayland/EGL surface headless, and what does compositing a 1080×1920 frame cost in CPU?

**Design**

- **Static first (M1):** inventory Mesa/EGL/GLES/GBM, Weston version and backend modules, HMI graphics libraries, DRM configs, and kernel DRM drivers. Inspect available QEMU display devices against the factory kernel's built-in drivers; record dmesg for DRM/GPU probe failures. i915 in the guest is tied to the Apollo Lake `i915-gvt_qnx` configuration; a plain QEMU PC/VGA device is not a substitute.
- **Headless compositor attempt:** start Weston with whatever backend the installed build exposes (check `weston --help` and its installed backend `.so` files; use a headless/pixman path if available). If no headless backend exists, stop and report that; do not install a new distro into the rootfs.
- **Proxy workload:** a minimal Wayland client using `wl_shm` (no GPU) that draws a 1080×1920 portrait surface:
  - static idle frame;
  - full-screen content update at 30 Hz for 30 s;
  - partial-damage updates (for example 100×100 and 540×960 regions);
  - optional use of EGL/llvmpipe if software EGL is present, labeled separately.
  Measure compositor + client CPU time, frame callbacks/repaint intervals, RSS/PSS, and startup-to-ready.
- **GVT-g path:** only if an existing Intel x86-64 KVM host with GVT-g and nested virtualization is available; then test i915 passthrough/vGPU and VAAPI separately. Otherwise record GPU/graphics results as unavailable. Do not infer Apollo Lake GPU performance from software rendering.

**Metrics**

- Weston startup time to ready; idle CPU %; RSS/PSS.
- CPU ms per frame, frame-interval p50/p95/p99, missed frame budget count (for the 30 fps test), scaling with damage area.
- DRM/GPU probe status and errors from dmesg.

**Baseline and comparison**

If the factory graphics stack starts headless, that is baseline; otherwise the software pixman/`wl_shm` proxy is the only baseline and is explicitly labeled “software compositor proxy, not factory HMI.” Conclusions are limited to comparing compositor/damage strategies within the lab.

**Safety boundary**

Never enable or modify the QNX `graphics-setup`/display path for this experiment; keep QNX graphics disabled in the lab image. No CID/LVDS interaction; no changes to driver binaries; no emulator screenshots treated as panel validation.

---

## M9 — HMI/UI rendering workload characterization

**Question:** What is the rendering cost of the 1080×1920 portrait HMI, and where would a real optimization have to act?

**Design**

- Depends on M8 plus M1. If the factory HMI can start headless with stock services, run it under the M8 compositor and measure idle home screen, screen transitions, scrolling, and a repeating animation. If it cannot start (most likely without QNX graphics/vehicle services), do **not** fake a result: run a proxy workload with the same pixel budget and update cadence and label it as proxy.
- Static asset analysis from M1 complements runtime: image/texture atlas sizes, animation frame rate, list/scrolling behavior, Qt/WebKit/AIR component usage, and startup script ordering.
- Profile with the best available tool in the guest (`perf` if present, otherwise `/proc` sampling + compositor/frame logs + `strace -c`). Record CPU time per frame, max RSS/PSS, frame interval and missed deadlines, startup to first frame, and input-to-surface latency using synthetic Wayland input if the client supports it.
- Proxy workloads: 30 fps full-screen updates; 30 fps partial updates; static screen with periodic widget text updates (closer to a head unit than video); screen switch with heavy asset load.

**Metrics**

- CPU ms per frame; CPU % sustained; dropped/missed frames against the chosen test cadence; frame-interval distribution; RSS/PSS; startup to first frame; asset decode/load time.
- Relative cost split between compositor, client/app, and (if present) software GL.

**Baseline and comparison**

Stock HMI if runnable; otherwise the M8 proxy baseline. A renderer replacement (for example a lighter UI stack) is a hypothesis to test only after the baseline shows a dominant, addressable cost. Do not claim Adobe AIR is “slow” without measured CPU/frame and frame drops.

**Safety boundary**

UI tests are parked/offline only; no driver-distraction features; no camera display, guideline, climate, or motion-lockout changes; no FMVSS 111-related timing work; no claim that a prototype UI is deployable without a safety review. Keep QNX/vehicle-bus services untouched.

---

## Cross-cutting baselines to record before optimizing

| Baseline | Definition | Why it matters |
|---|---|---|
| B0 | Stock package hashes + QEMU 11.2.0 arm64 TCG, 1 vCPU, 2048 MB, fixed args | Reference for every relative comparison on this host |
| B1 | Stock Linux-guest boot (init=/bin/sh and normal init), 5 runs | Defines boot-time spread and stage shares |
| B2 | Stock `carplayd` + documented MFi stub, ready time + 1000 OPTIONS | Defines service baseline and leak behavior |
| B3 | Raw ext4 output disk fio matrix | Separates guest storage cost from quicksand of qcow2/snapshot overhead |
| B4 | Stock 1080p30 H.264 software decode to fakesink | Decode baseline; only a lower-CPU accelerated path counts as improvement |
| B5 | Stock audio configs with null/dummy sink | Userspace routing baseline; not an analog audio result |
| B6 | M8 software compositor proxy at 1080×1920 | Only meaningful UI baseline until real graphics path exists |

If an x86-64 KVM host becomes available, repeat B0/B1/B2 enough to establish an `kvm` baseline before carrying over conclusions. Never compare TCG and KVM numbers directly.

## Safety, legal, and handling boundaries

- **Offline only.** No connection to a vehicle, DCM, antenna, real phone, Wi-Fi/BT peer, or public network. QEMU networking stays user-mode with host forwarding bound to `127.0.0.1`. No LAN bridge/TAP.
- **No hardware purchase or vehicle work.** Use existing host hardware and public software only. A salvage CCU/CID bench is a later project gate, not part of this lab.
- **Image integrity.** Keep originals read-only and hashed; work on `snapshot=on` or qcow2 overlays; keep a separate bounded output disk; do not write to original `Linux_rfs.img`, `QNX_rfs.img`, or `hvImage_abl_emmc.img`.
- **Keep QNX untouched.** All Linux experiments run against the factory QNX host only in the trimmed lab image built by `prepare_qnx_host.py`, or standalone under QEMU. Do not modify QNX boot scripts, drivers, hypervisor, vehicle-bus services, or boot chain. No claim of in-car deployability.
- **Protected functions.** Do not experiment with airbags/SRS, chimes, rear-camera display/latency/guidelines (FMVSS 111), climate, steering/braking, immobilizer, motion lockouts, or video-in-motion. The Linux guest still drives much of what the driver sees; treat any hypothetical in-car change as requiring independent safety review.
- **Firmware/IP.** The public package is community-shared, not an official Subaru download; keep it local, verify its hash, do not redistribute it, and treat it as untrusted. Do not publish proprietary binaries or bypass tooling. MFi stubs are lab-only instrumentation and must not be presented as a way to bypass Apple authentication in production devices.
- **Resource limits.** Bound every test: guest RAM ≤2048 MB for standalone runs, ≤4 vCPUs, fio ≤256 MiB file and ≤60 s per job, clips ≤10 s/≤100 MB, RTSP ≤1000 requests and ≤10 concurrent clients, no unbounded loops. Keep host free disk above 50 GiB; delete temporary overlays when finished.
- **Privacy.** Cores, logs, and rootfs can contain identifiers or prior-owner data; keep them in the lab and sanitize before sharing. Do not use a salvage unit's stored data.
- **Claim discipline.** Label each result `tcg` or `kvm`, `standalone Linux guest` or `nested QNX`, and state what was not tested (graphics, audio hardware, CAN, eMMC). Do not extrapolate emulator CPU time to the vehicle's Apollo Lake or eMMC.

## Sources

[1] Sparktour, “From bzImage to Nested VMs: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM” — https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation
[2] sparkcyf/subaru-denso-tools — https://github.com/sparkcyf/subaru-denso-tools
[3] DENSO, SUBARU Open Source Software Website — https://www.denso.com/global/en/opensource/ivi/subaru
[4] QEMU documentation, direct Linux boot — https://www.qemu.org/docs/master/system/linuxboot.html
[5] QEMU documentation, GDB usage — https://www.qemu.org/docs/master/system/gdb.html
[6] Linux kernel documentation, running nested guests with KVM — https://docs.kernel.org/virt/kvm/x86/running-nested-guests.html
[7] QNX documentation, Image Filesystem (IFS) introduction — https://www.qnx.com/developers/docs/7.1/com.qnx.doc.neutrino.building/topic/intro/intro_ifs.html
[8] fio documentation — https://fio.readthedocs.io/
[9] Subaru TSB 15-305-22R (rev. 2026-08-20), CP1.5 reprogramming and known CarPlay/Android Auto/audio symptoms — https://static.nhtsa.gov/odi/tsbs/2026/MC-11036803-0001.pdf
[10] 2024 Crosstrek STARLINK Owner Manual (FOSS/Cinemo/QNX notices) — https://static.oemdtc.com/OwnerManual/MSA5M2419A.pdf
[11] AutoHarnessHouse, Starlink bypass plug (DCM in front-speaker path) — https://autoharnesshouse.com/69018.html
