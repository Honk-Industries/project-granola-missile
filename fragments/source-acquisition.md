# Source Acquisition: Denso SUBARU Multimedia 2023+ CCU Archive

**Scope:** lawful public-source retrieval of Denso's `Source-Code_CCU_2023.zip` and `License-Information_CCU_2023.zip` for the 2023+ Subaru Multimedia CCU. Research date: 2026-12-18. No messages sent, no forms submitted, no purchases, no authentication bypass.

## Bottom line

Both archives were obtained. Denso's own URLs return **HTTP 403 (AkamaiGHost)** from this host, but the **Internet Archive Wayback Machine** has working raw captures of both exact signed URLs:

- Source archive: Wayback capture `20261218154031` — HTTP 200, **756,711,817 bytes**, SHA-256 `0446095887f993bbbaaba25dc70b3b799e49aa71de9a3fa59d2523bd1e74ec79`.
- License archive: Wayback capture `20261213135542` — HTTP 200, **583,540 bytes**, SHA-256 `add749db24471590fcf7de68c7f32ee118500c9238289c588d815e7be5ad7798`.

The downloaded source ZIP passes `unzip -t` and contains **193 files** (816,400,768 bytes uncompressed), including `Graphics/`, `Linux/`, `QNX-PF/`, and `TEL/` trees. Both Wayback payloads match their CDX SHA-1 base32 digests, so the archived copies are internally consistent with the captures.

**Recommendation:** use the two Wayback `id_` URLs below as the working lawful acquisition path. Verify the SHA-256 values (or Wayback CDX digests) after download. Keep Denso's Global contact form only as a fallback for a direct official copy if archive provenance is unacceptable; it was not used.

## URL and status record

| Target | URL | Result |
|---|---|---|
| Denso OSS page, direct | `https://www.denso.com/global/en/opensource/ivi/subaru/` | **403** AkamaiGHost |
| Denso OSS page, readable text copy | `https://r.jina.ai/http://www.denso.com/global/en/opensource/ivi/subaru/` | **200**; lists `SUBARU Multimedia(2023 Model or later)` links |
| Denso legacy domain from owner's manual | `http://www.globaldenso.com/en/opensource/ivi/subaru/` | **301** → `https://www.globaldenso.com/en/opensource/ivi/subaru/` → **301** → `https://www.denso.com/global/en/opensource/ivi/subaru/` → **403** |
| Official source URL | `https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859` | **403** AkamaiGHost, 522-byte HTML |
| Official source URL, older lowercase variant with `la=en` | `https://www.denso.com/global/en/-/media/global/opensource/ivi/subaru/files/2023_rev/source-code_ccu_2023.zip?la=en&rev=d2077e7878e04a0ba5e045938c6e6796&hash=491E01D6B9AC4C0EF7C6BBF60A8D7097` | **403** AkamaiGHost |
| Official license URL | `https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322` | **403** AkamaiGHost, 530-byte HTML |
| Wayback source capture (raw `id_`) | `https://web.archive.org/web/20261218154031id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859` | **200**, `application/x-zip-compressed`, 756,711,817 bytes |
| Wayback license capture (raw `id_`) | `https://web.archive.org/web/20261213135542id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322` | **200**, `application/x-zip-compressed`, 583,540 bytes |
| Denso Global contact form | `https://contact-us.denso.com/form/global/en/contact-us/others` | **200** HTML form; not submitted |

Regional Denso pages were also checked. `jp/ja`, `us-ca/en`, and `de/en` variants of `/opensource/ivi/subaru/` returned 403 or 404. Denso's `/global/en/opensource/sc/subaru/` and `/global/en/opensource/svss/subaru/` pages are **Stereo Camera** OSS pages, not CCU pages.

## Obtained artifacts

Local copies are in `sources/denso/`:

| Artifact | Size | SHA-256 | MD5 | SHA-1 |
|---|---:|---|---|---|
| `Source-Code_CCU_2023.zip` | 756,711,817 bytes | `0446095887f993bbbaaba25dc70b3b799e49aa71de9a3fa59d2523bd1e74ec79` | `292266a52e8dccef2720bdbe8f09424b` | `265f498dcd92e664639b43c446b21b0a6a8a5b50` |
| `License-Information_CCU_2023.zip` | 583,540 bytes | `add749db24471590fcf7de68c7f32ee118500c9238289c588d815e7be5ad7798` | `38528263dd60d6c347a3da82aa69d4c5` | `63b775a2380d2202b0faaa4a6d693cf50ed88f2e` |

### Source ZIP verification

- HTTP metadata for the Wayback capture reports `x-archive-orig-content-length: 756711817`, `x-archive-orig-last-modified: Fri, 29 Sep 2023 10:29:04 GMT`, and `content-disposition: attachment; filename="Source Code_CCU_2023.zip"`.
- `unzip -t` result: `No errors detected in compressed data of Source-Code_CCU_2023.zip`.
- Archive listing: **193 files**, 816,400,768 bytes uncompressed. Visible top-level directories include `Graphics/`, `Linux/`, `QNX-PF/`, and `TEL/`.
- Representative contents include `Linux/AudioManager.zip`, `Linux/bluez5.zip`, `Linux/adit-alsa.tar.bz2`, `Linux/xz-5.2.2.tar.gz`, `QNX-PF/dlt-daemon.zip`, and `QNX-PF/sed_src.zip`. This is the expected mixed Linux/QNX vendors' source drop, not a stub or error page.
- Wayback CDX digest for the `20261218154031` capture is `EZPUTDONSLTGIY43IPCENMQ3BJVIUW2Q`, which equals the base32 SHA-1 of the downloaded file.

### License ZIP verification

- Contains one file: `License Information_CCU_2023.txt` (7,987,645 bytes, dated 2023-09-21).
- HTTP metadata reports `x-archive-orig-content-length: 583540`, `x-archive-orig-last-modified: Mon, 02 Oct 2023 01:23:39 GMT`, and `content-disposition: attachment; filename="License Information_CCU_2023.zip"`.
- Wayback CDX digest for the `20261213135542` capture is `MO3XLIRYBURAFMH2VJFG22J46UHNRDZO`, which equals the base32 SHA-1 of the downloaded file.
- The already-extracted text copy is at `sources/denso/ccu_2023/License Information_CCU_2023.txt`; its parent ZIP matches the hash above.

**Note on CDX sizes:** the CDX `length` field is the WARC record length, not the HTTP payload size (for example, the license capture reports 579,686 in CDX but has HTTP `content-length: 583540`). Use the HTTP content length or local file size for artifact sizing.

## Mirrors and request channels checked

- **Internet Archive item search:** no item matched the exact filenames or a Denso/Subaru CCU source-drop description. The usable copy is the Wayback capture, not a stand-alone IA item.
- **Software Heritage:** origin-search API queries for `Source-Code_CCU_2023`, `Source-Code_CCU_2023.zip`, and `License-Information_CCU_2023` all returned `[]`. Broader `denso`/`subaru` origin searches returned unrelated repositories. No Software Heritage copy found.
- **Search engines / GitHub:** searches for the exact filenames and hash strings found no lawful third-party mirror. The only relevant hits were Denso's own OSS pages, Subaru service bulletins, and unrelated files with similar strings.
- **Denso Global contact form:** `https://contact-us.denso.com/form/global/en/contact-us/others` is reachable (HTTP 200). This is the documented request route if Denso must supply a direct copy. No message or form submission was made.
- **Other Denso OSS pages:** `/opensource/sc/subaru/` and `/opensource/svss/subaru/` cover Stereo Camera OSS, not the Multimedia CCU. The 2022 and 2026 CCU source drops are separate archives and are not substitutes for the 2023+ drop.

## Recommendation

1. Use the Wayback `id_` capture URLs in the table, not Denso's direct URLs from this host. The captures are public copies of Denso's public file links and require no login or access-control bypass.
2. After download, check `shasum -a 256` against the values above. Optionally cross-check the Wayback CDX SHA-1 base32 digest.
3. Store the archives as `sources/denso/Source-Code_CCU_2023.zip` and `sources/denso/License-Information_CCU_2023.zip`, alongside `sources/denso/Source-Code_CCU_2023.zip.403.html` as evidence of the direct Akamai 403.
4. Treat the Denso contact form only as a fallback for an official-channel copy. If used later, cite the exact page and filename, and keep any response with the acquisition record.

## Sources

1. DENSO, “SUBARU Open Source Software Website” (official page, 2023+ entry): https://www.denso.com/global/en/opensource/ivi/subaru/ ; readable text copy: https://r.jina.ai/http://www.denso.com/global/en/opensource/ivi/subaru/
2. DENSO, `Source-Code_CCU_2023.zip` official link (HTTP 403 from this host): https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859
3. Internet Archive Wayback Machine, raw source capture `20261218154031` (HTTP 200): https://web.archive.org/web/20261218154031id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859
4. DENSO, `License-Information_CCU_2023.zip` official link (HTTP 403 from this host): https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322
5. Internet Archive Wayback Machine, raw license capture `20261213135542` (HTTP 200): https://web.archive.org/web/20261213135542id_/https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322
6. Internet Archive Wayback CDX API (capture metadata and SHA-1 digests): https://web.archive.org/cdx/search/cdx?url=denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/&matchType=prefix&output=json&fl=timestamp,original,statuscode,mimetype,length,digest
7. Internet Archive Wayback page snapshot showing the lowercase/`la=en` link variants (2024-04-22): https://web.archive.org/web/20240422184145/https://www.denso.com/global/en/opensource/ivi/subaru/
8. DENSO Global contact form (HTTP 200; not submitted): https://contact-us.denso.com/form/global/en/contact-us/others
9. Software Heritage API, origin search (empty for exact filenames): https://archive.softwareheritage.org/api/1/origin/search/Source-Code_CCU_2023/?limit=10 ; https://archive.softwareheritage.org/api/1/origin/search/License-Information_CCU_2023/?limit=10
10. DENSO Stereo Camera OSS page, showing the separate `sc`/`svss` product families: https://www.denso.com/global/en/opensource/sc/subaru/ ; https://www.denso.com/global/en/opensource/svss/subaru/
