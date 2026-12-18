# Project Granola Missile

## 2024 Subaru Crosstrek 11.6-inch STARLINK platform investigation

**Date:** 2026-12-18  
**Status:** Public-source research. No hardware purchased. No vehicle modified.  
**Vehicle:** 2024 Subaru Crosstrek Sport, USDM, VIN 4S4GUHF65R3766522, 2.5 L CVT, 11.6-inch STARLINK Multimedia Plus.

**Method:** ten parallel public-source research agents plus parent verification. Primary sources were preferred: Subaru TSBs, owner manuals, FCC filings, parts catalogs, GitHub repositories, and the independent QEMU analysis. No hardware was purchased and no vehicle was accessed.

---

## 0. Bottom line

The car has a **Denso Gen 4.5 / CP1.5** two-box infotainment system: a **Cockpit Control Unit (CCU)** and a separate **11.6-inch Center Information Display (CID)** that also contains the climate controls. It is not the base dual-7-inch unit, not a Harman unit, and not a Panasonic unit. The exact factory part numbers for this Sport trim are **86422FN64A** for the CCU chassis and **86412FN450** for the 11.6-inch display assembly. [4][35] The CID-to-CCU cord is **86458FN530** or **86458FN53A**, and the display was later superseded by **86412FN451**. [47][59] The owner manual lists FCC IDs **HYQDNNS122** and **HYQDNNS127**. [37] The 5 GHz Wi-Fi capability needed for wireless CarPlay points to **DNNS122**, and a 2024 Crosstrek owner reports that model on the unit. [38][39][88] The label should still be checked on the actual unit.

The platform is a **QNX Hypervisor / QNX Neutrino host running a Linux guest**, not a bare Android head unit. The public 2024 CP1.5 update package analyzed by an independent researcher contains a **Linux 4.9.52** guest, an **ADIT embedded Linux / Genivi6** root filesystem, QNX6 filesystems, an Intel Apollo Lake boot path, and a CarPlay service that talks to an MFi authentication chip. Denso's earlier Harmony Core design, first shipped in Subaru vehicles in 2020, used the same QNX Hypervisor idea. [9][40] Subaru's 2020 STARLINK system also used Automotive Grade Linux open-source components. [50][51]

There is **no public root, jailbreak, or car-validated custom firmware for CP1.5** as of December 2026. The only public CP1.5 work with reproducible artifacts is an **offline QEMU/KVM rehosting lab** published in October 2026. It boots the factory Linux kernel and root filesystem, runs the CarPlay service, and extends to QNX and nested Linux. That is a research platform, not a vehicle exploit. [9][10][41]

The official update path is **dealer-gated**. For 2024 Crosstrek, Subaru's service bulletin requires **SSM5-R, a DST-i or DST-010 interface, and a USB drive** to reach the software update menu; direct USB update is explicitly "not applicable" for this model. [5][6] SSM5-R uses a J2534 interface, a Windows laptop, the Cloud Connector, and a Subaru dealer login. [30][44][45] FOTA goes through the DCM and requires a STARLINK Safety Plus subscription. [7] The public 4.67 GB update package is useful for offline analysis, but it does not by itself give a flashing path. [9]

The most important new finding is that **Denso publishes source-code archives for the Subaru Multimedia unit**. The Denso OSS page lists `Source-Code_CCU_2023.zip` and a matching license archive for "2023 Model or later," plus 2020, 2021, 2022, and a split 2026 release. The page is public and requires no login. Direct downloads from this network returned HTTP 403 from Akamai, so the contents were not inspected. The 2024 Crosstrek owner manual also contains the written source-code offer. This is the highest-value lead in the project and should be pursued before buying hardware. [37][58]

The most valuable near-term work is therefore **software-only and reversible**: obtain and inspect the Denso source archive, build the QEMU lab, verify the public package hash, boot the Linux guest, map services and update logic, and diff firmware versions. Buy a salvage display and CCU only when hardware validation is needed. Do not touch the car's unit until a bench unit can be booted, dumped, modified, and restored reliably.

---

## 1. What the vehicle actually has

### 1.1 Vehicle and trim

The VIN decodes as a 2024 Subaru Crosstrek Sport, 2.5 L four-cylinder, 182 hp, CVT, AWD, built in Lafayette, Indiana. [3] The window sticker confirms the model code **Crosstrek Sport / RRD**, the **11.6-inch Multimedia Plus** system, **6 speakers**, and no Harman Kardon premium audio. [1] The 2024 brochure lists the Sport as including the 11.6-inch Multimedia Plus with **wireless Apple CarPlay and Android Auto**, **4G LTE Wi-Fi capability**, and **6 speakers**. The Harman Kardon 10-speaker system and the 11.6-inch navigation system are Limited options, not Sport standard equipment. [2]

The car does **not** have built-in navigation. The "MID" grade is the 11.6-inch audio system without navigation; "HIGH" is the 11.6-inch audio and navigation system. [4][49] That matters for firmware selection: the public package used by the QEMU researcher is a navigation package, and the MID group inside it must be selected deliberately.

The Sport also has HD Radio, SiriusXM, NFC pairing, a Qi wireless charger, USB-A and USB-C front ports, a rear-vision camera, and the All-Weather Package's windshield wiper de-icer. Heated seats are physical switches. [2][46][56]

### 1.2 Exact head-unit part numbers

Subaru's 2024 audio/navigation exchange bulletin lists these Denso parts for Crosstrek: [4]

| Component | Applicability | Denso part |
|---|---|---|
| 11.6-inch Multimedia Plus display assembly | Premium, Sport, Limited (RRB-13/14, RRD-21/22, RRF-31/32) | **86412FN450** |
| Cockpit Control Unit assembly (chassis) | Sport and Limited (RRD-21/22, RRF-31/32) | **86422FN64A** |
| 11.6-inch Multimedia Navigation display assembly | Limited with navigation (RRF-33) | 86412FN45A |
| Cockpit Control Unit assembly (chassis) | Limited with navigation (RRF-33) | 86422FN67A |
| Dual 7-inch display assembly | Base (RRA-03) | 86412FN410 |
| Cockpit Control Unit assembly (chassis) | Base (RRA-03) | 86422FN620 |
| Cockpit Control Unit assembly (chassis) | Premium (RRB-13/14) | 86422FN640 |

A later design-change bulletin supersedes the 11.6-inch panel assembly with **86412FN451** for 24MY Impreza/Crosstrek/WRX, effective from Crosstrek VIN **RH342694**, to address knob illumination and touch-alignment issues. A separate cord bulletin covers **86458FN530** (Japan production) and **86458FN53A** (Indiana production), with a longer redesign to fix screen flicker. Whether this specific car was built before or after those changes should be confirmed from the unit label or parts catalog. [47][59]

The factory parts catalog describes 86422FN64A as "11.6 display, without premium. Crosstrek. Limited. Sport. Wilderness." and lists a new price of about **$1,459** at a discount from a **$2,190.73** MSRP. [35] The supplier is Denso Corporation; Denso Ten appears in the service literature as the exchange/service partner, not as the FCC grantee. [4][38] The display is a separate part; buying only the "screen" or only the "radio" is not a complete research unit.

### 1.3 FCC IDs and radio configuration

The 2024 Crosstrek STARLINK owner manual prints two FCC IDs for the audio system: **HYQDNNS122** and **HYQDNNS127**. [37] Both are Denso "Cockpit Control Unit" filings. **DNNS122** covers Bluetooth, 2.4 GHz Wi-Fi, 5 GHz Wi-Fi, and FM. **DNNS127** covers Bluetooth and FM only. [38][39] Because this car has wireless CarPlay and Android Auto, which need 5 GHz Wi-Fi, the installed unit is most likely **DNNS122**. A 2024 Crosstrek non-navigation owner also reports the unit marked Denso **DNNS122**. Confirm the label before ordering a salvage unit.

The 2024 Crosstrek also has a separate **DCM (Data Communication Module)** for STARLINK Safety and Security and the Wi-Fi hotspot. Subaru's exchange bulletin warns that the DCM must remain with the vehicle and that swapping audio units can sever network communications; SiriusXM ESN is assigned by VIN, so moving audio units between vehicles disrupts SXM service. [4] A separate DCM bulletin is more blunt: the DCM is not to be powered in a vehicle other than the one it was placed in during manufacturing. [73] The DCM is a Continental T23-family unit in the 2024 Crosstrek parts list. [48] For bench work, the DCM is not required for basic head-unit operation, but its absence will remove telematics, remote services, and the FOTA path.

---

## 2. Platform architecture

### 2.1 Two boxes, one screen

The 11.6-inch system is not a single radio. It is a **CCU** plus a **CID**. The CCU contains the Intel application processor, memory, storage, tuners, audio, CAN, and the Linux/QNX software. The CID is the portrait 11.6-inch display assembly with the capacitive touch panel and the physical climate-control buttons and volume knob. The CCU drives the CID over LVDS video plus UART/control lines. [9][20] The CID carries its own PCB and the main and sub Wi-Fi/Bluetooth antennas. [38][55]

The display is **11.6-inch FHD, 1080 x 1920 portrait, capacitive multi-touch**. [12][37] The base trim's dual 7-inch system is a different, lower-resolution, resistive design. [12][49] The CID also carries an NFC controller and a Renesas display MCU/PMIC in the CP1-generation teardown; the 2024 CID is a later part, but the functional block is similar. [55]

FCC internal photos for DNNS122 show a Denso main PCB about **170 mm x 143 mm**, in a cast CCU housing about **178 mm x 149 mm x 70 mm**, weighing **1260 g**. The main PCB carries the Intel application processor, memory, a shielded Bluetooth/Wi-Fi module, and a separate shielded **Clarion EF-3251A** AM/FM tuner module. [38] The Wi-Fi/Bluetooth chip marking is under a shield and is not publicly readable.

### 2.2 Compute and memory

A community transcription of the 2026 Outback service-manual "New Car Information" section lists the Gen 4.5 11.6-inch system as **Intel Apollo Lake, 4 cores, 2.0 GHz, 4 GB RAM, 64 GB storage**. The dual-7-inch system is listed as 1.8 GHz, 3 GB RAM, 16 GB storage. [12] The QEMU researcher independently identifies the CP1.5 platform as Intel x86 / Apollo Lake and finds Apollo Lake boot code and drivers in the firmware. [9] The exact Intel SKU is not public; the 2.0 GHz four-core Apollo Lake automotive part is consistent with the Atom x7/A3950 class. [54] The 4 GB / 64 GB figures come from a secondary service-manual transcription and should be treated as unverified for this specific 2024 unit until checked against a 2024 Crosstrek service manual or a device dump.

The 2026 Outback Gen 5 system moves to a Qualcomm SA8155P, 8 cores, 8 GB RAM, 128 GB storage, and a 12.1-inch 1920x1200 display. [12] That is a different generation and not a retrofit path for this car. The CP1.5 hardware is a 2016-era Apollo Lake design; software optimization can help, but there is a hard performance ceiling.

### 2.3 Software stack

The public 2024 CP1.5 update package analyzed by Sparktour shows this layering: [9]

```
Intel Apollo Lake hardware
└── QNX Hypervisor / QNX Neutrino 7 host
    ├── QNX boot, drivers, some user-space services
    └── qvm
        └── Linux guest
            ├── Linux 4.9.52-i915-gvt_qnx
            ├── ext4 root filesystem
            └── HMI, networking, CarPlay, other application services
```

The Linux guest reports **ADIT embedded Linux Platform / Genivi6**, version **2017.02**. [9] The root filesystem is ext4; the QNX side uses QNX6 filesystems; the update package contains `bzImage`, `Linux_rfs.img`, `QNX_rfs.img`, `hvImage_abl_emmc.img`, `linux.config_*`, and voice data. [9] Denso's 2020 Harmony Core platform used QNX Hypervisor on an Intel Atom A3900, and Subaru's 2020 STARLINK system used Automotive Grade Linux open-source components. [40][50][51] The 2024 ADIT/Genivi6 naming is consistent with that lineage, but it is not an unmodified AGL release.

The HMI is not a simple native Android app. A forum analysis of the update package reports **Adobe AIR** for system graphics/text, shell scripts, and debug symbols left in binaries. [16] Denso's FOSS page provides license information and, importantly, source-code archives. [58] The 2023 CCU license inventory includes **Cinemo SDK**, **SmartDeviceLink**, **HMI product**, **navigation**, **service manager**, **bus proxy**, **audio service**, Qt, WebKit, GStreamer, Wayland/Weston, Mesa, ALSA/PulseAudio, BlueZ, ConnMan, OpenSSL, systemd, glibc, BusyBox, Python, TPM tools, and other third-party libraries. [58] It also shows old components such as BusyBox 1.24.1, OpenSSL 1.0.2l, OpenSSH 7.3p1, glibc 2.24, and GStreamer 1.10.2. Treat the unit as an untrusted network device, not a hardened modern Linux system.

CarPlay is handled by a **`carplayd`** service in the Linux guest. The service talks to an **MFi authentication chip** through `libipod-auth.so` over I2C/GPIO. [9] This is Apple's CarPlay authentication, not the vehicle immobilizer. The QEMU researcher replaced that hardware dependency with a user-space stub to observe the service flow. [9]

### 2.4 Safety boundary

The QNX host handles low-level boot, drivers, some user-space services, and the vehicle bus; the Linux guest runs the HMI and application services. [9][16] That separation is the main safety argument for a conservative mod architecture: keep QNX, the hypervisor, and the vehicle-bus path untouched, and restrict experiments to the Linux guest. It is not a guarantee. The Linux guest still controls climate display, camera display, audio, and much of what the driver sees. A bad Linux image can make the screen unusable or hide safety-related UI. Treat any in-car deployment as a safety review, not a software demo.

The owner manual warns that removing the genuine audio/navigation system can make the combination-meter display, rear-view image and guidelines, vehicle settings, climate control, and clock inoperable. [74] That is the clearest statement of why this unit is not a standalone toy.

### 2.5 What is still unknown

The public record does not establish the exact Intel SKU, RAM and eMMC part numbers, tuner/audio-codec/CAN-transceiver/Wi-Fi-combo ICs, LCD panel vendor, or the exact DCM variant fitted to this VIN. The FCC block diagrams, schematics, and theory-of-operation for DNNS122 are confidential; the internal photos were short-term confidential and were not retrievable in this pass. [38] The exact connector pinout for the CCU-to-CID cable and the DCM connection requires Subaru service information. [42]

There is no evidence that the 2024 Crosstrek 11.6-inch unit shares the Toyota/Lexus 14-inch electronics platform. Toyota's next-generation multimedia system uses Renesas R-Car H3/M3 SoCs, while the Subaru CP1.5 uses Intel Apollo Lake x86 with QNX Hypervisor and a Linux guest. [9][83] The closest supplier-level analog is Denso's 2022+ Toyota Multimedia CCU, which public analysis describes as QNX 7.0 plus a Yocto-built Linux on Intel x86-64. That is suggestive, not proof of shared code, keys, or attack surface. [69][89]

---

## 3. Firmware, updates, and public artifacts

### 3.1 Official version history

Subaru's CP1.5 firmware history is public through TSBs and owner forums. The 2024 Crosstrek MID software versions start around **F71WMM033-681** and progress through **043-781** and **053-880**. [5][13] The 2023-2025 CP1.5 update timeline then moves to **FM1WMM073-980** (RC5, July 2024), **FM1WMM174-880** (RC6, March 2025), and later RC7/RC8 releases. The August 2026 revision lists **XXXXXX205-280** as the latest RC8 version. [6][15]

The exact version in this car is unknown until the owner checks **Settings > General > System Information**. That is a read-only check and should be the first step. [37]

### 3.2 The public 2024 update package

The QEMU researcher starts from a community-shared **June 2024 CP1.5 update directory** linked from the Gen6 firmware page. The directory contains **`FM1WxM073-980.zip`**, which contains **`ALLUPD-NAVI.pkg`**. The article's sample is: [9][11]

- File: `ALLUPD-NAVI.pkg`
- Size: **4,667,449,176 bytes**
- SHA-256: **`c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab`**
- Group version: **`FM1WMM073-980`**

The zip is about **3.76 GB**; the extracted package is about **4.67 GB**. [9] The package is a container with a big-endian index. The public scripts can list groups, extract files, and verify a `HASHLISTEX.DAT` CRC-32 manifest. [9][10] The article uses the NAVI group; the MID group is inside the same package family. For this car, select the MID group and verify the version against the unit's current software before assuming compatibility.

This package is **community-shared**, not an official Subaru download. Its provenance and redistribution terms are not established. Use it offline, verify the hash, keep the original untouched, and do not redistribute it. The article's hash is the only integrity check available unless Subaru publishes an official checksum.

### 3.3 How official updates actually work

For 2023-2025 Outback/Legacy and Ascent, the 11.6-inch unit can be updated by USB through the Dealership Mode menu. For **2024 Crosstrek/Impreza and WRX**, the TSB says direct USB update is **not applicable** and requires **SSM5-R** to access the Software Update setting. SSM5-R uses a **DST-i or DST-010** J2534 interface, a Windows laptop, the Cloud Connector, and a Subaru dealer login. [30][44][45]

The owner manual is consistent: "Please ask your dealer to update the system software" and, for 11.6-inch systems with a DCM, "You may also update the system software via DCM." [37] FOTA is a DCM download plus an in-vehicle install, and it requires a valid STARLINK Safety Plus subscription. [7] It is not a path to custom firmware.

The SSM5 route is expensive for an individual: a 12-month SSM subscription is about **$3,500 to $3,700**, and a DST-010 interface is about **$1,620 to $2,095**. [44][45] That is not a sensible first purchase for bench research. It is also cloud-connected and dealer-authenticated, so it does not give an offline flashing primitive.

### 3.4 What the public package enables

The package is a full replacement for one of the unit's storage partitions, not a small patch. [16] That makes it useful for:

- Booting the factory Linux guest in QEMU and inspecting services, scripts, libraries, and startup order.
- Booting the QNX host image and observing `qvm` and the nested Linux guest.
- Diffing RC5 against later RC6/RC7/RC8 packages to see what Subaru changed.
- Locating configuration files for UI layout, climate display, camera, audio, and vehicle data.
- Building a test harness for service-level experiments without touching a car.

It does **not** by itself provide:

- A way to flash the car's unit.
- A signature bypass or root exploit.
- A way to run modified code on the vehicle's QNX host.
- A complete graphics/audio/CAN bench. The published lab is headless and focuses on Linux user-space services and QNX boot. [9]

### 3.5 Source code and FOSS

Denso's **SUBARU Open Source Software Website** is public and lists source-code archives for "SUBARU Multimedia (2026 Model or later)", "(2023 Model or later)", "(2022 Model or later)", "(2021 Model or later)", and "(2020 Model or later)". The 2023+ entry includes `License-Information_CCU_2023.zip` and `Source-Code_CCU_2023.zip`. The 2026 entry is split into four source 7z parts plus a license archive and extraction instructions. [58]

The 2024 Crosstrek owner manual contains the required written offer: "This product contains Free/Open Source Software (FOSS). The license information and/or the source code of such FOSS can be found at the following URL." [37] That is a meaningful legal and technical opening. The source archive likely contains the open-source components only, not Denso's proprietary HMI or QNX code, but its exact contents were not verified because direct downloads from this network returned HTTP 403 from Akamai. The license archive was retrieved through an archive copy and inspected; it lists the package inventory and license texts. [58]

There is no evidence of a public Git repository or a complete proprietary source tree. The practical route is still binary analysis and rehosting, but the source archive may provide exact versions of GPL/LGPL components, build configuration, and patch history. That is worth pursuing before any hardware purchase.

### 3.6 Signing and integrity

The only official statements found are that the USB procedure performs a "USB authentication check" and can fail with a "USB verification failure due to data mismatch," and that RC7 release notes say "Security for update have been strengthened." [6] The public package's `HASHLISTEX.DAT` is a CRC-32 integrity manifest, not a cryptographic signature. [9][10] No public source describes the signature algorithm, key storage, certificate chain, or secure-boot policy. The fact that the community package is unencrypted and parseable does not prove that production acceptance is unauthenticated. Treat the update trust boundary as unknown until tested on a bench unit.

---

## 4. What the community has demonstrated

### 4.1 Subaru-specific work

The well-known Subaru head-unit jailbreak is **CVE-2018-18203**, a signature-check bug in the update mechanism of **Harman Gen 3** units in 2017-2019 Subaru vehicles. It gave persistent root code execution. [17] It does **not** apply to the 2024 Denso CP1.5 unit. The supplier, OS, and update mechanism are different.

For CP1.5, the public work is much thinner. The strongest artifact is the **Sparktour QEMU/KVM lab**: it extracts the factory Linux kernel and rootfs from the 2024 update package, boots them under QEMU, starts `carplayd`, gets an RTSP 200 response, then builds a trimmed QNX host image and boots nested Linux. [9][10] The author also says they exported their own head unit's kernel, file archive, and raw block device image, but the method for that export is not publicly documented in the article. [9]

Community forums show firmware version tracking and update-file sharing. [13][15] They also show hidden Dealership/Factory Mode access on 2023 units. [18][19] Complaints about lag and CarPlay/Android Auto bugs are common. [29] They do **not** show a public root, a custom firmware image running on a car, or a validated flashing method for 2024 Crosstrek. A 2025 Reddit thread asking about jailbreaking 2024+ models got no working method; one reply correctly noted that the unit is a "cockpit control unit," not a conventional infotainment screen. [41]

The older **Harman Gen 2/Gen 3** work is more mature: CVE-2018-18203, the `sgayou/subaru-starlink-research` write-up, and `ardabada/subaru-starlink` Gen2 app patching. [17] None of that is demonstrated on CP1.5. The package format, QNX image layout, and update trust are different.

### 4.2 Adjacent platforms: what is possible when there is an entry point

Two 2026 projects are useful proof of what enthusiasts can accomplish with AI agents when a platform has an entry point.

**BMW NBT Evo ID6: iDriveDeck.** This project installs custom full-screen apps under "My Vehicle" on BMW NBT Evo ID6 and EntryNav2 head units. It supports boost gauges, shift lights, warm-up displays, launch timing, engine fault codes, hybrid battery data, and tuning-menu controls. The installer connects over wired ENET; EntryNav2 uses the head unit's IP and existing SSH password. The repository has about **790 stars** and a macOS/Windows installer. [23] It is a real, user-facing customization ecosystem, but it depends on an existing diagnostic/SSH path and a different QNX-based BMW platform. It is not a Subaru exploit.

**Hyundai/Kia Gen5W: SCOURGE.** This project roots Linux-based Gen5W head units, builds custom firmware, and installs app packages. It uses a semi-tethered initial root with a Raspberry Pi USB gadget, a TOCTOU update delivery, and a patched updater that bypasses signature checks. The author reports validation on a 2022 Ioniq 5 and a normal-USB custom firmware update confirmed on the car. [24] It is a strong example of AI-agent-driven firmware work, but it depends on a specific updater flaw and a specific firmware version. It does not transfer to Subaru.

Other adjacent work includes Mazda CMU150 update-path command injection, Hyundai Gen5/Gen5W Android root, Honda 10th-gen Civic root, Nissan Bosch LCN2kai root, VW MIB2 toolboxes, Ford SYNC 3 jailbreak and QEMU emulator, and GM Info 3.7 research. [70][71][68] The common pattern is that successful projects have either a debug/network entry point, a signed-update weakness, or a large existing community with a known exploit. CP1.5 currently has none of those in public.

The closest architectural analogs are:

- **Denso 2022+ Toyota Multimedia CCU:** QNX 7.0 plus Yocto-built Linux on Intel x86-64, same supplier, likely hypervisor. No public root. [69]
- **GM Info 3.7 (gminfo37):** Intel Apollo Lake plus GHS INTEGRITY hypervisor and Android 12 AAOS. Deep research corpus, no confirmed root or guest escape. [68]
- **Mazda CMU150:** proven update-path command injection and community installers, but NXP i.MX6 ARM Linux, not x86 QNX. [70]
- **Hyundai Gen5W:** proven root and custom firmware, but Android/Linux on Telechips, not x86 QNX. [24]

The methods transfer: update-container archaeology, parse-before-verify analysis, companion-MCU boundary analysis, emulation/rehosting, and reversible patch installers. The exploits do not.

### 4.3 What the Subaru community has not shown

No public evidence was found for:

- A CP1.5 root or jailbreak.
- A custom CP1.5 firmware image booting on a car.
- A public CP1.5 eMMC dump or full flash procedure.
- A working CarPlay/Android Auto UI modification on CP1.5.
- A CAN-based vehicle-data app on CP1.5.
- A way to bypass the 2024 Crosstrek SSM5 requirement.

These are genuine gaps, not just missing search results. The 2024+ Crosstrek is recent, the unit is tightly integrated with climate and vehicle settings, and the official update path is dealer-gated. That combination suppresses hobbyist progress.

---

## 5. AI-assisted reverse engineering: what is demonstrated and what is not

### 5.1 Demonstrated capability

The strongest public example is **Bishop Fox's SonicWall firmware decryption experiment**. Claude Code, running Sonnet 4.5 with Binary Ninja MCP, was given an encrypted SonicWall firmware image and a decrypted root filesystem from another version. With light supervision, it traced the encryption to a HashiCorp Vault instance, reconstructed the Vault master key from Shamir shares, recovered an RSA private key, and decrypted the image. Bishop Fox is explicit that this was a **reproduction of a known solution**, not original discovery, and that the human supplied one key strategic pivot. [25]

The **EEVblog 121GW** project is another data point. Claude Code reconstructed a small STM32 multimeter firmware into C, including the bootloader and meter application, with an emulator harness comparing original and rebuilt behavior. The result runs on hardware, including Bluetooth. [27][33][34] This is a much smaller codebase than CP1.5, with a single MCU and a clear test oracle.

The **BMW iDriveDeck** and **Hyundai SCOURGE** projects show AI agents being used to port apps, write installers, and build firmware for real head units. [23][24] The **Reversed With AI** index lists 174 projects that report using Claude Code, and a growing set of Ghidra/IDA/Binary Ninja MCP tools. [26] Agent-oriented firmware skill packs also exist. [28]

The 2026 benchmarks are more sober than the demos. SRE-Bench reports that the best public model fully solved about **31.5%** of its realistic tasks, while Claude-Fable-5.1 solved **26.9%**. WiREBench reports Claude Code/Opus 4.7 at **53.6%** overall on black-box application reverse engineering. [64][65] NDSS BAR's CTF study found Claude Code solved **63%** with a decompiler and **71%** without one, while identifying training bias, over-trust, context limits, and plan persistence as recurring failures. [91] FirmAgent reported **182 firmware vulnerabilities at 91% precision** across 14 images, but only as a hybrid fuzzing/LLM pipeline, not a turnkey head-unit tool. [92] The practical reading is that agents are useful assistants with bounded reliability, not autonomous reverse engineers.

### 5.2 What AI does well here

For Project Granola Missile, an agent is useful for:

- Writing and debugging parsers for the `ALLUPD` container and `HASHLISTEX.DAT`.
- Writing QEMU launch scripts, serial automation, and snapshot management.
- Summarizing decompiled functions and cross-references in Ghidra.
- Diffing root filesystems and configuration files across firmware versions.
- Generating test harnesses and service probes.
- Turning crash logs and core dumps into hypotheses.
- Drafting documentation and reproducible lab notebooks.

These are high-leverage tasks with fast verification. The agent can work in a sandbox with the firmware images and tools, and a human can check each result.

### 5.3 What AI does not do

The public evidence does not support the idea that an agent can autonomously discover a new CP1.5 exploit, understand a QNX hypervisor boundary, or produce a safe in-car firmware patch without human direction. Bishop Fox's own conclusion is "senior-level skill, junior-level autonomy": the model has knowledge but needs supervision on judgment and verification. [25] The EEVblog result depended on an emulator oracle and human hardware testing. [34] The BMW and Hyundai projects depended on an existing entry point and a known update mechanism. [23][24]

The most credible automotive AI use case is **bounded signal decoding with an oracle**. CSS Electronics publishes an MIT-licensed Claude Code skill that decodes proprietary CAN signals into DBC files by correlating a trace with a reference signal such as OBD speed or RPM. The method is reproducible and independently checkable. [66] That is a better fit for an agent than "understand the whole head unit."

For this project, the agent should be treated as a fast research assistant and code generator, not as an autonomous firmware engineer. Every patch needs a test, and every test needs a rollback.

---

## 6. Salvage head unit: what to buy and how to bench it

### 6.1 What to buy

Buy a **complete matching three-piece assembly**:

- **CCU:** 86422FN64A (or the service/superseded equivalent). Look for the Denso label and the FCC ID. [4][35]
- **CID:** 86412FN450, or 86412FN451 if the unit is a later design-change part. [4][47]
- **CID-to-CCU cord:** 86458FN530 or 86458FN53A. [59]
- Ideally, the **mating harness pigtails** or a salvage cut harness with the 38-pin, 10-pin, and 6-pin connectors. [42]

Avoid:

- A "screen only" listing with no CCU.
- A dual-7-inch base unit.
- A navigation unit unless you specifically want the HIGH variant; it is a different part and may not match the MID software.
- A unit with a smashed display, missing knobs, or water damage.
- A unit from a vehicle with Harman Kardon unless you understand the amplifier differences.

The 2024 Crosstrek uses the **38-pin radio connector** for camera, steering-wheel controls, CAN, microphone, USB, and AUX. Power and speakers are on separate **10-pin and 6-pin** connectors. [42] The 38-pin pinout is shared across 2020-2026 Subaru models, but Harman Kardon vehicles are wired differently at the amplifier. [42]

### 6.2 Market reality

Observed used prices on 2026-12-18:

- Non-navigation CID **86412FN450**: median **$220.00** (n=7, range $137.50 to $284.99). [84]
- Revised CID **86412FN451**: median **$239.50** (n=24, with a long tail inflated by navigation and complete assemblies). [85]
- Sport CCU **86422FN64A**: median **$109.65** (n=6, range $60.00 to $167.50). [86][87]

A realistic matching bench set (CID + CCU + cord) lands roughly **$300 to $600 used** from observed listings, if you buy both pieces and find the cord. New OEM is about **$1,459** for the CCU at a discount from a **$2,190.73** MSRP. [35] Sold data is sparse; eBay's sold filter could not be retrieved, leaving one observed ended listing at **$261.45** for a 86422FN640. Treat the medians as active-ask medians, not transaction prices.

The exact price and availability should be rechecked at purchase time. This report did not purchase or contact sellers.

### 6.3 Bench power and wiring

A safe bench setup needs:

- A **12 V to 13.5 V DC power supply** with current limiting, fused, capable of at least **10 A** and preferably **20 A** for boot peaks. The 2024 Crosstrek fuse chart lists a **15 A AUDIO NAVI** fuse and a **7.5 A AUDIO ACC** fuse, so size the supply and fuse accordingly. [42][63]
- The **10-pin connector**: battery on pins 4 and 9, ignition on pin 3, ground on pin 7, antenna power on pin 8, illumination on pin 10. [42]
- The **6-pin connector** for rear speakers and illumination ground. [42]
- The **38-pin connector** for CAN bus 1 on pins 30/31, CAN bus 2 on pins 14/15, reverse on pin 8, camera on pins 26-29, microphone on pins 17-22, USB on pins 4/6. [42]
- A **120 ohm CAN termination** and a USB-CAN adapter for bus simulation.
- A **logic analyzer** for UART and control lines; an oscilloscope is optional but useful.

The AutoHarnessHouse **AHH-7587** 38-pin jumper is about **$34** and gives a safe tap point without cutting the factory harness. [42] The 10-pin/6-pin power and speaker adapters are separate.

A conservative power-up sequence is: set the supply to **12.6 V** with a **2 A current limit**, verify polarity, apply +B, wait 1 to 2 seconds, then apply IGN. Raise the current limit only after confirming there is no short. Do not start at the full 20 A limit. [61]

### 6.4 Standalone behavior and limitations

Expect the unit to boot without the DCM, but telematics, remote services, and FOTA will be unavailable. The DCM must remain with the vehicle in normal service and should not be powered in another vehicle. [4][73] SiriusXM will not work normally because the ESN is VIN-bound. [4] Some vehicle settings, climate functions, and camera features may require CAN messages from the body/VDC/meter modules; the exact standalone behavior is not publicly documented. A CAN simulator or a donor vehicle network will be needed for full-function testing.

The front speaker signals may pass through the telematics module in some Subaru models; the 38-pin adapter documentation notes this. [42] For bench audio, use the rear speaker outputs or a load, and do not assume the front channels are direct.

There is **no public evidence that the 2024 Crosstrek CCU is immobilizer-bound or component-locked**. The reviewed documents do not identify the CCU as an immobilizer part. The documented dependencies are configuration, DCM, SXM, and the MFi chip for CarPlay. [4][9][73] Sellers often say the unit "may require programming" for full in-car function, but a bench power-up and screen/touch test should not require VIN coding. [4]

### 6.5 Debug and recovery

The public record does not identify a confirmed UART/JTAG header or a public eMMC dump procedure for the 2024 CP1.5 CCU. The QEMU researcher says they exported their own unit's raw block device, but the method is not documented. [9] The practical recovery plan is:

1. **Visual inspection** for test pads, unpopulated headers, and eMMC/NAND packages.
2. **UART hunt** on suspect test pads during boot, using a 1.8 V/3.3 V-safe serial adapter. Try 115200 8N1 first. [61]
3. **eMMC dump** with an ISP adapter or removed chip, only after practicing on a donor board.
4. **SPI flash dump** if an 8-pin boot flash is present; read twice and compare.
5. **Full backup** of the boot partitions and rootfs before any write.
6. **Restore test** on the same unit before modifying anything.

Do not assume the official USB update path is a recovery path. For 2024 Crosstrek it requires SSM5-R and a dealer cloud session. [5][44][45] A modified unit may not be recoverable through that path. Subaru's own bulletin warns that missing or mismatched update files can cause a "NON-RECOVERABLE FAILURE OF THE COCKPIT CONTROL MODULE (CCU) REQUIRING CCU REPLACEMENT." [90] J-Link/SWD is not applicable to the Apollo Lake x86 host; do not buy one for this unit. [9][61]

### 6.6 Bench bill of materials

| Item | Purpose | Typical cost |
|---|---|---|
| Salvage CCU + CID + cord | Research target | $300-$600 used |
| 38-pin jumper AHH-7587 | CAN, camera, SWC, mic, USB tap | $34 |
| 10-pin/6-pin power and speaker adapters | Power, ground, speakers | $30-$100 |
| Bench PSU 13.8 V, 20 A, current limit | Safe power | $150-$350 |
| USB-CAN adapter (CANable 2.0 or PCAN-USB) | CAN simulation/logging | $60-$350 |
| Logic analyzer (8-16 channel) | UART/control decode | $20-$500 |
| Serial adapter (1.8/3.3 V safe) | UART console | $10-$30 |
| Multimeter | Continuity, voltage | $30-$100 |
| Oscilloscope (optional) | Signal integrity | $300-$700 |
| eMMC reader / BGA adapter (later) | Dump/restore | $150-$1,200 |
| Hot-air rework (later) | eMMC removal | $150-$450 |
| Fuses, wiring, connectors, enclosure | Safety | $20-$100 |

A minimal read-only bench can be done for roughly **$300 to $700** plus the salvage unit. A full dump/recovery bench is roughly **$1,200 to $2,800** excluding spare CCU/CID. [61]

---

## 7. Opportunities

The table below ranks ideas by feasibility on this platform. "Feasibility" assumes the QEMU lab works and a salvage unit is available. "Risk" is vehicle safety and warranty risk, not research difficulty.

| Opportunity | What it changes | Feasibility | Risk | Reversibility | Notes |
|---|---|---|---|---|---|
| Latest official firmware | Bug fixes, CarPlay/AA stability, lag improvements | High | Low | Low | Dealer/FOTA only. Fixes many known issues. [6][7] |
| Native UI shortcuts/widgets/profiles | Four shortcut pages, favorite widgets, driver profiles | High | Low | High | No modification needed. [37][81] |
| Climate/de-icer customization | Custom climate button, continuous de-icer | High | Low | High | No modification needed. [37] |
| Diagnostics Recorder | Local 14/28-day event log export | High | Low | High | Dealer Mode; official workflow. [80] |
| Phone-based offline navigation | Offline maps via CarPlay/Android Auto | High | Low | High | Sport has no built-in nav. [2][37] |
| QEMU rehosting lab | Offline analysis of Linux/QNX services | High | None | High | Public scripts and package. [9][10] |
| Denso source archive | Exact OSS component source | High | None | High | Public link; download blocked from this network. [58] |
| Firmware version diffing | Map changes across RC5-RC8 | High | None | High | Pure offline analysis. |
| Service and startup optimization | Faster boot, less background work | Medium | Low on bench | Medium | Needs root/custom image; not demonstrated. |
| UI/launcher replacement | Custom home screen, themes | Medium | Medium | Medium | Linux guest only; keep QNX untouched. |
| Persistent AVH button | Always-visible Auto Vehicle Hold control | Medium | Medium | Medium | Outback has it; Crosstrek may not. Safety-adjacent. [13] |
| Audio DSP/EQ | Better sound from 6 speakers | Medium | Low | High | External DSP is safer than firmware audio routing. |
| OBD live data/CVT temp | Gauges and logging via phone | Medium | Low | High | Use OBD-II, not head-unit CAN writes. [82] |
| Camera integration | Front/side camera, dashcam recording | Low-Medium | Medium | Medium | Analog camera input; no public app. |
| Vehicle data display | Oil/transmission temps, TPMS, gauges | Low-Medium | Medium | Medium | Use OBD-II logger first; head-unit CAN app is advanced. |
| Offline navigation retrofit | Built-in maps without phone | Low | Medium | Medium | MID lacks nav hardware; use CarPlay/AA. |
| Custom firmware on car | Full control | Low | High | Low | No public root/flashing path. |
| QNX/hypervisor modification | Vehicle-bus integration | Very low | Very high | Very low | Do not pursue. |
| Safety/brake/immobilizer changes | Any | None | Critical | None | Out of scope. |

### 7.1 The best first project: a reproducible virtual head unit

The highest-value original work is not a UI hack. It is a **reproducible, versioned virtual head unit** built from public firmware, with:

- Verified package hashes.
- A scripted QEMU boot for the Linux guest.
- A scripted QNX/nested boot for the full stack.
- Service probes for `carplayd`, RTSP, and other listeners.
- Snapshot and rollback for every experiment.
- A diff corpus across RC5, RC6, RC7, and RC8.

This gives the project a foundation that is offline, reversible, and useful for any future modification. It also produces artifacts that other researchers can reproduce. The Sparktour article and scripts are the starting point. [9][10]

### 7.2 Performance optimization

The hardware is a 4-core Apollo Lake with 4 GB RAM and 64 GB storage. [12] The UI is reportedly built with Adobe AIR and shell scripts, with debug symbols left in binaries. [16] That suggests real software overhead, but it does not prove a safe optimization path. The realistic work is:

- Measure boot time and service startup in QEMU.
- Identify unused services and telemetry/logging that can be disabled.
- Reduce animation and rendering overhead in the HMI.
- Replace Adobe AIR with a lighter renderer, if the graphics stack can be brought up in QEMU.

The last item is a large project. The first three are measurable and reversible on a bench image. Do not promise a specific speedup without measurement.

### 7.3 Interface and features

The factory system already supports wireless CarPlay/Android Auto, a customizable home screen with up to four pages, favorite widgets, driver profiles, climate controls, vehicle settings, and a rear camera. [2][37][81] The most plausible customizations are:

- A custom home screen with shortcuts to frequently used functions.
- A persistent climate/AVH control strip, if the underlying service exposes it.
- A custom theme or layout for the 11.6-inch portrait display.
- A local status page for vehicle data, fed by a read-only CAN or OBD source.
- A bench-only "developer dashboard" showing service health, logs, and version info.

The least plausible are built-in navigation on the MID, a full dashcam app, or a 360-degree camera system. Those require hardware, camera inputs, and safety validation that the public record does not support.

### 7.4 Non-obvious ideas

- **Use the built-in Diagnostics Recorder before writing any code.** Dealership Mode includes a recorder that captures about 14 days of head-unit event data, or 28 days with the latest software, and exports to a USB drive. It is an official local black box for intermittent CarPlay drops, reboots, black screens, and audio failures. [80]
- **Use the built-in widgets.** The top information bar supports favorite widgets such as engine coolant temperature, engine oil temperature, average vehicle speed, accelerator opening ratio, and vehicle posture. The car already has useful gauges without any modification. [81]
- **Use the head unit as a lab instrument, not a daily driver.** Keep the car's unit stock and use the salvage unit for all experiments. This preserves the vehicle and gives you a permanent test platform.
- **Build a CAN replay bench.** Capture a benign set of CAN messages from a donor vehicle or a simulator, replay them into the bench unit, and observe which functions appear. This is safer than probing the car.
- **Create a firmware "museum."** Keep every official update package, hash, and diff. Subaru's update history is public but scattered; a clean corpus is valuable.
- **Use the QEMU lab for security research.** The old OpenSSL/OpenSSH/BusyBox components and the `carplayd` service are interesting offline targets. Report findings responsibly; do not publish an in-car exploit.
- **Pair the head unit with an external OBD-II logger.** A Raspberry Pi or phone can log oil/transmission temps, TPMS, and trip data without touching the head unit. This delivers most of the "vehicle data" value at much lower risk.
- **Use an external DSP/amp for audio.** The 6-speaker Sport system has no Harman amp. A vehicle-specific harness and a DSP can improve sound without modifying firmware. [2][42]

### 7.5 What not to touch

- Airbags/SRS, seatbelt pretensioners, occupancy sensors, and safety chimes.
- Steering, braking, stability control, X-MODE logic, and throttle mapping.
- Immobilizer/keyless access and the DCM's SOS path.
- Rear-vision camera and its guidelines. FMVSS 111 requires a rearview image within 2.0 seconds of the start of a backing event. [75]
- Motion lockouts and "video in motion." Removing a lockout can violate state law and creates a distraction hazard.
- OBD/CAN writes and unauthorized bus devices. Read-only logging is the defensible use.

---

## 8. Limitations and risks

### 8.1 Technical

- No public root, jailbreak, or flashing path for CP1.5.
- Official 2024 Crosstrek update path requires SSM5-R, DST-i/DST-010, dealer credentials, and internet. [5][44][45]
- Public package is RC5, not the latest RC8; exact car build is unknown. [6][9]
- Denso source archive is public but was not downloadable from this network; contents unverified. [58]
- QEMU lab is headless; graphics, audio, and CAN are not yet connected. [9]
- Current host is an Apple M5 Pro (arm64). QEMU can run x86-64 with TCG, but full nested QNX/qvm needs an x86-64 host with KVM for practical speed. [9]
- The unit has old software components and a large attack surface; do not connect a bench unit to the internet or a cellular antenna. [58]
- The DCM, SXM, and vehicle CAN dependencies mean a bench unit will not behave exactly like an in-car unit. [4][42]

### 8.2 Legal, warranty, and safety

- **DMCA:** 37 C.F.R. § 201.40(b)(13) permits circumvention that is a necessary step for "diagnosis, repair, or lawful modification of a vehicle ... function," subject to limits. It excludes programs accessed through a separate subscription service and is expressly not a safe harbor from DOT or EPA regulations. The consumer-device exemption at (b)(15) covers repair/maintenance but not modification; security research is at (b)(18). [72]
- **Anti-trafficking:** the exemption relaxes the act of circumvention, not the manufacture or distribution of circumvention tools or modified firmware. Publishing a patched image, bypass tool, or keys can create liability even if your own bench work is exempt. [72]
- **Standalone component gray zone:** the vehicle exemption speaks of programs "contained in and control the functioning of a lawfully acquired motorized land vehicle." A detached salvage head unit is not itself a vehicle. For repair or security research, (b)(15) or (b)(18) may be a better fit; for modification, (b)(13) is reasonable but not airtight. [72]
- **2027:** the 2024 exemptions remain in force through October 2027. The Copyright Office's tenth triennial proceeding is underway and the Register has signaled renewal of the vehicle, vehicle-data, consumer-device-repair, and security-research classes. Revisit the rule before October 2027. [72]
- **Warranty:** Subaru's 2024 warranty excludes malfunctions "due to" unauthorized alterations or non-approved parts. [76] Magnuson-Moss bars a blanket "void if you use third-party parts" rule, but does not require Subaru to pay for damage actually caused by a modification. Keep the stock unit, use plug-and-play adapters, and document everything.
- **Safety:** the owner manual warns that removing the genuine audio/navigation system can disable the combination-meter display, rear-view image and guidelines, vehicle settings, climate control, and clock. [74] FMVSS 111 requires a rearview image within 2.0 seconds of the start of a backing event. [75] Do not modify airbags, steering, braking, immobilizer, safety chimes, rear-camera latency, defrost/defog, or any FMVSS-related function.
- **DCM:** do not power a donor DCM in another vehicle. Subaru's DCM bulletin is explicit that the DCM is not to be powered in a vehicle other than the one it was placed in during manufacturing. [73]
- **Salvage sourcing:** lawful acquisition is a condition of the DMCA exemptions. A stolen or untraceable unit gets no exemption and creates receiving-stolen-property exposure. Check NICB and NMVTIS, keep a bill of sale, and do not buy a unit with a removed serial or cut harness. [72]
- **Privacy:** the head unit stores navigation trips, phone profiles, CarPlay/Android Auto data, and driver profiles. A salvage unit may contain the prior owner's data. Factory-reset it before connecting to Wi-Fi, a phone, or a cellular/DCM path. [74]
- **Insurance:** standard auto policies may have limited coverage for aftermarket equipment; a custom parts/equipment endorsement may be needed. Disclose material modifications to the insurer. This is not legal advice; get jurisdiction-specific counsel before installing a modified unit in the car.
- **Disclosure:** Subaru operates a vulnerability disclosure program through IssueHunt, publicly listed and described as covering Subaru web properties and vehicles. Report privately, do not touch Subaru's cloud or other people's vehicles, and do not publish exploit tooling or keys. [78]

### 8.3 AI-specific

- Agents can be confidently wrong. Verify every decompilation, patch, and claim against a second source or a test.
- Do not give an agent direct control of a vehicle, a flashing tool, or a live CAN bus. Use a sandbox and a bench unit.
- Keep prompts, tool calls, hashes, and logs in the lab notebook. Reproducibility is the point.

---

## 9. Recommended next steps

### Phase 0: Confirm the baseline (no purchases, no vehicle changes)

1. In the car, open **Settings > General > System Information** and record the software version, map version, and hardware part numbers. Take a photo. [37]
2. Record the unit label and FCC ID if accessible without disassembly. Do not remove trim or disconnect anything.
3. Confirm whether the car has received the 86412FN451 display design change or the 86458FN530/53A cord change. [47][59]
4. Decide whether the car is still under warranty and set a no-modification rule for the vehicle until the bench is proven.

### Phase 1: Software-only lab (1-2 weeks, no hardware purchase)

1. **Try to obtain the Denso source archive.** The public page lists `Source-Code_CCU_2023.zip` and the matching license archive. If the direct download is blocked, try a different network, a browser session, or a request to Denso. This is the highest-value lead. [58]
2. Use an **x86-64 Linux host with KVM** if possible. If only the M5 Pro is available, start with QEMU TCG for the Linux guest and defer the nested QNX stage. [9]
3. Download the public `FM1WxM073-980.zip` from the community link, verify the SHA-256, and keep the original read-only. [9][11]
4. Run the public `unpack_pkg.py`, verify `HASHLISTEX.DAT`, and boot the factory Linux kernel and rootfs with `init=/bin/sh` and `snapshot=on`. [9][10]
5. Start `carplayd`, probe RTSP, and record the exact commands and outputs. [9]
6. Build the QNX host image and nested Linux boot if the host supports KVM. [9]
7. Write a lab notebook with hashes, commands, logs, and screenshots.

**Gate A:** Linux guest boots and `carplayd` responds to RTSP.  
**Gate B:** QNX host and nested Linux boot reproducibly on an x86-64 KVM host.

### Phase 2: Static analysis and version diffing (2-4 weeks)

1. Inventory services, startup scripts, configuration files, and UI assets.
2. Diff RC5 against RC6/RC7/RC8 packages. [6][15]
3. Identify the MID-specific configuration and the differences from the NAVI package.
4. Look for read-only configuration flags for UI layout, climate display, camera, and vehicle data.
5. Build a test harness for service-level experiments.

**Gate C:** A documented map of the Linux guest services and the QNX/Linux boundary, with at least one reproducible service-level experiment.

### Phase 3: Salvage hardware (when Gates A-C pass)

1. Buy a complete matching CCU + CID assembly, preferably with harness pigtails. [4][35] Add the matching CID-to-CCU cord. [47][59]
2. Bench it with a fused 12-13.5 V supply, the 38-pin jumper, and the 10/6-pin adapters. [42]
3. Verify boot, display, touch, audio, and CAN behavior. Record what works without the DCM.
4. Inspect for UART/test pads and identify the eMMC. Do not write anything yet.
5. Dump the full storage and restore it to the same unit before any modification.

**Gate D:** Bench unit boots, display works, and a full dump/restore cycle succeeds.

### Phase 4: Modification, only after Gate D

1. Modify only the Linux guest. Keep QNX, the hypervisor, and the vehicle-bus path untouched.
2. Test every change on the bench unit, with a stock image and a recovery path.
3. Do not install a modified unit in the car until an independent safety review and a rollback plan exist.
4. If the goal is a public project, document the method, the risks, and the legal analysis. Do not release an in-car exploit.

---

## 10. Open questions

- What is the exact Intel SKU, RAM, eMMC, and board revision of 86422FN64A?
- What is the exact software version in this car, and has it received RC5/RC6/RC7/RC8?
- Is the installed CID 86412FN450 or the later 86412FN451?
- Which FCC variant is fitted: DNNS122 or DNNS127?
- What is the CCU-to-CID connector pinout and the DCM connection?
- Does the 2024 Crosstrek still accept the 2023 Dealership Mode button sequence for diagnostics, even though Software Update requires SSM5-R? [18][19]
- Can the QEMU lab bring up graphics, audio, and CAN with reasonable effort?
- Is there a UART console or boot-mode strap on the CP1.5 board?
- What is the exact difference between the MID and HIGH firmware groups, and can MID hardware run HIGH software?
- What is in the Denso `Source-Code_CCU_2023.zip`, and does it include build configuration or patch history for the Linux guest?
- What legal and warranty constraints apply to a public release of a CP1.5 modification?

---

## Sources

## Sources

[1] https://www.subaru.com/services/vehicles/windowsticker/4S4GUHF65R3766522 - Subaru window sticker for VIN 4S4GUHF65R3766522
[2] https://www.subaru.com/content/dam/subaru/downloads/pdf/brochures/2024/MY24_CTK_Brochure.pdf - 2024 Subaru Crosstrek brochure
[3] https://vpic.nhtsa.dot.gov/api/vehicles/DecodeVinValues/4S4GUHF65R3766522?format=json - NHTSA vPIC VIN decode
[4] https://static.nhtsa.gov/odi/tsbs/2024/MC-10252495-0001.pdf - Subaru TSB 15-313-23R: 2024 Audio/Navigation exchange identification
[5] https://static.nhtsa.gov/odi/tsbs/2024/MC-10251104-0001.pdf - Subaru TSB 15-305-22R (Feb 2024): Gen 4.5 Denso CP1.5 reprogramming
[6] https://static.oemdtc.com/NHTSA-PDFs/MC-11036803-0001.pdf - Subaru TSB 15-305-22R (Aug 2026): Gen 4.5 Denso CP1.5 reprogramming
[7] https://static.nhtsa.gov/odi/tsbs/2024/MC-11010908-0001.pdf - Subaru TSB 15-311-23R: FOTA for Denso Gen 4.5 via DCM
[9] https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation - Sparktour: Building a Subaru DENSO head unit debug environment with QEMU/KVM
[10] https://github.com/sparkcyf/subaru-denso-tools - sparkcyf/subaru-denso-tools
[11] https://www.gen6firmware.com - Gen6 firmware archive (Subaru CP1/CP1.5 links)
[12] https://www.reddit.com/r/subaru/comments/1old84j/infotainment_hardware_comparison_gen_4_vs_gen_5 - Reddit: Infotainment hardware comparison Gen 4 vs Gen 5
[13] https://www.reddit.com/r/Crosstrek/comments/176db9z/head_unit_and_firmware_versions_on_2024 - Reddit: Head unit and firmware versions on 2024 Crosstreks
[15] https://www.subaruoutback.org/threads/2023-2025-model-year-gen-4-5-denso-cp1-5-infotainment-firmware-history-reference.550176 - Subaru Outback forum: CP1.5 firmware history reference
[16] https://www.subaruoutback.org/threads/denso-cp-1-5-software-thread-2023-2024-mys.549346 - Subaru Outback forum: Denso CP1.5 software thread
[17] https://github.com/sgayou/subaru-starlink-research - sgayou/subaru-starlink-research (Harman Gen 3 CVE-2018-18203)
[18] https://www.ascentforums.com/threads/2023-hidden-maintenance-menu-factory-dealership-mode.17544 - Ascent Forums: 2023 hidden maintenance / dealership mode
[19] https://www.subaruoutback.org/threads/dealership-mode.581026 - Subaru Outback forum: Dealership mode
[20] https://www.techinsights.com/blog/deep-dive-teardown-denso-subaru-dnns091-ccu-86201an69a-automotive - TechInsights teardown of Denso Subaru DNNS091 CCU 86201AN69A
[23] https://github.com/inotbarnacle/iDriveDeck - inotbarnacle/iDriveDeck: custom gauges, diagnostics and tuning menus for BMW NBT Evo ID6
[24] https://github.com/nickles-lee/hkg_SCOURGE - nickles-lee/hkg_SCOURGE: root and custom software for Hyundai/Kia Gen5W head units
[25] https://bishopfox.com/blog/cracking-firmware-with-claude-senior-level-skill-junior-level-autonomy - Bishop Fox: Cracking firmware with Claude: senior-level skill, junior-level autonomy
[26] https://reversedwithai.com/tools/claude-code - Reversed With AI: Claude Code project index
[27] https://www.eevblog.com/2026/11/05/eevblog-1784-claude-code-reverse-engineer-121gw-firmware-success - EEVblog 1784: Claude Code reverse-engineers 121GW multimeter firmware
[28] https://github.com/OrbitCurve/firmware-reverse-engineering - OrbitCurve/firmware-reverse-engineering agent skills
[29] https://www.subaruoutback.org/threads/2020-outback-software-gigathread.517684 - Subaru Outback forum: 2020 Outback software megathread
[30] https://static.nhtsa.gov/odi/tsbs/2023/MC-10238452-0001.pdf - Subaru TSB 14-28-21R: New software reprogramming procedures / SSM5-R
[33] https://github.com/EEVblog/121GW-Multimeter-Firmware-RE - EEVblog/121GW-Multimeter-Firmware-RE
[34] https://circuitdigest.com/news/eevblog-had-claude-code-rebuild-his-121gw-multimeter-firmware-in-c-overnight-and-it-works - CircuitDigest: EEVblog Claude Code rebuilds 121GW firmware in C overnight
[35] https://parts.subaruonlineparts.com/oem-parts/subaru-radio-86422fn64a - Subaru Online Parts: 86422FN64A CCU Assembly
[37] https://static.oemdtc.com/OwnerManual/MSA5M2419A.pdf - 2024 Subaru Crosstrek STARLINK owner manual MSA5M2419A
[38] https://fccid.io/HYQDNNS122 - FCC ID HYQDNNS122: Denso Cockpit Control Unit
[39] https://fccid.io/HYQDNNS127 - FCC ID HYQDNNS127: Denso Cockpit Control Unit
[40] https://www.denso.com/global/en/newsroom/news/2019/20190911-g01 - DENSO and BlackBerry: Harmony Core QNX Hypervisor digital cockpit, first shipped in Subaru
[41] https://www.reddit.com/r/subaru/comments/1ou6zms/hacking_infotainment_system - Reddit r/subaru: Hacking infotainment system (2024+ jailbreak inquiry)
[42] https://www.autoharnesshouse.com/store/AHH-7587 - AutoHarnessHouse AHH-7587: 38-pin Subaru 2022+ jumper and pinout
[44] https://obd4.com/tools/denso-dst-i - OBD4: DENSO DST-i diagnostic interface cost and SSM details
[45] https://adasdepot.com/blog/subaru-ssm3-ssm4-ssm5 - ADAS Depot: Subaru SSM3, SSM4, SSM5 shop owner guide
[46] https://www.sube.net/media/wysiwyg/landing_pages/crosstrek/2024_Crosstrek_Specifications.pdf - 2024 Crosstrek Product Specifications (Subaru, revised 3/14/2023)
[47] https://static.nhtsa.gov/odi/tsbs/2025/MC-11013514-0001.pdf - Subaru TSB 15-321-24R: Center Information Display assembly design change
[48] https://static.nhtsa.gov/odi/tsbs/2023/MC-10246129-0001.pdf - Subaru TSB 15-315-23: Telematics DCM product improvement reprogramming
[49] https://static.nhtsa.gov/odi/tsbs/2023/MC-10233907-0001.pdf - Subaru TSB 15-285-21R: Gen 2-4 head unit identification
[50] https://www.automotivelinux.org/announcements/subaru-outback - Automotive Grade Linux: Subaru adopts AGL for 2020 Outback and Legacy infotainment
[51] https://www.denso.com/global/en/newsroom/news/2017/20171214-g01 - DENSO and BlackBerry partner on QNX Hypervisor HMI platform
[54] https://www.intel.com/content/www/us/en/products/platforms/details/apollo-lake.html - Intel Apollo Lake platform overview
[55] https://techinsights.com/ko/node/33138 - TechInsights: Denso Subaru Legacy/Outback CID 86213AN65A teardown
[56] https://www.subaru.com/services/vehicles/pdf/trimComparison/2024/CTK - 2024 Subaru Crosstrek trim comparison
[58] https://www.denso.com/global/en/opensource/ivi/subaru - DENSO: SUBARU Open Source Software Website (source code and license links, 2020-2026)
[59] https://static.nhtsa.gov/odi/tsbs/2026/MC-11036813-0001.pdf - Subaru TSB 15-341-26: CID to CCU cord design change
[61] https://www.praetorian.com/blog/instrumenting-an-automotive-module-for-bench-testing - Praetorian: Instrumenting an automotive module for bench testing
[63] https://www.startmycar.com/us/subaru/crosstrek/info/fusebox/2024 - 2024 Subaru Crosstrek fuse box diagram
[64] https://daplab.cs.columbia.edu/benchmarks/sre-bench - SRE-Bench: realistic agentic reverse engineering benchmark
[65] https://arxiv.org/html/2612.06370 - WiREBench: evaluating AI agents on black-box application reverse engineering
[66] https://github.com/CSS-Electronics/can-bus-reverse-engineering-skills - CSS Electronics: Claude Code skills for CAN bus reverse engineering
[68] https://github.com/lvalen91/gminfo_resources - gminfo_resources: GM Info 3.7 platform research corpus
[69] https://www.denso.com/global/en/opensource/ivi/toyota/navi_2022model - DENSO: TOYOTA Multimedia 2022+ open-source page
[70] https://www.thezdi.com/blog/2024/11/7/multiple-vulnerabilities-in-the-mazda-in-vehicle-infotainment-ivi-system - ZDI: multiple vulnerabilities in Mazda in-vehicle infotainment
[71] https://keenlab.tencent.com/en/2020/03/30/Tencent-Keen-Security-Lab-Experimental-Security-Assessment-on-Lexus-Cars - Tencent Keen Security Lab: Lexus car security assessment
[72] https://www.ecfr.gov/current/title-37/section-201.40 - 37 CFR 201.40: DMCA anti-circumvention exemptions
[73] https://static.nhtsa.gov/odi/tsbs/2024/MC-10252489-0001.pdf - Subaru TSB 15-195-16R: STARLINK DCM diagnosis and repair
[74] https://static.oemdtc.com/OwnerManual/MSA5M2407A.pdf - 2024 Subaru Crosstrek Owner Manual MSA5M2407A
[75] https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.111 - 49 CFR 571.111: FMVSS No. 111 rear visibility
[76] https://techinfo.subaru.com/stis/doc/warrantyBooklet/2024_war_and_maint_041723.pdf - 2024 Subaru Warranty and Maintenance Booklet
[78] https://issuehunt.io/programs - IssueHunt programs: Subaru vulnerability disclosure listing
[80] https://static.nhtsa.gov/odi/tsbs/2025/MC-11016206-0001.pdf - Subaru TSB 15-304-22R: Diagnostics Recorder
[81] https://pictures.dealer.com/benedictsubarusoa/1453703a0a0e09a722688c66ca422f79.pdf - Get to Know the Center Information Display (Subaru dealer guide)
[82] https://github.com/OBDb/Subaru-Crosstrek/blob/main/signalsets/v3/default.json - OBDb Subaru Crosstrek PID set
[83] https://www.renesas.com/en/about/newsroom/renesas-innovative-automotive-chips-drive-next-generation-multimedia-system-toyota-lexus - Renesas: R-Car H3/M3 adopted for Toyota/Lexus next-generation multimedia
[84] https://www.ebay.com/itm/206391587744 - eBay: used 2024-2025 Crosstrek display 86412FN450, $137.50
[85] https://www.ebay.com/itm/960038790086 - eBay: used 2025 Forester display 86412FN451, $125.00
[86] https://www.ebay.com/itm/327430895904 - eBay: used 2024 Crosstrek radio receiver 86422FN64A, $60.00
[87] https://www.ebay.com/itm/186983921619 - eBay: used 2024 Crosstrek radio receiver 86422FN64A, $167.50
[88] https://www.reddit.com/r/subaru/comments/1l6gmyv/radio_unit_portconnector_diagrams_needed - Reddit: 2024 Crosstrek non-nav radio unit Denso DNNS122 and connector diagrams
[89] https://github.com/CassieFox23/entune3-headunits - CassieFox23/entune3-headunits: Toyota Entune 3.0 and Denso CCU analysis
[90] https://static.nhtsa.gov/odi/tsbs/2020/MC-10179384-0001.pdf - Subaru TSB 15-261-20R: non-recoverable CCU failure after incomplete software update
[91] https://www.ndss-symposium.org/wp-content/uploads/bar2026-58.pdf - NDSS BAR 2026: LLM-resistant software protection and agent failure patterns in CTF reverse engineering
[92] https://www.ndss-symposium.org/ndss-paper/firmagent-leveraging-fuzzing-to-assist-llm-agents-with-iot-firmware-vulnerability-discovery - FirmAgent: fuzzing-assisted LLM agents for IoT firmware vulnerability discovery (NDSS 2026)
