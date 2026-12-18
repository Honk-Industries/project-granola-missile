# Adjacent platforms: what transfers to a 2024 Subaru 11.6-inch Denso CP1.5

**Scope.** Desk research only, current to **2026-12-18**. No purchases, vehicle access, or vehicle experiments. This fragment surveys public reverse engineering, firmware modification, security research, and open-source tooling on comparable head units. It separates work with public artifacts from unverified hobbyist claims, and it flags where an analogy to Subaru is weak.

## Bottom line

1. **The 2024 Crosstrek 11.6-inch unit is a Denso CP1.5, not an Android head unit.** Public analysis identifies an **Intel x86 Apollo Lake** platform running **QNX Hypervisor/Neutrino 7** with a **Linux 4.9.52** guest (ADIT embedded Linux / Genivi 6). Denso's own 2017–2019 releases confirm the lineage: Denso's "Harmony Core" used **QNX Hypervisor + Intel Atom A3900**, and Subaru was the first publicly confirmed shipper (2020 Legacy/Outback). [S1][S2][S4][S5][S6]
2. **No public root, unsigned-update path, or consumer firmware mod is established for CP1.5.** The strongest Subaru-specific public artifact is a **QEMU/KVM rehosting and debug environment** built from a public 2024 update package, not a vehicle jailbreak. [S6][S7]
3. The closest architectural analogs are **GM Info 3.7 (gminfo37)** — Intel Apollo Lake + a Type-1 hypervisor, but GHS INTEGRITY + Android 12 AAOS — and, at the supplier level, **Denso's 2022+ Toyota Multimedia "CCU" source package**, which public analysis describes as QNX 7.0 + Yocto-built Linux on Intel x86-64. Both are suggestive; neither is proof that CP1.5 shares the same codebase, keys, or attack surface. [S6][S9][S10][S36]
4. The most mature community ecosystems — Mazda CMU150, Honda 10th-gen Civic, Nissan Bosch LCN2kai, Hyundai Gen5/Gen5W, VW MIB2, Ford SYNC 3 — are built on **older ARM/Android/Linux/QNX stacks or weak update trust**. Their exploits often do not transfer, but their **methods** do: update-container archaeology, parse-before-verify analysis, companion-MCU boundary analysis, emulation/rehosting, and reversible patch installers. [S14][S16][S19][S21][S24][S27][S30]
5. Several widely repeated claims — **Uconnect 5 root, 2025 Kia ccNC root, Volvo AAOS compromise** — currently lack reproducible public artifacts. Treat them as leads, not dependencies. [S32][S34][S35]

---

## 1. Target baseline: what CP1.5 actually is

### 1.1 Supplier and software generation

- Subaru's own service bulletins identify the 2024 Crosstrek 11.6-inch multimedia unit as **Denso** and the system as **Gen 4.5 Denso CP1.5**. The 11.6-inch "Multimedia Plus" display is listed under Denso part **86412FN450** (navigation variant **86412FN45A**), covering 2024 Crosstrek Sport/Limited trims in the relevant exchange table. [S1][S3]
- The CP1.5 update bulletin covers 2023–25 Outback/Legacy, 2023–24 Ascent, 2024 Impreza/Crosstrek/WRX, and 2025 Forester. For **2024 Crosstrek**, entering the software-update screen in Dealer Mode requires **SSM5-R**; the package is applied by USB. The bulletin warns that the DCM must already be at the latest level or the infotainment system can be damaged, and that USB update files must be used as a complete set (3 folders + 2 files, NTFS, exact names). [S2]
- The software version families are `F7(9)1WBM/WMM/WHMxxx-xxx`; the 2024 Crosstrek Mid/High update image referenced in the bulletin is `FM1WMM073-980` / `FM1WHM073-980`. CP1.5 FOTA exists but goes through the DCM and is separate from the USB/SSM5 procedure. [S2]

### 1.2 Architecture, confirmed in public

- **Denso + BlackBerry (2017):** Denso's integrated HMI platform used **QNX Hypervisor** and the **Intel Atom A3900-series** processor, with Intel graphics-sharing work. [S4]
- **Denso + BlackBerry (2019):** the production system was named **Denso "Harmony Core"**; **Subaru was first**, shipping in the 2020 Legacy/Outback. The release explicitly describes QNX Hypervisor integrating multiple OSes on one microcomputer. [S5]
- **Independent CP1.5 analysis (2026):** a public write-up identifies the CP1.5 as an Intel x86 **Apollo Lake** platform with:
  - QNX Hypervisor / QNX Neutrino 7 host,
  - `qvm` starting a Linux guest,
  - Linux **4.9.52**, ext4 rootfs, ADIT embedded Linux Platform / Genivi 6,
  - HMI, networking, `carplayd`, and other application services in Linux,
  - an **MFi authentication chip** reached through `libipod-auth.so` and I²C/GPIO. [S6]
- The same analysis starts from a **community-shared June 2024 CP1.5 update package** (`FM1WxM073-980.zip`, inner `ALLUPD-NAVI.pkg`, group `FM1WMM073-980`, 4,667,449,176 bytes, SHA-256 recorded). It unpacks a big-endian-indexed container, verifies `HASHLISTEX.DAT` CRC-32 entries, and extracts `bzImage`, `Linux_rfs.img`, `QNX_rfs.img`, `hvImage_abl_emmc.img`, and `linux.config_*`. [S6]
- Denso publishes **Subaru Multimedia open-source license/source bundles**: 2023 model-or-later (single source zip), 2022, 2021, 2020, and 2026 model-or-later (split 7z parts). The 2023+ entry is the relevant one for CP1.5-era vehicles. [S8]

**Implication:** CP1.5 is a **multi-OS, virtualized x86 cockpit computer**, not a single-QNX or single-Linux ARM box. That changes which adjacent work is relevant: x86 firmware/rehosting, hypervisor layout, QNX IFS/qvm, and Linux guest services matter more than Android consumer-head-unit tricks.

---

## 2. Comparison table

| Platform | Supplier / compute | OS and update path | Strongest public work | Evidence status | Overlap with CP1.5 |
|---|---|---|---|---|---|
| **Toyota/Lexus Denso Ten / Panasonic / Denso** | Denso Ten (ex-Fujitsu Ten), Panasonic, Pioneer, Denso; R-Car E2/H2 or Intel x86-64 depending on generation | Entune 3.0: Linux/AGL or Android exceptions, `.kwi`; 2022+ Denso CCU: QNX 7.0 + Yocto Linux on x86-64 (likely hypervisor); 14-inch manual attributes QNX to Panasonic | Keen Lab 2017 Lexus NX300 DCU Bluetooth-to-root chain; Entune 3.0 architecture/format notes; Touch 2 official CarPlay retrofit; Denso OSS packages | Older exploit proven and coordinated; no public Entune 3.0 root or 2022+ root | **Strong supplier/architecture cousin** for 2022+ Denso CCU; exact SoC/keys not public |
| **Mazda CMU150 / "CMU160"** | Visteon hardware, JCI software; NXP i.MX6D dual Cortex-A9; Linux 3.0.35 | `.up` password-protected ZIP; signed update; Gen6 74.00.324A; newer Gen7 uses `.kwi` and different hardware | ZDI six-CVE research (command injection, SQLi, unsigned VIP MCU); many 2026 tweak installers; HUD/AA/CarPlay mods; `OpenCMU` alpha | **Proven** on CMU150; no credible public "CMU160" platform found | Supplier/SoC differ; update-parser and reversible-installer lessons transfer |
| **Honda Display Audio** | 10th-gen Civic: Mitsubishi-developed Android framework on NVIDIA Tegra 3; 11th-gen different | Android 4.2.2; USB update signed with widely known AOSP test key | `root-honda` dirtyCOW (2017); `librick/ic1101` OTA builder and framework RE | **Proven** for 2016–21 units; 11th-gen root not public | No supplier/SoC overlap; update-key and AOSP-framework lessons only |
| **Nissan/Infiniti** | Bosch LCN2kai (2014–19); newer Nissan Leaf ZE1 Bosch Linux + RH850 CAN MCU; Infiniti Q50 InTouch hybrid | Linux; crafted USB filesystem/mount exploit; Bosch OTA; CAN via companion MCU | `ea/bosch_headunit_root`, `lcn-patcher`; PCA 2025 Leaf CVEs | **Proven** old LCN2kai root; newer research advisory, not consumer mod | No direct overlap; companion-MCU boundary strongly analogous |
| **Hyundai/Kia/Genesis** | Mobis; Gen5 Android; Gen5W Android on Telechips TCC803x; Gen5W Linux (LG); ccNC on NVIDIA Tegra X2 | Android/Linux; signed/encrypted update packages; engineering mode; ccNC Linux/Qt | `gen5fw`; NEMESIS root + package manager (918★); `hkg_SCOURGE` Linux root; `ioniq-5-RE` VM work | **Proven** Gen5W Android and partial Gen5W Linux; ccNC root claim only | No supplier/SoC overlap; **best update-pipeline/path-traversal lessons** |
| **Ford SYNC 3 / SYNC 4** | SYNC 3: TI OMAP5432; SYNC 4: QNX, NXP i.MX8 reported | QNX; USB update/reformat; SYNC 4 no public jailbreak | FMods jailbreak (3 USB + FORScan); `sync3flash` recovery; `synemu3` QEMU emulator; CyanLabs updater | **Proven** SYNC 3 community jailbreak; SYNC 4 none public | No supplier/SoC overlap; emulator/recovery methods transfer |
| **VW MIB2 / MIB3** | MIB2 High Harman: NVIDIA Tegra T30, QNX 6.5; MIB3: LG/Aptiv/Preh/Panasonic, Exynos/Qualcomm; MEB ICAS3 hypervisor | QNX, AGL, Android guests; SD/GEM toolboxes; MIB3 MQB no public root; ICAS3 USB autoexec | M.I.B. (1.3k★), MIB2 toolboxes; ICAS3/ICAS3GP root PoC | **Proven** MIB2; ICAS3 root demonstrated by researcher; MIB3 MQB none public | No SoC overlap; hypervisor/guest-pivot and GEM/toolbox lessons |
| **Volvo Sensus / AAOS** | Sensus Connected Touch: Parrot FC6100 Android; SPA/CMA Sensus IHU; AAOS: Intel Atom early, Snapdragon later | Sensus OS disputed (QNX vs Windows Embedded); VBF/SBL; AAOS locked | OpenIHU full-screen CarPlay/maps-on-DIM demonstration; old SCT root | Demo with limited artifacts; no public AAOS root | QNX/IHU similarity only; do not rely on Sensus OS claims |
| **Stellantis Uconnect 5** | Harman R1High (confirmed by recall/TSB), Android; other suppliers in family | Android; USB/FOTA updates; fastboot claim | XDA full-root claim; empty GitHub repo | **Claim only**, no reproducible artifact | No overlap; avoid as evidence |
| **GM/Chevy** | gminfo37: Harman/Samsung, Intel Atom x7-A3960 Apollo Lake, Android 12 AAOS under GHS INTEGRITY; VIP Renesas RH850 | GHS hypervisor + AAOS; signed OTA/AVB; bench EEPROM/ADB path | `gminfo_resources` (boot/OTA/security corpus, bench); QEMU/AAOS emulator work | **Deep research, no confirmed root/guest escape** | **Closest SoC/hypervisor analog**; different hypervisor and OS |

---

## 3. Platform notes

### 3.1 Toyota/Lexus: Denso Ten, Panasonic, Denso — and a genuinely close 2022+ cousin

**What is proven.**

- **2017 Lexus NX300 AVN (DCU + MEU):** Tencent Keen Security Lab found the DCU used a **Renesas R8A779x** (dual Cortex-A15), Linux, U-Boot, 8 GB eMMC, 8 MB SPI NOR, and **no secure boot**. The DCU main board talked CAN indirectly through a separate **uCOM board** with a Renesas R5F10PLJL and a Panasonic CAN controller. Keen chained two Bluetooth pre-pairing bugs to get root, then reflashed the uCOM firmware to bypass CAN filtering and send diagnostic CAN messages. Toyota confirmed and fixed the issues. This is a real, vendor-acknowledged exploit chain, but it is a 2017 architecture and not a public consumer mod. [S11]
- **Entune 3.0 (roughly 2018–22):** supplier varies by model and part number — Denso Ten, Panasonic, Pioneer. The `.kwi` update has a plain header and a system half that appears encrypted; a navigation file uses a 32-byte repeating XOR. Public research found **no rooted Entune 3.0 unit or public firmware dump**. At least one Pioneer-built Camry unit runs Android 7.1.2 on an NXP i.MX6 DualLite; the 2020 Corolla Audio unit is probably Pioneer's Dione board on a Renesas R-Car E2. [S10]
- **Touch 2 (2019–20 EU RAV4/Corolla/Camry family):** Panasonic DCU + Harman MEU. The community project uses Toyota's own official CY17→CY17Plus retrofit files and fixes installer filename/flag issues; it is not a root exploit and involves no signature forgery. This is a good example of a **dealer-only official path recovered from public bulletins**. [S12]

**What is claimed or still open.**

- No public root or dump for Entune 3.0. The closest root story is the older Lexus NX300 exploit, not an Entune 3.0 unit. [S10][S11]
- **Toyota Audio Multimedia 2022+ (8/12.3/14-inch):** hardware is not one platform. Toyota bulletins identify both **Panasonic** and **Denso** head units (and Denso Ten for some models); the 2024 14-inch multimedia manual attributes QNX to Panasonic Automotive Systems. No public root, jailbreak, or community firmware project was found. [S13]
- **But the Denso 2022+ "CCU" open-source bundle is highly relevant.** Public analysis of `Source Code_CCU_2022.zip` from Denso's Toyota OSS page reports QNX 7.0 patches, 744 package lines ending `corei7_64`, Yocto-style package names, QNX and DENSO mentions, an Intel IPU4 graphics component, and a likely **QNX hypervisor + Yocto-built Linux on Intel x86-64**. Denso's page titles the package "TOYOTA Multimedia (2022 Model or later)". [S9][S10]
- Denso Ten is a distinct supplier (formerly Fujitsu Ten, now Denso-affiliated), not the same legal entity as Denso. Treat "Denso" and "Denso Ten" as separate firmware families unless the part number proves otherwise. [S1][S10]

**Transfer to Subaru.** The 2022+ Toyota Denso CCU is the best candidate for a **same-supplier, same-basic-architecture** reference: QNX hypervisor, Linux guest, Intel x86-64. It does not prove identical SoC, boot keys, update format, or vulnerability. The 2017 Lexus DCU/uCOM design is a warning that a second MCU often sits between the app processor and CAN, and that updating that MCU is a separate trust boundary. [S9][S10][S11]

---

### 3.2 Mazda CMU150 / "CMU160"

**Hardware and update format.**

- The well-documented **CMU150 / Gen6** is Visteon hardware with JCI software: **NXP i.MX6D** dual Cortex-A9, Linux 3.0.35, 7–9-inch display. Its `.up` update is a password-protected ZIP containing `rootfs1upd`, `linux1` (kernel 3.0.35), bootloaders, `passwdupdate`, and a `vip` MCU image; the 74.00.324A package has 21 update steps. [S14][S15]
- **"CMU160" did not resolve to a documented public platform in this survey.** Newer Mazda Connect (Gen7, 2019+) uses different `.kwi`/`CMU_7000C0A...` software and much less public hacking. Do not treat "CMU160" as a synonym for CMU150 without a part-number/FCC/teardown check. [S15]

**What is proven.**

- ZDI's 2024 research on **74.00.324A** found six vulnerabilities, including:
  - command injection in update path handling (`REFLASH_DDU_FindFile`, `REFLASH_DDU_ExtractFile`, `UPDATES_ExtractFile`) reachable before signature verification;
  - SQL injection via a spoofed Apple device's iAP serial number;
  - missing hardware root of trust on the app SoC;
  - unsigned code accepted by the VIP MCU. [S14]
- Those findings are a complete, credible security-research chain to root/persistence. ZDI noted that at publication it was unaware of publicly known vulnerabilities in the latest firmware, but the community later produced installers for 74.00.324A that use the update-path command-injection class. Their presence is an artifact, not proof that every unit/firmware is safe. [S14][S16]
- Active 2026 public projects:
  - `piotrmocko/mzd-v74-tweaks` (80★): ready-to-run FAT32 USB installer, 26 tweaks, `/jci` backup/restore, version checks. Its installer tree includes a deliberately crafted `.up` filename containing shell substitution, i.e. the ZDI command-injection class. [S16]
  - `KidMixer/mazda-carplay-hud` (77★): `LD_PRELOAD` shims on `jciCARPLAY` to decode iAP2 guidance and feed the OEM HUD D-Bus path; Ghidra-derived OEM transport. [S18]
  - `tslany/mazda-cmu-usb-patcher` (0★): stock 74.00.324A patcher, EU/NA checks, many small UI/logging patches. [S17]
  - `nidr0x/OpenCMU` (1★): explicitly **alpha, bench-only, not validated on a real CMU**; clean-room anchored patching. This is a good example of honest evidence labeling. [S19]
  - `Bijan-A/oem-aa-mod-installer` (38★) and `Kenatia/mazda-cmu150-wcp-mod` (15★) add Android Auto / wireless CarPlay on CMU150. [S15]

**Transfer to Subaru.** Mazda is an **ARM Linux, single-app-SoC** architecture with a signed `.up` updater and separate VIP MCU. CP1.5 is x86 QNX+Linux. The specific bugs do not transfer. What transfers: (a) enumerate every operation the updater performs **before** signature verification; (b) treat filenames/paths passed to shell/`unzip` as attack surface; (c) design installers as anchored, checksummed, backup-first, reversible patches; (d) use serial console/log capture and confirm exact firmware versions. [S14][S16][S19]

---

### 3.3 Honda Display Audio

**What is proven.**

- 10th-generation Civic (2016–21, most trims): **NVIDIA Tegra 3 T30**, quad Cortex-A9, **Android 4.2.2**, Mitsubishi-authored "Andromeda" Android framework. `librick/ic1101` documents the SoC/OS and provides tools to rebuild AIDL/APK/OTA packages. It confirms Honda allowed update files signed with a **widely known AOSP test key**, enabling arbitrary update code execution on those units. [S19]
- `codeage/root-honda` (129★) used **dirtyCOW CVE-2016-5195** to root 2017 Civic/Avancier/URV units; a 2026 audited fork swaps the `su` binary. This is an old-Android exploit, not a general Honda method. [S20]
- Newer 2026 tools (`zansatsu0/honda-my16ada-audio-tools`, 0★) build clean-room audio/DSP utilities on the rooted MY16ADA platform. [S15]

**What is not proven.**

- **11th-gen Civic (2022+)** changed hardware/software. Forum research found developer mode but ADB is unauthorized/vendor-keyed; no public root was established in the sources reviewed. Honda Hack is generally described as 10th-gen and earlier, not 11th-gen. [S15]

**Transfer to Subaru.** No supplier/SoC overlap. Two lessons: (1) **update signing key reuse** is a high-leverage finding (check whether any test keys or debug certs are trusted); (2) old-Android kernel bugs do not apply to a 4.9.52 Linux guest, and Android framework/ADB techniques do not apply to QNX/Linux automotive services. [S19][S20]

---

### 3.4 Nissan/Infiniti

**What is proven.**

- **Bosch LCN2kai** (Nissan Connect 3, roughly 2014–19, e.g. Qashqai, Xterra, Rogue/Sentra/Altima/Frontier variants): Linux; `ea/bosch_headunit_root` documents analysis, a crafted USB filesystem/arbitrary-mount exploit, root shell, and SSH access. `raburton/lcn-patcher` turns modifications into bootable USB images. This is a real, public, reproducible chain. [S21]
- **Newer 2020 Nissan Leaf ZE1 Bosch infotainment:** separate architecture with a Linux main SoC and an **RH850** CAN companion. PCA Cyber Security published 2025 CVEs covering Bluetooth-stack RCE, missing kernel-module signature verification, weak anti-theft response generation, custom INC protocol issues to the RH850, and OTA trust problems. This is research/advisory work, not a public consumer mod. [S22]

**Infiniti.** Q50/Q60 InTouch is a hybrid Linux/Android platform with community root reports and independent research repositories; public maturity is below the LCN2kai work. Treat it as a separate platform from Bosch LCN2kai. [S15][S21]

**Transfer to Subaru.** No supplier/SoC overlap. The high-value lesson is architectural: **app SoC compromise is not CAN access**. LCN2kai, the Leaf RH850 design, and the Lexus uCOM all interpose a companion MCU/protocol boundary. For a bench effort, isolate CAN and study the MCU interface only with a simulated bus; never write to a vehicle. [S11][S21][S22]

---

### 3.5 Hyundai/Kia/Genesis: Gen5, Gen5W, ccNC

This is the most nuanced supplier family: "Gen5W" is **not one software stack**.

**Proven — Gen5 standard (Mobis).** `rgerganov/gen5fw` (166★) downloads official firmware via the Navigation Updater, cracks the update package password, extracts `system.ext4`, edits permissions (e.g. removes `adb_hide`), re-encrypts, and deploys. It is a documented patching tool, not a memory-corruption exploit. [S23]

**Proven — Gen5W Android (`S5W_M`).** `xwtk/hmg_nemesis` (918★, AGPL-3.0) is a root interface/package manager for Android-based Gen5W units with software version containing `S5W_M`, firmware 250818 or later. Its technical record targets **Telechips TCC803x, Android 4.4.2**, tested on firmware 260507. Two root entrypoints:
- **DSP OTA:** an unsigned `ota_package.tar` containing `troubleShooter` is extracted and executed as **uid 0** before the update agent validates a signed `ota_info` bundle; validation then fails with error 684, after the script has run.
- **USB update package:** a stock tar extractor is given member names containing `../` so files are written outside the intended directory; an installer APK and root service then stage `/system/xbin/nemesis`. [S24]

**Proven/partial — Gen5W Linux (`S5W_L`, LG).** 2022 Ioniq 5 EU tests show a separate Linux/Qt stack (kernel 4.1.27). `nickles-lee/hkg_SCOURGE` (63★, AGPL-3.0) describes a semi-tethered root using a Raspberry Pi USB gadget, with stage-1 root and updater-signature bypass validated on the car; more experimental work is explicitly untested. `JaredReabow/ioniq-5-Reverse-Engineering` (18★) focuses on running the authentic firmware in QEMU, with a vulnerability register and no car-modification claim. [S25][S26]

**Claimed — ccNC (2024+).** ccNC is a different platform: Hyundai Mobis, **NVIDIA Tegra X2 / Drive PX2**, Linux/Qt. A 2025 Kia EV6 owner posted a detailed root/arbitrary-code claim and later a "progress update"; the exploit was reportedly patched around November/December 2025. The only public artifact surfaced is a **crash-only PoC** for CVE-2025-24132 (AirBourne), not a working root. This is a credible-sounding hobbyist claim, but not independently reproducible from public artifacts. [S32]

**Transfer to Subaru.** No Denso/Intel overlap. The **method** transfer is strong:
- map the update agent's **order of operations**; look for helpers, scripts, or extractors that run before signature verification;
- check tar/zip extractors for path traversal and symlink handling;
- separate Android-userland root from init/hypervisor authority; NEMESIS itself notes that `/system` is `nosuid` after boot and persistent privilege must come from init;
- treat engineering/dealer modes as attack surface, not just menus. [S24]
Do **not** assume CP1.5's QNX/Linux update agent looks like HKMC's Android `otaagentd`; it likely does not.

---

### 3.6 Ford SYNC 3 / SYNC 4

**SYNC 3 (proven).**

- Hardware: TI **OMAP5432**, QNX; APIM includes a separate VMCU/CPLD for CAN and wake. Community teardown/flashing notes and `sync3flash` agree on the OMAP5 platform. [S27]
- **FMods jailbreak:** three-USB + FORScan procedure; widely used to enable mods (video, backgrounds, cameras, cluster guidance). It is community-distributed through FMods, not a public-source repository. Treat it as proven-in-practice but not fully open. [S27]
- **`sync3flash`** (27★): disassemble APIM, connect miniUSB, send CAN wake frames, short two pads, and reflash eMMC with `MLO` + `QNX-IFS-REFORMAT` from Ford's reformat package. This is a low-level recovery/reformat tool, not a root exploit. [S27]
- **`synemu3`** (6★): QEMU emulation of the OMAP5432 board using the user's official SYNC 3 update package; it draws the real UI, simulates ignition/doors/gear/speed/faceplate/GPS/AsBuilt. It explicitly contains no Ford software and refuses unsupported versions. This is one of the best public examples of **head-unit rehosting**. [S28]
- **Bench assist:** `EtoTen/stm32_can_sim` (39★) sends simulated CAN to wake a SYNC 3.x APIM on the bench; `cyanlabs/Syn3Updater` (155★) handles official-style updates. [S27]

**SYNC 4 (not public).** SYNC 4/SYNC 4A is QNX-based (with NXP i.MX8 reported for some hardware, unverified). No public jailbreak/root was found; forum discussions through 2025 say FMods had not jailbroken SYNC 4. Phone-side projects like AARE test CarPlay/Android Auto protocol compatibility, not head-unit modification. [S27]

**Transfer to Subaru.** No supplier/SoC overlap. Useful patterns: (a) **device-tree/board emulation** with a fake vehicle backend; (b) explicit refusal of unsupported firmware hashes; (c) physical recovery path separate from the exploit; (d) CAN wake simulation for a bench. CP1.5's QNX qvm and SEPARATE MFi/GPU/audio dependencies make emulation harder, but the staged approach is directly applicable. [S6][S28]

---

### 3.7 Volkswagen MIB2 / MIB3

**MIB2 (proven).**

- **MIB2 High (Harman MHI2/MHI2Q):** NVIDIA Tegra T30 (MHI2) / Qualcomm (MHI2Q), QNX 6.5. `M.I.B.` (1.3k★, GPL-2.0) and `jilleb/mib2-toolbox` (1.1k★) run from SD, enter the Green Engineering Menu (GEM), patch QNX IFS, enable SSH/root, and hook the Java HMI. [S30]
- **MIB2 Standard (Technisat/Preh MST2):** `olli991/mib-std2-pq-zr-toolbox` (913★) is a separate toolbox for PQ/ZR units, not interchangeable with Harman MIB2 High or Delphi. Supplier/part-number matching is essential. [S30]
- **MIB2+ (MH2p):** a signed-fake-update SD ModKit exists; no VCDS required. It is distinct from MIB2 High and MIB3. [S30]

**MIB3 (mixed).**

- As of September 2026, the community summary is **no public root/modkit for MQB MIB3** trains (`MHI3_`, `MPR3_`, `MOI3_`); suppliers include LG, Aptiv, Preh/Joynext, Panasonic, with Samsung Exynos/Qualcomm hardware. Open research on LG-built MOI3 documents architecture/firmware but no root. [S30]
- **Exception: MEB ICAS3/ICAS3GP** (VW ID. family) has a 2026 public root PoC: physical USB insert auto-runs an unsigned shell script as root in the AGL guest, then lateral root on the QNX host. The repo includes a PoC script, UART boot log, and screenshots. It is a researcher demonstration (16★), with limited independent replication; treat as proven-by-author, not ecosystem-wide. Hardware is variant-dependent (early ICAS3 reports Qualcomm APQ8096AU; the repo reports Samsung V700F for later units). [S31]

**Transfer to Subaru.** No supplier/SoC overlap. The closest conceptual match is **multi-OS hypervisor guest pivot** (ICAS3: AGL→QNX host) which is structurally like CP1.5's Linux guest→QNX host, though the hypervisors and exploit paths differ. Also useful: GEM/toolbox approach, strict train/version matching, and supplier-specific toolboxes. [S30][S31]

---

### 3.8 Volvo Sensus / Android Automotive

**Sensus Connected Touch (2011–15 accessory) — proven but off-target.** A dealer-installed accessory based on the **Parrot FC6100** running a modified Android (Parrot Asteroid, Android 2.3). XDA users rooted it and installed apps. It is not the SPA/CMA Sensus head unit and is far older than CP1.5. [S33]

**SPA/CMA Sensus (2016+) — demo with limited artifacts.**

- The OS is **not cleanly established in public sources**: community reports say QNX; OpenIHU's own page opens with "You say QNX, we say Windows Embedded." Treat any single OS assertion as unverified. [S32]
- **OpenIHU** (16★ repo, minimal) reports success: full-screen CarPlay on the portrait Sensus display and phone maps on the driver display. Its "what we started with" list is technically specific: generic IHU security codes, SBL, complete VBF reload files for IHU/OS, internal drive image, executables (Android Auto/CarPlay), engineering-mode documentation. But the public repo is essentially a link, the Discord is closed, and no reproducible patcher is published. This is a **credible demonstration claim with limited artifacts**, not an open toolkit. [S32]
- `chrisuthe/SPA-Tools` is a Volvo SPA diagnostic/config toolkit (DoIP/UDS, modules, ECU tune), not a Sensus head-unit root. [S32]

**Android Automotive (2022+).** Volvo AAOS used Intel Atom early and Qualcomm Snapdragon in later cars; no public root. A researcher disclosed a vulnerability to Volvo under a 90-day embargo (October 2026) and was seeking other owners' images; details were not public. Treat as an undisclosed claim. [S34]

**Transfer to Subaru.** Supplier/SoC overlap is unproven. The main lesson is that **generic security codes + bootloader/reload-file access** can be enough for full IHU modification even without a memory-corruption exploit, if the update chain trusts them. That is worth checking on CP1.5 only in an offline image, never on a vehicle. [S32]

---

### 3.9 Stellantis Uconnect 5

**What is established.**

- Uconnect 5 is **Android-based**, launched on FCA's "Atlantis" electrical architecture; FCA described 50K MIPS, 6 GB RAM, up to 64 GB storage. The **R1High** radio is **Harman** (confirmed by Stellantis recall/TSB documents), and other Uconnect generations/variants use Panasonic, Continental, Aptiv, Delphi, and Alpine. [S35]
- It receives USB and FOTA updates; R1H software trains are visible in TSBs (`U31.42`, `U33.43`, `U41.10`, `U43.17`), some requiring staged updates. [S35]

**What is claimed.**

- A 2025 XDA thread claims "full root of latest Uconnect 5 radio units" and writing a custom system via fastboot, including US→EU conversion and app installation. The thread does not publish a reproducible exploit, images, or source. A separate R1L thread mentions a vulnerability and app side-loading but withholds details. The GitHub repo `boyje/Uconnect-5-FCA-R1L-Reverse-Engineering` is empty. [S35]
- `enhance-uconnect-5` is **not** the modern Uconnect 5 platform: its README explicitly says it targets the older **Continental VP2 5-inch, Windows CE** system. Do not cite it as modern Uconnect 5 evidence. [S35]

**Transfer to Subaru.** None at the supplier/SoC level. At most, it is a reminder that Android + fastboot can be a plausible path when bootloader/verification is broken, but the public evidence is too thin to rely on. Use the official TSB update trains and recall documents for version mapping, not as root evidence. [S35]

---

### 3.10 GM/Chevrolet: the closest architectural analog

**What is public and unusually well documented.**

- **GM Info 3.7 (`gminfo37`)** in a 2024 Chevrolet Silverado ICE: **Harman/Samsung** module, **Intel Atom x7-A3960 (Apollo Lake/Broxton)**, Android 12 AAOS as a guest under **GHS INTEGRITY IoT 2020.18.19**, with a **Renesas RH850/F1K VIP MCU**. [S36]
- `lvalen91/gminfo_resources` (11★, active through Dec 2026) is a large, evidence-tagged research corpus: hardware, BOM, UART/I²C, boot chain, AVB, GHS, OTA, CAN/Ethernet, EEPROM, calibration, diagnostics, emulator, and a bench setup. It includes raw captures and reproducible analysis scripts. [S36]
- Public findings include an EEPROM MEC/ADB-certification path and bench ADB access; the GHS analysis is explicit that **no confirmed guest escape, GHS privilege elevation, global permissive mode, or enabled hypervisor debugger** was established. It is research access, not a demonstrated root. [S36]
- A separate `mossyhub/openautolink` (222★) is an AAOS app for CarPlay/Android Auto on GM EV head units, not a root. [S37]

**Why it is the closest analog.**

- Same **Intel Apollo Lake** class of application SoC as CP1.5.
- Same broad pattern: **Type-1 hypervisor host** (GHS INTEGRITY vs QNX Hypervisor) + a rich guest OS (Android 12 AAOS vs Linux 4.9.52) + a **companion MCU** (RH850 vs likely Renesas MCU in Denso CP1) + a vehicle network.
- Public work demonstrates how to approach such a platform: extract/verify boot images, map hypervisor and guest boundaries, emulate, use marked evidence, and keep bench access separate from claimed privilege. [S36]

**Why it is not the same.**

- GHS INTEGRITY ≠ QNX Hypervisor. Android 12 AAOS ≠ ADIT/Genivi Linux 4.9.52.
- GM's trust chain uses Intel Boot Guard/CSE, AVB, GHS authentication, and a Renesas VIP MCU with its own boot/security. CP1.5's chain is not publicly documented to the same depth; do not assume it shares weaknesses or mitigations. [S36]

---

## 4. What methods transfer to a safe offline Subaru bench

Ordered by value; none requires touching a vehicle.

### 4.1 Rehost/emulate the public update package (highest value)

The CP1.5 article is effectively a template:

1. Treat the official/community update package as the primary specimen. Record size, SHA-256, group version, and keep an untouched copy. [S6]
2. Parse the container and its internal **hash list** first. Confirm CRCs before trusting extracted files. [S6]
3. Identify image layers: Linux `bzImage`, ext4 rootfs, QNX6 rootfs, QNX host image, `qvm` config. Do not assume a `.img` extension means a mountable filesystem. [S6]
4. Boot the **Linux guest first** with the factory kernel, `init=/bin/sh`, serial console, `snapshot=on`, and a separate output disk. This isolates user-space services and crash scenes from QNX. [S6]
5. Then boot **QNX** in QEMU, and only then try `qvm` nested virtualization. Expect host-capability issues (APICv, shadow VMCS, nested KVM); the public work needed a physical host and one vCPU to get a stable boot. [S6]
6. Preserve serial logs, core dumps, build hashes, and the exact QEMU command line per run. [S6]

This is directly transferable because it was done on a **CP1.5-family** unit. It is also the safest way to study services without a car.

### 4.2 Model hardware dependencies at the ABI boundary

- The CP1.5 CarPlay service depends on an **MFi authentication chip** via `libipod-auth.so` and I²C/GPIO. The public work uses an `LD_PRELOAD` stub for `MFiPlatform_Initialize`, `MFiPlatform_CopyCertificate`, and `MFiPlatform_CreateSignature`, with correct 64-bit output-length semantics. This is a lab-only technique; a real CarPlay client validates the certificate. [S6]
- Graphics use Apollo Lake/GVT-g; audio, camera, and vehicle bus are separate dependencies. Add one device or stub at a time, and record what each makes observable. [S6]
- **Do not** use stub credentials or bypasses against a production vehicle or phone; the point is offline service observation. [S6]

### 4.3 Analyze the update trust chain before the exploit

Across the strongest ecosystems, the winning pattern is **what runs before verification**:

| Ecosystem | Pre-verification / trust weakness | Lesson for CP1.5 |
|---|---|---|
| Mazda CMU | updater path handling passes attacker-controlled names to shell/`unzip` before signature checks | map every file/path operation before verification [S14] |
| Hyundai Gen5W Android | `troubleShooter` runs as root before signed `ota_info` validation; tar extractor permits `../` | inspect helper order and extraction paths [S24] |
| VW ICAS3 | USB insert auto-runs `lg.sh` without signed package | inspect hot-plug/auto-exec hooks [S31] |
| Honda 10th gen | AOSP test signing key accepted | inventory trusted keys/test certs [S19] |
| Volvo Sensus | generic security codes + SBL/VBF reload accepted | test key/seed provenance offline [S32] |

For CP1.5, the analogous questions are: What parses the package? What is checked before signature validation? Are there QNX startup scripts, QVM configs, or Linux `udev`/service hooks that run from writable media? Are update files signed at the container, image, or per-file level? None of these should be tested on a car.

### 4.4 Treat companion MCUs as separate targets

- Lexus DCU main SoC → UART → uCOM MCUs → CAN. Root on Linux did **not** immediately grant arbitrary CAN; Keen had to reflash the MCU firmware to bypass filtering. [S11]
- Mazda app SoC → VIP MCU (separate firmware image in `.up`). [S14]
- Nissan Leaf/LCN2kai → RH850/CAN controllers.
- GM → Renesas RH850 VIP.
- CP1.5 almost certainly has a companion MCU for vehicle functions; the 2022 CP1 teardown identified a Renesas microcontroller alongside the Intel app processor. [S39]

**Bench rule:** do not assume Linux-userland access equals vehicle-bus access, and do not connect an unknown head unit to a live CAN bus. Use a CAN simulator or keep the bus physically isolated.

### 4.5 Copy the good engineering habits from community installers

- Anchored patches that **abort on version/hash mismatch** (OpenCMU). [S19]
- Full backup before modification and verified restore (MZD Tweaks, `jci.zip` backups). [S16]
- Version-specific installers, no cross-version file mixing (Subaru bulletin itself requires this). [S2]
- "Alpha / bench-only / not validated" labels where true (OpenCMU). [S19]
- Separate recovery path from exploit path (`sync3flash`, QNX reformat packages, `synemu3` refusing unsupported versions). [S27][S28]

---

## 5. Where the analogy may fail

1. **"Denso" is not one architecture.** Denso CP1.5, Denso 2022+ Toyota CCU, and Denso Ten units are different supplier/product families. Even within Toyota Multimedia, Panasonic and Denso are both suppliers. Always tie claims to a part number and software train. [S1][S10][S13]
2. **CP1.5's update trust may be stronger than the community platforms.** The Mazda/Hyundai/VW/Volvo paths rely on specific pre-verification bugs or generic codes. No equivalent public CP1.5 bug exists; the QNX/Linux boot chain may be signed or measured. Do not assume the presence of an exploitable updater. [S6][S14][S24][S32]
3. **The Linux guest is not the host.** A crash or code execution in Linux 4.9.52 does not automatically yield QNX host or hypervisor control. The CP1.5 public work treats them as separate layers; GM's GHS research likewise emphasizes that Android UID 0 is not GHS authority. [S6][S36]
4. **The vehicle is part of the boot environment.** CP1.5 updates require DCM coordination and, on 2024 Crosstrek, SSM5-R to enter Dealer Mode. A display+CCU on a bench may not reach the update screen or may fault without DCM/CAN wake/vehicle configuration. The public emulation avoids this by running extracted images, not a physical bench. [S2][S6]
5. **QEMU is not a full car.** Graphics (GVT-g), audio, camera, CAN, and MFi authentication all needed stubs or were left out of the public minimal environment. A "boots to shell" milestone is not "runs the head unit." [S6]
6. **Old-OS exploits do not travel.** dirtyCOW (Honda), Android 4.x/KitKat bugs, old kernel attack surface, and Telegra/Telechips-specific paths are irrelevant to a QNX+Linux 4.9.52 system unless the same component/version is actually present. [S6][S19][S24]
7. **Public root claims are not interchangeable with artifacts.** Uconnect 5 and 2025 ccNC have detailed posts but no reproducible public exploit. GM has a huge research corpus but explicitly no confirmed root. Distinguish "access demonstrated" from "root demonstrated" from "tool released." [S32][S35][S36]

---

## 6. Proven vs claimed: quick ledger

| Claim | Evidence class | What exists |
|---|---|---|
| Mazda CMU150 74.00.324A can execute root code via `.up` path handling | **Proven research + community artifacts** | ZDI write-up; multiple 2026 installers; backups/restore [S14][S16] |
| Hyundai Gen5W Android (`S5W_M`) root | **Proven, reproducible** | NEMESIS source, wiki, releases; tested on TCC803x/Android 4.4.2 [S24] |
| Hyundai Gen5 standard ADB patching | **Proven** | `gen5fw` source and instructions [S23] |
| Honda 10th-gen Civic root / arbitrary update | **Proven** | dirtyCOW root; AOSP-test-key OTA builder [S19][S20] |
| Nissan Bosch LCN2kai root | **Proven** | Full write-up, exploit code, USB image builder [S21] |
| VW MIB2 High/Standard mods | **Proven** | Large open-source toolboxes, SSH/root, many users [S30] |
| Ford SYNC 3 jailbreak/reformat/emulation | **Proven in practice; partly closed** | FMods community procedure; open recovery/emulator tools [S27][S28] |
| Subaru CP1.5 boots in QEMU with MFi stub | **Proven research (not root)** | Article + scripts, public update sample [S6][S7] |
| GM gminfo37 research/bench access | **Proven research (not root)** | Large evidence-tagged corpus; no confirmed guest escape [S36] |
| Toyota/Lexus 2017 DCU root | **Proven, vendor-acknowledged** | Keen brief disclosure; no full exploit release [S11] |
| Toyota Touch 2 CarPlay retrofit | **Proven official path, community fix** | Uses Toyota's own files; no root [S12] |
| Volvo OpenIHU full-screen CarPlay | **Credible demo, limited artifacts** | Site/screenshots; minimal repo; no public patcher [S32] |
| VW ICAS3 USB→root | **Researcher demonstration** | PoC script + UART log; limited replication [S31] |
| Kia ccNC root | **Hobbyist claim** | Reddit write-ups; crash-only AirBourne PoC; reportedly patched [S32] |
| Uconnect 5 R1High root | **Hobbyist claim** | XDA post; no exploit/images; empty repo [S35] |
| Volvo AAOS vulnerability | **Undisclosed claim** | Responsible-disclosure post; no technical detail [S34] |
| Public root of CP1.5 / Entune 3.0 / SYNC 4 / 2022+ Toyota Multimedia | **No public evidence found** | — [S6][S10][S27] |

---

## 7. Sources

- **[S1]** Subaru Service Information Bulletin 15-285-21R, "Gen 2-4 Head Unit Identification / Product Details" (rev. 07/13/23), NHTSA: https://static.nhtsa.gov/odi/tsbs/2023/MC-10240113-0001.pdf
- **[S2]** Subaru Service Bulletin 15-305-22R, "Reprogramming File Availability for Optimization of Gen 4.5 Denso CP1.5 Infotainment Systems" (rev. 07/18/24), NHTSA: https://static.nhtsa.gov/odi/tsbs/2024/MC-11005620-0001.pdf
- **[S3]** Subaru Service Bulletin 15-313-23R, "2024 Audio/Navigation & Power Amplifier Exchange Component Identification and Procedures" (rev. 05/15/24), NHTSA: https://static.nhtsa.gov/odi/tsbs/2024/MC-11000835-0001.pdf
- **[S4]** DENSO/BlackBerry, "DENSO and BlackBerry Partner to Develop World's First Integrated Automobile HMI Platform," 2017-12-14: https://www.denso.com/global/en/newsroom/news/2017/20171214-g01/
- **[S5]** DENSO/BlackBerry, "DENSO and BlackBerry Launch Integrated Automobile HMI Platform" (Subaru first, Harmony Core), 2019-09-11: https://www.denso.com/global/en/newsroom/news/2019/20190911-g01/
- **[S6]** Sparktour, "From bzImage to Nested VMs: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM," 2026-10-19 (updated 2026-11-16): https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation/
- **[S7]** `sparkcyf/subaru-denso-tools`: https://github.com/sparkcyf/subaru-denso-tools
- **[S8]** DENSO, "SUBARU Open Source Software Website" (2020–2026 model entries): https://www.denso.com/global/en/opensource/ivi/subaru/
- **[S9]** DENSO, "TOYOTA Multimedia (2022 Model or later)" OSS page: https://www.denso.com/global/en/opensource/ivi/toyota/navi_2022model/
- **[S10]** `CassieFox23/entune3-headunits`, especially `docs/software.md`: https://github.com/CassieFox23/entune3-headunits
- **[S11]** Tencent Keen Security Lab, "Experimental Security Assessment on Lexus Cars," 2020-03-30: https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars/
- **[S12]** `edgardavey/toyota-touch2-dcu-carplay-fix`: https://github.com/edgardavey/toyota-touch2-dcu-carplay-fix
- **[S13]** Toyota 2024 14-inch multimedia owner's manual (OM0C061U), QNX/Panasonic notice: https://assets.sia.toyota.com/publications/en/omnav-s/OM0C061U/pdf/OM0C061U.pdf
- **[S14]** Zero Day Initiative, "Multiple Vulnerabilities in the Mazda In-Vehicle Infotainment (IVI) System," 2024-11-07: https://www.thezdi.com/blog/2024/11/7/multiple-vulnerabilities-in-the-mazda-in-vehicle-infotainment-ivi-system
- **[S15]** Miatafy, "Mazda Connect CMU Hardware Specs (Gen 6 / i.MX6)": https://miatafy.com/hardware/platform/ ; plus repository metadata for the listed GitHub projects.
- **[S16]** `piotrmocko/mzd-v74-tweaks`: https://github.com/piotrmocko/mzd-v74-tweaks
- **[S17]** `tslany/mazda-cmu-usb-patcher`: https://github.com/tslany/mazda-cmu-usb-patcher
- **[S18]** `KidMixer/mazda-carplay-hud`: https://github.com/KidMixer/mazda-carplay-hud
- **[S19]** `librick/ic1101`: https://github.com/librick/ic1101 ; `nidr0x/OpenCMU`: https://github.com/nidr0x/OpenCMU
- **[S20]** `codeage/root-honda`: https://github.com/codeage/root-honda
- **[S21]** `ea/bosch_headunit_root`: https://github.com/ea/bosch_headunit_root ; `raburton/lcn-patcher`: https://github.com/raburton/lcn-patcher
- **[S22]** PCA Cyber Security, "Vulnerabilities in Nissan infotainment system manufactured by BOSCH": https://pcacybersecurity.com/resources/advisory/vulnerabilities-in-nissan-infotainment-manufactured-by-bosch
- **[S23]** `rgerganov/gen5fw`: https://github.com/rgerganov/gen5fw
- **[S24]** `xwtk/hmg_nemesis`: https://github.com/xwtk/hmg_nemesis ; entrypoints: https://github.com/xwtk/hmg_nemesis/wiki/Entrypoint-DSP-OTA and https://github.com/xwtk/hmg_nemesis/wiki/Entrypoint-USB-Update
- **[S25]** `nickles-lee/hkg_SCOURGE`: https://github.com/nickles-lee/hkg_SCOURGE
- **[S26]** `JaredReabow/ioniq-5-Reverse-Engineering`: https://github.com/JaredReabow/ioniq-5-Reverse-Engineering
- **[S27]** `bigunclemax/sync3flash`: https://github.com/bigunclemax/sync3flash ; `carp3/synemu3`: https://github.com/carp3/synemu3 ; `cyanlabs/Syn3Updater`: https://github.com/cyanlabs/Syn3Updater ; FMods community: https://www.fmods.net/community/faqpage#f2r0
- **[S28]** `carp3/synemu3` README (QEMU TI OMAP5432 emulator): https://github.com/carp3/synemu3
- **[S29]** `EtoTen/stm32_can_sim`: https://github.com/EtoTen/stm32_can_sim
- **[S30]** ZSEC, "Audi/MMI CarPlay 2026" (MIB generation/tool status, updated Sept 2026): https://blog.zsec.uk/audi-carplay-2026/ ; `Mr-MIBonk/M.I.B._More-Incredible-Bash`: https://github.com/Mr-MIBonk/M.I.B._More-Incredible-Bash ; `jilleb/mib2-toolbox`: https://github.com/jilleb/mib2-toolbox ; `olli991/mib-std2-pq-zr-toolbox`: https://github.com/olli991/mib-std2-pq-zr-toolbox
- **[S31]** `ztecjo/vw-mib-icas3-icas3gp-platform-root`: https://github.com/ztecjo/vw-mib-icas3-icas3gp-platform-root
- **[S32]** OpenIHU: https://openihu.com/ (repo: https://github.com/x119/OpenIHU); Kia ccNC root claim: https://www.reddit.com/r/CarHacking/comments/1tyiplk/rooted_my_2025_kia_ccnc_head_unit/ ; crash-only PoC: https://github.com/TheGamingGallifreyan/LiberationPlay-CVE-2025-24132-AirBourne-POC
- **[S33]** Volvo Sensus Connected Touch root thread: https://xdaforums.com/t/volvo-sct-volvo-sensus-connected-touch-car-navi-audio.2449005/
- **[S34]** Volvo AAOS security research disclosure: https://www.reddit.com/r/CarHacking/comments/1wv22hl/volvo_aaos_security_research/
- **[S35]** Stellantis Uconnect 5 Android/Atlantis release: https://media.stellantisnorthamerica.com/newsrelease.do?id=21503&mid=1 ; Harman R1H Uconnect 5 TSB: https://static.nhtsa.gov/odi/tsbs/2022/MC-10225980-9999.pdf ; Harman R1High recall: https://static.nhtsa.gov/odi/rcl/2026/RCMN-26V531-1863.pdf ; XDA root claim: https://xdaforums.com/t/uconnect-5-fca-r1high-android.4680587/
- **[S36]** `lvalen91/gminfo_resources`: https://github.com/lvalen91/gminfo_resources ; GHS boot/update/recovery analysis: https://github.com/lvalen91/gminfo_resources/blob/main/research/boot-update-recovery/GHS_BOOT_UPDATE_RECOVERY_ANALYSIS.md
- **[S37]** `mossyhub/openautolink`: https://github.com/mossyhub/openautolink
- **[S38]** Kia ccNC discussion and hardware identification (secondary): https://en.namu.wiki/w/ccNC ; `TheGamingGallifreyan` ccNC progress post: https://www.reddit.com/r/KiaEV6/comments/1tvcnz3/progress_update_on_my_ccnc_head_unit_hack/
- **[S39]** TechInsights, "Deep Dive Teardown of the Denso Subaru DNNS091 CCU 86201AN69A Automotive" (2022 CP1-era CCU; Intel app processor + Renesas MCU): https://www.techinsights.com/blog/deep-dive-teardown-denso-subaru-dnns091-ccu-86201an69a-automotive

---

## 8. Confidence notes

- **High confidence:** Subaru supplier/generation and update-procedure facts (official TSBs); Denso's QNX-hypervisor/Intel-Atom lineage (official Denso releases); CP1.5's Intel/QNX/Linux layering and public QEMU work (detailed first-hand technical article with commands, hashes, and artifacts); Mazda CMU hardware and ZDI vulnerabilities; Hyundai NEMESIS's documented entrypoints; GM gminfo37's platform identity and its explicit "no confirmed root" boundary.
- **Medium confidence:** Denso 2022+ Toyota CCU being a QNX+Yocto x86-64 hypervisor platform (strong secondary analysis of an official source archive, not independently downloaded here); CP1.5's exact Intel SKU (article says Apollo Lake; official Denso release says A3900 series; could be a family, not an exact part); VW ICAS3 SoC variants (researcher reports differ by build); Volvo Sensus OS (public claims conflict).
- **Lower confidence / claims only:** Kia ccNC root beyond the author's reports; Uconnect 5 R1High root; Volvo AAOS vulnerability; "CMU160" as a distinct platform (not documented in the sources reviewed); Ford SYNC 4 CPU (secondary claim).
- **Not claimed:** that CP1.5 is rootable, that any adjacent exploit works on CP1.5, that Subaru's QNX/Linux guest trusts the same files as Mazda/Hyundai/VW, or that a bench unit will boot/update without DCM/vehicle signals.
- **Research limits:** GitHub star counts and dates are point-in-time snapshots (2026-12-18); several 2026 projects are days or weeks old and may change rapidly. No private forums, paid communities, Discord content, or vehicle experiments were used.
