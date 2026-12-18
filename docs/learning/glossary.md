# 中英概念表

[返回学习档案](README.md) · 先遮住英文列，用自己的话解释。点击术语回看当天的例子。

## 终端交互与状态

| 术语与笔记 | 中文要点 | How to explain it |
|---|---|---|
| [REPL · Read–Eval–Print Loop](2026-12/18/notes.md#repl) | 读取输入、求值、显示结果，再等待输入的交互模式。 | A REPL reads your input, evaluates it, prints the result, and waits for more input. |
| [JSX / TSX](2026-12/18/notes.md#tsx-and-ink) | JSX 用标签语法描述组件；`.tsx` 允许在 TypeScript 中使用 JSX。 | We use a `.tsx` file because the component contains JSX, not because it runs in a browser. |
| [Ink / Terminal UI (TUI)](2026-12/18/notes.md#tsx-and-ink) | Ink 把 React 组件渲染成终端用户界面。 | Ink lets us build an interactive terminal interface with React components. |
| [React state](2026-12/18/notes.md#state-and-ref) | 状态是本次渲染的快照；更新状态会请求重新渲染。 | Setting state doesn't change the value you already read in the current render. |
| [React ref](2026-12/18/notes.md#state-and-ref) | 引用在多次渲染之间保留，写入 `.current` 本身不会触发重绘。 | We keep the latest input in a ref so a callback can read it immediately. |
| [State machine](2026-12/18/notes.md#queryguard) | 状态机明确规定有哪些状态、哪些转换合法。 | The guard treats a pending dispatch as active so a second query can't slip in. |
| [Race condition](2026-12/18/notes.md#queryguard) | 竞态条件：结果错误地依赖异步操作的先后顺序。 | A cancelled request might finish cleaning up after the next request has already started. |

## 模型与工具

| 术语与笔记 | 中文要点 | How to explain it |
|---|---|---|
| [Agent loop](2026-12/18/notes.md#agent-loop) | 智能体循环：同一个任务可以经历多轮模型调用。 | In an agent loop, the host sends tool results back to the model so it can decide what to do next. |
| [Async generator](2026-12/18/notes.md#两条数据流) | 异步生成器可以多次产出值，调用者逐个异步接收。 | An async generator yields events as they become available instead of returning everything at the end. |
| [Tool call](2026-12/18/notes.md#tool-calls) | 工具调用请求：模型提出操作，宿主程序决定能否执行。 | The model requests a tool call. The host checks permissions before running the tool. |
| [Tool result](2026-12/18/notes.md#tool-calls) | 工具结果：用请求 ID 对应原调用，可以是数据，也可以是错误。 | Each tool result includes the ID of the request it answers, even if the request failed. |
| [Streaming tool execution](2026-12/18/notes.md#两条数据流) | 流式工具执行：模型还在输出时，已收到的完整工具请求就可以开始处理。 | The host can start processing a tool request while the model is still streaming its response. |
| [Dependency injection](2026-12/18/notes.md#两条数据流) | 依赖注入：由外部提供具体实现，方便替换为模拟服务。 | We can test the loop offline by injecting a fake model that returns scripted responses. |
| [MCP · Model Context Protocol](2026-12/18/notes.md#mcp) | 模型上下文协议：客户端和服务端约定如何发现、调用外部工具等。 | MCP gives clients a standard way to discover and call tools provided by a server. |

## 运行、检查与发布

| 术语与笔记 | 中文要点 | How to explain it |
|---|---|---|
| [PowerShell pipeline](2026-12/18/notes.md#powershell-pipeline) | 管道把一个命令输出的对象传给下一个命令。 | A PowerShell pipeline passes objects from one command to the next. |
| [Runtime](2026-12/18/notes.md#bun) | 运行时：为代码提供执行环境，如 Bun 或 Node.js。 | A runtime provides the environment in which your code executes. |
| [Bun](2026-12/18/notes.md#bun) | 能运行 JavaScript 和 TypeScript 的运行时，也集成了开发工具。 | Bun can run TypeScript directly, but it doesn't perform a full type check when it runs a file. |
| [Static type checking](2026-12/18/notes.md#static-type-checking) | 静态类型检查：不运行应用就能发现类型不匹配。 | Static type checking catches type mismatches without running the application. |
| [Unit test](2026-12/18/notes.md#static-type-checking) | 单元测试：用具体输入检查一小段代码的行为是否符合预期。 | A unit test checks how a small piece of code behaves under specific conditions. |
| [Source map](2026-12/18/notes.md#source-maps) | 源码映射把生成代码的位置对应到原始位置，可选地保存源码文本。 | A source map helps a debugger show the original line of code behind an error. |
| [Build vs. publish](2026-12/18/notes.md#source-maps) | 构建产生文件，发布决定交付哪些文件。 | We generate source maps for debugging, but we don't have to ship them to users. |

## 模块设计

| 术语与笔记 | 中文要点 | How to explain it |
|---|---|---|
| [Composition root](2026-12/18/notes.md#模块边界) | 组合根：把依赖和模块组装成应用的入口。 | The composition root wires the application together. It doesn't need to implement every feature. |
| [Single responsibility principle (SRP)](2026-12/18/notes.md#模块边界) | 单一职责原则：模块应有一个主要的变化原因，不按行数判断。 | The question is how many independent reasons this module has to change. |
| [Cohesion and coupling](2026-12/18/notes.md#模块边界) | 内聚看模块内部的职责是否相关，耦合看模块之间有多少依赖。 | Keeping query lifecycle rules together makes them easier to test independently of the UI. |
