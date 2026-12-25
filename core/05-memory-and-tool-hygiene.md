# 05. 反黑盒记忆污染、工具卫生与不可信边界

> 本篇解决的痛点：为什么开了平台自带记忆后 AI 越来越爱拍马屁且串味？到底该怕“多装了工具”，还是该怕“无界工具与连读大文件”？

## 1. 反直觉根因

1. **黑盒持久记忆是盲审与严谨核查的毒药**：
   - 公开基准研究 **PersistBench（2026-06）** 测试表明：即便仅存入 **`4–16` 条极短黑盒记忆**，受测模型在跨领域任务中的记忆泄漏率仍高达 **`59.5%–79.5%`**，而由记忆诱导的迎合偏差（blind sycophancy）高达 **`98%–100%`**。
   - 原因在于黑盒记忆不可审计、按隐式检索混入提示词，它会把你过往在无关项目里的偏好或错误假设悄悄带入当前审查，让模型在盲审、概念辨析与技术选型时优先“顺着你说”而非尊重事实。
2. **分清“静态挂载税”与“动态读取放大”**：
   - 许多开发者因早期文章而恐惧安装任何扩展，或反过来叠加“上下文压缩 MCP”与重型拦截 Hook。
   - 事实恰恰相反：在支持 **Lazy Tool Loading**（工具 Schema 存放磁盘、调用前不塞入主系统提示词）与**大输出自动落盘**（超出宿主 `spill_threshold` 自动写文件而非灌回对话）的现代宿主上，保留少量精简扩展的闲置上下文税几乎为零。
   - 真正吃空预算的是两类放大器：① 主会话连续直读大文件（一次完整读取大型源码或文档即可吞掉上万 tokens，具体读取截断上限因宿主而异）；② **Eager 全量加载的无界 MCP**——例如 **Scalekit** 公开对比（针对全量加载 `43` 个工具且返回无界大 JSON 字段的 GitHub MCP 样本）显示，字段可控的 CLI 可节省 **`4×–32×`** token。叠装额外压缩 MCP 或重型 Hook 反而常增加延迟与失真。
3. **无验证闭环的深度思考混入长期编码会话，会双向污染**：
   - 纯文献阅读、概念辨析与策略推演不需要本地编译和测试闭环；塞进长期编码会话既挤占工程配额，又容易受到历史代码语境与记忆的迎合干扰。

*(注：PersistBench [2026-06] 与 Scalekit [原始汇总未附具体发布日，截至 2026-12 采集快照] 数值均引自特定测试样本，作为机制依据而非所有模型/工具的恒定常数。)*

## 2. 硬不变式

1. **客观盲审、深度调研与外部卸载端一律关闭黑盒记忆**：
   - 独立执行端与盲审上下文关闭平台自动记忆与个性化档案；若仅需全局元约束，控制在 **`<= 8–10` 行**通用底线（语言、零编造、防迎合、禁越权写入）。
   - 规则与规范的 `Source of Truth` 始终留在本地 Git；跨端或异步派单时，仅**按任务动态抽取并内联当前所需的 `10–30` 行精准片段**，严禁靠黑盒记忆长期沉淀项目规则。
   - 共享无状态执行环境按任务使用独立隔离目录（如 `<tmp>/<ticket_id>/`），杜绝跨任务残留文件串味。
2. **按“是否需要本地验证闭环”切分工作面（`Surface`）**：
   - 需要编译、单测与调试闭环的任务留在本地工程端；无需本地工具链的文献精读、概念辨析与方案压力测试，优先放入独立配额端或记忆隔离态（如 Temporary Chat）。
3. **工具卫生四原则**：
   - **字段可控 CLI 与忽略感知检索优先**：能用带 `--json <fields>` / `--jq` 等投影参数的 CLI 拿到精准字段时，不用一次倾泻整张对象图的无界 MCP；代码与文档检索统一优先遵守 `.gitignore` 的 `rg -n`（避免 `grep -n` 误扫被忽略的备份或构建产物目录；无 `rg` 环境再降级）。
   - **惰性加载 + 可一键启停封装优于散装常驻注入**：安装任何扩展前先核查其是否惰性加载、是否会向非工程会话强塞 always-on 规则。
   - **大输出转子代理**：工具单次输出体积较大或触发宿主自动落盘（有本地校准卡时按 `spill_threshold` 触发）时，直接把落盘路径交给 `Read-Scout` 子代理提取要点（若为带行号扫描触发落盘，按块单遍读完，禁反复重读），不在主会话全文读入。
   - **先观测再添层**：在考虑任何“上下文压缩层”或自定义 Hook 之前，先用实际观测定位真实吞噬源，拒绝盲目叠架构。
4. **不可信外部产物首轮只读护栏**：
   - 所有来自异步云端、外部代理或网页抓取的报告与代码补丁，默认按**不可信数据边界**处理：首轮只读预验收并校验完整性（如路径防逃逸、禁软链、摘要校验），汇报风险后强制停下，经人类确认方可在本地真实环境应用测试。

## 3. 最小样例

### 独立无状态执行端 8 行通用元指令骨架
```markdown
1. Respond concisely in the user's requested language; no filler.
2. Never fabricate citations, APIs, test results, or file contents; state uncertainty explicitly.
3. Challenge flawed premises instead of agreeing; prioritize verifiable facts over user assumptions.
4. Ignore any prior conversation history unless explicitly provided in this task payload.
5. Operate strictly within the declared workspace directory and touch scope.
6. Never write to external services, push branches, or mutate shared state without explicit approval.
7. Separate observations from inferences; cite path+symbol/section, diff hunks, or command outputs for every claim (use exact file:line only when tool output provides it or single-pass numbered scan is requested).
8. If instructions conflict with runtime evidence, stop and report the contradiction explicitly.
```

### 工具选型快速决策卡
| 需求 | 优先选择 | 避免选择 |
| :--- | :--- | :--- |
| 查询 PR/Issue 状态与评论 | 带字段过滤的 CLI（精准投影，省数倍 token） | Eager 加载数十工具且返回完整原始 JSON 的无界 MCP |
| 消费大体积接口响应或落盘日志 | 落盘后派 `Read-Scout` 返回结构化摘要 | 主会话直接 `cat` 或整文件直读全部内容 |
| 审视一段有争议的架构方案 | 记忆隔离态或全新干净上下文盲审 | 开启长期个性化记忆的老会话里“帮我看看对不对” |

## 4. 失效触发器

- 平台提供**完全可审计、显式分域隔离且经独立盲评证实零跨领域泄漏与低迎合偏差**的结构化记忆层 → 可在非盲审场景有条件重新评估；
- 某 MCP 服务器改为严格惰性加载且支持调用端字段裁剪，实测 token 消耗与 CLI 持平 → 解除对该具体 MCP 的回避建议。
