---
name: fork-dev-workflow
description: 当用户在一个已拉取的 GitHub fork 仓库中要求执行「fork 代码个人开发流程初始化」，或需要为 fork 仓库建立个人开发分支、AGENTS.md 分支约定、打包脚本、README 上游差异声明时使用；后续新增个人修改点需要补充 README 清单、或需要同步上游时同样适用。
---

# Fork 个人开发流程

在用户已克隆的 fork 仓库里，把「个人分支 + 开发约定 + 打包脚本 + README 上游差异声明」一次性搭好。用户手动触发，不自动执行。

## 核心原则

1. **主分支只读**：`main`（或 `master`）只用于 sync fork 与 PR，任何个人改动都进个人分支。
2. **不替用户提交**：不自动 `commit`、`push`、开 PR；改完给出清单和建议命令。
3. **环境与打包由用户决定**：构建环境缺失时先问，不擅自安装，也不擅自生成脚本。
4. **文档语言跟随 README**：上游 README 是英文就写英文，中文就写中文；不按 agent 习惯决定。
5. **一律 UTF-8 无 BOM**：Windows PowerShell 5.1 默认写 GBK，中文进 GitHub 会乱码，必须显式指定编码并校验。
6. **不越界**：只改 `AGENTS.md`、`README.md` 和用户确认的打包脚本；不顺手改 `.gitignore`、源码或上游既有内容。

优先级：**用户明确指令 > 本 skill > dev-rules**。本流程按用户指令直接在个人分支工作区操作，**不建 worktree**——分支本身就是隔离层，dev-rules 的 worktree 默认在此不适用。

## 第 0 步 前置检查（只读）

```bash
git rev-parse --show-toplevel
git status --short
git branch --show-current
git remote -v
git branch -a
```

| 情况 | 处理 |
|---|---|
| 不是 git 仓库 | 停下，说明本流程只适用于 git 仓库 |
| 工作区有未提交改动 | 列出文件，问用户：先提交 / stash / 取消；不把无关改动带进新分支 |
| 没有 `upstream` 远程 | 问用户上游仓库 URL 后 `git remote add upstream <URL>` |
| `origin` 不是 fork | 停下确认远程角色，不猜 |
| 已在个人分支 | 跳过建分支，继续后续步骤 |

记录当前分支与 `HEAD`，作为「相对上游」的比较基准。

## 第 1 步 创建个人分支

```bash
git switch -c liaocl      # 不存在时
git switch liaocl         # 已存在时，不重建
```

- 分支名默认 `liaocl`；用户指定时用指定值。
- 先切到主分支（`main` / `master`）再创建；已在其他分支时不从该分支派生。
- 从主分支创建，`git status` 确认主分支没有被改动。
- 创建后所有文件修改都在该分支进行。
- 不推送个人分支，除非用户明确要求。

## 第 2 步 写入 AGENTS.md

- 不存在：按仓库实际内容新建。
- 已存在：在末尾追加「个人 fork 开发约定」章节，保留原有内容，不重写；已有同类章节时更新而不是重复追加。
- 只写能从仓库事实推导的内容；推导不出的写「待确认」，不编造命令。
- `AGENTS.md` 属于仓库文件，会随个人分支的后续提交一起入库；本流程只负责生成，不代为提交。

必须包含的四块：

1. **分支规则**：主分支只读，只用于 sync fork / PR；个人改动一律进个人分支；不向 `upstream` 推送。
2. **打包构建**：脚本路径、参数、用法、前置环境；没有脚本时写「未配置及原因」。
3. **README 维护**：新增/修改/删除对上游的行为变更时，在**同一个提交**里更新 README 修改点清单；修改点被上游吸收后从清单删除。
4. **敏感数据**：禁止入库的文件与字段，提交前自查方式。

同时写清同步上游的标准步骤（fetch → 主分支 ff-only → 回个人分支 merge/rebase → 重新验证）。

最小结构（语言跟随 README，标题可本地化）：

```markdown
## Personal fork conventions
### Branches        # 主分支只读；个人分支；不推 upstream
### Build & packaging  # 脚本路径、参数、前置环境；没有就写原因
### README maintenance # 修改点清单与改动同提交；被上游吸收后删除
### Sensitive data   # 禁止入库的文件/字段；提交前自查方式
### Syncing upstream # fetch → main ff-only → liaocl merge/rebase → 复验
```

### 敏感数据处理

写 `AGENTS.md` 和 README 前，对本次改动与新文件做一次扫描：

```powershell
# Windows
git diff --name-only; git ls-files --others --exclude-standard
Select-String -Path <改动文件> -Pattern 'ghp_|github_pat_|sk-[A-Za-z0-9]{16,}|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY|(password|secret|token|api[_-]?key)\s*[:=]|[A-Za-z]:\\Users\\|10\.\d+\.\d+\.\d+|192\.168\.\d+\.\d+'
```

```bash
# macOS / Linux
git diff --name-only; git ls-files --others --exclude-standard
grep -nEI 'ghp_|github_pat_|sk-[A-Za-z0-9]{16,}|AKIA[0-9A-Z]{16}|BEGIN [A-Z ]*PRIVATE KEY|(password|secret|token|api[_-]?key)[[:space:]]*[:=]|/Users/[^/]+/|10\.[0-9]+\.[0-9]+\.[0-9]+|192\.168\.[0-9]+\.[0-9]+' <改动文件>
```

命中即处理：不写入文档、移除或占位为 `<REDACTED>`；报告中给出 `文件:行`，并提醒用户轮换真实密钥。不把密钥原文贴进报告。

### 编码

- PowerShell 7：`Set-Content -Encoding utf8NoBOM`
- PowerShell 5.1：`[System.IO.File]::WriteAllText($path, $text, [System.Text.UTF8Encoding]::new($false))`
- 写后回读校验：中文正常显示、不含替换字符 `U+FFFD`；发现乱码立即重写。

## 第 3 步 评估构建能力

先识别项目类型，再检查工具链，最后按结论分支处理。

| 特征文件 | 类型 |
|---|---|
| `settings.gradle(.kts)` + `AndroidManifest.xml` | Android |
| `pubspec.yaml` | Flutter |
| `package.json` | Node / 前端 |
| `Cargo.toml` | Rust |
| `go.mod` | Go |
| `pyproject.toml` / `requirements.txt` | Python |
| `*.sln` / `*.csproj` | .NET |
| `*.xcodeproj` / `Package.swift` | iOS / macOS |

工具链检查（报告实际版本，注明来自 `JAVA_HOME` 还是 `PATH`，两者不一致时都要写）：

| 类型 | 检查项 |
|---|---|
| Android | `JAVA_HOME` 与 `java -version`（JDK 17+）、`ANDROID_HOME` / `ANDROID_SDK_ROOT` / `local.properties` 的 `sdk.dir`、`gradlew` 或 `gradle`、`adb` |
| Flutter | `flutter --version`、`flutter doctor -v` |
| Node | `node -v`、`npm -v`、锁文件与包管理器 |
| Rust | `cargo -V`、`rustc -V` |
| Go | `go version` |
| Python | `python --version`、构建后端（setuptools / poetry / hatch） |
| .NET | `dotnet --info` |

### 结论一：环境满足

1. 先问打包参数（可用提问工具一次问全）：构建类型（debug/release）、产物形式（APK/AAB/二进制/安装包）、版本号来源、输出目录、是否先清理、签名方式（只问方式，不收密码）。
2. 按参数生成 `scripts/build-<平台>.<ps1|sh>`；仓库已有同类脚本时不重复创建，改为核对并在 AGENTS.md 记录用法。
3. 脚本要求：构建前检查环境、缺项立即退出且返回非零、参数有默认值、产物收集到指定目录、不硬编码本机绝对路径、不含签名密码、不提供跳过检查的开关。
4. 脚本内的提示信息用英文（Windows PowerShell 5.1 按 GBK 解析无 BOM 文件，中文字符串易导致语法错误），注释可用中文但文件必须是 UTF-8。
5. 能实际执行时跑一次最小构建；跑不了就只做语法检查，并在报告和 AGENTS.md 中明确写「未验证」，禁止写成已验证。
6. 把脚本路径、参数、前置环境、示例命令写进 `AGENTS.md`。

### 结论二：环境缺失

**停下问用户**，给出：缺什么、影响哪些构建、安装方式与体积/耗时。选项至少三个：

- A 安装环境并生成打包脚本
- B 只生成打包脚本，环境稍后自行安装
- C 暂不处理，只把缺失项记录进 `AGENTS.md`

用户不答复、说「你看着办」或无法联系：按 **C** 处理，不安装、不生成脚本，只在 `AGENTS.md` 记录缺失项和后续安装提示。

### 结论三：非构建型

纯文档、纯脚本库等没有打包概念的项目，不生成脚本，在 `AGENTS.md` 写明「本项目无可打包产物」及原因。

## 第 4 步 修改 README

在 README 最上方插入声明块（标题之后、正文之前），语言跟随 README 主体语言；仓库已有同类声明块时更新而不是重复插入。

中文模板：

```markdown
> [!IMPORTANT]
> 本分支（`<个人分支>`）是基于上游（upstream）的自定义修改分支，不是上游官方代码。
>
> - 相较上游的修改点见下方清单。
> - 本分支会不定时同步上游，同步后需重新验证修改点。
> - 这些修改由 AI 辅助开发，未经完整代码审查，因此不向上游提交 PR，以免污染上游代码。
> - 后续新增修改点会同步补充到下方清单。
```

英文模板：

```markdown
> [!IMPORTANT]
> This branch (`<个人分支>`) is a customized fork of upstream, not official upstream code.
>
> - See the list below for changes relative to upstream.
> - This branch is synced with upstream from time to time; changes are re-validated after syncing.
> - These changes were AI-assisted and have not gone through a full code review, so no PR is opened upstream to avoid polluting it.
> - New changes are appended to the list below.
```

修改点清单只写**对上游可感知的变化**（功能、构建、文档结构、行为），不写「创建分支」「跑了几次命令」这类过程。清单必须来自实际 diff，不凭记忆：

```bash
git fetch upstream
git rev-parse --abbrev-ref upstream/HEAD    # 取不到时用 main / master
git status --short                           # 新增文件不会出现在 git diff 里
git diff --stat upstream/<上游分支>          # 含工作区已跟踪文件的未提交改动
git ls-files --others --exclude-standard     # 未跟踪的新文件（AGENTS.md、脚本）
git log --oneline upstream/<上游分支>..HEAD  # 已提交的个人改动
```

本流程不提交，改动都在工作区，**不能用 `upstream/x...HEAD`**（它只看已提交内容，会得到空 diff）；清单要把 `git status` 里的新增文件也算进去。

清单里区分「已验证」与「未验证」；AGENTS.md 和 README 中不允许出现没有依据的验证结论。

## 第 5 步 收尾

```bash
git branch -vv
git status --short
git diff --stat upstream/<上游分支>
```

- **不 commit、不 push、不开 PR**。除非用户明确要求；即使用户要求，也只提交个人分支，绝不动主分支、绝不推 `upstream`。
- 输出：改动文件清单、建议的提交信息、用户可自行执行的提交命令、未验证项、敏感数据扫描结果。
- 提醒用户：提交前 `git diff` 自查，确认主分支与上游一致。

## 后续维护

- **新增修改点**：改动与 README 清单在同一提交更新；清单只增删对上游可感知的条目。
- **同步上游**：

  ```bash
  git fetch upstream
  git switch <主分支>
  git merge --ff-only upstream/<上游分支>
  git switch <个人分支>
  git merge <主分支>          # 或 rebase
  ```

  同步后重新验证并修正 README 清单。
- **修改点被上游吸收**：从清单删除，不留过时描述。
- **不要**把个人分支推送到 `upstream`。

## 自检清单

- [ ] 主分支没有任何新提交，个人分支从主分支创建
- [ ] `AGENTS.md` 存在且包含分支、打包、README、敏感数据四块
- [ ] 写入的中文无乱码（UTF-8 无 BOM）
- [ ] 环境缺失时先问过用户，未擅自安装或生成脚本
- [ ] README 声明块在最上方，语言与原文一致
- [ ] 修改点清单来自实际 diff，未验证项已标注
- [ ] 没有 commit / push / PR
- [ ] 没有越界修改 `.gitignore`、源码或上游内容

## 常见错误

| 做法 | 问题 |
|---|---|
| 改完直接 commit 再 push 到 fork | 用户没要求就不提交；推送也会让分支提前暴露 |
| 用 PowerShell 默认编码写中文 | GBK 字节进 GitHub 变乱码 |
| 环境缺失仍生成「模板脚本」 | 要求是先问用户；未经验证的脚本会误导 |
| 顺手补 `.gitignore`、删上游内容 | 超出初始化范围，制造额外 diff |
| 把 `java -version` 当唯一依据 | `JAVA_HOME` 与 `PATH` 可能不一致，必须分别报告 |
| README 用中文写在英文仓库 | 应跟随上游语言 |
| 清单里写「清理了含路径的片段」但实际没做 | 无依据的结论等同虚假报告 |
| 生成带 `-SkipChecks` 的脚本 | 绕过环境检查的开关会让打包静默失败 |
