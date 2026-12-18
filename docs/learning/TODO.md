# Claude Code 源码学习 TODO

**当前：第 1 周 · 第 2 课 Agent Loop** ｜ 更新于 2026-12-19 ｜ 每周约 5–8 小时

已讲过：一次 `Read` 的往返、`REPL.tsx`、`QueryGuard`、大文件的职责划分，以及 `queryLoop()` 的主流程。**讲过不等于完成**，勾选由你确认。

**下一步：做 1.4 和 1.5。** 手推一次读文件的两轮对话，再解释为什么终端显示了工具结果，模型却要等到下一轮才能看到它。

目标：用预设的模型回复和内存中的样本文件，独立实现一个可离线演示的微型 Coding Agent。前四周不需要搭建 Claude Code 运行环境；MCP Explorer 留到第五周。

## 第 1 周 · 从用户输入到 Agent Loop

### 第 1 课：一次 `Read` 的完整路径

- [ ] 1.1 只读根目录 `package.json`，找出 `scripts.typecheck`，不执行脚本。
- [ ] 1.2 从 `src\screens\REPL.tsx` 的 `onSubmit` 跟到 `query()`，再从 `onQueryEvent` 跟到消息显示；说明 `messages` 与 `messagesRef` 的分工。
- [ ] 1.3 比较交互终端、`-p` 和子 Agent 的 `query()` 入口，指出哪条路径经过 `QueryEngine`。

### 第 2 课：模型为什么会被调用两次

- [ ] 1.4 手推“第一轮请求 `Read`、第二轮直接回答”，逐轮写出 `turnCount`、`assistantMessages`、`toolResults`、`needsFollowUp`。
- [ ] 1.5 对照 `src\query.ts:1386、1395、1716`，分别画出工具结果通往终端和下一轮模型的路径。
- [ ] 1.6 区分 `shouldQuery` 和 `needsFollowUp`，解释后者为什么每轮重置，以及下一轮为什么要保留工具请求和对应结果。
- [ ] 1.7 比较直接回答、同轮请求多个工具、读取被拒三种情况，分别数清模型调用和工具实际执行的次数。
- [ ] 1.8 用“取消后立即重新提交”解释 `QueryGuard` 的代次编号如何防止旧请求清理新请求的状态。
- [ ] 1.9 **验收**：合上源码画出一次 `Read` 的流程图，标明拒绝时跳过哪一步，以及正常结束和达到轮次上限的区别。

## 第 2 周 · 写出最小循环

- [ ] 2.1 跟读 `src\query.ts` 的 `query()`、`queryLoop()` 和 `deps.callModel`，解释 `yield`、`yield*` 与 `for await...of` 各自的作用。
- [ ] 2.2 对照 `src\query\deps.ts`，用预设回复替代真实模型，写出可接收工具结果的循环。
- [ ] 2.3 实现停止条件和 `maxTurns`，区分工具触发的下一轮、错误恢复和停止钩子要求的继续。
- [ ] 2.4 **验收**：离线演示直接回答、一次工具往返、持续请求工具直到超限三条路径，记录每条路径的停止原因。

## 第 3 周 · 工具、权限与调度

- [ ] 3.1 从 `src\Tool.ts`、`src\tools.ts` 跟到 `FileReadTool`，找到工具名、参数约束、执行函数和结果封装。
- [ ] 3.2 在 `src\services\tools\toolExecution.ts` 找到输入校验和权限判断，给模拟 `Read` 加允许列表。
- [ ] 3.3 对比 `toolOrchestration.ts` 与 `StreamingToolExecutor.ts`，说明哪些调用可以并发、何时收集结果。
- [ ] 3.4 **验收**：拒绝时不读取数据；两次读取乱序返回时，仍能用 `tool_use_id` 配对。

## 第 4 周 · 提示词、上下文与记忆

- [ ] 4.1 对照 `src\context.ts` 和 `src\constants\prompts.ts`，列出一轮请求实际带入的提示词、上下文和历史。
- [ ] 4.2 跟读 `src\services\compact\autoCompact.ts`，区分压缩阈值、触发判断和执行过程。
- [ ] 4.3 对照 `src\memdir\memdir.ts`，用例子区分当前会话摘要与跨会话记忆。
- [ ] 4.4 **验收**：比较长对话压缩前后，确认目标、未完成事项和待回填的工具请求没有丢失。

## 第 5 周 · MCP Explorer 与 Skill

- [ ] 5.1 区分构建 Explorer、注册服务和运行 Claude Code；说明客户端与服务端如何通过 stdio 通信。
- [ ] 5.2 对照 `src\services\mcp\client.ts` 与 `mcp-server\src\server.ts`，区分协议方法 `tools/list` 和 Explorer 工具 `list_tools`。
- [ ] 5.3 跟踪 `search_source` 的参数声明、`tools/call` 和结果回填；对照第一周本地搜索的 `needsFollowUp = true`。
- [ ] 5.4 **验收**：画出一次 MCP 请求与响应，说明内置 `Read`、MCP 工具和 Skill 分别由谁提供指令、谁执行操作。

## 第 6 周 · 子 Agent 与综合演示

- [ ] 6.1 在 `src\tools\AgentTool\runAgent.ts` 找出子任务如何复用 `query()`，比较主、子任务的消息、工具权限与轮次上限。
- [ ] 6.2 复用自己的循环，让子任务只读取指定样本，只向主任务返回摘要。
- [ ] 6.3 **验收**：独立演示正常完成、拒绝读取、超出轮次上限，并说明如何防止子任务状态影响主任务。

## 怎样查漏和更新

每次开始新课或新阶段，先查看本页未勾项，再更新顶部日期、当前位置和下一步，补入新增练习及验收标准。保留已有勾选、个人备注和跨阶段遗留项；只有你勾选或明确确认的任务才算完成。每日笔记记录学习过程，本页统一跟踪进度。

**PowerShell**（在仓库根目录列出所有未勾项）：

```powershell
Select-String -Path .\docs\learning\TODO.md -Pattern '^- \[ \] .+' |
  Select-Object LineNumber,Line
```

**VS Code 正则**（在本文件按 `Ctrl+F`，开启 `.*`，按 `F3` 逐项跳转）：

```regex
^- \[ \] .+
```
