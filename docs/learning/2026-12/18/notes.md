# 2026-12-18 · 从 REPL 到 Agent Loop

[当天总结](README.md) · [计划](plan.md) · [材料](materials.md) · [中英概念表](../../glossary.md)

> 只读根目录的 `package.json`，告诉我 `typecheck` 脚本是什么，不要执行它。

用这一个问题区分三件事：**用户提交几次、模型被调用几次、界面收到多少事件**。在下面的例子里，分别是一次、两次和多次。`tsc --noEmit` 是查到的脚本内容，不是类型检查的运行结果。

[两轮推演](#agent-loop) · [工具结果的去向](#两条数据流) · [State 与 Ref](#state-and-ref) · [取消与重入](#queryguard) · [大文件设计](#模块边界) · [源码映射](#source-maps)

## 主线：从回车到回答

### REPL

**答疑 · 读取、求值、输出、循环。** REPL 是 Read–Eval–Print Loop 的缩写，描述一种交互方式。在 Python 交互环境里，给变量赋值后可以在下一行使用它。程序显示结果后不退出，而是等待新输入。

在 Claude Code 的普通交互路径中，`main.tsx` 完成初始化，`replLauncher.tsx` 挂载 `REPL.tsx`。从用户按回车开始，按**调用顺序**读，而不是按函数定义的先后读：

| 时刻 | 经过哪里 | 负责什么 |
|---|---|---|
| 输入 | `PromptInput` → `onSubmit` → `handlePromptSubmit` | 接收输入，交由 `processUserInput` 处理，得到消息和 `shouldQuery`。 |
| 启动 | `onQuery` → `onQueryImpl` | 管理本次查询、追加消息。若 `shouldQuery` 为假，在此返回；否则准备上下文、权限回调和工具环境。 |
| 运行 | `query()` → `queryLoop()` | 在一次提交内调用模型，按需调度工具，决定继续还是停止。 |
| 回显 | `onQueryEvent` → `Messages` | 消费文字、工具进度和消息等事件，更新终端，不必等最终答案。 |

> A REPL waits for your next input. An agent loop can take several steps to answer your current question.

交互式终端直接调用 `query()`，非交互式 `-p` 模式则经 `QueryEngine` 到达 `query()`。两者共用核心循环，但入口不同。[对照源码](materials.md#终端交互)

### Agent loop

**主线 · `shouldQuery` 管“要不要开始”，`needsFollowUp` 管“这一轮有没有工具请求需要跟进”。** 下面是根据源码手推的普通获准路径，不是真实调用日志。假设文件不在已有上下文里，没有重试或提前中止。

```mermaid
sequenceDiagram
    participant R as 终端 REPL
    participant Q as Agent 循环
    participant M as 模型
    participant T as 工具系统
    R->>Q: 提交一次查询
    Q->>M: 第一轮：问题和可用工具
    M-->>Q: 请求 Read，编号 r1
    Q->>T: 校验参数、检查权限，获准后读取
    T-->>Q: 返回与 r1 对应的文件内容
    Q-->>R: 报告工具结果
    Q->>M: 第二轮：原历史、本轮请求、工具结果
    M-->>Q: 脚本是 tsc --noEmit
    Q-->>R: 显示回答，结束本次查询
```

| 观察点 | 第 1 轮 | 第 2 轮 |
|---|---|---|
| `messagesForQuery` | 用户的问题，还没有目标文件内容 | 原历史、模型提出的 `Read` 请求及对应结果 |
| `assistantMessages` | 带 `tool_use` 的模型消息 | 直接回答 `tsc --noEmit` |
| `toolResults` | 收到文件读取结果 | 本轮没有新结果 |
| `needsFollowUp` | 从 `false` 变为 `true` | 重新初始化为 `false`，保持不变 |
| 下一步 | 把三组消息合在一起，更新 `state`，回到循环开头 | 没有工具请求，也没有其他继续条件，正常结束 |

**第二轮的 `toolResults` 为空，为什么模型还知道文件内容？** 第一轮的结果已进入第二轮的历史。每轮重新建的是本轮的收集容器，不是把整段对话清空。`needsFollowUp` 也必须重置，否则上一轮的请求会被误算到这一轮。

循环检查回复里实际出现的 `tool_use`，不能只看 `stop_reason`。没有新请求时，还可能因恢复逻辑或停止钩子而继续；反过来，即使有请求，取消或达到已配置的 `maxTurns` 也能阻止进入下一轮。

> The first model call asks for the file. The second uses the file contents to answer the question.

### Tool calls

**主线 · 请求不等于执行。** 模型生成结构化的 `tool_use`，包含工具名、参数和请求 ID。程序返回 `tool_result`，其中的 `tool_use_id` 指回原请求。这样，同一轮请求读取两个文件时，即使结果返回的顺序不同，也知道哪个结果属于哪个文件。

| 情况 | 实际执行 `Read` | 模型能得到的信息 |
|---|---|---|
| 读取成功 | 是 | 文件内容 |
| 读到空文件 | 是 | 文件中没有内容 |
| 权限被拒 | 否 | 拒绝原因，不能推断文件内容 |

> The request was denied, so we don't know what's in the file.

### 两条数据流

**主线 · 工具结果既要让人看见，也要让模型知道。** 对照 [`query.ts` 第 1386–1400 行](../../../../src/query.ts#L1386-L1400)，同一条工具消息有两个去向：

| 去向 | 代码动作 | 解决的问题 |
|---|---|---|
| 当前调用者 | `yield update.message` → REPL 的 `onQueryEvent` | 界面现在能显示什么进度或结果？ |
| 下一轮模型 | `toolResults.push(...)` → [下一轮的消息列表](../../../../src/query.ts#L1716) | 模型下次推理时能依据什么信息？ |

`push` 前会把消息转换成 API 需要的格式并筛选，并不是把屏幕上的所有事件原样交给模型。**如果只做 `yield`，用户可能已看到结果，模型下一轮却缺少与请求匹配的结果。**

`query()` 和 `queryLoop()` 都是**异步生成器**（`async function*`）。`yield` 每次交出一个值，`yield*` 把内层生成器的输出转交给外层调用者，REPL 用 `for await...of` 逐个接收。这解释了为什么一次模型调用可以对应很多次界面更新。

开启流式工具执行时，程序可以在模型输出期间启动工具并收取已完成的结果，之后再取剩余结果。否则由 `runTools()` 在本轮模型输出结束后调度。两条路径都要把结果交给下一轮。

> We stream updates to the UI so the user can follow along. We also add the tool results to the conversation so the model can use them on its next turn.

**为后面的练习留一个接口**：循环调用 `deps.callModel`，而不是固定调用某个模型服务。这是依赖注入（dependency injection）。给它提供预设回复，就可以在离线练习中重现“先请求工具，再回答”的过程。

## 答疑与设计：终端怎样跟上异步任务

### TSX and Ink

`.ts` 和 `.tsx` 都能写 TypeScript，区别是 `.tsx` 允许写 JSX。JSX 用标签一样的语法描述组件，不等于 HTML，也不要求浏览器。React 管理组件和状态，渲染器决定把它们显示在哪里。

例如 `REPL.tsx` 里的 `PromptInput` 和 `Messages` 是组件。网页通常由 React DOM 渲染，本仓库通过[内部封装的 Ink](../../../../src/ink.ts#L18-L36) 渲染终端界面（TUI）。`Box` 负责布局，`Text` 显示文字。这样可以在原处刷新输入框和进度，而不是每次都追加一行日志。

> JSX describes the interface. Ink renders React components in the terminal instead of a browser.

### State and Ref

**刚提交消息，React 还没来得及重画界面，查询能读到新消息吗？** 可以，因为这里的 `setMessages` 主动维护了两种读法。

| 保存方式 | 跨渲染保留吗？ | 修改后立即读取 | 会安排重新渲染吗？ |
|---|---|---|---|
| 函数内普通局部变量 | 下次执行函数时重新初始化 | 读到本次赋的新值 | 不会 |
| State：`messages` | 会 | 当前回调中仍是本次渲染的快照 | 设置不同的值时会 |
| Ref：`messagesRef.current` | 会 | 读到刚写入的值 | 单独修改不会 |

在[消息更新函数](../../../../src/screens/REPL.tsx#L1198-L1222)中，先写 `messagesRef.current`，再调用 React 的状态更新函数。于是 `onQuery` 可以[立刻取到最新历史](../../../../src/screens/REPL.tsx#L2906)。输入框的 `inputValue` 和 `inputValueRef` 也采用[同样的做法](../../../../src/screens/REPL.tsx#L1360-L1361)。两者不会自动同步，也不必给每个 State 都配一个 Ref。

> State is a snapshot for a particular render. A ref lets a callback read the latest value without waiting for the next render.

### QueryGuard

**主线 · 谁防止两个主查询同时改同一段会话？** `QueryGuard` 把这个问题拆成三个状态：`idle`（空闲）、`dispatching`（已预留，正在准备）、`running`（正在执行）。准备期间也算忙，普通新输入通常先排队。这与同一轮的多个工具能否并行是两回事。

只用“忙或闲”还不够。假设 A 被取消，B 随即开始，A 的 `finally` 却最后才执行。如果 A 无条件清除忙碌状态，B 就失去了保护。`tryStart()` 返回代次编号，`forceEnd()` 使旧编号失效，`end(generation)` 只允许当前代次结束运行。这样，迟到的 A 不能把 B 标成空闲。

> A generation check prevents a cancelled request from clearing the state of a newer one.

### 模块边界

**主线 · 五千行是否太长？** 行数提醒我们检查设计，但不能证明代码由 AI 编写，也不能单独判断质量。`main.tsx` 作为组合根（composition root）要连接很多模块；`REPL.tsx` 则同时协调输入、消息、权限、取消和渲染。真正要问的是：改动一条规则时，会牵动多少无关行为？

单一职责原则关注的是**变化原因**。`QueryGuard` 是一个例子：把“谁能开始、谁能结束”放在一起提高内聚，让它不依赖界面也能验证，降低耦合。要进一步拆分，先用“取消 A 后立即提交 B”这样的用例固定行为，再一次提取一组边界明确的规则，不按行数硬切。

> I'd split the component by responsibility, not by line count.

## 答疑与工具：查脚本、执行和发布

### PowerShell pipeline

**答疑 · 从文本到对象，再取属性。** [只读练习](materials.md#只读练习)中的 `Get-Content -Raw -Encoding UTF8` 把整个文件读成一个字符串。管道 `|` 把它传给 `ConvertFrom-Json`，后者把 JSON 解析为对象。括号让这一步先完成，随后 `.scripts.typecheck` 逐层取值。

`.\package.json` 里的点表示当前目录，`.scripts` 里的点表示访问属性。最终拿到的 `tsc --noEmit` 仍是字符串，PowerShell 不会把它当命令自动执行。

> I looked up the script in `package.json`. I didn't run it.

### Bun

**答疑 · 运行时和开发工具。** 运行时（runtime）提供执行代码的环境。Bun 和 Node.js 都能运行 JavaScript；Bun 还可以直接运行 TypeScript，集成了包管理、测试和打包等工具。

工具具备某种能力，不代表项目就用它做这件事。本仓库根项目的 `build` 脚本由 Bun 运行，脚本再调用 esbuild 打包；`typecheck` 则交给 TypeScript 编译器 `tsc`。

> In this project, Bun runs the build script, esbuild bundles the code, and TypeScript checks the types.

### Static type checking

**答疑 · 静态类型检查。** `tsc --noEmit` 运行的是 TypeScript 编译器，不是应用。它检查代码里的类型是否匹配，不输出编译后的 JavaScript。Bun 能执行某个文件，不意味着它已经通过完整类型检查。

假设函数 `double(n: number): number` 应该返回输入的两倍：

- 调用 `double("3")` 传入字符串，类型检查就能发现问题，无需执行函数。
- 如果函数误写成直接返回 `n`，输入和输出仍是数字，类型检查可以通过。单元测试检查 `double(3)` 是否返回 `6`，才能暴露这个行为错误。

> The types are correct, but the result is wrong. We need a test that checks the expected behavior.

### Source maps

**答疑 · `REPL.tsx` 最后一行为什么那么长？** `sourceMappingURL` 告诉调试器去哪里找源码映射。这里的 `data:` 表示映射就嵌在文件里，Base64 是编码，不是加密。读交互逻辑时可以跳过这一行。

- `mappings` 回答“生成代码的这个行列位置，对应原文件的哪里？”
- `sourcesContent` 回答“原文件里写了什么？”这份内联映射里有转换前的文本，但这个字段是可选的，并非所有映射都保存源码全文。

答疑中讨论的 [Claude Code 发布事件](materials.md#发布案例)涉及随安装包公开的外部映射，和这里的内联形式不同。**构建决定生成什么，发布决定别人拿到什么。** 调试资料可以供内部使用，发布前仍需检查最终包的内容。客户端实现被暴露，不等于模型权重被公开。

> A source map links generated code back to its original location. It can also contain the original source text.

### MCP

**主线 · 协议和具体工具要分开。** MCP（Model Context Protocol）规定客户端如何与服务端交互。MCP Explorer 是一个具体的服务端，提供搜索源码等工具。构建 Explorer 是把它编译成可运行的程序；注册则是让客户端知道如何连接它。这两步都不是在构建整个 Claude Code。

第一课用内置 `Read` 就能讲清循环。第五周再比较：MCP 的 `tools/list` 用来发现服务端提供的工具，而 Explorer 的 `list_tools` 是其中一个工具，用来列出目标源码中的工具。

> MCP is the protocol. Explorer is a server that implements it.
