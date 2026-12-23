# 已有 Skills 盘点

2026-12-23：初次盘点为只读；本次按用户授权，将 `java-backend-development` 源文件原样复制到个人仓库，现有安装未删除、覆盖或切换。安装来源根据本机 CC Switch 记录；第三方安装时的 commit 未记录，不虚构版本。

## 已安装来源

| 类型与来源 | Skills | 安装情况 |
| --- | --- | --- |
| 本地导入，维护源已纳入个人仓库 | java-backend-development | 原安装保留，尚未切换为仓库来源 |
| 本地导入，未登记远程来源 | jianying-create | CC Switch 统一安装存储中存在 |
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
| 一般 | java-backend-development 已纳入个人仓库，但现有安装仍无远程来源记录；Codex、ZCode 指向 CC Switch，Antigravity 为复制目录 | 后续只编辑本仓库源文件；用户从仓库重新安装前先处理原安装的来源切换 |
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

## 已完成的源文件迁入与后续切换

用户已明确授权迁入 `java-backend-development` 并推送个人仓库。源目录只有 `SKILL.md`，没有脚本或附属资源；已通读检查并通过常见凭证特征检查，文件原样复制到 `skills/java-backend-development/SKILL.md`，格式校验通过。

源安装文件与仓库副本的 SHA-256 均为 `3aaf3dacdd436c6b1f713d76839f66881d4423072cdbd0a14ddd1a83ebb4013e`。本次不改 Skill 内容，也不改 CC Switch 安装记录、安装目录或各应用副本。

用户自行从仓库重新安装。CC Switch 已有同名本地导入项，可能提示同名冲突；若需切换来源，先保留旧项备份，再通过应用界面卸载旧项并从个人仓库安装。不要手工覆盖或直接写数据库；本次未执行这一步，也未验证重新安装及运行效果。

`jianying-create` 涉及特定外部服务工作流，先确认个人维护权、分发范围及服务依赖，再决定是否纳入。其余第三方继续使用原来源，不复制到本仓库。
