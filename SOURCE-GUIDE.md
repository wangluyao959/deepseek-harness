# DeepSeek Harness 源码导读方案

本文是面向开发者的**源码阅读路线图**：按依赖与难度排序，分 13 个阶段带你从「这个仓库怎么跑起来」一路读到「一次模型请求如何穿过整个系统」。每个阶段给出阅读目标、必读文件（带行号锚点）、必须能回答的自测问题、可动手验证的命令，以及学完后的产出物。

**读者假设**：你有 TypeScript 基础，知道什么是 Web 服务与事件驱动；不假设你读过 Cordis，也不假设你做过 Agent 框架。

**总时长**：完整走完约 12–16 小时；只想建立整体认知，按下面的「60 分钟速通版」走约 1 小时。

**重要前提**：本仓库公开 API 仍是 pre-stable 状态，行为以代码为准、以文档为导航。本文引用的一切都可能随提交变化，行号只作为定位起点，请以文件内的符号名为准。

---

## 0. 如何使用这份导读

### 0.1 三条并行线索

读这个仓库最容易犯的错是「从入口文件一路往下读」，结果淹没在 419 个包目录里。本方案刻意用三条线索交叉：

| 线索 | 作用 | 从哪开始 |
| --- | --- | --- |
| **文档线索** | 建立地图与词汇 | [`docs/architecture.md`](docs/architecture.md) 与 [`docs/glossary.md`](docs/glossary.md) |
| **源码线索** | 验证地图、拿到细节 | `packages/core/*`、`packages/llm/llm`、`packages/session/*` |
| **运行线索** | 让抽象落地 | `dsh --profile web --dump-config`、快照测试、单个 spec |

任何阶段都遵循：**先读文档里的结论 → 再去源码找实现它的那个符号 → 再跑一次看到它生效**。第三步不能省，否则你记住的只是名词。

### 0.2 仓库规模直觉

| 区域 | 规模 | 你要读的比例 |
| --- | --- | --- |
| `packages/` | 419 个包目录，60+ 分组 | 约 12 个包（见第 9 节核心清单） |
| `packages/core/` | 6 个包，合计约 1.1 万行 `src` | 读 80% |
| `packages/llm/llm` | 约 5 千行 `src` | 读 60% |
| `apps/` | cli / web / desktop-host / desktop | 读入口与配置，不读业务 |
| `docs/` | 60+ 参考页 + 7 章 Cordis 教程 | 读架构页与子系统页 |
| `vendor/` | Cordis 及其插件的源码副本 | 读 `context.ts` / `fiber.ts` / `service.ts` |
| `scripts/` | 上百个质量门脚本 | 只读与你关心的门相关的 |

### 0.3 每阶段的固定节奏

1. **读**（30–60 分钟）：按清单读，注意 README 里的 `Source map` 表格，它就是作者给的阅读顺序。
2. **答**（15 分钟）：回答该阶段的自测问题，答不上来的回到对应符号重读。
3. **跑**（15–30 分钟）：执行动手验证命令，观察真实输出。
4. **写**（5 分钟）：写下本阶段的三条结论和一条疑问。

---

## 1. 第 0 阶段：建立全局地图（30 分钟）

**目标**：先知道这个项目「是什么形状」，避免陷入细节。

**必读**：

- [`README.md`](README.md)（只读前 60 行：定位、运行方式、开发者预览声明）
- [`docs/architecture.md`](docs/architecture.md) 全文（177 行，是全仓库最重要的单篇文档）
- [`docs/glossary.md`](docs/glossary.md)（46 行，术语表：`seam` / `scope` / `turn` / `step` / `round`）
- [`packages/README.md`](packages/README.md)（分组表，知道 `core` / `llm` / `session` / `bundle` 各是什么）

**自测问题**：

1. 「一切皆插件」具体意味着什么？替换模型适配器需要动几个地方？
2. profile 与 bundle 的区别是什么？`dsh-base` 在哪一层？
3. 一次「回合」（turn）与「步」（step）的定义差别是什么？
4. 什么叫 capability seam？为什么「三个角色」缺一不可？

**动手验证**：

```sh
pnpm install
pnpm dsh --profile web --dump-config
```

读输出：有哪些插件行被装载、哪些行被 `disabled`、哪些行带了 `config`。这就是「运行时产品形态」的真相。

**产出物**：一张手绘的「谁调用谁」草图，至少包含 `ctx.sessions` / `ctx.tools` / `ctx.systemPrompt` / `ctx.llm` / `ctx.agents` 五个服务。

---

## 2. 第 1 阶段：Cordis 心智模型（90 分钟）

**目标**：理解插件框架的四个概念——`Service`、事件（含 waterfall）、注册即 effect、Loader 组装。

**必读**（按此顺序）：

1. [`docs/cordis-primer.md`](docs/cordis-primer.md)（600 词，浓缩概念参考）
2. [`docs/cordis-tutorial/index.md`](docs/cordis-tutorial/index.md) 与 7 个章节：`01-first-plugin` → `02-lifecycle-and-effects` → `03-services` → `04-events` → `05-config` → `06-composition-and-hmr` → `07-into-the-harness`
3. 教程第 7 章完成后直接做：`cd tmp/cordis-tutorial && node --import tsx ../../vendor/cordis/bin.js`
4. 源码（只读这四个文件）：[`vendor/cordis/src/context.ts`](vendor/cordis/src/context.ts)、[`fiber.ts`](vendor/cordis/src/fiber.ts)、[`service.ts`](vendor/cordis/src/service.ts)、[`events.ts`](vendor/cordis/src/events.ts)

**自测问题**：

1. `ctx.effect()` 返回的 disposer 解决了什么问题？为什么「注册是副作用」这条规则能防止插件卸载后留下悬挂监听器？
2. waterfall 事件里，监听器不调用 `next()` 会发生什么？为什么这条规则必须写在框架层？
3. `Service` 与普通 `interface` 的差别是什么，为什么本仓库坚持用抽象类？
4. `ctx.foo` 属性代理和 `ctx.get('foo')` 在什么场景下行为不同？（提示：看 `packages/AGENTS.md` 里「Optional services use `ctx.get(name)`」）

**动手验证**：在 `tmp/cordis-tutorial/` 里写一个插件，注册一个 service、一个普通事件监听器、一个 waterfall 监听器；然后故意在 waterfall 里不调用 `next()`，观察下游是否被短路。

**产出物**：一份自己写的 30 行 Cordis 插件骨架，包含 service + 事件 + 配置，并在笔记里写出「卸载时会发生什么」。

---

## 3. 第 2 阶段：启动、Profile 与 Bundle 组装（60 分钟）

**目标**：理解一个 `dsh` 进程是怎么被「拼」出来的，以及配置分层的语义。

**必读**：

- [`packages/boot/app-boot/src/index.ts`](packages/boot/app-boot/src/index.ts)（1337 行，只读：profile 解析、patch 应用入口）
- [`packages/boot/app-boot/src/profile.ts`](packages/boot/app-boot/src/profile.ts)（864 行，只读 patch 层叠逻辑）
- [`packages/bundle/base/cordis.patch.yml`](packages/bundle/base/cordis.patch.yml)（**这是整个产品的组合清单，务必逐行读**）
- [`apps/cli/src/bin.ts`](apps/cli/src/bin.ts)（82 行，CLI 分发：`profile` / `plugin` / `dump-config` / `dump-config-schema`）
- [`docs/architecture.md`](docs/architecture.md) 的 Profiles and bundles 一节

**自测问题**：

1. patch 的层叠顺序是什么？后写的行如何赢？
2. 为什么 `dsh-base` 把「模式相关」的行留给各模式 bundle，而不是全部写死？
3. `disabled: !!js "!ctx.get('profileContext')"` 这类表达式在什么时候求值？
4. `dsh` 为什么拒绝从 package bin 直接启动应用？（见 `docs/architecture.md#application-launch`）

**动手验证**：

```sh
pnpm dsh --profile headless --dump-config
```

与 `web` 版本对比：找出只在 headless 出现的行；再试 `pnpm dsh --profile web --dump-config --patch <你的覆盖文件>`，观察一行配置如何被替换。

**产出物**：一份你自己的最小 profile 覆盖文件（patch），用它关掉某个工具并观察 `dump-config` 的变化。

---

## 4. 第 3 阶段：Session 日志——事件溯源的地基（90 分钟）

**目标**：理解「会话日志是模型上下文的唯一真相」这条根本设计，以及 durable event 与 live event 的分离。

**必读**：

- [`docs/subsystems/session.md`](docs/subsystems/session.md)（类型定义页）
- [`docs/architecture.md`](docs/architecture.md) 的 Session log 一节
- [`packages/core/session/src/types.ts`](packages/core/session/src/types.ts)：`SessionEventMap`（约 302 行起）是全部会话事件的清单——`turn/start`、`turn/end`、`step/start`、`step/end`、`user/message`、`developer/message`、`system/message`、`assistant/message`、`assistant/attempt`、`tool/call`、`tool/result`、`request/header`、`request/context`
- [`packages/core/session/src/index.ts`](packages/core/session/src/index.ts)：`Session` 类（304 行起）与 `SessionStore`（822 行起）；重点看 `append()` 的两段注释，它解释了「追加即提交」与「在追加点拒绝坏数据」
- [`packages/core/session/src/surface.ts`](packages/core/session/src/surface.ts)（777 行）：有序 surface 投影与替换校验，理解「模型历史由 surface 派生」
- [`packages/core/session/README.md`](packages/core/session/README.md) 的 Source map 表

**自测问题**：

1. 「model-visible ⟺ logged」为什么是硬约束？举一个「加了但没进日志」的模型可见输入的例子。
2. `assistant/message` 与 `assistant/attempt` 的区别是什么？什么情况下只有后者？
3. 什么是「surface」？为什么 surface 事件必须声明 `sourceEventSeqs`？
4. `Session.append()` 为什么要在写入点就校验 JSON 可序列化性，而不是等到落盘？

**动手验证**：

```sh
pnpm --filter @deepseek-ai/dsh-session test
```

阅读 [`packages/core/session/tests/`](packages/core/session/tests/) 里与 `deriveMessages`、surface 替换相关的 spec，把一个断言和源码对上。

**产出物**：列出 12 个 durable 会话事件的表格，每个写一句「谁产生、谁消费、是否进入模型历史」。

---

## 5. 第 4 阶段：工具注册表与执行管线（90 分钟）

**目标**：搞懂工具从「声明」到「模型可见 schema」到「受控执行」的完整链路，以及并发策略。

**必读**：

- [`docs/tool-execution-pipeline.md`](docs/tool-execution-pipeline.md)
- [`docs/subsystems/tools.md`](docs/subsystems/tools.md)
- [`packages/core/tools/src/index.ts`](packages/core/tools/src/index.ts)：`ToolsService`（113 行起），尤其 `execute()`（约 506 行）
- [`packages/core/tools/src/pipeline.ts`](packages/core/tools/src/pipeline.ts)：`ToolExecutionPipeline`（87 行起），即 prepare / dispatch / complete 三阶段
- [`packages/core/tools/src/contracts.ts`](packages/core/tools/src/contracts.ts)、[`schema.ts`](packages/core/tools/src/schema.ts)、[`batch.ts`](packages/core/tools/src/batch.ts)（并发与有序结果）
- 一个真实消费者示例：[`packages/shell/tool-bash/src/`](packages/shell/tool-bash/src/)（把「消费者」角色看清楚）

**自测问题**：

1. `ToolDefinition` 里哪些字段**不能**出现在模型请求里？为什么用显式 allowlist 而不是黑名单？
2. exclusive 与 parallel-safe 两类调用如何交错执行？为什么「需要比较兄弟调用」的工具必须 exclusive？
3. `tools/pre-execute`、`tools/execute`、`tools/post-execute` 三个 waterfall 各能做什么、不能做什么？
4. 工具失败时的结果如何回到模型上下文？

**动手验证**：

```sh
pnpm --filter @deepseek-ai/dsh-tools test
```

再看 [`packages/core/tools/tests/`](packages/core/tools/tests/) 里并发与顺序的 spec；把「有界滚动池」的并发上限（`maxParallelToolCalls` 默认 10）与 agent-loop 的配置项对应起来。

**产出物**：一份「新增一个工具需要动哪些包」的清单（声明侧 + 消费者侧 + 测试侧）。

---

## 6. 第 5 阶段：系统提示装配（60 分钟）

**目标**：理解 prompt 不是字符串拼接，而是「来源注册 → 组装 → 增量提交」的受控过程。

**必读**：

- [`docs/subsystems/system-prompt.md`](docs/subsystems/system-prompt.md)
- [`packages/core/system-prompt/src/index.ts`](packages/core/system-prompt/src/index.ts)：`SystemPrompt`（488 行起）、`assemble()`（约 693 行）、`PromptAssembly`（180 行起）
- [`packages/core/system-prompt/src/admission.ts`](packages/core/system-prompt/src/admission.ts)（追加 vs 重建的决策）
- [`packages/core/system-prompt/src/projection.ts`](packages/core/system-prompt/src/projection.ts)（每会话已提交 section 的恢复）

**自测问题**：

1. `systemUpdates()` 解决什么问题？它为什么要在「调用时刻」而不是「组装时刻」与已提交状态比较？
2. 增量追加与整体重建分别由什么触发？压缩（compaction）之后为什么先清空保留的增量再重建头部？
3. 提示词里的变量插值失败时会发生什么？

**动手验证**：找到 base bundle 里注入 prompt 文本的两个真实来源（`plan-mode` 的 `section` 配置、`agent-instructions`），追踪它们的文本如何进入 `system/message`。

**产出物**：写清「一段 prompt 文本从配置文件到模型请求」的完整路径与其中的日志事件。

---

## 7. 第 6 阶段：LLM 适配器与流式协议（90 分钟）

**目标**：掌握 provider 中立的消息词汇、流式分片、请求准备与冻结。

**必读**：

- [`docs/subsystems/llm-streaming.md`](docs/subsystems/llm-streaming.md)
- [`packages/llm/llm/src/index.ts`](packages/llm/llm/src/index.ts)：`LlmRuntime`（336 行起）、`LlmAdapter` 抽象类（190 行起）、`prepareCall()`（272 行起）
- [`packages/llm/llm/src/types.ts`](packages/llm/llm/src/types.ts)（`StreamChunk` 与内容块词汇）
- [`packages/llm/llm/src/assembler.ts`](packages/llm/llm/src/assembler.ts)（分片装配成块）
- [`packages/llm/llm/src/assistant-stream.ts`](packages/llm/llm/src/assistant-stream.ts)（紧凑时间流记录）
- [`packages/llm/llm/src/call-config.ts`](packages/llm/llm/src/call-config.ts)（默认值物化与请求冻结）
- 一个真实适配器：[`packages/llm/llm-deepseek/src/`](packages/llm/llm-deepseek/src/)（重点看 `transport.ts` 与 `sse.ts`）

**自测问题**：

1. `prepareCall()` 解决了什么？为什么「请求冻结」要区分冻结的身份与不冻结的取消信号？
2. adapter 默认值（如 reasoning effort）如何被物化，插件如何在不覆盖显式设置的前提下改动请求？
3. `StreamChunk` 的终止态有哪些？失败 attempt 如何被记录而不污染模型历史？

**动手验证**：`packages/test-support/llm-replay` 提供回放式适配器；用它在无 key 环境跑通一次完整请求，看请求与响应的实际形状。

**产出物**：一张「模型请求的字段来源表」：哪个字段来自 Session 选择、哪个来自插件配置、哪个来自 adapter 默认。

---

## 8. 第 7 阶段：Agent 接口与 agent-loop 驱动（120 分钟，核心）

**目标**：完整读懂一个回合是如何被驱动的——这是全仓库最值得精读的一段。

**必读**：

- [`docs/agent-lifecycle.md`](docs/agent-lifecycle.md)（Mermaid 时序图，与架构文档的 turn flow 对照读）
- [`docs/subsystems/core.md`](docs/subsystems/core.md)（`Agent` 契约、注册表、initiator scope）
- [`packages/core/agent/src/index.ts`](packages/core/agent/src/index.ts)：`AgentRegistry`（257 行起）、`CreateAgentOptions`（66 行起）
- [`packages/core/agent/src/runtime-types.ts`](packages/core/agent/src/runtime-types.ts)（`Agent` 接口与 `agent/*` 事件词汇）
- [`packages/core/agent-loop/src/index.ts`](packages/core/agent-loop/src/index.ts)：`AgentLoop`（289 行起）、工厂注册与配置型 agent 启动
- [`packages/core/agent-loop/src/agent.ts`](packages/core/agent-loop/src/agent.ts)：`ReactLoopAgent`（110 行起）——回合/步状态机、取消、失败恢复
- [`packages/core/agent-loop/src/inbox.ts`](packages/core/agent-loop/src/inbox.ts)：输入队列与认领语义
- [`packages/core/agent-loop/src/assistant-stream.ts`](packages/core/agent-loop/src/assistant-stream.ts)、[`runtime-context.ts`](packages/core/agent-loop/src/runtime-context.ts)
- [`packages/core/agent-loop/README.md`](packages/core/agent-loop/README.md)（先读「Use this package」，再读「Understand the implementation」）

**自测问题**：

1. 回合边界上「认领下一批输入」的规则是什么？为什么步之间只认领「next-step 输入」而不认领排队消息？
2. `agent/pre-step` 拒绝一个提议步之后，会发生什么？为什么「被认领的批次」不会被退回？
3. 取消发生在 `agent/request` 与 `prepareCall()` 两个异步阶段之间时，为什么「既不提交 system 也不提交 user」？
4. 失败步里未被应答的工具调用如何补记？为什么要写 `TOOL_OUTCOME_UNKNOWN` / `TOOL_NOT_STARTED` 两个不同的结果？
5. 重试为什么复用已提交的组装结果，而不重新做 `agent/pre-step` 与用户准入？

**动手验证**：

```sh
pnpm --filter @deepseek-ai/dsh-agent-loop test
```

重点读 [`packages/core/agent-loop/tests/contract-regressions.spec.ts`](packages/core/agent-loop/tests/contract-regressions.spec.ts) 与 `input-lifecycle.spec.ts`：把一条断言映射回 `agent.ts` 的具体分支。

**产出物**：一张自己的「回合时序表」——从 `turn/start` 到 `turn/end` 的每一步：谁调用谁、写了哪个日志事件、触发了哪个 waterfall。

---

## 9. 第 8 阶段：Scope 与按 Agent 组合（45 分钟）

**目标**：理解「全局 vs 按 Agent 作用域」注册，以及「最具体者胜」的遮蔽规则。

**必读**：

- [`docs/glossary.md`](docs/glossary.md) 的 agent-scope 一节
- [`docs/subsystems/scope.md`](docs/subsystems/scope.md)
- [`packages/core/scope/src/index.ts`](packages/core/scope/src/index.ts)：`createScope`（137 行起）、`scopeOf`、`scopeTarget`
- [`packages/core/scope/src/store.ts`](packages/core/scope/src/store.ts)（层与命名条目）
- [`packages/core/scope/README.md`](packages/core/scope/README.md)

**自测问题**：

1. 「注册视图向下继承，事件准入向上延伸」这句双向规则各自解决什么问题？
2. 为什么 scope 层级是「平」的——子 agent 靠 lineage 数据表达，而不是靠 scope 嵌套？
3. 一个被 restriction 过滤掉的继承工具，在提示词和执行上分别表现为什么？

**动手验证**：找一个真实的作用域注册例子（例如 `packages/preset/agent-preset/src/` 或 `packages/core/tools/src/agent-tools.ts`），确认「注册时可见性」与「派发时过滤」的一致性。

**产出物**：写出「为单个 Agent 换一套工具/人设」的两种手段及其区别（作用域注册 vs 预设）。

---

## 10. 第 9 阶段：持久化与 Session 格式版本（60 分钟）

**目标**：理解日志如何落盘、如何演进、为什么版本链是「相邻迁移」而不是「就地改写」。

**必读**：

- [`docs/session-format-status.md`](docs/session-format-status.md)（版本与状态的权威页）
- [`packages/session/session-persistence/src/`](packages/session/session-persistence/src/)（seam：`create`/`open`/`stat`/`list`/`export`）
- [`packages/session/session-persistence-jsonl/src/`](packages/session/session-persistence-jsonl/src/)（JSONL 后端：代际选择、独占发布、压缩）
- [`packages/session/session-format/src/`](packages/session/session-format/src/)（版本目录与链）
- 一个相邻迁移包：[`packages/session/session-format-v3-to-v4/src/`](packages/session/session-format-v3-to-v4/src/)
- [`packages/session/session-projection/src/index.ts`](packages/session/session-projection/src/index.ts)（投影 seam：已提交事件的折叠单元）

**自测问题**：

1. 文件名规则是什么（v0 与 v1+ 的差异）？为什么「已提交的代际路径永不重命名或删除」？
2. 「相邻迁移链」如何保证老会话仍可读？新版本发布时旧版本还支持什么？
3. 投影（projection）与「直接读日志」的差别是什么？为什么业务服务要等投影注册完成？

**动手验证**：在 `$DSH_HOME/sessions/` 下找到一次真实会话的 `session.v*.jsonl`，数一数事件行与 header 的版本号。

**产出物**：一张「会话在磁盘上的形态」草图：文件名、header、代际、事件行、附属 sidecar。

---

## 11. 第 10 阶段：能力 Seam 全景（60 分钟，选读）

**目标**：理解「换一个 provider，整条产品链跟着变」是怎么做到的。

**必读**：

- [`docs/capability-seams.md`](docs/capability-seams.md)（自动生成的依赖图；先看图，再看表）
- 挑一条完整链精读：shell —— [`packages/shell/shell/src/`](packages/shell/shell/src/)（Service Definition）、[`packages/shell/bash-local/src/`](packages/shell/bash-local/src/) 与 `bash-sandbox`（Provider）、[`packages/shell/tool-bash/src/`](packages/shell/tool-bash/src/)（Consumer）
- 顺带扫过：fs（`packages/fs/`）、sandbox（`packages/sandbox/`）、subprocess（`packages/subprocess/`）、subagent（`packages/subagent/`）、web（`packages/web/`）、mcp（`packages/mcp/`）、lsp（`packages/lsp/`）、compaction（`packages/compaction/`）

**自测问题**：

1. 以 shell 为例，三种角色分别在哪个包？消费者为什么不直接依赖本地实现？
2. 为什么「文件系统与子进程共用一个执行世界」很重要——把 Bash、PTY、LSP 一起搬到远端沙箱意味着什么？
3. `ctx.tools.execute()` 与「消费者各自实现工具」的差别在哪？

**动手验证**：把 `packages/bundle/base/cordis.patch.yml` 里 shell 相关的行读一遍，确认「换 provider」其实只是换一行配置。

**产出物**：列出你读过的 seam 清单，每条写「Definition / Provider / Consumer」三个包名。

---

## 12. 第 11 阶段：交互面——Web、SDK、ACP、Desktop（60 分钟，选读）

**目标**：知道同一套核心如何被四种宿主消费，以及「可重放的对话」与「实时状态」的界线。

**必读**：

- [`docs/subsystems/web-client.md`](docs/subsystems/web-client.md)、[`docs/subsystems/web-server.md`](docs/subsystems/web-server.md)
- [`packages/api/gateway/src/`](packages/api/gateway/src/)（Typert RPC 网关：把 live 服务投影到线上）
- [`packages/client/modules/src/`](packages/client/modules/src/)（浏览器侧插件图）
- [`packages/sdk/protocol/src/`](packages/sdk/protocol/src/) 与 [`packages/sdk/client/src/`](packages/sdk/client/src/)（JSON-RPC SDK）
- [`packages/acp/acp/src/`](packages/acp/acp/src/)（自动化协议）
- [`docs/subsystems/conversation.md`](docs/subsystems/conversation.md)（Chat 节点装配）
- Python 侧：[`python/sdk/src/deepseek_harness/`](python/sdk/src/deepseek_harness/)

**自测问题**：

1. `session/event`（可重放）与 `agent/*`（实时）各自的消费者是谁？为什么 SDK 用户应该消费前者？
2. 网关如何把一个 Cordis service 变成可远程调用的方法？访问控制由谁决定？

**动手验证**：

```sh
pnpm dsh --profile sdk --dump-config
```

对比 `web` profile，找出 RPC 相关的行。

**产出物**：一张「同一个会话在四种宿主里的呈现」对照表。

---

## 13. 第 12 阶段：测试策略与质量门（45 分钟）

**目标**：学会用仓库自带的验证手段检验自己的理解。

**必读**：

- [`docs/testing.md`](docs/testing.md)（分层：unit / coverage / e2e / expected / snapshot / web snapshot）
- [`docs/subsystems/`](docs/subsystems/README.md) 里的生成参考页（类型契约以生成页为准）
- [`snapshots/AGENTS.md`](snapshots/AGENTS.md)（录制的会话回放机制）
- 根 [`AGENTS.md`](AGENTS.md) 的 Commands 与 Conventions 两节

**自测问题**：

1. 为什么覆盖率门是 `test:coverage` 而不是 `test`？
2. 快照测试测的是「行为」还是「正确性」？录制的会话文件与被测代码是什么关系？
3. 产品可见的插件为什么必须有「真实组合」的测试，而不能只写单元测试？

**动手验证**：

```sh
pnpm run test --filter @deepseek-ai/dsh-agent-loop
pnpm run test:snapshot -t <某个用例名>
```

**产出物**：一份「我打算改动的面 → 该跑哪个检查」的对照（对应 `AGENTS.md` 里的 pre-push 检查矩阵）。

---

## 14. 附录 A：60 分钟速通版

只求建立整体认知时，按此顺序读，每项 5–15 分钟：

1. [`docs/architecture.md`](docs/architecture.md) 全文 —— 20 分钟。
2. [`docs/agent-lifecycle.md`](docs/agent-lifecycle.md) —— 5 分钟。
3. [`packages/bundle/base/cordis.patch.yml`](packages/bundle/base/cordis.patch.yml) —— 10 分钟，看「产品实际由什么组成」。
4. [`docs/glossary.md`](docs/glossary.md) —— 5 分钟。
5. `packages/core/agent-loop/src/agent.ts` 的前 200 行 —— 15 分钟，看回合状态机的骨架。
6. `packages/core/session/src/types.ts` 的 `SessionEventMap` —— 5 分钟，看全部会话事件。

读完你应该能回答：一个 prompt 从进入系统到变成一次模型请求，经过了哪几个服务？

---

## 15. 附录 B：核心包精读清单（12 个）

| 包 | 路径 | 为什么读它 | 建议投入 |
| --- | --- | --- | --- |
| `dsh-session` | [`packages/core/session/`](packages/core/session/) | 事件溯源地基、模型历史派生 | 2 小时 |
| `dsh-agent` | [`packages/core/agent/`](packages/core/agent/) | `Agent` 契约与注册表 | 1 小时 |
| `dsh-agent-loop` | [`packages/core/agent-loop/`](packages/core/agent-loop/) | 回合驱动，全仓库最核心 | 2.5 小时 |
| `dsh-tools` | [`packages/core/tools/`](packages/core/tools/) | 工具注册与执行管线 | 1.5 小时 |
| `dsh-system-prompt` | [`packages/core/system-prompt/`](packages/core/system-prompt/) | 提示装配与增量提交 | 1 小时 |
| `dsh-scope` | [`packages/core/scope/`](packages/core/scope/) | 作用域注册原语 | 45 分钟 |
| `dsh-llm` | [`packages/llm/llm/`](packages/llm/llm/) | provider 中立的消息与流 | 1.5 小时 |
| `dsh-llm-deepseek` | [`packages/llm/llm-deepseek/`](packages/llm/llm-deepseek/) | 真实适配器长什么样 | 1 小时 |
| `dsh-session-persistence` | [`packages/session/session-persistence/`](packages/session/session-persistence/) | 持久化 seam | 45 分钟 |
| `dsh-session-persistence-jsonl` | [`packages/session/session-persistence-jsonl/`](packages/session/session-persistence-jsonl/) | 磁盘形态与代际发布 | 1 小时 |
| `dsh-session-projection` | [`packages/session/session-projection/`](packages/session/session-projection/) | 事件折叠与服务化 | 45 分钟 |
| `dsh-shell` + `dsh-bash-local` + `dsh-tool-bash` | [`packages/shell/`](packages/shell/) | 一条完整 seam 链 | 1 小时 |

其余包在需要时按 `packages/README.md` 的分组表定位；`packages/experimental/` 明确标注为「评估中」，第一轮不必读。

---

## 16. 附录 C：读源码时的高频「陷阱」

这些规则写在 [`AGENTS.md`](AGENTS.md) 与 [`packages/AGENTS.md`](packages/AGENTS.md) 里，读代码时随时对照，它们解释了代码里大量「看起来啰嗦」的写法：

| 规则 | 代码里的表现 |
| --- | --- |
| 注册是副作用 | 每个 `ctx.effect()` / `ctx.on()` 都有对应 disposer；卸载路径一定会回滚 |
| waterfall 必须 `next()` | 监听器里出现 `next()`；不调用即短路 |
| 封闭联合用 `assertNever` | switch 末尾总有 `assertNever(x)` |
| 不允许新增 `as unknown` | 类型收窄靠判别字段，不靠强转 |
| 显式优于隐式默认值 | `resolve(request): Spec` 式的显式解析步骤，而不是 `?? default` 藏在 `run()` 里 |
| 配置化而非硬编码常量 | 部署差异在 `Config` 字段里，协议常量保持固定 |
| 错配必须响亮失败 | 缺失的引用在最早可解析点抛错，不静默跳过 |
| 模型可见即已记录 | 任何进入模型请求的东西都能从日志重建 |

看到「为什么不直接 XXX」的疑问时，先怀疑它违反了上面某条规则，再去 Agent Notes 找原因。

---

## 17. 附录 D：Agent Notes 与设计理由

代码解释「是什么」，Agent Notes 解释「为什么这样选」。需要设计动机时读：

- [`docs/agent-lifecycle.md`](docs/agent-lifecycle.md) 提到的决策记录，位于 [`.agents/notes/implemented/architecture/`](.agents/notes/implemented/architecture/)
- 关键主题：事件溯源会话、capability seam、请求可重建性、请求冻结证据、KV Cache 影响、并发工具执行

阅读规则：`.agents/notes/implemented/` 描述**当前事实**（现在时），`.agents/notes/archived/` 是冻结的历史（过去时），不要把归档笔记当作现行权威。

---

## 18. 附录 E：自测总表

覆盖全部阶段的核心问题，用于验收：

**架构层**

1. 一次模型请求的完整调用链是什么？涉及哪几个 `ctx.*` 服务？
2. 为什么没有「特权内核」？替换一个能力要改几个包？
3. durable 事件与 live 事件的判据是什么？谁该消费哪一类？

**核心层**

4. 会话日志为什么是模型上下文的唯一真相？`deriveMessages()` 从什么派生？
5. 一个 step 与一个 turn 的边界分别由谁划定？
6. 工具失败如何回到模型上下文？为什么未应答调用需要专门的结果码？
7. 提示词增量追加与整体重建的触发条件分别是什么？

**组合层**

8. profile 与 bundle 的层叠顺序是什么？后写者如何赢？
9. 作用域注册解决什么问题？「最具体者胜」在哪里实现？
10. 一个 seam 的三个角色是什么？以 shell 为例分别是谁？

**工程层**

11. 新增一个模型可见能力需要动哪些包？
12. 新增一个持久化事实需要动哪些包？（日志事件 + 投影 + 序列化 + 迁移）
13. 你的改动该跑哪些检查？（unit / coverage / snapshot / e2e / web snapshot 的选择依据）

---

## 19. 附录 F：常用命令速查

```sh
# 组合真相
pnpm dsh --profile web --dump-config
pnpm dsh --profile headless --dump-config

# 单包测试与类型
pnpm --filter @deepseek-ai/dsh-agent-loop test
pnpm run typecheck

# 快速文档检查
pnpm run test:docs

# 快照回放（不需要 key）
pnpm run test:snapshot -t <用例名>

# 构建与聚合检查
pnpm run build:artifacts
pnpm run build:check
```

命令语义与 CI 归属见根 [`AGENTS.md`](AGENTS.md) 的 Commands 一节。

---

## 20. 结语：读完之后

完成本导读后，你应该能：

- 在陌生包里用 `packages/README.md` 的分组表 + `docs/capability-seams.md` 的图在 5 分钟内定位到相关代码；
- 解释一次会话从用户输入到模型响应再到工具执行与落盘的完整路径；
- 判断一个新需求应该做成「新插件」「新 provider」还是「改现有包」，并说出理由；
- 按仓库的既有约定（注册即副作用、模型可见即已记录、seam 三角色、错配响亮失败）写出符合风格的新代码；
- 用快照与覆盖率门验证自己的改动，而不是只跑一遍单测。

后续深入方向：按 [`packages/experimental/README.md`](packages/experimental/README.md#status) 了解前沿能力；按 [`.agents/skills/`](.agents/skills/) 学习本仓库的工作流（写包、加工具、加适配器、评审）；按 [`docs/cookbook/extension-cookbook.md`](docs/cookbook/extension-cookbook.md) 查「某个需求该用哪个扩展点」。
