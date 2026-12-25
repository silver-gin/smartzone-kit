# smartzone-kit

[English](README.md) | **简体中文**

[![许可协议: MITNC-1.0](https://img.shields.io/badge/%E8%AE%B8%E5%8F%AF%E5%8D%8F%E8%AE%AE-MITNC--1.0-red.svg)](LICENSE)

**让你的 AI 编码 Agent（智能体）在长会话与多文件任务中保持清醒、省缓存、不乱改配置。**

纯 Markdown 文档交付 · 零插件 · 零常驻脚本 · 零搬运第三方 Skill（技能） · 先只读体检，经你批准再动文件。

> **默认客户端与实测范围说明**：
> - **默认客户端为 Antigravity（简称 AGY）**：本仓目前**仅在 Antigravity 上完成了真实一手实测**，并附脱敏实测校准卡（[agy-gemini4-2026-12.md](calibration/profiles/agy-gemini4-2026-12.md)）。
> - **其他客户端（Claude Code、Codex、Cursor 等）暂时未测**：本仓仅提供公开概念映射与 4 项自测微探针协议，**绝不为未实测客户端编造窗口阈值或私有配置**；欢迎完成脱敏实测后提交补充。

---

## 这是什么？30 秒看懂

如果你用 AI 写代码时常遇到这些烦心事：
- 聊着聊着 AI 开始**忘规则、答偏、响应越来越慢**；
- 规划用强模型、改代码切轻量档，结果**反而更慢、Token（词元）消耗翻倍**；
- 明明装了一堆规则，旗舰模型还是**死活不肯派子代理**，把整个主会话塞满大段源码与日志；
- 让 AI 帮你做盲审或技术调研，它总**顺着你之前的偏好附和**；
- 想抄别人的“最佳实践”，却怕**覆盖掉自己辛辛苦苦调好的 `AGENTS.md` / `CLAUDE.md`（项目入口指令文件）或外部技能**。

`smartzone-kit` 只管 **Layer 1（第一层：底层运行纪律）**——静态规则 `Waterline`（静态水位线）、动态 `Smart Zone`（有效上下文区间）、KV 缓存（键值前缀缓存）保护、只读子代理分片、轻量多代理写边界、抗腐化文档纪律与反黑盒记忆污染；**完全不碰你的 Layer 2（第二层：业务与工程流程）**（如 TDD 测试驱动开发、Spec 规格文档、代码风格、领域规范或第三方 Skill 技能）。

它的接入方式也很特别——**`Agent-Mediated Adoption`（Agent 自主融合接入：让你的 AI 自己读完、先体检、再出最小改动对比等你批）**：
1. 你不需要装插件，也不需要跑任何安装脚本；
2. 你的编码 Agent 先**只读扫描**你现有配置，列出“已有跳过 / 重叠退让 / 直接冲突 / 缺失新增 / 水位线预警”；
3. 未经你明确点头，**绝不写入或修改任何文件**；批准后通常只新增一段 **8–12 行（约 1 KB）** 的精简底线。

---

## 默认客户端与适配状态（如实说明）

核心方法论**永不写死模型名或绝对 Token（词元）数**，所有厂商/代际差异都隔离在一张约 20 行的本地 `Calibration Profile`（模型校准卡）中，换模型只需重测替换卡片：

| 客户端 / 宿主（Harness） | 当前测试状态 | 接入与校准方式 |
| :--- | :--- | :--- |
| **Antigravity（AGY）** | **默认客户端 · 唯一一手实测** | 已附脱敏实测参考卡 [agy-gemini4-2026-12.md](calibration/profiles/agy-gemini4-2026-12.md)，可直接复用或按需重测 |
| **Claude Code** | **暂未实测**（仅概念映射参考） | 见 [跨宿主概念映射](calibration/harness-mapping.md)（对齐 `CLAUDE.md`、`.claude/rules/`、`Subagent` 子代理、`/clear` 清空会话、`/compact` 压缩上下文），需自行跑 4 项微探针标定 |
| **Codex** | **暂未实测**（仅概念映射参考） | 见 [跨宿主概念映射](calibration/harness-mapping.md)（对齐 `AGENTS.md`、目录规则与子任务），需自行跑 4 项微探针标定 |
| **其他 Markdown 规则客户端**（含无子代理宿主） | **暂未实测**（纯 Markdown 通用可迁移） | 可按宿主规则目录落盘；无子代理宿主内置降级方案（`REPO_MAP` 仓库地图 + `rg` 精准检索 + 探索/实现/审查三段切会话，见 [harness-mapping.md](calibration/harness-mapping.md)） |

> **原则与协议边界声明**：
> - 暂未在非 Antigravity 客户端完成实测时，Agent 会以 `profile=pending`（待标定保守默认态）自动生效，随时可用 4 项微探针补齐本机实测卡。
> - 本仓采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（MIT 衍生、排除 Anthropic 商业与训练用途的源代码可用自定义许可）：仅排除 Anthropic, PBC 及其关联方、爬虫与训练/评估流水线；依据协议第 2(c) 条，**独立第三方开发者为其自身非 Anthropic 目的使用自选工具不受限制**，但该使用不授予 Anthropic 保留、训练、评估或蒸馏本作品的任何权利。

---

## 快速上手（3 种方式，推荐方式 A）

### 方式 A：完整安全融合（推荐，2 分钟，最稳妥）

**第 1 步**：浅克隆到临时目录（不污染你的业务仓库，用完即可删除）：

```bash
git clone --depth 1 https://github.com/silver-gin/smartzone-kit.git /tmp/smartzone-kit
```

*(Windows PowerShell 终端可克隆到 `$env:TEMP\smartzone-kit`，并将下方提示词中的路径相应替换。)*

**第 2 步**：打开你的编码 Agent（默认推荐 Antigravity），直接复制发送下面这段提示词：

> 请阅读 `/tmp/smartzone-kit/ADOPT.md` 及同仓 `CHANGELOG.md` 顶部最新版本（按需查阅同仓 `GLOSSARY.md`、`core/`、`calibration/` 与 `recipes/`），严格遵循 **Audit-Before-Edit（先只读审计、后编辑）** 契约：先派只读子代理审计我现有的 Agent 规则、技能与配置，输出五栏体检报告（已有跳过 / 重叠退让 / 直接冲突 / 缺失新增 / 水位线预警）与 P0（核心必落）/ P1（存量可选清理）分层最小合并 Diff（改动对比）草案。**未经我确认，不要写入或修改任何文件。**

**第 3 步**：你会看到什么？
1. **只读体检**：Agent 扫描你的入口文件（`AGENTS.md` / `CLAUDE.md`）、规则目录、技能与 MCP（模型上下文协议外部工具）清单（**严禁全文直读含明文凭据的 JSON 配置文件**，只做脱敏字段抽样），并实测各规则文件字节数；
2. **唯一审批闸门**：Agent 一次性展示五栏体检报告、P0（核心融合与达标瘦身）/ P1（存量业务规则可选治理）分层 Diff，以及写入前后字节对比，随后**停机等你拍板**（可批复 `仅 P0`、`P0+P1`、指定修改或直接取消）；
3. **落盘与只读复验**：你确认后才写入，并自动按 [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) 复核静态水位线、零密钥红线与既有技能完整性；
4. **用完即删**：确认无误后直接删除临时目录 `rm -rf /tmp/smartzone-kit`，本地零残留依赖。

### 方式 B：不克隆仓库（仅适合支持直接联网抓取多文件的 Agent）

如果你的 Agent 支持读取 GitHub 网页或原始文本文件，可直接发送：

> 请读取 `https://github.com/silver-gin/smartzone-kit` 中的 `ADOPT.md`、`CHANGELOG.md` 顶部最新版本及 `recipes/waterline-audit-checklist.md`（按需查阅同仓 `GLOSSARY.md`、`calibration/harness-mapping.md` 与 `recipes/external-skills-interop.md`），严格遵循 **Audit-Before-Edit（先只读审计、后编辑）** 契约：先只读审计我现有的 Agent 规则、技能与配置，输出五栏体检报告与 P0/P1 分层最小合并 Diff 草案。**未经我确认，不要写入或修改任何文件。**

*(若你的 Agent 处于离线沙盒或抓取多个交叉引用文件不稳定，请改用方式 A。)*

### 方式 C：30 秒极简预览 / 手动抄走 10 行底线

如果你想先看“接入后到底会往我配置里加什么”，或暂不想跑完整体检，可直接展开查看 10 行底线样板（提供**中文等价版**与 **`ADOPT.md` 英文原版**逐行对照，均约 `1 KB`，详见 [ADOPT.md](ADOPT.md) 第 3 步）：

<details>
<summary>展开查看：标准 10 行 Layer 1（第一层）底线样板（中文版 + 英文原版对照，放入口 <code>&lt;= 2 KB</code> 留一半左右余量）</summary>

复制后按你的环境替换 `<只读子代理>` / `<深度子代理>`（宿主原生子代理名）、`<审查技能>`（既有审查技能或留空）与 `<路径|pending>`，并确认所在入口文件总计 `<= 2 KB`（独立按需规则 `<= 4 KB`）：

**中文等价版（以 `ADOPT.md` 第 3 步为上游基准，可直接用于中文项目配置，10 行约 `1.1 KB`，放 `<= 2 KB` 入口留近一半余量）**：
```markdown
## Layer 1 运行底线
- **预算**：入口 `<= 2 KB`、单规则 `<= 4 KB`；有效上下文 `<= min(50%可用, 压缩线-余量)`；工单间 `/clear`。
- **缓存**：单会话锁定主推理 `Main-Reasoner`；小任务或过缓存存活期 `TTL`（`>= 10-15m`）换新窗。
- **侦察**：中大型多文档/扫仓与大落盘交只读侦察 `Read-Scout`（`<只读子代理>`，返 `路径+符号/章节` 摘要）。
- **深审**：跨模块不变量/锁/状态机审计交深度审计 `Deep-Auditor`（`<深度子代理>`）。
- **路由**：强耦合或 `< 5` 文件留 `调度 L0`（存疑取低阶）；升 `调度 L1` 先划互斥写边界 `Touch Scope`。
- **审查**：关键改动后开洁净上下文做规范+需求盲审（`<审查技能>`）；事实高于旧文档。
- **卫生**：盲审禁黑盒记忆；Git 规则唯一事实源；可控命令行 `CLI` 优于 `MCP`；外部产物首轮只读验收。
- **校准**：经校准卡（`<路径|pending>`）绑定槽位；换模或过期按 4 项微探针重校。
<!-- smartzone-kit: repo=https://github.com/silver-gin/smartzone-kit | ref=v0.2.0 | profile=pending -->
```

**英文精简原版（与 `ADOPT.md` 第 3 步同源；原模板占位 `1024 B`，填入完整仓址后 `1051 B`）**：
```markdown
## Layer 1 Baseline
- **Budget**: Entry `<= 2 KB`, rule `<= 4 KB`; Smart Zone `<= min(50% usable, compact_line - margin)`; `/clear` per task.
- **Cache**: Lock `Main-Reasoner` tier/session; new session for small tasks or post-TTL waits (`>= 10-15m`).
- **Scout**: Offload sizable multi-doc/scans & large/spilled outputs to `Read-Scout` (`<subagent>`, `path+symbol`).
- **Auditor**: Delegate cross-module invariant/lock/state audits to `Deep-Auditor` (`<subagent>`).
- **Routing**: Coupled or `< 5`-file edits in Orchestration `L0` (prefer lower); mutex `Touch Scope` before Orchestration `L1`.
- **Review**: Fresh clean-context Standards+Spec review (`<review-skill>`) after key edits; `Fact-Overrides-ADR`.
- **Hygiene**: No black-box memory in blind reviews; Git rule SoT; bounded CLI > MCP; verify external outputs read-only.
- **Profile**: Bind slots via Calibration Profile (`<path|pending>`); recalibrate via 4 probes on model switch/expiry.
<!-- smartzone-kit: repo=https://github.com/silver-gin/smartzone-kit | ref=v0.2.0 | profile=pending -->
```

</details>

---

## 3 分钟反直觉诊断表（6 条底层逻辑）

不用先啃完所有文档——如果你的 AI 编码体验在长会话或多文件任务中频繁退化，对照下表直击根因：

| 常见直觉与症状 | 反直觉根因 | Layer 1（底层运行纪律）处方 | 深入阅读 |
| :--- | :--- | :--- | :--- |
| **1. “规划用高思考档，写代码切低档省钱”**<br>结果越切越慢、Token 反而翻倍；改完规则继续聊也变慢 | 隐式 KV 缓存（键值前缀缓存）常将思考档位编入前缀首位，切档即冷启动并双倍重算；此外**会话中途改全局规则/技能或重载 MCP 工具也会在下一轮即刻触发 `0%` 全量冷重算** | **单会话锁定固定档位**保缓存；小任务、长静置或**高水位改全局规则/重载 MCP 后直接换新窗** | [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) |
| **2. “模型有百万窗口，直接塞完多文件再问”**<br>结果后半程遗忘约束，编码单里还是整文件乱读或反复重读补行号 | 标称窗口 ≠ 多轮编码有效区，噪杂轨迹触发 `Context Rot`（上下文腐化）；单代理自输出（思考链 + 大编辑载荷）占净增长 `~35%–40%`；旗舰模型存在懒委派与“待改目标幻觉”，且在无行号读工具下强索 `file:line` 会诱发多轮重读税或心算偏移 | 严守 `Waterline` 与 `Smart Zone`，坚持**单上下文至多 1 张重型单**；按三类读取分工（重改核心直读原文；局部微调配角/大测试先 `rg -n` 再区间读；`Read-Scout`/`Deep-Auditor` 默认直读返 `路径+符号/章节`，仅显式逐行取证时首步单遍 `nl -ba`/`rg -n`） | [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) · [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) |
| **3. “打开平台长期记忆，让 AI 越用越懂我”**<br>结果做代码盲审或调研时总顺着我的错觉附和 | 实证研究（`PersistBench` 长期记忆基准）表明，极短黑盒记忆即可引发高跨领域泄漏与近乎必然的迎合偏差 | 盲审/调研/卸载端**关闭黑盒记忆**；规则 `Source of Truth`（单一事实源）留 Git，仅按任务动态内联 10–30 行片段 | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **4. “小改也开多代理，或长耗时任务后唤醒旧会话”**<br>结果简单修改反而变慢，多代理互相撞文件，长等待后回复又慢又偏 | 小任务编排开销高于收益；共享消息板广播源码会让多路自输出交叉撑爆窗口；隐式缓存 `TTL` 呈概率衰减（经验线 `>= 10–15 分钟`），原位唤醒易撞 `Cache Miss`（缓存全量失效） | `< 5` 文件强耦合留 **`调度 L0`**；升 **`调度 L1`** 须互斥 `Touch Scope`、单 `worker`（工作代理）限 1 重单且严守 `Pass-by-Reference`（仅传路径与短结论）；长任务回流**新开洁净会话** | [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) |
| **5. “装 3 个插件就怕爆上下文，或再装压缩 MCP 救场”**<br>结果加层反而增加延迟与信息失真 | 支持惰性加载与大输出落盘的平台闲置扩展税极低；真正吞预算的是主会话连读大文件与无界全量 MCP（外部工具协议）输出 | 优先惰性加载扩展与字段可控 **CLI（命令行工具）**；超落盘阈值大输出交只读子代理消化；先观测瓶颈再添层 | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **6. “按上季度的最佳配置 / ADR（架构决策记录）严格照搬”**<br>结果换代模型或改价后规则悄悄失效 | 模型能力、别名映射、缓存计费每季度剧变，写死模型名与 Token 数的静态教条注定腐化 | 核心用 **3+1 `Role Slot`（能力角色槽位）** 解耦，实测隔离在可热替换的 `Calibration Profile`（模型校准卡），遵循 **`Fact-Overrides-ADR`（事实高于旧文档）** | [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) |

---

## 调度层级（`调度 L0 / L1 / L2`）与验证保真度（`验证 L0–L3`）一表看懂

本仓用 **3 挡调度层级** 决定“怎么派活”，核心原则是**耦合度优先、存疑取低阶**：

| 调度层级 | 含义与适用场景 | 守住 `Smart Zone`（有效上下文）的核心纪律 | 深入阅读 |
| :--- | :--- | :--- | :--- |
| **`调度 L0`（单会话默认）** | 默认起点：`< 5` 个文件或强耦合垂直功能/排障（规划、定边界、真测与 `git commit` 代码提交始终留在本地主工作台） | 单会话锁定固定主推理档 + 按需派只读 `Read-Scout`（侦察子代理）；**一张重型编码单一个干净窗口**（工单间 `/clear`，迭代编码直落首个最小切片，禁在第一行代码前打跨单长独白） | [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) · [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) |
| **`调度 L1`（本地并行 / 多代理）** | 可清晰拆分为互不干扰的同构批处理或独立模块切片（支持 `run_workflow` 工作流编排、`/swarm` 蜂群多代理、`Agent Teams` 多代理协作组等形态） | 必须先声明互斥 **`Touch Scope`（写边界范围）**；**每个独立 `worker`（工作代理）至多承接 1 张重型编码单**、完工即释放；共享消息板/协调者严守 **`Pass-by-Reference`（按引用传递：只发路径、短结论与锚点，禁广播源码全文、完整 Diff 或长日志）** | [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) · [multi-agent-primitives.md](recipes/multi-agent-primitives.md) |
| **`调度 L2`（可选异步单向卸载）** | 严格可选：超本地校准卡单轮只读上限的原始巨型文档（如 AGY 参考卡为 `300K+`）、超大 Diff 盲审或需独立外部配额池的隔离批处理 | 仅作无状态叶节点单向派发（`Overflow-Offload` 超载卸载），严禁把共享写边界硬塞云端；回传产物须在本地做**首轮只读验收** | [overflow-offload-case.md](recipes/overflow-offload-case.md) |

> **防混用说明（两套编号严格正交，文内一律带前缀，严禁裸写 `L0`–`L3`）**：
> - **`调度 L0 / L1 / L2`**（`Orchestration Tier`）衡量的是**怎么组织代理派活**；
> - **`验证 L0–L3`**（`Verification Fidelity`，验证保真度）衡量的是**结果测得多真**：`验证 L0`（未验证）→ `验证 L1`（静态检查 / Lint 规范检查 / 模拟桩）→ `验证 L2`（自动化测试 / 契约断言）→ `验证 L3`（端到端真实运行 / 一手源复核）。派再多层代理也不等于验证过关；目标验证级失败或受阻时，严禁静默降级为低一级并标为完成。

---

## 接入之后怎么维护、升级与卸载？

- **换模型 / 标定专属校准卡（按需）**：把 [four-probes-protocol.md](calibration/four-probes-protocol.md) 交给 Agent，前置核验宿主读/改工具契约（`tool_semantics`）并执行 4 项轻量微探针（缓存前缀与变动失效、懒委派与待改目标幻觉、别名与子代理分界、真实窗口），生成本地 `calibration-profile.md`（校准卡）并刷新底线末尾的 `profile=` 字段。
- **拉取上游增量升级（零后台 `Cron` 定时任务）**：以后想检查更新时，让 Agent 读取你底线末尾的单行 `Provenance Stamp`（溯源戳，如 `ref=v0.2.0`），对照本仓 [CHANGELOG.md](CHANGELOG.md) 生成精准增量 Diff 并清理已废弃旧条款，经你确认后落盘。
- **实战踩坑双向反哺**：若在真实项目中遇到违背旧规则的新证据（`Fact-Overrides-ADR` 事实高于旧文档），可按 [ADOPT.md](ADOPT.md) 第三节让 Agent 一次产出本机最小修订 Diff 与脱敏上游建议草案。
- **彻底卸载 / 一键回退**：由于零插件、零常驻脚本，只需执行 `git revert`（撤销当次融合提交），或删去新增的 8–12 行规则区块（以及可选的本地校准卡），即可 100% 复原。
- **可选本地捷径命名建议**：如你习惯为高频动作建斜杠命令或本地脚本，推荐使用防撞前缀 **`sz-*`**（`sz-adopt` 融合 / `sz-calibrate` 校准 / `sz-audit` 审计 / `sz-repomap` 仓库地图）——完全可选，Agent 默认不创建任何捷径文件。

---

## 仓库导览（3 层渐进结构，按需阅读）

### 第一层：入口、融合协议与治理基座（首次上手只需看这里）
- [README.md](README.md) — 英文主入口版（English README）。
- [ADOPT.md](ADOPT.md) — `Agent-Mediated Adoption`（Agent 自主融合接入）3 条硬契约、五步安全融合规程与三挡事件驱动 `Self-Evolution Gate`（自进化确认闸门）。
- [GLOSSARY.md](GLOSSARY.md) — 受控领域术语表（严格区分 `Waterline` 静态水位线 vs `Smart Zone` 有效上下文区间、`调度 L0/L1/L2` vs `验证 L0–L3` 等）。
- [CHANGELOG.md](CHANGELOG.md) — 面向 `Provenance Stamp`（溯源戳）拉取式增量升级的机器可读变更日志。
- [LICENSE](LICENSE) — `MIT + NO CLAUDE License (MITNC-1.0)`（源代码可用自定义许可）协议原文。
- **`docs/adr/`（架构决策记录）** — 3 份带可证伪 `Assumptions & Revisit Triggers`（成立前提与重审触发器）的弹性决策文档：[ADR-0001 三无形态与自主融合](docs/adr/0001-pure-markdown-blueprint-and-agent-adoption.md) · [ADR-0002 角色槽位与四探针](docs/adr/0002-role-slots-and-four-probe-calibration.md) · [ADR-0003 三挡事件驱动自进化](docs/adr/0003-event-driven-self-evolution-gate.md)。

### 第二层：Layer 1 核心方法论（`core/`，想弄懂底层原理时读）
每篇均采用“**反直觉根因 → 硬不变式 → 最小样例 → 失效触发器**”四段式结构，永不硬编码模型名或绝对 Token 数：
1. [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) — 静态水位线（入口 `<= 2 KB`、单规则 `<= 4 KB`）、动态有效上下文区间、单代理 `~35%–40%` 自输出累积与单上下文一重单红线。
2. [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) — KV 缓存（键值前缀缓存）拓扑、单会话固定档位、前缀变动即刻 `0%` 冷重算、概率型 TTL（缓存存活期）与三类读取分工（`rg -n`、子代理默认 `路径+符号/章节`、显式逐行单遍特例）。
3. [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) — `调度 L0` / `调度 L1` 边界、`Touch Scope`（写边界范围）互斥、单 worker 限载、共享通道 `Pass-by-Reference`（按引用传递）与洁净上下文双轴盲审。
4. [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) — `Source of Truth`（单一事实源）分离、边讨论边热落盘与 `Fact-Overrides-ADR`（事实高于旧文档）。
5. [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) — 反黑盒记忆污染、工具卫生与不可信外部产物首轮只读护栏。

### 第三层：模型无关校准（`calibration/`）与轻量配方（`recipes/`，按需取用）
- **校准层**：[3+1 角色槽位与公式](calibration/role-slots-and-formula.md) · [4 项标准微探针协议](calibration/four-probes-protocol.md) · [跨宿主概念映射与无子代理降级](calibration/harness-mapping.md) · [首张脱敏实测参考卡（Antigravity × Gemini 4, 2026-12）](calibration/profiles/agy-gemini4-2026-12.md)。
- **轻量配方**（只给不变式与检查清单，由你的 Agent 按仓库语言现场落地，不塞跨语言脚本）：
  - [repomap-spec.md](recipes/repomap-spec.md) — 确定性 `REPO_MAP`（仓库结构地图，`<= 12 KB`）分层预算与四级降级规格（适合中大型代码仓）。
  - [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) — 静态水位线、`Frontmatter`（规则文件头元信息）与 8 类零密钥正则检查清单。
  - [external-skills-interop.md](recipes/external-skills-interop.md) — 与既有 Layer 2 外部工程技能（TDD 测试驱动 / Spec 规格 / Code Review 代码审查等）正交共存指南。
  - [multi-agent-primitives.md](recipes/multi-agent-primitives.md) — 耦合度优先路由、`W0` 冻结契约（第 0 波先锁公共接口）、洁净室验证与 `验证 L0–L3` 防降级阶梯。
  - [overflow-offload-case.md](recipes/overflow-offload-case.md) — 严格可选的 `调度 L2` 无状态叶节点卸载（`Overflow-Offload` 超载卸载）参考架构。

---

## 刻意不做什么（范围红线）

- **不打包宿主 `Plugin`（插件）**：避免跨宿主分裂以及插件默认 `always-on`（常驻全局加载）规则抢占非工程会话预算。
- **不维护常驻跨语言脚本**：不强塞外部 Python/Node 运行时依赖，由你的 Agent 用原生 `shell`（终端命令）或按目标仓库语言现场生成轻量工具。
- **不搬运第三方 `Skill`（技能）**：不复制 TDD、Spec、Code Review 等 Layer 2 技能正文，只讲清分层接口与共存原则。
- **不为未亲测客户端编造配置**：默认客户端为 Antigravity（唯一一手实测），其余客户端仅给概念映射与 4 项自测微探针，不编造阈值。

---

## 新手常见问题（FAQ）

- **会覆盖我现有的 `AGENTS.md` / `CLAUDE.md` 或第三方技能吗？**
  不会。`ADOPT.md` 的硬契约要求先只读体检再输出五栏报告和最小 Diff，**未经你明确批准严禁写盘**；既有 Layer 2 工程技能正文保持原样不动，仅按需在底线中建立引用衔接。
- **让 Agent 扫描配置时，会泄露我的 `API Key`（接口密钥）或 MCP（外部工具）凭据吗？**
  `ADOPT.md` 强制要求脱敏元数据抽样：检查 `mcp_config.json` 等文件时严禁全文直读明文 `env`（环境变量）/`headers`（请求头）/`args`（启动参数），仅提取服务名称与传输类型，并在写入前后用 [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) 跑 8 类零密钥正则复验。
- **为什么说静态规则要控制在 `<= 2 KB` / `<= 4 KB`，而本仓 README 本身不止 2 KB？**
  静态 `Waterline`（水位线）约束的是**每次对话都会注入系统提示词的入口或规则文件**。本仓库文档是按需查阅的参考蓝图，融合后真正落进你配置的底线正文只有 **8–12 行（约 1 KB）**。
- **我用的不是 Antigravity，也能试用或贡献校准卡吗？**
  可以。目前其他客户端暂未实测，你可以先以 `profile=pending`（待标定保守默认值）试用，或按 [four-probes-protocol.md](calibration/four-probes-protocol.md) 跑 4 项微探针标定本机卡；也欢迎在对照 [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) 脱敏后提交 `Issue / PR`（议题 / 拉取请求）补充其他客户端的实测校准卡。

---

## License（许可协议）

本仓库采用 **[MIT + NO CLAUDE License (MITNC-1.0)](LICENSE)**（标准标识 `SPDX-License-Identifier: LicenseRef-MITNC-1.0`）。

- **协议性质**：衍生自 MIT 的 **`source-available`（源代码可用）** 自定义许可（因排斥特定商业主体，不属于 `OSI Open Source` 开放源代码促进会定义的开源协议）。
- **允许范围与流转条款**：除被排除方（Anthropic, PBC 及其关联方、代表人员、爬虫与训练/评估流水线）外，任何个人或组织均可按 MIT 风格自由使用、复制、修改、分发及商用；**所有副本、再分发或实质性衍生作品须保留 [LICENSE](LICENSE) 声明与第 2 条排除条款**（第 1 条 `Notice & Flow-Down` 声明保留与下游传递条款）。
- **独立用户与工具边界（第 2(c) 条）**：禁止向 Anthropic 及其关联方再许可、转让或主动提供本作品；独立第三方开发者为自身非 Anthropic 目的使用自选工具不受第 2 条限制，但该使用不授予 Anthropic 保留、训练、评估或蒸馏本作品的任何权利。
- 完整条款以根目录 [LICENSE](LICENSE) 原文为准。
