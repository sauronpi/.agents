# pstack 上游 Skill 目录

- **仓库**：`cursor/plugins`（分支：`main`，目录：`pstack`）
- **快照提交**：[`af458a9b16b38f5777f6961c27cd628910380dfa`](https://github.com/cursor/plugins/tree/af458a9b16b38f5777f6961c27cd628910380dfa/pstack)
- **许可证**：[MIT License](pstack.LICENSE)（Copyright (c) 2026 Lauren Tan，适用于本仓库从 `pstack` 导入或改编的本地 Skill）
- **统计**：共 60 个 Skill，已导入 4 个，未导入 56 个

> 本文档由 [`skills/upstream-sync/SKILL.md`](../skills/upstream-sync/SKILL.md) 维护，供离线浏览与挑选使用。导入任意 Skill 后，其状态会同步更新为「已导入」。

## 一、代码理解与沟通（9 个）

| Skill | 状态 | 说明 | 备注 |
| --- | --- | --- | --- |
| [`how`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/how/SKILL.md) | 未导入 | 梳理模块架构、运行时流程与分层归属（改前摸底） | 跨平台，补短板 |
| [`why`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/why/SKILL.md) | 未导入 | 查明历史设计原因、取舍依据与回归根因（带引用） | 跨平台，补短板 |
| [`teach`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/teach/SKILL.md) | 未导入 | 组合 `how` + `why`，把一块代码或改动讲透 | 跨平台，补短板 |
| [`in-your-own-words`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/in-your-own-words/SKILL.md) | 已导入（[`skills/in-your-own-words`](../skills/in-your-own-words/SKILL.md)） | 让 Agent 先用自己的话复述目标与问题，确认对齐 | 跨平台，轻量 |
| [`reframe`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/reframe/SKILL.md) | 未导入 | 用专业领域术语和相邻学科类比重构模糊需求 | 需联网核验链接 |
| [`sharpen`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/sharpen/SKILL.md) | 未导入 | 把任务挖深而不是做大，给出专家级切入点并重写提示词 | 跨平台 |
| [`bro`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/bro/SKILL.md) | 已导入（[`skills/bro`](../skills/bro/SKILL.md)） | 把上一条满是行话的回复翻译成大白话 | 跨平台，极简 |
| [`ketchup`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/ketchup/SKILL.md) | 未导入 | 总结上次发言后对话里发生了什么及待拍板卡点 | 跨平台 |
| [`ketchup-video`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/ketchup-video/SKILL.md) | 未导入 | 同 `ketchup`，生成带字幕的幻灯片短视频 | 依赖视频工具 |

## 二、设计、实现与流程（6 个）

| Skill | 状态 | 说明 | 备注 |
| --- | --- | --- | --- |
| [`architect`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/architect/SKILL.md) | 已导入（[`skills/architect`](../skills/architect/SKILL.md)） | 写代码前先勾勒类型、接口签名和模块骨架并全程把关 | 跨平台，与 `code-implementation` 互补 |
| [`figure-it-out`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/figure-it-out/SKILL.md) | 未导入 | 面向大型迁移/多阶段复杂任务，动态制定带假设循环的剧本 | 跨平台 |
| [`show-me-your-work`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/show-me-your-work/SKILL.md) | 未导入 | 长任务/无人值守任务用 TSV 日志记录每一步决策与证据 | 跨平台 |
| [`tdd`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/tdd/SKILL.md) | 未导入 | 仅在明确要求 TDD 或有低成本单测目标时执行测试驱动开发 | 跨平台 |
| [`typescript-best-practices`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/typescript-best-practices/SKILL.md) | 未导入 | TypeScript（`.ts`/`.tsx`）最佳实践 | 仅限 TS 项目 |
| [`no-comments`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/no-comments/SKILL.md) | 未导入 | 清理冗余注释，把注释里的约束转化为代码/类型检查 | 依赖子 Agent `comment-sicko` |

## 三、审查、验证与测试（8 个）

| Skill | 状态 | 说明 | 备注 |
| --- | --- | --- | --- |
| [`blast-radius`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/blast-radius/SKILL.md) | 未导入 | 追查改动在 diff 之外的影响面，并用实际运行证明安全 | 跨平台，优先推荐 |
| [`benchmark-checklist`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/benchmark-checklist/SKILL.md) | 未导入 | 报告性能提速/回归前的防坑核查清单（瓶颈、噪声、可重复性） | 跨平台，与 `test-speedup` 互补 |
| [`interrogate`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/interrogate/SKILL.md) | 未导入 | 对抗式审查，只保留实际运行命令/复现脚本证明的 Finding | 核心思路好，原版依赖 `arena` |
| [`create-verification-skill`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/create-verification-skill/SKILL.md) | 未导入 | 为项目生成“像真实用户一样驱动 UI/CLI/服务”的验证 Skill | 跨平台，实用 |
| [`maintain-verification-skill`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/maintain-verification-skill/SKILL.md) | 未导入 | 定期审计并修正项目级验证 Skill，防止验证与代码脱节 | 与 `create-verification-skill` 配套 |
| [`create-formal-verification-skill`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/create-formal-verification-skill/SKILL.md) | 未导入 | 对并发/状态机/重试等高风险逻辑生成形式化验证 Skill | 偏重度（TLA+/Lean 等） |
| [`maintain-formal-verification-skill`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/maintain-formal-verification-skill/SKILL.md) | 未导入 | 代码变更后同步维护形式化验证模型与性质 | 与 `create-formal-verification-skill` 配套 |
| [`statechart`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/statechart/SKILL.md) | 未导入 | 运行 TLA+（TLC）或 Lean 4 证明并生成 Mermaid 状态图/证明树 | 依赖 TLA+/Lean 工具链 |

## 四、文档、写作与经验沉淀（5 个）

| Skill | 状态 | 说明 | 备注 |
| --- | --- | --- | --- |
| [`correct`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/correct/SKILL.md) | 未导入 | 把 Agent 反复犯的错按 架构→类型→Lint→测试→文档 固化防复发 | 跨平台，优先推荐 |
| [`no-prose`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/no-prose/SKILL.md) | 未导入 | 审计冗长的 Agent 提示词文本，能代码/Lint 化的就删文字 | 跨平台，与 `correct` 互补 |
| [`reflect`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/reflect/SKILL.md) | 已导入（[`skills/reflect`](../skills/reflect/SKILL.md)） | 从当前对话提炼长期经验，直接沉淀为已有 Skill 的具体修改 | 跨平台 |
| [`technical-writing`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/technical-writing/SKILL.md) | 未导入 | 技术文档写作规范（Diátaxis 结构 + Google 风格 + STE 句式） | 偏英文技术文档 |
| [`unslop`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/unslop/SKILL.md) | 未导入 | 30 条规则去除英文文案中的“AI 味” | 几乎全针对英文 |

## 五、多 Agent 编排与 Cursor 专属（8 个）

| Skill | 状态 | 说明 | 备注 |
| --- | --- | --- | --- |
| [`arena`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/arena/SKILL.md) | 未导入 | 并行派 N 个候选子 Agent 做同一任务，交叉评审后择优嫁接 | 强绑定 Cursor 模型配置 |
| [`swarm`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/swarm/SKILL.md) | 未导入 | 并行派发 N 个 worker 分片或竞速并汇总报告 | 强绑定 Cursor 云端/模型配置 |
| [`poteto-mode`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/poteto-mode/SKILL.md) | 未导入 | `pstack` 总控工作模式（含 20 个子剧本，如 `prototype`、`visual-parity`） | 高度绑定 Cursor 与整套 `pstack` |
| [`poteto-help`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/poteto-help/SKILL.md) | 未导入 | 引导安装和使用 `pstack` | `pstack` 自身帮助 |
| [`setup-pstack`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/setup-pstack/SKILL.md) | 未导入 | 配置 `pstack` 各角色使用的模型和推理预算 | Cursor 专属 |
| [`automate-me`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/automate-me/SKILL.md) | 未导入 | 从近期对话记录提炼个人工作习惯，生成个人 `-mode` Skill | 绑定 `pstack` 体系 |
| [`recall`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/recall/SKILL.md) | 未导入 | 从近期聊天记录和状态恢复上下文，输出当前进度简报 | 偏 Cursor 会话机制 |
| [`make-bot-ui`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/make-bot-ui/SKILL.md) | 未导入 | 给 Grok Bot 搭 Tailscale Web 触发界面 | 特定个人工具 |

## 六、细粒度工程原则（24 个 `principle-*`）

| Skill | 状态 | 核心意思 |
| --- | --- | --- |
| [`principle-attack-the-premise`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-attack-the-premise/SKILL.md) | 未导入 | 同一前提下连续修两次都失败时，直接检验该前提本身 |
| [`principle-boundary-discipline`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-boundary-discipline/SKILL.md) | 未导入 | 校验集中在系统边界，内部信任类型并用纯函数写业务逻辑 |
| [`principle-build-the-lever`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-build-the-lever/SKILL.md) | 未导入 | 非一次性工作优先写脚本/工具/codemod，而不是纯手工改 |
| [`principle-encode-lessons-in-structure`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-encode-lessons-in-structure/SKILL.md) | 未导入 | 重复纠正第二次时，改成 lint/检查/脚本而不是继续写文档 |
| [`principle-exhaust-the-design-space`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-exhaust-the-design-space/SKILL.md) | 未导入 | 面对陌生 UI 或架构抉择时，先做 2-3 个竞品原型横向比较 |
| [`principle-experience-first`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-experience-first/SKILL.md) | 未导入 | 产品/UX 权衡时优先用户体验，宁缺毋滥 |
| [`principle-explain-the-number`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-explain-the-number/SKILL.md) | 未导入 | 报告任何性能数字前，先找瓶颈并确认测的是目标工作 |
| [`principle-fix-root-causes`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-fix-root-causes/SKILL.md) | 未导入 | 调试时追到第一现场修根因，不靠防御性兜底掩盖 bug |
| [`principle-foundational-thinking`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-foundational-thinking/SKILL.md) | 未导入 | 写逻辑前先把核心数据结构和并发共享边界想对 |
| [`principle-guard-the-context-window`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-guard-the-context-window/SKILL.md) | 未导入 | 大输出、长文件、扇出探索交给子 Agent，主线程只留摘要 |
| [`principle-laziness-protocol`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-laziness-protocol/SKILL.md) | 未导入 | 重构时偏向删除和最小改动，克制新增抽象层 |
| [`principle-make-operations-idempotent`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-make-operations-idempotent/SKILL.md) | 未导入 | 命令、生命周期和循环设计成幂等，可安全重试/重启 |
| [`principle-migrate-callers-then-delete-legacy-apis`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-migrate-callers-then-delete-legacy-apis/SKILL.md) | 未导入 | 推新内部 API 时同步迁完调用方并删旧 API，不留兼容层 |
| [`principle-minimize-reader-load`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-minimize-reader-load/SKILL.md) | 未导入 | 折叠单调用方包装层、缩小可变状态范围，降低阅读心智负担 |
| [`principle-model-the-domain`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-model-the-domain/SKILL.md) | 未导入 | 状态逻辑分支多或跨文件重复假设结构时，先做好领域建模 |
| [`principle-never-block-on-the-human`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-never-block-on-the-human/SKILL.md) | 未导入 | 可逆操作不要频繁反问用户确认 |
| [`principle-outcome-oriented-execution`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-outcome-oriented-execution/SKILL.md) | 未导入 | 有明确阶段边界的重写直接收敛到目标架构，不写一次性过渡胶水 |
| [`principle-prove-it-works`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-prove-it-works/SKILL.md) | 未导入 | 交付前跑真实产物看实际输出，不靠“编译过了”自证 |
| [`principle-redesign-from-first-principles`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-redesign-from-first-principles/SKILL.md) | 未导入 | 新需求融入旧设计时，必要时从第一性原理重设计 |
| [`principle-separate-before-serializing-shared-state`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-separate-before-serializing-shared-state/SKILL.md) | 未导入 | 并发写入先消除共享，确属不变量时再结构化串行 |
| [`principle-sequence-verifiable-units`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-sequence-verifiable-units/SKILL.md) | 未导入 | 大任务拆成每步都可独立验证的小单元按序交付 |
| [`principle-subtract-before-you-add`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-subtract-before-you-add/SKILL.md) | 未导入 | 加新功能/重构前先删死代码和冗余逻辑，在更简基线上做加法 |
| [`principle-test-behavior-not-implementation`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-test-behavior-not-implementation/SKILL.md) | 未导入 | 测试断言用户可观察行为，而非内部实现细节 |
| [`principle-type-system-discipline`](https://github.com/cursor/plugins/blob/af458a9b16b38f5777f6961c27cd628910380dfa/pstack/skills/principle-type-system-discipline/SKILL.md) | 未导入 | 用类型系统让非法状态不可表示，在边界解析外部数据 |
