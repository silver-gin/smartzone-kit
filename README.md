# smartzone-kit

面向 AI 编码 Agent 的 **Layer 1 正交方法论与自主融合蓝图**——纯 Markdown 交付，**零插件、零常驻脚本、零搬运第三方 Skill**。

它只解决一件事：在不覆盖你既有工作流、不绑定任何单一平台或模型的前提下，守住 Agent 的静态配置 `Waterline`、动态 `Smart Zone`、KV 缓存命中率、子代理分片纪律、抗腐化知识库与无记忆污染边界。

---

## 一键启动自主融合（复制给你的编码 Agent）

> 请阅读 `<smartzone-kit 本地路径或仓库地址>/ADOPT.md` 及同仓 `CHANGELOG.md` 顶部最新版本（按需查阅同仓 `GLOSSARY.md`、`core/`、`calibration/` 与 `recipes/`），严格遵循 **Audit-Before-Edit** 契约：先派只读子代理审计我现有的 Agent 规则、技能与配置，输出五栏体检报告（已有跳过 / 重叠退让 / 直接冲突 / 缺失新增 / 水位线预警）与 P0/P1 分层最小合并 Diff 草案。**未经我确认，不要写入或修改任何文件。**

---

## 3 分钟反直觉诊断表（6 条底层逻辑）

如果你的 AI 编码体验在长会话或多文件任务中频繁退化，对照下表直击根因：

| 常见直觉与症状 | 反直觉根因 | Layer 1 处方 | 深入阅读 |
| :--- | :--- | :--- | :--- |
| **1. “规划用高思考档，写代码切低档省钱”**<br>结果越切越慢、Token 反而翻倍 | 隐式缓存常将思考档位编入前缀首位，跨模型/跨档位独立分桶；首次切换必冷启动，往返切换导致新增历史双倍重算 | **单会话锁定固定档位**保 KV 缓存；小任务新开低档会话；大阅读改由只读子代理分片 | [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) |
| **2. “模型有百万窗口，直接塞完多文件再问”**<br>结果后半程遗忘约束，且旗舰模型几乎不自发派子代理 | 标称窗口 ≠ 多轮编码有效区，噪杂轨迹触发 Context Rot 与尾延迟；旗舰模型存在强“懒委派”倾向 | 严守 `Waterline` 与 `Smart Zone` 通用公式；将强制分片规则落盘为 **8–12 行行为底线** | [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) |
| **3. “打开平台长期记忆，让 AI 越用越懂我”**<br>结果做代码盲审或调研时总顺着我的错觉附和 | 实证研究（PersistBench）表明极短黑盒记忆即可引发高跨领域泄漏与近乎必然的迎合偏差 | 盲审/调研/卸载端**关闭黑盒记忆**；规则单一事实源留 Git，仅按任务动态内联 10–30 行片段 | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **4. “小改也开多代理，或长耗时任务后直接唤醒旧会话”**<br>结果简单修改反而变慢，长等待后回复又慢又偏 | 小任务编排开销高于收益；超 10–15 分钟等待易撞隐式缓存 TTL，原位唤醒重会话触发全量 Cache Miss | `< 5` 文件强耦合留 **`调度 L0`** 单会话；跨文件并行先划互斥 `Touch Scope`；长任务回流**新开洁净会话** | [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) |
| **5. “装 3 个插件就怕爆上下文，或再装压缩 MCP 救场”**<br>结果加层反而增加延迟与信息失真 | 支持惰性加载与大输出落盘的平台闲置扩展税极低；真正吞预算的是主会话连读大文件与无界全量 MCP | 优先惰性加载扩展与字段可控 **CLI**；超落盘阈值大输出交子代理消化；先观测瓶颈再添层 | [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) |
| **6. “按上季度的最佳配置/ADR 严格照搬”**<br>结果换代模型或改价后规则悄悄失效 | 模型能力、别名映射、缓存计费每季度剧变，写死模型名与 Token 数的静态教条注定腐化 | 核心用 **3+1 `Role Slot`** 解耦，具体映射隔离在可热替换 `Calibration Profile`，遵循 `Fact-Overrides-ADR` | [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) |

---

## 仓库导览（3 层渐进结构）

### 第一层：入口、融合协议与治理基座
- [ADOPT.md](ADOPT.md) — `Agent-Mediated Adoption` 3 条硬契约与三挡 `Self-Evolution Gate` 完整操作规程。
- [GLOSSARY.md](GLOSSARY.md) — 受控领域术语表（`Waterline`、`Smart Zone`、`Role Slot`、`Calibration Profile` 等）。
- [CHANGELOG.md](CHANGELOG.md) — 面向 `Provenance Stamp` 拉取式增量升级的结构化变更日志。
- [docs/adr/](docs/adr/0001-pure-markdown-blueprint-and-agent-adoption.md) — 3 份带 `Assumptions & Revisit Triggers` 的弹性 ADR（[0001](docs/adr/0001-pure-markdown-blueprint-and-agent-adoption.md) · [0002](docs/adr/0002-role-slots-and-four-probe-calibration.md) · [0003](docs/adr/0003-event-driven-self-evolution-gate.md)）。

### 第二层：Layer 1 核心方法论（`core/`）
每篇均采用“**反直觉根因 → 硬不变式 → 最小样例 → 失效触发器**”四段式结构，永不硬编码模型名或绝对 Token 数：
1. [01-waterline-and-smartzone.md](core/01-waterline-and-smartzone.md) — 静态水位线与动态有效上下文区间。
2. [02-kv-cache-and-subagent-slicing.md](core/02-kv-cache-and-subagent-slicing.md) — KV 缓存拓扑、单会话固定档位与只读子代理分片。
3. [03-orchestration-l0-l1.md](core/03-orchestration-l0-l1.md) — 调度 L0 / L1 边界、`Touch Scope` 互斥与洁净上下文双轴审查。
4. [04-anti-rot-knowledge.md](core/04-anti-rot-knowledge.md) — `Source of Truth` 分离、边讨论边热落盘与 `Fact-Overrides-ADR`。
5. [05-memory-and-tool-hygiene.md](core/05-memory-and-tool-hygiene.md) — 反黑盒记忆污染、工具卫生与不可信外部产物护栏。

### 第三层：模型无关校准（`calibration/`）与轻量配方（`recipes/`）
- **校准层**：[角色槽位与公式](calibration/role-slots-and-formula.md) · [4 项标准微探针协议](calibration/four-probes-protocol.md) · [跨宿主概念映射](calibration/harness-mapping.md) · [首张脱敏实测参考卡（AGY [Antigravity] × Gemini 4, 2026-12）](calibration/profiles/agy-gemini4-2026-12.md)。
- **轻量配方**（仅给不变式与清单，由你的 Agent 按仓库语言就地落地）：
  - [repomap-spec.md](recipes/repomap-spec.md) — 确定性 `REPO_MAP <= 12 KB` 分层预算与四级降级规格。
  - [waterline-audit-checklist.md](recipes/waterline-audit-checklist.md) — 静态水位线、frontmatter 与零密钥正则检查清单。
  - [external-skills-interop.md](recipes/external-skills-interop.md) — 与外部 Layer 2 工程技能的正交共存指南。
  - [multi-agent-primitives.md](recipes/multi-agent-primitives.md) — 耦合度优先路由、W0 冻结契约与洁净室验证原语。
  - [overflow-offload-case.md](recipes/overflow-offload-case.md) — 可选 `Overflow-Offload` 无状态叶节点卸载参考架构。

---

## 刻意不做什么（范围红线）

- **不打包宿主 Plugin**：避免跨宿主分裂以及插件默认 always-on 规则抢占非工程会话预算。
- **不维护常驻跨语言脚本**：不强塞外部 Python/Node 依赖，由你的 Agent 用原生 shell 或按目标仓库语言生成轻量工具。
- **不搬运第三方 Skill**：不复制 TDD、Spec、Code Review 等 Layer 2 技能正文，只讲清分层接口与共存原则。
- **不为未亲测平台编造配置**：提供跨端概念映射与 4 项自测微探针，实测卡仅收录真实脱敏测量数据。

> **可选本地捷径命名建议**：如你希望在本地为常用操作建快捷指令，推荐使用防撞前缀 **`sz-*`**（如 `sz-adopt`、`sz-calibrate`、`sz-audit`、`sz-repomap`），完全可选、绝不强制。
