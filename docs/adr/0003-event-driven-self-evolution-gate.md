---
status: accepted
date: 2026-12-22
---

# ADR-0003: 三挡事件驱动 Self-Evolution Gate（零后台 Cron）

`smartzone-kit` 融合进用户工作区后的所有后续演进，均遵循事件驱动的三挡 `Self-Evolution Gate`——① 失活哨兵（检测未登记新模型、超复审期、宿主工具契约变更或异常掉缓）、② 实战摩擦双向反哺（触发 `Fact-Overrides-ADR` 时一句话同时起草本机最小修订 Diff 与上游脱敏泛化提案）、③ 上游拉取式增量升级（按 `Provenance Stamp` 比对 `CHANGELOG` 产出增量 Diff 并清理废弃条款）——**严禁后台定时静默修改规则，任何落盘必须经过 `Waterline` 校验与人类一键确认**。

## Considered Options

1. **只管初次接入的静态文档**：融合一次后彻底不管升级与过期检测。
   - *否决原因*：模型每季度换代、`Calibration Profile` 会静默过期，用户在实战中踩到的新坑也无法系统化反哺本机与上游，最终退化为僵化教条。
2. **后台 Cron / 自动 Hook 静默拉取并覆写用户规则**：自动化程度最高。
   - *否决原因*：无审批修改系统提示词属于高风险隐蔽行为，容易静默破坏用户自定义边界、突破静态 `Waterline`，并引入类似黑盒自动记忆的不可观测漂移与迎合污染。
3. **三挡事件驱动 + 人类一键确认闸门（采纳）**：平时零后台开销，仅在真实事件或显式指令触发时由 Agent 备好最小 Diff，人类单步审阅确认。

## Consequences

- **正向收益**：常态零 token/算力空转；规则演化全程透明、可回退、严格守 `Waterline`；本机实战经验与上游蓝图之间形成低摩擦的正向闭环。
- **代价与约束**：用户需要保留 `Provenance Stamp` 与 `Calibration Profile` 中的 `last_verified` / `revisit_triggers` 字段；上游 `CHANGELOG.md` 必须结构化记录新增、变更与废弃条款，否则拉取式增量比对精度会下降。

## Assumptions & Revisit Triggers

- **成立前提**：用户规则仍以本地 Git 托管的轻量 Markdown 文件为单一事实源，且单人/小团队规模下人类单步确认 Diff 的心智负担极低。
- **复审触发器**：① 若用户规模扩展到需要多仓批量合规治理的团队场景，可由下游团队自行在 CI 中接入只读水位线检查（仍不改变蓝图侧“零静默写入”原则）；② 若连续多次上游增量升级因 `Provenance Stamp` 粒度过粗导致误报或漏清旧条款，则升级戳记字段设计并记录新 ADR。
