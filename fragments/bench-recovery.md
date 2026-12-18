# Bench Test, Debug, Dump, and Recovery — 2024 Subaru Crosstrek 11.6-inch STARLINK

**Scope:** 2024 Subaru Crosstrek Sport, non-navigation 11.6-inch STARLINK. Public research and planning only; no purchases and no live-vehicle work. Today is 2026-12-18.

**Confidence key**

- **Verified (vehicle-specific):** stated in a Subaru service bulletin, service manual, or comparable official document for this platform.
- **Analogous:** confirmed on a closely related Denso CP1/CP1.5, WRX, or older Subaru head unit but not yet verified on the exact 2024 Crosstrek CCU.
- **Generic practice:** normal embedded-x86/Linux/automotive bench method, not a Subaru-specific claim.

## 1. What the unit is

The 2024 Crosstrek Sport uses the **Denso CP1.5 (“Gen 4.5”)** 11.6-inch system.[1][2]

Subaru’s exchange bulletin identifies the **Cockpit Control Unit (CCU)** for Sport and Limited non-navigation cars as **86422FN64A**, made by Denso, covering unit codes RRD-21/22 and RRF-31/32.[1]

The parts listing describes it as the “11.6 display, without premium” radio/CCU.[15]

Denso’s 2021 FCC grant **HYQDNNS124** is a representative CP1.5-era “Cockpit Control Unit” filing and a source of internal photos once available.[11]

The display and climate-control panel is a **separate part**: **86412FN450**, replaced by **86412FN451**, described as the 11.6-inch HIGH/MID Center Information Display assembly.[4] A separate **CID-to-CCU cord**, **86458FN530** (or **86458FN53A** for Indiana production), connects the display to the CCU.[5] The service manual also treats the CID, CCU, brackets, and CCM cord as separate assemblies.[12]

So the minimum “head unit” for a bench is not one box:

| Item | Subaru/Denso identity | Bench role |
|---|---|---|
| CCU / chassis | 86422FN64A (Denso) | Main compute, tuner, CAN, USB, audio, eMMC |
| CID | 86412FN450 / 86412FN451 | 11.6-inch display, touch, climate knobs/buttons |
| CID-to-CCU cord | 86458FN530 / 86458FN53A | Display/touch/control link; required for a normal UI |
| Optional vehicle harness | i101/i102/i103 connectors | Power, CAN, speakers, camera, mic, USB |

**Bottom line:** buy/borrow the CCU **and** CID **and** the cord if the goal is a usable bench. A CCU alone may boot, but it has no screen, touch, or climate controls.

### Hardware and software architecture

Subaru’s newer Denso platform is an Intel x86 design, not an ARM/WinCE-style head unit. A community transcription of Subaru service-manual hardware tables lists **Intel Apollo Lake**, four cores at **1.8 GHz** (37,944 MIPS) for the non-navigation 11.6-inch system, with **3 GB RAM / 16 GB storage**; the navigation version is listed at **2.0 GHz**, **4 GB RAM / 64 GB storage**.[16] The 11.6-inch panel is **1080×1920**, capacitive touch, with dual-band Wi-Fi and Bluetooth 5.0.[16] **Caveat:** this is a secondary transcription; confirm the exact 2024 Crosstrek “New Car Information” table before relying on RAM/storage size.

The firmware architecture is the more important bench finding. Researchers working on a 2024 CP1.5 update package describe:

- **QNX Hypervisor / QNX Neutrino** running on the Intel host, handling low-level boot, drivers, and some services.
- **qvm** starting a **Linux guest** (kernel **4.9.52**, ADIT/Genivi6 rootfs, ext4).
- Multiple storage layers, including an ext2 image named **hvImage_abl_emmc.img** that contains the QNX boot file, plus QNX6 and ext4 filesystems.
- A 2024 update package (`ALLUPD-NAVI.pkg`, group `FM1WMM073-980`, about 4.67 GB) that contains the Linux kernel, root filesystems, QNX host image, and qvm configuration.[6][7]

A separate community thread reports that a firmware update is a full replacement of one of several partitions on the device, and describes the same QNX-host/Linux-guest split.[8] The exact Crosstrek Sport update is a **non-navigation/MID** variant, so do not assume the NAVI package’s file set or group name is interchangeable; verify the group/version for the MID unit before flashing.[2][6]

**Bench implication:** treat this as an x86 embedded computer with a QNX hypervisor, eMMC storage, and a separate display, not as a microcontroller board. That changes the debug plan materially: JTAG/SWD is not the primary path, while UART, USB, eMMC, SPI boot flash, and CAN are the useful interfaces.

## 2. Bench power and wake-up

### Vehicle-specific power facts

The 2024 Crosstrek interior fuse chart lists a **15 A “AUDIO NAVI”** fuse and a **7.5 A “AUDIO ACC (DCDC)”** fuse for the audio system.[13] Those are circuit-protection values, not measured head-unit current, but they set the upper bound for a bench feed.

Subaru’s CP1.5 USB update procedure says to perform reprogramming with **ignition ON, engine OFF**, preferably with a **battery charger connected** to maintain stable voltage; it also warns to wait **30 minutes** after a failed install or after a FOTA update before trying again.[2] That is strong evidence that brownouts and interrupted writes are the main practical risk.

The analogous 2024 WRX CP1.5 wiring diagram shows the CCU power connector **i102** with **+B BACKUP**, **IGN**, **+B DIRECT**, and **GND** circuits.[12] Plan for at least two independently controlled feeds:

| Bench feed | Connects to | Purpose |
|---|---|---|
| +12 V always-hot | +B BACKUP / +B DIRECT | Keeps the CCU’s always-on domain and RTC/NVRAM alive |
| Switched +12 V | IGN | Simulates ignition/accessory wake-up |
| Ground | GND plus audio-case ground | Must be solid, low-resistance, and common with test equipment |

**Recommended bench supply (generic practice, sized from the 15 A fuse):** a 13.8 V (adjustable 12–14 V) supply capable of **20 A continuous**, with adjustable current limit, output enable, and a 15 A fuse in the +12 V lead. Start at **12.0–12.6 V** and a **2 A current limit** for the bare CCU, then raise the limit after measuring inrush. Do not start at the full 20 A limit.

**Power-up sequence (generic practice):** set supply to 12.6 V, current limit 2 A, confirm polarity with a meter, apply +B, wait 1–2 seconds, then apply IGN; hold IGN HIGH for the whole test. Use a controlled switch or relay, not a clip lead. If the unit does not wake, measure +B and IGN at the connector before assuming a dead unit. Avoid rapid power cycling; automotive infotainment units can have long capacitor discharge and filesystem-recovery delays.

**Current expectation:** no public measured current draw for 86422FN64A was found. Do not invent one. Measure it on the bench with a current-limited supply or clamp meter; a display/backlight and audio load will dominate.

## 3. Connectors and harness

The 2024 WRX CP1.5 service manual shows the CCU using connector **i101 (38-pin)**, **i102 (10-pin)**, and **i103 (6-pin)**; in that application i102 carries the main power/ignition circuits and i101 carries CAN and peripheral signals.[12][14] A separate 4-pin connector is used for the CD deck on that model, which the Crosstrek may not have.[12]

For the **2024 Crosstrek/Impreza**, obtain the exact “Cockpit Display” / “Audio and Navigation System” wiring diagram from Subaru STIS rather than copying WRX pin numbers. The platform is close, but model/trim differences in speaker count, telematics, and camera are common. Connector identifiers and pin counts are the safest ordering information; pin functions must be checked against the Crosstrek diagram.

### Practical harness options

| Option | What to get | Notes |
|---|---|---|
| Best | Used jumper harness or donor dashboard harness from a 2024 Crosstrek/Impreza | Keeps factory connectors and wire colors; buy the matching CID cord too |
| Good | Connector pigtails/terminals for i101/i102/i103 plus a breakout board | Requires correct terminal extraction tools and pinout verification |
| Last resort | Fine probes, mini-grabbers, or temporary soldered leads | Risk of spreading pins or shorting; only for low-current signals, never for un-fused power |

The older-Subaru bench write-up by Praetorian is a useful method reference: identify the part number, find the NHTSA technical guide, power 12 V ACC and IGN separately, ground the case, then connect a PCAN-USB adapter to CAN H/L and probe common bitrates (500, 250, 125 kbps).[9] Its exact pin numbers are for an older unit and **must not** be applied to the 2024 Crosstrek.

## 4. CAN and vehicle-bus emulation

**What is verified:** the CCU has CAN connections on i101 and expects vehicle-bus traffic for normal vehicle integration.[12][14]

The 2024 WRX diagram and the Crosstrek diagnostic bulletins refer to the cockpit control module, DCM, and microphone on the same connector family.[12][14]

**What is not verified:** the exact 2024 Crosstrek CAN bitrate, wake sequence, and required periodic frames are not in the public documents reviewed. Do not treat “500 kbps” as a Subaru-specific fact. Praetorian’s method was to try 500, 250, and 125 kbps until the bus came up.[9]

**Bench plan (generic practice):**

- Use a **PCAN-USB** (about $250–$350) or **CANable 2.0** (about $50–$80) with SocketCAN on Linux.
- Terminate the bench bus with **120 Ω** at each end; with a short stub and one node, one 120 Ω resistor across CAN H/L is usually enough, but verify with a scope.
- Start at **500 kbps**, then try 250 and 125 kbps.
- Expect the CCU to boot its UI with no CAN, but vehicle settings, climate, steering-wheel controls, camera, and some audio/telematics functions may be missing or greyed out.
- A static “bus alive” frame may not be sufficient. A scripted replay from a donor vehicle trace is better; a CAN gateway that answers diagnostic requests is better still.
- Keep the bench CAN physically isolated from any real vehicle. Never connect a bench harness to a live car for “just a quick test.”

**Standalone limitation:** without a vehicle, the head unit cannot know gear, vehicle speed, VIN, ambient temperature, or climate state. Expect DTCs and degraded functions. This is normal, not necessarily a firmware fault.

## 5. Display, audio, ignition, and authentication

### Display

The CID is not optional for normal operation: it contains the 11.6-inch LCD, capacitive touch panel, and climate-control knobs/buttons, and it connects to the CCU through the dedicated cord.[4][5][12] A CCU-only bench may show no image and will not respond to touch.

The service manual says to save the **“Cockpit Control” customizing information** before replacing the CCU and read it back after replacement.[12] That is a settings/configuration backup step, not evidence of a security lock. Do not skip it on a real vehicle.

### Audio

The Sport non-premium system is described as “without premium” and likely uses the CCU’s internal amplifier and speaker-level outputs. For a basic bench, connect **one known-good 4 Ω automotive speaker** to a front speaker output and keep volume low. Do not run a high-power output with no load for long periods unless the service manual explicitly permits it. If the unit is a Harman Kardon/premium variant, a separate amplifier is involved; verify the part number before assuming internal amplification.

### Ignition/accessory

The service manual describes both **IGN** and **+B** circuits,[12] and the fuse chart has separate **AUDIO NAVI** and **AUDIO ACC (DCDC)** fuses.[13] On the bench, use a switch for IGN and leave +B applied. The update procedure assumes the vehicle stays in ignition-on for the duration and warns that leaving the selector in P can cause an automatic ignition-off after about an hour.[2] On a bench, tied-high IGN avoids that timer, but do not leave the unit powered indefinitely without ventilation.

### Key/immobilizer and component authentication

**Verified:** Subaru’s general service cautions say that if an immobilizer-related part is replaced, the immobilizer must be registered.[12] The reviewed documents do **not** identify the CCU as an immobilizer part. There is no public evidence that a 2024 Crosstrek CCU is immobilizer-bound or component-locked.

**Verified authentication dependency:** the CarPlay service uses an **MFi authentication chip** through `libipod-auth.so` and I²C/GPIO. In a QEMU rehost, the chip is absent, so researchers had to stub `MFiPlatform_Initialize`, `MFiPlatform_CopyCertificate`, and `MFiPlatform_CreateSignature` to get past CarPlay’s `403 Forbidden` response.[6] On a real CCU the chip is present, so this is mainly a firmware-emulation problem, not a reason the physical bench cannot run CarPlay.

**DCM / telematics:** FOTA is performed through the **DCM** and requires a valid STARLINK Safety Plus subscription; models with the dual 7-inch base display are not FOTA-capable.[3] The DCM also communicates with the CCU and is on the same connector ecosystem.[14] A CCU bench without a DCM will have no FOTA, no eCall, and likely DCM-related DTCs. This does not prevent local USB updates or local UI operation.

**Dealership-mode gate:** for 2024 Impreza/Crosstrek and WRX, Subaru’s USB update procedure says **SSM5-R is required to access the Software Update setting in the Dealership Mode menu**.[2] A plain USB stick inserted into a normal booting unit is therefore not a confirmed recovery path for this model. This is an important distinction from older Subaru units where USB-only reprogramming was possible.

**Bottom line on authentication:** treat the CCU as a normal replaceable infotainment module, not an immobilizer module, but expect configuration, DCM, and MFi-chip dependencies. Verify with the exact vehicle/service manual before swapping a used unit into a car.

## 6. Likely debug interfaces

| Interface | Likelihood on this unit | Assessment |
|---|---|---|
| **UART** | Medium–high | The QNX host image contains multiple serial drivers; the QEMU lab exposes Linux on 115200 8N1 and QNX on serial ports.[6] Physical CP1.5 boards commonly expose 3.3 V TTL debug pads. Treat pad location, voltage, and baud as **unverified** until inspected. |
| **JTAG/SWD** | Low for software debug | Apollo Lake is x86; standard ARM SWD/J-Link does not apply.[6][10] Intel x86 debug uses Intel XDP/DCI-class tools, not a J-Link. Do not buy a J-Link for this unit unless you are also working on an ARM-based analog. |
| **USB** | High | The CCU has USB host ports for media/CarPlay and the service USB update path.[2] USB is useful for firmware packages and possibly boot-mode research, but there is no verified ADB/console access. |
| **eMMC** | High | Storage is eMMC; update images include `hvImage_abl_emmc.img` and QNX/ext4 filesystems.[6][8] This is the primary dump/recovery target. Expect BGA eMMC, not an SD card. |
| **SPI boot flash** | Medium | x86 Apollo Lake systems normally have an 8-pin SPI flash for boot firmware. Look for a SOIC-8 near the SoC. In-circuit dumping with a clip is possible but often unreliable; verify with a second read. **Generic x86 practice, not confirmed on CP1.5.** |
| **Ethernet** | Low–unverified | Apollo Lake has an integrated MAC, but no external Ethernet connector is documented on this head unit. Inspect for unpopulated RJ45/test pads; do not plan around Ethernet. |
| **Boot straps / mode pads** | Unverified | No public CP1.5 strap table or pad map was found. Look for silkscreen labels such as `UART`, `DBG`, `TP`, `BOOT`, `REC`, and unpopulated headers. Do not short random pads. |
| **CAN** | High | CAN is brought out on i101 and is the main vehicle-bus interface.[12][14] This is required for meaningful functional testing. |

**Bench inspection targets:** shield cans, unpopulated 3-/4-pin headers, test pads near the SoC and eMMC, a 4-pin UART pad, an 8-pin SPI flash, the eMMC BGA, the Wi-Fi/BT module, and any microphone/RTC backup battery. Photograph and label every pad before applying power.

## 7. Dump and recovery strategy

### If the UI boots normally

1. Back up user settings and note the software/map version from the UI.
2. Use the official USB update only if you have the correct **2024 Crosstrek MID** package and can access Dealership Mode with **SSM5-R**.[2] The USB drive must be **64 GB or larger, NTFS**, and dedicated to update files; use the exact folder/file set and never mix versions.[2]
3. Do not interrupt the update. If it fails, wait at least 30 minutes before retrying.[2]

### If the UI boots but the touch/display is bad

- A black or flickering CID may be a **CID-to-CCU cord** problem; Subaru issued a longer-cord fix for flicker.[5]
- Try a known-good CID and cord before assuming the CCU is bad. The CID is a separate replaceable assembly.[4][5]

### If the unit does not boot

**Order of escalation:**

1. **UART/console:** inspect for debug pads, connect a 3.3 V USB-UART adapter through a level shifter, and capture boot output. Try 115200 8N1 first; do not connect 5 V TTL directly. Look for QNX/Linux boot messages, U-Boot/BIOS, or eMMC errors.
2. **eMMC dump:** remove or tap the eMMC with a BGA adapter/programmer. Dump **all** partitions, including boot partitions, and hash the image. Keep a write-protected copy. This is the only reliable “bare-metal” backup.
3. **SPI flash dump:** dump the 8-pin boot flash if present. Compare two reads; if they differ, the in-circuit read is unreliable and the chip may need to be removed.
4. **Restore/recover:** write a known-good eMMC image back only after verifying the target is the same part/configuration. If the boot flash is corrupted, restore it from the saved dump or a matching donor.
5. **Vendor service:** if the eMMC is keyed, damaged, or the boot chain is signed, use the Denso exchange/service channel or a dealer SSM5-R/DST-i session. No public field recovery file for a bricked CP1.5 bootloader was found.

**Do not overwrite the only copy.** Remove the eMMC, read it, verify, and only then consider writes. If the eMMC is soldered, practice on a donor board first; BGA rework is the highest-risk step in this project.

### What recovery is not

- **FOTA** is not a bench recovery method: it needs the vehicle DCM and a STARLINK subscription.[3]
- **Plain USB update** is not confirmed to work without SSM5-R/Dealership Mode on 2024 Crosstrek.[2]
- **J-Link/SWD** is not applicable to the Apollo Lake x86 host; do not plan recovery around it.[6][10]
- **CAN-only recovery** is not documented. CAN is for vehicle integration, not bootloader recovery.

## 8. Equipment and bill of materials

Prices are realistic 2026 USD retail ranges for planning, not quotes. “Required” assumes a full dump/recovery bench; a read-only inspection bench can be much cheaper.

| Item | Required? | Realistic range | Notes |
|---|---:|---:|---|
| 13.8 V / 20 A bench PSU with current limit | Yes | $150–$350 | Size to 15 A AUDIO NAVI fuse; start current-limited |
| 15 A fuse holder + fuses, 12 AWG leads | Yes | $20–$50 | Put fuse in +12 V lead; add reverse-polarity protection |
| Digital multimeter | Yes | $30–$100 | Measure +B, IGN, ground, continuity |
| USB-UART 3.3 V adapter + level shifter | Yes | $10–$30 | FT232/CP2102; never 5 V direct |
| CAN interface (CANable 2.0 or PCAN-USB) | Yes | $60–$350 | CANable is enough for basic capture; PCAN for stable long captures |
| 120 Ω CAN termination + twisted pair leads | Yes | $10–$30 | Verify with scope |
| 4 Ω automotive speaker or dummy load | Yes | $20–$60 | Keep volume low |
| 64 GB USB 3.0 drive, NTFS | Yes | $10–$25 | Dedicated to update files |
| i101/i102/i103 connector pigtails or donor harness | Yes | $50–$250 | Best route; avoids probing factory pins |
| CID-to-CCU cord (used/matching) | Yes, if using CID | $25–$100 | 86458FN530/86458FN53A |
| Used CID 86412FN450/451 for bench | Recommended | $250–$600 | Needed for UI/touch/climate tests |
| Used CCU 86422FN64A for bench/donor | Recommended | $500–$1,200 | Buy a second unit if doing destructive work |
| eMMC reader/programmer + BGA adapter | Yes for dump | $150–$1,200 | Price depends on BGA-153/221 socket and software |
| Hot-air rework station, stencil, flux, paste | Yes for BGA | $150–$450 | Practice on scrap boards first |
| Microscope or high-magnification camera | Recommended | $150–$400 | For BGA/UART pads |
| Logic analyzer (8-ch) | Recommended | $20–$500 | Cheap clone for UART/CAN; Saleae for timing confidence |
| Oscilloscope (100 MHz, 2-ch) | Recommended | $300–$700 | Check CAN levels, power ripple, UART edges |
| Current clamp or inline current meter | Recommended | $50–$150 | Measure boot/inrush current |
| SSM5-R + DST-i interface | Dealer/borrow | $1,000+ used | Required for Dealership Mode update on 2024 Crosstrek; not worth buying for one unit |
| J-Link / SWD probe | **No** | — | Not applicable to Apollo Lake x86; only for ARM-based analog units |

**Indicative totals:** basic visual/read-only bench **$300–$700**; full dump/recovery bench **$1,200–$2,800** excluding spare CCU/CID; with spare CCU, CID, and cord **$2,000–$4,500**. A dealer SSM5-R session, if available, is likely cheaper than purchasing the tool for one project.

## 9. Staged bench plan

### Stage 0 — Document and plan (before power)

- Record the exact part number, Denso model/FCC ID, hardware revision, and any QR/barcode labels.
- Photograph all sides, connectors, CID label, cord label, and PCB markings.
- Obtain the 2024 Crosstrek/Impreza STIS “Cockpit Display” and “Audio and Navigation System” wiring diagrams, not just the WRX analog.
- Identify whether the unit is non-premium (internal amp) or premium/Harman Kardon variant.
- Write down the fuse/current limit and the exact power-up sequence.

### Stage 1 — Visual inspection (no power)

- Check for corrosion, burnt components, liquid damage, cracked solder, loose shield cans, and damaged connector pins.
- Identify connectors i101/i102/i103, the CID connector, and any unpopulated headers/test pads.
- Locate the eMMC, SPI flash, SoC, Wi-Fi/BT module, and RTC backup battery.
- Look for UART/DBG/TP silkscreen and 4-pin headers. Photograph before probing.
- Check fuse continuity and reverse-polarity protection on the bench harness.

**Gate:** do not apply power until connector pinout and polarity are confirmed and the PSU is current-limited.

### Stage 2 — Power and basic boot

- Set PSU to **12.6 V**, current limit **2 A**, fuse 15 A.
- Connect +B and GND; verify polarity. Apply +B, wait, then IGN.
- Watch current; if it hits the 2 A limit immediately, remove power and inspect.
- Listen/look for boot indicators: display backlight, USB enumeration, relay clicks, Wi-Fi/BT beacon.
- If no boot, measure +B, IGN, and ground at the connector; check the bench harness before blaming the unit.
- Raise current limit only after confirming no short; record steady-state current.

**Gate:** stable current and no overheating for at least 5 minutes before connecting the CID.

### Stage 3 — Debug and observation

- Connect the CID and cord; confirm image, touch, and climate knob illumination.
- Connect UART pads if present; capture boot log at 115200 8N1 with a 3.3 V adapter.
- Connect CAN interface; start at 500 kbps, then 250/125; capture traffic.
- Connect a speaker; test audio at low volume.
- Note what works without CAN, DCM, camera, microphone, and antenna.

**Gate:** you have a repeatable boot log and a known-good power/display baseline before attempting dumps.

### Stage 4 — Dump

- Remove/read the eMMC; dump all partitions and boot areas; hash every image.
- Dump SPI flash twice; compare.
- Save a full filesystem-level backup of any accessible partitions.
- Label images with the unit’s part number, CIS/unit code, and date.
- Keep the original eMMC image read-only; work from copies.

**Gate:** hashes match and a second reader/attempt confirms the dump before any write.

### Stage 5 — Modify (only after a verified backup)

- Work on a copy, not the only eMMC.
- If rehosting in QEMU, use the community `subaru-denso-tools` package parser and the documented QEMU/KVM lab as a starting point, but verify the package group and MID/NAVI variant.[6][7]
- Do not modify the boot chain or security partitions until you can restore the original image.
- If the goal is only a user-space change, prefer an official USB update or a reversible filesystem change.

### Stage 6 — Recover

- If the unit still boots: use the official 2024 Crosstrek MID USB package with SSM5-R/Dealership Mode.[2]
- If it does not boot: restore the eMMC image, then SPI flash if needed; verify boot on the bench before reassembly.
- If the boot chain is signed or the eMMC is damaged: stop and use the Denso exchange/service route.
- After recovery, run a burn-in: 30–60 minutes with CID, audio at low volume, and CAN connected; check current, temperature, and touch.

## 10. What will not work standalone

- **No vehicle CAN:** climate, vehicle settings, steering-wheel controls, camera, and some audio/telematics behavior will be missing or degraded. Expect DTCs.
- **No DCM/LTE:** no FOTA, no STARLINK Safety/Security services, no eCall; DCM-related faults may be stored.[3]
- **No CID/cord:** no display, touch, or climate knobs; a CCU-only boot may be invisible.[4][5]
- **No antenna:** AM/FM and satellite radio will be poor or absent; the Sport is non-navigation, so no factory nav is expected.
- **No camera/microphone:** reverse camera and hands-free voice will not be fully testable.
- **No SSM5-R:** the official 2024 Crosstrek USB update may not be reachable because Dealership Mode is gated.[2]
- **No vehicle authentication:** do not assume a used CCU is plug-and-play in a car without checking configuration, DCM pairing, and VIN-related settings. There is no public evidence of an immobilizer lock, but the service manual’s configuration save/restore step is real.[12]

## 11. Confidence notes and open questions

**High confidence (vehicle-specific):** part numbers 86422FN64A, 86412FN450/451, 86458FN530; Denso CP1.5; separate CID/CCU/cord; 15 A AUDIO NAVI fuse; SSM5-R requirement for 2024 Crosstrek USB update; FOTA via DCM/subscription; QNX+Linux architecture on CP1.5; CarPlay MFi authentication chip dependency.

**Medium confidence (analogous):** exact CCU connector pin functions (verified on 2024 WRX CP1.5, not Crosstrek); Apollo Lake 1.8 GHz / 3 GB / 16 GB for the non-nav 11.6 unit (secondary transcription); presence of UART pads and SPI flash; physical eMMC package type.

**Not verified:** exact CAN bitrate and required frames for 2024 Crosstrek; UART pad locations, voltages, and baud; boot-mode straps; whether the CCU is component-locked to a VIN; standalone behavior of CarPlay/Android Auto without DCM; measured current draw of 86422FN64A; whether a plain USB recovery path exists outside Dealership Mode.

**Recommended next research (not started here):** obtain the 2024 Crosstrek/Impreza STIS “Cockpit Display” wiring diagram and “Control Module I/O Signal” table; compare 2024 Crosstrek and 2024 WRX i101/i102 pin tables; find a public board photo or FCC internal photo of the exact 86422FN64A; confirm the MID firmware package name and group version.

## Sources

[1] https://static.nhtsa.gov/odi/tsbs/2024/MC-10252495-0001.pdf — Subaru TSB 15-313-23R: 2024 Audio/Navigation & Power Amplifier Exchange Identification
[2] https://static.nhtsa.gov/odi/tsbs/2024/MC-11005620-0001.pdf — Subaru TSB 15-305-22R: Reprogramming Gen 4.5 Denso CP1.5 Infotainment Systems
[3] https://static.nhtsa.gov/odi/tsbs/2024/MC-11010908-0001.pdf — Subaru TSB 15-311-23R: FOTA Reprogramming for Denso Gen 4.5 via DCM
[4] https://static.nhtsa.gov/odi/tsbs/2025/MC-11013514-0001.pdf — Subaru TSB 15-321-24R: Center Information Display Assembly Design Change
[5] https://static.nhtsa.gov/odi/tsbs/2026/MC-11036813-0001.pdf — Subaru TSB 15-341-26: CID to CCU Cord Design Change
[6] https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation — Sparktour: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM
[7] https://github.com/sparkcyf/subaru-denso-tools — sparkcyf/subaru-denso-tools: CP1.5 simulation/debug tools
[8] https://subaruoutback.org/threads/denso-cp-1-5-software-thread-2023-2024-mys.549346 — SubaruOutback: Denso CP1.5 software thread (2023-2024 MY)
[9] https://www.praetorian.com/blog/instrumenting-an-automotive-module-for-bench-testing — Praetorian: Instrumenting an Automotive Module for Bench Testing
[10] https://www.techinsights.com/blog/deep-dive-teardown-denso-subaru-dnns091-ccu-86201an69a-automotive — TechInsights: Denso Subaru DNNS091 CCU teardown summary
[11] https://fccid.io/HYQDNNS124 — FCC ID HYQDNNS124: Denso Cockpit Control Unit (2021 filing)
[12] https://www.jdmfsm.info/Auto/Japan/Subaru/Impreza/2024/2024%20WRX%20Service%20Manual%20USDM/01%20Body%20and%20Electrical%20Wiring%20System%20-%20Wiring%20System.pdf — 2024 Subaru WRX Service Manual: Body & Electrical Wiring System (analogous CP1.5)
[13] https://www.startmycar.com/us/subaru/crosstrek/info/fusebox/2024 — 2024 Subaru Crosstrek fuse box diagram (AUDIO NAVI / AUDIO ACC)
[14] https://static.nhtsa.gov/odi/tsbs/2026/MC-11039393-0001.pdf — Subaru TSB 18-247-26: Cockpit control / microphone diagnostics (i101 connector)
[15] https://subaruparts.com/oem-parts/subaru-radio-86422fn64a — Subaru Radio 86422FN64A parts listing (2024 Crosstrek)
[16] https://reddit.com/r/subaru/comments/1old84j/infotainment_hardware_comparison_gen_4_vs_gen_5 — Reddit: Denso CP1/CP1.5 hardware comparison from 2026 Outback service manual
