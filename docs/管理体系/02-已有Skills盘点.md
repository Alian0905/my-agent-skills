# 已有 Skills 盘点

2026-12-23：只读盘点。来源根据本机 CC Switch 安装记录；没有迁移、删除或覆盖任何已有 Skill。第三方安装时的 commit 未记录，本次不虚构版本。

## 已安装来源

| 类型与来源 | Skills | 安装情况 |
| --- | --- | --- |
| 本地导入，未登记远程来源 | java-backend-development、jianying-create | CC Switch 统一安装存储中存在 |
| obra/superpowers | brainstorming、writing-plans、executing-plans、systematic-debugging、verification-before-completion、using-git-worktrees | 已由 CC Switch 管理 |
| mattpocock/skills | code-review | 已由 CC Switch 管理 |
| github/awesome-copilot | java-springboot、conventional-commit | 已由 CC Switch 管理 |
| vuejs-ai/skills | vue-best-practices | 已由 CC Switch 管理 |
| anthropics/skills | frontend-design | 已由 CC Switch 管理 |

共 13 项。CC Switch 记录中，这 13 项在 Codex、ZCode、Antigravity 均为启用。Codex 自带 `.system` 和工具插件的缓存技能另由宿主管理，不迁入个人仓库。

本机 CC Switch 还登记了 ComposioHQ/awesome-claude-skills、JimLiu/baoyu-skills、cexll/myclaude 等来源；部分来源当前关闭发现，不改变其状态。

## 重复与潜在冲突

| 级别 | 发现 | 建议 |
| --- | --- | --- |
| 一般 | jianying-create 在 CC Switch、Codex、ZCode、Antigravity 有独立真实目录；本次文件树哈希一致 | 保留现状；确认维护源和授权后再统一更新机制 |
| 一般 | java-backend-development 没有远程来源记录；Codex、ZCode 指向 CC Switch，Antigravity 为复制目录，本次内容一致 | 优先考虑后续迁入个人仓库，但先检查完整资源、来源、敏感材料及迁移范围 |
| 优化 | java-backend-development 与 java-springboot 都涉及 Java 开发 | 前者负责项目工作流，后者按需提供框架专项知识，不同时强制加载 |
| 优化 | brainstorming、writing-plans、executing-plans 等已安装 | 遵守用户现有调用边界，不因已安装就自动启动重流程 |
| 优化 | CC Switch 安装记录与宿主插件可能提供同类能力 | 按来源和用途选择，不为统一管理擅自卸载宿主技能 |

没有据此认定第三方授权、许可或来源已完整审核。任何第三方定制应保留原始来源、许可证及修改记录。

## AGENTS.md 管理现状

- 用户级 `~/.codex/AGENTS.md` 已存在，内容与本次提供的开发规范一致。
- `~/.zcode/AGENTS.md` 已存在；未修改，也未自动同步其他工具规则。
- `~/agent-kit/AGENTS.md` 已存在，是独立规范目录；不是本仓库，不改动。
- 当前 `~/rust` 项目检查未发现 AGENTS.md 或 CLAUDE.md，本次不向该项目写文件。
- 本仓库新建的 AGENTS.md 只规定 Skills 仓库维护规则，不复制 Java、数据库或业务项目规范。

## 后续迁移建议

先确认 `java-backend-development` 是否作为第一个迁移对象，再只读检查它的全部附属文件和敏感信息。迁入时先新增仓库源文件并验证；安装目录同名冲突时单独提出切换方案，不能直接覆盖。

`jianying-create` 涉及特定外部服务工作流，先确认个人维护权、分发范围及服务依赖，再决定是否纳入。其余第三方继续使用原来源，不复制到本仓库。
