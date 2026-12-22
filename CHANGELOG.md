# Changelog

本文件遵循 Keep a Changelog 与 Semantic Versioning 规范，同时作为 `ADOPT.md` 中 **挡位 3（上游拉取式增量升级）** 的机器可读比对依据。

> **Agent 增量升级读取约定**：读取用户本地 `Provenance Stamp` 中的 `ref` 字段后，仅筛选本文件中高于该版本的所有发布段，逐条核对 `Added`、`Changed`、`Deprecated`、`Removed` 与 `Migration Guide for Agents`，生成最小增量 Diff 并清理旧条款；未经人类确认不得写入。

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
