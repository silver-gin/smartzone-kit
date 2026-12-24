# 跨宿主概念映射表（Harness Mapping）

`smartzone-kit` 的方法论与 3+1 `Role Slot` 完全平台无关。本表提供主流编码 Agent 宿主之间的**概念对齐参考**，帮助不同平台的开发者与 Agent 快速定位等价机制。

> **事实严谨声明**：本仓仅对 **AGY（Antigravity）** 完成了 2026-12 一手实测（详见 [profiles/agy-gemini4-2026-12.md](profiles/agy-gemini4-2026-12.md)）；下表中 **Claude Code** 与 **Codex** 列仅作公开通用概念对齐，**刻意不编造具体窗口上限、私有隐藏别名、缓存衰减时长或未实测参数**。使用对应宿主时，请按 [four-probes-protocol.md](four-probes-protocol.md) 实测生成本机 `Calibration Profile`。

---

## 概念对齐速查表

| `smartzone-kit` 概念 | AGY（Antigravity，已实测示范） | Claude Code（概念对齐参考） | Codex（概念对齐参考） |
| :--- | :--- | :--- | :--- |
| **全局/仓根入口（`<= 2 KB`）** | `AGENTS.md` / 全局用户规则 | 仓根与用户级 `CLAUDE.md` | 仓根与用户级 `AGENTS.md` |
| **按需规则（`<= 4 KB`）** | `rules/*.md`（支持 `trigger: model_decision` 按需触发） | `.claude/rules/` 或按路径/任务作用域加载的规则文件 | 按目录层级的局部 `AGENTS.md` 或显式引用的规则文档 |
| **按需流程技能（Layer 2）** | `skills/<name>/SKILL.md`（高开销项支持 `disable-model-invocation: true`） | 自定义 Skills / Slash Commands（`.claude/commands/` 或 skills 目录） | 技能/自定义指令文档（按宿主当前支持的显式触发机制） |
| **只读子代理（`Read-Scout` / `Deep-Auditor`）** | `invoke_subagent(TypeName="research", Model=...)` 或结构化并行工作流 | Subagent / Task 工具（隔离上下文只读探索与独立审查） | 独立子任务/只读代理进程（若某运行模式不支持子代理，见下方单会话退化策略） |
| **结构化 `调度 L1` 并行/流水线** | 确定性批处理优先 `run_workflow`（`parallel` / `pipeline` + 临时工作区回传补丁）；确需代理间动态协商时按需用 `/swarm`（注意按角色指定异构模型，防全员默认继承重模型放大配额消耗） | 多代理任务编排或受控 worktree 并行切片 | 多工作树 / 并行任务切片（严守 `Touch Scope` 互斥） |
| **会话压缩与重置** | `/compact`、`/clear`、旁路快问 `/btw` | `/compact`、`/clear` | 新建会话或宿主提供的上下文压缩命令 |
| **工具卫生（惰性加载与落盘）** | 惰性加载 MCP Schema + 超落盘阈值自动落盘（2026-12 实测 `> 10 KiB`） | 优先字段可控 CLI 与按需工具；大输出重定向落盘后分片读取 | 优先字段可控 CLI；大输出写临时文件用局部检索消费 |
| **本地 `Calibration Profile`** | 单点独立文件或配置目录中引用的校准卡（不写入插件 always-on 规则） | 仓内或用户配置目录中的独立 Markdown 校准卡（由 `CLAUDE.md` 指向） | 仓内或用户配置目录中的独立 Markdown 校准卡（由 `AGENTS.md` 指向） |

---

## 单会话宿主降级策略（无子代理原语时）

若你当前运行的宿主或受限 CLI 模式暂不支持派生只读子代理，仍可保留 80% 的 `smartzone-kit` 收益：

1. **用 `REPO_MAP` + 精准搜索替代广度读盘**：先按 [recipes/repomap-spec.md](../recipes/repomap-spec.md) 生成 `<= 12 KB` 地图，配合 `rg` 只读命中的极窄行段，杜绝整文件连读。
2. **用“阶段切会话”替代子代理隔离**：把“广度调研/日志分析”放在探索会话 1，将精炼结论落盘为 `.scratch/<task>/findings.md`；再开启干净的实现会话 2 仅读结论文件编码；完工后再开全新干净会话 3 执行双轴审查。
3. **在 `ADOPT.md` 审计报告中明示限制**：Agent 执行融合审计时应如实注明“当前宿主无只读子代理，采用分批只读 + 独立会话隔离”，切勿假装已完成并行隔离。
