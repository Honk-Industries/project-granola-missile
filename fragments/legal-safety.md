# Legal, Safety, Warranty, and Cybersecurity Constraints — Project Granola Missile

**Subject:** 2024 Subaru Crosstrek Sport, 11.6-inch STARLINK infotainment system (Denso Gen 4.5 “CP1.5” Cockpit Control Unit / Center Information Display). Research is assumed to be on a **separately purchased salvage head unit**, offline on a bench, with eventual in-vehicle use only after bench validation.  
**Date:** 2026-12-18. **Status:** research memo, not legal advice. Law, agency guidance, and the DMCA rulemaking are moving targets; verify current text before acting.

## 0. Bottom line

- **The low-risk path is a dedicated salvage unit, offline, with the DCM left in its original vehicle.** Subaru’s own service bulletin is unusually blunt: DCMs must never be swapped, and “AT NO TIME is the DCM to be powered up in a vehicle other than the one it was placed in during manufacturing.” [1] Treat bench power of a DCM the same way: don’t.
- **Copyright-wise, the strongest cover is the current vehicle exemption, not the consumer-device exemption.** 37 C.F.R. § 201.40(b)(13) permits circumvention that is a necessary step for “diagnosis, repair, or lawful modification of a vehicle … function,” subject to important limits. [2] The consumer-device exemption, § 201.40(b)(15), covers diagnosis/maintenance/repair but **not modification**. Security research is covered separately by § 201.40(b)(18). [2]
- **The exemption is not a safe harbor from safety, emissions, warranty, contract, insurance, or privacy law.** The rule says so expressly for DOT/EPA regulations, and the vehicle exemption only reaches “lawful” modification. [2]
- **The head unit is not a standalone toy.** Subaru’s 2024 Crosstrek owner’s manual warns that removing the genuine audio/navigation system can make the combination-meter display, rear-view image and help lines, vehicle settings, climate control, and clock inoperable. [3] A modified unit that disables or delays the backup camera is a safety and FMVSS 111 problem, not just a warranty problem. [4]
- **Warranty:** Subaru’s 2024 warranty excludes malfunctions “due to” unauthorized alterations or non-approved parts. [5] Magnuson-Moss bars a blanket “void if you use third-party parts/service” rule, but does not require Subaru to pay for damage actually caused by a modification. [6][7][8]
- **Salvage sourcing:** lawful acquisition is a condition of the DMCA exemptions. A stolen or untraceable unit gets no exemption and creates receiving-stolen-property exposure. Check NICB and NMVTIS, keep a bill of sale, and do not buy a unit with a removed serial or cut harness. [2][9][10][11][12]
- **Privacy:** the head unit stores locally the sort of data Subaru says it cannot remotely collect — navigation trips, phone profiles, CarPlay/Android Auto data, driver profiles. [13] A salvage unit may contain the prior owner’s data. Factory-reset it before connecting to Wi-Fi, a phone, or a cellular/DCM path. [13][14][15]
- **Disclosure:** Subaru now operates a vulnerability disclosure program through IssueHunt (publicly listed; reported launched August 27, 2026), covering Subaru web properties and vehicles; it is disclosure-only, not a paid bounty. [16][17] Report privately, do not touch Subaru’s cloud or other people’s vehicles, and do not publish exploit tooling or keys. [2][18][19]

---

## 1. The device, and why its integration drives the analysis

The 2024 Crosstrek’s 11.6-inch unit is a Denso Gen 4.5 CP1.5 “Cockpit Control Unit” (CCU) / Center Information Display. Subaru’s 2024 audio/navigation exchange bulletin identifies the 11.6-inch Multimedia Plus system (Premium, Sport, Limited) as part 86412FN450 and the navigation version as 86412FN45A; the associated CCU assemblies are 86422FN64A / 86422FN67A. [20]

Three practical consequences:

1. **It is integrated with vehicle functions.** The 2024 owner’s manual’s “Modification of Your Vehicle” section warns: “Do not remove the genuine SUBARU navigation and/or audio system. Doing so could cause the following functions to be inoperable: Combination meter display (color LCD), Rear view image and help lines, Vehicle settings, Climate control, Clock.” [3] The STARLINK manual separately says: “Do not disassemble or modify the unit. Doing so may result in an accident, fire or electric shock.” [21]
2. **Subaru treats the audio stack and the telematics DCM as a VIN-bound system.** The DCM sits directly below the head unit on the same brackets. [1] The exchange bulletin warns that if an audio system is swapped for diagnosis, the DCM must remain with the original vehicle “or network communications will be severed,” and that the SiriusXM ESN is assigned by VIN so moving audio units disrupts SXM. [20]
3. **Official updates are not generic USB side-loads.** For 2024 Impreza/Crosstrek, Subaru’s software-update TSB says reprogramming by USB alone is **not applicable**; SSM5-R and USB are required. The update must use the complete file set — never mix files from different releases. [22] FOTA on Gen 4.5 is delivered through the DCM and requires an active STARLINK Safety Plus subscription. [23]

That is the safety/legal backdrop. The rest of this memo separates (a) copyright permission to circumvent, (b) other legal duties, and (c) physical safety.

---

## 2. DMCA § 1201 and the vehicle exemptions (2015 → 2024 → 2027)

### 2.1 What § 1201 actually prohibits

17 U.S.C. § 1201(a)(1)(A) prohibits circumventing a technological measure that controls access to a copyrighted work. § 1201(a)(2) and § 1201(b) separately prohibit manufacturing, importing, offering, providing, or trafficking in circumvention technologies. **The triennial exemptions only relax § 1201(a)(1)(A); they do not create an exemption from the anti-trafficking provisions.** [24][25] Civil remedies include injunctions, impoundment, actual or statutory damages (generally $200–$2,500 per act of circumvention or device under § 1203(c)(3)(A)), and criminal liability for willful circumvention for commercial advantage or private financial gain. [26]

### 2.2 The four rulemakings at a glance

| Cycle | Citation / class | What it covered | Key limits / changes |
|---|---|---|---|
| **2015** | 80 Fed. Reg. 65944 (Oct. 28, 2015), class (b)(6) [27] | Computer programs controlling a motorized land vehicle for diagnosis, repair, or lawful modification | **Excluded** programs “primarily designed for the control of telematics or entertainment systems.” Limited to the “authorized owner.” Circumvention could not begin until 12 months after the rule (i.e., Oct. 28, 2016). Required no violation of DOT/EPA law. |
| **2018** | 83 Fed. Reg. 54010 (Oct. 26, 2018), class (b)(1) [28] | Same core vehicle class, now “lawfully acquired” rather than owner-only | **Removed** the telematics/entertainment exclusion because systems had become integrated; allowed “incidental access to a vehicle infotainment system” only where circumvention is a necessary step for diagnosis/repair/lawful modification. Added the “programs accessed through a separate subscription service” carve-out. Still conditioned on not violating applicable law. |
| **2021** | 86 Fed. Reg. 59627 (Oct. 28, 2021), class (b)(13) [29] | Vehicle + marine vessel diagnosis, repair, lawful modification; new class (b)(14) for vehicle operational/diagnostic data | Removed the “not violate other law” **condition** but added a safe-harbor disclaimer for DOT/EPA and other laws. [29] |
| **2024** | 89 Fed. Reg. 85437 (Oct. 28, 2024), current §§ 201.40(b)(13)–(18) [25][2] | Renewed (b)(13) and (b)(14); carried forward consumer-device repair at (b)(15) and security research at (b)(18) with renumbering | Current text adds the express safe-harbor disclaimer in (b)(13)/(b)(14). Consumer-device repair (b)(15) is diagnosis/maintenance/repair only, not modification. Security research is (b)(18). |
| **2027** | 91 Fed. Reg. 67788 (Oct. 28, 2026), NPRM [30][31] | Tenth triennial rulemaking for Oct. 2027–Oct. 2030 | Register “intends to recommend readoption of all but one existing exemption” (the medical-device repair class is the exception); vehicle repair, vehicle data, consumer-device repair, and security research are in the renewal group. Current 2024 exemptions remain in force until October 2027. |

### 2.3 The current text that matters

**Vehicle repair/modification — 37 C.F.R. § 201.40(b)(13):**

> “Computer programs that are contained in and control the functioning of a lawfully acquired motorized land vehicle or marine vessel … except for programs accessed through a separate subscription service, when circumvention is a necessary step to allow the diagnosis, repair, or lawful modification of a vehicle or vessel function, where such circumvention is not accomplished for the purpose of gaining unauthorized access to other copyrighted works. Eligibility for this exemption is not a safe harbor from, or defense to, liability under other applicable laws, including without limitation regulations promulgated by the Department of Transportation or the Environmental Protection Agency.” [2]

**Vehicle operational data — § 201.40(b)(14):** owners/lessees and those acting on their behalf may access, store, and share operational data, including diagnostic and telematics data, subject to the same subscription-service exclusion and safe-harbor caveat. [2]

**Consumer-device repair — § 201.40(b)(15):** for a “lawfully acquired device that is primarily designed for use by consumers,” circumvention may be a necessary step for “diagnosis, maintenance, or repair.” “Maintenance” keeps the device within original/authorized specifications; “repair” restores it to that state. **Modification is not in (b)(15).** [2]

**Good-faith security research — § 201.40(b)(18):** circumvention on a lawfully acquired device, or with authorization, “solely for the purpose of good-faith security research,” meaning accessing a program solely for good-faith testing/investigation/correction of a security flaw, “carried out in an environment designed to avoid any harm to individuals or the public,” with information used primarily to promote the security/safety of the device class and not maintained in a way that facilitates infringement. The rule expressly says this “may nevertheless incur liability” under the CFAA and other law. [2]

### 2.4 What this means for a purchased salvage head unit

- **For repair/diagnosis of the unit:** § 201.40(b)(13) is the best fit if the unit is treated as part of a lawfully acquired vehicle; § 201.40(b)(15) is a plausible backstop for repair/maintenance. Neither requires the vehicle to be clean-title, but both require **lawful acquisition** and exclude programs accessed through a separate subscription service. [2]
- **For research/modification:** § 201.40(b)(13) reaches “lawful modification of a vehicle … function,” but the word “lawful” is doing real work: a modification that disables a safety system, defeats emissions controls, violates state video law, or breaches a contract is not made lawful by the exemption. [2] The rule is also expressly not a safe harbor from DOT/EPA regulations. [2]
- **For security testing:** § 201.40(b)(18) is the cleanest DMCA fit for offline analysis that is genuinely security research. It requires a harm-avoidance environment and security/safety purpose. It does **not** shield CFAA violations, cloud access, or other illegality. [2]
- **For interoperability:** 17 U.S.C. § 1201(f) contains a narrow permanent reverse-engineering exception — lawfully obtained right to use a copy, circumvention for the sole purpose of identifying/analyzing elements necessary for interoperability of an independently created program, not previously readily available, and no infringement. This is narrower than general “understand my head unit” research. [24]
- **For backups:** 17 U.S.C. § 117(a)(2) permits an owner of a copy of a computer program to make an archival copy, but the “owner of a copy” characterization can be contested where software is licensed; keep backups for personal archival use only and do not distribute. [32]
- **Gray zone — standalone component:** The vehicle class speaks of programs “contained in and control the functioning of a lawfully acquired motorized land vehicle.” A detached salvage head unit is not itself a vehicle. The 2018 rule’s discussion of “incidental access to a vehicle infotainment system” suggests the class can reach head-unit software when integrated in the vehicle, but there is no square holding on a standalone bench unit. Relying on (b)(13) for a head-unit **modification** is therefore reasonable but not airtight; § 201.40(b)(18) or (b)(15) may be stronger depending on the purpose. [28][2]
- **Gray zone — subscription carve-out:** The exemption excludes “programs accessed through a separate subscription service.” Do not use circumvention to unlock SiriusXM, map subscriptions, STARLINK Safety Plus, or streaming content; those are exactly what the carve-out targets. [2][28]
- **Anti-trafficking:** Publishing a patched firmware image, a bypass tool, or keys can violate § 1201(a)(2)/(b) even if your own circumvention is exempt. Share findings and reproducible observations, not circumvention products or copyrighted binaries. [24][25]

**EFF context.** EFF’s DMCA rulemaking history explains that it sought vehicle repair/modification and security-research exemptions in 2015 and pushed in 2021 to expand device repair exemptions to cover modification; the Copyright Office’s rulemakings have generally been narrower than those requests. [33] The practical lesson is to fit the work into the purpose-based classes, not to assume a general “right to tinker with code.”

### 2.5 2027 is a watch item, not a current gap

The 2024 exemptions remain in effect through October 2027. The Copyright Office’s tenth triennial proceeding is underway; the Register has signaled renewal of the vehicle, vehicle-data, consumer-device-repair, and security-research classes, with comments due February 22, 2027 (opposition) and March 22, 2027 (reply). [31][30] A project that depends on the current text should be documented against the 2024 language and revisited before October 2027.

---

## 3. Right to repair: access is not permission to modify

- **No general federal right-to-repair statute.** As of the 2026 sources reviewed, Congress has not enacted the REPAIR Act. H.R. 1566 (119th Congress) was introduced in 2025; the House Energy and Commerce Committee in May 2026 passed an amended REPAIR Act as part of H.R. 7389, the Motor Vehicle Modernization Act of 2026, which would largely codify the 2014 automaker–aftermarket memorandum of understanding rather than create broad telematics access. [34][35]
- **Federal enforcement posture.** The FTC’s 2021 *Nixing the Fix* report documented repair restrictions and recommended expansion of repair options; the FTC has brought Magnuson-Moss tying cases against BMW/MINI (2015) and Harley-Davidson/MWE/Westinghouse (2022). [36][37] It has not created a general right to modify vehicles.
- **State law is the live vehicle-specific layer.** The two automotive/telematics tracks are **Massachusetts** (G.L. c. 93K, § 2; 2020 Acts ch. 386, the Data Access Law) and **Maine** (Me. Rev. Stat. tit. 29-A, § 1810). [38][39][40] Nine other states’ consumer-electronics repair laws (California, Colorado, Connecticut, Kansas, Minnesota, New York, Oregon, Texas, Washington) generally **exclude motor vehicles**. [40] Massachusetts requires manufacturers to make diagnostic/repair information and tools available to owners and independent shops on fair and reasonable terms; the 2020 Data Access Law requires a standardized open telematics platform for MY2022+ vehicles sold in the state. [38][39] The industry challenge was dismissed in *Alliance for Automotive Innovation v. Campbell* (D. Mass. Feb. 11, 2025), with appeal activity noted through 2026. [41][40]
- **What the right to repair does not do.** It does not authorize disabling safety or emissions systems, bypassing paid subscriptions, reverse engineering for a competing product, or ignoring contracts. It is an access-to-repair-information/tools regime. [42]
- **Subaru-specific access.** Subaru publishes service information through techinfo.subaru.com and makes the Subaru Select Monitor (SSM3/SSM4/SSM5) available to the aftermarket through Denso/Blue Streak channels. [42] But the 2024 Crosstrek software update procedure requires SSM5-R + USB, and FOTA requires an active STARLINK Safety Plus subscription and DCM. [22][23] In practice, an independent bench researcher cannot assume a plain USB stick is a supported update path.
- **CRS summary.** The Congressional Research Service’s 2024 report is a useful neutral overview of the DMCA, MMWA, Massachusetts/Maine laws, and the REPAIR Act debate. [42]

**Practical conclusion:** the right-to-repair framework supports getting service information and repairing the unit; it is not a defense to a modified unit that changes vehicle behavior or bypasses subscriptions.

---

## 4. Warranty and Magnuson-Moss: what can be denied, and on what basis

### 4.1 Subaru’s 2024 warranty language

The 2024 Warranty & Maintenance Booklet says Subaru does **not** cover any part that “malfunctions, fails or is damaged due to any unauthorized alteration or modification made to the vehicle such as the removal of parts or the installation of parts, equipment or accessories or improper repairs or adjustments not approved or recommended by SOA.” [5] It also lists “alterations by changing, adding to or removing parts” among exclusions in the emissions warranties, and makes the vehicle ineligible if the VIN is altered/unreadable, if it has been declared a total loss or sold for salvage, or if it has been dismantled/changed in a way that is a “material alteration of its original construction.” [5]

### 4.2 Federal limits on warranty denial

- **Anti-tying — 15 U.S.C. § 2302(c):** a warrantor of a consumer product may not condition its written or implied warranty on the consumer’s use of an article or service identified by brand/trade/corporate name, unless the item is provided free or the FTC grants a waiver. [6] FTC staff have repeatedly warned that “warranty void if removed” stickers and similar statements can violate the MMWA and FTC Act. [8][36] The FTC’s 2022 Harley-Davidson order required the company to stop telling consumers that third-party parts/service or unauthorized modification voids the warranty. [37]
- **Causation — 15 U.S.C. § 2304(c):** for a “full” warranty, the warrantor need not perform if it can show the defect was caused by damage (not from a defect) while in the consumer’s possession, or by unreasonable use. [7] Subaru’s warranty is a limited warranty, but its exclusions are also phrased causally (“due to”). The FTC’s practical position is that a company may disclaim coverage for defects or damage **caused by** unauthorized parts/service, but cannot void the whole warranty merely because a third-party part was used. [8]
- **What this means:** installing a salvage head unit should not, by itself, void the entire vehicle warranty. It can reasonably support denial of a claim for the head unit or for a failure the dealer can show was caused by the installation or the modified firmware. The salvage unit itself carries no Subaru warranty; the donor vehicle’s warranty does not travel with the part. [5]

### 4.3 Practical warranty hygiene

- Keep the original head unit and wiring; use plug-and-play adapters; do not cut or splice the vehicle harness.
- Keep receipts, part numbers, donor VIN (if lawful), and a written record of what was installed and when.
- If a dealer denies a claim, ask for the denial in writing and the specific causal basis; cite § 2302(c)/§ 2304(c) and the FTC guidance if the denial is premised solely on the existence of a non-Subaru part. [6][8]
- Restore stock before dealer service. This is for warranty preservation and reversibility, not concealment; do not make false statements to a dealer or insurer.
- Understand that any claim for the head unit itself after firmware modification is likely to be denied as an “unauthorized alteration.” [5]

---

## 5. NHTSA, FMVSS, and vehicle safety

### 5.1 NHTSA’s cybersecurity guidance is voluntary guidance to industry

NHTSA’s *Cybersecurity Best Practices for the Safety of Modern Vehicles* (Sept. 2022) is explicitly non-binding and voluntary. [43][44] It is organized around a risk-based, full-lifecycle process: prioritize safety-critical vehicle control systems; perform cybersecurity risk assessment; test and identify vulnerabilities; maintain monitoring/containment/remediation; share information through Auto-ISAC; and maintain a vulnerability reporting/disclosure program (G.27), referencing ISO/SAE 21434 and ISO 29147. [43] It is not a regulation that prohibits an owner from opening a salvage unit, but it is the best statement of the safety/security expectations the industry is measured against — and it is what a responsible researcher should emulate.

NHTSA has also said it “strongly supports the right to repair” while warning that access to “write or execute command functionality” requires vigilance to minimize cybersecurity risks. [45][42] That is a good summary of the line between reading/repairing and writing/commanding safety-relevant systems.

### 5.2 FMVSS and “render inoperative”

- **49 U.S.C. § 30122** prohibits a manufacturer, distributor, dealer, rental company, or motor vehicle repair business from knowingly making inoperative any part of a device or element of design installed in compliance with an applicable FMVSS, unless it reasonably believes the vehicle will not be used while the device is inoperative. [46] The statute does **not** name an individual owner working on their own car, but it does cover a shop you hire. NHTSA’s interpretation on aftermarket parts in used-vehicle repair confirms that the repair business may not knowingly make a required safety system inoperative. [47]
- **FMVSS No. 111 (Rear visibility)** requires, for passenger cars manufactured on or after May 1, 2018, a rearview image meeting specified field-of-view/size requirements, displayed within 2.0 seconds of the start of a backing event, remaining visible during the event, and defaulting to the required image at the start of each backing event. [4] The 2024 Crosstrek owner’s manual expressly warns that removing the genuine audio/navigation system can make the “Rear view image and help lines” inoperable. [3] A modified head unit that slows boot, disables the camera, or changes the default view is therefore a direct safety and compliance risk.
- **Other standards to respect:** FMVSS Nos. 101 (controls and displays), 126 (ESC), 138 (TPMS), 208 (occupant crash protection), and 114 (theft protection/rollaway) all depend on telltales, warnings, or interlocks that may be displayed or mediated by the head unit. Do not disable or spoof any warning or telltale. [3]
- **State video law:** California Vehicle Code § 27602 prohibits driving with a television/video screen visible to the driver while driving, subject to exceptions for navigation, vehicle information, mapping, and camera displays; the exception for video equipment requires an interlock disabling it while driving. [48] The 2024 STARLINK manual states that “to ensure safety, videos are not displayed during driving.” [21] Defeating that interlock is a straightforward state-law violation and a safety regression.

**Bottom line:** reading CAN traffic passively on a bench with a validated harness is one thing; writing to the vehicle’s safety CAN, disabling warnings, or becoming the reason the backup camera fails is another. Keep the head unit out of the safety path.

---

## 6. Emissions (usually irrelevant to a head unit — keep it that way)

- The Clean Air Act prohibits any person from removing or rendering inoperative an emissions control device or element of design after sale to the ultimate purchaser, and from manufacturing/selling/installing a part whose principal effect is to bypass, defeat, or render inoperative such a device. [49] OBD systems are expressly covered; EPA’s tampering policy notes that conduct affecting an OBD system may be enforced regardless of effect on emissions, and that tuners/defeat devices can be illegal. [50]
- A head-unit project should not touch the ECM, TCU, fuel/ignition calibration, OBD readiness monitors, or DTC clearing. If the head unit merely displays or logs data passively, the emissions risk is low; if it writes to powertrain modules or masks diagnostic codes, the analysis changes completely. [49][50]
- The DMCA vehicle exemption is **not** a safe harbor from EPA regulations. [2]
- The EPA’s 2026 “freedom to fix” guidance (following a June 2026 presidential memorandum) addresses emissions-system repair and replacement parts; it does not create a right to defeat emissions controls. [40]

---

## 7. Insurance

- **Coverage for the unit itself.** California’s Department of Insurance consumer guide says standard auto policies usually have no or limited coverage for enhanced aftermarket stereo equipment unless it was OEM-installed, and that additional coverage for permanently installed equipment is usually available by endorsement at extra cost. [51] The Insurance Information Institute similarly notes that heavily modified or custom vehicles may need specialty coverage. [52] If the salvage head unit is expensive or the firmware work adds value, ask the insurer in writing about a custom parts/equipment endorsement before installation.
- **Disclosure and misrepresentation.** California Insurance Code § 331 provides that concealment, whether intentional or unintentional, entitles the injured party to rescind the insurance contract. [53] Other states have comparable material-misrepresentation rules. A modification that is material to the risk (especially anything affecting safety systems, driver distraction, or vehicle value) should be disclosed to the insurer. Nondisclosure can complicate or void coverage for a related loss; it is not a safe strategy.
- **Liability exposure.** If a modified head unit contributes to a collision (e.g., camera disabled, video playing, distraction), the insurer may seek to deny or subrogate, and the owner may face negligence/product-liability exposure. [51][46] The practical rule: do not install anything that degrades a safety function; if you install a non-safety feature, keep it reversible and documented.

---

## 8. Privacy: prior-owner data, local storage, and telematics

### 8.1 What the head unit stores

Subaru’s Vehicle Privacy Notice (updated July 1, 2026) says Subaru “does not and cannot remotely collect information from the vehicle’s on-board multimedia system,” including radio stations, navigation destinations, whether CarPlay/Android Auto is used, or driver profiles; that information “remains stored on vehicle systems and can be deleted at any time by performing a Factory Reset.” [13] Separately, the notice describes on-board data that stays in the vehicle: DriverFocus profiles (including a computer-generated facial code), EyeSight event images, EDR data, in-vehicle navigation trip data, voice-assistance data, and Bluetooth/CarPlay/Android Auto phone profiles. [13] Subaru encourages a factory reset before selling or disposing of the vehicle. [13]

### 8.2 Salvage-unit implications

- A salvage head unit may contain the prior owner’s **navigation history, paired phones, contacts/call logs, Wi-Fi credentials, home/work addresses, driver profiles, and app data**. [13] You do not want to browse, copy, or publish that.
- **Factory-reset before any network connection.** Do not connect the unit to Wi-Fi, a phone, or a cellular/DCM path until you have reset it and verified the user partitions are clean. [13][14] If you need a forensic image for research, isolate user data, redact PII, and do not retain it longer than necessary.
- **State disposal statutes set a benchmark.** California Civil Code § 1798.81 requires a business disposing of customer records with personal information to take all reasonable steps to erase/modify the data so it is unreadable; Massachusetts G.L. c. 93I, § 2 requires electronic media containing personal information to be destroyed or erased so it cannot practicably be read or reconstructed. [54][15] Even where an individual hobbyist is not the direct target, this is the standard to meet. The FTC’s phone-disposal guidance is a practical checklist: back up, remove SIM/SD, unlink accounts, factory reset. [14]
- **Do not access prior-owner accounts.** Logging into the prior owner’s Apple/Google/Spotify/SiriusXM account, or reading their stored messages, can violate the CFAA, state computer-crime law, or the Stored Communications Act, quite apart from being unethical. [18] If the unit exposes an account you do not own, stop and wipe it.
- **Subaru cloud/DCM is off-limits.** The DMCA security-research exemption does not authorize accessing Subaru’s servers, the STARLINK admin portal, or other vehicles’ accounts; that is CFAA/state-law territory and not a safe environment under § 201.40(b)(18). [2][18]

### 8.3 Your own vehicle’s telematics

Subaru collects MySubaru Connected Services data only while a subscription is active; canceling the subscription stops collection, and the Privacy Portal lets you limit certain collection. [13] If you modify the head unit/STARLINK system, Subaru’s MySubaru terms say the services may not work and Subaru may terminate the subscription; the terms also state that you do not acquire rights to modify or reverse engineer the MySubaru software or hardware. [55] That is a contract risk independent of the DMCA. If you cancel, you lose SOS/automatic collision notification/remote services — a safety trade-off, not just a privacy setting.

---

## 9. Salvage-unit purchase risks: theft, title, component protection, and data

### 9.1 Lawful source is legal, not just ethical

- The DMCA exemptions require **lawful acquisition**. [2] A stolen head unit is not lawfully acquired; possession or resale can violate state receiving-stolen-property law (e.g., California Penal Code § 496) and, where interstate vehicle/parts trafficking is involved, federal law (18 U.S.C. §§ 2313–2315). [10][9]
- **Check the donor VIN and the unit’s provenance.** NICB’s free VINCheck searches participating insurers’ theft (stolen and unrecovered, past five years) and salvage/flood records; it is a useful screen but not a law-enforcement or comprehensive title check. [11][56] NMVTIS, established under 49 U.S.C. § 30502 and implemented at 28 C.F.R. Part 25, Subpart B, provides title-brand/junk/salvage information from participating states and junk/salvage-yard reporting. [12][57] Run both if you have the donor VIN; ask the seller for the donor VIN in writing.
- **Buy from a licensed dismantler or reputable salvage auction**, with a bill of sale identifying the donor VIN, the part, and the seller. Avoid units with obliterated serial labels, cut harnesses, or a seller who will not provide a donor VIN. A “too good to be true” price on a current-generation head unit is a theft red flag.
- **Title/salvage law basics:** a salvage vehicle is a total loss that an insurer/owner has settled; California issues a Salvage Certificate, which is assigned on transfer, while a “nonrepairable” vehicle cannot be titled or re-registered; a rebuilt “revived salvage” vehicle needs inspection and receives a branded title. [58][59][60] Buying a **part** is not the same as buying a titled vehicle, but if you buy a whole salvage car for parts, follow the state’s salvage/dismantler rules. Title washing and cloned VINs are real risks; NICB describes how a cloned vehicle “is never legally yours” and may be confiscated. [56]

### 9.2 “Component protection” in Subaru terms

Subaru’s TSBs do not use the Volkswagen/Audi phrase “component protection,” but the practical equivalent is real:

- **DCM is VIN/provisioning-bound.** Never swap; never power in another vehicle; if an ECM swap is performed, disconnect the DCM first to prevent VIN overwrite; a swapped DCM may become “lost to the STARLINK network,” causing loss of telematics and requiring DCM replacement. [1]
- **SiriusXM ESN is assigned by VIN**; moving audio units between vehicles disrupts SXM. [20]
- **Map/request code and CCU exchange are VIN-linked**; Subaru’s exchange procedure needs the VIN and current software version, and a used CCU may need dealer programming/registration. [20][22]
- **Donor DCM may already be deactivated.** Subaru’s MySubaru terms allow cancellation without notice if the vehicle has been reported a total loss. [55] A salvage-stack DCM is likely orphaned; do not try to revive it in your car.

### 9.3 Other salvage risks

- **No warranty** on the part; the donor vehicle’s Subaru warranty does not transfer. [5]
- **Flood/fire/collision damage** may not be visible; corrosion, bent pins, cracked PCB, or failing flash can appear later. Test on the bench before the vehicle.
- **Firmware/variant mismatch:** Base/Mid/High and navigation/non-navigation units differ; wrong software can fail or brick. [22][20]
- **Data privacy:** wipe before use; do not ship a unit with prior-owner data. [13][14]
- **Theft suspicion:** if a VINCheck or NMVTIS hit appears, stop and contact the seller/NICB/local law enforcement before taking further action. [11]

---

## 10. Responsible disclosure

### 10.1 Where to report

- **Subaru’s VDP.** Subaru’s vulnerability disclosure program is publicly listed on IssueHunt (listed as 株式会社SUBARU Vulnerability Disclosure Program); public sources report it launched August 27, 2026, with a disclosure-only scope including Subaru domains (subaru.co.jp, subaru.jp, subaru.com, subaru-sia.com, subaru.ca) and Subaru vehicles. [16][17] Check the live IssueHunt program page for current scope, safe-harbor language, and reporting instructions before testing more than your own unit.
- **Direct experience:** Sam Curry and Shubham Shah reported the 2024 STARLINK admin-panel vulnerability to Subaru’s SecOps on November 20, 2024; Subaru responded the next morning and fixed it within 24 hours; they published on January 23, 2025. [61] That is a good model: private report, rapid fix, later public write-up with redactions.
- **CISA and NHTSA.** CISA’s Coordinated Vulnerability Disclosure program and its July 15, 2026 joint guide describe how to structure reports, triage, remediation, and CVE assignment. [19][62] NHTSA’s 2022 guidance recommends that industry maintain vulnerability reporting/disclosure policies (G.27) and references ISO/SAE 21434 and ISO 29147. [43] If a finding is safety-critical and the manufacturer is unresponsive, escalate to CISA and/or NHTSA.

### 10.2 Legal discipline for disclosure

- **Stay within § 201.40(b)(18):** lawfully acquired device; good-faith testing/investigation/correction of a security flaw; environment designed to avoid harm; information used primarily to promote security/safety; not maintained to facilitate infringement. [2]
- **Do not touch production/cloud systems, other vehicles, or other people’s accounts.** The exemption does not authorize that, and CFAA/state computer-crime law still applies. [2][18]
- **Do not publish exploit code, keys, or patched firmware** that would enable circumvention by others; anti-trafficking liability under § 1201(a)(2)/(b) has no exemption. [24][25]
- **Redact** VINs, serial numbers, prior-owner PII, and any location data. [13]
- **Coordinate** a disclosure timeline (commonly 90 days or as agreed with the vendor); do not demand payment or threaten disclosure. Give the vendor a chance to fix, as Subaru did in 24 hours.
- **Document** your environment, firmware version, steps, impact, and mitigations; keep a local research log. If a safety defect exists, preserve evidence and report it through the VDP/NHTSA channel.

---

## 11. Clearly permitted, gray, and prohibited

*“Permitted” here means permitted as a matter of the cited copyright/DMCA analysis; other laws (contract, warranty, insurance, safety, privacy, state law) still apply.*

| Activity | Classification | Why / caveat |
|---|---|---|
| Buy a salvage head unit from a licensed dismantler with bill of sale; inspect, photograph, label, and bench-test it with isolated 12V | **Clearly permitted** | Lawful acquisition; no circumvention required. DMCA exemptions require lawful acquisition. [2] Verify donor VIN/theft/salvage status. [11][12] |
| Back up the unit’s flash for personal archival use | **Likely permitted** | 17 U.S.C. § 117(a)(2) archival copy by owner of a copy; EULA may argue license, so keep it archival and do not distribute. [32][55] |
| Diagnose/repair the head unit; replace failed components; restore stock firmware | **Permitted as to DMCA** | § 201.40(b)(13) (vehicle diagnosis/repair) and (b)(15) (consumer-device diagnosis/maintenance/repair). [2] |
| Offline good-faith security research on the unit | **Permitted if § 201.40(b)(18) conditions are met** | Harm-avoidance environment, security/safety purpose, no infringement facilitation. Not a safe harbor from CFAA. [2][18] |
| Access/store/share your own vehicle’s operational or diagnostic data | **Permitted** | § 201.40(b)(14) for owners/lessees and those acting on their behalf. [2] |
| Use § 1201(f) interoperability analysis | **Limited** | Only for elements necessary to achieve interoperability of an independently created program, not previously available; not a general research license. [24][26] |
| Modify firmware for extra features and install the modified unit in your car | **Gray** | § 201.40(b)(13) may cover circumvention for “lawful modification of a vehicle … function,” but the modification must be lawful; contract, warranty, insurance, FMVSS/state law, and standalone-component ambiguity remain. [2][55][5] |
| Enable video in motion / defeat the parking interlock | **Prohibited or state-law violation** | Cal. Veh. Code § 27602; the 2024 manual states videos are not displayed during driving. [48][21] |
| Unlock SiriusXM, map subscriptions, STARLINK Safety Plus, or streaming content | **Outside the exemption** | “Programs accessed through a separate subscription service” are excluded. [2] |
| Access Subaru cloud/admin systems, DCM provisioning, or other vehicles/accounts | **Prohibited** | CFAA/state computer crime; § 201.40(b)(18) is not a CFAA safe harbor. [18][2] |
| Post circumvention tools, keys, patched firmware, or copyrighted maps | **Prohibited / anti-trafficking** | § 1201(a)(2)/(b) have no exemption; copyright infringement exposure. [24][25] |
| Disable backup camera, airbags, ABS/ESC, EyeSight, warnings, TPMS, or emissions/OBD; alter VIN/odometer/EDR | **Prohibited / out of scope** | 49 U.S.C. § 30122 (repair businesses), 42 U.S.C. § 7522(a)(3) (emissions), FMVSS 111, state law/fraud. [46][49][4] |
| Power or install a donor DCM in another vehicle | **Don’t / vendor rule** | TSB: never power DCM in any vehicle other than the original; may lose DCM to STARLINK network. [1] |
| Sell the car with a safety system disabled or misrepresent mods to an insurer | **Prohibited / voidable** | State law/insurance misrepresentation; Cal. Ins. Code § 331. [53][46] |

**The crucial distinction:** bench research on a purchased salvage unit is far removed from altering a safety-critical vehicle system. The former is mostly a copyright/contract/privacy question; the latter adds FMVSS, negligence, insurance, and potential criminal/regulatory exposure. Do not let bench success create momentum to touch the vehicle’s safety bus.

---

## 12. Safety boundary list

### 12.1 Keep electrically and functionally isolated on the bench

**Do not bring these into the bench setup:**

- **DCM / STARLINK telematics module.** Never swap; never power it in another vehicle; Subaru says “AT NO TIME” is it to be powered in a vehicle other than the one it was placed in during manufacturing. [1] If a salvage “stack” arrives with the DCM attached, separate it, label it, and do not power it. Keep the original vehicle’s DCM in the vehicle.
- **SRS/airbag and seatbelt-pretensioner circuits.** Orange connectors; never probe, never apply power, never disconnect with ignition on. Wait for capacitor discharge per service manual. [3]
- **Powertrain/safety CAN.** Do not connect a bench unit to the vehicle’s CAN bus while it can transmit. If you must observe, use a passive, isolated CAN monitor with correct termination; do not send arbitrary frames. The head unit touches climate, vehicle settings, combination-meter display, and rear-view image; spoofing those messages can create safety and diagnostic faults. [3]
- **Backup-camera/display path.** Test the display/camera on the bench with the correct harness and emulation; do not cut or disable the camera path. A camera failure is an FMVSS 111 issue. [4]
- **12V supply.** The manual specifies a 12V DC, negative-ground system. [21] Use a fused, current-limited, reverse-polarity-protected bench supply; verify polarity and grounds before connecting; do not backfeed the vehicle harness or use the vehicle battery as a bench supply.
- **USB/Ethernet/Wi-Fi/cellular.** Keep the unit off Wi-Fi and cellular while researching; do not connect it to Subaru’s network or the donor vehicle’s DCM. If you need USB, use an isolated host and a dedicated NTFS drive. [22]
- **Security/immobilizer modules, gateway, EDR, instrument cluster.** No writes, no VIN writes, no odometer changes, no DTC clearing on the vehicle. Bench work should not send messages that wake or alter these systems.
- **High voltage.** The 2024 Crosstrek Sport is not a high-voltage hybrid, but verify the VIN/trim before opening anything; if working on any hybrid/EV, orange high-voltage cables are lethal and out of scope. [3]
- **ESD/thermal.** Use a grounded wrist strap; keep the unit on a proper heatsink/ventilated surface; do not run it enclosed or without thermal path.

### 12.2 What could brick the unit

1. **Missing or mismatched update files.** Subaru’s Denso CP1 TSB warns that performing a USB update with any required file missing “WILL LEAD TO A NON-RECOVERABLE FAILURE OF THE COCKPIT CONTROL MODULE (CCU) REQUIRING CCU REPLACEMENT.” [63] The CP1.5 TSB says the update contains three folders and two files, must use the latest files together as a set, and must never combine files from a prior release. [22]
2. **Wrong variant/region or unsupported update path.** For 2024 Crosstrek, USB-only reprogramming is not applicable; SSM5-R + USB is required. [22] Flashing across Base/Mid/High or navigation/non-navigation variants is a failure risk. [20]
3. **Power loss or interruption during flash/eMMC write.** A dropped supply during a long write can corrupt the bootloader or user partitions; the more invasive the method (chip-off, bootloader unlock), the higher the risk. Subaru’s service procedure assumes a stable battery support/engine-running setup. [22]
4. **DCM moved or powered in another vehicle.** The DCM can become “lost to the STARLINK network”; telematics services may be lost and DCM replacement may be required. [1]
5. **ECM swap with DCM connected.** Subaru warns the DCM must be disconnected before an ECM swap to prevent a VIN overwrite; otherwise the DCM can be lost to the STARLINK network. [1]
6. **Audio unit swap.** SiriusXM ESN is VIN-assigned; moving audio units disrupts SXM. [20]
7. **CCU/exchange and map licensing.** The exchange procedure requires the VIN and current software version; a used CCU may need dealer programming/registration. [20] Map update request codes are tied to the VIN/CCU. [22]
8. **Hardware damage.** Water/corrosion, bent pins, overvoltage, ESD, or damaged flex cables can turn a working salvage unit into a parts donor. Inspect before power.
9. **Secure boot/signed firmware (general caution).** If this unit class enforces signed boot stages, modifying the boot chain or fuse state can permanently prevent boot. This is a general risk category; Subaru does not publish the secure-boot details. Treat any bootloader/fuse work as destructive and require a verified full backup first.

### 12.3 Vehicle systems that must remain untouched

Leave these **functionally and electrically intact**; do not disable, spoof, reflash, or reroute them:

- **Brakes:** ABS, ESC/Vehicle Dynamics Control, Auto Vehicle Hold, brake lights.
- **Steering:** electric power steering, steering-angle/safety messages.
- **Occupant protection:** airbags, seatbelt pretensioners, occupant detection, SRS warning.
- **Powertrain:** engine ECM, transmission TCU, throttle/accelerator, fuel/EV battery management.
- **Theft/immobilizer:** keyless entry, immobilizer, alarm, steering lock.
- **ADAS:** EyeSight camera/radar, lane centering, pre-collision braking, adaptive cruise.
- **Visibility:** backup camera and help lines, exterior lighting, defrost/defog.
- **Tires/brakes warnings:** TPMS, brake warning, ESC/ABS telltales.
- **Instrument cluster:** combination-meter display and all warning telltales.
- **Telematics/emergency:** DCM, SOS/i-button, automatic collision notification, stolen-vehicle recovery, remote start.
- **Climate/defrost:** HVAC controls routed through the head unit.
- **Sensors/EDR:** event data recorder, driver monitoring, any safety camera.
- **Identity:** VIN, odometer, component authentication/immobilizer pairing, emissions/OBD readiness.

**Do not:** send arbitrary CAN frames; spoof vehicle-speed/gear/steering messages; disable the backup camera; enable video while driving; clear DTCs to mask a fault; alter VIN/odometer/EDR; or install a modified head unit that can transmit on the safety bus. [3][4][46][49]

---

## 13. Reversibility and preservation playbook

**Before buying**
- Buy a **dedicated salvage unit** for research; leave the original head unit in the car. Match part number and variant (86412FN450 vs 86412FN45A; Base/Mid/High; nav vs non-nav). [20]
- Ask for the donor VIN; run NICB VINCheck and NMVTIS; keep the bill of sale and seller identity. [11][12]
- Inspect for cut harnesses, removed serial labels, corrosion, water marks, bent pins; reject suspicious units. [56]

**On the bench**
- Photograph everything before disassembly; label connectors, screws, brackets, and the DCM if present; bag screws; keep the DCM out of the power path. [1]
- Use a fused, current-limited 12V supply; verify polarity; ESD protection; proper thermal support.
- Take a **full flash/eMMC backup before any write**, read-only if possible; record board revision, part number, serial, software version, and SHA-256 of the image. Keep at least two verified copies plus one offline copy (3-2-1).
- Work offline: no Wi-Fi, no cellular, no DCM; do not connect to the vehicle CAN while transmitting.
- Validate incrementally; keep a known-good restore image; after any modification, verify the restore procedure on the bench before touching the vehicle.
- If the unit contains prior-owner data, factory-reset or wipe before connecting anything; do not copy PII. [13][14]

**Before/when installing (if you do)**
- Use a plug-and-play adapter; do not cut or splice the vehicle harness; do not solder to vehicle wiring. Subaru’s manual warns against connecting non-genuine accessories to vehicle wiring/connectors. [3]
- Keep the original DCM with the vehicle; never insert the donor DCM. [1]
- Restore stock firmware/configuration and document exactly what changed. Do not write VIN/immobilizer/odometer.
- Keep the original head unit, packaging, receipts, and a written modification log; disclose material modifications to your insurer; do not make false statements. [53]
- If the unit is installed, confirm the backup camera works within the required time, all warning telltales work, climate/defrost work, and no DTCs are introduced. If any safety function is degraded, remove it immediately. [4][3]

**Before dealer service or resale**
- Reinstall the original unit and stock configuration; restore the original DCM; verify with a scan tool if available.
- Factory-reset the salvage unit; remove prior-owner data; label it; keep the research notes separate. [13][14]
- Do not sell a vehicle with a safety system disabled or with undisclosed material modifications; do not resell a unit containing someone else’s data.

**If bricked**
- Stop power cycling; preserve the unit and logs; do not swap the DCM; consult the applicable TSB/techline path; expect that a non-recoverable CCU failure means replacement. [63][1]

---

## 14. Confidence notes and limits

- **High confidence:** the text of 37 C.F.R. § 201.40 and the four rulemakings; the 2024/2027 procedural status; Subaru’s warranty language; the DCM/SXM warnings in the TSBs; the 2024 owner’s manual warnings; FMVSS 111’s 2-second requirement; the Magnuson-Moss/FTC framework; the California video and insurance statutes.
- **Moderate confidence:** whether a **standalone salvage head unit** falls within § 201.40(b)(13)’s “lawfully acquired motorized land vehicle” language for a modification (as opposed to repair or security research). The 2018 preamble’s “incidental access to a vehicle infotainment system” language supports integration-based coverage but is not a square holding. [28]
- **Moderate confidence:** the exact practical enforceability of Subaru’s MySubaru terms against a bench researcher who never subscribes. The “no reverse engineer” clause is in the Connected Services agreement; the owner’s manual separately says “do not disassemble or modify.” Both are contract/warranty documents, not the DMCA. [55][21]
- **Moderate confidence:** the scope of Subaru’s IssueHunt VDP (publicly described as covering Subaru domains and vehicles, no cash reward; launched August 27, 2026). Check the live program page before relying on scope or safe-harbor terms. [16][17]
- **Moderate confidence:** “component protection” specifics for the 2024 Crosstrek CCU. Subaru’s public TSBs clearly document DCM VIN/provisioning lock and SXM ESN/VIN linkage; the CCU exchange procedure requires VIN/software version. They do not publish a single “component protection” failure mode. [1][20]
- **Lower confidence / verify:** whether a particular state’s law treats an individual owner’s modification differently from a shop’s; whether a specific insurer would rescind or deny for a particular modification; whether the 2027 rulemaking changes any class language; whether the 2026 REPAIR Act vehicle passes. State insurance/consumer law and the 2027 Copyright Office record must be checked for the specific facts.
- **Not legal advice.** If the project moves from bench research to installing a modified unit in the vehicle, get jurisdiction-specific counsel and an insurance review before doing so.

---

## References

1. Subaru TSB 15-195-16R, STARLINK DCM diagnosis/repair (rev. 03/19/24) — https://static.nhtsa.gov/odi/tsbs/2024/MC-10252489-0001.pdf
2. 37 C.F.R. § 201.40 (current eCFR) — https://www.ecfr.gov/current/title-37/section-201.40
3. 2024 Subaru Crosstrek Owner’s Manual (MSA5M2407A) — https://static.oemdtc.com/OwnerManual/MSA5M2407A.pdf
4. 49 C.F.R. § 571.111, FMVSS No. 111; Rear visibility — https://www.ecfr.gov/current/title-49/subtitle-B/chapter-V/part-571/subpart-B/section-571.111
5. 2024 Subaru Warranty & Maintenance Booklet — https://techinfo.subaru.com/stis/doc/warrantyBooklet/2024_war_and_maint_041723.pdf
6. 15 U.S.C. § 2302(c) (anti-tying) — https://www.govinfo.gov/content/pkg/USCODE-2024-title15/html/USCODE-2024-title15-chap50.htm
7. 15 U.S.C. § 2304(c) (waiver for damage/unreasonable use) — https://www.govinfo.gov/content/pkg/USCODE-2024-title15/html/USCODE-2024-title15-chap50.htm
8. FTC staff, warranty warnings (Apr. 10, 2018) — https://www.ftc.gov/business-guidance/blog/2018/04/ftc-staff-sends-warranty-warnings
9. 18 U.S.C. § 2313 — https://www.law.cornell.edu/uscode/text/18/2313
10. Cal. Penal Code § 496 — https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=PEN&sectionNum=496
11. NICB VINCheck, Terms of Use — https://www.nicb.org/vincheck/terms-use-vincheck
12. 49 U.S.C. § 30502 (NMVTIS) — https://uscode.house.gov/us/usc/t49/s30502/
13. Subaru of America, Vehicle Privacy Notice (updated July 1, 2026) — https://www.subaru.com/support/privacy-policies/vehicle-privacy-notice.html
14. FTC, How To Remove Your Personal Information Before You Get Rid of Your Phone — https://consumer.ftc.gov/articles/how-remove-your-personal-information-you-get-rid-your-phone
15. Mass. G.L. c. 93I, § 2 (disposal of records) — https://malegislature.gov/Laws/GeneralLaws/PartI/TitleXV/Chapter93i/Section2
16. IssueHunt, Programs (Subaru VDP listing) — https://issuehunt.io/programs
17. Startup League, SUBARU Adopts IssueHunt’s Vulnerability Reporting Tool (Jan. 2026) — https://startupleague.jp/en/column/members-news/000120/
18. 18 U.S.C. § 1030 (CFAA) — https://www.law.cornell.edu/uscode/text/18/1030
19. CISA, Establishing a Coordinated Vulnerability Disclosure Program to Work With Security Researchers (July 15, 2026) — https://www.cisa.gov/resources-tools/resources/establishing-coordinated-vulnerability-disclosure-program-work-security-researchers
20. Subaru TSB 15-313-23R, 2024 Audio/Navigation & Power Amplifier Exchange (rev. 03/25/24) — https://static.nhtsa.gov/odi/tsbs/2024/MC-10252495-0001.pdf
21. 2024 Subaru Crosstrek STARLINK Owner’s Manual (MSA5M2419A) — https://static.oemdtc.com/OwnerManual/MSA5M2419A.pdf
22. Subaru TSB 15-305-22R, Gen 4.5 Denso CP1.5 reprogramming (rev. 01/17/25) — https://static.nhtsa.gov/odi/tsbs/2025/MC-11013519-0001.pdf
23. Subaru TSB 15-326-25R, FOTA for Denso Gen 4.5 via DCM (rev. 09/17/25) — https://static.nhtsa.gov/odi/tsbs/2025/MC-11023516-0001.pdf
24. 17 U.S.C. § 1201 (Cornell LII) — https://www.law.cornell.edu/uscode/text/17/1201
25. Exemption to Prohibition on Circumvention…, 89 Fed. Reg. 85437 (Oct. 28, 2024) — https://www.federalregister.gov/documents/2024/10/28/2024-24563/exemption-to-prohibition-on-circumvention-of-copyright-protection-systems-for-access-control
26. 17 U.S.C. § 1203 (civil remedies) — https://www.law.cornell.edu/uscode/text/17/1203
27. Exemption to Prohibition on Circumvention…, 80 Fed. Reg. 65944 (Oct. 28, 2015) — https://www.federalregister.gov/documents/2015/10/28/2015-27212/exemption-to-prohibition-on-circumvention-of-copyright-protection-systems-for-access-control
28. Exemption to Prohibition on Circumvention…, 83 Fed. Reg. 54010 (Oct. 26, 2018) — https://www.federalregister.gov/documents/2018/10/26/2018-23241/exemption-to-prohibition-on-circumvention-of-copyright-protection-systems-for-access-control
29. Exemption to Prohibition on Circumvention…, 86 Fed. Reg. 59627 (Oct. 28, 2021) — https://www.federalregister.gov/documents/2021/10/28/2021-23311/exemption-to-prohibition-on-circumvention-of-copyright-protection-systems-for-access-control
30. Exemptions To Permit Circumvention of Access Controls on Copyrighted Works, 91 Fed. Reg. 67788 (Oct. 28, 2026) (NPRM) — https://www.federalregister.gov/documents/2026/10/28/2026-21939/exemptions-to-permit-circumvention-of-access-controls-on-copyrighted-works
31. U.S. Copyright Office, Tenth Triennial Section 1201 Proceeding, 2027 Cycle — https://www.copyright.gov/1201/2027/
32. 17 U.S.C. § 117 (computer program copies) — https://www.law.cornell.edu/uscode/text/17/117
33. EFF, DMCA Rulemaking — https://www.eff.org/issues/dmca-rulemaking
34. SEMA, U.S. House Committee Advances Legislation to Enact Right-to-Repair Provisions (2026) — https://www.sema.org/news-media/enews/2026/22/us-house-committee-advances-legislation-enact-right-repair-provisions
35. NADA, Oppose the REPAIR Act (Sept. 11, 2026) — https://www.nada.org/media/5429/download
36. FTC, Nixing the Fix: An FTC Report to Congress on Repair Restrictions (May 2021) — https://www.ftc.gov/reports/nixing-fix-ftc-report-congress-repair-restrictions
37. FTC, Final Orders in Right-to-Repair Cases Against Harley-Davidson, MWE Investments, and Weber (Oct. 27, 2022) — https://www.ftc.gov/news-events/news/press-releases/2022/10/ftc-approves-final-orders-right-repair-cases-against-harley-davidson-mwe-investments-weber
38. Mass. G.L. c. 93K, § 2 — https://malegislature.gov/Laws/GeneralLaws/PartI/TitleXV/Chapter93K/Section2
39. 2020 Mass. Acts ch. 386 (Data Access Law) — https://malegislature.gov/Laws/SessionLaws/Acts/2020/Chapter386
40. Faegre Drinker, Unlocking the Right to Repair (July 30, 2026) — https://www.faegredrinker.com/en/insights/publications/2026/7/unlocking-the-right-to-repair-the-expanding-compliance-landscape
41. Seyfarth Shaw, Judge Denies Industry Challenge to Massachusetts Data Access Law (Feb. 11, 2025) — https://www.seyfarth.com/news-insights/judge-denies-industry-challenge-to-massachusetts-data-access-law.html
42. CRS, Access to Motor Vehicle Software and Data, R48131 (July 19, 2024) — https://www.congress.gov/crs-product/R48131
43. NHTSA, Cybersecurity Best Practices for the Safety of Modern Vehicles (Sept. 2022) — https://www.nhtsa.gov/sites/nhtsa.gov/files/2022-09/cybersecurity-best-practices-safety-modern-vehicles-2022-tag.pdf
44. Cybersecurity Best Practices for the Safety of Modern Vehicles, 87 Fed. Reg. 55459 (Sept. 9, 2022) — https://www.federalregister.gov/documents/2022/09/09/2022-19507/cybersecurity-best-practices-for-the-safety-of-modern-vehicles
45. NHTSA, Auto-ISAC Cybersecurity Summit Remarks (Oct. 17, 2023) — https://www.nhtsa.gov/speeches-presentations/auto-isac-cybersecurity-summit-remarks
46. 49 U.S.C. § 30122 (making safety devices inoperative) — https://uscode.house.gov/us/usc/t49/s30122
47. NHTSA Interpretation 30122, aftermarket parts in used-vehicle repair — https://www.nhtsa.gov/interpretations/30122-make-inoperative-alan-nappier-april-14
48. Cal. Veh. Code § 27602 — https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=VEH&sectionNum=27602
49. 42 U.S.C. § 7522 (Clean Air Act prohibited acts) — https://uscode.house.gov/us/usc/t42/s7522/
50. EPA, Tampering Policy (Nov. 23, 2020) — https://www.epa.gov/sites/default/files/2020-12/documents/epatamperingpolicy-enforcementpolicyonvehicleandenginetampering.pdf
51. California Department of Insurance, Automobile Insurance — https://www.insurance.ca.gov/01-consumers/105-type/95-guides/01-auto/auto101.cfm
52. Insurance Information Institute, Insuring your classic car — https://www.iii.org/article/insuring-your-classic-car
53. Cal. Ins. Code § 331 — https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=INS&sectionNum=331
54. Cal. Civ. Code § 1798.81 — https://leginfo.legislature.ca.gov/faces/codes_displaySection.xhtml?lawCode=CIV&sectionNum=1798.81
55. Subaru of America, MySubaru Connected Services Agreement (eff. Aug. 7, 2025) — https://www.subaru.com/support/terms-and-conditions/mysubaru-connected-services.html
56. NICB, Buying a Used Vehicle — https://www.nicb.org/prevent-fraud-theft/buying-vehicle
57. 28 C.F.R. Part 25, Subpart B (NMVTIS) — https://www.ecfr.gov/current/title-28/chapter-I/part-25/subpart-B
58. California DMV, 19.075 Salvage Certificate (VC § 11515) — https://www.dmv.ca.gov/portal/handbook/vehicle-industry-registration-procedures-manual-2/salvage-nonrepairable-junk-vehicles/salvage-certificate/
59. California DMV, Total Loss Salvage & Non-Repairable Vehicles — https://www.dmv.ca.gov/portal/vehicle-registration/new-registration/total-loss-salvage-non-repairable-vehicles/
60. California DMV, Junk/Revived Salvage Vehicles — https://www.dmv.ca.gov/portal/vehicle-registration/new-registration/junk-revived-salvage-vehicles/
61. Sam Curry, Hacking Subaru: Tracking and Controlling Cars via the STARLINK Admin Panel (Jan. 23, 2025) — https://samcurry.net/hacking-subaru
62. CISA, Coordinated Vulnerability Disclosure (CVD) Program — https://www.cisa.gov/resources-tools/programs/coordinated-vulnerability-disclosure-cvd-program
63. Subaru TSB 15-261-20R, Gen 4 Denso CP1 reprogramming (rev. 08/13/20) — https://static.nhtsa.gov/odi/tsbs/2020/MC-10179384-0001.pdf
