# Project Granola Missile

Research dossier for the 2024 Subaru Crosstrek Sport 11.6-inch STARLINK / Denso CP1.5 infotainment platform.

**Status:** public-source research only. No hardware purchased. No vehicle modified.

## Main reports

- [HANDOFF.md](HANDOFF.md) - one-page handoff with current state, next steps, and blockers.
- [M0-M2-REPORT.md](M0-M2-REPORT.md) - Measurement harness, rootfs inventory, carplayd/RTSP baseline, Apple Container evaluation, and AudioManagerCore build.
- [REPORT.md](REPORT.md) - Phase 1 integrated findings, opportunities, limitations, and recommended next steps.
- [PHASE2-REPORT.md](PHASE2-REPORT.md) - Source acquisition, emulation reproduction, compute assessment, OSS catalog, and multimedia research plan.
- [lab/README.md](lab/README.md) - Reproducible lab commands, hashes, and results.
- [lab/measurements/README.md](lab/measurements/README.md) - Index of M0-M2, Apple Container, and AudioManager measurements and raw evidence.
- [lab/experiments/README.md](lab/experiments/README.md) - Curiosity experiments: guest GStreamer probe, Granola Deck portrait prototype, ideas shelf.
- [Granola Deck demo](../demos/granola-deck/) - standalone public experimental research visualization.

## Research fragments

- [Platform and hardware](fragments/platform-hardware.md)
- [Firmware and updates](fragments/firmware-updates.md)
- [Subaru community](fragments/subaru-community.md)
- [Salvage market](fragments/salvage-market.md)
- [Bench and recovery](fragments/bench-recovery.md)
- [Adjacent platforms](fragments/adjacent-platforms.md)
- [AI-assisted reverse engineering](fragments/ai-assisted-re.md)
- [Opportunities](fragments/opportunities.md)
- [Multimedia lab opportunities](fragments/multimedia-opportunities.md)
- [Legal and safety](fragments/legal-safety.md)
- [Supplier and teardown](fragments/supplier-teardown.md)
- [Source acquisition](fragments/source-acquisition.md)
- [Source request draft](fragments/source-request.md)
- [OSS catalog](fragments/oss-catalog.md)
- [Source archive inventory](fragments/source-archive-inventory.md)
- [Software architecture](fragments/software-architecture.md)
- [Compute resources](fragments/compute-resources.md)

## Key artifacts

- `sources/pdf/` - downloaded Subaru TSBs, owner manual, brochure, and window sticker.
- `sources/denso/` - Denso 2023+ CCU source and license archives, with hashes.
- `lab/` - QEMU lab, extracted package, source tree, scripts, logs, and catalog.
- `.citations/` - citation ledger for the reports.

## Status (2026-12-18)

- M0-M2 complete on the isolated QEMU lab, with harness, frozen artifact manifest, controls, and raw runs under `lab/measurements/`.
- AudioManagerCore built and tested from the Denso source archive in a Rosetta linux/amd64 Apple container (181 core + 9 utility test cases pass after one documented compatibility patch).
- Apple Container evaluated: native arm64 for architecture-independent tooling; Rosetta amd64 for legacy x86-64 component builds; QEMU TCG still required for the factory kernel/rootfs.

## First moves

1. Continue M3-M5 with the existing harness: boot timeline, storage I/O, service CPU/RSS/fd profiling.
2. Build `AudioManagerPlugins` from `lab/source/Linux/AudioManagerPlugins.zip` for the M7 audio routing work; verify routing with virtual ALSA devices.
3. Verify GStreamer plugins with `gst-inspect-1.0` in the guest before any M6 decode work (no avdec/faad plugins in the public rootfs).
4. Use a short-lived nested-capable Intel cloud VM for stage 3 (`qvm` + nested Linux) when a measured need justifies it.
5. Submit the Denso source request only if an official-channel copy is required; the form needs a real address and phone.
6. Revisit salvage hardware after the software baseline and cloud stage-3 run.
