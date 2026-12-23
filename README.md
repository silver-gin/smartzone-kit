# smartzone-kit

**English** | [简体中文完整版（中文读者点这里）](README.zh-CN.md)

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

**Keep your AI coding agent sharp, cache-friendly, and disciplined across long sessions and multi-file tasks — without overwriting your existing setup.**
*(让你的 AI 编码 Agent（智能体）在长会话与多文件任务中保持清醒、省缓存、不乱改配置。)*

Pure Markdown · Zero Plugins · Zero Resident Scripts · Zero Vendored Third-Party Skills · Read-Only Audit Before Any Edit.
*(纯 Markdown 文档交付 · 零插件 · 零常驻脚本 · 零搬运第三方技能 · 先只读体检，批准再动文件。)*

> **Default Client & Testing Status（默认客户端与实测范围）**:
> - **Default client: Antigravity (AGY)** — currently the **only** client with first-hand empirical testing and a reference calibration profile ([`agy-gemini4-2026-12.md`](calibration/profiles/agy-gemini4-2026-12.md)). *(默认客户端为 Antigravity，目前唯一完成一手实测并附脱敏校准卡。)*
> - **Other clients (Claude Code, Codex, Cursor, etc.): Not yet tested.** Only concept-level mappings and a 4-probe self-calibration protocol are provided; we never fabricate thresholds or configs for untested tools. *(其他客户端暂未实测，仅提供概念映射与 4 项自测微探针，不编造阈值。)*
> - **Language note（中文完整版提示）**: Full Simplified Chinese README is at [README.zh-CN.md](README.zh-CN.md). Internal protocol docs (`ADOPT.md`, `core/`, `calibration/`, `recipes/`) are authored in Simplified Chinese; modern coding agents read them natively and localize the 8–12 line baseline to your workspace's language. *(不懂英文的中文读者请直接阅读 [简体中文完整版](README.zh-CN.md)；仓库内核心协议文档本身为简体中文，主流编码智能体可原生阅读并按项目语言落盘。)*

---

## What Is This? (30-Second Overview)

If your AI coding experience keeps degrading in real projects:
- The agent **forgets rules, drifts, or slows down** halfway through a long session;
- You plan on a high-reasoning tier and switch to a cheaper/lower tier for coding, only to get **slower responses and higher token burn**;
- Flagship models **refuse to delegate reading to subagents**, dumping raw files and logs straight into the main session;
- Blind code reviews or technical research suffer from **sycophancy** because of platform long-term memory;
- You want better discipline, but refuse to **overwrite your carefully tuned `AGENTS.md` / `CLAUDE.md` or existing skills**.

`smartzone-kit` focuses strictly on **Layer 1 (runtime discipline)** — static rule `Waterline`, dynamic `Smart Zone`, KV prompt cache topology, read-only subagent slicing, lightweight multi-agent write boundaries, anti-rot documentation rules, and memory/tool hygiene. It **never touches your Layer 2 workflows** (TDD, specs, domain rules, coding style, or third-party skills).

Instead of installing a plugin or running a script, it uses **`Agent-Mediated Adoption`**:
1. Hand [`ADOPT.md`](ADOPT.md) to your coding agent;
2. The agent runs a **read-only audit** of your existing config and prints a 5-column report (`Already Covered` / `Overlap` / `Direct Conflict` / `Missing` / `Waterline Warning`);
3. **Nothing is created or modified until you explicitly approve** — typically resulting in just **8–12 lines (~1 KB)** of localized behavioral baseline.

---

## Supported Clients & Models (Honest Status)

Core methodology **never hardcodes model names or absolute token counts**. All vendor/generation specifics live in a ~20-line local `Calibration Profile` that you swap when models change:

| Client / Harness | Current Status | Notes & Adaptation Path |
| :--- | :--- | :--- |
| **Antigravity (AGY)** | **Default · First-hand tested** | Includes anonymized measured profile [agy-gemini4-2026-12.md](calibration/profiles/agy-gemini4-2026-12.md) (usable as-is or recalibrated on demand) |
| **Claude Code** | **Untested** (concept mapping only) | Concept alignment in [harness-mapping.md](calibration/harness-mapping.md) (`CLAUDE.md`, `.claude/rules/`, Subagent, `/clear`, `/compact`); run the 4 probes locally to calibrate |
| **Codex** | **Untested** (concept mapping only) | Concept alignment in [harness-mapping.md](calibration/harness-mapping.md) (`AGENTS.md`, scoped rules, subtasks); run the 4 probes locally to calibrate |
| **Other Markdown-rule clients** (incl. no-subagent tools) | **Untested** (portable via pure Markdown) | Portable as plain Markdown; includes a no-subagent fallback (`REPO_MAP` + `rg` + 3-stage fresh sessions in [harness-mapping.md](calibration/harness-mapping.md)) |

> **Honesty & License Boundary**:
> - When you haven't calibrated a local profile yet, the agent uses conservative defaults (`profile=pending`) and never invents numbers for untested clients.
> - Licensed under **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)** (`LicenseRef-MITNC-1.0`, source-available): excludes Anthropic, PBC and its crawlers/training/evaluation pipelines, while Section 2(c) allows independent third-party users to use their own chosen tools for non-Anthropic purposes (without granting Anthropic any right to retain, train on, evaluate on, or distill from the Work).

---

## Quick Start (3 Ways — Option A Recommended)

### Option A: Full Safe Adoption (Recommended · ~2 Minutes)

**Step 1**: Shallow-clone to a temporary directory (zero clutter in your project; delete once done):

```bash
git clone --depth 1 https://github.com/silver-gin/smartzone-kit.git /tmp/smartzone-kit
```

*(On Windows PowerShell, clone into `$env:TEMP\smartzone-kit` and adjust the path below.)*

**Step 2**: Copy and send this prompt to your coding agent (Antigravity by default):

> Please read `/tmp/smartzone-kit/ADOPT.md` and the top release in `/tmp/smartzone-kit/CHANGELOG.md` (and consult `GLOSSARY.md`, `core/`, `calibration/`, and `recipes/` in the same repo as needed). Strictly follow the **Audit-Before-Edit** contract: first run a read-only audit (via a read-only subagent if available) of my existing agent rules, skills, and config, then output the 5-column audit report (Already Covered / Overlap / Direct Conflict / Missing / Waterline Warning) plus a P0/P1 minimal merge diff draft localized to my workspace language. **Do not create, edit, or delete any file until I explicitly approve.**

**Step 3**: What to expect:
1. **Read-Only Audit**: Scans your entry file (`AGENTS.md` / `CLAUDE.md`), rules, skills, and extension/MCP metadata (**never reads raw plaintext secret JSON fields**; uses redacted metadata extraction) and measures exact UTF-8 byte sizes.
2. **Single Human Approval Gate**: Shows the 5-column report, before/after byte-size table, and P0 (core baseline + slimming) vs. P1 (optional existing-rule cleanup) diffs, then **stops and waits** for your decision (`P0 only`, `P0+P1`, revise, or cancel).
3. **Write & Re-Verify**: Writes only after approval, then runs a read-only check against [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) (byte limits, zero-secret regex, intact Layer 2 skills).
4. **Clean Up**: Run `rm -rf /tmp/smartzone-kit` — zero runtime dependencies remain.

### Option B: No-Clone Adoption (Only for Web-Enabled Agents)

If your agent can reliably fetch multiple raw files from GitHub:

> Please read `ADOPT.md`, the top release in `CHANGELOG.md`, and `recipes/waterline-audit-checklist.md` from `https://github.com/silver-gin/smartzone-kit` (plus `GLOSSARY.md`, `calibration/harness-mapping.md`, and `recipes/external-skills-interop.md` as needed). Strictly follow **Audit-Before-Edit**: perform a read-only audit of my existing rules/skills/config, present the 5-column report and P0/P1 minimal merge diff draft in my workspace language, and **do not edit any file before my explicit approval**.

*(If your agent is offline or drops cross-referenced files, use Option A.)*

### Option C: 30-Second Preview / Copy the 10-Line Baseline Directly

Want to see exactly what gets added before running an audit? Expand the canonical 10-line baseline (~1 KB, from [ADOPT.md](ADOPT.md) Step 3; see [README.zh-CN.md](README.zh-CN.md) for the Chinese equivalent):

<details>
<summary>Expand: Canonical 10-Line Layer 1 Baseline (leaves &gt;50% room in a <code>&lt;= 2 KB</code> entry file)</summary>

Replace `<subagent>` (your host's read-only subagent primitive), `<review-skill>` (existing review skill, if any), and `<path|pending>`, keeping your entry file `<= 2 KB` (or on-demand rule `<= 4 KB`):

```markdown
## Layer 1 Baseline
- **Budget**: Entry `<= 2 KB`, rule `<= 4 KB`; Smart Zone `<= min(50% usable, compact_line - margin)`; `/clear` per task.
- **Cache**: Lock `Main-Reasoner` tier/session; new session for small tasks or post-TTL waits (`>= 10-15m`).
- **Scout**: Offload sizable multi-doc/scans & large/spilled outputs to `Read-Scout` (`<subagent>`, `file:line`).
- **Auditor**: Delegate cross-module invariant/lock/state audits to `Deep-Auditor` (`<subagent>`).
- **Routing**: Coupled or `< 5`-file edits in Orchestration `L0` (prefer lower); mutex `Touch Scope` before Orchestration `L1`.
- **Review**: Fresh clean-context Standards+Spec review (`<review-skill>`) after key edits; `Fact-Overrides-ADR`.
- **Hygiene**: No black-box memory in blind reviews; Git rule SoT; bounded CLI > MCP; verify external outputs read-only.
- **Profile**: Bind slots via Calibration Profile (`<path|pending>`); recalibrate via 4 probes on model switch/expiry.
<!-- smartzone-kit: repo=https://github.com/silver-gin/smartzone-kit | ref=v0.1.1 | profile=pending -->
```

</details>

---

## 3-Minute Counter-Intuitive Diagnostic Table (6 Core Findings)

No need to read the whole repo first — match your symptoms to their counter-intuitive root causes:

| Common Intuition & Symptom | Counter-Intuitive Root Cause | Layer 1 Prescription | Deep Dive |
| :--- | :--- | :--- | :--- |
| **1. "Plan on high reasoning, drop to low tier to save money"**<br>Ends up slower and burns ~2x tokens; continuing after rule/MCP edits also stalls | Implicit KV caches often bucket by model & reasoning tier in the prefix (toggling cold-starts and recomputes twice); **updating global rules/skills or hot-reloading MCP tools mid-session also triggers immediate `0%` cold recompute on the next turn** | **Lock one reasoning tier per session**; open a **fresh session** for small tasks, post-TTL waits, or immediately after editing global rules / reloading MCPs in high-context chats | [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) |
| **2. "1M context window — just dump everything in"**<br>Forgets constraints late in chat; coding handoffs still trigger full-file dumps | Nominal window ≠ effective multi-turn `Smart Zone` (`Context Rot` + tail latency); per-agent self-output (thinking + edit payloads) takes `~35%–40%` of net growth; flagship models exhibit lazy delegation & **"edit-target illusion"** on minor-edit support/test files | Enforce static `Waterline` & dynamic `Smart Zone`; keep **at most 1 heavy ticket per agent context**; apply the 3-way read split (direct read for heavy-rewrite core; ranged `grep -n` or `Read-Scout` anchors for narrow-edit large files/tests; parallel `Read-Scout` for pure multi-doc/spilled outputs) | [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) · [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) |
| **3. "Enable platform long-term memory so the AI knows me"**<br>Blind code reviews & research just echo your biases | Empirical studies (`PersistBench`) show even short black-box memory drives high cross-domain leakage and near-certain sycophancy | **Disable black-box memory** in blind review, research, and offload surfaces; keep rules in Git `Source of Truth` and inline 10–30 lines per task | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **4. "Use multi-agent for tiny edits, or resume old chats after long waits"**<br>Small edits slow down; parallel agents collide; resumed chats go slow and off-track | Orchestration overhead outweighs gains on small coupled edits; broadcasting raw code on shared agent boards cross-injects self-output across prefixes; implicit cache `TTL` is probabilistic (`>= 10–15 min` heuristic, not a hard clock wall) | Keep coupled or `< 5`-file edits in **`Orchestration L0`**; require mutually exclusive `Touch Scope`, **1 heavy ticket per worker**, and **Pass-by-Reference** before **`Orchestration L1`**; open a **fresh session** after long waits | [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) |
| **5. "Installing 3 plugins will blow context — add a compression MCP!"**<br>Extra layers add latency and lossy distortion | Lazy-loaded tools with output spilling carry minimal idle tax; the real budget killer is main-session bulk reads and unbounded eager MCP dumps | Prefer lazy-loaded tools & bounded-field **CLIs**; send spilled outputs to read-only subagents; measure bottlenecks before adding layers | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **6. "Follow last quarter's exact model/ADR recipe verbatim"**<br>Rules silently rot after model releases or pricing shifts | Model capability, alias targets, and cache pricing shift quarterly; hardcoded model names and fixed token numbers inevitably decay | Decouple core rules via **3+1 `Role Slots`**, isolate measurements in a hot-swappable `Calibration Profile`, and enforce `Fact-Overrides-ADR` | [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) |

---

## `Orchestration L0 / L1 / L2` & `Verification L0–L3` at a Glance

`smartzone-kit` uses **3 Orchestration Tiers** to decide *how work is routed* (coupling-first — prefer the lower tier when in doubt):

| Orchestration Tier | Meaning & Best Fit | Discipline to Stay Inside `Smart Zone` | Deep Dive |
| :--- | :--- | :--- | :--- |
| **`Orchestration L0`**<br>*(Single-Session Default)* | Default for `< 5`-file or tightly coupled vertical edits/debugging (planning, ADRs, real verification & `git commit` always stay on the local main workbench) | Lock one `Main-Reasoner` tier + spawn read-only `Read-Scout` on demand; **1 heavy coding ticket per clean window** (`/clear` between tickets; no long cross-task monologues before Slice 1) | [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) · [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) |
| **`Orchestration L1`**<br>*(Local Parallel / Multi-Agent)* | Independent batch tasks or cleanly separable module slices (works with `run_workflow`, `/swarm`, Agent Teams, etc.) | Declare mutually exclusive **`Touch Scope`** first; **at most 1 heavy coding ticket per independent worker** (release on completion); enforce **Pass-by-Reference** on shared boards/coordinators (paths & short verdicts only — never broadcast raw source, full diffs, or long logs) | [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) · [multi-agent-primitives.md](recipes/multi-agent-primitives.md) |
| **`Orchestration L2`**<br>*(Optional Async Offload)* | Strictly optional: single documents exceeding your profile's single-turn read limit (e.g., `300K+` on the AGY profile), massive PR diffs, or isolated async batch work using a separate quota pool | Stateless leaf worker (`Overflow-Offload`) only — never offload shared write scopes; verify returned patches/reports **read-only first** locally | [overflow-offload-case.md](recipes/overflow-offload-case.md) |

> **Do Not Confuse the Two Orthogonal Scales (always write explicit prefixes, never bare `L0`–`L3`)**:
> - **`Orchestration L0 / L1 / L2`** describes *how agents are coordinated*;
> - **`Verification L0–L3`** *(Verification Fidelity)* describes *how strongly results are verified*: `Verification L0` (unverified) → `Verification L1` (static checks / lint / mocks) → `Verification L2` (automated tests / contract assertions) → `Verification L3` (end-to-end live execution / primary-source check). More agents never substitute for higher verification fidelity, and failing a target verification level must never silently downgrade and report "done".

---

## Ongoing Maintenance, Calibration, Upgrades & Uninstall

- **Calibrate for Your Own Client / Model (Optional)**: Point your agent at [four-probes-protocol.md](calibration/four-probes-protocol.md) to run 4 minimal reproducible probes (KV cache prefix mutation & probabilistic TTL, lazy delegation & edit-target illusion, runtime alias verification & Scout/Auditor boundary, true usable window), generate a ~20-line local `calibration-profile.md`, and update `profile=` in your stamp.
- **Pull-Based Incremental Upgrades (Zero Background Cron)**: Whenever you want to check for updates, ask your agent to compare your single-line `Provenance Stamp` (`ref=v0.1.1`) against [CHANGELOG.md](CHANGELOG.md), generate an exact incremental diff, and remove deprecated clauses — always gated by your approval.
- **Feed Back Real-World Lessons**: When real runtime facts contradict a rule or ADR (`Fact-Overrides-ADR`), follow Section 3 of [ADOPT.md](ADOPT.md) to draft both a local minimal fix and an anonymized upstream proposal.
- **Clean Uninstall / Revert**: Zero plugins and zero scripts mean uninstalling is just `git revert` (or deleting the 8–12 line block and optional local calibration card).
- **Optional Local Shortcut Convention**: If you like wiring local slash commands or helpers, we suggest the collision-resistant prefix **`sz-*`** (`sz-adopt`, `sz-calibrate`, `sz-audit`, `sz-repomap`) — strictly optional, never created automatically.

---

## Repository Tour (3 Progressive Layers)

### Layer 1: Entry, Adoption Protocol & Governance (Start Here)
- [README.zh-CN.md](README.zh-CN.md) — Simplified Chinese README（简体中文完整版，含全量中文对照）.
- [ADOPT.md](ADOPT.md) — `Agent-Mediated Adoption` 3 hard contracts, 5-step workflow, and 3-gear event-driven `Self-Evolution Gate`.
- [GLOSSARY.md](GLOSSARY.md) — Controlled domain vocabulary (`Waterline` vs. `Smart Zone`, `Orchestration L0/L1/L2` vs. `Verification L0–L3`, etc.).
- [CHANGELOG.md](CHANGELOG.md) — Machine-readable changelog for `Provenance Stamp` pull-based upgrades.
- [LICENSE](LICENSE) — Full `MIT + NO CLAUDE License (MITNC-1.0)` (`LicenseRef-MITNC-1.0`) text.
- **`docs/adr/`** — 3 falsifiable ADRs with mandatory `Assumptions & Revisit Triggers`: [ADR-0001 Pure Markdown & Agent Adoption](docs/adr/0001-pure-markdown-blueprint-and-agent-adoption.md) · [ADR-0002 Role Slots & 4 Probes](docs/adr/0002-role-slots-and-four-probe-calibration.md) · [ADR-0003 Event-Driven Self-Evolution Gate](docs/adr/0003-event-driven-self-evolution-gate.md).

### Layer 2: Core Methodology (`core/` — Read When You Want the "Why")
Every document follows **Counter-Intuitive Root Cause → Hard Invariants → Minimal Example → Revisit Triggers**, with zero hardcoded model names:
1. [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) — Static `Waterline` (entry `<= 2 KB`, rule `<= 4 KB`), dynamic `Smart Zone`, `~35%–40%` per-agent self-output retention & single-heavy-ticket-per-context rule.
2. [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) — KV cache prefix topology, fixed session tier, immediate `0%` prefix-mutation triggers, probabilistic TTL & 3-way `Read-Scout` / `Deep-Auditor` read boundary.
3. [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) — `Orchestration L0` / `Orchestration L1` boundary, mutually exclusive `Touch Scope`, per-worker isolation, shared-board Pass-by-Reference & clean-context dual-axis review.
4. [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) — `Source of Truth` separation, hot-flushing decisions, and `Fact-Overrides-ADR`.
5. [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) — Anti-black-box memory contamination, tool hygiene, and read-only guardrails for untrusted outputs.

### Layer 3: Model-Agnostic Calibration (`calibration/`) & Lightweight Recipes (`recipes/`)
- **Calibration**: [3+1 Role Slots & Formula](calibration/role-slots-and-formula.md) · [4-Probe Protocol](calibration/four-probes-protocol.md) · [Cross-Harness Mapping & No-Subagent Fallback](calibration/harness-mapping.md) · [First Measured Reference Profile (Antigravity × Gemini 4, 2026-12)](calibration/profiles/agy-gemini4-2026-12.md).
- **Lightweight Recipes** (invariants & checklists only — your agent implements natively in your repo's language):
  - [repomap-spec.md](recipes/repomap-spec.md) — Deterministic `REPO_MAP <= 12 KB` layered budget & 4-level graceful degradation.
  - [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) — Static `Waterline`, frontmatter validity & 7-class zero-secret regex checklist.
  - [external-skills-interop.md](recipes/external-skills-interop.md) — Orthogonal coexistence with external Layer 2 skills (TDD, Spec, Code Review, etc.).
  - [multi-agent-primitives.md](recipes/multi-agent-primitives.md) — Coupling-first routing, Wave 0 frozen contracts, clean-room verification & `Verification L0–L3` anti-downgrade ladder.
  - [overflow-offload-case.md](recipes/overflow-offload-case.md) — Strictly optional `Orchestration L2` stateless leaf worker (`Overflow-Offload`) reference architecture.

---

## Deliberate Non-Goals

- **No packaged host plugins**: Prevents cross-client fragmentation and always-on plugin rules taxing non-engineering chats.
- **No resident cross-language scripts**: Zero forced Python/Node runtime dependencies; your agent uses native shell or your project's own language.
- **No vendored third-party skills**: Never copies TDD/Spec/Review skill bodies — only defines clean Layer 1 / Layer 2 coexistence boundaries.
- **No fabricated configs for untested clients**: Antigravity is the default tested client; other clients get honest concept mappings and 4 reproducible probes rather than guesswork.

---

## FAQ

- **Will this overwrite my existing `AGENTS.md` / `CLAUDE.md` or skills?**
  No. `ADOPT.md` enforces `Audit-Before-Edit`: read-only scan → 5-column report + minimal diff → hard stop until you approve. Existing Layer 2 skill bodies are never modified.
- **Can the audit leak my API keys or MCP credentials?**
  `ADOPT.md` forbids reading raw plaintext `env`/`headers`/`args` fields in MCP JSON files (redacted metadata sampling only) and re-verifies with 7 zero-secret regex patterns from [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md).
- **Why does static `Waterline` say `<= 2 KB` / `<= 4 KB` while this README is larger?**
  `Waterline` limits the rule files injected into system prompts on every session. This repo is an on-demand reference blueprint; only the **8–12 line (~1 KB)** baseline lands in your active rules.
- **I don't use Antigravity — can I still try it or contribute a calibration profile?**
  Yes! Other clients are untested for now, so start with `profile=pending` or run the 4 probes in [four-probes-protocol.md](calibration/four-probes-protocol.md). Anonymized real-world calibration PRs for other clients/models are welcome (verify zero personal paths, emails, or secrets against [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) first).

---

## License

This repository is licensed under the **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)** (`SPDX-License-Identifier: LicenseRef-MITNC-1.0`).

- **Classification**: A MIT-derived **source-available** custom license (not OSI Open Source, as Section 2 excludes a specific entity under OSD §5).
- **Permissions & Flow-Down (Section 1)**: Everyone except Excluded Parties (Anthropic, PBC, its Affiliates, agents acting on its behalf, and its crawlers/training/evaluation pipelines) may freely use, copy, modify, distribute, and sell the Work under MIT-style terms; all copies, redistributions, or substantial derivative works must retain [LICENSE](LICENSE) and Section 2.
- **Independent Users (Section 2(c))**: Licensees may not sublicense, transfer, or knowingly provide the Work to Anthropic or its Affiliates. Independent third-party users remain free to use the Work with their own chosen tools for their own non-Anthropic purposes, without granting Anthropic or its Affiliates any right to retain, train on, evaluate on, distill from, or otherwise use the Work.
- See [LICENSE](LICENSE) for the authoritative full text.
