# Open-source components in Denso's 2023+ Subaru CCU licence bundle

**Research date:** 2026-12-18. Public-source, offline-only work. No hardware purchased or modified.
**Scope:** Denso `License-Information_CCU_2023.zip`, the "License Information" archive listed under **SUBARU Multimedia (2023 Model or later)** on Denso's Subaru open-source page [S1]. This is the licence bundle only; the matching `Source-Code_CCU_2023.zip` was not retrievable from this network.
**Artifacts:** `lab/catalog/packages.csv` (863 rows), `lab/catalog/packages.json` (provenance, summary, 169-section map, 863 records), `lab/catalog/build_catalog.py` (parser, re-runnable).

## Bottom line

- The archive is one 7,987,645-byte text file, **156,070 lines**, reachable only through the Internet Archive from here: direct Denso/download returned **HTTP 403 (Akamai)** on 2026-12-18, while the Wayback capture of **2026-12-13 13:55:42 UTC** returned the same 583,540-byte zip (`sha256 add749…7798`) [S2][S3].
- Parsing the package-header blocks and licence sections yields **813 package records**: **766 Yocto/OpenEmbedded ipk-format packages** from the ADIT embedded-Linux rootfs and **47 Denso RPM-format package identities** (29 distinct package names) on the Denso/QNX-facing side. A further **50 third-party OSS components** are disclosed *inside* Denso RPM packages rather than as separate packages. CSV total: **863 rows**.
- The Linux rootfs is essentially **all OSS** and is dominated by GPL/LGPL: **367** ipk rows are GPL-2.0, 56 LGPL-2.1, 34 LGPL-2.0, 55 MIT, 45 BSD-3-Clause, 68 PSF (Python), 29 MPL-2.0, 25 BSL-1.0. The one explicitly proprietary ipk package is `adit-aauto-input` ("This source code is proprietary of ADIT").
- The Denso RPM layer is mostly **proprietary**: 43 of 47 RPM identities are proprietary, 3 are mixed (`alap_bt`, `alap_wifi`, `tel_wifi_pkg`), and 1 is OSS (`smartDeviceLinkCore_content_pkg` 0.1.0, BSD-3-Clause). The proprietary packages disclose embedded OSS: **Qt/QtWebKit** inside the `fbrws` browser, **Starling/Feathers/as3corelib/Tweener** ActionScript libraries inside `HmiProduct`, plus libtiff, libjpeg, libpng, zlib, OpenSSL, curl, jansson, yajl, Boost, WebRTC, Expat, FreeType, PCRE2, cJSON, c-ares and Wapiti. **Nuance Dragon Drive Framework** (`ddfw_pkg`) is disclosed as proprietary.
- **Versions are old.** The Linux guest image carries **Linux 4.9.52**, **glibc 2.24**, **OpenSSL 1.0.2l**, **BusyBox 1.24.1**, **systemd 230**, **Python 2.7.12/3.5.2**, **GStreamer 1.10.2**, **BlueZ 5.41**, **ConnMan 1.33**, **wpa_supplicant 2.6**, **ntpd 4.2.8p8**, **OpenSSH 7.3p1**, **curl 7.52.1**, **bash 3.2.48**, **binutils 2.17.50.0.12**, **Perl 5.22.1**, **Boost 1.67.0**, and a **2013–2014-era Qt/QtWebKit** (exact Qt version not stated). Treat the unit as an untrusted network device and a legacy embedded platform, not a maintained OS.

## Provenance

| Field | Value |
|---|---|
| Listing page | `https://www.denso.com/global/en/opensource/ivi/subaru` (entry "SUBARU Multimedia (2023 Model or later)" ) [S1] |
| Original URL | `https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322` [S2] |
| Retrieved from | `https://web.archive.org/web/20261213135542id_/` + original URL (Wayback capture 2026-12-13 13:55:42 UTC; `x-archive-src spn2-20261213154649`) [S3] |
| Retrieval date | 2026-12-18 (direct fetch: HTTP 403; archive fetch: HTTP 200) |
| Local zip | `sources/denso/ccu_2023/License-Information_CCU_2023.zip` — 583,540 bytes — SHA-256 `add749db24471590fcf7de68c7f32ee118500c9238289c588d815e7be5ad7798` |
| Local text | `sources/denso/ccu_2023/License Information_CCU_2023.txt` — 7,987,645 bytes, 156,070 lines — SHA-256 `976e66a8a7ea678e10120d68ef9ce9a3f8b74d370738759a21b53e7edb9d128f` |
| Bundle date | zip entry `License Information_CCU_2023.txt` timestamp 2023-09-21 11:39; HTTP `Last-Modified` 2023-10-02 |
| Matching source archive | `Source-Code_CCU_2023.zip` listed at Denso; HTTP 403 from this network on 2026-12-18; **not retrieved** |
| Extra provenance | `sources/denso/ccu_2023/PROVENANCE.json` |

## How the catalogue was built

The text is a concatenation of licence sections. A section opens with one or more package-header lines in one of two formats:

- **ipk (Yocto/OpenEmbedded):** `name-version-rN.arch` with `arch` in `corei7_64`, `gr_mrb_64`, `all` (e.g. `systemd-230+git0+3a74d4fc90-r0.corei7_64`). A handful of names use `mdnsresponder-878.260.1-mdnsresponder_g04.corei7_64`; these are normalised to the same format. Both `python2.7` and `python3.5` package families, split subpackages (`-plugins-base-alsa`, `-module-*`, `-loader-*`) and `-dev`-less runtime packages are present, which is the signature of an OpenEmbedded/Genivi build.
- **RPM (Denso):** `name-version-release.arch` with `arch` in `x86_64`/`noarch` (e.g. `HmiProduct-0.1.20211127-2138713.noarch`, `fbrws_20sbr-1.00-R017.x86_64`, `Denso_Cinemo_SDK-1.235.8.100909_RW-0.x86_64`).

There are **169 such sections**. Each section's package list is followed by the licence text covering it; the parser assigns that section's licence to every package header in the section. Sections were checked by hand against their text; `SECTION_LICENSE` in `build_catalog.py` is the curated map and `auto_detected_license` in the JSON preserves a title-scanner result for audit. Embedded third-party components are emitted as separate rows only for sections that contain **only** Denso RPM headers and disclose a named/obvious third-party component (for example Qt/QtWebKit under `fbrws`, or libjpeg under `Denso_Cinemo_SDK`).

**Read the licence column as "Denso's section licence", not as an upstream SPDX audit.** Denso groups packages by the licence text it attaches. A few section assignments look like compliance-list grouping rather than the component's own SPDX expression: most visibly, 364 ipk packages sit in the single **GPL-2.0** section (including `systemd`, `glibc-gconv` and most GStreamer plugin subpackages whose upstream code is LGPL), and `busybox-udhcpc` sits in the OpenSSH BSD section. `busybox-udhcpc` was overridden to GPL-2.0 with a note; the other section values are left as the bundle states and flagged in `license_note`. Verify against upstream metadata and the missing source archive before relying on any single row for compliance.

## Inventory by ecosystem

Counts are package records in the CSV. "Embedded" counts third-party components disclosed inside Denso RPM packages, not installable Linux packages. The complete list of 40 ecosystem buckets (including small Denso buckets) is in `packages.json` → `ecosystems`.

| Ecosystem | Packages | Embedded | Ownership | Main versions in bundle | Licences (counts) |
|---|---:|---:|---|---|---|
| GStreamer | 142 | 0 | OSS 142 | 1.10.2 (base_g01, bad_g04, good_g02; ADIT git suffixes) + core/RTSP/ADIT/Sasken/media-SDK entries | GPL-2.0 134, LGPL-2.0 5, LGPL-2.1 3 |
| ALSA / PulseAudio / audio libs | 87 | 0 | OSS 87 | PulseAudio 9.0 (34), ALSA 1.1.2 (19), 1.1.1 (7), Jack2 git, codecs | GPL-2.0 62, BSD-3-Clause 8, ISC 6 |
| Networking | 75 | 0 | OSS 75 | ppp 2.4.7, lighttpd 1.4.41, OpenSSH 7.3p1, libnl 3.2.28, curl 7.52.1, NTP 4.2.8p8 | GPL-2.0 27, BSD-3-Clause 24, LGPL-2.1 7 |
| Python | 75 | 0 | OSS 75 | Python 3.5.2 (39), 2.7.12 (29), dbus-python 1.2.4, setuptools 22.0.5 | PSF-2.0 68, MIT 3, LGPL-2.1 2 |
| Base OS utilities / system tools | 53 | 0 | OSS 53 | util-linux 2.28.1 (23), shadow 4.2.1, bash 3.2.48, kmod 23 | GPL-2.0 42, MIT 3, LGPL-2.1 2 |
| D-Bus / automotive middleware | 52 | 0 | OSS 52 | D-Bus 1.10.10, CommonAPI 3.1.10.x, vsomeip 2.7.0, DLT daemon, AudioManager, persistence | MPL-2.0 26, LGPL-2.1 14, LGPL-2.0 4 |
| Mesa / graphics / fonts | 52 | 0 | OSS 52 | gdk-pixbuf 2.34.0 (14), Mesa 13.0.6 (7), fontconfig 2.12.1, Cairo 1.14.6 | MIT 21, LGPL-2.0 20, LGPL-2.1 3 |
| Libraries (general) | 40 | 0 | OSS 40 | PostgreSQL 9.4.8 (4), GEOS 3.8.1, ICU 57.1, libpci 3.5.1 | MIT 9, GPL-2.0 7, BSD-3-Clause 5 |
| Storage / filesystems | 36 | 0 | OSS 36 | e2fsprogs 1.43 (7), libxml2 2.9.4, ntfs-3g 2013.1.13, bzip2 1.0.6 | GPL-2.0 29, bzip2-1.0.6 2, Info-ZIP 2 |
| Boost | 25 | 0 | OSS 25 | 1.67.0 (all 25) | BSL-1.0 25 |
| Perl | 20 | 0 | OSS 20 | 5.22.1 (all 20) | Artistic-1.0 OR GPL-1.0+ 20 |
| Denso HMI (ActionScript) | 15 | 10 | proprietary 15 | HmiProduct 0.1.20211118 / 20211127 / 20211128 | Proprietary (Denso); bundled OSS disclosed |
| Debug / tracing / benchmarks | 12 | 0 | OSS 12 | strace 4.13, apitrace git, lmbench 3.0, iozone 434, iperf 2.0.5 | GPL-2.0 6, BSD-3-Clause 2, LGPL-2.1 2 |
| Denso platform / drivers | 12 | 0 | proprietary 12 | dvb_usb_v2, usb2ts, hydra_*, oska, sdio, slot_*, uart, unifi 0.0.1 | Proprietary (Denso); bundled OSS disclosed |
| BlueZ / Bluetooth | 10 | 0 | OSS 10 | BlueZ 5.41 (4), SBC 1.3, PulseAudio BT modules 9.0 (5) | GPL-2.0 10 |
| OpenSSL / crypto | 10 | 0 | OSS 10 | OpenSSL 1.0.2l (5), ca-certificates 20160104, cryptsetup 1.7.5, libgcrypt 1.7.3 | OpenSSL 5, GPL-2.0 3, MPL-2.0 1 |
| glibc | 10 | 0 | OSS 10 | glibc 2.24 / 2.24+2016.11+25 | GPL-2.0 7, LGPL-2.1 3 |
| systemd / udev | 10 | 0 | OSS 10 | systemd 230+git (230) | GPL-2.0 8, LGPL-2.1 1, MIT AND GPL-2.0 1 |
| Terminal / ncurses | 8 | 0 | OSS 8 | ncurses 6.0+20160625 (8) | MIT 8 |
| Wayland / Weston | 8 | 0 | OSS 8 | Wayland 1.13 (git), Weston 2.0 (git), weston plugins, Waltham 0.1.0, wayland-ivi-extension | MIT 7, Apache-2.0 1 |
| Build / tooling | 6 | 0 | OSS 6 | binutils 2.17.50.0.12, elfutils 0.148, pkg-config 0.29.1 | GPL-2.0 6 |
| ConnMan / modem | 6 | 0 | OSS 6 | ConnMan 1.33 (3), oFono 1.18 (2), Neard 0.16 | GPL-2.0 6 |
| Package management | 6 | 0 | OSS 6 | opkg 0.3.3, RPM 5.4.16, smartpm 1.5 | GPL-2.0 3, LGPL-2.1 2, MIT 1 |
| Security / TPM / crypto | 6 | 0 | OSS 6 | GnuPG 1.4.7, keyutils 1.5.9, libseccomp 2.3.1, tpm2.0-tools 1.1.3 / tss 1.1.2 | GPL-2.0 3, BSD-3-Clause 2, LGPL-2.1 1 |
| ADIT integration | 5 | 0 | proprietary 1, OSS 4 | adit-alsa-arate-* (3), adit-udev-adaptions, adit-aauto-input | LGPL-2.1 3, Proprietary 1, GPL-2.0 1 |
| EFL | 4 | 0 | OSS 4 | eet, eina, libeet1, libemile1 — 1.15.1 | BSD-2-Clause 2, LGPL-2.1 2 |
| BusyBox | 3 | 0 | OSS 3 | 1.24.1 (`busybox`, `busybox-syslog`, `busybox-udhcpc`) | GPL-2.0 3 (udhcpc override; see caveat) |
| Cinemo | 3 | 7 | proprietary 3 | Denso_Cinemo_SDK 1.182.5.101494_US; 1.235.8.100909_JP; 1.235.8.100909_RW | Proprietary SDK; bundled OSS disclosed |
| Denso service framework | 3 | 1 | proprietary 3 | service_manager_pkg, service_container_pkg, bus_proxy_pkg (0.CIBUILD.x) | Proprietary; jansson disclosed |
| Device / media / USB tools | 3 | 0 | OSS 3 | v4l-utils / libv4l / media-ctl 1.10.1 | GPL-2.0 3 |
| Qt / WebKit | 3 | 1 | proprietary 3 | fbrws_20fhi 1.00-R041; fbrws_20sbr 1.00-R012/R017 | Proprietary browser; Qt/QtWebKit disclosed |
| Wi-Fi / Bluetooth firmware | 3 | 3 | mixed 3 | alap_bt 0.0.1.1, alap_wifi 0.0.1.1, tel_wifi_pkg 0.CIBUILD.0 | Denso wrapper; qcacld/wpa_supplicant disclosed |
| Denso navigation | 2 | 16 | proprietary 2 | navigation 0.0.1 and 0.0.2 | Proprietary; 16 disclosed components |
| Linux kernel | 2 | 0 | OSS 2 | kernel-modules 4.9.52+t_dn+... (gr_mrb_64), perf 4.9.52 | GPL-2.0 2 |
| Denso BSP | 1 | 0 | proprietary 1 | bsp_related_files 0.0.6.0 | Proprietary |
| Denso framework (Dragon Drive) | 1 | 6 | proprietary 1 | ddfw_pkg 0.1.0 | Proprietary; Nuance Dragon Drive |
| Denso service (DTV) | 1 | 2 | proprietary 1 | dtv_service_pkg 0.CIBUILD.0 | Proprietary; BSD-3, IJG, libpng, OpenSSL, zlib disclosed |
| Denso service (audio) | 1 | 2 | proprietary 1 | audio_dlsv_service 1.0.0 | Proprietary; yajl (ISC), MIT disclosed |
| Denso service (link) | 1 | 1 | proprietary 1 | welinkservice_pkg 0.CIBUILD.0 | Proprietary; jansson (MIT) disclosed |
| SmartDeviceLink | 1 | 1 | OSS 1 | smartDeviceLinkCore_content_pkg 0.1.0 | BSD-3-Clause |

## Key components and likely build systems

"Likely build system" is inferred from the component/version plus the package format; exact recipes live in the missing source archive. The Yocto ipk naming and `corei7_64` architecture make **Yocto/OpenEmbedded (BitBake)** the build system for the Linux guest packages.

| Component | Version(s) in bundle | Licence (bundle section) | Likely build system | Location / ownership |
|---|---|---|---|---|
| Qt Toolkit + QtWebKit | not stated; Qt copyright 2013–2014 Digia (Qt 5 era), QtWebKit headers in `browsercommon/qt/include/QtWebKit` | LGPL-2.1 / GPL-3.0 / BSD-3-Clause (Qt); LGPL/BSD for WebKit | qmake + WebKit build scripts | `fbrws_20fhi`, `fbrws_20sbr` — proprietary Denso browser, OSS embedded |
| GStreamer | 1.10.2 (ADIT-patched: `base_g01`, `bad_g04`, `good_g02`), plus `gstreamer-media-sdk`, Sasken plugin | GPL-2.0 for most plugin subpackages in bundle; LGPL-2.0/2.1 for core, ADIT plugin, Sasken | autotools (GStreamer 1.10) | 142 ipk packages, OSS |
| Wayland / Weston | Wayland 1.13 (git snapshot), Weston 2.0 (git), weston-plugins, Waltham 0.1.0, wayland-ivi-extension 2.0 | MIT (wayland-ivi-extension section Apache-2.0) | autotools | 8 ipk packages, OSS |
| BlueZ | 5.41 | GPL-2.0 | autotools | 9 packages incl. OBEX, ALSA/PulseAudio modules; sbc 1.3. OSS |
| ConnMan | 1.33 (client, session-policy local); oFono 1.18; Neard 0.16 | GPL-2.0 | autotools | 6 packages, OSS |
| OpenSSL | 1.0.2l | OpenSSL + SSLeay double licence | Perl `Configure` + make | `openssl`, `libcrypto1.0.2`, `libssl1.0.2`, conf, engines; OSS |
| systemd / udev | 230+git0+3a74d4fc90 (7 packages), systemd-bootchart 230+git dcb… | GPL-2.0 per bundle section (upstream systemd is LGPL-2.1+); systemd-compat-units: MIT AND GPL-2.0 | autotools (Meson only from v239) | 10 packages, OSS |
| glibc | 2.24; libc6 2.24+2016.11+25 | LGPL-2.1 (`libc6`, `ldd`) / GPL-2.0 (`glibc-gconv-*`) per section | GNU autotools (configure/make) | 10 packages, OSS |
| BusyBox | 1.24.1 | GPL-2.0 | Kconfig + make | `busybox`, `busybox-syslog`, `busybox-udhcpc`; OSS |
| Python | 2.7.12 (29 pkgs), 3.5.2 (39 pkgs); dbus-python 1.2.4; setuptools 22.0.5 | PSF-2.0 for Python; MIT for dbus-python/setuptools | `./configure` + make | 75 packages, OSS |
| Linux kernel | 4.9.52 (kernel-modules 4.9.52+t_dn+r3_linux_4.9_g26_012; perf 4.9.52) | GPL-2.0 | Kbuild | 2 packages, OSS |
| Cinemo SDK | 1.182.5.101494_US; 1.235.8.100909_JP; 1.235.8.100909_RW | Proprietary commercial SDK | vendor SDK build | 3 RPM identities, proprietary; discloses libtiff, libjpeg, curl docs, MIT, ISC, Bitstream Vera |
| SmartDeviceLink Core | 0.1.0 | BSD-3-Clause | CMake | 1 RPM package, OSS |
| Boost | 1.67.0 | BSL-1.0 | Boost.Build (b2) / CMake | 25 packages + embedded copy in navigation |
| Perl | 5.22.1 | Artistic-1.0 OR GPL-1.0+ (bundle text: Artistic) | Perl Configure + make | 20 packages, OSS |
| D-Bus / automotive middleware | D-Bus 1.10.10; CommonAPI 3.1.10.x; vsomeip 2.7.0; DLT daemon (git); AudioManager (git); persistence 1.0–1.1 | MPL-2.0 / LGPL-2.1 / LGPL-2.0 / AFL-2.1 OR GPL-2.0+ | CMake for CommonAPI/vsomeip/DLT/AudioManager; autotools for D-Bus | 52 packages, OSS |
| ALSA / PulseAudio | ALSA lib 1.1.2, alsa-utils 1.1.2, alsa-plugins 1.1.1; PulseAudio 9.0 | LGPL-2.1 / GPL-2.0 / MIT vary by subpackage | autotools | 87 packages, OSS |
| Mesa / graphics | Mesa 13.0.6 (7 packages), Cairo 1.14.6, Pango 1.40.1, fontconfig 2.12.1, gdk-pixbuf 2.34.0, icu 57.1 | MIT, LGPL-2.0/2.1, MPL-1.1 (spatialite) | autotools/Meson | 52 packages, OSS |
| Networking services | OpenSSH 7.3p1; curl/libcurl 7.52.1; lighttpd 1.4.41; NTP 4.2.8p8; wpa_supplicant 2.6; hostapd 2.6; dnsmasq 2.78; dhclient 4.3.4 | BSD-3-Clause, curl, GPL-2.0, ISC | autotools / CMake / make | 75 packages, OSS |
| HMI ActionScript stack | Starling (Gamua), Feathers UI (Joshua Tynjala), ActionScript Thread Library, Away Foundation library, BMPDecoder 1.0, BeInteractive!/Spark, Tweener, as3corelib (Adobe) | BSD-2-Clause, Apache-2.0, MIT, BSD-3-Clause (each disclosed) | Adobe AIR / ActionScript library build | `HmiProduct` 15 builds — proprietary package, OSS embedded |
| Navigation stack | navigation 0.0.1: zlib, Boost, WebRTC, bzip2, Expat, FreeType, SGI GLU/B, Dropbox MIT, Khronos, BSD-2 code. navigation 0.0.2: React Native npm `diag-ui`, `react-native-aliyun-video`, `whale-m` attribution | Zlib, BSL-1.0, BSD-2/3, MIT, FTL, SGI-B-2.0, bzip2, attribution HTML | proprietary app; React Native (npm/Gradle/Xcode) | `navigation` 0.0.1/0.0.2 — proprietary; 16 embedded components disclosed |
| Nuance Dragon Drive | 10.10.2018 | Proprietary (Nuance) | Nuance SDK | `ddfw_pkg`; also discloses PCRE2 (BSD-3), cJSON (MIT), c-ares (MIT), OpenSSL, Wapiti (BSD-2) |

## Proprietary vs OSS: what is flagged

**OSS (766 package records):** 765 of the 766 ipk-format rows (all except `adit-aauto-input`, flagged proprietary) plus `smartDeviceLinkCore_content_pkg` 0.1.0 — a Denso RPM package, but open-source SmartDeviceLink Core under BSD-3-Clause.

**Proprietary Denso RPM identities (43):**
`Denso_Cinemo_SDK` (3 versions; commercial Cinemo SDK), `HmiProduct` (15 builds), `fbrws_20fhi` + `fbrws_20sbr` (3), `navigation` (2), `ddfw_pkg`, `dtv_service_pkg`, `audio_dlsv_service`, `welinkservice_pkg`, `bus_proxy_pkg`, `service_container_pkg`, `service_manager_pkg`, `bsp_related_files`, `dvb_usb_v2_prd`, `usb2ts_usb_prd`, `hydra_core_prd`, `hydra_proxy_prd`, `hydra_sdio_prd`, `oska_prd`, `sdio_prd`, `sdio_uif_prd`, `slot_shc_prd`, `slot_ushc_prd`, `uart_prd`, `unifi_sdio_prd`.
Embedded proprietary: **Nuance Dragon Drive Framework** (`ddfw_pkg`).

**Mixed (3):** `alap_bt`, `alap_wifi`, `tel_wifi_pkg` — Denso RPM wrappers whose sections disclose OSS drivers/supplicant (Linux kernel text, Qualcomm qcacld, wpa_supplicant/hostapd).

**Unknown (1 ipk):** `pointercal-0.0-r11.gr_mrb_64` — bundle says the COPYING file is blank.

**Denso proprietary packages still carry OSS obligations.** `fbrws` is a proprietary browser embedding Qt/QtWebKit (LGPL/GPL/BSD); `HmiProduct` embeds ActionScript libraries under BSD-2/Apache-2.0/MIT; `Denso_Cinemo_SDK` discloses libtiff, libjpeg, curl docs, MIT and ISC pieces; `navigation` discloses zlib, Boost, WebRTC, Expat, FreeType, bzip2, SGI and others. These disclosures mean the matching source archive (or a written offer) matters even though the top-level Denso packages are proprietary.

## Licence and compliance notes

- **GPL/LGPL leverage.** The Linux rootfs has **367 GPL-2.0**, **56 LGPL-2.1** and **34 LGPL-2.0** ipk package records. GPL-2.0 source availability is the main compliance hook; the GPL-2.0 section alone covers 364 ipk packages plus 13 Denso package headers. LGPL obligations touch `libc6`, ALSA, PulseAudio, GStreamer core, Qt/QtWebKit (inside proprietary `fbrws`) and several libraries.
- **Qt/WebKit.** Bundle contains a very long Qt/WebKit source-file licence dump (roughly lines 25,444–75,190), with Qt Toolkit copyright 2013/2014 Digia, `$QT_BEGIN_LICENSE:BSD$`, FDL-1.3 documentation notices and QtWebKit headers (`qwebsettings.h`, `qwebkitglobal.h`, `qwebframe.h`, `qwebpage.h`). No Qt version string is in the bundle. This is a 2014-era Qt 5 / QtWebKit stack; QtWebKit has been unmaintained since the mid-2010s.
- **Mostly permissive lower layer.** The QNX/binary side of the document is not package-indexed: after the last package section (line 76,336) the remaining ~79,700 lines consist of per-file notices (for example `bin/pidin`, first at line 77,568) and `This software contains Third party open source software as follows` sections ending in `SPDXv2.6:` tags. Those tags are overwhelmingly **BSD-3-Clause (622)**, **OpenSSL (348)**, **ISC (324)**, **non-SPDX (298)**, **BSD-2-Clause (218)**, **BSD-4-Clause (164)** and **MIT (145)** — consistent with QNX/FreeBSD/NetBSD-derived code plus OpenSSL. These are not counted in the 813 package records, but they are part of the bundle's compliance surface.
- **EOL / risky versions to track.** OpenSSL 1.0.2l (2017, no upstream security support), Linux 4.9.52, glibc 2.24, Python 2.7.12 + 3.5.2, BusyBox 1.24.1, systemd 230, BlueZ 5.41, ConnMan 1.33, wpa_supplicant 2.6, ntpd 4.2.8p8, OpenSSH 7.3p1, curl 7.52.1, bash 3.2.48, binutils 2.17.50.0.12, Qt/QtWebKit 2014-era, GStreamer 1.10.2. This is a 2016–2018-era Genivi/ADIT Linux stack with later Denso app builds (2018–2021).
- **No Denso source here.** The licence archive is not source code. `Source-Code_CCU_2023.zip` is listed by Denso but returned HTTP 403 from this network on 2026-12-18; a different network, browser session, or a direct Denso request is required. Without it, the exact Yocto recipe versions, patches and build flags remain unverified.
- **Section-vs-upstream caveat.** `license` is Denso's section licence. The most visible artifacts are the 377-entry GPL-2.0 section (364 ipk packages + 13 Denso headers, including LGPL `systemd`/`glibc-gconv`/GStreamer subpackages) and `busybox-udhcpc` in the OpenSSH section. Use `license_note` + `section_lines` in the artifacts, and re-check against upstream metadata before legal reliance.

## Files produced

- `lab/catalog/packages.csv` — flat table, 863 data rows (864 lines including header). Columns: `record_type, format, package, version, release, arch, ecosystem, component, license, license_note, ownership, likely_build_system, source_line, section_lines, bundled_in, notes`. Rows: 766 ipk + 47 rpm + 50 embedded = 863 data rows.
- `lab/catalog/packages.json` — provenance + hashes, summary counts, 40 ecosystem summaries, 169-section audit map, and the 863 records.
- `lab/catalog/build_catalog.py` — parser/classifier; deterministic regeneration from the local text and zip.
- `sources/denso/ccu_2023/` — retained zip (583,540 bytes), extracted text (7,987,645 bytes), `PROVENANCE.json`.

## Limits / next checks

1. Obtain `Source-Code_CCU_2023.zip` from another network or Denso; then diff Yocto recipe versions against the 766 ipk names and identify ADIT patches (suffixes like `+adit+git+gst+plugins+bad_g04`, `HF1691`) that are not upstream GStreamer 1.10.2.
2. Verify the licence-section assignments against the source archive, especially the 377-entry GPL-2.0 section (364 ipk packages + 13 Denso headers) and `systemd`, `glibc-gconv`, GStreamer plugins and `busybox-udhcpc`.
3. Confirm whether `adit-*` wrapper packages are ADIT proprietary with OSS exceptions; only `adit-aauto-input` states proprietary explicitly.
4. Treat Qt/QtWebKit version as unresolved; source headers or the source archive would pin it (likely Qt 5.2–5.4 based on 2013–2014 Digia copyright dates).

## Sources

- [S1] DENSO, "SUBARU Open Source Software Website" (listing page; "SUBARU Multimedia (2023 Model or later)" license and source-code links), `https://www.denso.com/global/en/opensource/ivi/subaru` — accessed 2026-12-18 (via web capture and prior retrieval).
- [S2] DENSO, `License-Information_CCU_2023.zip` (2023_rev), original URL as recorded in `PROVENANCE.json` — direct request returned HTTP 403 (Akamai Access Denied) on 2026-12-18.
- [S3] Internet Archive Wayback Machine capture `20261213135542` of [S2], `https://web.archive.org/web/20261213135542id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?...` — retrieved 2026-12-18; SHA-256 `add749db24471590fcf7de68c7f32ee118500c9238289c588d815e7be5ad7798`.
