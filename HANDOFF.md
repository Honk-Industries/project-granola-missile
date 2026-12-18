# Project Granola Missile handoff

**Date:** 2026-12-18
**Status:** M0-M2 baseline complete and verified; AudioManagerCore built and tested; firmware audio lab (E4) built and published. M3-M5, Linux kernel delta, update/boot trust analysis, AudioManagerPlugins/M7, and M6 remain open. Stage 3 is still blocked on VMX.

**Scope discipline:** offline public-source/emulation lab only. No cloud provisioning, hardware purchase, Denso form submission, or vehicle modification. No vehicle access. Factory images remain untouched and snapshot-only.

## Read these first

- [lab/experiments/README.md](lab/experiments/README.md) — E1 guest GStreamer probe, E2 Granola Deck, E3 ideas shelf, E4 firmware audio lab.
- [M0-M2-REPORT.md](M0-M2-REPORT.md) — harness, inventory, CarPlay/RTSP baseline, Apple Container evaluation, AudioManagerCore.
- [lab/measurements/README.md](lab/measurements/README.md) — report and raw-evidence index.
- [lab/measurements/m0/REPORT.md](lab/measurements/m0/REPORT.md) — integrity, controls, repeatability.
- [lab/measurements/m1/REPORT.md](lab/measurements/m1/REPORT.md) — static rootfs/multimedia inventory.
- [lab/measurements/m2/REPORT.md](lab/measurements/m2/REPORT.md) — carplayd/RTSP baseline.
- [lab/measurements/audio-manager/REPORT.md](lab/measurements/audio-manager/REPORT.md) — AudioManagerCore build/test.
- [PHASE2-REPORT.md](PHASE2-REPORT.md) and [REPORT.md](REPORT.md) — source acquisition, architecture, earlier research.

## Public demo

- Lab copy: `../demos/granola-deck/index.html` (299,439 bytes) and `../demos/granola-deck/README.md`.
- Public repo: `Honk-Industries/granola-deck`, branch `main`, commit `ed32531` (“Add firmware audio lab with embedded factory previews and guest capture”).
- Pages: https://honk-industries.github.io/granola-deck/ — build status `built` for `ed32531`; live page served at 299,439 bytes.
- The page is a self-contained single HTML file. Raw factory audio is not in the public repo; only derived 48 kbps mono MP3 data URIs, measurements, and visualizations are embedded.
- Public repo working clone used for publishing: `~/.hermes/cache/scratch/granola-deck-publish`.

## What is verified

### M0-M2 and component work

- `lab/scripts/harness/gm_lab.py` provides `verify`, `manifest`, `trial`, `summarize`, controls, and strace modes.
- `gm_lab.py verify` last run after E4: **`integrity: 30/30 match, ok=True`**.
- Five baseline M2 runs: `all_ok`; startup spawn-to-listener mean **5.57 s** (CV 2.8%); sequential OPTIONS **5,000/5,000**; steady RSS **15.14 MB**; 14 fds at rest.
- AudioManagerCore built in Rosetta amd64 Ubuntu 20.04 container; 5/5 ctest suites pass (**181 core + 9 utility cases**) after the documented minimal `CAmDltWrapper.cpp` null-ofstream patch.
- No QEMU process running after checks.

### E4 firmware audio lab (new)

Five additions are in the public demo:

1. **Factory beep card:** `Set_Beep.wav` waveform and measurements.
2. **Sound settings prototype:** nine factory HMI volume labels with simulated `Mute/Min/Mid/Max`.
3. **Full routing graph:** `generic.xml` summary and all 18 gateways.
4. **Chime comparison:** 440 Hz synth, factory beep, SDL 150 Hz harmonic chime.
5. **Guest capture:** real WAV produced inside the factory Linux guest.

Plus a **Factory audio archive** with embedded previews for `Set_Beep`, `Positive_Beep`, SDL chime, phone ringtone, message ringtone, SiriusXM welcome EN/FR, and the guest capture.

**Captured guest audio:**

- Script: `lab/experiments/guest-capture/run_guest_capture.sh`.
- Output: `lab/experiments/guest-capture/out/guest-tone.wav` (16,440 bytes).
- Pipeline in guest: `gst-launch-1.0 -q audiotestsrc num-buffers=8 wave=sine freq=440 ! audio/x-raw,format=S16LE,rate=16000,channels=1 ! audioconvert ! wavenc ! filesink location=/tmp/guest-tone.wav`.
- Transfer: Python 2.7 base64 over serial console, fresh QEMU boot with `snapshot=on`.
- Analysis: **0.512 s**, 16 kHz mono 16-bit, **439.5 Hz peak**, **−11.0 dBFS RMS**, 16,440 bytes.

**Factory audio conversion:**

- Scripts: `lab/experiments/factory-audio/build_factory_audio.py`, `build_routing.py`, `inject_demo_data.py`.
- Output: `lab/experiments/factory-audio/out/audio-data.json`, `out/*.mp3`, `routing-data.json`.
- 8 embedded clips, 48 kbps mono MP3, **169,549 bytes total MP3** (embedded page is 299,439 bytes).
- `Set_Beep.wav`: 0.526 s, 48 kHz mono 16-bit, −13.2 dBFS RMS, FFT peak **874.5 Hz**. Earlier rounded “880 Hz” language was corrected in the UI/README; describe it as about one octave above 440 Hz.
- `Positive_Beep.raw` is read as raw 16-bit LE 48 kHz mono; format is inferred, not header-confirmed.
- Routing data: **104 sources, 106 sinks, 18 gateways, 4 controller domains, 8 classes**.

**Demo verification performed:**

- 1512×982 and 1512×850; 150% (1008×655) and 200% (756×491) zoom equivalents; 768×1024; 390×844; 320×700.
- No horizontal overflow; no rendered text below 14 px in the main UI/lab; no console errors.
- All 8 clips load metadata; play/stop toggles shared player and restores labels; settings sliders update outputs; 18 gateways render.

## What to do next

Prioritize non-multimedia platform work before adding more audio demos.

1. **M3-M5 platform baseline (highest priority).**
   - M3: boot timeline using `initcall_debug` attribution plus normal boot.
   - M4: storage I/O with a separate bounded output disk.
   - M5: service CPU/RSS/fd profiling.
   - Reuse `gm_lab.py` patterns; label results `tcg-standalone-linux-guest`.
2. **Linux kernel delta.**
   - Diff `lab/source/Linux/Linux.tar.gz` against upstream Linux 4.9.52.
   - Extract Denso changes (`virtionet`, `errmem`, GVT-g, ABL, audio-related patches, others) into a clean patch series and rationale report.
3. **Update and boot trust path (static only).**
   - Map `ALLUPD-NAVI.pkg`, `HASHLISTEX.DAT` CRC-32 records, `hvImage_abl_emmc.img`, six `linux.config_*` qvm files, and QNX startup.
   - Establish what is plain integrity versus what the CCU’s `USB authentication check` or strengthened update security may authenticate.
   - Look for secure-boot, signing, and anti-rollback mechanisms without attempting bypasses.
4. **Service and network posture.**
   - Inventory the 227 systemd units, enabled services, firewall/iptables rules, listening sockets, ConnMan, BlueZ, DLT, and OpenSSL 1.0.2l.
   - Produce a static service map for `eth_inter`; no live exploitation.
5. **Source and license completeness.**
   - Reconcile the 187-file source archive with the 813 license records.
   - Flag missing, version-mismatched, or unbuildable components; start with Linux, DLT, BlueZ, QNX-side components, and GStreamer.
6. **Audio-specific follow-ups (optional, after platform baseline).**
   - Test guest ALSA loopback (`snd-aloop`/`snd-dummy`) to prove the real playback path beyond `wavenc ! filesink`.
   - Build `AudioManagerPlugins` for M7 with virtual ALSA; document patches.
   - Run guest `gst-inspect-1.0` verification before any M6 decode work; do not assume H.264/AAC decode (no avdec/faad/mpg123/vaapi plugin in public rootfs).
7. **Stage 3 (parked).**
   - QNX host boots to shell, but `/sbin/qvm -h` returns `QVM disabled: VMX not supported` under TCG.
   - Needs a short-lived x86-64 Intel KVM host with nested virtualization; no cloud provisioning or hardware purchase done or approved.

## Open blockers and limits

- Stage 3 nested Linux under `qvm` remains blocked on VMX.
- No MFi stub in `subaru-denso-tools`; no real CarPlay pairing or media session.
- Public rootfs lacks `/opt/speech/lib/*`, Qt Qml/Quick/Svg, `libkaren.so`; no opkg DB, so package-level catalog diff is not possible.
- AudioManager CAPI/D-Bus wrappers not validated; CommonAPI absent.
- `carplayd` fresh-connection concurrency resets remain (95.2% at 5 clients, 90.6% at 10); persistent RTSP transport untested.
- No hardware purchased; no CCU/CID/cord bench, CAN, DCM, display, camera, or audio hardware.
- Project docs are mirrored in private repo `Honk-Industries/project-granola-missile`; `lab/` and `sources/` remain local only.

## Key files

- `lab/scripts/harness/gm_lab.py`, `m1_collect.py`, `m1_inventory.sh`, `m1_inventory_inner.sh`, `tools/Dockerfile`.
- `lab/measurements/{m0,m1,m2,m2-strace,apple-container,audio-manager,manifests}/`.
- `lab/experiments/README.md`.
- `lab/experiments/gst-probe/run_gst_probe.sh`, `gst-probe/out/spectra.json`.
- `lab/experiments/guest-capture/run_guest_capture.sh`, `guest-capture/out/guest-tone.wav`, `capture-b64.txt`.
- `lab/experiments/factory-audio/build_factory_audio.py`, `build_routing.py`, `inject_demo_data.py`, `out/audio-data.json`, `routing-data.json`.
- `../demos/granola-deck/index.html`, `../demos/granola-deck/README.md`.
- `lab/measurements/manifests/artifacts.json` and `environment.json`.

## Environment notes

- Host: `Darwin Honk.local 27.3.0 ... RELEASE_ARM64_T6050 arm64`, `Mac17,9`, Apple M5 Pro, 15 cores, 51.5 GB RAM; QEMU 11.2.0; Apple `container` CLI.
- `unzip` fails on two CP932 top-level source ZIP names; use `scripts/extract_source_zip.py`.
- Host `ffmpeg` used for audio conversion: `~/.hermes/tools/ffmpeg-9.0.1-darwin-arm64/ffmpeg`; no system `ffprobe`.
- Guest has no 9p modules; transfer via serial base64 or host disk capture.
- Never boot `hv-lab.elf` on a car.
- Keep raw vendor firmware/audio out of public repos; only derived measurements, visualizations, and synthetic recreations are public.
