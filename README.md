# Agent Configuration (`.agents`)

个人可复用的 AI Agent 配置仓库，用于统一维护跨项目 Rules、Skills 和相关验证配置。
项目背景、技术栈、构建方式和业务约束应保存在对应项目中。

## 目录

| 路径                       | 用途                                              |
| -------------------------- | ------------------------------------------------- |
| `AGENTS.md`                | 本仓库的维护规则，不对其他项目生效                |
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

## 按需加载 Rules

- 创建、修改或重构代码：`~/.agents/rules/code-implementation.md`
- 执行终端命令、编写命令示例或书写路径（含纯文档任务）：`~/.agents/rules/commands-and-paths.md`
- 委派子 Agent：`~/.agents/rules/subagent-selection.md`

## 按需加载 Skills

- 委派子 Agent：`~/.agents/skills/subagent-selection/SKILL.md`
- 审查代码或文档：`~/.agents/skills/review/SKILL.md`
- 检查 Markdown 文档格式与链接：`~/.agents/skills/markdown-check/SKILL.md`
- 创建、修改或审查 C 代码：`~/.agents/skills/c-code-style/SKILL.md`
- 操作桌面软件或界面：`~/.agents/skills/gui-operation/SKILL.md`

## 项目补充

在此只写本项目特有的背景、构建和测试命令、约束与例外。
````

- 示例中的 `~` 表示当前用户主目录，与上文 `$HOME` 相同
- 仅当客户端不支持自动发现 Skills 时，才复制示例中的「按需加载 Skills」一节；示例只列出部分 Skills，按项目需要取舍或增补。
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
