# 个人 AI Agent Skills 能力库

统一管理、复用和持续优化跨平台 AI 工作流程。GitHub 保存个人能力资产，本地 Git 仓库是唯一编辑源，CC Switch 管理安装与分发，AI 工具执行任务。

远程仓库：[Alian0905/my-agent-skills](https://github.com/Alian0905/my-agent-skills)，已创建并核实为 **Private**。推送和分发的实际验证情况见 [实施验证](docs/管理体系/03-实施验证.md)。

## 维护链路

```text
本地 Git 仓库 ←→ GitHub 私有仓库
                         ↓ CC Switch 下载与更新
                ~/.cc-switch/skills/<名称>
                         ↓ 同步到已启用应用
                 Codex / ZCode / Antigravity
```

仅在本地 Git 仓库中编辑自建 Skills。CC Switch 管理的是安装副本；把修改直接写进安装目录会被后续更新覆盖，也无法由本仓库追踪。

- AGENTS.md：仓库维护规则，以及适用的项目约束。
- SKILL.md：特定任务的方法和流程。
- references / scripts / assets：有实际需求才增加，分别用于补充知识、稳定操作和输出素材。
- MCP：外部工具及数据访问，不代替 Skills。

## 目录与已有能力

```text
my-agent-skills/
├── README.md
├── AGENTS.md
├── CHANGELOG.md
├── .gitignore
├── skills/
│   ├── java-backend-development/
│   │   └── SKILL.md
│   └── session-handoff/
│       └── SKILL.md
└── docs/
    └── 管理体系/
        ├── 01-接入与日常维护.md
        ├── 02-已有Skills盘点.md
        └── 03-实施验证.md
```

| 分类 | 已实现 Skill | 用途 |
| --- | --- | --- |
| 开发 | [java-backend-development](skills/java-backend-development/SKILL.md) | 遵守项目规范的 Java 后端开发工作流，从现有本地 Skill 原样纳入 |
| AI 管理 | [session-handoff](skills/session-handoff/SKILL.md) | 会话交接、保存进度、跨 AI 继续任务 |

CC Switch 4.0.60 支持递归发现；当前采用扁平 `skills/` 目录是为了简单。不要在仓库根目录放 SKILL.md，也不要把完整 Skill 嵌套到另一个 Skill 中：发现到父级 SKILL.md 后会停止向下扫描。不同分类仍须保持 Skill 目录名称唯一。

## 接入和日常使用

本次核查版本为 **CC Switch 4.0.60**。它支持 GitHub 私有 Skills 仓库，通过独立的仓库访问令牌认证，**不会自动复用 `gh auth login`**。macOS 下令牌存系统钥匙串，不提交凭证。

在 CC Switch 的 Skills 仓库管理中添加 `Alian0905/my-agent-skills`，分支 `main`；先配置 `github.com` 的仓库访问令牌，再刷新发现列表，安装 `session-handoff`，按需启用目标应用。具体操作、权限建议和故障处理见 [接入与日常维护](docs/管理体系/01-接入与日常维护.md)。

| 应用 | 本机安装路径 | 当前 CC Switch 的分发方式 |
| --- | --- | --- |
| Codex | `~/.codex/skills/` | auto 模式优先软链接，失败时复制 |
| ZCode | `~/.zcode/skills/` | auto 模式优先软链接，失败时复制 |
| Antigravity | `~/.gemini/config/skills/` | 当前版本使用文件复制；以同步后的副本为准 |

本机的统一安装目录为 `~/.cc-switch/skills/`，不是本仓库目录。已有路径与源码支持已核实；新 Skill 在各应用中的发现、执行结果只以实施验证记录为准。无需另建兼容软链接或管理脚本，不改变现有存储位置和同步设置。

## 创建与优化 Skill

1. 从真实重复问题出发，先查已有能力，明确职责与触发场景。
2. 使用可用的 `skill-creator`，在本仓库 `skills/<名称>/SKILL.md` 创建源文件。缺少该工具时仍可按 [Agent Skills 标准](https://agentskills.io/specification) 编写。
3. frontmatter 写 `name`、`description`；正文保持简洁，不复制业务项目规范。按需增加补充资源。
4. 验证格式及至少一个实际任务。格式验证不代替执行验证。
5. 检查 Diff、敏感资料及修改范围，更新本清单和必要的变更记录。
6. 获得提交和推送授权后同步 GitHub，再通过 CC Switch 检查更新、更新该 Skill；验证目标应用收到新内容。

简单修改直接完成必要检查，不强制启动重流程。安装、启停、更新和卸载均复用 CC Switch；卸载不会删除放在独立 Git 仓库中的源文件，但尚未实测的动作不得视为已验证。

## 第三方能力与建设路线

第三方 Skills 优先通过 CC Switch 或官方插件管理，来源见 [已有 Skills 盘点](docs/管理体系/02-已有Skills盘点.md)。不复制第三方全部源码，不上传本机完整清单数据库。已有自建 Skill 只有确认迁移范围后再纳入本仓库。

| 优先级 | 候选能力 |
| --- | --- |
| 第一优先级 | prompt-optimizer、requirement-analysis、critical-review；session-handoff 已建立，java-backend-development 已纳入 |
| 第二优先级 | local-service-manager、database-development、git-conflict-management、technology-selection、technical-solution |
| 第三优先级 | tender-document、knowledge-management、deep-research、file-organizer、meeting-minutes、prd-writing |

这些是候选方向，不是待自动执行清单；有实际需求再创建。`java-backend-development` 继续以当前项目规范为准，不硬编码技术版本。

## 常见问题

- 私有仓库显示 404：先核对账号、仓库、分支和 CC Switch 的仓库令牌；GitHub 对无权访问的私有仓库也可能返回 404。
- 403 或限流：检查令牌的仓库权限、有效期和 GitHub 限流状态，再刷新；不要把令牌粘贴到日志或聊天。
- 502 或下载失败：检查 GitHub 连通性并重试，不修改模型供应商、代理或 API Key 来绕过。
- 同名冲突：换用清晰且唯一的 Skill 目录名，或先确认迁移方案；不要覆盖已有安装。
- 修改后没有变化：先确认已推送并在 CC Switch 更新，再检查应用副本；Antigravity 的复制目录需要同步，应用必要时重开会话。
- 卸载、恢复与换机：参照维护文档；保留 Git 源仓库，不将 CC Switch 的完整数据库上传到本仓库。

官方资料：[CC Switch](https://github.com/farion1231/cc-switch)、[Agent Skills](https://agentskills.io/)、[OpenAI Skills](https://github.com/openai/skills)、[Anthropic Skills](https://github.com/anthropics/skills)、[Superpowers](https://github.com/obra/superpowers)、[Skills 发现平台](https://skills.sh/)。
