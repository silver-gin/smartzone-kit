# Recipe: 确定性 `REPO_MAP <= 12 KB` 分层预算规格

> **零常驻脚本说明**：本仓不分发跨语言常驻生成器。请将本规格交给你的编码 Agent，由其按目标仓库主力语言（Python / TypeScript / Go / Rust / Shell）在本地生成轻量脚本，或用原生工具就地输出 `REPO_MAP.md`。

大中型仓库在探索阶段最大的上下文杀手，是主会话或子代理在缺乏全局地图的情况下盲目 `ls`、`find` 与整文件连读。一份严格控制在 **`<= 12 KB`** 内的确定性 `REPO_MAP.md`，能把仓级导航成本压到 ~3K tokens 以内，并配合 `rg` 精准定位符号。

---

## 一、核心预算与常量不变式

| 参数 | 推荐默认值 | 约束语义 |
| :--- | :--- | :--- |
| `REPO_MAP_TARGET_MAX_BYTES` | `12,288 B`（`12 KB`） | 顶层地图体积目标软上限 |
| `code_budget` | `max(1024, max_map_bytes - header_bytes)` | 扣除基线、环境画像、入口、目录摘要与底部提示后的代码索引配额 |
| 常规 / 紧凑符号行预算 | `160` 字符 / `80` 字符 | 单文件符号摘要的最大字符宽，触发截断追加 `, +N more` |
| 目录折叠深度 | 常规目录 `3` 层；`.scratch` 固定 `1` 层 | 超深常规目录折叠为 `a/b/c/**`；`.scratch` 统一折叠为 `.scratch/**` |
| 目录内联阈值 | `<= 20` 文件；预览 `5` 项且总长 `<= 120` 字符 | 防海量杂项文件刷爆目录摘要 |
| 单文件最大扫描体积 | `1024 KB`（最小钳制 `1 KB`） | 超大生成物跳过源码符号解析，仅计入剔除统计 |
| 索引条目上限 | 关键入口 `40`；生产模块 `200`；测试文件 `100` | 控制最坏情况下地图上界 |

---

## 二、7 级短路过滤链与零密钥硬护栏

扫描仓库候选文件时，按以下严格优先级顺序判定（任一命中即剔除或阻断）：

1. **`unsafe_path`**：空路径、绝对路径、含 `../` 路径穿越段、反斜杠 `\` / 盘符或 NUL 字符 → 剔除。
2. **`outside_slice`**：若启用局部切片前缀白名单，未命中白名单 → 剔除。
3. **`secret_filename`（不可被普通 ignore 覆盖的硬护栏）**：**按大小写不敏感**强制排除 [waterline-audit-checklist.md](waterline-audit-checklist.md) 第三节第 1 项定义的全部 **11 类敏感文件名模式**（仅显式豁免 `.env.example` / `.env.template` / `.env.sample`），单一事实源维护，不在此处重复罗列。
4. **仓级 ignore 规则**：尊重 `.gitignore` 或自定义快照忽略文件（支持 `dir/`、带 `/` 路径 glob、文件名 glob）。
5. **媒体与二进制扩展名**：跳过图像/设计、音视频、压缩包/富文档、编译产物/字体、模型权重/数据库/数值阵列等非文本扩展名。
6. **非普通文件与体积上限**：先按元数据（如 `lstat` / git 对象大小）检查体积再读文件内容，跳过符号链接、失效/非普通文件、不可读文件与超 `1024 KB` 文件（防超大单文件打爆内存）。
7. **全文本零密钥正则扫描**（跳过前 `4096 B` 含 `\x00` 的二进制文件）：参照 [waterline-audit-checklist.md](waterline-audit-checklist.md) 中的 8 类密钥正则；支持显式行内豁免注释（如 `pragma: allowlist secret`）；**任一未豁免命中必须令整次打包/快照直接失败阻断（非零退出码）**，绝不静默跳过。

---

## 三、7 层输出结构与折叠规则

全图所有路径、目录桶与统计项必须按**字典序确定性排序**（避免重复生成产生无意义 diff）：

1. **Baseline**：仓库短提交哈希、脏树标记（如存在未提交变更）、纳入文件总数、按剔除原因字典序汇总的跳过计数。
2. **Runtime & Environment Profile**（5–8 行）：自动探测语言版本约束（如 `requires-python`、`.python-version`、`package.json` engines）、外部依赖概况与语法兼容性标记。
3. **Key Entrypoints & Docs**（前 `40` 项）：`README`、`GLOSSARY`、`AGENTS`/`CLAUDE`、包清单、`docs/adr/`、入口源码与技能清单。
4. **Directory Summary**：
   - 按目录桶字典序输出文件数、总 KB 与出现频次最高的 `4` 个扩展名；
   - `.scratch` 一律在深度 `1` 折叠为 `.scratch/**`（统计总数，不展开暂存垃圾）；
   - 常规目录超过深度 `3` 折叠为 `/**`，统计折叠子目录数与总体积。
5. **Code Module & Symbol Index**（生产源码，上限 `200` 文件）：
   - 按**源码定义顺序**提取公开符号（不做主观重要度重排）：类保留前 `6` 个公开方法名，顶层保留公开函数/常量/类型及 `main`；主索引每文件上限 `32` 符号（无公开符号时回退展示私有类）；
   - 静态语言或 Python 优先用轻量 AST，JS/TS 等可用导出声明正则（`export [default] [async] class|function|const|let|interface|type|enum`）；
   - 单行至少保留首个符号，后续拼接若超出字符预算即截断并附 `, +N more`，置标志 `any_condensed = true`。
6. **Test Suite Summary**（测试源码，上限 `100` 文件，**计数折叠核心**）：
   - 识别规则：父目录含 `tests` / `__tests__`，或文件名匹配 `test_*` / `*_test.*` / `*.test.*` / `*.spec.*`；
   - **主图严禁平铺测试函数名**：仅输出 `path (N lines, M tests)`（例如 Python AST 统计 `test*` 函数与 `Test*` 类方法，JS/TS 统计 `it(` / `test(` 行数）。*在 2026-12 单仓实测样本中，仅此一项折叠即将测试符号占比超半数的地图从 `37,188 B` 压缩至 `10,962 B`（约 `3.4×`；实际压缩比随仓库测试密度变化）。*
7. **Usage Hint**（固定底部提示，计入 `header_bytes`）：提醒 Agent 先用地图 + `rg` 精准定位，跨模块只读浏览派发 `Read-Scout` 子代理。

---

## 四、四级优雅降级状态机

计算 `code_budget` 后，按以下顺序逐级尝试渲染第 5–6 层，直至整体字节数落在目标上限内：

```text
Level 1 [Compact]          生产符号 160 字符预算 (<=200 文件) + 测试计数摘要 (<=100 文件)
   ↓ 若总字节 > max_map_bytes
Level 2 [Tight]            生产符号收紧至 80 字符预算 + 测试计数摘要
   ↓ 若仍超预算
Level 3 [Minimal]          生产文件仅保留 `path (N lines)` + 测试计数摘要
   ↓ 若仍超预算
Level 4 [Byte-capped Slice] 保留头部开销后，按 70% 配额给生产列表、30% 给测试列表，
                            尾部追加提示 `truncated — see REPO_MAP_SYMBOLS.md`
```

- **伴生完整索引**：只要任意环节触发 `any_condensed = true`（符号截断、测试名折叠或第 4 级切片），在同目录或归档内额外生成一份按需读取的 **`REPO_MAP_SYMBOLS.md`**（存放全量符号与测试名），不占用顶层 `REPO_MAP.md` 预算。
- **确定性快照附加约束**（如同时打包代码归档供离线/卸载分析）：归档头设 `mtime = 0`、文件权限归一为 `0o755` / `0o644`、归档内元信息剔除本机绝对路径，并用“同目录临时文件 + `fsync` + 原子重命名”落盘。

---

## 五、最小输出样例

```markdown
# REPO_MAP (baseline: main@a1b2c3d | files: 64 | skipped: binary=12, over_size=2)
- Runtime: Python 3.11+ | deps: 4 core | env: compatible

## Key Entrypoints & Docs
- README.md | GLOSSARY.md | pyproject.toml | docs/adr/0001-core.md

## Directory Summary
- .scratch/** (9 files, 48 KB)
- src/core/ (18 files, 92 KB; .py:18)
- tests/ (14 files, 61 KB; .py:14)

## Code Module & Symbol Index
- src/core/router.py (214 lines): Router(route, resolve, fallback), build_plan, +2 more
- src/core/budget.py (138 lines): compute_smart_zone, check_waterline

## Test Suite Summary
- tests/test_router.py (186 lines, 14 tests)
- tests/test_budget.py (94 lines, 8 tests)

> Hint: Search symbols with `rg` first; consult `REPO_MAP_SYMBOLS.md` or dispatch `Read-Scout` for multi-file reads.
```
