# Recipe: 静态 Waterline、Frontmatter 与零密钥审计清单

> **零常驻脚本说明**：本清单可直接交给 Agent 用原生 shell 命令执行，或按需由 Agent 在你仓库中生成轻量一次性核验脚本；`ADOPT.md` 的 Step 1（体检）与 Step 5（复验）均以此为准。

---

## 一、静态字节 `Waterline` 检查

### 通用基线软告警项（跨宿主必检）
| 检查对象 | 通用软告警（`WARN`） | 宿主单文件硬顶参考（`FAIL`，按当前宿主调整） | 计量口径 |
| :--- | :--- | :--- | :--- |
| 全局 / 仓根入口规则（`AGENTS.md`、`CLAUDE.md` 等） | `> 2048 B`（超过 `<= 2 KB` 线） | 例：AGY 单文件截断硬顶 `> 24000 B`（2026-12 实测，他端按宿主文档替换） | 单文件磁盘字节数（`wc -c` / `st_size`） |
| 单份按需规则文件（`rules/*.md` 等） | `> 4096 B`（超过 `<= 4 KB` 线） | 例：AGY 单文件截断硬顶 `> 24000 B`（2026-12 实测，他端按宿主文档替换） | 单文件磁盘字节数 |

### 推荐扩展项（按需启用，视宿主机制而定）
- **常驻叠加总预算**：对所有每次对话默认注入的 always-on 入口与全局规则求和，建议控制在 `<= 6 KB–8 KB` 区间内（避免多文件各自达标但叠加超载）。
- **单份按需 Skill 正文精炼度**：虽然按需技能平时仅暴露简短描述，但触发时整份读入主会话，建议单份 `SKILL.md` 保持精炼并将大示例下沉到子目录按需读取。

---

## 二、Frontmatter、命名与配置文件合法性检查

### 通用跨宿主检查项
| 检查类别 | 校验规则 | 严重度 |
| :--- | :--- | :--- |
| **按需规则作用域/触发头** | 若宿主支持 Frontmatter，包含成对 `---` 分隔头、按需作用域/触发字段（例：AGY 推荐 `trigger: model_decision`，他端按各自路径/按需机制校验）与非空 `description` | `WARN` |
| **Skill 元信息（若宿主采用 `SKILL.md` 目录约定）** | 若当前宿主按 `skills/<name>/SKILL.md` 组织技能，则目录须含 `SKILL.md` 及非空 `name`、`description`（非此类目录结构宿主跳过） | 适用时缺失为 `FAIL` |
| **Skill 命名一致性（适用上述约定时）** | `name` 符合 kebab-case（`^[a-z0-9]+(?:-[a-z0-9]+)*$`）且与所在目录名一致 | `WARN` |
| **JSON 与 MCP 配置** | 所有 `.json` 文件可正常解析；MCP 配置若含 `mcpServers`，检查是否存在已弃用的 `/sse` 端点（建议迁移至 Streamable HTTP 或 stdio） | 语法错 `FAIL`；`/sse` 为 `WARN` |
| **交叉引用与术语口径** | 仓库内相对 Markdown 链接全部指向存在文件；静态水位线比较符全仓统一为 `<=` | 断链 `FAIL`；口径漂移 `WARN` |

### 宿主/场景可选扩展项（切勿对无关宿主一刀切套用）
- **便携 Skill 分发包校验**（仅当构建特定跨端便携纯文本 Skill 包时启用，不用于检验本地常规 Skill）：校验包内仅含纯 `.md`、无隐藏文件、`description` 为单行引号字符串且 `<= 1024` 字符，且不含宿主私有内部工具名。

---

## 三、零密钥与公开脱敏正则清单

**硬原则**：不仅扫描 `.json`，而应扫描仓库中**全部非二进制文本文件**，并叠加敏感文件名黑名单。

### 1. 敏感文件名硬护栏（11 类，不可被普通 ignore 绕过）
`.env`、`.env.*`（仅豁免 `.env.example` / `.env.template` / `.env.sample`）、`*.local.json`、`*.pem`、`*.key`、`*.p12`、`*.pfx`、`id_rsa*`、`id_ed25519*`、`credentials*.json`、`*secret*.json`。

### 2. 7 类零密钥内容正则（任一命中即 `FAIL`）
1. **Google API Key**：`AIza[0-9A-Za-z\-_]{35}`
2. **OpenAI / Anthropic 风格 Key**：`\bsk-(?:proj-|ant-)?[0-9A-Za-z\-_]{20,}`
3. **GitHub PAT**：`\b(?:ghp_[0-9A-Za-z]{20,}|github_pat_[0-9A-Za-z_]{20,})`
4. **Slack Token**：`\bxox[baprs]-[0-9A-Za-z\-]{10,}`
5. **Bearer Token**：`Bearer\s+[0-9A-Za-z\-_\.]{20,}`
6. **AWS Access Key ID**：`\bAKIA[0-9A-Z]{16}\b`
7. **PEM 私钥头**：`-----BEGIN [A-Z0-9 ]*PRIVATE KEY-----`

### 3. 公开仓库额外脱敏红线（如面向公开发布）
扫描确认零泄露：① 本机用户绝对路径（如 `/Users/<name>/`、`/home/<name>/`、`C:\Users\`、云盘挂载路径）；② 个人真实邮箱、内部账号或私有工单/仓名；③ 个人领域私密配置或特定私用插件硬绑定。

---

## 四、配置同步安全闭环（`status → audit → diff → apply → restore`）

如果你用单独的 Git 仓库作为声明式配置 `Source of Truth`，再同步到本机运行态配置目录，建议按以下 5 步安全护栏组织同步流（无论用手工命令还是 Agent 生成的轻量脚本）：

1. **`status`（只读盘点）**：对比 `NEW` / `IN_SYNC` / `MODIFIED` 与未纳管文件，显式绕开受保护的运行态目录（认证缓存、数据库、日志等）。
2. **`audit`（静态门禁）**：同时支持检查源端与运行态；提供严格模式（将 `WARN` 升级为阻断），任一 `FAIL` 返回非零退出码。
3. **`diff`（变更预览）**：只读输出 unified diff（二进制仅列字节变化），不修改任何文件。
4. **`apply`（安全落盘）**：
   - **前置强制门禁**：自动先跑源端 `audit`，任一 `FAIL` 立即中止；
   - **先备份再原子写**：先写带逐文件 SHA-256 与符号链接清单的 `pre-apply` 备份，再用“同目录临时文件 + `fsync` + 原子重命名”替换目标；
   - **防误删双保险**：默认不删除运行态未纳管文件（须显式传清理开关），且当源端对应目录为空时默认拒绝自动清空目标目录。
5. **`restore`（可靠回滚）**：先校验备份清单 SHA-256，默认以 `--dry-run` 预演，跳过运行态受保护路径，正式恢复前再落一份 `pre-restore` 备份。

---

## 五、原生 Shell 快速自检样例（零外部依赖）

```bash
# 1. 检查所有入口与规则文件字节数（对照 2048 B / 4096 B 水位线）
find . -maxdepth 3 \( -name "AGENTS.md" -o -name "CLAUDE.md" -o -path "*/rules/*.md" \) -exec wc -c {} +

# 2. 全仓文本零密钥扫描（跳过 .git 与 .scratch）
rg -n -e 'AIza[0-9A-Za-z_-]{35}' \
      -e '\bsk-(proj-|ant-)?[0-9A-Za-z_-]{20,}' \
      -e '\b(ghp_[0-9A-Za-z]{20,}|github_pat_[0-9A-Za-z_]{20,})' \
      -e '\bxox[baprs]-[0-9A-Za-z-]{10,}' \
      -e 'Bearer\s+[0-9A-Za-z_.-]{20,}' \
      -e '\bAKIA[0-9A-Z]{16}\b' \
      -e '-----BEGIN [A-Z0-9 ]*PRIVATE KEY-----' \
      --glob '!.git/**' --glob '!.scratch/**' .
```
