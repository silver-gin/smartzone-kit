# Calibration Profile: AGY（Antigravity）× Gemini 4（2026-12 脱敏实测参考卡）

本卡为 `smartzone-kit` 首张官方带日期参考 `Calibration Profile`，全部一手数据来自 **2026-12-17 至 2026-12-25** 在 **AGY（Antigravity**，参考版本 `Local Workbench 2.40.0–2.43.1` 及 `AGY CLI`；最新工具契约与读取分工实测基于 `2.43.1`）上的脱敏实测与同期公开评测对照。**本卡是一份带时效边界的快照，不是永久真理；模型换代、宿主工具契约变更或计费/缓存策略变更后应整卡重校替换。**

---

## 一、核心声明式映射快照（可直接复用段）

```yaml
profile_id: agy-gemini4-2026-12
harness: AGY (Antigravity Local Workbench 2.43.1 / AGY CLI)
last_verified: 2026-12-25
review_cadence_days: 30
verified_models:
  - gemini-4-neon-xhigh
  - gemini-4-neon-high
  - gemini-helium-tiered-xhigh
  - gemini-helium-tiered-high
role_slots:
  Main-Reasoner: Neon XHigh (单会话锁死；边界清晰小脚本可新开会话用 Neon High；清晰单测/文档可灰度 Helium 盯返工率)
  Read-Scout: pro (映射 gemini-helium-tiered-xhigh；10+ 路极简扇出可临时逃生用 Gemini Helium High)
  Deep-Auditor: inherit (主会话降档时显式传 Gemini Neon XHigh)
  Overflow-Offload: 可选独立无状态云端配额池 (300K+ 原始单文档 / 巨型 Diff / 独立盲审)
subagent_denylist: [flash (旧代 hydrogen-high), flash_lite (3.5-flash-lite), Neon High (只读盲评夹心劣势位，仅禁用于只读子代理)]
window_and_smartzone:
  usable_window: 512K               # AGY 内 Neon 上限（区别于 API 标称 1M）
  auto_compact_line: undisclosed    # 未公开固定值，按公式取 50% 保守封顶
  smart_zone_multi_turn: <= 256K
  single_turn_readonly: 256K-400K   # 单份 300K+ 优先分片或卸载
  spill_threshold: "> 10 KiB"       # MCP/工具大输出落盘即交 Read-Scout
  cache_ttl_handoff_cutoff: ">= 10-15 min"  # 概率经验线（非硬墙，实测 12-19m 仍可命中、~5m 偶发驱逐）；改全局规则/重载 MCP 后高水位直接换新窗
tool_semantics:
  edit_file: exact_text_match           # 精确文本匹配（无需行号）
  read_file: raw_text_no_line_numbers   # 2026-12-25 实测 AGY 2.43.1 配套移除行号前缀，省 token 且缩进 1:1 对齐 edit_file
  reading_contract:
    edit_flow: "重改核心文件直读 read_file 原文（禁绕道 nl -ba 破坏缩进）；配角大文件/大测试局部改先 rg -n 再区间读"
    default_subagent_read: "Read-Scout 与 Deep-Auditor 默认均直读 read_file 原文返「路径+符号/章节」（不索要脆性 file:line）"
    explicit_line_audit: "仅显式要求 diff hunk 外精确 file:line 时，首步即用 nl -ba / rg -n 单遍读（自动落盘分块读一次），禁无行号读后再重读"
revisit_triggers:
  - 试跑 1 周后 Neon XHigh 延迟拖慢或周配额吃紧 -> 评估回调 Neon High
  - 开放跨档共享 KV 缓存，或 pro 别名不再映射 Helium XHigh
  - 2027-01-12 缓存写 1.25x 生效后重估成本，或 Helium 灰度返工率接近 Neon
  - 规则/MCP 变动解耦强前缀哈希，或支持折叠历史思维链/大编辑载荷 -> 放宽前缀换窗或单窗 1 重单约束
  - 宿主变更 read_file/edit_file 契约（如恢复行号前缀或改回行号编辑） -> 重校 tool_semantics 与三类读取分工
```

*(主戳归属参见 [ADOPT.md](../../ADOPT.md) 契约 3，本卡以 `profile_id` 与 `last_verified` 自标识。)*

---

## 二、脱敏实测证据附录（4 项微探针记录）

### 1. 探针 1 · 隐式 KV 缓存三态与长耗时 TTL
- **架构前提**：`Gemini 4` 仅支持隐式缓存，`thinking_level` 位于 4 段前缀第 1 位，跨模型/跨思考档各占独立缓存桶；`2027-01-12` 起 Gemini API 全系缓存写按 **`1.25×`** 计费（Vertex 价表测量时点同系 `Neon` / `Helium` 前身标 `1.25×`，同系轻量档 `Carbon` 标 `N/A`）。
- **首切冷启动（`0%`）**：3 组匿名实测会话（`329.5K`、`244.8K`、`291.4K`）首次切档均 `0%` 命中；AGY CLI 社区议题 `antigravity-cli#1824` / `#2256` 首次切换 100% 归 `0`。
- **热态往返掉缓**：匿名会话 A 间隔 `21s` 回切 `xhigh`，命中率 `99.0% → 63.4%`（掉 `127.7K`）；匿名会话 B 间隔 `12s` 回切，命中率 `99.2% → 73.5%`（掉 `108.9K`）。单会话仅 `2–5` 次切换即多算 `~431K–433K` uncached tokens（测量时点折合 `~$1.23`，`1.25×` 缓存写生效后 `~$1.55`，未计交接计划输出 `14.6K–16.9K` tokens）；每轮尾部固定重算 `~2,050` tokens。
- **久置驱逐与唤醒塌缩**：社区 `AGY CLI` `39,000` 轮大样本显示静置 `5–15m` 命中 `92.1%`，`~2h` 确定性归 `0%`；匿名会话 C 间隔 `79m` / `86m` 连续两次归 `0%`；`exit_plan_mode` 唤醒下匿名会话 D 间隔 `59s` 跌至 `4.2%`；社区 `#2256`（24 会话）显示 Orchestrator 独占全部 uncached 输入 `56.1%`（`2.40.0` 仍复现）。
- **非单调概率 TTL 实证（2026-12-21–23）**：除约 `15.7 min` 真实异步单原位唤醒触发全量 KV Cache Miss 外，9 组生产多轮会话样本中既多次出现静置 **`12–19 min`** 仍稳定命中，也出现零本地改动下 **`4m 58s`** 偶发驱逐；因此将 `>= 10–15 min` 明确标定为**概率经验线**（非硬时钟墙），长等待回流默认改开原项目洁净新会话。
- **前缀变动即刻 `0%` 命中实证（2026-12-21–23）**：会话中途触发前缀变动时，即使间隔在 `< 5 min` 内也会在下一轮入口立即触发全量冷重算——实测落盘修改全局规则/技能描述（间隔 `1m 02s` → `139.6K` 全量 Miss）、热发现/重载 MCP 插件工具（`2m 16s` 与 `4m 05s` → `192.9K` / `246.7K` 全量 Miss）、跨通道唤醒注入（`14s` → `255.4K` 全量 Miss），以及跨越数小时空闲后完成首轮、距该轮结束仅 `2m 25s` 的次轮唤醒因刷新动态系统前缀（伴随约 `+800` tokens 前缀增量）触发 `99.0K` 全量 Miss。结论：高水位会话修改全局规则/技能或重载 MCP 后应立即新开洁净窗口。
- **交互延迟参考**（`Gemini 4 Neon`，截至 `2026-12-18` 公开汇总采集快照，原出处未附样本总量）：Artificial Analysis 含思考首答案均值 `55.49s`；生产流式首 delta `p50 9.50s` / `p95 35.36s`。

### 2. 探针 2 · 懒委派、双面读取边界与高噪退化对照
- **外部跨宿主懒委派对照（截至 `2026-12-18` 公开快照，Vals Harness `Medium` 档，同口径 `Gemini 4 Neon`）**：原厂 AGY（Antigravity）`155` 题中主模型仅自主派发子代理 **`4` 次**，对比 Claude Code **`539` 次**；跨双宿主合计 **`22` 次** vs **`825` 次**——证实必须落盘防懒委派硬底线。
- **本地脱敏 9 会话队列对照（2026-12-21–23，AGY `Neon XHigh`）**：9 组真实多轮生产会话中 `5` 组留在 `<= 256K` `Smart Zone`（`60.5K–219K`），`4` 组越线（`282K–475K`）。落盘 8–12 行底线后，纯只读探索与超 `10 KiB` 落盘输出已稳定翻转为自主派发 `Read-Scout`（`pro`）；但在列出多个目标文件的编码交接单开局中，主模型仍复发“待改目标幻觉”，绕过 `Read-Scout` 将仅做局部微调的配角大模块（如为 `+27/-5` 行改动整文件直读 `2,776` 行）及尾部追加大测试直读进主会话（仅在显式强制审查技能触发时才稳定派生子代理）。相对地，对即将大段重写的核心文件先派 `Read-Scout` 会产生主窗重读的“双倍读税”与约 `2 min` 延迟，由此确立 [02-kv-cache-and-subagent-slicing.md](../../core/02-kv-cache-and-subagent-slicing.md) 的编辑流分界。
- **工具契约变更与三类读取分工对照实测（2026-12-25，AGY `2.43.1` × `Neon XHigh`，同套 3 阶脱敏盲评样本）**：AGY `2.43.1` 将 `edit_file` 设为精确文本匹配并同步移除 `read_file` 行号前缀以省 token、保缩进 1:1 对齐。在此契约下沿旧习惯无差别索要 `file:line` 时，未干预 Task B（`~279 KB`）被迫追加 **`7` 轮** `nl -ba`/脚本重读补行号（单此项耗 `187s`、灌入 `+32.1K` 重复上下文，峰值顶穿 `256K` 至 `266.1K`，总耗时 `651s`），Task A（`~75 KB`）双遍读致峰值翻倍至 `61.3K`，Task C（`33.7 KB`）纯心算行号致全局 `-1`～`-3` 行偏移且输出 `+35.6%`（`160s / 26.5K`）。改按新版三类读取分工实测复跑后，三题总耗时由 `1,168s` 降至 **`873s`**（`-25.3%`，反超 12-18 净 `917s`）、总输出由 `135.1K` 降至 **`116.1K`**（`-14.1%`）、全员 `0` 幻觉 `0` 报错：其中 `Read-Scout` / `Deep-Auditor` 默认直读原文返 `路径+符号/章节` 使 Task C 降至 **`118s / 16.7K`**（`35/35`、0 偏移，反超 12-18 `136s / 19.6K`）、Task B 降至 **`339s / 34.9K`**、峰值压至 **`208.2K`**（反超 12-18 净 `391s / 248.2K` 与单遍 `nl -ba` 均值 `448s / 246.5K`，每万 token 缺陷捕获密度全场居首）；显式逐行取证改首步单遍 `nl -ba`/`rg -n` 使 Task A 峰值由 `61.3K` 降至 **`38.3K`**（`-37.5%`）、Task B `nl -ba`（`n=2`）均值 `448s`（`-31.2%`）、行号精度 `100%`。
- **高噪直灌 vs 洁净检索**（同截至 `2026-12-18` 采集快照，原始汇总未单列各榜发布日）：官方 Model Card 洁净 `1M` 检索（MRCR v2）达 **`92%`**（#1）；但 Artificial Analysis 无工具 `GDP.pdf-AA` 上 `Neon xhigh`（`28.0%`）反低于 `high`（`33.4%`，含报错/缺席计 0 效应，区别于带工具 Surge AI 榜 `53.4%`），印证多轮噪杂长轨迹存在显著退化拐点。

### 3. 探针 3 · 运行时别名核验与 12 组受控盲评（2026-12-18）
- **6 组运行时转录直读核验**：`pro → gemini-helium-tiered-xhigh`；`inherit → gemini-4-neon-xhigh`；`flash → gemini-4-hydrogen-tiered-high`（旧代，禁用）；`flash_lite → gemini-3.5-flash-lite`（禁用）。另注：显式显示名在 `invoke_subagent` 生效，但结构化工作流 `run_workflow` 测量时点仅接受上述 4 个抽象词。
- **12 组受控盲评矩阵（4 档 × 3 任务，全员 `0%` 幻觉率）**：

| 盲评任务 | `inherit` (`Neon XHigh`) | `Neon (High)` | `pro` (`Helium XHigh`) | `Gemini Helium (High)` |
| :--- | :--- | :--- | :--- | :--- |
| **Task C**（单份密集规范 `33.7 KB`，`35` 硬约束） | `35/35` (`100%`)，`136s` / `19.6K` out | `35/35` (`100%`) | `35/35` (`100%`) | `35/35` (`100%`)，**`33s` / `7.2K` out**（快 `4.1×`，0 引用误差） |
| **Task A**（`9` 份 `~75 KB` 跨文档一致性，`12` S1 + `15` S2） | S1 **`83.3%`**，`390s` | S1 **`62.5%`**，`292s`（比 `pro` 低 `29.2pp`、慢 `1.9×`、单价高 `2×`） | S1 **`91.7%`**（`11/12`），加权 `75.6%`，**`153s`**（快 `2.5×`） | S1 **`50.0%`**，`99s` |
| **Task B**（`5` 模块 `~279 KB` 跨模块不变量，`13` S1 + `11` S2） | S1 **`100.0%`**（`13/13`），加权 `81.1%`，净 `~391s`（独捕权限异常处理缺陷） | S1 **`76.9%`**（`10/13`），加权 `70.3%`，`262s`（漏 `3/13` S1） | S1 **`50.0%`**，`162s`（漏跨函数静默遗漏与跨循环脏键） | S1 **`38.5%`**，`125s` |

- **收口结论（2026-12-19 确立；2026-12-25 灰度复验维持有效）**：`Neon (High)` 在跨文档被 `pro` 全面支配、在代码深审显著漏检，淘汰出日常路由；日常收口为两档——**`Read-Scout = pro`**、**`Deep-Auditor = inherit`**（低档主会话显式传 `Gemini Neon (XHigh)`）。`2026-12-25` 在同口径 Task B 4 轮对称合并的 `38` 项统一并集上复验灰度 `Neon XHigh`，三轮均值 `32.7/54`（单遍 `nl -ba` 两轮均值 `32.0/54`）与 12-18 基线（`32.0/54`）统计持平且 `0` 幻觉，原有槽位映射保持不变。

### 4. 探针 4 · 真实可用窗口与 `Smart Zone` 标定
- AGY 内 `Neon` 窗口上限实测为 **`512K`**，服务端自动压缩线未公开固定值；代入通用公式取 `50%` 封顶，锁定多轮编码 **`Smart Zone <= 256K`**，单轮低噪只读放宽至 `256K–400K`，单份 `300K+` 原始巨型文档或超大 Diff 优先分片或交可选 `Overflow-Offload`。
- **自输出前缀累积实证（2026-12-21–23，同批 9 组 `Neon XHigh` 生产会话）**：模型自身思考链与 `edit_file`/`write_file` 大载荷留存在后续前缀中，稳定占据活跃上下文净增量的 **`~36%–40%`**（实测 `~37%`、`40.3%`，纯设计会话亦达 `~36%`）；另观测到单步跨单预演思考独白高达 **`23.1K` tokens**，在写出第 1 行测试代码前即将上下文推过 `256K`——直接印证“单代理上下文至多承接 1 张重型编码单、垂直 TDD 禁长预演独白”红线（参见 [01-waterline-and-smartzone.md](../../core/01-waterline-and-smartzone.md) 与 [03-orchestration-l0-l1.md](../../core/03-orchestration-l0-l1.md)）。
