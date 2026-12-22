---
status: accepted
date: 2026-12-22
---

# ADR-0001: 纯 Markdown 蓝图与 Agent-Mediated Adoption（三无原则）

`smartzone-kit` 仅以纯 Markdown 方法论、可证伪规格与融合协议交付，坚持**零打包宿主 Plugin、零常驻跨语言脚本、零搬运第三方 Skill**（三无原则），并通过 `ADOPT.md` 驱动目标用户的 Agent 先只读体检、再经人类确认做最小合并 Diff（`Agent-Mediated Adoption`）。核心原因是 Layer 1 上下文与调度纪律必须正交共存于任意宿主与既有配置之上，避免强制 always-on 规则税、跨语言运行时维护债务以及生态绑定。

## Considered Options

1. **宿主专用 Plugin 打包**：将规则与命令打包为某一编码代理的官方插件（含 `plugin.json` 与内置 rules）。
   - *否决原因*：部分宿主对插件内规则默认全量 always-on 注入，会强占非工程会话的 `Waterline`；且会造成跨宿主（AGY / Claude Code / Codex）双仓或多仓维护分裂。
2. **跨语言 CLI / 脚本脚手架仓库**：内置常驻 Python/Node 脚本执行 `REPO_MAP` 生成与水位线检查。
   - *否决原因*：不同目标仓库语言栈与运行时环境迥异，常驻脚本既增加版本依赖和跨仓维护成本，也削弱了用户仓库的自包含性；而在纯 Markdown 规格（算法不变式 + 检查清单 + 正则）下，用户 Agent 可直接用原生 shell 或按对方语言就地生成轻量脚本。
3. **全家桶式工程流模板（含搬运第三方 Skill）**：连同 TDD、Spec、Code Review 等 Layer 2 工程技能一并打包分发。
   - *否决原因*：与用户既有技能体系强冲突，造成上游同步滞后与版权/出处模糊；违反 Layer 1 正交增强核定位。
4. **纯 Markdown 蓝图 + `Agent-Mediated Adoption`（采纳）**：文档即协议，由目标 Agent 先做 `Audit-Before-Edit` 五栏体检并守住 `Defer-to-User + 8–12 行防懒委派底线 + Provenance Stamp`。

## Consequences

- **正向收益**：零跨平台锁定、零外部依赖安装门槛、零非工程会话常驻税；任何陌生 Agent 只需读文档即可安全融入不同成熟度的既有配置。
- **代价与约束**：首次接入需要 1 次人类确认 Diff 的交互成本；`ADOPT.md` 的措辞必须极其精准、无歧义，且必须落盘 8–12 行行为底线，防止旗舰模型在跨会话后遗忘委派纪律。

## Assumptions & Revisit Triggers

- **成立前提**：主流 AI 编码 Agent 均具备读 Markdown、派发只读子代理审计以及用原生 shell/脚本执行确定性检查的能力；各宿主插件格式与规则加载机制短期内仍不统一。
- **复审触发器**：① 若跨宿主开放统一且支持细粒度按需触发（零非工程会话常驻税）的开放扩展标准，再评估是否提供极薄的可选分发壳；② 若多次“陌生 Agent 融合压力测试”证明纯 Markdown 规格无法在 1–2 轮内稳定生成正确的 `REPO_MAP` 或水位线检查，则评估为单一配方补充零依赖参考片段（仍不引入跨仓强耦合运行时）。
