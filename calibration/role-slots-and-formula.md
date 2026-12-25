# 3+1 Role Slot 抽象与 Smart Zone 通用公式

为了防止核心方法论随模型季度换代而腐化，`smartzone-kit` 将**职责抽象**与**模型绑定**彻底分离：核心规则层只引用以下 3+1 `Role Slot` 与 `Smart Zone` 通用公式，具体模型名称、思考档位与绝对 Token 阈值统一收拢至可热替换的本地 `Calibration Profile`。

---

## 一、3+1 `Role Slot` 职责矩阵

| Role Slot | 是否必需 | 核心职责 | 关键能力要求 | 常见误用反例 |
| :--- | :--- | :--- | :--- | :--- |
| **`Main-Reasoner`** | 必需 | 主会话规划、架构权衡、高返工税编码、最终集成验证与决策收口 | 高指令遵循、强多步推理、单会话内锁定固定档位保 KV 缓存 | 在同一长会话中频繁高/低档切换；亲自直读大批量原始文件或日志 |
| **`Read-Scout`** | 必需 | 只读信息检索、单/多文档与 Spec 提取、跨文档一致性初筛、目录扫描、大日志初筛、超落盘阈值大输出消费、只读预验收 | 零幻觉引用（准确 `路径+符号/章节`；仅显式逐行取证时单遍带行号读取）、跨文档高召回、高性价比与较低延迟 | 把高难度的跨模块并发锁/状态机不变量深审压给它；或拿未经校准的极弱/旧代档位充数 |
| **`Deep-Auditor`** | 必需 | 跨模块代码不变量追踪、状态机与并发锁深审、权限边界异常审计、全新干净上下文双轴代码盲审 | 跨多文件复杂控制流与隐蔽缺陷高召回（S1 不现断崖），可接受较高延迟 | 用于简单单文件检索或海量低复杂度扇出，造成不必要耗时与配额消耗 |
| **`Overflow-Offload`** | 可选 | 超过单轮有效区的巨型文档/超大 Diff 分析、独立隔离的耗时批处理或离线盲审 | 独立配额池或无状态隔离环境、关闭黑盒记忆、产物经不可信本地验收门禁 | 用来卸载 `< 5 min` 短编码单、强依赖本地环境联调任务，或允许其直接 `git commit` / 拍板 ADR |

---

## 二、`Smart Zone` 通用计算公式

厂商标称上下文窗口（Nominal Window）往往远大于宿主内实际可用上限，更远高于多轮 Agent 编码的推理保真拐点。本框架统一使用以下公式标定多轮编码软上限：

$$\text{Smart Zone}_{\text{multi-turn}} = \min\Big(50\% \times \text{UsableWindow},\ \text{AutoCompactLine} - \text{SafetyMargin}\Big)$$

### 变量定义与实测取值原则
1. **`UsableWindow`（宿主内实际可用窗口）**：取“宿主硬窗口上限”与“模型有效窗口”中的较小值，而非模型宣传页最大 API 窗口。
2. **`AutoCompactLine`（自动压缩触发线）**：宿主服务端或客户端触发自动摘要压缩的上下文水位。若平台未公开精确值，通过 [four-probes-protocol.md](four-probes-protocol.md) 探针 4 实测近似值；若仍不可测，保守按 `50% × UsableWindow` 封顶。
3. **`SafetyMargin`（安全余量）**：预留给本轮思维链输出、工具返回与单次修补回旋的缓冲空间（建议不低于 `UsableWindow` 的 `10%–15%`），避免在任务做到一半时被动撞上自动压缩丢失细节。
4. **单轮低噪只读放宽区间**：对于无历史报错噪声的单轮高密度文本综合，可在校准卡中单独标注放宽上限（通常介于 `50%–78% × UsableWindow`），但超限的原始巨型单文档仍应分片或交 `Overflow-Offload`。

---

## 三、本地 `Calibration Profile` 极简声明式结构（~20 行规范）

用户在本地只需维护**单点一份**约 20 行核心映射块的 `Calibration Profile`（默认与规则目录同级，如 `calibration-profile.md`；主戳归属遵循 [ADOPT.md](../ADOPT.md) 契约 3），换代或切宿主时**整卡替换**，不改核心规则：

```yaml
# Local Calibration Profile (Single Source of Model Binding)
profile_id: <harness>-<model-family>-<YYYY-MM>
harness: <e.g. AGY (Antigravity) / Claude Code / Codex>
last_verified: YYYY-MM-DD
review_cadence_days: 30                 # 供失活哨兵判定超期

verified_models: [<list of all verified backend model IDs referenced below>]
role_slots:
  Main-Reasoner: <fixed tier / model>   # 可注明小脚本新会话降档选项（须在 verified_models 内）
  Read-Scout: <subagent alias / model>  # 检索、跨文档、扫仓、日志初筛
  Deep-Auditor: <subagent alias / model> # 跨模块不变量、状态机、锁与盲审
  Overflow-Offload: <optional | none>
subagent_denylist: [<aliases or models banned from subagent routing due to legacy mapping or S1 miss cliff>]

window_and_smartzone:
  usable_window: <measured tokens>
  auto_compact_line: <measured or undisclosed>
  smart_zone_multi_turn: <= <computed tokens>
  single_turn_readonly: <optional range>
  spill_threshold: <e.g. "> 10 KiB" auto-spill trigger for Read-Scout>
  cache_ttl_handoff_cutoff: <e.g. >= 10-15 min open fresh session>

tool_semantics:                         # 宿主读/改工具契约（前置 10 秒核验）
  edit_mode: <exact_text_match | line_range>
  read_line_numbers: <included | omitted>
  default_subagent_anchor: <path+symbol/section (or single-pass nl -ba/rg -n only for explicit line audits)>

revisit_triggers:
  - <trigger 1: e.g. new model release or alias remapping>
  - <trigger 2: e.g. cross-tier KV cache sharing or pricing change>
  - <trigger 3: e.g. weekly latency/quota/rework review or host read/edit contract change>
```

> 参考完整实测范本：[profiles/agy-gemini4-2026-12.md](profiles/agy-gemini4-2026-12.md)。
