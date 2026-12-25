# Changelog

本文件遵循 Keep a Changelog 与 Semantic Versioning 规范，同时作为 `ADOPT.md` 中 **挡位 3（上游拉取式增量升级）** 的机器可读比对依据。

> **Agent 增量升级读取约定**：读取用户本地 `Provenance Stamp` 中的 `ref` 字段后，仅筛选本文件中高于该版本的所有发布段，逐条核对 `Added`、`Changed`、`Deprecated`、`Removed` 与 `Migration Guide for Agents`，生成最小增量 Diff 并清理旧条款；未经人类确认不得写入。

---

## [0.2.0] - 2026-12-25

基于宿主读/改工具契约演进（精确文本编辑 + 读文件移除行号前缀）与同口径三阶受控压测的反哺升级版，并合并前期安全加固与隔离工作区护栏。本次将 `ADOPT.md` 10 行 Layer 1 基线中的 `Read-Scout` 交付锚点由易腐 `file:line` 升级为 `path+symbol`（`1024 B`，仍严格处于 `<= 2 KB` 入口一半水位内），并引入声明式 `tool_semantics` 契约与全仓统一 `rg -n`。

### Added
- **声明式宿主读/改工具契约 `tool_semantics`（`GLOSSARY.md`、`docs/adr/0002`、`docs/adr/0003`、`calibration/`、`core/02`、`ADOPT.md`）**：
  - 将宿主读文件是否带行号前缀与编辑匹配模式（精确文本匹配 vs 行号区间）收口进 `Calibration Profile` 的 `tool_semantics` 字段，并在 `four-probes-protocol.md` 顶部补充前置 10 秒核验（保持“4 项微探针”命名不变）；
  - 在 `core/02`、`ADR-0002`、`ADR-0003`、`ADOPT.md` 挡位 1 与校准卡 `revisit_triggers` 同步新增“宿主变更读/改工具契约”失效触发器。
- **AGY `2.43.1` 脱敏实测对照与灰度复验（`calibration/profiles/agy-gemini4-2026-12.md`）**：
  - 刷新参考卡至 `Local Workbench 2.43.1`（`last_verified: 2026-12-25`），补录 `tool_semantics` 与三类读取分工实测对照（无行号读工具下强索 `file:line` 诱发 7 轮重读、峰值 `266.1K` / `651s` 与短文档 `-1`～`-3` 行心算偏移；切换新分工后三题总耗时 `1,168s → 873s` `-25.3%`、`~279 KB` 深度审计直读 `路径+符号` 压至 `339s / 208.2K`、显式行号审计单遍 `nl -ba` 峰值 `-37.5%` 且行号 `100%`）；
  - 补录同日灰度 `Neon XHigh` 复验记录（4 轮对称合并 `38` 项并集与 12-18 基线持平、`0` 幻觉，原有两档只读槽位维持不变）。

### Changed
- **三类读取分工与子代理默认 `路径+符号/章节` 交付（`core/02`、`core/03`、`core/05`、`ADOPT.md`、`calibration/`、`recipes/`、`README*`）**：
  - 扩展 `core/02`“双倍读税”定义，纳入“无行号读工具下强索 `file:line` 诱发重读税与心算行号漂移”；明确三类分工：① 编辑流（重改核心直读原文对齐精确文本编辑；配角大文件/大测试局部改先 `rg -n` 再区间读）；② 默认只读子代理（`Read-Scout` 与 `Deep-Auditor` 均默认直读原文返 `路径+符号/章节`，Diff 审查直接复用 unified diff hunk）；③ 显式逐行取证特例（仅需 diff hunk 外精确 `file:line` 且读工具无行号时，首步即用 `nl -ba`/`rg -n` 单遍读取，自动落盘分块读一次，禁先无行号读再重读）；
  - `ADOPT.md` Step 3 10 行标准底线（及 `README.md` / `README.zh-CN.md` 预览样板）将 `Read-Scout` 锚点由 `file:line` 升级为 `path+symbol`（英文模板 `1024 B`，填入完整仓址 `1051 B`；中文等价版 `1143 B`），Step 1 冲突表占位符由 `<文件:行号>` 同步改为 `<文件路径与章节/符号>`；
  - `core/05` 无状态执行端 8 行元指令第 7 条、`core/03` 双轴盲审、`recipes/multi-agent-primitives.md` 洁净室 `verifier`、`recipes/external-skills-interop.md` 外部审查技能共存与 `calibration/role-slots-and-formula.md` 同步切齐至 `路径+符号/章节` 默认口径。
- **全仓检索统一 `rg -n` 替代 `grep -n`（`core/02`、`core/05`、`calibration/four-probes-protocol.md`、`README.md`）**：优先使用天然遵守 `.gitignore` 的 `rg -n` 防止误扫被忽略的备份或构建产物目录（无 `rg` 极简环境再降级）。
- **配方安全加固与多代理工作区护栏（前期 `[Unreleased]` 合并收口）**：
  - `recipes/waterline-audit-checklist.md`：敏感文件名硬护栏放宽为大小写不敏感 `*credential*.json`；零密钥内容正则升级为 8 类（`Bearer` 大小写不敏感、`AWS` 兼容 `ASIA` 临时密钥、`PEM` 兼容无空格私钥头、新增 URL 内嵌凭据，同步 §5 原生 `rg` 自检样例）；公开脱敏红线补充指向本机凭据文件/目录的路径；同步安全闭环强化 `audit` 拒收符号链接/非普通文件、`apply` 强制前置备份（不提供 `--no-backup` 逃生开关）+ 落盘 SHA-256 清单反扫自验 + 写前祖先符号链接/类型冲突检查、`restore` 非删除式回滚与 `pre-restore` 落盘自验；
  - `recipes/repomap-spec.md`：7 级短路过滤链加固 `unsafe_path`（绝对路径/反斜杠/盘符/NUL）、`secret_filename` 大小写不敏感、体积上限改为先按元数据检查再读文件内容，并同步引用 8 类零密钥正则；
  - `recipes/overflow-offload-case.md`：补充单写者状态台账与消费端游标损坏时 fail-closed 停机告警不变量（台账保留 `.corrupt` 现场且禁静默重置或覆盖终态工单；游标禁静默清零导致历史产物重放）；
  - `recipes/multi-agent-primitives.md`：补充隔离工作区（worktree / clone）防“被 `.gitignore` 忽略依赖缺失与复用主仓可编辑环境导致假阳性测试”护栏，明确须在预检/入场阶段离线重建或显式绑定当前工作区源码路径，且销毁前先回传补丁或分支；
  - `calibration/harness-mapping.md`：AGY 宿主的 `调度 L1` 映射细化为“确定性批处理优先 `run_workflow`，确需动态协商时按需 `/swarm`”，并提示按角色指定异构模型防止全员默认继承重模型放大配额消耗；
  - `README.md` / `README.zh-CN.md`：同步零密钥正则 8 类口径、三类读取分工诊断表、10 行底线预览与 `ref=v0.2.0`。

### Deprecated
- 不再建议在 8–12 行基线或常规 `Read-Scout` / `Deep-Auditor` 提示词中无条件要求 `file:line` 或使用不感知 `.gitignore` 的 `grep -n`（改用 `path+symbol` 与 `rg -n`；仅显式逐行取证特例启用首步单遍 `nl -ba`/`rg -n`）。

### Removed
- 无。

### Migration Guide for Agents
- **已有 `v0.1.0` / `v0.1.1` 接入用户**：
  1. 将承载 Layer 1 基线文件中 `Scout` 行（英文 `file:line` → `path+symbol`，中文 `仅回 file:line 文件行号` → `返 路径+符号/章节 摘要`）做单点替换，并将单点 `Provenance Stamp` 的 `ref` 递增至 `ref=v0.2.0`（复核总字节仍满足入口 `<= 2 KB` / 规则 `<= 4 KB`）；
  2. 若用户在按需工程规则或自定义代码审查技能中展开了子代理读取细则，同步三项更新：① 检索由 `grep -n` 统一改为 `rg -n`；② `Read-Scout` 与 `Deep-Auditor` 默认均直读原文返 `路径+符号/章节`（Diff 审查直接引用 unified diff hunk）；③ 仅显式要求 diff hunk 外精确 `file:line` 且宿主读工具无行号时，在子代理提示中写入“首步单遍 `nl -ba`/`rg -n` 读取，溢出落盘分块读一次，禁先无行号读再重读”；
  3. 在本地 `Calibration Profile` 补入 3 行 `tool_semantics` 声明（若直接复用上游 `agy-gemini4-2026-12.md`，刷新至 `2.43.1` / `last_verified: 2026-12-25`；若本地独立标定，先做 10 秒前置核验再补录 `tool_semantics` 与宿主契约变更触发器）。
- **首次接入用户（尚无 `Provenance Stamp`）**：完整执行 `ADOPT.md` 第一至第二节五步流程，落盘 `ref=v0.2.0`。

---

## [0.1.1] - 2026-12-23

基于 2026-12-21–23 匿名 9 组高推理生产多轮会话队列的实测反哺修补版：保持 `ADOPT.md` 10 行 Layer 1 基线样板逐字节不变（零下游基线抖动），聚焦细化自输出前缀累积、双面读取边界、前缀变动 0% 缓存触发、概率型 TTL 与探针 2 实测覆盖。

### Added
- **单代理自输出前缀累积不变量（`core/01`、`core/03`、`recipes/multi-agent-primitives.md`）**：
  - 记录单代理窗口内思考链 + 大编辑载荷（`edit_file`/`write_file`）稳定占据活跃上下文净增量 `~35%–40%`（AGY 参考卡实测 `~36%–40.3%` 及单步跨单预演独白 `23.1K` tokens）；
  - 将“单上下文至多 1 张重型编码单”按调度层级泛化：`调度 L0` 单会话坚持工单间 `/clear` 与迭代编码直落首切片；`调度 L1`（`/swarm`、Agent Teams、`run_workflow` 等）允许顶层多任务并行，但约束单 worker 限载 1 重单且完工释放、共享消息板/协调者严守 Pass-by-Reference（禁广播源码全文、完整 Diff 或长日志，防 N 路自输出交叉污染前缀），并同步至 `recipes/multi-agent-primitives.md`。
- **`Read-Scout` 双面读取边界三分类表（`core/02`）**：
  - 区分“待改目标幻觉（Edit-Target Illusion）”与“双倍读税（Double-Read Tax）”，明确三类分流：重改核心文件主会话直读；局部微调配角大文件与尾部追加大测试**禁全量直读**（先 `grep -n` 局部读或先派 `Read-Scout` 取 `file:line` 锚点）；纯只读多文档/扫仓/超 `spill_threshold` 落盘输出强制并行 `Read-Scout`。
- **前缀变动即刻 `0%` 缓存触发与探针扩展（`core/02`、`calibration/four-probes-protocol.md`、`calibration/profiles/agy-gemini4-2026-12.md`）**：
  - 探针 1 新增“前缀变动即刻失效测试”（改盘全局规则/技能、热重载 MCP 工具、跨通道或长休眠后刷新动态前缀在 `< 5 min` 内即触发 `0%` 全量冷重算），并补充高水位会话改规则/重载 MCP 后立即换新窗纪律；
  - 探针 2 新增“场景 B：多文件编码交接单开局（待改目标幻觉检验）”测试用例，并在 `agy-gemini4-2026-12.md` 补录本地脱敏 9 会话生产队列数据（`last_verified: 2026-12-23`）。

### Changed
- **概率型 TTL 诚实表述（`core/02`、`calibration/four-probes-protocol.md`、`calibration/profiles/agy-gemini4-2026-12.md`）**：结合生产会话既多次出现 `12–19 min` 仍命中、又偶发 `4m 58s` 零改动驱逐的实证，将 `>= 10–15 min` 明确界定为**概率经验线**而非固定硬时钟墙。
- **双语入口整体升级（`README.md`、`README.zh-CN.md`）**：
  - 双语同步新增 **调度层级（`调度 L0 / L1 / L2`）与验证保真度（`验证 L0–L3`）一表看懂** 速查段，更新 3 分钟诊断表与仓库导览以承接 `v0.1.1` 实测要点，并将预览示例与维护升级说明中的 `ref=v0.1.0` 刷新为 `ref=v0.1.1`；
  - `README.zh-CN.md` 全面补齐所有英文标语/术语的中文对照并新增 10 行中文等价底线预览（与 `ADOPT.md` 原版 10 行 `1022 B` 样板逐行对照），`README.md` 保持纯英文并保留顶部唯一 `[简体中文](README.zh-CN.md)` 入口；`ADOPT.md` 10 行基线正文保持逐字节不变（`< 1 KB`）。

### Deprecated
- 无。

### Removed
- 无。

### Migration Guide for Agents
- **已有 `v0.1.0` 接入用户（8–12 行基线零抖动）**：
  1. `ADOPT.md` 10 行 Layer 1 底线正文无破坏性变更，**无需扩写用户入口底线**，仅需将单点 `Provenance Stamp` 的 `ref=v0.1.0` 更新为 `ref=v0.1.1`；
  2. 若用户在按需工程规则中展开了子代理或缓存细则，可按需补入两条轻量约束：① 局部微调的配角大文件与大测试禁全量直读（先 `grep -n` 局部读或派 `Read-Scout`，仅重改核心直读）；② 改全局规则/技能或热重载 MCP 后高水位会话直接换新窗；
  3. 若直接复用上游 `agy-gemini4-2026-12.md` 参考卡，可同步刷新为 `last_verified: 2026-12-23` 与新版 `cache_ttl_handoff_cutoff` 注释；若本地已独立自测校准卡，则保留本机实测日期，仅按需补注概率型 TTL 与前缀变动换窗说明。
- **首次接入用户（尚无 `Provenance Stamp`）**：完整执行 `ADOPT.md` 第一至第二节五步流程，落盘 `ref=v0.1.1`。

---

## [0.1.0] - 2026-12-22

初始公开基线版本：构建纯 Markdown、零插件、零常驻脚本、零搬运第三方 Skill 的 Layer 1 正交方法论与 `Agent-Mediated Adoption` 蓝图。

### Added
- **治理基座与术语体系**：
  - `GLOSSARY.md`：定义 6 个核心新术语（`Role Slot`、`Calibration Profile`、`Calibration Protocol`、`Agent-Mediated Adoption`、`Provenance Stamp`、`Self-Evolution Gate`）及基础受控术语（`Waterline`、`Smart Zone`、`Fact-Overrides-ADR`、`Source of Truth`、`Surface`、`Orchestration Tier vs. Verification Fidelity`、`Touch Scope`）。
  - `docs/adr/0001`–`0003`：3 份带 `Assumptions & Revisit Triggers` 的弹性 ADR，锁定三无交付形态、3+1 角色槽位与 4 项微探针、三挡事件驱动自进化闸门。
- **入口、许可与自主融合协议**：
  - `LICENSE`：采用 `MIT + NO CLAUDE License (MITNC-1.0)`（`LicenseRef-MITNC-1.0`，source-available 自定义许可）。
  - `README.md`：面向首次访问者的 30 秒总览、工具兼容矩阵、3 种快速上手路径（含浅克隆一键融合、免克隆与 10 行底线预览）、3 分钟反直觉诊断表（6 条底层逻辑）、维护/升级/卸载说明、3 层导航、FAQ、协议边界声明与可选 `sz-*` 本地捷径命名约定。
  - `ADOPT.md`：`Audit-Before-Edit`（安全脱敏抽样 + 五栏体检报告）、`Defer-to-User + 8–12 行防懒委派底线`（分场景落点 + P0/P1 分层 Diff）、单点 `Provenance Stamp` 三契约，以及三挡事件驱动 `Self-Evolution Gate` 操作规程。
- **Layer 1 核心方法论（`core/01`–`05`）**：
  - 静态 `Waterline`（入口 `<= 2 KB`、单条规则 `<= 4 KB`）与动态 `Smart Zone` 公式；
  - KV 缓存前缀拓扑、单会话固定档位与只读子代理分片；
  - `调度 L0` / `调度 L1` 边界、`Touch Scope` 互斥与洁净上下文双轴审查；
  - 抗腐化知识治理（`Source of Truth` 分离、热落盘、`Fact-Overrides-ADR`）；
  - 反黑盒记忆污染、工具卫生（惰性加载与 CLI vs 无界 MCP）与不可信产物首轮只读护栏。
- **模型无关校准层（`calibration/`）**：
  - 3+1 `Role Slot` 抽象与 `Smart Zone` 通用公式；
  - 4 项标准微探针协议；
  - AGY / Claude Code / Codex 轻量跨端概念映射表；
  - 首张脱敏实测参考卡 `calibration/profiles/agy-gemini4-2026-12.md`。
- **轻量可移植配方（`recipes/`）**：
  - 确定性 `REPO_MAP <= 12 KB` 分层预算与四级降级规格；
  - 静态 `Waterline`、frontmatter 合法性与零密钥正则审计清单；
  - 外部 Layer 2 工程流技能正交共存指南；
  - 耦合度优先多代理协同原语与洁净室验证阶梯；
  - 可选 `Overflow-Offload` 无状态叶节点卸载参考架构案例。

### Changed
- 无（初始基线）。

### Deprecated
- 无（初始基线）。

### Removed
- 无（初始基线）。

### Migration Guide for Agents
- 首次接入用户（尚无 `Provenance Stamp`）：完整执行 `ADOPT.md` 第一至第二节五步流程，落盘 `ref=v0.1.0`。
