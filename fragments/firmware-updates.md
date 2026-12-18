# Firmware, OS, update distribution, and source availability — 2023–2025 Subaru Crosstrek / 11.6-inch STARLINK

Scope: 2024 Subaru Crosstrek Sport (11.6-inch Multimedia Plus, no factory navigation) and the wider 2023–2025 Crosstrek/11.6-inch Denso CP1.5 family. Public sources only. Research date: 2026-12-18.

## Bottom line

- The 2024 Crosstrek's 11.6-inch STARLINK head unit is a **Denso Gen 4.5 CP1.5 "Cockpit Control Unit" (CCU)**. Its firmware is distributed to retailers as ZIP files through Subarunet/Nuspire and installed by USB using Subaru's SSM5-R diagnostic tool on 2024–26 Crosstrek; it is **not user-downloadable**. Owners get firmware only through **FOTA over the DCM**, which requires an active SUBARU STARLINK Safety Plus subscription and an active DCM, or through a dealer.[1][4]
- The current firmware level documented in the latest TSB revision (15-305-22R, revised 2026-08-20) is **RC8 / `XXXXXX205-280` (released 2026-08-17)**, superseding **RC7 / `XXXXXX185-180` (2025-09-10)**. For 24MY Crosstrek, the July 2024 TSB listed installed versions `033-681`, `043-781`, `053-880` and latest `FM1WBM073-980` / `FM1WMM073-980` / `FM1WHM073-980` (Base/Mid/High).[1][2]
- **Maps are separate and user-installable.** The 2024 Crosstrek STARLINK manual and Getting Started Guide direct owners to `subaru-maps.com` for a USB all-USA map update, Wi-Fi region updates (up to 8 regions), or smartphone-transfer updates.[14][15] The Gen 4 CP1 map TSB requires an account and the vehicle VIN in a Map Downloader app.[7]
- **Denso publishes open-source code for the Subaru multimedia unit.** The global Denso OSS page offers `License-Information_CCU_2023.zip` and `Source-Code_CCU_2023.zip` under "SUBARU Multimedia (2023 Model or later)" (plus 2020, 2021, 2022, and a split-7z 2026 release). No login is required. The license bundle was retrieved and inspected; the source ZIP itself could not be fetched from this network (Akamai HTTP 403), so its contents were not verified.[8][9][10]
- Public research artifacts exist: a community-shared June 2024 CP1.5 update package (`FM1WxM073-980.zip`, 3.76 GB) containing `ALLUPD-NAVI.pkg`, a detailed QEMU/KVM rehosting write-up, and a small tools repo. They show the CP1.5 software stack is **Intel Apollo Lake x86 + QNX Hypervisor/QNX Neutrino 7 hosting a Linux 4.9.52 guest** ("ADIT embedded Linux Platform – Genivi6"), with plain ext4/QNX6/bzImage images inside the update container — no at-rest encryption was encountered.[12][13][17][18]

## Demonstrated facts

### 1. System identity and version strings

- TSB 15-305-22R covers "Gen 4.5 Denso CP1.5 Infotainment Systems" in 24–26MY Crosstrek (including Wilderness), 24–26MY Impreza, 24–26MY WRX, 25–26MY Forester and 23–25MY Legacy/Outback. The 11.6-inch display is the Mid/High unit; the dual 7-inch display is the Base unit.[1]
- The head-unit model is encoded in the software version prefix; TSB examples for Impreza/Crosstrek are `F7(9)1WHMxxx-xxx` (High), `F7(9)1WMMxxx-xxx` (Mid), `F7(9)1WBMxxx-xxx` (Base). The last six digits are the version ID used for eligibility.[3][2]
- 24MY Impreza/Crosstrek versions (TSB rev 2024-07-18): installed `033-681`, `043-781`, `053-880`; latest `FM1WBM073-980` (Base), `FM1WMM073-980` (Mid), `FM1WHM073-980` (High).[2] The 2025-01-17 revision additionally lists earlier eligible Mid/High versions `043-670`, `073-670`, `073-770`, `073-870`.[3]
- Denso Gen 4.5 software timeline (TSB Appendix 8): RC1 `023-580` (2022-11-11); RC2 `033-681`/`033-680` (2023-02-24); RC4 `053-880` (2024-02-23); RC5 `073-980` (2024-07-01); RC6 `174-880` (2025-03-24); RC7 `XXXXXX185-180` (2025-09-10); RC8 `XXXXXX205-280` (2026-08-17).[1]
- FOTA versions are deliberately different from USB versions: "The currently available FOTA firmware version is not the same version available to Retailers for USB updating use." FOTA is firmware only; map updates are separate (USB or MOTA).[4]
- A 2024 Crosstrek Limited owner report lists `F71WHM033-681` with map version `42498`, updated to `44725` via a USB map update from subaru-maps.com.[20] This is a user report, not an official version table.

### 2. Distribution: dealer USB, FOTA via DCM, and user map downloads

**Firmware — dealer-only USB path**
- Retailers obtain files "downloading the software update files from Subarunet or using those sent directly from Nuspire to the SDS Notebook". The Subarunet path is `Service Operations and Technical >> Forms/Downloads >> Gen 4/Denso for Audio/Navi`; downloads are `.zip` files that must be unzipped.[1]
- USB requirements: empty USB 2.0/3.0 drive, **minimum 64 GB, formatted NTFS**, dedicated to the update; do not rename files/folders; do not add other files. The update contains **3 folders and 2 files** that must all be replaced as a set.[1]
- Installation on 24–26MY Crosstrek requires **SSM5-R** to enter the Software Update setting in the Dealership Mode menu; older Legacy/Outback and Ascent could use the temperature-button + tune-knob sequence. Update takes about **15–20 minutes**; after completion the ignition is turned off for about 3 minutes and the version is re-checked. The SSM5 verification step is required "for the server to get all required details for the VIN and store that information for future applications," e.g. campaign/recall eligibility.[1]
- A screenshot in the current TSB showing the extracted example folder `F91WxM053-880` lists three folders — `CD`, `MGDC`, `VPH` — and two small CSV files, appearing as `REFBO_MMG.csv` and `sem_mpro.csv`. The screenshot is illustrative (the TSB itself says "for example"), so treat the exact names as example content rather than a guarantee for every release.[1]

**Firmware — FOTA over DCM**
- TSB 15-311-23R (FOTA for Denso Gen 4.5 via DCM) applies to 2024–26MY Crosstrek & Impreza in its 2026 revision. It states FOTA is available only for MID and HIGH systems with the 11.6-inch display; Base dual-7-inch is not FOTA-capable.[4][5]
- FOTA requires "a valid subscription to SUBARU STARLINK Safety Plus, since the download of the software is performed via DCM" and an active DCM. The process is: automatic background download while driving/IGN-ON (normally 10–20 minutes), then an installation prompt, install (15 minutes or less), then activation. Customers may defer twice; after two skips installation starts automatically at next ignition-on.[4]
- After installation the vehicle must be switched off, locked, key fob moved at least 10 feet away, and left at least 5 minutes for activation. Turning ignition off during certain stages terminates or pauses installation.[4]
- The 2024 Crosstrek Getting Started Guide: "For the 11.6-inch Multimedia Plus and the 11.6-inch Multimedia Navigation systems, system software can be updated via a Data Communication Module (DCM), if equipped." The 2024 Crosstrek STARLINK manual adds: "Please ask your dealer to update the system software" and "You may also update the system software via DCM (Data Communication Module)."[15][14]

**Regional / VIN gating**
- Firmware distribution is US-Subaru-specific (Subaru of America TSBs; Subarunet/Nuspire dealer network). No public Subaru portal for owner USB firmware download was found for the Crosstrek; the 2024 manual directs owners to the dealer or DCM.[1][14]
- FOTA is tied to the vehicle's DCM and STARLINK Safety Plus subscription; it is not a VIN-keyed download portal.
- Map updates require the VIN in `subaru-maps.com` / Map Downloader; the dealer site (`dealer.subaru-maps.com`) is separate. Map updates via Wi-Fi/smartphone "may not be available in some countries."[7][14]
- The Toyota-run "Subaru Software Updates" portal is for **Subaru EV models** (Solterra, Trailseeker, Uncharted), not the Crosstrek; it should not be cited as a Crosstrek firmware source.[19]

### 3. Map update distribution

- 2024 Crosstrek STARLINK manual (MSA5M2419A): map data can be updated by (a) **USB memory** — all map data at once, download from `https://subaru-maps.com/`; (b) **Wi-Fi** — individual regions, up to 8 regions for automatic updates; (c) **smartphone** — individual regions, downloaded outside the vehicle and transferred. After any map update: ignition off, exit, lock doors, move 10 ft / 3 m away, wait at least 5 minutes, restart.[14]
- 2024 Crosstrek Getting Started Guide: "At www.subaru-maps.com, you can update the entire USA map at once via USB. The maps can also be updated over the air. When updating over the air, you can update eight regions at a time."[15]
- TSB 15-268-20R (Gen 4 Denso CP1, not CP1.5) documents the general process: create an account at `https://subaru-maps.com/#/vehicles`, install the Map Downloader app for Mac/PC, add the vehicle with its VIN, select updates, install to USB (all data on USB is deleted), then in the vehicle choose Settings → Navigation → Map Update → USB → Install Now.[7]
- Note the conflict: Subaru's current owner page states "Select 2023 and later models are equipped with cloud-based navigation that does not require map updates. If your 2023-or-later vehicle is not listed in the menu, it does not require updates." This does not match the 2024 Crosstrek manual/GSG, which still document user USB/Wi-Fi map updates for the 11.6-inch navigation system, or owner reports of map updates on a 2024 Crosstrek. The likely explanation is that the owner page covers newer cloud-navigation head units (e.g. 2025+ Forester) and/or models other than the 2024 Crosstrek TomTom system; this is an inference.[16][14][20]

### 4. Package formats, container structure, installer behavior

- Official dealer download: `.zip`; extracted directory example `F91WxM053-880`; after extraction the USB root holds 3 folders + 2 files. Installation is via Dealership Mode / SSM5-R; progress 15–20 min. Documented failure modes: "Software Loading Unsuccessful" (wrong USB format or wrong Base/Mid/High software), "Software Update Incomplete" (described as a known bug in the procedure), and a rare "Software update setup is initializing…" state requiring ~30 minutes or recovery steps. A CCS/CCU "USB authentication check" timeout can occur, distinct from a data-mismatch verification failure; remedy is soft reset (hold CID volume knob) and retry.[1]
- Community package `FM1WxM073-980.zip` (June 2024; 3.76 GB) contains `ALLUPD-NAVI.pkg` (size 4,667,449,176 bytes, SHA-256 `c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab`), internal group version `FM1WMM073-980`. It is a container with a big-endian index recording group names, group versions, file lengths and offsets. Extraction yields groups such as `NAVIHVOS`, `NAVILRFS`, `NAVIQRFS`, `NAVIVR`.[12]
- `ALLUPD` container header details (from public parser): big-endian header size at offset 0; platform name at 0x08 (32 bytes); release/version counted string at 0x2C/0x30; format tag at 0x54; group count at 0x58; group offsets follow; each entry has a 128-byte name field, type, 64-bit size and 64-bit offset. The parser also shows a group header with name, version and entry count. This is a plain indexed container, not an encrypted blob.[13]
- Firmware images inside: `NAVIHVOS/bzImage` (Linux x86 boot kernel), `NAVILRFS/Linux_rfs.img` (ext4 root filesystem), `NAVIQRFS/QNX_rfs.img` (QNX6 filesystem), `NAVIHVOS/hvImage_abl_emmc.img` (ext2 outer filesystem holding the QNX host boot image), `NAVIHVOS/linux.config_*` (qvm config), `NAVIVR/Linux_vr.img` (ext4 voice data), and `HASHLISTEX.DAT` integrity lists.[12]
- `HASHLISTEX.DAT` format: 16-byte header of four big-endian 16-bit fields (`header_size`, `count`, `record_size`, `flags=0x8000`), followed by records of a 128-byte NUL-padded filename plus a big-endian **CRC-32**. The public verifier recomputes CRC-32 per file. This is an integrity check, not a cryptographic signature.[13]
- QNX host boot image: outer ext2 `hvImage_abl_emmc.img` contains `hvImage_abl_emmc`, which begins with a 36-byte `ipk.` wrapper followed by an ELF32 Multiboot image. The blog extracted it, modified IFS entries, and booted QNX in QEMU; no signature-verification gate blocked the modified image in that lab setup (not proof that production boot is unverified).[12]

### 5. Evidence about signing / encryption

- The only official statements found: RC7 release notes say "In rare cases turning ignition off and on during FOTA update corrupts the updated software resulting in the CCU to fail to boot… **Security for update have been strengthened.**"[1]
- The USB procedure references a "USB authentication check" and a "USB verification failure due to data mismatch", implying the CCU authenticates/validates update media before installation. No TSB or public source describes the algorithm, key storage, or certificate chain.[3]
- No encryption was encountered in the community package: the container index is parseable, and bzImage, ext4, QNX6 and ext2 images were extracted and mounted directly; the Linux rootfs was booted under QEMU without decrypting.[12] CRC-32 in `HASHLISTEX.DAT` is the only checksum in the extracted layout.[13]
- The Denso 2023 license bundle includes TPM 2.0 tools (`tpm2.0-tools`, `tpm2.0-tss`) and `cryptsetup`/`ecryptfs-utils`, which is consistent with secure storage or verified boot being available on the platform, but does not establish that firmware updates are signed or encrypted.[10]
- **Unknown:** whether production CCU enforces secure boot, whether update images carry an authenticated signature in a header not parsed by the community tooling, and where FOTA packages are decrypted/verified. No keys, certificates, or signature-verification routines are public.

### 6. Supplier stack and source-code availability

- **Supplier and OS:** Denso CP1.5 head unit, Intel x86 (Apollo Lake). QNX Hypervisor + QNX Neutrino 7 runs on the host; QNX's `qvm` starts a Linux guest. The Linux guest is kernel `4.9.52-i915-gvt_qnx-gdecfd5b`, root filesystem ext4, with `/etc/os-release` reporting `ID="mel-automotive-adit"`, `NAME="ADIT embedded Linux Platform - Genivi6 - MGC drop COS2"`, `VERSION_ID="2017.02"`. Graphics use Apollo Lake + GVT-g; serial console is ttyS0; vendor kernel accepts a custom `virtionet=<MAC>;<if>;<ip>;<mask>` argument from the qvm config.[12]
- **ADIT** is Advanced Driver Information Technology, a Bosch/Denso joint venture (industry profile), which matches the "ADIT embedded Linux Platform" string.[21]
- **AGL:** In January 2020 the Linux Foundation announced that the 2020 Outback/Legacy STARLINK infotainment platform "uses open source software from the AGL Unified Code Base (UCB) platform." This establishes Subaru/Denso's earlier Gen 4 CP1 use of AGL, not necessarily CP1.5 (which reports ADIT/Genivi6).[11][12]
- **Open-source offer:** The Denso page "SUBARU Open Source Software Website" lists "SUBARU Multimedia (2026 Model or later)", "(2023 Model or later)", "(2022 Model or later)", "(2021 Model or later)", "(2020 Model or later)", each with License Information and Source Code links. The 2023+ links are `License-Information_CCU_2023.zip` and `Source-Code_CCU_2023.zip`. The 2026 release is split into six 7z files (`SUBARU-Multimedia2026-Model-or-later7z.001`…`.004` plus license and extraction instructions). No 2024 or 2025 heading exists; 2024–25 Crosstreks presumably fall under "2023 Model or later" (inference).[8][9]
- The 2024 Crosstrek STARLINK owner's manual (MSA5M2419A) contains the required offer: "HOW TO GET THE SOURCE CODE USING THE OPEN SOURCE — This product contains Free/Open Source Software(FOSS). The license information and/or the source code of such FOSS can be found at the following URL. http://www.globaldenso.com/en/opensource/ivi/subaru/". It also includes the trademark notice "Cinemo is a trademark of Cinemo GmbH, Karlsruhe."[14]
- **Inspected 2023 license bundle:** `License-Information_CCU_2023.zip` (579,686 bytes from the Internet Archive capture; 7,987,645-byte text file dated 2023-09-21). It lists x86_64 packages built for `corei7_64`, including:
  - `Denso_Cinemo_SDK-1.182.5.101494_US` / `1.235.8.100909_*` (media SDK), `HmiProduct`, `navigation-0.0.x`, `fbrws_20fhi` / `fbrws_20sbr`, `SmartDeviceLinkCore_content_pkg`, `dtv_service_pkg`, `tel_wifi_pkg`;
  - Qt and WebKit license texts (Qt LGPL/BSD/FDL text; WebKit license), GStreamer 1.10.2 (ADIT-patched), Wayland 1.13 + Weston 2.0 + `wayland-ivi-extension`, Mesa 13.0.6, ALSA/PulseAudio, BlueZ 5.41, ConnMan 1.33, wpa_supplicant 2.6, OpenSSL 1.0.2l, systemd 230, glibc 2.24, BusyBox 1.24.1, Python 2.7.12, `tpm2.0-tools`/`tpm2.0-tss`, `cryptsetup`, `ecryptfs-utils`, `lighttpd`, `mosquitto`, `ofono`.[10]
  - Caveat: the bundle contains multi-generation artifacts (e.g. `HmiProduct-0.1.20211127-*`, older OpenSSL/GStreamer), so individual package versions should not be assumed to be the exact 2024 Crosstrek build without the matching source ZIP or a device dump.
- **CarPlay path:** the Linux guest contains `/bin/carplayd` and `libcarplay-plugin-core.so`. The CarPlay service accesses an MFi authentication chip through `libipod-auth.so` (`MFiPlatform_Initialize`, `MFiPlatform_CopyCertificate`, `MFiPlatform_CreateSignature`) over I²C/GPIO; without the chip the service returns 403. This is the MFi coprocessor, not evidence about firmware-update signing.[12]
- **QNX content:** QNX6 filesystem image; IFS image `FHI-sd.ifs` under `/dos` provides generic `devc-ser8250` and Intel x86 PCI module; QNX host boots via an ELF32 Multiboot wrapper into 64-bit QNX.[12]

### 7. Public artifacts / extracted images

- `https://www.gen6firmware.com/` indexes Subaru head-unit firmware and links a "June 2024 (CP 1.5 – MY 2023 onwards only)" Google Drive folder.[17]
- The Drive folder contains `15-305-22R_061124.pdf` (31.4 MB) and `FM1WxM073-980.zip` (3.76 GB). The blog identifies this as the sample used to extract a bootable Linux rootfs and QNX images.[18][12]
- GitHub `sparkcyf/subaru-denso-tools` (created 2026-10-20, description "tools for subaru denso cp1.5 head unit simulation/debug") contains `scripts/unpack_pkg.py`, `scripts/verify_hashlistex.py`, `scripts/prepare_qnx_host.py`, `scripts/probe_rtsp.py`, `scripts/serial_cmd.py`, and examples `linux-qvm.conf`, `abort-demo.c`. No license file was listed in the repo metadata at the time checked.[13]
- Denso's source archives are public links but large: the 2023 source is a single ZIP; 2026 is split into 4 source 7z parts (plus license 7z and extraction text). The 2023 license ZIP was reachable via the Internet Archive; direct fetch from this host returned Akamai "Access Denied" (HTTP 403) for both HTML and media paths. This is a network/bot block, not a login gate.[8][10]

### 8. Recalls / service programs

- No recall specifically covering CP1.5 head-unit firmware on the 2024 Crosstrek was found. Subaru service program **WRC-24** ("Cockpit Control Unit Software Update") applies to 2025MY Legacy/Outback, not Crosstrek, and its update is rolled into the CP1.5 USB/FOTA chain.[6]
- NHTSA lists two recalls for the 2024 Crosstrek; a third-party mirror identifies **WRL-23R** as a safety recall for certain 2024 Impreza/Crosstrek vehicles concerning the electrical system. Nothing found links WRL-23R to head-unit firmware; treat it as a separate vehicle recall.[22]

## Evidence gaps and inferences

1. **2024/2025 source coverage is inferred.** Denso's OSS page has no separate 2024 or 2025 section; the "2023 Model or later" archive is the plausible offer for a 2024–25 Crosstrek, but Denso does not explicitly map model years to that ZIP. [8]
2. **Source ZIP contents unverified.** `Source-Code_CCU_2023.zip` was listed publicly but not downloadable from this host (Akamai 403) and was not present in the Internet Archive snapshot; only the matching license ZIP was retrieved.[8][10]
3. **Signing/encryption remains undocumented.** "USB authentication check", "data mismatch" verification, and the RC7 note that "Security for update have been strengthened" prove validation exists, but the mechanism (signature algorithm, key storage, secure boot, rollback protection) is not public. The community package showed no encryption of container/images and only CRC-32 integrity records; that does not prove production acceptance is unauthenticated.[1][3][12][13]
4. **Exact USB file names are from an illustrative screenshot.** The 3 folders + 2 CSVs (`CD`, `MGDC`, `VPH`, `REFBO_MMG.csv`, `sem_mpro.csv`) are read from a low-resolution TSB screenshot of example folder `F91WxM053-880`; spelling should be re-verified against a real update archive. The TSB text only guarantees "3 folders and 2 files".[1]
5. **Map update scope conflict.** Subaru's web page says 2023+ models use cloud navigation requiring no map updates, while the 2024 Crosstrek manual/GSG and owner reports describe user map updates. Most likely the page refers to newer cloud-navigation systems, but this is not explicitly reconciled by Subaru.[14][15][16][20]
6. **`ALLUPD-NAVI.pkg` naming vs. trim.** The blog says it chose the package "for the Mid head unit" whose internal group is `FM1WMM073-980`, while the file name says NAVI (navigation). The mapping between the `.pkg` name, trim (Base/Mid/High) and navigation option should be confirmed with a full directory listing; the community zip is known to contain content for multiple configurations.[12]
7. **Third-party source reliability.** The architecture/package details come from one detailed blog and its scripts, not from Denso. They are internally consistent (hashes, exact sizes, bootable artifacts, QEMU commands) but are not independently replicated here. No 4.7 GB download was performed for this fragment.[12][13][18]
8. **No current per-trim full version strings.** The RC7 (`185-180`) and RC8 (`205-280`) entries in the TSB timeline are written with `XXXXXX` prefixes; trim-specific full strings for the 2024 Crosstrek at those releases are in image-based version tables that were not OCR-verified. Earlier full strings (`FM1W*M073-980`, `F71WHM033-681`) are text-verified.[1][2][20]
9. **ADIT/Genivi6 vs AGL.** Both are Linux-based infotainment stacks; AGL is documented for the 2020 CP1 Outback/Legacy, while CP1.5 reports ADIT Genivi6. Whether CP1.5 reuses AGL components is not established.[11][12]
10. **Toyota portal not applicable.** The Toyota-hosted Subaru software portal is explicitly for Subaru EVs (Solterra, Trailseeker, Uncharted); no Crosstrek firmware path was found there.[19]
11. **QNX and Linux partition layout on the device.** The update exposes filesystem images (Linux ext4 rootfs, QNX6 rootfs, ext2 wrapper with QNX host, voice ext4), but a full on-device eMMC partition table was not published. The blog says the car layout has multiple filesystems/partitions and simplifies it in the lab; exact GPT/partition offsets remain unknown.[12]

## Sources with exact quotes

[1] **NHTSA MC-11036803-0001 — Subaru TSB 15-305-22R, revised 08/20/26 (Gen 4.5 Denso CP1.5 reprogramming)**
https://static.nhtsa.gov/odi/tsbs/2026/MC-11036803-0001.pdf
- "The following information announces reprogramming file availability and provides a software update installation procedure to optimize the new Gen 4.5 Denso CP1.5 Audio and Navigation head units utilized in the models listed above. As in previous models, the procedure will involve either downloading the software update files from Subarunet or using those sent directly from Nuspire to the SDS Notebook and transferring them onto a USB flash drive for head unit installation."
- "IMPORTANT NOTE: The update contains 3 folders and 2 files. When performing an update, the USB must contain the matching number of folders and files and all files must be replaced. ALWAYS use the latest files together as a set. NEVER reuse or combine files from a prior update with a newer version."
- "An empty, USB 2.0 or 3.0 storage device (flash drive) will be needed to perform the update procedure. The device should be dedicated to storing and transferring these updating files only. It should be a minimum of 64GB or more in size and contain a NTFS file format before downloading the update files onto it."
- "ATTENTION: For Impreza/Crosstrek 24-26MY and WRX 24-26MY and Legacy/Outback 25MY and Forester 25-26MY it is required to use SSM5-R to access Software Update setting in Dealership Mode Menu."
- "Once the update begins, the screen below will be displayed with a progress bar. It takes about 15 to 20 minutes for the update to complete. VERY IMPORTANT: NEVER turn off the ignition while the software update is in process."
- "Note: It is very important to complete software update verification for the server to get all required details for the VIN and store that information for future applications. For example, campaign or recall eligibility or claim eligibility verification etc."
- Appendix 8: "6 2023-2026 RC7 9/10/2025 'XXXXXX185-180" and "7 2023-2026 RC8 8/17/2026 XXXXXX205-280".
- Appendix 9 (Update #6, RC7): "In rare cases turning ignition off and on during FOTA update corrupts the updated software resulting in the CCU to fail to boot. As a result, the CID screen does not start. Security for update have been strengthened."

[2] **NHTSA MC-11005620-0001 — Subaru TSB 15-305-22R, revised 07/18/24**
https://static.nhtsa.gov/odi/tsbs/2024/MC-11005620-0001.pdf
- "24MY Impreza / Crosstrek BASE 033-681 043-781 053-880 FM1WBM073-980"
- "MID 033-681 043-781 053-880 FM1WMM073-980"
- "HIGH 033-681 043-781 053-880 FM1WHM073-980"
- "• Impreza/Crosstrek • F7(9)1WHMxxx-xxx (High model software) • F7(9)1WMMxxx-xxx (Mid model software) • F7(9)1WBMxxx-xxx (Base model software)"

[3] **NHTSA MC-11013519-0001 — Subaru TSB 15-305-22R, revised 01/17/25**
https://static.nhtsa.gov/odi/tsbs/2025/MC-11013519-0001.pdf
- "The examples below identify the head unit model and the last six digits signify the software version number."
- "In rare cases when the CCU does not complete the USB authentication check in time resulting in the message box below. This is not to be confused with a typical USB verification failure due to data mismatch."
- "If the first attempt of update fails with the message below, follow the steps described below 1-2 to 1-8 before retrying the software update."

[4] **NHTSA MC-11010908-0001 — Subaru TSB 15-311-23R, FOTA via DCM, revised 11/07/24**
https://static.nhtsa.gov/odi/tsbs/2024/MC-11010908-0001.pdf
- "The only requirement is a valid subscription to SUBARU STARLINK Safety Plus, since the download of the software is performed via DCM."
- "This bulletin will focus on FOTA for Denso Gen 4.5 audio systems (MID) and audio-navigation systems (HIGH) which utilize the 11.6-inch touch-screen display. Models with 7-inch dual screen display (Base) are not FOTA update capable."
- "The currently available FOTA firmware version is not the same version available to Retailers for USB updating use."
- "FOTA updates are for the system firmware ONLY. Map updates are a separate function which the customer may update on their own by using either USB download or Map Over the Air Update (MOTA)."
- "Normally downloading takes 10-20 minutes depending on reception condition." / "Activation: Wait until the installation is completed (Time required for installation: 15 minutes or less)."

[5] **NHTSA MC-11035631-0001 — Subaru TSB 15-311-23R, revised 07/15/26**
https://static.nhtsa.gov/odi/tsbs/2026/MC-11035631-0001.pdf
- "APPLICABILITY: 2023-25MY Outback 2023-26MY Ascent 2024-26MY Crosstrek & Impreza 2024-26MY WR 2025-26MY Forester 2023-25MY Legacy"
- "SUBJECT: FOTA (Firmware Over-The-Air) Reprogramming for DENSO Gen 4.5 Audio Navigation Infotainment Systems via DCM"

[6] **NHTSA MC-11013517-0001 — Subaru Cockpit Control Unit Software Update (service program WRC-24)**
https://static.nhtsa.gov/odi/tsbs/2025/MC-11013517-0001.pdf
- "APPLICABILITY: 2025 MY Legacy 2025 MY Outback (Including Wilderness)"
- "SUBJECT: Cockpit Control Unit Software Update"
- "In the interest of customer satisfaction, Subaru of America, Inc. (Subaru) is initiating a service program for certain 2025 model year Legacy and Outback vehicles equipped with..."

[7] **NHTSA MC-10233899-0001 — Subaru TSB 15-268-20R, USB Map Data Update Procedure for Denso Gen 4**
https://static.nhtsa.gov/odi/tsbs/2023/MC-10233899-0001.pdf
- "NOTE: Gen 4 map installation is independent of any software update. Unlike Gen 3/Gen 3.1 Harman map updates, there is no software installation as part of the Gen 4 map updates."
- "1) Go to https://subaru-maps.com/#/vehicles. 2) Create an Account. You'll have to verify your email address to complete this process. 3) Download and install the Map Downloader app for Mac or PC using the link on subaru-maps.com. 4) Open the app and login with your newly created account. 5) Press the '+' button on the bottom right to add a vehicle using your VIN number."
- "Retailers can use the site (dealer.subaru-maps.com) which is unique for retailers and not the same as what customers will be using at home."

[8] **DENSO — SUBARU Open Source Software Website**
https://www.denso.com/global/en/opensource/ivi/subaru/
- "Some of our products are using the Open Source Software (OSS). This web site provides the license information of OSS used in such products."
- "### SUBARU Multimedia (2026 Model or later) — The source code is divided into six files. Please refer to the file 'How to Extract Files' for instructions on how to extract them."
- "### SUBARU Multimedia (2023 Model or later) — License Information — Source Code"
- "### SUBARU Multimedia (2022 Model or later)" / "(2021 Model or later)" / "(2020 Model or later)"

[9] **DENSO — Source-Code_CCU_2023.zip link (SUBARU Multimedia 2023 Model or later)**
https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859
- Link text on [8]: "Source Code" under "SUBARU Multimedia (2023 Model or later)". Direct fetch returned Akamai "Access Denied" from this network; no login prompt.

[10] **DENSO — License-Information_CCU_2023.zip (via Internet Archive capture, 2026-12-13)**
https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322
Internet Archive capture: https://web.archive.org/web/20261213135542id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322
- Archive member: "License Information_CCU_2023.txt" (7,987,645 bytes, dated 09-21-2023).
- First package entries: "dtv_service_pkg-0.CIBUILD.0-0.x86_64", "Denso_Cinemo_SDK-1.182.5.101494_US-0.x86_64", "Denso_Cinemo_SDK-1.235.8.100909_JP-0.x86_64", "ddfw_pkg-0.1.0-0.x86_64", "HmiProduct-0.1.20211127-...noarch", "navigation-0.0.1-999.x86_64".
- Representative packages: "systemd-230+git0+3a74d4fc90-r0.corei7_64", "gstreamer1.0-plugins-bad-1.10.2+adit+git+gst+plugins+bad_g04+adit_v1.10.2_release_g27.5+HF1691-r0.corei7_64", "weston-git+weston_v2.0_g07+adit_v2.0_release_g27.5+HF1296-r0.corei7_64", "bluez5-5.41-r0.corei7_64", "connman-1.33-r0.corei7_64", "openssl-1.0.2l-r0.corei7_64", "tpm2.0-tools-1.1.3-r0.corei7_64", "cryptsetup-1.7.5-r0.corei7_64", "python-core-2.7.12-r1.corei7_64".
- License text includes "QtGui module of the Qt Toolkit." and "webkit.org" notices.

[11] **Linux Foundation — Subaru Adopts AGL Software for Infotainment on New 2020 Subaru Outback and Subaru Legacy (2020-01-07)**
https://linuxfoundation.org/en/press-release/subaru-adopts-agl-software-for-infotainment-on-new-2020-subaru-outback-and-subaru-legacy
- "today announced that the Subaru Starlink infotainment platform on the all-new 2020 Subaru Outback and the 2020 Subaru Legacy uses open source software from the AGL Unified Code Base (UCB) platform."

[12] **Sparktour blog — "From bzImage to Nested VMs: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM" (2026-10-19)**
https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation/
- "This article uses a Subaru DENSO CP1.5-series head unit on an Intel x86 platform; Apollo Lake boot code and drivers can be found in the firmware. The software consists of QNX Hypervisor/QNX Neutrino together with Linux: QNX handles low-level boot, drivers and some user-space services, and qvm creates a virtual machine in that environment to run the Linux kernel and its applications."
- "The Linux distribution in this sample reports ADIT embedded Linux Platform / Genivi6".
- "`pkg/NAVIHVOS/bzImage` | Linux x86 boot kernel"; "`pkg/NAVILRFS/Linux_rfs.img` | ext4 filesystem image"; "`pkg/NAVIQRFS/QNX_rfs.img` | QNX6 filesystem image"; "`pkg/NAVIHVOS/hvImage_abl_emmc.img` | ext2 filesystem image"; "`pkg/NAVIVR/Linux_vr.img` | ext4 filesystem image".
- "ID=\"mel-automotive-adit\" NAME=\"ADIT embedded Linux Platform - Genivi6 - MGC drop COS2\" VERSION_ID=\"2017.02\""
- "`file bzImage` shows the kernel version `4.9.52-i915-gvt_qnx-gdecfd5b`".
- "File name: ALLUPD-NAVI.pkg Size: 4,667,449,176 bytes SHA-256: c95d1b431d56747fcdb9f6e06ebdee6d8e83bcce3bdc3729c12fc63d8b48b9ab Group version: FM1WMM073-980"
- "The CarPlay service in the car accesses the MFi authentication chip through `libipod-auth.so`, asking it for a certificate and signature, with I²C/GPIO underneath."
- "The inner file in this sample has a 36-byte `ipk.` wrapper."
- "my available environment is a physical PVE on an Intel Xeon E5-2683 v4 with QEMU 11.0.3" (for reproducibility, not product fact).

[13] **GitHub — sparkcyf/subaru-denso-tools**
https://github.com/sparkcyf/subaru-denso-tools
- Repo description: "tools for subaru denso cp1.5 head unit simulation/debug"; created 2026-10-20.
- `scripts/unpack_pkg.py`: "List or extract the big-endian Subaru ALLUPD package container." Defines `GROUP_NAME_SIZE = 32`, `GROUP_VERSION_SIZE = 32`, `ENTRY_NAME_SIZE = 128`, `ENTRY_SIZE = 152`.
- `scripts/verify_hashlistex.py`: "Verify Subaru HASHLISTEX.DAT CRC-32 records against sibling files." Expects `header_size == 16`, `record_size >= name_size + 4`, `flags == 0x8000`, 128-byte name + big-endian CRC-32.

[14] **2024 Subaru Crosstrek STARLINK Owner's Manual (MSA5M2419A), text mirror**
https://subaru.oemdtc.com/6395/2024-subaru-crosstrek-starlink/
- "HOW TO GET THE SOURCE CODE USING THE OPEN SOURCE This product contains Free/Open Source Software(FOSS). The license information and/or the source code of such FOSS can be found at the following URL. http://www.globaldenso.com/en/opensource/ivi/subaru/"
- "Cinemo is a trademark of Cinemo GmbH, Karlsruhe."
- "Software Update (Software Update)*4*5 The system software can be updated via DCM (Data Communication Module)."
- "UPDATING THE SYSTEM Please ask your dealer to update the system software*1. 11.6-inch display system/11.6-inch display with Navi system equipped with DCM (Data Communication Module) only: You may also update the system software via DCM (Data Communication Module)."
- "SUBARU MAP UPDATE Map data can be updated using the following methods: ●●USB memory: All map data can be updated at once. →P.220 ●●Wi-Fi®: Individual regions can be selected and their map data updated.* →P.222 ●● Smartphone: Individual regions can be selected and their map data updated."
- "UPDATING THE MAP DATA MANUALLY USING A USB MEMORY DEVICE Maps can be updated using a USB memory device. For details and to download update data, refer to the following URL: https://subaru-maps.com/"
- "Map update using Wi-Fi® or a smartphone may not be available in some countries."

[15] **2024 Subaru Crosstrek Getting Started Guide (MSA5B2407A)**
https://static.oemdtc.com/OwnerManual/MSA5B2407A.pdf
- "For the 11.6-inch Multimedia Plus and the 11.6-inch Multimedia Navigation systems, system software can be updated via a Data Communication Module (DCM), if equipped."
- "At www.subaru-maps.com, you can update the entire USA map at once via USB. The maps can also be updated over the air. When updating over the air, you can update eight regions at a time."
- "For vehicles with the 11.6 Multimedia Navigation system, the maps can be updated over a Wi-Fi network, either manually or automatically."
- "Select 'Update maps automatically (at most 8 maps can be selected)' and then select the regions you would like to update."

[16] **Subaru — Vehicle Navigation Map Updates**
https://www.subaru.com/owners/vehicle-resources/navigation-map-update.html
- "Please select your Subaru vehicle's year, model and trim to search for updates. Updates only available for model years 2006 and newer."
- "Select 2023 and later models are equipped with cloud-based navigation that does not require map updates. If your 2023-or-later vehicle is not listed in the menu, it does not require updates."

[17] **Gen6 Firmware page**
https://www.gen6firmware.com/
- "Firmware: June 2024 (CP 1.5 - MY 2023 onwards only): https://drive.google.com/drive/folders/1934DeFCbt_HCfl5JaINI8qkyyYCvcT8G"
- "Head unit versions: High: 11.6\" screen with TomTom Navigation; Mid: 11.6\" screen Without Navigation; Base: Dual split 7\" screens"

[18] **Google Drive — June 2024 CP1.5 update folder**
https://drive.google.com/drive/folders/1934DeFCbt_HCfl5JaINI8qkyyYCvcT8G
- Folder listing: "15-305-22R_061124.pdf — 31.4 MB — Jun 30, 2024"; "FM1WxM073-980.zip — 3.76 GB — Jun 30, 2024".

[19] **Toyota — Subaru Software Updates portal**
https://www.toyota.com/firmware-updates/subaru/us/en/home
- "The software portal is designed to provide Subaru EV Customers with updates for their vehicle's Multimedia system."
- "Please input your vehicle information in the 'Select A Vehicle' drop down in the upper left corner of this page to che..." (page copy).

[20] **Reddit r/Crosstrek — Head Unit and Firmware versions on 2024 Crosstreks with 11.6" Infotainment**
https://www.reddit.com/r/Crosstrek/comments/176db9z/head_unit_and_firmware_versions_on_2024/
- "I have a 2024 Crosstrek Limited with Navigation that shipped with software version F71WHM033-681 and Map Version: 42498. I recently updated the Map Version to 44725 using a USB Stick with the Map update downloaded from subaru-maps.com."

[21] **LinkedIn — ADIT - Advanced Driver Information Technology**
https://www.linkedin.com/company/adit-jv
- "advanced driver information technology corporation, or adit, is a german/japanese joint venture founded by two leading worldwide corporations, robert bosch car multimedia gmbh and denso corporation."

[22] **WhichTrim — Subaru bulletin WRL-23R (2024 Crosstrek, 2024 Impreza)**
https://whichtrim.com/bulletins/subaru/wrl-23r/
- "(Subaru) has initiated a safety recall for certain 2024 model year Impreza and Crosstrek vehicles."
- "Subaru filed this with NHTSA as a service bulletin dated Oct 26, 2023, received Nov 6, 2023, about the electrical system."


## Sources

[1] https://static.nhtsa.gov/odi/tsbs/2026/MC-11036803-0001.pdf — NHTSA MC-11036803-0001: Subaru TSB 15-305-22R rev 08/20/26 (Gen 4.5 Denso CP1.5 reprogramming)
[2] https://static.nhtsa.gov/odi/tsbs/2024/MC-11005620-0001.pdf — NHTSA MC-11005620-0001: Subaru TSB 15-305-22R rev 07/18/24
[3] https://static.nhtsa.gov/odi/tsbs/2025/MC-11013519-0001.pdf — NHTSA MC-11013519-0001: Subaru TSB 15-305-22R rev 01/17/25
[4] https://static.nhtsa.gov/odi/tsbs/2024/MC-11010908-0001.pdf — NHTSA MC-11010908-0001: Subaru TSB 15-311-23R FOTA via DCM rev 11/07/24
[5] https://static.nhtsa.gov/odi/tsbs/2026/MC-11035631-0001.pdf — NHTSA MC-11035631-0001: Subaru TSB 15-311-23R rev 07/15/26
[6] https://static.nhtsa.gov/odi/tsbs/2025/MC-11013517-0001.pdf — NHTSA MC-11013517-0001: Subaru Cockpit Control Unit Software Update (2025 Legacy/Outback, WRC-24)
[7] https://static.nhtsa.gov/odi/tsbs/2023/MC-10233899-0001.pdf — NHTSA MC-10233899-0001: Subaru TSB 15-268-20R USB Map Data Update Procedure Denso Gen 4
[8] https://www.denso.com/global/en/opensource/ivi/subaru — DENSO: SUBARU Open Source Software Website
[9] https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859 — DENSO: Source-Code_CCU_2023.zip (SUBARU Multimedia 2023 Model or later)
[10] https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322 — DENSO: License-Information_CCU_2023.zip (via Internet Archive copy)
[11] https://linuxfoundation.org/en/press-release/subaru-adopts-agl-software-for-infotainment-on-new-2020-subaru-outback-and-subaru-legacy — Linux Foundation: Subaru Adopts AGL Software for Infotainment on New 2020 Subaru Outback and Subaru Legacy
[12] https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation — Sparktour blog: From bzImage to Nested VMs: Building a Subaru DENSO Head Unit Debug Environment with QEMU/KVM
[13] https://github.com/sparkcyf/subaru-denso-tools — GitHub: sparkcyf/subaru-denso-tools
[14] https://subaru.oemdtc.com/6395/2024-subaru-crosstrek-starlink — 2024 Subaru Crosstrek STARLINK Owner's Manual (MSA5M2419A) text mirror
[15] https://static.oemdtc.com/OwnerManual/MSA5B2407A.pdf — 2024 Subaru Crosstrek Getting Started Guide (MSA5B2407A)
[16] https://www.subaru.com/owners/vehicle-resources/navigation-map-update.html — Subaru: Vehicle Navigation Map Updates
[17] https://www.gen6firmware.com — Gen6 Firmware page (Subaru Outback firmware index)
[18] https://drive.google.com/drive/folders/1934DeFCbt_HCfl5JaINI8qkyyYCvcT8G — Google Drive: June 2024 CP1.5 update folder (FM1WxM073-980.zip)
[19] https://www.toyota.com/firmware-updates/subaru/us/en/home — Toyota: Subaru Software Updates portal (Subaru EV multimedia)
[20] https://www.reddit.com/r/Crosstrek/comments/176db9z/head_unit_and_firmware_versions_on_2024 — Reddit r/Crosstrek: Head Unit and Firmware versions on 2024 Crosstreks with 11.6" Infotainment
[21] https://www.linkedin.com/company/adit-jv — LinkedIn: ADIT - Advanced Driver Information Technology
[22] https://whichtrim.com/bulletins/subaru/wrl-23r — WhichTrim: Subaru bulletin WRL-23R (2024 Crosstrek/Impreza recall)
