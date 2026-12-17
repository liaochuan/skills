# Skills

个人 agent skills 集合。每个 skill 一个目录，目录内为 `SKILL.md`（YAML frontmatter + 正文）以及该 skill 自带的脚本、测试等资源，遵循 Agent Skills 规范，可被 OpenCode、Claude Code 等支持 `SKILL.md` 的 agent 加载。

## 技能列表

| Skill | 说明 |
|---|---|
| [dev-rules](./dev-rules/SKILL.md) | 通用开发规则：初始化检查、任务分流、安全风险提示、worktree 隔离、文档归属、提交禁令（含提交前敏感信息检查）、收尾审查、子任务派发，共八条，不限技术栈。附带 `merge-back.mjs`，用于把 worktree 里的改动串行回流到主工作区。 |
| [fork-dev-workflow](./fork-dev-workflow/SKILL.md) | GitHub fork 个人开发流程：在已拉取的 fork 仓库中初始化个人分支（默认 `liaocl`）、写入 AGENTS.md 分支与打包约定、按环境情况生成打包脚本、在 README 顶部声明上游差异与 AI 开发免责说明。手动触发，不改主分支、不自动提交。 |
| [phase-model-selector](./phase-model-selector/SKILL.md) | 阶段模型选择：手动点名触发，检查当前所有可用模型，结合能力与价格为需求设计、计划编写、代码实施、调试、代码审查等阶段给出主选与备选方案，输出供用户确认或调整，确认前不实施。 |

## 目录结构

```
.
├── README.md
├── .gitignore
├── dev-rules/
│   ├── SKILL.md
│   └── scripts/
│       ├── merge-back.mjs        # worktree 改动回流脚本
│       └── merge-back.test.mjs   # 对应的回归测试（node:test）
├── fork-dev-workflow/
│   └── SKILL.md
└── phase-model-selector/
    └── SKILL.md
```

## 安装

把一个 skill 目录整个复制到 agent 的 skills 目录即可，目录名需与 `SKILL.md` 里的 `name` 一致。

OpenCode：

```bash
# 全局
git clone https://github.com/liaochuan/skills.git ~/skills-tmp
cp -r ~/skills-tmp/dev-rules ~/.config/opencode/skills/dev-rules
# 或项目内
cp -r ~/skills-tmp/dev-rules .opencode/skills/dev-rules
```

Claude Code：

```bash
cp -r ~/skills-tmp/dev-rules ~/.claude/skills/dev-rules
```

Windows 下把 `cp -r` 换成 `Copy-Item -Recurse` 即可。

## 测试

带脚本的 skill 保留对应测试，脚本改动后可回归验证：

```bash
node --test dev-rules/scripts/merge-back.test.mjs
```

需要 Node.js 20.11+（测试用到 `node:test` 与 `import.meta.dirname`）。

## 新增 skill

1. 在根目录新建 `<skill-name>/`，目录名用小写字母、数字和单个连字符
2. 写 `SKILL.md`，frontmatter 至少包含 `name` 与 `description`
3. 有脚本就放在 `scripts/`，同时补上可运行的测试
4. 在本 README 的技能列表里加一行
