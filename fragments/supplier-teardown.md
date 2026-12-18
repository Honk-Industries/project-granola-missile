# Supplier and Silicon Deep Dive: 2024 Subaru Crosstrek 11.6-inch STARLINK

**Scope:** 2024 Crosstrek Sport, 11.6-inch Multimedia Plus (non-navigation). Public sources only. Research date: 2026-12-18.

## Bottom line

The 2024 Crosstrek 11.6-inch system is a **Denso Corporation** cockpit system, not a Panasonic, Clarion, Harman, or Denso Ten head unit. Subaru calls it **Gen 4.5 / Denso CP1.5**. It is a two-box design: a **Cockpit Control Unit (CCU, "chassis")** hidden behind the dash and a separate **Center Information Display (CID)** with its own PCB and antennas. For 2024 Sport trim the Subaru part numbers are **86422FN64A** (CCU) and **86412FN450** (11.6-inch Multimedia Plus display assembly, non-nav).[1]

The architecture is **Intel Apollo Lake x86**, not the **Renesas R-Car H3/M3** platform used by Toyota/Lexus 14-inch and related next-generation multimedia systems.[7][8][10] The two systems are therefore not the same electronics platform, even though both are supplied into Japanese OEM cockpit programs.

Clarion appears in this system only as the **AM/FM tuner module** supplier: the FCC internal photos show a shielded Clarion model **EF-3251A** module mounted on the Denso CCU main PCB.[3] Harman supplies the optional power amplifier on higher trims, not the head unit.[1] No public evidence was found for Panasonic or Denso Ten as the 2024 11.6-inch head-unit supplier.

## Supplier and part-number findings

| Item | Finding | Confidence |
|---|---|---|
| Head-unit supplier | Denso Corporation (Subaru "Gen 4.5 Denso CP1.5") | High |
| Supplier not supported | Denso Ten, Panasonic, Clarion, Harman as whole head unit | High for Denso; no contrary filing found |
| FCC grantee / model | Denso Corporation, model DNNS122 ("Cockpit Control Unit") | High |
| CCU part, Sport non-nav | 86422FN64A | High |
| CID part, Sport non-nav | 86412FN450 | High |
| CID part, Limited with nav | 86412FN45A | High |
| CCU part, Limited with nav | 86422FN67A | High |
| AM/FM tuner module | Clarion EF-3251A, marked "Clarion Co., Ltd." and "492187-6081" (final digit of latter uncertain) | High for Clarion/EF-3251A; medium for full numeric string |
| Power amplifier | Harman (e.g. 86221FN01A on Limited) | High |

Subaru's 2024 exchange bulletin lists the Crosstrek 11.6-inch Multimedia Plus system, Premium/Sport/Limited trims, as **Denso 86412FN450**; the separate "Cockpit Control Unit Assembly (CHASSIS)" for Sport/Limited is **Denso 86422FN64A**. The navigation display is **Denso 86412FN45A**, and its CCU is **Denso 86422FN67A**.[1] The 2024 Crosstrek STARLINK owner's manual lists **FCC ID: HYQDNNS122** and **FCC ID: HYQDNNS127** for the radio-wave communications module.[4] FCC's grant records for HYQDNNS122 identify the grantee as **Denso Corporation**, equipment class/notes "Cockpit Control Unit," with 2.4 GHz Wi-Fi, 5 GHz Wi-Fi, Bluetooth, and 87.75–107.9 MHz receiver grants.[2]

This differs from older Subaru generations. Subaru's own Gen 2–4 identification bulletin names the historical suppliers as Clarion, Fujitsu Ten/Denso Ten (FTEN), Harman, and Denso, and classifies Gen 4 11.6-inch Multimedia Plus and Navigation as **DENSO MID** and **DENSO HIGH/NAVI**.[5] The 2024 TSB continues the "Denso" designation, not "Denso Ten."[1]

## Silicon and architecture

| Subsystem | Best public evidence | Confidence |
|---|---|---|
| Application processor | Intel Apollo Lake, x86, CP1.5; service-manual table lists 4-core 1.8 GHz for 11.6 non-nav and 4-core 2.0 GHz for 11.6 nav | High family; medium clocks; exact Intel SKU unconfirmed |
| RAM / storage | 3 GB RAM / 16 GB for 11.6 non-nav; 4 GB / 64 GB for 11.6 nav (CP1/CP1.5 family service-manual table) | Medium; not verified on a 2024 Crosstrek unit |
| OS / virtualization | QNX Hypervisor + QNX Neutrino host, Linux guest; Intel graphics / GVT-g | High |
| Wi-Fi | 2.4 GHz and 5 GHz, 2×2 MIMO per FCC grants; CP1.5 adds 5 GHz support vs CP1 | High for host; module vendor unconfirmed |
| Bluetooth | Bluetooth 5.0 + EDR in CP1.5 service-manual table; FCC grant covers 2402–2480 MHz | High for radio; controller vendor unconfirmed |
| AM/FM tuner | Clarion EF-3251A module, separate shielded assembly on CCU main PCB | High |
| Satellite radio | SiriusXM supported; exact tuner chip/module not identified in public photos | Medium |
| GPS / navigation | Navigation is a separate CCU/display variant (86422FN67A / 86412FN45A); GPS receiver IC and antenna connection not conclusively identified | Low |
| Display | 11.6-inch FHD 1080×1920 capacitive touch; panel manufacturer/part number not found | High for size/resolution; low for panel vendor |
| CCU-to-CID links | Separate LVDS cable, CID power cable, main antenna cable, sub antenna cable | High |
| Antennas | Main and sub Wi-Fi/Bluetooth antennas mounted on CID, fed from CCU | High |

A public reverse-engineering write-up of a CP1.5 update package states: "This article uses a Subaru DENSO CP1.5-series head unit on an Intel x86 platform; Apollo Lake boot code and drivers can be found in the firmware," and describes QNX Hypervisor running a Linux guest under `qvm`.[7] A secondary excerpt of the 2026 Outback service manual's New Car Information table lists the CP1/CP1.5 hardware as **Intel Apollo Lake**, 4-core, 1.8 GHz (11.6-inch) or 2.0 GHz (11.6-inch with nav), with 3 GB/16 GB or 4 GB/64 GB memory/storage, 11.6-inch 1080×1920 display, Wi-Fi 2.4/5 GHz, and Bluetooth 5.0 + EDR.[8] That table is for the CP1/CP1.5 family and comes via a secondary Reddit transcription, so the exact RAM/storage split should be treated as indicative until checked against a 2024 Crosstrek service manual.

The exact Apollo Lake SKU is **not confirmed**. The 1.8 GHz and 2.0 GHz figures are consistent with Intel Atom x5-E3940 and x7-E3950 class parts, but no public FCC exhibit, label, or teardown identifies the specific soldered part number. Do not treat "E3940" or "E3950" as established.

The preceding generation is useful as a silicon precedent but must not be conflated with CP1.5. TechInsights' teardown of the 2022 Outback **DNNS091** CCU reports: "Intel provided the application processor and Renesas supplied the microcontroller and supporting power management chip. Qualcomm provided the WiFi/Bluetooth solution," with Micron memory, Wi-Fi 4, Bluetooth 4.0, and an Intel Atom application processor.[6] That is CP1, not the 2024 CP1.5 unit. Qualcomm remains a plausible Wi-Fi/Bluetooth module supplier for CP1.5 by continuity, but the 2024 FCC photos show the RF area under a shield and do not expose a readable vendor mark.[2][3]

## Board, connectors, and physical details

FCC internal photos for DNNS122 show a **Denso main PCB** approximately 170 mm × 143 mm, mounted in a cast CCU housing about 178 mm × 149 mm × 70 mm and weighing 1260 g.[2] The main PCB carries the Intel application processor, memory, the shielded Bluetooth/Wi-Fi module, and a separate shielded **AM/FM radio module**. The FCC photo set identifies "Bluetooth and Wi-Fi module IC" and "AM/FM radio module"; the Bluetooth/Wi-Fi device is under a metal shield and its chip marking is not legible.[2][3]

The CID is not a dumb panel. It contains its own PCB, the two Wi-Fi/Bluetooth antennas, and the antenna connectors. The CCU connects to it through four distinct paths: **LVDS cable**, **CID power cable**, **main antenna cable**, and **sub antenna cable**. The FCC annotations explicitly say the main and sub antennas are mounted on the Center Information Display and connect back to the CCU.[2] This split explains why Subaru's parts catalog treats the "Center Information Display" and "Cockpit Control Unit Assembly (CHASSIS)" as separate exchange components.[1]

Rear CCU connectors visible in the FCC external photos include several multi-pin harness sockets, a black multi-pin socket, a blue FAKRA-style coaxial connector, and a black square coaxial-style socket. The filing does not label the blue connector's function, so it should not be asserted as GPS without a pinout.[2]

## Relation to Toyota 14-inch / 12.3-inch systems

There is **no evidence that the 2024 Crosstrek 11.6-inch unit shares the Toyota 14-inch/12.3-inch electronics platform**. Toyota's next-generation multimedia system, first shown in the 2022 Lexus NX with screens up to 14 inches, uses **Renesas R-Car H3 and R-Car M3 SoCs**.[10] The Subaru CP1.5 unit uses an **Intel Apollo Lake x86** platform with QNX Hypervisor and a Linux guest.[7][8] Different CPU architecture, different SoC vendor, different software stack, and different screen format make a shared platform implausible.

Toyota's newer 2026 RAV4 infotainment is also described by Panasonic Automotive Systems as a Panasonic IVI system integrated with Toyota's Arene software platform, with screens up to 12.9 inches.[11] That is another distinct lineage, not the Subaru Denso CP1.5 unit.

Both Subaru and Toyota rely on Denso and other Japanese tier-1s, and Denso has broader cockpit/HMI programs, but supplier overlap is not platform sharing. The public evidence supports **separate Denso-designed Subaru CP1.5 hardware** and **separate Toyota/Lexus R-Car-based hardware**.

## Service and known-issue notes

- Subaru's 2024 exchange bulletin treats the 11.6-inch display and CCU as separate Denso exchange units and requires the original DCM to remain with the vehicle during audio-unit swaps.[1]
- CP1.5 software is serviced by USB reprogramming and by DCM FOTA; Subaru issued repeated reprogramming bulletins for 2024 Crosstrek/Impreza/WRX and related models.[12]
- A later bulletin covers **CP1 memory initialization after a failed DCM FOTA update**, indicating the unit has a recoverable memory-initialization path rather than simple user-visible storage.[13]
- A 2025 bulletin announces a **Center Information Display assembly design change** covering 2024 Impreza/Crosstrek and other 11.6-inch models, addressing knob illumination and touch-misalignment symptoms.[14]
- No public manufacturer service manual page or boardview was found that identifies the exact panel vendor, Wi-Fi/BT module manufacturer, or GPS receiver chip for the 2024 Crosstrek part numbers.

## Evidence table

| Claim | Source | Supporting quote | Confidence |
|---|---|---|---|
| 2024 Crosstrek Sport uses Denso CCU 86422FN64A and Denso display 86412FN450 | Subaru TSB 15-313-23R, p.5–6 [1] | "Crosstrek 11.6-INCH Multimedia Plus System ... Denso 86412FN450"; "Crosstrek Cockpit Control Unit Assembly (CHASSIS) ... Sport and Limited Trims ... Denso 86422FN64A" | High |
| 2024 Crosstrek navigation variants are 86412FN45A / 86422FN67A | Subaru TSB 15-313-23R [1] | "Crosstrek 11.6-INCH Multimedia Navigation System ... Denso 86412FN45A"; "Crosstrek Cockpit Control Unit Assembly (CHASSIS) ... Limited Trim w/ Navigation ... Denso 86422FN67A" | High |
| 2024 Crosstrek owner manual lists FCC IDs HYQDNNS122 and HYQDNNS127 | Subaru 2024 Crosstrek STARLINK OM, p.236 [4] | "FCC ID: HYQDNNS122" / "FCC ID: HYQDNNS127" | High |
| FCC grantee for DNNS122 is Denso Corporation; device is a Cockpit Control Unit | FCC ID HYQDNNS122 [2] | "Name of Grantee: Denso Corporation"; "Notes: Cockpit Control Unit" | High |
| DNNS122 CCU label says Denso Corporation, model DNNS122 | FCC label exhibit [2] | "Model : DNNS122"; "DENSO CORPORATION" | High |
| DNNS122 has 2.4 GHz, 5 GHz, Bluetooth, and FM receiver grants | FCC ID HYQDNNS122 [2] | Frequencies "2402-2480 MHz", "2412-2462 MHz", "5180-5240 MHz", "5745-5825 MHz", "87.75-107.9 MHz" | High |
| CCU and CID are separate modules linked by LVDS, power, and two antenna cables | FCC internal photos, DNNS122 [2] | "CID Power cable"; "LVDS cable"; "The main antenna cable"; "The sub antenna cable" | High |
| Main/sub Wi-Fi/Bluetooth antennas are mounted on the CID | FCC internal photos, DNNS122 [2] | "The main antenna and sub antenna are mounted on the Center Information Display (CID)." | High |
| AM/FM tuner module is Clarion EF-3251A | FCC internal photo, DNNS122 [3] | Label reads "Clarion Co., Ltd." and "EF-3251A" | High |
| Subaru's historical head-unit suppliers were Clarion, Fujitsu Ten/Denso Ten, Harman, and Denso; Gen 4 11.6-inch is Denso MID/HIGH | Subaru TSB 15-285-21R [5] | "These include: Clarion, Fujitsu Ten/Denso Ten (FTEN), Harman, and Denso."; "Gen 4 STARLINK 11.6-inch Multimedia Plus ... DENSO MID" | High |
| CP1.5 is an Intel x86 / Apollo Lake platform, not Arm/R-Car | Sparktour CP1.5 firmware write-up [7] | "This article uses a Subaru DENSO CP1.5-series head unit on an Intel x86 platform; Apollo Lake boot code and drivers can be found in the firmware." | High |
| CP1/CP1.5 service-manual table lists Intel Apollo Lake, 4-core 1.8/2.0 GHz, 3/4 GB RAM, 16/64 GB storage, 1080×1920, BT 5.0 | Reddit transcription of 2026 Outback service manual [8] | "Intel Apollo Lake"; "4-Core, 1.8 GHz"; "4-Core, 2.0 GHz"; "3 GB"; "4 GB"; "11.6-inch Full HD (1080x1920)"; "Bluetooth 5.0 + EDR" | Medium (secondary transcription; CP1/CP1.5 family, not a 2024 Crosstrek manual) |
| CP1 predecessor DNNS091 used Intel application processor, Qualcomm Wi-Fi/BT, Renesas MCU/PMIC, Micron memory | TechInsights DNNS091 teardown [6] | "Intel provided the application processor and Renesas supplied the microcontroller and supporting power management chip. Qualcomm provided the WiFi/Bluetooth solution." | High for DNNS091; not direct evidence for CP1.5 |
| Toyota/Lexus 14-inch next-gen system uses Renesas R-Car H3/M3 | Renesas press release, 2021-10-26 [10] | "Renesas R-Car H3 and R-Car M3 system-on-chips (SoCs) have been adopted by Toyota ... for their next-generation multimedia systems."; "maximum 14-inch" | High |
| 2026 RAV4 IVI is Panasonic Automotive with Arene, up to 12.9 inches | Panasonic press release, 2026-03-19 [11] | "Panasonic Automotive Systems ... in-vehicle infotainment (IVI) system has debuted in ... 2026 RAV4"; "up to 12.9 inches" | High |
| CP1.5 serviced by USB and DCM FOTA; CP1 has a memory-initialization recovery procedure | Subaru TSBs 15-305-22R and 15-330-25 [12][13] | "Gen 4.5 Denso CP1.5 Infotainment Systems"; "CP1 Memory Initialization when restoring operation after a failed DCM FOTA update" | High |
| 2024 Crosstrek CID has a documented design-change bulletin for knob light/touch misalignment | Subaru TSB [14] | "Center Information Display Assembly / Design Change"; applicability includes "2024MY Impreza & Crosstrek" | High |

## What remains unconfirmed

1. **Exact Intel Apollo Lake SKU.** Family is well supported; E3940 vs E3950 vs another embedded SKU is not publicly identified.
2. **Wi-Fi/Bluetooth controller vendor for CP1.5.** Qualcomm is a reasonable continuity hypothesis from CP1, but not proven for DNNS122.
3. **Memory vendor and exact device density.** Capacities come from a secondary service-manual table; the silicon vendor is not established for CP1.5.
4. **Display panel vendor and part number.** Resolution/size are established; the actual LCD cell is not.
5. **GPS receiver chip and antenna routing.** Navigation uses a distinct CCU/display variant, but the GPS signal chain is not documented in the public FCC photo set.
6. **Whether the 2024 Crosstrek 11.6-inch unit is electrically identical to 2026 Outback CP1.5.** It is in the same Denso CP1.5 generation, but part numbers and hardware revisions differ.

## Sources

1. Subaru Service Bulletin 15-313-23R, "2024 Audio/Navigation & Power Amplifier Exchange Component Identification and Procedures." https://static.nhtsa.gov/odi/tsbs/2024/MC-10252495-0001.pdf
2. FCC ID HYQDNNS122, Denso Corporation, "Cockpit Control Unit" — grant, label, external and internal photo exhibits. https://fccid.io/HYQDNNS122 ; label: https://fccid.io/HYQDNNS122/Label/06-Label-and-Location-5335172 ; internal photos: https://fccid.io/HYQDNNS122/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-5335209
3. FCC internal photo exhibit for DNNS122 showing Clarion AM/FM radio module. https://fccid.io/HYQDNNS122/Internal-Photos/04-Short-Term-Confidential-Internal-Photo-5335079
4. 2024 Subaru Crosstrek STARLINK Owner's Manual, MSA5M2419A, p.236. https://static.oemdtc.com/OwnerManual/MSA5M2419A.pdf
5. Subaru Service Information Bulletin 15-285-21R, "Gen 2-4 Head Unit Identification / Product Details." https://static.nhtsa.gov/odi/tsbs/2023/MC-10233907-0001.pdf
6. TechInsights, "Deep Dive Teardown of the Denso Subaru DNNS091 CCU 86201AN69A Automotive." https://www.techinsights.com/blog/deep-dive-teardown-denso-subaru-dnns091-ccu-86201an69a-automotive
7. Sparktour, "From bzImage to Nested VMs: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM," 2026-10-19. https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation/
8. r/subaru, "Infotainment Hardware Comparison: Gen 4 vs Gen 5" (transcription of 2026 Outback service manual New Car Information table). https://www.reddit.com/r/subaru/comments/1old84j/infotainment_hardware_comparison_gen_4_vs_gen_5/
9. Denso/BlackBerry press release on Denso Harmony Core QNX cockpit, first used in 2020 Subaru Legacy/Outback. https://embeddedcomputing.com/application/consumer/denso-and-blackberry-release-automobile-hmi-platform
10. Renesas press release, "Renesas' Innovative Automotive Chips Drive Next-Generation Multimedia System for Toyota Lexus," 2021-10-26. https://www.renesas.com/en/about/newsroom/renesas-innovative-automotive-chips-drive-next-generation-multimedia-system-toyota-lexus
11. Panasonic Automotive Systems press release, "Toyota Motor Corporation adopts Panasonic Automotive Systems' in-vehicle infotainment system in its new RAV4," 2026-03-19. https://news.panasonic.com/global/press/en260319-4
12. Subaru Service Bulletin 15-305-22R, "Reprogramming File Availability for Optimization of Gen 4.5 Denso CP1.5 Infotainment Systems." https://static.nhtsa.gov/odi/tsbs/2024/MC-10251104-0001.pdf
13. Subaru Service Bulletin 15-330-25, "CP1 Memory Initialization when restoring operation after a failed DCM FOTA update." https://static.nhtsa.gov/odi/tsbs/2025/MC-11024866-0001.pdf
14. Subaru Service Bulletin, "Center Information Display Assembly / Design Change," 2024 Impreza/Crosstrek applicability. https://static.nhtsa.gov/odi/tsbs/2025/MC-11013514-0001.pdf
