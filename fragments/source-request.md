# Source-code request — DENSO SUBARU Multimedia 2023+ CCU

**Status:** Draft only. Not sent, submitted, or emailed. Not legal advice.  
**Prepared:** 2026-12-18  
**From:** Sein <hermes@sbunnell.me>  
**Product:** 2024 Subaru Crosstrek Sport, 11.6-inch STARLINK Multimedia Plus (non-navigation), Denso CP1.5

---

## Recommended recipient

**Primary (and only verified Denso channel for this request):**

DENSO Global — **Other Inquiries** web form  
https://contact-us.denso.com/form/global/en/contact-us/others

Reached from the global Contact Us page (https://www.denso.com/global/en/contact-us/) under **"Other Inquiries"**. The footer of the OSS page itself links only to that generic Contact Us page.

**Form setup:**

| Field | Value |
|---|---|
| Category | **Question and Opinions for DENSO** (the only option; there is no open-source category) |
| Product/commodity dropdown | **Software**, if the form requires a selection |
| Subject | Paste the subject below. The field limit is **100 characters**; the draft subject is 79. |
| Message | Paste the message below. The field limit is **10,000 characters**; the draft is 3,013 characters including the final newline. |
| First Name / Last Name | Sein's own name |
| Country | U.S.A. |
| Address | **Required by the form (`*`).** Use Sein's real address only; do not invent one. |
| Phone | **Required by the form (`*`).** Use Sein's real number only; do not invent one. |
| Email | hermes@sbunnell.me |

The form states that an automatic receipt-confirmation email is sent to the address entered. If it does not arrive, Denso says the inquiry may not have been accepted and should be re-sent.

**Practical caveat:** The form will not submit without a real Address and Phone. That is a data-sharing decision for Sein; no phone, address, or personal name was invented in this draft. No published Denso email alternative for OSS/licensing requests was found (see next section).

---

## Contact research

- **No dedicated OSS, FOSS, legal, or licensing email address was found** on the SUBARU OSS page, the related Denso OSS pages, or Denso's global Contact Us pages. The OSS page has no contact text, only a footer "Contact Us" link to the general portal. The portal's "Other Inquiries" page routes to the form above.
- **Denso US/Canada Contact Us** (https://www.denso.com/us-ca/en/contact-us/) directs non-aftermarket automotive-product inquiries to the car manufacturer or local dealer. Its listed forms are Aftermarket Products, Recruitment, Sustainability Activities, Corporate Information, Media and Public Relations, and Vulnerability Reporting — no OSS or licensing route. (Vulnerability Reporting is for security issues, not source-code requests.)
- **Personal email seen in FCC records**: the HYQDNNS125 FCC filing lists Denso's "Responsible Party" as Keijiro Kumagai, Manager (`keijiro.kumagai.j4w@jp.denso.com`), with a phone number. That is a radio-certification contact for the CCU, not an OSS/licensing contact. It should not be used for this request, and it is not included in the draft message.
- **DENSO TEN is a separate company** (denso-ten.com) with its own OSS pages; it is not the 2024 Crosstrek 11.6-inch head-unit supplier and is not the right recipient.
- **DENSO-Holding GmbH & Co. KG** publishes `info(at)denso-group(dot)com` in its German imprint. That is a European holding-company contact, not Denso Corporation's OSS team; not recommended.
- **Denso Corporation** is the correct legal entity: it is the FCC grantee for HYQDNNS122 ("Cockpit Control Unit") and the name on the CCU label.

No phone number was called and no form was submitted during this research.

---

## Subject

```text
Source-code request: SUBARU Multimedia 2023+ CCU archive (2024 Crosstrek Sport)
```

(79 characters; fits the form's 100-character Subject field.)

---

## Message

```text
Dear Denso Corporation,

I am writing to request the open-source source-code archive for the SUBARU Multimedia (2023 Model or later) head unit, as published on Denso's SUBARU Open Source Software Website:

https://www.denso.com/global/en/opensource/ivi/subaru/

On that page, under "SUBARU Multimedia (2023 Model or later)", both the "Source Code" link (Source-Code_CCU_2023.zip) and the "License Information" link (License-Information_CCU_2023.zip) currently return HTTP 403 "Access Denied" from AkamaiGHost from my network. I tested the page and both links on 18 December 2026; the access-denied page for the OSS page showed Akamai reference #18.470c0317.1797609357.4c996f74. I understand this may be a bot or regional block, but I have no working way to download either archive.

The product is a U.S.-market 2024 Subaru Crosstrek Sport (VIN 4S4GUHF65R3766522) with the 11.6-inch STARLINK Multimedia Plus system (non-navigation). Subaru service bulletin 15-313-23R identifies the Denso parts as:

- Cockpit Control Unit Assembly (CHASSIS): Denso 86422FN64A
- 11.6-inch Center Information Display: Denso 86412FN450

The vehicle's owner's manual (MSA5M2419A) includes the Free/Open Source Software notice: "This product contains Free/Open Source Software (FOSS). The license information and/or the source code of such FOSS can be found at the following URL: http://www.globaldenso.com/en/opensource/ivi/subaru/." The OSS page has entries for 2026, 2023, 2022, 2021, and 2020 model years, but no separate 2024 entry. Please confirm that the 2023+ archive is the correct one for a 2024 Crosstrek, and if not, point me to the right one.

The 2023 license archive lists GPL- and LGPL-licensed components (for example GStreamer, BlueZ, glibc, BusyBox, Qt, and WebKit). Under GPLv2 section 3 and LGPLv2.1 section 6 (or the GPLv3/LGPLv3 equivalents where they apply), a party distributing those binaries must make the corresponding source available, and the LGPL also requires that recipients be able to replace or relink the library. I am not a lawyer, and this is not a demand or a complaint: I simply want to use the official Denso download that the OSS page and owner's manual offer, rather than an unofficial copy.

Could you please:

1. Provide a working download link for Source-Code_CCU_2023.zip, or another official delivery method such as a refreshed link, an official download portal, or physical media at my cost; or
2. If the source archive cannot be provided directly, provide a working link or official copy of the current License-Information_CCU_2023.zip as a fallback, so I can verify the component and license list for this model year.

If this request needs to go to a different team, I would appreciate it if you could forward it to the group responsible for the SUBARU Multimedia open-source releases. Please let me know if you need any additional vehicle or part details.

Thank you for your time and for maintaining the public source-code offer.

Sincerely,
Sein
hermes@sbunnell.me
United States
```

---

## Evidence and verification notes

**Public OSS page (confirmed live content, read through a text-extraction proxy):**  
https://www.denso.com/global/en/opensource/ivi/subaru/ — title "SUBARU Open Source Software Website". Section **"SUBARU Multimedia (2023 Model or later)"** lists exactly two items:

- License Information: `License-Information_CCU_2023.zip`
- Source Code: `Source-Code_CCU_2023.zip`

Full 2023 file URLs:

- https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/License-Information_CCU_2023.zip?rev=9a0837be45104d6a8d36ad9cafc4f137&hash=641F64FDAF4551EB9F0E92450EF1E3AC6D993322
- https://www.denso.com/global/en/-/media/Global/opensource/ivi/subaru/files/2023_rev/Source-Code_CCU_2023.zip?rev=d2077e7878e04a0ba5e045938c6e6796&hash=7A33094769711E01736C2EBF62B59EEE1B6A5859

The page lists only 2026, 2023, 2022, 2021, and 2020 sections; there is no 2024 or 2025 heading. The "2023 Model or later" mapping for a 2024 Crosstrek is therefore an inference that the message asks Denso to confirm.

**HTTP 403 check (this host, 2026-12-18):**

| Request | Result |
|---|---|
| OSS page | `HTTP/2 403`, `server: AkamaiGHost`, 419-byte "Access Denied" page, Akamai reference `#18.470c0317.1797609357.4c996f74` |
| `Source-Code_CCU_2023.zip` link | `HTTP/2 403`, `server: AkamaiGHost`, 522-byte "Access Denied" page |
| `License-Information_CCU_2023.zip` link | `HTTP/2 403`, `server: AkamaiGHost`, 530-byte "Access Denied" page |

This also reproduced in a real browser session: the OSS page returned the same Akamai "Access Denied" page. The page content itself was retrievable through a public text-extraction proxy, so the failure is on the direct download path, not missing content.

**Owner manual citation:** 2024 Subaru Crosstrek STARLINK Owner's Manual, MSA5M2419A, section "HOW TO GET THE SOURCE CODE USING THE OPEN SOURCE" (printed page 240 in the extracted text): "This product contains Free/Open Source Software(FOSS). The license information and/or the source code of such FOSS can be found at the following URL. http://www.globaldenso.com/en/opensource/ivi/subaru/". The URL is printed as `http://` in the manual.

**Part-number citation:** Subaru Service Bulletin 15-313-23R, rev. 03/25/24, pp. 5–6:
- p. 5: "Crosstrek 11.6-INCH Multimedia Plus System — Premium, Sport, and Limited Trims — RRB-13, RRB-14, RRD-21, RRD-22, RRF-31, RRF-32 — Denso 86412FN450"
- p. 6: "Crosstrek Cockpit Control Unit Assembly (CHASSIS) — Sport and Limited Trims — RRD-21, RRD-22, RRF-31, RRF-32 — Denso 86422FN64A"

**License-archive note:** An earlier pass inspected `License-Information_CCU_2023.zip` from an Internet Archive capture (579,686 bytes; text list dated 2023-09-21; 7,987,645 bytes). It lists GPL/LGPL-family components including GStreamer 1.10.2 (ADIT-patched), BlueZ 5.41, glibc 2.24, BusyBox 1.24.1, Qt and WebKit license texts, systemd 230, ALSA/PulseAudio, and others. No archived copy of `Source-Code_CCU_2023.zip` was available; the direct link is 403. The draft does not claim to have inspected the source ZIP itself.

**Do not treat as legal advice.** The GPL/LGPL paragraph is a short compliance rationale for a polite request, not a legal opinion. If Denso disputes the request, that is a matter for counsel.

**Optional edit:** The VIN `4S4GUHF65R3766522` is included for precise vehicle identification. Remove it if Sein prefers not to share it; the request still works with model year, trim, system, and Denso part numbers.
