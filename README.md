# Agent Configuration (`.agents`)

个人可复用的 AI Agent 配置仓库，用于统一维护跨项目 Rules、Skills 和相关验证配置。
项目背景、技术栈、构建方式和业务约束应保存在对应项目中。

## 目录

| 路径                       | 用途                                              |
| -------------------------- | ------------------------------------------------- |
| `AGENTS.md`                | 本仓库的维护规则，不对其他项目生效                |
| `upstreams.json`           | 上游配置来源与已导入 Skill 同步进度               |
| `upstreams/`               | 各上游仓库的离线 Skill 目录文档                   |
| `rules/`                   | 可跨项目复用的用户级 Rules                        |
| `skills/`                  | 可复用的任务能力，每个 Skill 以 `SKILL.md` 为入口 |
| `.markdownlint-cli2.jsonc` | Markdown 扫描范围                                 |
| `.markdownlint.jsonc`      | Markdown 检查规则                                 |

## 项目级 Rules 和 Skills 接入

Agent 不会自动发现 `$HOME/.agents/rules/` 下的用户级 Rules，各项目应根据实际需求，在项目级规则入口中显式引用。

项目级规则只需补充该项目特有的背景、约束、命令和例外，不应复制或改写用户级 Rule 的通用内容，也不应引用本仓库的 `AGENTS.md`。

编写项目 `AGENTS.md` 时，若未说明客户端能力，默认按客户端支持自动发现并按需加载 `$HOME/.agents/skills/` 下的 Skills 处理，不写「按需加载 Skills」一节。仅在明确知道客户端不支持该机制时，才按下方示例手动引用所需的 Skills。

````markdown
# AGENTS.md

## Rules

- 创建、修改或重构代码：`~/.agents/rules/code-implementation.md`
- 执行终端命令、编写命令示例或书写路径（含纯文档任务）：`~/.agents/rules/commands-and-paths.md`

## 按需加载 Skills

- 规划任务分工、评估并行或独立复核的收益、委派子 Agent 或选模：`~/.agents/skills/subagent-selection/SKILL.md`
- 仅当用户明确要求第一性原理分析或主动选择此 Skill 时：`~/.agents/skills/first-principles/SKILL.md`
- 仅当用户明确要求用自己的话复述目标或主动选择此 Skill 时：`~/.agents/skills/in-your-own-words/SKILL.md`
- 仅当用户明确要求将上一条回复改写为大白话或主动选择此 Skill 时：`~/.agents/skills/bro/SKILL.md`
- 仅当用户明确要求架构预设计或主动选择此 Skill 时：`~/.agents/skills/architect/SKILL.md`
- 仅当用户明确要求复盘对话并沉淀到已有 Skill 时：`~/.agents/skills/reflect/SKILL.md`
- 正式审查代码或文档：`~/.agents/skills/review/SKILL.md`
- 仅当用户或生效的项目规则明确要求对抗式审查时：`~/.agents/skills/adversarial-review/SKILL.md`
- 创建、修改或审查 Skill：`~/.agents/skills/skill-authoring/SKILL.md`
- 浏览、刷新离线目录、按需导入或跟进升级上游 Skill：`~/.agents/skills/upstream-sync/SKILL.md`
- 编写或修订 Markdown 事实性内容、核对证据、编排配图或组织文档资源：`~/.agents/skills/markdown-authoring/SKILL.md`
- 检查 Markdown 格式、相对链接和资源引用：`~/.agents/skills/markdown-check/SKILL.md`
- 创建、修改、审查或验证 Mermaid 图表：`~/.agents/skills/mermaid/SKILL.md`
- 生成、修复或审阅 WaveDrom 数字时序图：`~/.agents/skills/wavedrom/SKILL.md`
- 创建、修改、重构或审查 C 代码及 C/C++ 共享头文件：`~/.agents/skills/c-code-style/SKILL.md`
- 实现或审查 Avalonia UI 的数据绑定、样式或控件行为：`~/.agents/skills/modern-avalonia/SKILL.md`
- 设计、重构或审查跨平台应用的用户界面（布局、信息层级、交互状态与视觉走查）：`~/.agents/skills/ui-design/SKILL.md`
- 诊断并加速运行缓慢的自动化测试套件：`~/.agents/skills/test-speedup/SKILL.md`
- 通过桌面界面读取状态或操作软件：`~/.agents/skills/gui-operation/SKILL.md`
- 查询或操作 Jira 项目、工单、评论、流转状态或工作日志：`~/.agents/skills/jira-operation/SKILL.md`
- 操作显示器 OSD 菜单、验证设置或判读菜单异常：`~/.agents/skills/osd-operation/SKILL.md`

## 项目补充

在此只写本项目特有的背景、构建和测试命令、约束与例外。
````

- 示例中的 `~` 表示当前用户主目录，与上文 `$HOME` 相同
- 仅当客户端不支持自动发现 Skills 时，才复制示例中的「按需加载 Skills」一节；按项目需要选取条目。
- 示例要求 Agent 能读取工作区之外的用户主目录文件，否则其中引用的 Rules 和 Skills 不会生效。

## 同步仓库

首次安装时，将仓库克隆到用户主目录的 `.agents`。如果目录已经存在，使用原有方式
更新。执行前应将 `<repository-url>` 替换为实际远程地址。

### Windows

```powershell
git clone <repository-url> "$HOME/.agents"
Test-Path "$HOME/.agents/README.md"
Get-ChildItem "$HOME/.agents/rules" -Filter *.md
Get-ChildItem "$HOME/.agents/skills" -Filter SKILL.md -Recurse
```

### macOS 和 Linux

```shell
git clone <repository-url> "$HOME/.agents"
test -f "$HOME/.agents/README.md"
find "$HOME/.agents/rules" -type f -name '*.md'
find "$HOME/.agents/skills" -type f -name SKILL.md
```

`$HOME` 表示当前用户的主目录。

## 上游同步

仓库根目录的 `upstreams.json` 登记跟踪的上游仓库及已导入 Skill 的同步进度，配合 [`skills/upstream-sync/SKILL.md`](skills/upstream-sync/SKILL.md) 使用。新增上游来源时只需在 `upstreams.json` 中追加条目。

- **浏览与刷新目录**：可随时离线查阅 `upstreams/<name>.md`；对 Agent 说“刷新 `pstack` 上游目录”时，将从临时目录拉取最新清单并更新对应目录文档。
- **按需导入**：选定某个上游 Skill 后，对 Agent 说“导入 `pstack` 的 `xxx`”，按本仓库规范新建本地 Skill；若离线目录缺失或未包含该条目则按本次提交生成或刷新目录，同步状态与统计并验证通过后，再记入 `imported`。
- **检查与升级**：对 Agent 说“检查已导入的上游更新”，仅对 `imported` 中的条目校验提交历史并计算内容级增量 diff。确认升级且验证通过、或用户明确忽略该批变更时，推进对应条目的 `lastSyncedCommit`；选择暂缓或验证失败时保留原值。
- **异常恢复**：网络失败、差异不完整、验证未通过，或旧提交缺失/历史重写（非目标提交祖先）时，停止正常升级并保留原 `lastSyncedCommit`；历史重写需经用户另行授权后，再通过全文比对重置该条目基线。

## 可迁移性

- 仓库内引用优先使用相对路径
- 文档中的仓库路径统一使用 `/`
- 避免硬编码具体用户目录
- 避免依赖单一 Agent、语言、框架或项目结构

## 工具安装

部分 Skills 可以使用基于 [Node.js](https://nodejs.org/) 的命令行工具进行自动检查或
渲染。这些工具不是触发 Skill 的前置条件，需要对应工具验证时再按需安装：

| 工具                | 用途                                | 必需性 | 安装命令                                 |
| ------------------- | ----------------------------------- | ------ | ---------------------------------------- |
| `markdownlint-cli2` | `markdown-check` 检查 Markdown 文件 | 可选   | `npm install -g markdownlint-cli2`       |
| `wavedrom`          | 渲染 WaveDrom 时序图                | 可选   | `npm install -g wavedrom`                |
| `maid`              | 预检 Mermaid 代码块                 | 可选   | `npm install -g @probelabs/maid`         |
| `mmdc`              | 渲染 Mermaid 图                     | 可选   | `npm install -g @mermaid-js/mermaid-cli` |

`-g` 表示全局安装；也可以安装为项目依赖并通过 `npx` 调用。具体命令、适用条件和验证
流程以对应 Skill 为准。`npx` 可能下载并执行缺失的包，使用前应取得用户许可。

`mmdc` 通过 Puppeteer 驱动无头 Chromium，安装 npm 包不保证浏览器二进制就绪。缺失时用
`mmdc` 自带的 Puppeteer 安装，浏览器版本会自动与之对齐，无需查具体版本号：

```shell
node "$(npm root -g)/@mermaid-js/mermaid-cli/node_modules/puppeteer/lib/puppeteer/node/cli.js" browsers install chrome-headless-shell
```

该命令依赖全局安装的目录结构，在 bash、zsh 和 PowerShell 下可用，`cmd.exe` 不支持
`$()`。`npx puppeteer browsers install chrome-headless-shell` 装的是最新 Puppeteer 锁定
的构建，仅当它恰好与 `mmdc` 依赖的版本一致时有效，否则继续报缺失。

`npm update -g` 不会跟随大版本，升级需显式指定；升级 `mmdc` 后浏览器也要重新对齐，
重复上面的安装命令即可：

```shell
npm install -g @mermaid-js/mermaid-cli@latest
```

C/C++ 编译器、formatter、lint、构建和测试工具等项目依赖应由目标项目提供，不在此处
规定具体实现或安装方式。
