# smartzone-kit

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)

**让你的 AI 编码 Agent 在长会话与多文件任务中保持清醒、省缓存、不乱改配置。**

纯 Markdown 交付 · 零插件 · 零常驻脚本 · 零搬运第三方 Skill · 先只读体检，经你批准再动文件。

<details>
<summary>English TL;DR (Docs are currently in Simplified Chinese)</summary>

`smartzone-kit` is a pure-Markdown **Layer 1 discipline blueprint** for AI coding agents (Antigravity/AGY, Claude Code, Codex, and other Markdown-rule tools). Instead of installing a plugin or overwriting your `CLAUDE.md` / `AGENTS.md`, your own agent reads [`ADOPT.md`](ADOPT.md), performs a **read-only audit** of your existing setup, presents a 5-column report plus a minimal ~10-line diff, and waits for your explicit approval before editing anything. Licensed under [MITNC-1.0](LICENSE) (`LicenseRef-MITNC-1.0`, source-available; excludes Anthropic while allowing independent third-party users to use their own chosen tools for non-Anthropic purposes under Section 2(c)).

```bash
git clone --depth 1 https://github.com/silver-gin/smartzone-kit.git /tmp/smartzone-kit
```

</details>

---

## 这是什么？30 秒看懂

如果你用 AI 写代码时常遇到这些烦心事：
- 聊着聊着 AI 开始**忘规则、答偏、响应越来越慢**；
- 规划用强模型、改代码切轻量档，结果**反而更慢、Token 消耗翻倍**；
- 明明装了一堆规则，旗舰模型还是**死活不肯派子代理**，把整个主会话塞满大段日志；
- 让 AI 帮你做盲审或技术调研，它总**顺着你之前的偏好附和**；
- 想抄别人的“最佳实践”，却怕**覆盖掉自己辛辛苦苦调好的 `CLAUDE.md` / `AGENTS.md` 或外部技能**。

`smartzone-kit` 只管 **Layer 1（底层运行纪律）**——静态规则水位线、动态有效上下文区间、KV 缓存保护、只读子代理分片、轻量多代理写边界、抗腐化文档纪律与反黑盒记忆污染；**完全不碰你的 Layer 2 业务与工程流程**（TDD、Spec、代码风格、领域规范或第三方 Skill）。

它的接入方式也很特别——**`Agent-Mediated Adoption`（让你的 AI 自己读完、先体检、再出最小 Diff 等你批）**：
1. 你不需要装插件，也不需要跑任何安装脚本；
2. 你的编码 Agent 先**只读扫描**你现有配置，列出“已有 / 重叠 / 冲突 / 缺失 / 超线预警”；
3. 未经你明确点头，**绝不写入或修改任何文件**；批准后通常只新增一段 **8–12 行（约 1 KB）** 的精简底线。

---

## 支持哪些工具与模型？

核心方法论**永不写死模型名或绝对 Token 数**，所有厂商/代际差异都隔离在一张约 20 行的本地 `Calibration Profile`（模型校准卡）中，换模型只需重测替换卡片：

| 工具 / 宿主 | 当前支持状态 | 接入与校准方式 |
| :--- | :--- | :--- |
| **Antigravity (AGY)** | 一手实测支持 | 已附脱敏实测参考卡 [agy-gemini4-2026-12.md](calibration/profiles/agy-gemini4-2026-12.md)，可直接复用或按需重测 |
| **Claude Code** | 概念映射参考 | 见 [跨宿主概念映射](calibration/harness-mapping.md)（对齐 `CLAUDE.md`、`.claude/rules/`、Subagent、`/clear` `/compact`），可用 4 项微探针标定本地卡 |
| **Codex** | 概念映射参考 | 见 [跨宿主概念映射](calibration/harness-mapping.md)（对齐 `AGENTS.md`、目录规则与子任务），同上 |
| **其他 Markdown 规则工具**（如无子代理宿主） | 通用可迁移 | 纯 Markdown 规则可按宿主目录落盘；无子代理宿主内置降级方案（`REPO_MAP` + `rg` + 探索/实现/审查三段切会话，见 [harness-mapping.md](calibration/harness-mapping.md)） |

> **原则与协议边界声明**：
> - 本仓不为未亲测平台编造阈值或私有配置；暂未标定时，Agent 会以 `profile=pending` 自动采用保守通用默认值生效，随时可用 4 项微探针补齐实测卡。
> - 本仓采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**：仅排除 Anthropic, PBC 及其关联方、爬虫与训练/评估流水线；依据协议第 2(c) 条，**独立第三方开发者为其自身非 Anthropic 目的使用自选工具（含 Claude Code）不受限制**，但该使用不授予 Anthropic 保留、训练、评估或蒸馏本作品的任何权利。

---

## 快速上手（3 种方式，推荐方式 A）

### 方式 A：完整安全融合（推荐，2 分钟，最稳妥）

**第 1 步**：浅克隆到临时目录（不污染你的业务仓库，用完即可删除）：

```bash
git clone --depth 1 https://github.com/silver-gin/smartzone-kit.git /tmp/smartzone-kit
```

*(Windows PowerShell 可克隆到 `$env:TEMP\smartzone-kit`，并将下方提示词中的路径相应替换。)*

**第 2 步**：打开你的编码 Agent，直接复制发送下面这段提示词：

> 请阅读 `/tmp/smartzone-kit/ADOPT.md` 及同仓 `CHANGELOG.md` 顶部最新版本（按需查阅同仓 `GLOSSARY.md`、`core/`、`calibration/` 与 `recipes/`），严格遵循 **Audit-Before-Edit** 契约：先派只读子代理审计我现有的 Agent 规则、技能与配置，输出五栏体检报告（已有跳过 / 重叠退让 / 直接冲突 / 缺失新增 / 水位线预警）与 P0/P1 分层最小合并 Diff 草案。**未经我确认，不要写入或修改任何文件。**

**第 3 步**：你会看到什么？
1. **只读体检**：Agent 扫描你的入口文件（`CLAUDE.md` / `AGENTS.md`）、规则目录、技能与 MCP 清单（**严禁全文直读含明文凭据的 JSON**，只做脱敏字段抽样），并实测各规则文件字节数；
2. **唯一审批闸门**：Agent 一次性展示五栏体检报告、P0（核心融合与达标瘦身）/ P1（存量业务规则可选治理）分层 Diff，以及写入前后字节对比，随后**停机等你拍板**（可批复 `仅 P0`、`P0+P1`、指定修改或直接取消）；
3. **落盘与只读复验**：你确认后才写入，并自动按 [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) 复核水位线、零密钥红线与既有技能完整性；
4. **用完即删**：确认无误后直接删除临时目录 `rm -rf /tmp/smartzone-kit`，本地零残留依赖。

### 方式 B：不克隆仓库（仅适合支持直接联网抓取多文件的 Agent）

如果你的 Agent 支持读取 GitHub 网页或 raw 文件，可直接发送：

> 请读取 `https://github.com/silver-gin/smartzone-kit` 中的 `ADOPT.md`、`CHANGELOG.md` 顶部最新版本及 `recipes/waterline-audit-checklist.md`（按需查阅同仓 `GLOSSARY.md`、`calibration/harness-mapping.md` 与 `recipes/external-skills-interop.md`），严格遵循 **Audit-Before-Edit** 契约：先只读审计我现有的 Agent 规则、技能与配置，输出五栏体检报告与 P0/P1 分层最小合并 Diff 草案。**未经我确认，不要写入或修改任何文件。**

*(若你的 Agent 处于离线沙盒或抓取多个交叉引用文件不稳定，请改用方式 A。)*

### 方式 C：30 秒极简预览 / 手动抄走 10 行底线

如果你想先看“接入后到底会往我配置里加什么”，或暂不想跑完整体检，可直接展开查看标准 10 行底线样板（实测约 `1 KB`，详见 [ADOPT.md](ADOPT.md) Step 3）：

<details>
<summary>展开查看：标准 10 行 Layer 1 底线样板（放入口 <code>&lt;= 2 KB</code> 留一半以上余量）</summary>

复制后按你的环境替换 `<subagent>`（宿主原生只读子代理名）、`<review-skill>`（既有审查技能或留空）与 `<path|pending>`，并确认所在入口文件总计 `<= 2 KB`（独立按需规则 `<= 4 KB`）：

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
<!-- smartzone-kit: repo=https://github.com/silver-gin/smartzone-kit | ref=v0.1.0 | profile=pending -->
```

</details>

---

## 3 分钟反直觉诊断表（6 条底层逻辑）

不用先啃完所有文档——如果你的 AI 编码体验在长会话或多文件任务中频繁退化，对照下表直击根因：

| 常见直觉与症状 | 反直觉根因 | Layer 1 处方 | 深入阅读 |
| :--- | :--- | :--- | :--- |
| **1. “规划用高思考档，写代码切低档省钱”**<br>结果越切越慢、Token 反而翻倍 | 隐式缓存常将思考档位编入前缀首位，跨模型/跨档位独立分桶；首次切换必冷启动，往返切换导致新增历史双倍重算 | **单会话锁定固定档位**保 KV 缓存；小任务新开低档会话；大阅读改由只读子代理分片 | [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) |
| **2. “模型有百万窗口，直接塞完多文件再问”**<br>结果后半程遗忘约束，且旗舰模型几乎不自发派子代理 | 标称窗口 ≠ 多轮编码有效区，噪杂轨迹触发 Context Rot 与尾延迟；旗舰模型存在强“懒委派”倾向 | 严守静态 `Waterline` 与动态 `Smart Zone` 通用公式；将强制分片规则落盘为 **8–12 行行为底线** | [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) |
| **3. “打开平台长期记忆，让 AI 越用越懂我”**<br>结果做代码盲审或调研时总顺着我的错觉附和 | 实证研究（PersistBench）表明极短黑盒记忆即可引发高跨领域泄漏与近乎必然的迎合偏差 | 盲审/调研/卸载端**关闭黑盒记忆**；规则单一事实源留 Git，仅按任务动态内联 10–30 行片段 | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **4. “小改也开多代理，或长耗时任务后直接唤醒旧会话”**<br>结果简单修改反而变慢，长等待后回复又慢又偏 | 小任务编排开销高于收益；超 10–15 分钟等待易撞隐式缓存 TTL，原位唤醒重会话触发全量 Cache Miss | `< 5` 文件强耦合留 **`调度 L0`** 单会话；跨文件并行先划互斥 `Touch Scope`；长任务回流**新开洁净会话** | [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) |
| **5. “装 3 个插件就怕爆上下文，或再装压缩 MCP 救场”**<br>结果加层反而增加延迟与信息失真 | 支持惰性加载与大输出落盘的平台闲置扩展税极低；真正吞预算的是主会话连读大文件与无界全量 MCP | 优先惰性加载扩展与字段可控 **CLI**；超落盘阈值大输出交子代理消化；先观测瓶颈再添层 | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **6. “按上季度的最佳配置/ADR 严格照搬”**<br>结果换代模型或改价后规则悄悄失效 | 模型能力、别名映射、缓存计费每季度剧变，写死模型名与 Token 数的静态教条注定腐化 | 核心用 **3+1 `Role Slot`** 解耦，具体映射隔离在可热替换 `Calibration Profile`，遵循 `Fact-Overrides-ADR` | [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) |

---

## 接入之后怎么维护、升级与卸载？

- **换模型 / 标定专属校准卡（按需）**：把 [four-probes-protocol.md](calibration/four-probes-protocol.md) 交给 Agent，执行 4 项轻量微探针（缓存前缀、懒委派、别名与子代理分界、真实窗口），生成一份约 20 行的本地 `calibration-profile.md` 并刷新底线末尾的 `profile=` 字段。
- **拉取上游增量升级（零后台 Cron）**：以后想检查更新时，让 Agent 读取你底线末尾的单行 `Provenance Stamp`（`ref=v0.1.0`），对照本仓 [CHANGELOG.md](CHANGELOG.md) 生成精准增量 Diff 并清理已废弃旧条款，经你确认后落盘。
- **实战踩坑双向反哺**：若在真实项目中遇到违背旧规则的新证据（`Fact-Overrides-ADR`），可按 [ADOPT.md](ADOPT.md) 第三节让 Agent 一次产出本机最小修订 Diff 与脱敏上游建议草案。
- **彻底卸载 / 一键回退**：由于零插件、零常驻脚本，只需 `git revert` 当次融合提交，或删去新增的 8–12 行规则区块（以及可选的本地校准卡），即可 100% 复原。
- **可选本地捷径命名建议**：如你习惯为高频动作建斜杠命令或本地脚本，推荐使用防撞前缀 **`sz-*`**（如 `sz-adopt`、`sz-calibrate`、`sz-audit`、`sz-repomap`）——完全可选，Agent 默认不创建任何捷径文件。

---

## 仓库导览（3 层渐进结构，按需阅读）

### 第一层：入口、融合协议与治理基座（首次上手只需看这里）
- [ADOPT.md](ADOPT.md) — `Agent-Mediated Adoption` 3 条硬契约、五步安全融合规程与三挡事件驱动 `Self-Evolution Gate`。
- [GLOSSARY.md](GLOSSARY.md) — 受控领域术语表（严格区分 `Waterline` vs `Smart Zone`、`调度 L0/L1/L2` vs `验证 L0–L3` 等）。
- [CHANGELOG.md](CHANGELOG.md) — 面向 `Provenance Stamp` 拉取式增量升级的机器可读变更日志。
- [LICENSE](LICENSE) — `MIT + NO CLAUDE License (MITNC-1.0)`（`LicenseRef-MITNC-1.0`）协议原文。
- **`docs/adr/`** — 3 份带可证伪 `Assumptions & Revisit Triggers` 的弹性架构决策记录：[ADR-0001 三无形态与自主融合](docs/adr/0001-pure-markdown-blueprint-and-agent-adoption.md) · [ADR-0002 角色槽位与四探针](docs/adr/0002-role-slots-and-four-probe-calibration.md) · [ADR-0003 三挡事件驱动自进化](docs/adr/0003-event-driven-self-evolution-gate.md)。

### 第二层：Layer 1 核心方法论（`core/`，想弄懂底层原理时读）
每篇均采用“**反直觉根因 → 硬不变式 → 最小样例 → 失效触发器**”四段式结构，永不硬编码模型名或绝对 Token 数：
1. [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) — 静态水位线（入口 `<= 2 KB`、单规则 `<= 4 KB`）与动态有效上下文区间。
2. [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) — KV 缓存拓扑、单会话固定档位与 `Read-Scout` / `Deep-Auditor` 只读分片。
3. [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) — `调度 L0` / `调度 L1` 边界、`Touch Scope` 互斥与洁净上下文双轴盲审。
4. [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) — `Source of Truth` 分离、边讨论边热落盘与 `Fact-Overrides-ADR`。
5. [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) — 反黑盒记忆污染、工具卫生与不可信外部产物首轮只读护栏。

### 第三层：模型无关校准（`calibration/`）与轻量配方（`recipes/`，按需取用）
- **校准层**：[3+1 角色槽位与公式](calibration/role-slots-and-formula.md) · [4 项标准微探针协议](calibration/four-probes-protocol.md) · [跨宿主概念映射与无子代理降级](calibration/harness-mapping.md) · [首张脱敏实测参考卡（AGY × Gemini 4, 2026-12）](calibration/profiles/agy-gemini4-2026-12.md)。
- **轻量配方**（只给不变式与检查清单，由你的 Agent 按仓库语言现场落地，不塞跨语言脚本）：
  - [repomap-spec.md](recipes/repomap-spec.md) — 确定性 `REPO_MAP <= 12 KB` 分层预算与四级降级规格（适合中大型代码仓）。
  - [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) — 静态水位线、Frontmatter 与 7 类零密钥正则检查清单。
  - [external-skills-interop.md](recipes/external-skills-interop.md) — 与既有 Layer 2 外部工程技能（TDD / Spec / Code Review 等）正交共存指南。
  - [multi-agent-primitives.md](recipes/multi-agent-primitives.md) — 耦合度优先路由、W0 冻结契约、洁净室验证与 `验证 L0–L3` 防降级阶梯。
  - [overflow-offload-case.md](recipes/overflow-offload-case.md) — 严格可选的 `调度 L2` 无状态叶节点卸载（`Overflow-Offload`）参考架构。

---

## 刻意不做什么（范围红线）

- **不打包宿主 Plugin**：避免跨宿主分裂以及插件默认 always-on 规则抢占非工程会话预算。
- **不维护常驻跨语言脚本**：不强塞外部 Python/Node 依赖，由你的 Agent 用原生 shell 或按目标仓库语言生成轻量工具。
- **不搬运第三方 Skill**：不复制 TDD、Spec、Code Review 等 Layer 2 技能正文，只讲清分层接口与共存原则。
- **不为未亲测平台编造配置**：提供跨端概念映射与 4 项自测微探针，实测卡仅收录真实脱敏测量数据。

---

## 新手常见问题（FAQ）

- **会覆盖我现有的 `CLAUDE.md` / `AGENTS.md` 或第三方技能吗？**
  不会。`ADOPT.md` 的硬契约要求先只读体检再输出五栏报告和最小 Diff，**未经你明确批准严禁写盘**；既有 Layer 2 工程技能正文保持原样不动，仅按需在底线中建立引用衔接。
- **让 Agent 扫描配置时，会泄露我的 API Key 或 MCP 凭据吗？**
  `ADOPT.md` 强制要求脱敏元数据抽样：检查 `mcp_config.json` 等文件时严禁全文直读明文 `env`/`headers`/`args`，仅提取 server 名称与传输类型，并在写入前后用 [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) 跑 7 类零密钥正则复验。
- **为什么说静态规则要控制在 `<= 2 KB` / `<= 4 KB`，而本仓 README 本身不止 2 KB？**
  静态 `Waterline` 约束的是**每次对话会注入系统提示词的入口或规则文件**。本仓库文档是按需查阅的参考蓝图，融合后真正落进你配置的底线正文只有 **8–12 行（约 1 KB）**。
- **我的编码工具不支持子代理怎么办？**
  依然可用。[harness-mapping.md](calibration/harness-mapping.md) 提供了无子代理宿主降级方案：通过 `REPO_MAP <= 12 KB` + `rg` 精准检索，再把探索、实现、审查拆到 3 个独立干净会话，即可保留大部分上下文红利。
- **如何反馈问题或贡献其他工具/模型的实测校准卡？**
  欢迎按 [four-probes-protocol.md](calibration/four-probes-protocol.md) 完成脱敏实测后提交 Issue / PR；提交前请对照 [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) 确认不含个人路径、账号邮箱、私有项目名或任何密钥。

---

## License（许可协议）

本仓库采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（`SPDX-License-Identifier: LicenseRef-MITNC-1.0`）。

- **协议性质**：衍生自 MIT 的 **source-available（源代码可用）** 自定义许可（因排斥特定主体不符合 OSI Open Source 定义）。
- **允许范围**：除被排除方（Anthropic, PBC 及其关联方、代表人员、爬虫与训练/评估流水线）外，任何个人或组织均可按 MIT 风格自由使用、复制、修改、分发及商用；**所有副本、再分发或实质性衍生作品须保留 [LICENSE](LICENSE) 声明与第 2 条排除条款**（第 1 条 Notice & Flow-Down）。
- **独立用户与工具边界（第 2(c) 条）**：禁止向 Anthropic 及其关联方再许可、转让或主动提供本作品；独立第三方开发者为自身非 Anthropic 目的使用自选工具不受第 2 条限制，但该使用不授予 Anthropic 保留、训练、评估或蒸馏本作品的任何权利。
- 完整条款以根目录 [LICENSE](LICENSE) 原文为准。
