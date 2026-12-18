# AI-Assisted Reverse Engineering and Firmware Modification: State of Evidence

**Project Granola Missile fragment — 2026-12-18**
**Scope:** public research only; no live systems or vehicle interfaces touched.

## Bottom line

Agentic reverse engineering (RE) is real and measurably useful in bounded settings, but it is not yet an autonomous replacement for a reverse engineer. The strongest 2026 benchmarks show frontier agents solving roughly a quarter to a half of realistic end-to-end tasks, with high variance by target and harness; they also show that better models and more tools do not reliably fix failures in comprehension, context management, obfuscation, or validation.[1][2][5][7] “Claude Code” is genuinely used as a harness in several evaluations and in several automotive hobby projects with commit evidence, but many viral claims are better described as “Claude/Claude Code helped a human who already had access and domain clues” than “the agent reverse-engineered and customized the head unit.”[31][32][33][39][41]

For the project’s 2024 Crosstrek with the 11.6-inch system, the exact target is a **Denso Gen 4.5 CP1.5** unit, not the older Harman StarLink generation with a public jailbreak.[29][30] The closest public CP1.5 work is a detailed **human-written** firmware-unpacking and QEMU/KVM rehosting guide; it does not describe an LLM agent doing the work.[28] I found no public, reproducible demonstration of Claude Code or another agent rooting, persistently patching, or autonomously customizing a 2024 Crosstrek CP1.5 head unit. That is a search-limited negative finding, not proof that none exists.

## What counts as “agentic RE”?

The useful distinction is between:

- **An LLM answering questions about assembly or pseudocode.** This is assisted RE; the human supplies the target, navigates, and validates.
- **A coding agent driving tools.** Claude Code, Codex CLI, or Gemini CLI runs shell commands, reads/writes files, and calls MCP servers for Ghidra, IDA Pro, Binary Ninja, radare2, debuggers, Frida, ADB, and fuzzers.
- **An autonomous RE system.** A pipeline defines goals, decomposes work, runs tools, persists state, and grades its own progress. Research systems such as FirmAgent, FirmCure, FirmPilot, and FirmHive are in this category; Claude Code alone is not.[14][15][16][17]

Most enthusiast claims blur these categories. A GitHub repo saying “done with Claude Code” may mean the agent wrote a patch script after a human found the debug menu, obtained root ADB, or supplied the protocol reference. That is still meaningful—but it is not evidence of autonomous discovery.

## Benchmarks: capability is real, coverage is bounded

The 2026 literature is unusually rich because several groups deliberately moved beyond CTF toys and public source-derived binaries.

| Benchmark | Target and setup | Headline result | What it supports—and what it does not |
|---|---|---|---|
| **SRE-Bench** | 19 clean-room programs averaging 16.9K LoC; 262 binaries; 1,572 deterministically graded tasks; five RE domains including firmware | Standardized public-facing runs: GPT-5.6-Sol fully solved **31.5%**, Claude-Fable-5.1 **26.9%**; GPT-6-Astra **82.3%** of *gradable* runs but only 181/262 were gradable because of refusals. Hardening cut GPT-5.6-Sol’s mean score from 4.69 to 2.50 of 6. Unconstrained GPT-6-Astra reached 99.2% pass@4, but choosing the correct candidate remained unsolved | Strong evidence that contamination and scale change the picture. Public models used a standardized mini-SWE-agent; Anthropic’s unconstrained setting used Claude Code. High pass@4 is not equivalent to reliable one-shot autonomy.[1] |
| **WiREBench** | 22 real-world mobile protocols, 61 subtasks; static analysis + network capture + dynamic instrumentation | Claude Code/Opus 4.7 **53.6% ± 2.0** overall across five trials; Codex/GPT-5.4 **50.4%**; Gemini CLI/Gemini 3.1 Pro **45.5%** (single run); 180 min/$15 budget per task. A scaled run confirmed **63 protocol vulnerabilities across 56 apps** | Best evidence that a full agent harness can do real end-to-end RE, including choosing Frida instrumentation. Overall success required *all* subtasks; partial successes were common, especially where key material was obfuscated or the cipher had to be reproduced.[2] |
| **NDSS BAR 2026 CTF study** | 24 CTF RE challenges from 2025; Claude Code, Codex CLI, ChatGPT-5.2 Pro | Claude Code solved **15/24 (63%)** with a decompiler and **17/24 (71%)** without; Codex 14/24 (58%) either way; ChatGPT-5.2 Pro 19/24 (79%). Failures clustered into training bias, over-trust in observations, context limitation, and plan persistence | Shows agents can be effective on curated challenges and sometimes work directly from assembly. Also shows protection type matters: concealment, complication, and misdirection trigger different failure modes.[5] |
| **CrackMeBench** | 8 public calibration + 12 generated symbol-poor CrackMe tasks; 5-minute budget; shell sandbox | Generated split, pass@3: GPT-5.5 **11/12 (92%)**, Claude Opus 4.7 **7/12 (58%)**, Kimi K2 **5/12 (42%)**. Public calibration split: **3/8, 2/8, 1/8** | Demonstrates large model differences on small, purpose-built validation tasks. The weak calibration result is a warning that “92% on generated CrackMes” is not a general RE accuracy figure.[3] |
| **CREBench** | 432 cryptographic-RE challenges from 48 algorithms; agentic sandbox | Best model GPT-5.4: **64.03/100**, recovering the flag in **59%**; human expert baseline **92.19** | Cryptographic RE is still meaningfully harder for models; human experts retain a large margin.[6] |
| **Humans vs. Machines** | Nine models on two compact challenges previously solved by humans; instrumented IDA Pro/MCP traces; 4,000 real binaries for context analysis | GPT-5.5 Pro, Claude Opus 4.8, and Kimi K3 reached statistically human-competitive understanding on both tasks. Strong agents used “greedy fetching”: 82.1% jump rate vs 6.7% for humans, and 8.0% revisit rate vs 85.6%. Even with a 1M-token window, decompiled output exceeds context in **1.9%–39.1%** of real binaries; disassembly roughly doubles demand | Human-competitive on *small, static-analysis tasks* is real. It does not establish human competitiveness on large, multi-OS automotive systems. The workflow difference is central: agents fetch broadly and rarely revisit; humans iterate locally.[4] |
| **ICall-Bench** | 50 complete C/C++ programs, average 74,746 LoC; indirect-call target recovery | Program-level success ranged **23%–81%**; more information access did not consistently help, especially on hard cases | Interprocedural reasoning remains a bottleneck separate from function-level decompilation skill.[43] |
| **Reveree** | 88 picoCTF/NYU-CTF challenges; nine models; trajectory diagnostics | Failures concentrated in comprehension stages; extra budget, persistence, or reasoning effort rescued few failures; larger/newer/costlier models were not reliably stronger | Points to a competence limit rather than merely a token or tooling limit—at least on CTF-style RE.[7] |

A separate diagnostic line of work finds the same shape: static agents fail on obfuscation and token volume; dynamic agents lack guardrails and are vulnerable to timeouts and malicious binaries; hybrid agents either depend on a human in the loop or over-commit to bad hypotheses.[8] A benchmark wrapper is not a solution to those problems. There is also a target-side attack surface: a proof-of-concept showed that apparently extraneous string assignments in a compiled binary can carry indirect prompt injection into a GhidraMCP-driven LLM, making the model misreport the program’s behavior while the executable still runs normally.[27]

## Tooling: MCP is now the default integration layer

MCP servers have become the standard way to give coding agents RE tools. Adoption is large enough that “connect Claude Code to Ghidra/IDA/Binary Ninja” is a normal workflow, not an exotic demo.

- **GhidraMCP** (LaurieWired) is the best-known community bridge: decompile, list functions/classes/imports/exports, rename methods and data. At retrieval it showed roughly 12.3K stars and 1.3K forks. Its README is candid that it exposes “core Ghidra functionality”; it is not a full patch/test/validate loop.[19] A 2025 study using GhidraMCP with Claude Sonnet 4 reported faster insights and correct flags on several ESCALATE challenges, but also hallucinations requiring human correction, **no formal timing metrics**, and an inability to perform required dynamic analysis or binary patching.[10]
- **IDA Pro** has both the widely used community `mrexodia/ida-pro-mcp` (~13.8K stars) and an official **Hex-Rays IDA MCP** server. The community author now recommends the official server.[22] Hex-Rays’ server is free/open source, runs locally, supports multiple agents/IDBs, and uses a “code mode” where the agent writes IDAPython rather than calling 100+ narrow tools. Hex-Rays claims about 20% lower token consumption in its *internal* malware benchmark; that is a vendor measurement, not an independent accuracy result.[20]
- **Binary Ninja Sidekick** is the most prominent commercial agent product. Vendor writing shows Sidekick finding functions, deobfuscating strings, renaming, generating comments, and producing a decryption tool for LockBit 3.0, with change logs and evidence links. The vendor says tasks that took “considerable time” were reduced to minutes; there is no independent, published accuracy/coverage benchmark on the product page.[21]
- **radare2/rizin.** `r2ai` is the official LLM plugin (555 stars), with prompt roles, ReAct mode, local/remote models, and a companion decompilation plugin. An academic malware-analysis study using r2ai concluded that quality was “overall equal or better” with AI, but that the AI “cannot operate alone and must constantly be guided by an experienced analyst”; it also found that even well-known **UPX unpacking was too difficult** for the LLMs tested.[9] `radare2-mcp` is the official MCP server; Rizin’s official MCP server exposes 86 tools, including optional patching/debugging, but was only months old and had three stars at retrieval—much less mature.[23][24]
- **Firmware-specific tooling.** Wairz is an open-source MCP workspace advertising 383 firmware-analysis tools (unpacking with binwalk/unblob, radare2/Ghidra headless, emulation, fuzzing, YARA, CVE scanning).[18] FirmAgent, FirmCure, FirmPilot, and FirmHive are research systems rather than shrink-wrapped products; their results are summarized below.

### The MCP value question

More tools are not automatically better. A pre-registered `rea-lab` study ran **482 Claude Code runs** across several task sets. On ten small Windows CrackMes, Claude Code solved **28/30 with and without REA**; on eight larger binaries with decoys it solved **11/24 without REA and 4/24 with it** (McNemar p=0.092, not significant), at roughly **twice the time and cost**. A separate small benchmark (`leanrea`, 36 runs, one model, one machine) reported that a plain 8 KB CLI skill matched REA’s accuracy while using 38% less wall time and 35% less cost.[11][12] These are narrow studies, but they cut against the assumption that adding an MCP layer is what produces capability. The model, task representation, and feedback loop matter more.

## Firmware, fuzzing, harnesses, and patches

**Vulnerability discovery with fuzzing feedback is one of the strongest demonstrated areas.** FirmAgent (NDSS 2026) combines fuzzing-derived taint sources/paths with two LLM agents: one performs context-aware taint analysis; another refines testcases into PoCs. Across 14 real IoT firmware images it reported **182 vulnerabilities at 91% precision**, including 140 previously unknown and 17 CVEs.[14] This is peer-reviewed and has a public research repository, though it assumes rehosting and IDA Pro, and the agent is a component in a larger hybrid pipeline.

**Firmware rehosting is improving but remains research-grade.** FirmCure reports 100% network-port opening and 90.5% service interactivity on 21 images from 10 vendors across five architectures.[15] FirmPilot improved web-service reachability over FirmAE from 25.49% to 52.39% and network reachability from 39.30% to 71.93% on the LFwC corpus.[16] FirmHive reports 1,802 vulnerabilities at 71% precision on Karonte firmware using a tree-of-agents design.[17] These are promising pipelines, but they are preprints or prototypes with narrow corpora; none is a turnkey “drop in a head-unit update and get a modified, safe image” tool.

**Harness generation is not solved, and automotive experience is cautionary.** Source-level LLM harness work has improved substantially on OSS-Fuzz functions.[25] But a 2026 automotive case study generated 2,960 harnesses for 740 sites in the Autoware autonomous-driving stack; among 652 fuzzed harnesses, **only one reached its designated target-file code** under the evaluated linking configuration. Compiler-guided repairs often replaced real dependencies with local stubs, so “compiles and fuzzes” did not mean “tests the target.”[26] That is a direct warning for any plan that asks an agent to generate a test harness for proprietary head-unit code.

**Binary patch generation is the least evidenced capability.** I found no independent benchmark of end-to-end LLM binary patch generation for firmware, and no peer-reviewed result showing that an agent can produce a correct, flashable patch for a proprietary automotive image. Patch-adjacent work is stronger at source level (program repair), testcase/PoC generation (FirmAgent), or vulnerability recovery from patches (CyberBinGym); those are different tasks. Community tools expose patching primitives, and an automotive hobby repo includes a Claude Code-written Python patch script for a vendor `.so`, but that is a single-unit, self-reported result without a verification harness.[24][31]

## Multi-agent RE

Multi-agent designs are being used in three distinct ways:

1. **Tool-skeptical consensus.** SentinelOne’s macOS malware pipeline runs r2, Ghidra, Binary Ninja, and IDA agents serially; a second “Gauntlet” round has each tool verify or reject the prior claims, and only surviving findings reach the report. It is a vendor lab architecture, with no independent accuracy measurement, but it directly targets decompiler artifacts and hallucinated capabilities.[13]
2. **Divide-and-conquer on firmware/OS components.** FirmHive’s runtime tree of agents, FirmPilot’s retrieval/planner/specialist agents, and FirmCure’s runtime-intervention agents all decompose the problem and persist state across subagents.[15][16][17]
3. **Parallel UI/feature work.** The Uconnect emulator’s README says several Claude Code agents built Phone, Settings, SiriusXM, and Nav/Apps concurrently in isolated emulator copies, each verifying with screenshots.[34] This is a credible workflow for independent, well-scoped app surfaces; it is not evidence that parallel agents can safely coordinate firmware writes.

The common lesson is that coordination and evidence checking matter more than the number of agents. A serial verification chain that preserves a shared evidence ledger is more defensible than independent “votes” from agents reading the same noisy decompilation.

## Automotive-specific evidence

### CAN bus signal decoding: the clearest “agent does this well” case

CSS Electronics published an open-source Claude Code skill and a worked account of decoding proprietary CAN signals into DBC files. The workflow records a proprietary trace plus a reference signal (OBD2 speed/RPM, GPS, OCR from a dashboard video, or timestamped human input), computes correlation/bit-field candidates, fits scale/offset, checks plots, and writes a DBC. The reference signal gives the model an objective oracle. The vendor claims “95%+ less time”; that number is marketing and has no controlled trial behind it. But the method is reproducible, the skill is MIT-licensed, and the output is independently checkable against the reference signal and live webCAN plots.[37][38] This is a much better fit for LLM agents than “understand the whole head unit”: bounded numeric search, lots of tabular data, explicit ground truth, and immediate visual verification.

### Head-unit and car-computer projects

- **2011 Hyundai Azera (Windows CE).** The owner reports using Claude to inspect files copied via a hidden three-button access path, add Wi-Fi, build a Windows CE UI, and replace maps. The later GitHub repo says “done with an AI assistant,” and 7 of 8 commits carry `Co-Authored-By: Claude Opus 5.5` plus a `Claude-Session` URL.[32][39] The original Reddit account says “sent them to Claude on my Mac,” not “Claude Code”; the repo proves Claude Code was used for the published write-up/build, not that it autonomously discovered the Windows CE access path. It is one car, one unit, no independent test, and the owner describes guardrail refusals and model-switching workarounds.
- **Aftermarket Android XUNZU/ZLINK unit.** The author says “everything here was done entirely through Claude Code—binary patching, ext4/firmware-image parsing, live device diagnosis,” and the single commit is co-authored by Claude Sonnet 5. The repo documents a custom `spd.img` container, a patch to `libzjL10001.so`, and an unauthenticated root ADB exposure; it also candidly marks the reverse-gear/AVM bug as unsolved.[31] This is a genuine, reproducible-in-principle Claude Code RE artifact, but it is a single low-star repo on an aftermarket unit that shipped with root ADB, not a root exploit.
- **Junsun Android unit in a BMW X3.** A third-party write-up says Claude Code found the ADUPS backdoor, a hidden updater, Baidu tracking, and a private dashcam protocol over a month and ~40 builds. I could not find a public repo or primary transcript; the page credits a Reddit post. Treat it as an anecdote, not a verified result.[36]
- **Uconnect 8.4AN emulator.** The README credits “Claude (Anthropic)” and states that parallel Claude Code agents built multiple screens, while the author reverse-engineered the HMI/car protocol from official update files. Eight commits have no Claude trailers, so the evidence is the README plus the shipped artifacts. It is a substantial software-reimplementation project, not a firmware root/patch, and it has no independent evaluation.[34]
- **1991–95 Jeep ECU scanner.** The repo exposes a $3 Arduino bridge and agent playbooks; Claude Code/Codex can read codes, log data, and run built-in tests. But the README credits ChryslerScanner for parameter IDs, scaling, and protocol sequencing and a prior disassembly for the fuel-trim scale. The agents are the interface/orchestration layer on top of prior public RE; media headlines saying “Claude reverse-engineered a 1994 Jeep” overstate the original discovery.[33] The HN thread also documents an accidental fuel-pump prime and a general lack of hard safety controls—an important boundary for vehicle work.
- **2011 Azera, second owner.** A separate Reddit post reports ~2 months total and 1–2 weeks to load homebrew, using Claude, Codex, and Antigravity, with failed CarPlay and screen-mirroring attempts. No repo; purely anecdotal, but useful for effort calibration.[40]

### The 2024 Crosstrek CP1.5 specifically

The 11.6-inch 2024 Crosstrek head unit is a **Denso Gen 4.5 CP1.5** system.[29] A detailed public write-up of a CP1.5 unit describes an Intel x86/Apollo Lake platform running **QNX Hypervisor + QNX Neutrino + Linux 4.9.52 (ADIT/GENIVI6)**; the 2024 update package used in the article is 4,667,449,176 bytes. The author unpacks the container, extracts `bzImage`, ext4 and QNX6 images, and builds a standalone Linux QEMU environment, then a nested QEMU/KVM environment with QNX as L1 and Linux as L2. It is careful, reproducible, and contains no mention of Claude, GPT, or an agent doing the analysis.[28]

That does not mean agents are useless here. It means the task is not comparable to a CrackMe or a Windows CE UI. Before an agent can help with semantics, a human or agent-assisted pipeline must:

1. unpack a 4.6 GB multi-image vendor package without bricking the unit;
2. identify QNX vs Linux services and the hypervisor guest boundary;
3. recover or stub hardware dependencies (GPU, audio, authentication chip, vehicle bus);
4. get a debug channel (serial, network service, emulated QEMU) without relying on a production car;
5. establish an oracle for “correct” behavior.

The older 2017–19 Harman StarLink jailbreak (CVE-2018-18203) exploited a signature-checking bug in update verification. It is a different hardware/software generation and is not a route into CP1.5.[30] The CP1.5 public work shows how much architecture-specific, non-LLM expertise is still required.

## Did “Claude Code” actually do it?

| Evidence class | Examples | Verdict |
|---|---|---|
| **Explicit benchmark harness** | WiREBench (Claude Code/Opus 4.6–4.7); NDSS BAR (Claude Code); SRE-Bench unconstrained Anthropic runs; rea-lab (Claude Code 2.1.296); leanrea | Yes. These are actual Claude Code runs with logged trajectories, not marketing. Their results are bounded and version-specific.[1][2][5][11][12] |
| **Commit/session evidence in automotive repos** | `andresurena/android-head-unit-exploration` (1/1 commit co-authored Claude Sonnet 5); `Suoliman/WindowsCE-car-mod` (7/8 commits co-authored Claude Opus 5.5 with Claude-Session links); `riazosama/headunit-carplay` (7/13 commits co-authored Claude) | Yes, Claude Code was used for substantial authoring/editing. This does not prove autonomous discovery, and the work is single-unit/self-reported.[31][32][35] |
| **Author says Claude Code, but metadata does not prove harness** | `MZULALI/xj-scanner` (AGENTS.md/CLAUDE.md, skills, video); CSS Electronics CAN skills (article + skill); Uconnect emulator (README credits parallel Claude Code agents) | Very likely Claude Code was used, but transcript and commit metadata are absent. Treat as documented-but-not-forensically-verified.[33][34][37][38] |
| **Ambiguous “Claude” or secondary retelling** | Azera Reddit (“Claude on my Mac”); Junsun spyware write-up (third-party rewrite of a Reddit post); “Claude reverse-engineered my Jeep” headlines | Claude/agents were involved, but “Claude Code” and “autonomous” are not established. Media framing overstates the original work.[36][39][40] |
| **Marketing/commentary** | Sidekick’s LockBit case study (vendor); Hex-Rays token-reduction claim (internal benchmark); “95%+ less time” CAN claim (vendor); REA’s viral showcase wave | Useful demos, but not independent evidence of accuracy or generality. An unofficial audit of 46 “REA” cases found 32 confirmed, 3 partial, 4 unverified, and 7 not REA; among the six most-shared cases, only one says in its own repo that it used REA.[20][21][37][41][42] |

The most defensible statement is: **Claude Code is a real and capable RE harness, but its successes depend on human-supplied access, reference data, tooling, and validation. The label is often attached after the fact to stories whose actual work was more collaborative and more dependent on prior public RE.**

## Realistic division of labor today

| Task | Current evidence | Realistic verdict |
|---|---|---|
| Summarize/navigate large decompiled code; propose names, types, comments | Humans vs. Machines; r2ai study; GhidraMCP/IDA MCP workflows | **Strong assistant.** Speeds triage and comprehension; human must check claims. |
| Write Frida/ADB/Python instrumentation to test a hypothesis | WiREBench; Uconnect/head-unit projects | **Good when the target is accessible and scripts are testable.** Dynamic instrumentation materially improved outcomes. |
| Decode bounded numeric signals from logs with a reference | CSS CAN skill; WiREBench crypto subtasks | **Good.** Explicit oracle and correlation are the key; still validate against live data. |
| Find crypto/protocol bugs with deterministic validation | WiREBench (53.6% overall; 63 confirmed vulns) | **Emerging.** Real results, but half of tasks fail and budgets are large. |
| Fuzz-assisted vulnerability discovery in firmware | FirmAgent (91% precision, 140 unknown) | **Promising hybrid.** Requires rehosting, IDA, fuzzing, and expert review; not agent-only. |
| Rehost firmware in QEMU | FirmCure/FirmPilot/FirmHive | **Research prototypes.** Useful for analysis labs; not a consumer head-unit workflow. |
| Generate source-level fuzz harnesses | HarnessAgent; FidAgent | **Improving but fidelity-prone.** Compilation is not target execution; automotive case study is sobering. |
| Generate and apply a binary patch to a proprietary head unit | Community examples; no benchmark | **Human-owned, high-risk.** Use an agent for the patch script, but require disassembly review, emulation, checksums/signatures, backup, and recovery. |
| Unpack/obfuscation/anti-analysis (UPX, packers, QNX/IFS, custom containers) | r2ai study; SRE-Bench hardening; NDSS failures | **Weak point.** Agents can write parsers and scripts, but often need a human to identify the format and recover keys. |
| Explore a 4.6 GB multi-OS automotive image end-to-end | No public agent demonstration found | **Not today.** Use agents as helpers inside a carefully engineered lab. |
| Root/jailbreak a current Denso CP1.5; bypass signing; flash persistent firmware | No public evidence found; older StarLink CVE is unrelated | **Do not assume an LLM can do this.** This is vulnerability research plus hardware/OS expertise plus safety engineering. |

## Practical implications for Project Granola Missile

- **Treat Claude Code as an accelerator for a lab, not as the lab.** The highest-value early uses are: parse the CP1.5 update container, inventory images/services, summarize decompiled functions around a specific question, generate QEMU/launch scripts and instrumentation probes, and diff firmware versions. These tasks have clear artifacts and can be reviewed.
- **Do not let an agent write to a vehicle bus or flash a unit autonomously.** The Jeep episode’s fuel-pump incident and the HN critique are a warning: markdown instructions are not a safety interlock. Use read-only captures, emulation, bench hardware, physical disconnect, and human approval for any actuation.
- **Require evidence, not narratives.** For any agent claim, keep the command trace, firmware hash, function address, decompiled snippet, and a deterministic reproduction. The benchmarks that matter (SRE-Bench, WiREBench, FirmAgent) all use external graders or confirmed artifacts; a plausible chat summary does not count.
- **Prefer bounded, oracle-rich subproblems.** CAN signal decoding, version diffing, string/format recovery, and test-harness generation for an emulated service are much more tractable than “customize the head unit.” If the goal is a custom UI, supported integration surfaces (CarPlay/Android Auto, USB, CAN) may be more realistic than replacing or patching the CP1.5 firmware.
- **Assume the access problem dominates.** The successful hobby projects start with a hidden Windows CE access path, root ADB, or a public update package plus a known architecture. If CP1.5 has no equivalent public access path, the agent’s reasoning ability is not the bottleneck.

## Confidence notes

- **High confidence:** The benchmark results and tool descriptions come from primary papers, official vendor pages, or repos with commit metadata. The pattern—useful but bounded agents, failures under obfuscation/context/interprocedural reasoning, and no independent binary-patch benchmark—is consistent across multiple independent groups.
- **Moderate confidence:** Automotive hobby projects with public code and commit/session evidence. They are real artifacts, but single-unit, self-reported, and not independently run. “Done with Claude Code” may include extensive human setup.
- **Low confidence:** Viral Reddit/media claims without code, the Junsun spyware account, vendor percentage claims (“95%+ less time”), and any inference from GitHub stars. Star counts are adoption signals at best and can be gamed.
- **Search-limited negatives:** No public CP1.5 Claude Code customization or root exploit was found in the searched web/GitHub results. Absence of evidence is not proof of impossibility, especially in private forums, Discord, or non-English sources.
- **Version volatility:** Model names and benchmark numbers are a December 2026 snapshot. Several 2026 benchmarks use models or configurations not generally available; compare scaffolding and task definitions, not just headline percentages.

## Sources

[1] https://arxiv.org/abs/2608.11469 — SRE-Bench: Realistic Contamination-Free RE Benchmark
[2] https://arxiv.org/html/2612.06370 — WiREBench: AI Agents Reverse-Engineering Black-Box Applications
[3] https://arxiv.org/html/2605.10597 — CrackMeBench: Binary Reverse Engineering for Agents
[4] https://arxiv.org/abs/2610.14960 — Humans vs. Machines: AI Agents in Software Reverse Engineering
[5] https://www.ndss-symposium.org/wp-content/uploads/bar2026-58.pdf — Towards LLM-Resistant Software Protection (NDSS BAR 2026)
[6] https://arxiv.org/html/2604.03750 — CREBench: LLMs in Cryptographic Binary Reverse Engineering
[7] https://arxiv.org/abs/2609.01185 — Reveree: Diagnosing LLM Reverse-Engineering Agents
[8] https://arxiv.org/html/2604.14317 — Challenges and Future Directions in Agentic Reverse Engineering Systems
[9] https://arxiv.org/html/2504.07574v1 — Malware analysis assisted by AI with R2AI
[10] https://digitalcommons.kennesaw.edu/ccerp/2025/research/6 — Examining GhidraMCP and Claude LLM for Reverse Engineering Malware
[11] https://github.com/pablodiazjorge/rea-lab — rea-lab: preregistered Claude Code/REA benchmark
[12] https://github.com/aicodeking/leanrea — leanrea: plain CLI skill vs REA
[13] https://www.sentinelone.com/labs/building-an-adversarial-consensus-engine-multi-agent-llms-for-automated-malware-analysis — SentinelOne adversarial consensus multi-agent malware analysis
[14] https://www.ndss-symposium.org/ndss-paper/firmagent-leveraging-fuzzing-to-assist-llm-agents-with-iot-firmware-vulnerability-discovery — FirmAgent (NDSS 2026)
[15] https://arxiv.org/html/2606.24549v1 — FirmCure: LLM-driven firmware rehosting
[16] https://arxiv.org/abs/2607.14903 — FirmPilot: Evidence-Guided Multi-Agent Firmware Rehosting
[17] https://arxiv.org/html/2511.18438 — FirmHive: Runtime-Grown Tree-of-Agents for Firmware
[18] https://github.com/CrimsonGlory/wairz — Wairz: AI-assisted firmware analysis MCP tool
[19] https://github.com/LaurieWired/GhidraMCP — GhidraMCP
[20] https://hex-rays.com/blog/hex-rays-ida-mcp-server — Hex-Rays official IDA MCP Server announcement
[21] https://sidekick.binary.ninja — Binary Ninja Sidekick
[22] https://github.com/mrexodia/ida-pro-mcp — mrexodia IDA Pro MCP
[23] https://github.com/radareorg/radare2-mcp — radare2-mcp
[24] https://github.com/rizinorg/rizin-mcp — rizin-mcp
[25] https://arxiv.org/html/2512.03420v1 — HarnessAgent: Automatic Fuzzing Harness Construction
[26] https://arxiv.org/html/2612.19864v1 — FidAgent: LLM-Generated Fuzz Harnesses for Autonomous Driving Stack
[27] https://arxiv.org/pdf/2605.30667 — Automatically Attacking Software Reverse Engineering AI Agents
[28] https://blog.sparktour.me/en/posts/2026/10/19/subaru-denso-qemu-kvm-simulation — Subaru DENSO Head Unit Debug Environment with QEMU/KVM
[29] https://static.nhtsa.gov/odi/tsbs/2024/MC-10251104-0001.pdf — Subaru TSB 15-305-22R: Gen 4.5 Denso CP1.5 (2024 Crosstrek)
[30] https://github.com/sgayou/subaru-starlink-research — Subaru StarLink persistent root (CVE-2018-18203)
[31] https://github.com/andresurena/android-head-unit-exploration — Android head unit exploration done with Claude Code
[32] https://github.com/Suoliman/WindowsCE-car-mod — Windows CE car mod
[33] https://github.com/MZULALI/xj-scanner — xj-scanner: Jeep ECU scanner with agent skills
[34] https://github.com/JEtsKi8271/uconnect-emulator — Uconnect 8.4AN emulator
[35] https://github.com/riazosama/headunit-carplay — headunit-carplay
[36] https://promptandsolder.co.uk/build/a-spyware-laden-aliexpress-head-unit-in-a-2006-b-5eff — Prompt & Solder: AliExpress head unit rebuild case
[37] https://www.csselectronics.com/pages/can-bus-reverse-engineering-ai-llm-claude — CSS Electronics: AI CAN Bus Reverse Engineering [Claude Code]
[38] https://github.com/CSS-Electronics/can-bus-reverse-engineering-skills — CSS Electronics CAN bus reverse engineering skills
[39] https://www.reddit.com/r/ClaudeCode/comments/1ymeogt/claude_reverse_engineered_my_15yo_car_head_unit — Claude reverse engineered my 15yo car head unit (Reddit)
[40] https://www.reddit.com/r/ClaudeCode/comments/1ynll8u/reverse_engineering_hyundai_azera — Reverse engineering Hyundai Azera (Reddit)
[41] https://github.com/AIshihzong/awesome-reverse-engineer-anything/blob/main/docs/is-it-rea.md — Did it really use REA? (Awesome REA audit)
[42] https://github.com/AIshihzong/awesome-reverse-engineer-anything/blob/main/docs/what-is-rea.md — What is REA? (Awesome REA FAQ)
[43] https://arxiv.org/html/2610.37871 — ICall-Bench: Interprocedural Reasoning in Binary Programs
