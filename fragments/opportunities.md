# Capability and opportunity map — 2024 Crosstrek Sport, 11.6-inch STARLINK

**Scope:** 2024 Subaru Crosstrek Sport (U.S.), 11.6-inch center information display. Public research only; no purchases or vehicle changes. Research date: 2026-12-18.

**Baseline:** The Sport has the **CP1.5 Denso 11.6-inch Multimedia Plus** system, not the navigation "HIGH" unit. It has wireless Apple CarPlay and wireless Android Auto with full-screen view, six speakers, a Qi charger, USB-A and USB-C front ports, and optional 4G LTE Wi-Fi hotspot; navigation is not offered on Sport and is only a Limited option package (OP33).[1] The rear-vision camera is the only factory camera.[1] Heated seats are physical switches, and the All-Weather Package's windshield wiper de-icer is standard on Sport.[1][2]

## Bottom line

- **Best return, lowest risk:** current CP1.5 software, native shortcut/widget/profile setup, climate/de-icer customization, the built-in Diagnostics Recorder, and phone-based offline navigation.
- **Best hardware upgrade:** keep the factory head unit and add a plug-and-play amplifier/DSP behind it; replacing the head unit is not currently viable without losing HVAC and vehicle settings.[10][4]
- **Hard limits:** no documented third-party native app install, no custom wallpaper/theme engine, no factory navigation on Sport, no factory front camera or 360 view, no native dashcam recording, no user USB firmware flashing, and no public root/custom-ROM path for CP1.5.[1][3][5][8]
- **Do not touch:** airbags/SRS, seatbelt and safety chimes, steering, braking, immobilizer/keyless system, rear-camera safety function, or motion lockouts. Those are safety/legal boundaries, not "unlock" opportunities.

## Platform reality check

CP1.5 is a Denso "Cockpit Control Unit" (CCU) design: Intel x86/Apollo Lake hardware running a QNX Hypervisor/QNX Neutrino host with a Linux guest (Linux 4.9.52 in the analyzed 2024 package; ADIT Genivi6) that runs the HMI and network services.[8] A service-manual table posted for the 2026 Outback lists the 11.6-inch system around a 4-core 2.0 GHz Apollo Lake, 4 GB RAM, 64 GB storage, 1080×1920 display, Bluetooth 5.0, and dual-band Wi-Fi; exact 2024 Sport RAM/eMMC should be treated as unconfirmed until read from the vehicle.[16] The practical consequence is that **CPU, RAM, and eMMC are fixed**; meaningful "performance optimization" means software fixes, reducing what the unit is asked to do, and not adding load, not upgrading internals.

The infotainment is also tightly coupled to the car. Subaru's owner's manual warns that removing the genuine audio/navigation unit can disable the combination-meter display, rear-view image and guidelines, vehicle settings, climate control, and clock.[4] The HVAC controls and vehicle settings are integrated into the 11.6-inch screen, and aftermarket head-unit wiring exists but no current product retains those functions.[10]

## Ranked opportunity table

| Rank | ID | Opportunity | Feasibility | Risk | Reversibility |
|---:|---|---|---|---|---|
| 1 | P1 | Current CP1.5 software (dealer USB or FOTA) | High | Low–medium | Low (forward-only) |
| 2 | P2 | Native UI: shortcuts, widgets, profiles | High | Low | High |
| 3 | P3 | Climate, de-icer, seat-heater setup | High | Low | High |
| 4 | P4 | Diagnostics Recorder as a local black box | High | Low | High |
| 5 | P5 | Phone-based offline navigation | High | Low | High |
| 6 | P6 | Plug-and-play amplifier/DSP behind factory unit | Medium | Medium | High |
| 7 | P7 | Separate dashcam (front/rear) | High | Low | High |
| 8 | P8 | OBD live data/CVT temperature via phone projection | Medium | Medium | High |
| 9 | P9 | Telematics location-tracking disable (software) | High, if updated | Low–medium | High |
| 10 | P10 | Front-camera interface (aftermarket) | Medium | Medium–high | Medium–high |
| 11 | P11 | Wi-Fi hotspot and curated USB media | High | Low | High |
| 12 | P12 | Remote-start/climate automation via MySubaru | Medium | Medium | High |
| 13 | P13 | Dedicated OBD/CAN logger | Medium | Medium | High |
| 14 | P14 | CarPlay/Android "AI box" | Medium | High | High |
| 15 | P15 | CP1.5 firmware emulator/lab | Medium (skill) | Low (no vehicle) | N/A |
| 16 | P16 | Root/custom firmware on the car | Low / speculative | Very high | Low–none |
| 17 | P17 | Replace head unit with aftermarket | Low | Very high | Medium (restore OEM) |

---

## P1 — Bring CP1.5 to the latest software first

**What it changes:** Subaru's current CP1.5 bulletin (15-305-22R, revised 2026-08-20) lists updates through RC8/`205-280` for USB installation.[5] The latest revision addresses, among many items: home-screen icons reverting after rearrangement; shortcut icons such as AVH/VDC dimmed or unselectable; repeated CID reboots after quick ignition off/on; Bluetooth audio appearing to play with no sound; intermittent wireless Android Auto disconnects; rear-camera image disappearing when bright sunlight overexposes the top of the frame; and a new Settings option to disable telematics location tracking.[5] Earlier revisions also fixed widespread wireless CarPlay disconnects, reconnection failures, black screens, no-audio conditions, and CarPlay/Android Auto launch failures.[5]

**Evidence it applies:** The bulletin explicitly covers 2024 Crosstrek and says 2024 Impreza/Crosstrek/WRX require **SSM5-R** to enter the software-update setting in Dealership Mode.[5] FOTA is available only on MID/HIGH 11.6-inch units, not the dual-7-inch base unit, and requires a valid STARLINK Safety Plus subscription and active DCM.[6] FOTA uses its own version IDs; as of the 2026-07-15 FOTA bulletin, current FOTA versions run through `205-170`, while the USB repair file is `205-280`.[5][6]

**Dependencies:** DCM software must be updated before or with the CCU; Subaru warns that updating CP1.5 without reprogramming the DCM can cause infotainment failure.[5] Dealer USB path needs SDS/SSM5-R; FOTA path needs active DCM and subscription and 10–20 minutes download plus up to about 15 minutes installation.[5][6]

**Risks:** Interrupting installation can corrupt software and leave the CCU unable to boot; Subaru's own update instructions require the vehicle outside, engine running, in Park, parking brake set, and no USB devices connected.[6] Some radio presets and volume settings may reset after an update.[3] This is not a DIY USB flash: the files are distributed to retailers, and 2024 Crosstrek requires SSM5-R.[5]

**Reversibility:** Low. Subaru does not document user rollback; recovery is dealer/USB or CCU replacement.

**Validation:** Record `Settings > General > System Information` version before and after. Confirm the version is current for the chosen path (USB `205-280`, or a current FOTA ID), then test: 10 ignition cycles with wireless CarPlay/Android Auto, a 30-minute wireless drive, home-icon rearrangement followed by home-button exit, rear camera in direct sun, and the new telematics-tracking setting.[5][6]

---

## P2 — Native UI/UX: shortcuts, widgets, and driver profiles

**What it changes:** The 11.6-inch home screen supports shortcut icons, up to **four pages**, drag-to-reorder, and delete-by-drag; users can add shortcuts for specific phone numbers, radio stations, and functions.[3] The top information bar has up to five swipeable screens and three "favorite widgets," such as engine coolant temperature, engine oil temperature, average vehicle speed, accelerator opening ratio, and vehicle posture; these are selected under `Settings > General > Favorite Widgets`.[17][3] The Sport therefore already has a useful oil-temperature display and an off-road/diagnostics strip without any modification.

Driver profiles remember station presets, sound preferences, phone favorites, screen icons, and icon placement; profiles can be recalled manually or by the paired phone.[2] This is the clean way to give two drivers different shortcut layouts, radio presets, and sound settings without reapplying them every trip.

**Evidence and limits:** Subaru documents wireless CarPlay/Android Auto with **full-screen view**; there is no documented native side-by-side split between CarPlay and the Subaru UI, no custom wallpaper picker, and no theme engine.[1][3] The "split" is the persistent status bar and information bar above/below the native home screen, plus the climate strip; CarPlay fills the projection area. I found no official mechanism to add arbitrary widgets or third-party home-screen apps.

**Dependencies:** None beyond current software. Updating to the 2026 software avoids the known icon-reversion bug.[5]

**Risks:** Low. Too many shortcut pages can add distraction; keep primary driving functions on page one. Some shortcut availability depends on vehicle configuration; the 2026 bulletin specifically calls out AVH/VDC/SRH-type icons being dimmed in earlier software.[5]

**Reversibility:** High; drag/delete shortcuts and switch profiles.

**Validation:** Reorder shortcuts, press Home to exit edit mode, cycle ignition, and confirm positions persist; set the three favorite widgets and confirm they survive a profile switch and ignition cycle; verify profile recall restores radio presets and sound settings.[2][3][5]

---

## P3 — Climate, de-icer, and seat controls: use the built-in customization

**What it changes:** The 11.6-inch climate system has physical temperature up/down buttons, a customizable climate button (A/C, Max A/C, Auto, Recirculation, or SYNC), selectable airflow modes, and a persistent climate display area.[2] The rear-window defogger also activates the outside-mirror defogger and windshield wiper de-icer when equipped; it times out after about 15 minutes, but Subaru documents a continuous-operation customization via `Settings > Car`.[2] Sport has the wiper de-icer as standard.[1] Heated front seats are on separate physical HI/LO switches, not the touchscreen.[2]

**Why it matters:** This is a zero-risk convenience improvement for winter: one customizable climate button and a longer de-icer run can be set without touching the head unit software. The de-icer and heated seats are also not something to "hack" remotely; Subaru's connected-services API can start the engine and set climate, but remote heated-seat activation is ignored on Crosstrek.[14]

**Dependencies:** None; AWP/de-icer hardware must be present (standard on Sport per specification).

**Risks:** Low. Continuous de-icer/defogger operation is an OEM setting but can use more electrical power and may be unnecessary in mild conditions; use selectively. Recirculation should not be left on long enough to fog the windshield.[2]

**Reversibility:** High.

**Validation:** Press the rear defogger and confirm the de-icer activates; toggle continuous operation, cycle ignition, and confirm it persists; cycle the customizable button through its choices; confirm both seat heaters work on HI/LO/off.[2]

---

## P4 — Use the built-in Diagnostics Recorder as a local black box

**What it changes:** Dealership Mode includes a **Diagnostics Recorder** that can record system data for approximately the last 14 days, expanded to 28 days on systems with the latest software, and export it to a USB drive.[7] Subaru's procedure says the most common way to mark an event is to press the front defroster at least four times; the exported folder is `CP1CCU_DREC`, and the USB drive should be NTFS (FAT32 if transfer fails).[7] This is a genuinely useful local event logger for intermittent CarPlay drops, reboots, black screens, audio failures, or sensor-related head-unit complaints.

**Evidence and limits:** This is an official Subaru diagnostic workflow, not a general CAN data-acquisition system. It captures CCU/head-unit event and diagnostic data, not arbitrary high-rate CAN channels. The current bulletin also notes that when exporting CCU logs from Dealership Mode, the progress bar may appear not to advance for about the first minute.[5]

**Dependencies:** Dealer Mode access; a dedicated USB 2.0/3.0 flash drive of 4 GB or more, NTFS-formatted; enough ignition-on time.[7]

**Risks:** Medium-low. Navigating Dealer Mode exposes high-consequence functions such as Memory Initialization and Software Update; stay out of those unless following the exact procedure. Clearing recorded data before confirming the USB copy destroys the evidence. The log can contain personal information such as paired phone numbers, so treat the export as sensitive.[4][7]

**Reversibility:** High, apart from deleted logs.

**Validation:** Start recording, mark a known event with four defroster presses, stop recording, export to USB, and confirm a non-empty `CP1CCU_DREC` folder with timestamps spanning the test. Verify the event marker appears in the exported data if the tool exposes it. Do not clear the recorder until the file is copied to a computer.

---

## P5 — Dealer Mode and Factory Mode: diagnostics, not "developer settings"

**What it changes:** Dealership Mode is the official self-check screen. Subaru describes it as providing system operation status, the Diagnostics Recorder, system information/software version, device checks, and software-update functions.[7][5] Entry on this platform is documented as **press and hold the right-side temperature up/down buttons, press the Tune/Scroll knob six times, then release**.[5] For 2024 Crosstrek, the software-update item requires SSM5-R; choosing Memory Initialization resets all settings to factory default.[5]

A separate **Factory Mode** is reported in community videos to expose live battery voltage, camera-adjustment screens, audio diagnostics, microphone testing, and possibly rear-camera display while driving; the reported gesture is holding both temperature buttons while pressing the Volume knob twice.[24] I did **not** find a Subaru service document for that gesture or a 2024 Crosstrek-specific feature list, so treat this as community-reported rather than confirmed.

**Dependencies:** None for read-only screens. Software update needs SSM5-R. Factory Mode camera calibration should require the Subaru service procedure and targets.

**Risks:** Medium for Dealer Mode, higher for Factory Mode. Memory Initialization wipes settings. Camera calibration changes can misalign the rear-view guidelines, which are a safety aid. "Rear camera while driving" is a distraction and may conflict with the intended motion lockout; do not treat it as a normal feature.

**Reversibility:** Dealer Mode read-only: high. Memory Initialization: settings lost, recoverable by reconfiguring. Camera calibration: low without returning to a proper calibration procedure.

**Validation:** Confirm software version matches `System Information`; check microphone level changes when speaking; compare displayed battery voltage with a multimeter; do not alter camera calibration without a service target and before/after reference photos.

---

## P6 — Offline navigation: use the phone, not a nav retrofit

**What it changes:** The Sport's 11.6-inch unit is the **Multimedia Plus** system; navigation is not offered on Sport and is only a Limited option (OP33).[1] Apple CarPlay and Android Auto can run maps from the phone, including downloaded offline maps, so the practical offline-navigation path is: download regional maps in Apple Maps/Google Maps on the phone, then project via wireless CarPlay/Android Auto.[1][3] This keeps the car's screen but stores maps and routing offline on the phone.

**Why not retrofit:** The 11.6-inch MID and HIGH (navigation) units have different software branches and features.[5] There is no documented Subaru field procedure to add navigation to a Sport, and no map license/SD card path for this generation. A used HIGH unit would still need DCM/configuration compatibility and a map license; that is not a supported upgrade.

**Dependencies:** A phone with offline maps and enough storage; wireless projection; GPS reception (phone).

**Risks:** Low. Offline maps lack live traffic; phone overheating or low storage can interrupt navigation; voice routing may differ from online mode. Do not use phone navigation in a way that requires handheld operation while driving.

**Reversibility:** High (delete offline maps, disable projection).

**Validation:** Put the phone in airplane mode, start a route between two known points, and confirm map display, turn guidance, and recalculation. Repeat with the car parked first, then on a familiar route with a passenger.

---

## P7 — Audio: keep the factory head unit; add clean amplification/DSP behind it

**What it changes:** Sport has six speakers and no external factory amplifier; the Harman Kardon 10-speaker/432-watt-equivalent amplifier system is a Limited option.[1] Factory sound customization is a 3-band equalizer plus balance/fader; there are no documented third-party equalizer or DSP pages on the head unit.[3] A plug-and-play amplifier kit can sit between the factory radio and the speaker harness; Beat-Sonic lists its ENA-3S1 for 2024–2027 Crosstrek and requires the **VAZ-A02K** module on 2024+ vehicles without Harman Kardon.[11] The kit adds a dedicated line-level subwoofer output and remote turn-on, retains the factory head unit, screen, steering controls, and camera, and is described as reversible.[11]

**Evidence it is technically viable:** AutoHarnessHouse confirms the tablet radio's 38-pin connector carries backup camera, steering-wheel control, and CAN, while speakers/power are on separate 10-pin and 6-pin connectors; this is a harness-integration platform, not a fiber-only system.[10] Beat-Sonic documents the radio-out/harness-in installation and the need for the VAZ module on 2024+ non-HK cars.[11] A separate DSP amp is the alternative if channel-specific EQ/time alignment is wanted, but tuning is then a real calibration job.

**Dependencies:** Vehicle-specific harness and VAZ-A02K; amplifier/DSP with high-level or line-level input; power and ground at the specified fuse rating; a qualified installer; optional sound deadening and speaker upgrades.

**Risks:** Medium. Trim removal and tight dash space; alternator whine or ground loops; incorrect gain causing distortion or speaker damage; added current draw and possible battery drain; warranty exposure if wiring is modified or a fault is caused. The DCM is in the front-speaker/audio path on this platform, so installers must preserve that path rather than bypass it inadvertently.[10][15] There is no evidence that a generic amplifier is "plug and play" without the correct harness/module.

**Reversibility:** High if using the plug-and-play harness and no wires are cut; lower if a shop splices or taps factory wiring.

**Validation:** Before/after acoustic measurement (REW or similar) at the driver's head position; check for clipping at target volume; listen for noise with engine off and engine running; confirm all six channels and fader/balance work; scan for DTCs; check battery voltage and quiescent current; confirm remote turn-on and sub output. For a DSP, verify crossover, polarity, and time alignment before final gain setting.

---

## P8 — Front camera: possible only through an aftermarket interface, with caveats

**What it changes:** The factory system has a rear-vision camera only.[1] NAViKS sells an NK-4100 interface specifically listed for 2024–2026 Crosstrek 11.6-inch screens; the vendor says it adds a front/trailer camera input, triggers the front view by pressing the front-defroster button twice or holding the steering-wheel hang-up button for 5–7 seconds, and can show the front view for 7 seconds after reverse.[12] It also includes a **motion-lockout bypass** that enables passenger access to navigation/CarPlay/Android Auto menus while moving.[12]

**Evidence and limits:** This is a vendor claim, not a Subaru service procedure; I did not find independent test data for the 2024 Crosstrek. AutoHarnessHouse separately says newer 11-inch Subaru front cameras must be displayed on the multifunction display (or require other arrangements), which shows the integration is not trivial.[10] The camera itself is not included.[12]

**Dependencies:** A compatible automotive front camera; the vehicle-specific harness; dash disassembly; a source of camera power; careful routing.

**Risks:** Medium-high. The motion-lockout bypass is a legal and distraction risk: it defeats a deliberately engineered restriction, and many jurisdictions restrict video or certain interactions in view of the driver.[4] Using the defroster button as a camera trigger could surprise a driver or conflict with climate operation. Front-camera switching must not override the reverse camera when reversing, and any splicing error can affect camera/vehicle circuits. Warranty exposure is possible.

**Reversibility:** Medium-high if the interface is a harness and no factory wires are cut; lower if configuration or wiring is modified. Ask the vendor explicitly whether a version without motion-lockout bypass is available; if the bypass is integral, I would not recommend it for a daily driver.

**Validation:** Parked test: reverse priority, front trigger, return to previous screen, defroster still works. Check for DTCs and camera guidelines. On a closed lot, confirm the front image does not obscure or delay the reverse image. Do not test motion-bypass features on public roads.

---

## P9 — Dashcam: separate, integrated-looking, not head-unit recording

**What it changes:** Subaru's 11.6-inch system has no documented dashcam recording or front-camera recording function; the rear camera is a backup aid.[1] Fitcamx sells a vehicle-specific dashcam for the 2024–2026 Crosstrek that replaces the rearview-mirror housing trim and offers front 1440p/4K and optional rear 1080p recording with a phone Wi-Fi app.[13] This is the clean, reversible way to get recording without touching the head unit or factory camera.

**Dependencies:** Vehicle-specific housing; power from a fuse tap or OBD harness; optional rear camera cable; a parking-mode strategy with low-voltage cutoff. A phone is needed for configuration or clips.

**Risks:** Low-medium. Mounting near the mirror must not obstruct the EyeSight camera or windshield view; cable routing around the A-pillar must not interfere with side-curtain airbags. Parking monitoring can drain the 12 V battery if not correctly cutoff; OBD-powered accessories are explicitly discouraged by Subaru's owner's manual.[4] Heat can affect dashcams; use a high-endurance card.

**Reversibility:** High; remove housing and harness.

**Validation:** Record front and rear clips, verify timestamp and GPS if used, confirm loop recording and emergency lock, check the parking-mode cutoff, and scan for battery drain. Verify the mirror housing and trim fit without obstructing the mirror, lights, or camera.

---

## P10 — Vehicle data: native widgets plus OBD for CVT temperature

**What it changes:** Native: oil temperature and coolant temperature can be assigned to the top bar; vehicle posture, steering angle, running condition, and X-MODE status are available on the Car Info/Driving Statistics screen; TPMS is in the combination-meter display, not the 11.6-inch head unit.[17][2] Not native: CVT fluid temperature, CVT ratio, torque-converter slip, and many module-specific PIDs.

For those, a Bluetooth OBD-II adapter plus a Subaru-aware phone app is the realistic path. OBDb's Crosstrek PID set includes continuously variable transmission temperature and engine oil temperature.[19] ActiveOBD explicitly supports Subaru MY2012+.[20] OBDLink documents Android Auto live-data support for its app on Android.[21] Some iPhone CarPlay OBD apps also exist, but CarPlay category support and app behavior change by iOS version, so treat CarPlay gauges as experimental; Android Auto has a clearer documented path.[21]

**Dependencies:** Compatible ELM327/Bluetooth adapter (OBDLink MX+ or similar); a Subaru-capable app; phone; for Android Auto, the OBDLink app and a supported adapter; for CarPlay, verify the specific app's current CarPlay support.

**Risks:** Medium. Subaru's owner's manual warns that unauthorized devices on the OBD-II connector may adversely affect vehicle systems, including safety systems, may drain the battery, and may not be covered by warranty.[4] A permanently connected adapter can keep a CAN bus awake. Wireless CarPlay/Android Auto already uses Wi-Fi/Bluetooth; adding another radio can cause contention. Do not use live gauges as a substitute for warning lights or maintenance intervals.

**Reversibility:** High; unplug the adapter and remove the app.

**Validation:** Compare OBD coolant and oil temperatures against the native top-bar widgets at steady state; confirm CVT temperature rises plausibly from cold and stabilizes; check battery voltage/key-off sleep current; drive a familiar route and confirm no connection drop.

---

## P11 — Telematics privacy: use the software toggle; understand the hardware bypass

**What it changes:** The 2026 CP1.5 update adds a Settings operation to disable vehicle location tracking via telematics services; Subaru says it works with the DCM and will not appear unless both DCM and CCU software support it.[5] This is the lowest-risk privacy control because it is an official setting and can be reversed. It will not necessarily disable all telematics functions; validate exactly what remains.

**Hardware bypass:** AutoHarnessHouse sells AHH-7747B for 2015–2025 Crosstrek models with the red SOS button; it allows removal/disconnection of the DCM while keeping the front speakers and OEM Bluetooth microphone working.[15] The DCM sits on the same frame as the head unit and is in the front-speaker path.[15]

**Risks of hardware bypass:** This is not a casual privacy tweak. It removes or disables SOS emergency assistance, automatic collision notification, enhanced roadside assistance, remote start, and FOTA; it may set DTCs and is not a five-minute reversal. AutoHarnessHouse itself says restoring service later is not quick.[15] For most owners the software toggle is the correct first step; the hardware bypass is only for someone deliberately willing to give up connected safety services.

**Dependencies:** Software toggle requires current DCM + CCU software.[5] Hardware bypass requires radio/DCM removal and the correct variant; installers should confirm 2024 wiring.

**Reversibility:** Software toggle high; hardware bypass medium-low (plug-in, but service reactivation and reassembly).

**Validation:** Software: confirm the Settings item appears, toggle it, and check whether MySubaru locate/vehicle-status functions change. Hardware: front speakers and microphone work, no warning lights, SOS/telematics indicators behave as expected (they will not provide service); do this only with full acceptance of lost services.

---

## P12 — Remote start and climate automation: MySubaru API, unofficial route

**What it changes:** 2024 Crosstrek remote engine start with climate control is a STARLINK Safety and Security Plus service through the MySubaru app, subscription required.[2][23] The open-source `subarulink` project supports 2023–2025 generation vehicles and exposes status, lock/unlock, lights, horn, locate, and remote start/stop, with climate presets; it is intended for Home Assistant or standalone automation.[14] This can turn remote start into a scheduled or condition-based workflow (for example, precondition before a recurring departure) without touching the head unit.

**Dependencies:** Active MySubaru subscription (Safety & Security Plus); MySubaru account and 2FA; a server or Home Assistant instance; cellular coverage at the vehicle.

**Risks:** Medium. Subaru has no official public API; the library is based on analysis of the Android app and may break at any time.[14] Credentials must be secured. Aggressive polling can drain the battery; sensor data is stale except at ignition-off or requested updates; door/window states may be unknown or wrong. Remote climate options vary by model, and Crosstrek front heated seats cannot be activated remotely.[14] Remote start has obvious safety requirements: vehicle in Park, parking brake, adequate ventilation, never in a closed space.

**Reversibility:** High; stop polling, remove integration, revoke credentials/password.

**Validation:** Compare a MySubaru app remote start and a `subarulink` remote start; confirm climate preset applies; confirm stop works; monitor 12 V battery and avoid polling more often than needed; check that the vehicle is parked and ventilated during every test.

---

## P13 — Dedicated OBD/CAN logger: the honest "data logger" path

**What it changes:** The Diagnostics Recorder (P4) is an event log, not a high-rate data logger. If the goal is long-duration CAN/SSM telemetry (CVT temperature, throttle, AWD, etc.), the practical route is a separate Raspberry Pi/PiCAN or commercial logger on the OBD connector, not code on the head unit. OBDb provides a Crosstrek PID map including CVT temperature and other module parameters.[19] The `autopi` project is an example of a Raspberry Pi Subaru logger using a PiCAN3 and Subaru SSM protocol, with OBD-II fallback.

**Dependencies:** Pi/logger, CAN interface, storage, switched power, mount; knowledge of CAN/SSM and safe logging. Read-only listening only.

**Risks:** Medium. Same OBD warning from Subaru: unauthorized devices can affect safety systems, drain the battery, and affect warranty.[4] A logger that writes CAN frames is much riskier than one that only listens; do not transmit. SD-card corruption and heat are practical issues. This does not integrate with the head-unit display except through a separate phone/tablet.

**Reversibility:** High; unplug and remove.

**Validation:** Log a known drive, compare coolant/oil/CVT values with the native widgets and a second scan tool, verify timestamps and sample rate, check key-off current, and confirm no DTCs.

---

## P14 — CarPlay/Android "AI box": capability with a compliance trap

**What it changes:** A CarPlay/Android Auto media box plugs into the USB port and presents itself as a phone aftermarket receiver, running Android apps (video, browsers, offline maps, local media) on the 11.6-inch screen. Vendors sell versions advertised for 2023–2025 Subaru 11.6-inch systems with wireless CarPlay/Android Auto and Android OS.[25]

**Why it is attractive:** It would add offline map apps, local media, and video that the factory system cannot run natively, without changing the head unit.

**Risks:** High. Video-in-motion is illegal or restricted in many jurisdictions; the factory system deliberately locks out video while driving.[4] The box sits in the phone-projection path and may add latency, audio-routing glitches, or disconnect/reconnect problems, especially given CP1.5's known wireless-projection sensitivity.[5] It may require a motion-bypass, which is a separate legal/liability problem. USB power budget, heat, and security of an unknown Android device are also issues. This is not a daily-driver recommendation.

**Reversibility:** High (unplug).

**Validation:** Bench-test parked only; verify audio routing, phone-call handoff, reverse-camera override, and no interference with wireless CarPlay/Android Auto. Do not enable video for the driver while moving.

---

## P15 — CP1.5 firmware lab: research without risking the car

**What it changes:** Nothing on the vehicle. A public 2024 CP1.5 update package (`FM1WMM073-980` in the analyzed sample) can be unpacked and booted under QEMU/KVM as a Linux guest; the QNX host and nested Linux environment can also be built with some effort.[8] The researcher got the factory `carplayd` service to answer an RTSP OPTIONS request in the lab, using an MFi authentication-chip stub.[8] The companion `subaru-denso-tools` repository publishes unpacking and lab scripts.[9]

**Why it matters:** This is the only responsible place to study UI assets, service behavior, logging, boot flow, or a hypothetical customization. It gives a realistic development target without bricking a $40k vehicle or touching safety systems.

**Dependencies:** Linux/KVM host (nested virtualization for the QNX route), roughly 25 GiB free disk, the public firmware package, Python/QEMU tools, and significant embedded-Linux skill.[8][9]

**Risks:** Low for the vehicle (none), but legal/IP and malware-handling caveats apply to firmware packages; do not deploy unsigned or modified images to the car. The lab does not prove that a modified image can pass the car's boot/authentication chain.

**Reversibility:** N/A (off-vehicle).

**Validation:** Boot the factory kernel/rootfs to a shell; enumerate services; get `carplayd` to answer RTSP in the lab; collect logs/core dumps; compare configurations against the public package. Treat any UI prototype as lab-only until a signed deployment path exists.

---

## P16 — Root/custom firmware on the live unit: not a current opportunity

**What it changes:** Hypothetically, root would allow custom UI, a local data logger, or service changes. In practice, CP1.5 is a QNX-hypervisor + Linux system with an MFi authentication chip and a signed/validated update process; the 2026 bulletin also says update security was strengthened.[8][5] I found no public exploit, root procedure, or custom-ROM project for CP1.5. The older 2018-era Subaru QNX research is a different Harman platform and should not be assumed transferable.

**Risks:** Very high. Bricking the CCU, losing climate/camera/vehicle settings, disabling safety functions, warranty loss, and potential legal exposure. A failed exploit can leave the car without HVAC or camera controls.

**Reversibility:** Low to none without a bench backup and recovery method.

**Validation:** Only on a spare unit on a bench, with a recoverable boot image; never on the daily driver. Treat any claim of a live root as unverified until reproduced from a trusted source.

---

## P17 — Replacing the head unit: technically wired, functionally a bad idea

**What it changes:** Aftermarket wiring adapters exist, but the factory 11.6-inch unit owns HVAC, vehicle settings, camera, clock, and seat-heater/climate integration; no current aftermarket kit retains those functions.[10] Subaru explicitly warns that removing the genuine audio/navigation unit can make the combination-meter display, rear-view image/guidelines, vehicle settings, climate control, and clock inoperable.[4]

**Risks:** Very high. Loss of climate control and safety camera display; airbag/vehicle settings integration; warranty; legal compliance. The aesthetic and integration gain is small compared with the loss.

**Reversibility:** Medium if the OEM unit and connectors are preserved, but the vehicle is compromised while the aftermarket unit is installed.

**Validation:** Not recommended. If evaluated at all, do it as a bench exercise, not a vehicle modification.

---

## What not to touch

- **Airbags/SRS, seatbelt pretensioners, occupancy sensors, and safety chimes.** Do not disable, rewire, or code out. These are federally regulated safety systems and are outside any infotainment benefit.
- **Steering, braking, stability control (VDC), X-MODE logic, and throttle mapping.** The head unit can display or toggle some settings, but do not alter the underlying control modules or CAN messages.
- **Immobilizer/keyless access and the DCM's SOS path.** A head-unit mod must not interfere with starting, locking, or emergency call functions.
- **Rear-vision camera and its guidelines.** Federal Motor Vehicle Safety Standard 111 requires rear visibility systems on new vehicles; disabling or degrading the camera/display is a safety and compliance issue.[18] The owner's manual ties the camera to the factory head unit.[4]
- **Motion lockouts and "video in motion."** Removing a lockout can violate state law and creates a distraction hazard; Subaru's manuals repeatedly warn not to operate the system while driving.[3][4]
- **OBD/CAN writes and unauthorized bus devices.** Subaru warns unauthorized OBD devices may affect safety systems, drain the battery, and void warranty coverage for resulting damage.[4] Read-only logging is the defensible use.

## Verification plan (vehicle-level, no tools required)

1. **Baseline:** Photograph `Settings > General > System Information`; record current software, DCM version if shown, and all profile/display settings.
2. **UI:** Arrange four shortcut pages and three favorite widgets (oil, coolant, accelerator/posture); switch profiles and cycle ignition three times; confirm persistence.
3. **Climate:** Confirm the customizable button choices, rear-defogger/de-icer behavior, and continuous-operation setting; verify seat heaters on HI/LO/off.
4. **Recorder:** Enter Dealer Mode, enable Diagnostics Recorder, mark an event with four defroster presses, export to NTFS USB, and inspect the `CP1CCU_DREC` folder on a computer.
5. **Projection:** With the phone in airplane mode, test offline map routing through CarPlay/Android Auto; then test wireless reconnect over 10 ignition cycles.
6. **Audio:** Before installing an amplifier, measure the factory response and note the exact harness/connector configuration; after installation, repeat the same measurement and check for noise/clipping/DTCs.
7. **Privacy:** After the current software, look for the telematics location-tracking setting; record the exact menu path and test whether MySubaru locate changes.
8. **Anything experimental:** Keep a stock backup of settings, avoid cutting factory wires, and do bench testing before vehicle installation.

## Sources

[1] 2024 Crosstrek Product Specifications — https://www.sube.net/media/wysiwyg/landing_pages/crosstrek/2024_Crosstrek_Specifications.pdf
[2] 2024 Crosstrek Getting Started Guide — https://static.oemdtc.com/OwnerManual/MSA5B2407A.pdf
[3] 2024 Crosstrek STARLINK Owner Manual — https://static.oemdtc.com/OwnerManual/MSA5M2419A.pdf
[4] 2024 Crosstrek Owner Manual — https://techinfo.subaru.com/stis/doc/ownerManual/MSA5M2407A_STIS-Opt.pdf
[5] TSB 15-305-22R rev 08/20/26 — https://static.nhtsa.gov/odi/tsbs/2026/MC-11036803-0001.pdf
[6] TSB 15-311-23R rev 07/15/26 — https://static.nhtsa.gov/odi/tsbs/2026/MC-11035631-0001.pdf
[7] TSB 15-304-22R rev 03/18/25 — https://static.nhtsa.gov/odi/tsbs/2025/MC-11016206-0001.pdf
[8] Sparktour CP1.5 QEMU/KVM analysis — https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation
[9] subaru-denso-tools — https://github.com/sparkcyf/subaru-denso-tools
[10] AutoHarnessHouse tablet radio options — https://autoharnesshouse.com/subaru-install/tablet
[11] Beat-Sonic Subaru upgrade guide — https://www.beatsonicusa.com/pages/subaru-wrx-crosstrek-upgrade-guide
[12] NAViKS NK-4100 front camera interface — https://naviks.com/i-24078639-2024-2026-subaru-crosstrekstarlink11-6-screenfront-camera-trailer-camerainterface-motion-lockout-bypass.html
[13] Fitcamx 2024-2026 Crosstrek dashcam — https://fitcamx.com/collections/for-subaru/products/fitcamx-dash-cam-for-subaru-crosstrek-2024-2026
[14] subarulink — https://github.com/G-Two/subarulink
[15] AutoHarnessHouse Starlink bypass plug — https://autoharnesshouse.com/69018.html
[16] Reddit: CP1/CP1.5 hardware comparison from service manual — https://www.reddit.com/r/subaru/comments/1old84j/infotainment_hardware_comparison_gen_4_vs_gen_5
[17] Get to Know the Center Information Display — https://pictures.dealer.com/benedictsubarusoa/1453703a0a0e09a722688c66ca422f79.pdf
[18] 49 CFR 571.111 Rear Visibility — https://www.ecfr.gov/current/title-49/part-571/section-571.111
[19] OBDb Subaru Crosstrek PID set — https://github.com/OBDb/Subaru-Crosstrek/blob/main/signalsets/v3/default.json
[20] ActiveOBD app — https://play.google.com/store/apps/details?id=com.activeobd.app&hl=en
[21] OBDLink Android Auto settings — https://support.scantool.net/support/solutions/articles/43000714809-get-started-with-settings
[22] 2024 Crosstrek brochure — https://www.subaru.com/content/dam/subaru/downloads/pdf/brochures/2024/MY24_CTK_Brochure.pdf
[23] MySubaru Connected Services plans — https://www.subaru.com/owners/starlink/safety-security.html
[24] Mike Biker Canada: Factory Mode and Dealer Mode — https://www.youtube.com/watch?v=qXVgwhs7WV8
[25] App2Car WS AI Box for Subaru 2024+ — https://smartworldcompany.com/products/app2car-ai-box-for-subaru-2024-wireless-carplay-android-auto-upgrade-with-android-os
