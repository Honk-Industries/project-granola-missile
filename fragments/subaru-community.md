# Subaru community RE / modification survey — STARLINK & 11.6" dual-screen units

**Project:** Granola Missile — 2024 Subaru Crosstrek Sport, 11.6" STARLINK
**Research date:** 2026-12-18
**Method:** web_search, web_extract, GitHub CLI (`gh search repos`, `gh api`), direct clone/inspection of public repos, PullPush Reddit archive API for threads whose live pages were bot-blocked (403).
**Evidence rules used here:** "Verified artifact" = inspected in a repo or fetched document. "Official" = Subaru/NHTSA service bulletin. "User report" = Reddit/forum post, unverified and potentially wrong. No live-vehicle testing performed.

---

## 0. Bottom line

- The 2020–2026 11.6" unit is **not** a Harman/Android head unit in the sense the 2017–2019 jailbreak community used. Subaru's own service literature calls it **Denso Gen 4 / Gen 4.5 "Cockpit One" (CP1 / CP1.5)**: a **Cockpit Control Unit (CCU)** plus an 11.6" Center Information Display (CID). [Official]
- **No public, demonstrated root/jailbreak exists for the CP1/CP1.5 11.6" units** in what this survey found. Every concrete 11.6" hacking thread ends in "nobody has published this" or is redirected to phone-side Android Auto workarounds. [User reports + absence of evidence]
- The only concrete CP1.5-oriented RE tooling found is **`sparkcyf/subaru-denso-tools`** (created 2026-10-20): it unpacks the big-endian `ALLUPD` package, verifies `HASHLISTEX.DAT`, rebuilds a **QNX** `imagefs` boot image for an **offline QVM lab**, and includes serial-console and RTSP probe helpers. It has no README and no published write-up; it is tooling, not a jailbreak.
- Pre-11.6 work is much stronger: **CVE-2018-18203** and `sgayou/subaru-starlink-research` for 2017–2019 Harman/QNX units (signature-check bug + official-update repackaging), and `ardabada/subaru-starlink` for Gen2 app patching. None of this is demonstrated on CP1/CP1.5.
- A recurring community workaround is **not head-unit modification at all**: sideload Android Auto apps on the phone (CarStream/Fermata), because the factory unit already supports AA/CarPlay. [User reports]

---

## 1. Platform identification (official)

### 1.1 Gen 4 CP1 = CCU + CID, Denso
**Source:** Subaru Service Bulletin 15-259-20R, "Denso Gen 4 Cockpit One (CP1) Infotainment System Operating TIPS", NHTSA PDF, 2023 revision of 2020 bulletin.
URL: https://static.nhtsa.gov/odi/tsbs/2023/MC-10233901-0001.pdf
Exact quotes:
> "This new Gen 4 head unit containing audio and navigation features, is also referred to as Cockpit One (CP1) Infotainment system."
> "The new system consists of two modules: a Cockpit Control Unit (CCU) and, either a dual 7” display audio unit (“Base”), an 11.6” display audio (“Mid”) or 11.6” display audio / navigation (“High”) system also known as the Center Information Display (CID)."

**Why it matters for RE:** the thing people call "the screen" is a display; the compute/radio/telematics box is the CCU. This matches the Reddit reply "its not considered an infotainment screen, its a cockpit control unit." (see 5.1). Community implication: an attack surface on the CID may not be the CCU, and vice versa.

### 1.2 Gen 4.5 CP1.5 and model coverage
**Source:** Subaru Service Bulletin 15-305-22R, "Reprogramming File Availability for Optimization of Gen 4.5 Denso CP1.5 Infotainment Systems", NHTSA PDF, revised 02/26/24.
URL: https://static.nhtsa.gov/odi/tsbs/2024/MC-10251104-0001.pdf
Exact quotes:
> "SUBJECT: Reprogramming File Availability for Optimization of Gen 4.5 Denso CP1.5 Infotainment Systems"
> "APPLICABILITY: 23-24MY Outback/Legacy Models (including Wilderness models) 23-24MY Ascent Models 24MY Impreza 24MY Crosstrek 24MY WRX"
> "ATTENTION: For Impreza/Crosstrek 24MY and WRX 24MY it is required to use SSM5-R to access Software Update setting in Dealership Mode Menu."

**Source:** Subaru Service Bulletin, Gen 4.5 CP1.5, NHTSA PDF, 2025.
URL: https://static.nhtsa.gov/odi/tsbs/2025/MC-11023507-0001.pdf
Exact quote:
> "APPLICABILITY: 23-25MY Outback/Legacy Models (including Wilderness models) 23-25MY Ascent Models 24-25MY Impreza 24-25MYCrosstrek (including Wilderness models) 24-25MY WRX 25MY Forester"

**Interpretation (label: inference from official docs):** a 2024 Crosstrek Sport's 11.6" mid unit is Denso CP1.5 (no nav on Sport; "Mid" = 11.6" audio). The "Sport" trim is not explicitly named in the bulletin applicability lists, which are carline-level.

### 1.3 "Dealership Mode" entry combo (official)
**Source:** NHTSA TSBs for CP1/CP1.5, e.g. 15-305-22R (2024) and program bulletin WRC-24 (2025).
URLs:
- https://static.nhtsa.gov/odi/tsbs/2024/MC-10251104-0001.pdf
- https://static.nhtsa.gov/odi/tsbs/2025/MC-11013531-0001.pdf
Exact quote (both):
> "PRESS and HOLD the RIGHT-side temperature control buttons (both up and down) and press the Tune / Scroll knob 6 times then release all to display the Dealership Mode Menu."
Related (from WRC-24, same PDF):
> "After access the Dealership Mode, go to Product Information and check the part number of the CCU."

**Source:** 2025 warranty-extension bulletin, NHTSA PDF.
URL: https://static.nhtsa.gov/odi/tsbs/2025/MC-11013535-0001.pdf
Exact quote:
> "Qualifying repairs under the Warranty Extension include a failure in the applicable head unit resulting in a black or blank screen, a loss of audio, repeated rebooting, or/and inability to use one of the following features: CarPlay/Android Auto, Navigation, Bluetooth, or touch screen operation."

**Older Gen 3 hidden menus (user report, for contrast):** r/subaru "2018 Radio Hidden Menus" (2017-12-26).
URL: https://www.reddit.com/r/subaru/comments/7fi202/2018_radio_hidden_menus/
Exact quote (search snippet; user report):
> "Access this menu by going to ACC mode (by turning key or pressing push button once with foot off the brake), holding HOME button while pressing TUNE button 6 times."

### 1.4 Update package name and diagnostics logging (official)
**Source:** Subaru Service Bulletin 15-261-20, March 2020, NHTSA PDF.
URL: https://static.nhtsa.gov/odi/tsbs/2020/MC-10173116-0001.pdf
Exact quote:
> "Copy ONLY “ALLUPD-NAVI.pkg” then paste (or click / drag) it to the “clean” USB flash drive as listed (Removable Disk) in the directory."

The 2020–2022 CP1 community firmware-history thread also documents a USB log export path:
URL: https://www.subaruoutback.org/threads/2020-2022-model-year-gen-4-denso-cp1-infotainment-firmware-history-reference.537998/
Exact quote (quoting Subaru update notes, posted by forum user):
> "When getting CCU USB logs at the Diagnostics Recorder screen in the Dealership Mode, it was necessary to turn off \"Begin Recording\" to \"Export Data to USB.\""

---

## 2. Gen 1–3 Harman jailbreak (pre-11.6; the only mature public work)

### 2.1 `sgayou/subaru-starlink-research` — CVE-2018-18203
**Repo:** https://github.com/sgayou/subaru-starlink-research
**Metadata (gh api, 2026-12-18):** 601 stars. Could not retrieve created_at in this pass.
Exact quotes (repo description / README, via search result):
> "Subaru StarLink persistent root code execution."
> "Rooting the latest generation of Harman head units running on newer Subaru vehicles."
> "A vulnerability in the update mechanism of Subaru StarLink head units 2017, 2018, and 2019 may give an attacker (with physical access to the vehicle's USB ports) the ability to rewrite the firmware of the head unit."
> "This vulnerability is due to bugs in the signature checking implementation used when verifying specific update files."

**Technical write-up (fork `bhass1/subaru_starlink_research`, doc/README.md):**
URL: https://github.com/bhass1/subaru_starlink_research/blob/master/doc/README.md
Exact quotes:
> "Back in June, I purchased a new car: the 2018 Subaru Crosstrek."
> "To root any 2017+ Subaru StarLink head unit, an attacker needs the following to generate valid update images: 1. A Subaru head unit with serial and USB port access. 2. The encryption keys for the update files. 3. An official update."
> "4. Physical access to the vehicles USB ports."
> "Use the QNX Platform VM Image to modify the QNX6 filesystem. Inject some form of backdoor — sshd in this case. 4. Re-package the update file via cndfs."

**Relevance to 2024 unit:** this is a QNX-based Harman platform with an ISO (`swdl.iso`), `ifs-subaru-gen3.raw`, `QNXCNDFS`, and update-signature weakness. Do **not** assume CP1/CP1.5 shares any of this; official docs identify CP1.5 as Denso, and the only CP1.5 repo points to a different package format (`ALLUPD`, `HASHLISTEX.DAT`, QNX `imagefs`).
**Status:** demonstrated on 2017–2019 Harman units (author's own 2018 Crosstrek); CVE assigned.

### 2.2 `ardabada/subaru-starlink` — Gen2 custom apps
**Repo:** https://github.com/ardabada/subaru-starlink
**Metadata (gh api, 2026-12-18):** 9 stars, pushed 2026-11-10.
Exact quote:
> "Patching Subaru Starlink (gen2) head unit"
> "This repository contains all necessary files for patching Subaru Starlink (gen2) application to have ability to create custom application, that will be displayed on head unit."

**Status:** code exists in repo, but this survey did not confirm the target model years or that it applies to CP1/CP1.5. Treat as Gen2-era (pre-CP1), likely 2019–2023 Harman Gen 3.1/Gen 2 app layer. Not verified on 11.6".

### 2.3 Forks / mirrors
- `emtee40/subaru-starlink-jailbreak` — https://github.com/emtee40/subaru-starlink-jailbreak — "About github.com/sgayou/subaru-starlink-research" (mirror; 2 stars, updated 2026-12-01).
- r/CarHacking "Jailbreaking Subaru Starlink Headunit" (2018-11-26): https://www.reddit.com/r/CarHacking/comments/a19up2/jailbreaking_subaru_starlink_headunit/ — user report comment: "I worked on a BMW as well, and use QNX, found some backdoors and ways to change the file system via USB, but this link is really good source of information."
- r/CarHacking "Opening a UPD file" (2020-02): https://www.reddit.com/r/CarHacking/comments/f6huue/opening_a_upd_file/ — user report: "It turns out the UPD was an ISO." (thread discusses binwalk; not CP1-specific).

---

## 3. CP1.5-specific tooling: `sparkcyf/subaru-denso-tools` (the key new artifact)

**Repo:** https://github.com/sparkcyf/subaru-denso-tools
**Metadata (gh api, 2026-12-18):** description "tools for subaru denso cp1.5 head unit simulation/debug"; created 2026-10-20T07:54:08Z; pushed 2026-10-20T07:55:13Z; 4 stars; 0 forks; no license; single commit `2858f41` "Initial commit" by `sparktour <sparktour@outlook.com>` dated 2026-10-20T07:54:52Z. Repo has **no README**; this survey cloned and read all 7 files (538 lines).
**Verification level:** artifact verified by clone; claims about how it was used on a real car are **not** in the repo.

### 3.1 `scripts/unpack_pkg.py` — ALLUPD container parser
Exact docstring:
> "List or extract the big-endian Subaru ALLUPD package container."

What it implements (read from source): fixed header size at offset 0, `platform` at header[8:40], `release` at 0x2C/0x30, `format_tag` at 0x54, `group_count` at 0x58, group offsets table at 0x5C; each group has name/version and entries (name, `entry_type`, `size`, `offset`); supports `--extract DIR`. Constants: `GROUP_NAME_SIZE = 32`, `ENTRY_NAME_SIZE = 128`, `ENTRY_SIZE = 152`.
Relevance: this is the first public description found of the CP1.5 `ALLUPD-*.pkg` layout (Subaru TSBs name `ALLUPD-NAVI.pkg`; see 1.4).

### 3.2 `scripts/verify_hashlistex.py` — payload integrity records
Exact docstring:
> "Verify Subaru HASHLISTEX.DAT CRC-32 records against sibling files."

Source details: header = `>4H` (`header_size, count, record_size, flags`), requires `header_size == 16`, `flags == 0x8000`, 128-byte NUL-padded names followed by big-endian CRC-32; computes `zlib.crc32` of sibling files and reports OK/MISMATCH.
Relevance: `HASHLISTEX.DAT` is a CP1.5 update manifest with per-file CRC32. Whether these records are security-enforced or only integrity checks was **not** established.

### 3.3 `scripts/prepare_qnx_host.py` — QNX imagefs lab image builder
Exact docstring:
> "Build an offline, headless QNX lab image from the FM1 update's own files."
> "Does not modify inputs, qvm, authentication code, or any physical device."
> "The input is `ifsdump -u` output plus the original extracted ELF wrapper."
> "All firmware and drivers must be supplied by the reader from their update."

Source details (directly read):
- Finds the uncompressed startup + `imagefs` (signature `0x00FF7EEB` at a 4-byte-aligned offset, literal `"imagefs"`, validates word-sum checksum == 0).
- Walks `imagefs` directory entries (mode, offset, size, NUL-padded name).
- Replaces `sbin/devc-serpci` with `devc-ser8250`, swaps `lib/dll/pci/pci_hw-Intel_x86_APL.so.2.1` for `pci_hw-Intel_x86.so.2.0`, rewrites `scripts/emmc-setup.sh` to spawn serial consoles on `3f8,4` and `2f8,3` and run `sh` on `/dev/ser1`, no-ops `mount-setup`, `qnxapp-start`, `graphics-setup`, `ocpbridge-setup`, `guestos-setup`, `network-setup`, `audio-setup`, `metermid-setup`.
- Stores a Linux `bzImage` in place of `sbin/i2c-baytrail` and a QVM config at `scripts/linux.config` (replacing `lib/dll/screen-debug.so`), renames them in the imagefs.
- Recomputes imagefs checksum, patches startup size fields and ELF program header, writes manifest with `"purpose": "offline headless QNX lab; qvm unchanged"`.

**What this demonstrates (artifact-level):** CP1.5 firmware images contain a QNX `imagefs` with `startup` + ELF wrapper, and the platform boots a **QNX hypervisor (QVM)** that can launch a guest Linux (`examples/linux-qvm.conf`). `scripts/ocpbridge-setup` suggests an internal "OCP bridge" service; `metermid` suggests meter/MID integration. No public write-up confirms real-hardware results.
**Caution:** script modifies firmware image structure and disables scripts. It is explicitly framed as offline lab use; applying modified images to a vehicle is untested/unverified.

### 3.4 `scripts/serial_cmd.py` and `scripts/probe_rtsp.py`
Exact docstrings:
> "Run one lab console command and wait for its exit-code marker."
> "Send one ordinary OPTIONS request to a loopback lab endpoint."

Source details: `serial_cmd.py` talks TCP (default port 17001) or a Unix socket, discards boot output, sends `command` + `echo <marker>_RC_$?`, and returns the exit code found before the marker. `probe_rtsp.py` sends `OPTIONS * RTSP/1.0` to `127.0.0.1:17000` and expects `RTSP/1.0 200`.
**Inference (not stated by author):** the CP1.5 lab exposes a QNX serial console bridged to a TCP port, and something on port 17000 speaks RTSP — plausible for camera/video or display media. Neither port has been documented on a stock vehicle.

### 3.5 `examples/linux-qvm.conf` and `examples/abort-demo.c`
Exact quotes:
> "# A lab configuration: one vCPU, serial console, one Linux root disk."
> "/* A deliberate SIGABRT for learning core-dump analysis; no firmware code. */"

Details: QVM guest named `blog_linux`, loads `/scripts/bzImage`, cmdline `root=/dev/vda rootfstype=ext4 rootwait rw init=/bin/sh console=ttyS0,115200n8`, virtio-blk root, 8250 serial on `/dev/ser2`, comments: "No QNX filesystem is exported to the guest."

**Author identity:** GitHub user `sparkcyf` / commit author `sparktour`, email `sparktour@outlook.com`. No linked blog, talk, or vehicle model is given. **No evidence found of third-party reproduction.**

---

## 4. Harman Gen 3/3.1 revival project: `gvelasquez85/subaru-infotainment-revival`

**Repo:** https://github.com/gvelasquez85/subaru-infotainment-revival
**Metadata (gh api, 2026-12-18):** created 2026-12-12T23:45:15Z, pushed 2026-12-12T23:52:06Z, 0 stars, 0 forks.
**Corresponding Reddit thread:** r/Crosstrek, u/gvelasquez85, "Could we give older Subaru Harman infotainment systems a second life? Community research project", 2026 (thread ID 1yjh42d) — https://www.reddit.com/r/Crosstrek/comments/1yjh42d/could_we_give_older_subaru_harman_infotainment/
Exact quotes from README:
> "A community research project to extend the useful life of the original Harman infotainment system in older Subaru vehicles, without replacing the head unit or relying on CarPlay or Android Auto. This is an independent feasibility study, not an installable product or a Subaru-affiliated project."
> "The first milestone is much smaller: display a harmless custom screen through a supported application interface while parked. No such interface has yet been verified."
> "No custom application has yet been displayed on the factory head unit."
> "Reference hardware: 2019 Subaru XV / Crosstrek, original 8-inch navigation-equipped Harman head unit. Software: Rel_UA.20.38.70."
> "No firmware has been flashed or downgraded by this project."

Research-results table quotes:
> "Standard OBD-II | Bluetooth adapter responded to standard read-only Mode 01 requests; engine RPM, speed, coolant temperature, airflow, fuel level and voltage were observed."
> "Built-in diagnostics | Factory information screens displayed component versions and vehicle signals, including steering angle and speed. | Internal API contracts are unknown."

**Assessment:** not 11.6" and not new: it explicitly targets the 2019 8" Harman unit, reports only read-only diagnostic/telemetry access, and states native app execution is **not demonstrated**. Treat the Reddit version's phrasing "we have confirmed the ability to read standard OBD-II telemetry, established Wi-Fi connectivity, enabled USB media playback, and accessed factory diagnostic screens" as user report of read-only capabilities only.

---

## 5. Community state of play on the 11.6" units (Reddit; user reports)

All quotes below were retrieved from the PullPush Reddit archive API (live Reddit returned bot-check/403 on 2026-12-18). Authors, dates, and permalinks are from the archive. These are **user reports / opinions**, not verified facts.

### 5.1 r/subaru — "Hacking Infotainment System" (u/ghoul_playsGrimm, 2025-11-11; 5 comments)
URL: https://www.reddit.com/r/subaru/comments/1ou6zms/hacking_infotainment_system/
OP exact quote:
> "Hi - looking for people who have experience or information on how to intentionally jailbreak the Infotainment system for newer models, 2024 and up. Looking to modify the native app integration of shit like SXM and their trash shortcuts embedded into the goddamn display."
> "Other interested modifications most likely needing root - removal of embedded shortcuts for SXM - Screen mirroring (not android auto) root level control - Remote Control Power on/off - location tracking"

Responses:
- u/Demache, 2025-11-11:
  > "I don't know if that is something people have done on these. Not saying it can't be done, but I can't really find any information on if someone has. Possibly still too new or not enough interest."
- u/SounderFC_Fanatic, 2025-11-11:
  > "Thats the thing, its not considered an infotainment screen, its a cockpit control unit."
- u/rando_commenter, 2025-11-11:
  > "If being able to hack proprietary consumer electronics was a thing, you'd hear about it more but there's a reason why you don't hear about it, it's just not that simple."
- u/PacificWonderGlo, 2025-11-11:
  > "If you do it and brick your car, make sure you check back in so we all know why it's not really been done before."
- u/f1nnz2, 2025-11-12:
  > "Just get a new head unit."
- u/-Mobius-Strip-Tease-, 2025-11-17:
  > "Jesus, Idk why you got downvoted for this. The responses here are braindead."

**Assessment:** as of Nov 2025 no commenter pointed to an existing 2024+ jailbreak. Consistent with "no public method found."

### 5.2 r/subaru — "Hacking 11.6" infotainment system? (2023+)" (u/PaleontologistNo1359, 2025-11-24; 8 comments)
URL: https://www.reddit.com/r/subaru/comments/1p52lr7/hacking_116_infotainment_system_2023/
OP exact quotes:
> "Hello subiegang, I want to see if the terrible infotainment system can run Doom. No I don't wanna watch movies or do anything illegal I just want it to run Doom while parked."
> "Denso, the company that makes their computers has a download link on their website for the starlink version of Linux, probably for licensing reasons. I am genuinely curious if this 700mb zip file has the key to executing Doom on this thing.i know it has a USB port though I've never been able to pull up a filesystem on this thing."
> "If anyone also has information about the computer unit used in this car (I really want to know how much RAM it has this is vital information). Also is it a 32bit system?"

**Unverified claim to check later:** the "Starlink version of Linux" download from Denso's website. This survey did not locate or verify such a file. The OP calls it a 700 MB zip; no link or part number was provided. Flag as speculation until sourced.

Responses (workarounds, not RE):
- u/TheFreakingBatman, 2025-11-24:
  > "I dunno if you're an Android or iPhone user, but on Android there are apps you can sideload to do stuff like this via Android Auto."
- u/Nozzoe, 2025-11-24:
  > "One of my big complaints about most infotainment is that I just want it unlocked when I'm in park."
- u/SayNoToBrooms, 2025-11-24:
  > "I think there’s these block things you can plug into your car’s USB port, and then plug your phone into the block, and it’ll pretty much mirror your phone screen."
- u/theogstarfishgaming1, 2025-11-24:
  > "I'd be curious to know if a custom background could be added. Or if I can change the image of an outback in my crosstrek, back to a crosstrek."

### 5.3 r/Crosstrek — 2024 11.6" hardware/software identification (u/Tamanaco57, 2023-10-12)
URL: https://www.reddit.com/r/Crosstrek/comments/176db9z/head_unit_and_firmware_versions_on_2024/
OP exact quotes:
> "I have a 2024 Crosstrek Limited with Navigation that shipped with software version F711WHM033-681 and Map Version: 42498." (later corrected in comments to `F71WHM033-681`)
> "Is the 11.6' HU on the 2024 Crosstreks a Gen 4.5 Denso CP1.5 Infotainment system like the one installed on the 2023 Outbacks?"

Relevant user-report replies:
- u/tw1stedpair, 2023-10-12:
  > "Visually they may look similar, but in the end they will be different internally. At least to the point where you won’t be able to share firmware."
  > "The persistent AVH button on the Outback isn’t on the Crosstreks. It’s not even on the CVT WRX 11.6” head units"
- u/Malformed-Figment, 2023-10-12: "My Wilderness: F71WMM033-681"
- u/MNsaint8, 2023-12-11: "2024 Crosstrek Wilderness purchased two weeks ago: F71WMM033-681 I do NOT have the persistent AVH button but want it desperately."
- u/Tamanaco57, 2023-12-12:
  > "starting with the 2024 Crosstrek models the OTA update process uses the STARLINK Telematics Data Communication Module (DCM) which I believe uses the cellular system."
**Assessment:** user reports agree the 2024 11.6" is CP1.5-family with model-specific firmware strings (`F71WHM...` High/nav vs `F71WMM...` Mid). Whether Crosstrek firmware files are byte-compatible with Outback CP1.5 is disputed by users and not verified here. The "different internals / can't share firmware" claim is user speculation.

### 5.4 r/Crosstrek — JDM CP1.5 firmware dump request (u/SoundworksNZ, 2026-06-02; thread removed, 0 comments)
URL: https://www.reddit.com/r/Crosstrek/comments/1tual50/carplayandroid_auto_failure/
Archive title: "Carplay/Android auto failure". Search-result excerpt (user report; thread now shows "[ Removed by moderator ]"):
> "Currently, we have a customer with a 2023 JDM GU Crosstrek experiencing issues with the 11.6\" Denso entertainment system."
> "What I'm looking for is a firmware file dump for JDM models so that I can update the system with the latest software."
**Assessment:** a repair shop asking for a JDM firmware dump, not a jailbreak; no artifact was posted and the thread was removed.

### 5.5 r/Crosstrek — local-video/service-menu discussions (user reports)
- "Infotainment Display Hack" (u/Valuable_Net_9550, 2024-11-01): https://www.reddit.com/r/Crosstrek/comments/1ghc69u/infotainment_display_hack/
  OP: "I'm trying to look into some sort of adapter that can let me watch downloaded movies on netflix, YouTube, etc. On the infotainment display."
  Search-result comment quote (u/pop-lock): "Or you just download AAAD download carstream, fermata auto, or screen2auto (something like that), something to either stream YouTube or IPTV directly on unrooted androids".
- "Could we give older Subaru Harman infotainment systems a second life?" (u/gvelasquez85, 2026; see §4).

### 5.6 r/Subaru_Outback / subaruoutback.org firmware sharing
- r/Subaru_Outback "Anyone else having issues copying update to thumb drive?" (2023-03): https://www.reddit.com/r/Subaru_Outback/comments/11wgm7n/anyone_else_having_issues_copying_update_to_thumb/
  User report excerpt: "I went to https://drive.google.com/drive/folders/1jnbLvJW-wP08LYdSCUwFdhj3n_m65k5f and downloaded the 2021 High zip file to my computer. I then tried copying the files to an empty 16GB thumb drive. The ALLUPD-NAVI.pkg keeps erroring out and won't copy."
  **Note:** this is a public Google Drive mirror of CP1 update zips referenced by a redditor. Not independently verified here; only link it as a lead for legal download availability, do not assume integrity/safety.

**Community-maintained CP1 firmware history thread (forum, user-compiled):**
URL: https://www.subaruoutback.org/threads/2020-2022-model-year-gen-4-denso-cp1-infotainment-firmware-history-reference.537998/
Exact quotes from fetched page:
> "Update (9) TSB No. 15-261-20R address these conditions: Version RC 2304 Software Version ID F11G*M153-080 (2020 MY) ... 11/10/2023"
> "2. CCU Support vertical screen displays for Android Auto, but the actual display screen size differs depending on the Android device's OS version."
**Assessment:** useful for version-to-model mapping (`F11G*M...` 2020 Outback/Legacy, `F31G*M...` 2021, `FB1S*M...` 2022, `F51X*M...` 2022 Wilderness), not a hacking artifact.

---

## 6. Known aftermarket / retrofit workarounds (not head-unit RE)

### 6.1 Telematics/STARLINK bypass harnesses
**Source:** AutoHarnessHouse, "Installing an Aftermarket Headunit in your 2016-2023 Subaru", "May 2023 Update".
URL: https://www.autoharnesshouse.com/Subaru_Aftermarket.html
Exact quotes:
> "Subaru's big brother system - Starlink - is more prevalent now than it has ever been."
> "We've built bypass plugs that allow you to remove the telematics module and there is an option for those who want to keep the OEM headunit or those who just want to replace it with aftermarket."
> "Starlink/Eyesight uses the front speakers to make alert sounds and phone calls through Subaru's Eyesight system."
**Assessment:** commercial vendor claim, relevant to CP1.5 because the 11.6" screen hosts HVAC/climate controls. Does not remove/retain the CID. Applicability of a 2016–2023 harness to the 2024 CP1.5 Crosstrek is not established by that page.

### 6.2 Why aftermarket is hard on 11.6" (user report)
**Source:** `musicatri/force_aa_usb_dac` README (Subaru VB WRX, 2022+, 11.6" unit).
URL: https://github.com/musicatri/force_aa_usb_dac
Exact quotes:
> "There isn't really an option to go with an aftermarket headunit in the VB WRX since a lot of the Eyssight controls and AC are intergrated into the stock starlink headunit."
> "I created this module to force android to keep outputing to the connected USB audio device while android auto is running. This way, I can get navigation displayed on the starlink headunit while still have sound going through the usb DAC"
**Assessment:** concrete workaround artifact (Magisk module on the phone, not the car). It bypasses the factory audio path by routing phone audio to a USB DAC while keeping AA video on the factory screen. Reviewed README only; not tested.

### 6.3 AA-side sideloading
Discussed repeatedly in Reddit threads (§5.2, §5.5). The mechanism is developer mode in Android Auto + CarStream/Fermata Auto/AAAD. It modifies the phone experience, not the head unit. No ADB/root access to CP1.5 is involved.

### 6.4 Dedicated Android head-unit replacements
- r/Crosstrek "Idoing head unit" (2023-04): https://www.reddit.com/r/Crosstrek/comments/1303js0/idoing_head_unit/ — user report: "My head unit originally had Android 10 on it, and they sent me a firmware file with Android 12." (aftermarket Android unit, not Subaru STARLINK).
- subaruforester.org "2020 - Android Head Unit and Starlink compatibility" (2019–2024 Forester section): https://www.subaruforester.org/threads/2020-android-head-unit-and-starlink-compatibility.834141/ — user report: "I pulled out the 6.5\" stock head unit and noticed the telematics\starlink module and it's integration to the stock radio and vehicle wiring." Far lower-trim 6.5" unit, not 11.6".

---

## 7. What is *not* publicly demonstrated (gaps / failed attempts)

1. **No CP1/CP1.5 root, jailbreak, ADB enablement, or signature bypass** found on GitHub, Reddit archives, NASIOC, subaruoutback.org, subaruforester.org, or search engines in this pass. The closest artifacts are `sparkcyf/subaru-denso-tools` (§3) and `ardabada/subaru-starlink` (§2.2), neither of which claims CP1.5 execution.
2. **No published CP1.5 firmware dump** (only TSB-downloadable official zips and a Reddit-link-to-Google-Drive of CP1 zips, §5.6). The JDM dump request (§5.4) is unanswered.
3. **No CAN-bus or coding/parameter-change project specific to CP1.5** surfaced. Community CAN work found is on older platforms (e.g. `TomFLV/5eat-tcu-reverse-engineering` is TCU, not infotainment: https://github.com/TomFLV/5eat-tcu-reverse-engineering).
4. **Dealership Mode is documented, but its capabilities are limited**: Subaru TSBs/menus expose Product Information, Software Update, Diagnostics Recorder/USB logs, Microphone test, Memory Initialization, GNSS settings. No public source found that uses it to load arbitrary applications. On 24MY Impreza/Crosstrek/WRX, TSBs state SSM5-R is required to access Software Update in Dealership Mode.
5. **No evidence the Denso "Starlink Linux" zip claimed in §5.2 exists** in the form described. Treat as unverified.
6. **Conflicting community claims about firmware sharing across carlines** (§5.3) are unresolved; do not assume Outback CP1.5 packages flash on a 2024 Crosstrek.
7. **Security-research caveat:** public academic-style work from 2025 on Subaru "STARLINK admin panel" (cited in awesome-lists as "Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel, Sam Curry, 2025") targets **telematics/cloud API**, not the head unit. It was surfaced only via third-party awesome lists; not verified in this pass.

---

## 8. Source index (with dates / access date 2026-12-18)

| Source | URL | Type / date |
|---|---|---|
| sgayou/subaru-starlink-research | https://github.com/sgayou/subaru-starlink-research | Repo; 601★; updated 2026-12-14 (gh api) |
| bhass1 fork tech write-up | https://github.com/bhass1/subaru_starlink_research/blob/master/doc/README.md | Write-up; 2018-era (author's 2018 Crosstrek) |
| ardabada/subaru-starlink | https://github.com/ardabada/subaru-starlink | Repo; 9★; pushed 2026-11-10 |
| sparkcyf/subaru-denso-tools | https://github.com/sparkcyf/subaru-denso-tools | Repo; created/pushed 2026-10-20; 4★; commit `2858f41` |
| gvelasquez85/subaru-infotainment-revival | https://github.com/gvelasquez85/subaru-infotainment-revival | Repo; created 2026-12-12 |
| musicatri/force_aa_usb_dac | https://github.com/musicatri/force_aa_usb_dac | Repo README |
| SB 15-259-20R CP1 tips | https://static.nhtsa.gov/odi/tsbs/2023/MC-10233901-0001.pdf | Official; revised 03/15/23 |
| SB 15-261-20 (ALLUPD) | https://static.nhtsa.gov/odi/tsbs/2020/MC-10173116-0001.pdf | Official; 03/10/20 |
| SB 15-305-22R CP1.5 | https://static.nhtsa.gov/odi/tsbs/2024/MC-10251104-0001.pdf | Official; revised 02/26/24 |
| CP1.5 2025 applicability | https://static.nhtsa.gov/odi/tsbs/2025/MC-11023507-0001.pdf | Official; 2025 |
| WRC-24 dealership mode | https://static.nhtsa.gov/odi/tsbs/2025/MC-11013531-0001.pdf | Official; 2024/2025 |
| Warranty extension CP1/Gen3.1 | https://static.nhtsa.gov/odi/tsbs/2025/MC-11013535-0001.pdf | Official; Jan 2025 |
| subaruoutback.org CP1 firmware history | https://www.subaruoutback.org/threads/2020-2022-model-year-gen-4-denso-cp1-infotainment-firmware-history-reference.537998/ | Forum compilation; latest entry 10/01/2024 |
| r/subaru hacking 2024+ | https://www.reddit.com/r/subaru/comments/1ou6zms/hacking_infotainment_system/ | Reddit user reports; 2025-11-11 |
| r/subaru hacking 11.6" | https://www.reddit.com/r/subaru/comments/1p52lr7/hacking_116_infotainment_system_2023/ | Reddit user reports; 2025-11-24 |
| r/Crosstrek 2024 firmware versions | https://www.reddit.com/r/Crosstrek/comments/176db9z/head_unit_and_firmware_versions_on_2024/ | Reddit user reports; 2023-10-12 |
| r/Crosstrek JDM firmware request | https://www.reddit.com/r/Crosstrek/comments/1tual50/carplayandroid_auto_failure/ | Reddit; 2026-06-02; removed |
| r/subaru 2018 hidden menus | https://www.reddit.com/r/subaru/comments/7fi202/2018_radio_hidden_menus/ | Reddit user report; 2017-12-26 |
| r/CarHacking jailbreaking Starlink | https://www.reddit.com/r/CarHacking/comments/a19up2/jailbreaking_subaru_starlink_headunit/ | Reddit; 2018-11-26 |
| AutoHarnessHouse aftermarket guide | https://www.autoharnesshouse.com/Subaru_Aftermarket.html | Vendor page; May 2023 update |
| r/Crosstrek Idoing head unit | https://www.reddit.com/r/Crosstrek/comments/1303js0/idoing_head_unit/ | Reddit user report; 2023-04 |
| subaruforester.org Android head unit | https://www.subaruforester.org/threads/2020-android-head-unit-and-starlink-compatibility.834141/ | Forum user report |
| r/Subaru_Outback update copy issue | https://www.reddit.com/r/Subaru_Outback/comments/11wgm7n/anyone_else_having_issues_copying_update_to_thumb/ | Reddit user report; 2023-03 |

**Method notes / limitations**
- Reddit's live site and old.reddit returned a bot challenge (403) from this host on 2026-12-18; Reddit quotes come from the PullPush archive API (`api.pullpush.io`), which may lag deletions/edits. Permalinks are included so each can be re-checked in a browser.
- `sparkcyf/subaru-denso-tools` was cloned and line-read; its provenance and any real-vehicle validation are unknown.
- Search coverage included GitHub (`gh search repos`), Reddit (archive queries across r/subaru, r/Crosstrek, r/Subaru_Crosstrek, r/Subaru_Outback, r/CarHacking, r/CarAV, r/ReverseEngineering), general web search, and targeted forum/TSB extraction. NASIOC had no 11.6"-specific hits surfaced; subaruoutback.org and subaruforester.org yielded the items above. No Discord content was accessible from this host.
