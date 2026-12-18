# 2026-12-18 · 练习与源码阅读材料

[当天总结](README.md) · [计划](plan.md) · [笔记](notes.md)

以下行号对应版本 `6a25909`。在仓库根目录运行 PowerShell，或在 VS Code 打开指定文件，按 `Ctrl+F`，开启正则 `.*` 和区分大小写 `Aa`。用 `F3` / `Shift+F3` 前后跳转，已知行号用 `Ctrl+G`。版本变化后，优先按符号定位。

## 只读练习

**PowerShell**：读取根目录 `package.json` 的 `scripts.typecheck`。

```powershell
(Get-Content -Raw -Encoding UTF8 .\package.json | ConvertFrom-Json).scripts.typecheck
```

**VS Code**：在 `package.json` 中高亮同一个键值对。

```regex
"typecheck"\s*:\s*"[^"]+"
```

对照[第 19 行](../../../../package.json#L19)，预期值为 `tsc --noEmit`。两种方法都只查定义，不执行脚本。[逐段解释](notes.md#powershell-pipeline)

## 终端交互

普通交互启动路径：[cli.tsx](../../../../src/entrypoints/cli.tsx#L295) → [main.tsx](../../../../src/main.tsx#L3798) → [replLauncher.tsx](../../../../src/replLauncher.tsx#L12-L21) → [REPL 组件](../../../../src/screens/REPL.tsx#L572)。

**PowerShell**：只显示命中的片段，避免整行 JSX 占满终端。

```powershell
$p = 'const on(Submit|Query|QueryImpl|QueryEvent) =|await handlePromptSubmit\(|if \(!shouldQuery\)|of query\(|onQueryEvent\(event\)|<Messages\b|<PromptInput\b'
Select-String -Path .\src\screens\REPL.tsx -CaseSensitive -Pattern $p |
  ForEach-Object { '{0}: {1}' -f $_.LineNumber, $_.Matches[0].Value }
```

**VS Code**：打开 `src\screens\REPL.tsx`。

```regex
const on(Submit|Query|QueryImpl|QueryEvent) =|await handlePromptSubmit\(|if \(!shouldQuery\)|of query\(|onQueryEvent\(event\)|<Messages\b|<PromptInput\b
```

预期 **12 处**。先按普通请求的执行顺序走下面 10 处，再看另外两处。

| 顺序 | `REPL.tsx` 行号 | 阅读重点 |
|---|---|---|
| 输入 | [4903](../../../../src/screens/REPL.tsx#L4903) → [3142](../../../../src/screens/REPL.tsx#L3142) → [3490](../../../../src/screens/REPL.tsx#L3490) | `PromptInput` 如何连接 `onSubmit`？进入 `handlePromptSubmit.ts` 看[处理输入](../../../../src/utils/handlePromptSubmit.ts#L476)和[回调 `onQuery`](../../../../src/utils/handlePromptSubmit.ts#L560)。 |
| 启动 | [2855](../../../../src/screens/REPL.tsx#L2855) → [2661](../../../../src/screens/REPL.tsx#L2661) → [2730](../../../../src/screens/REPL.tsx#L2730) | `onQuery` 管理生命周期，[调用](../../../../src/screens/REPL.tsx#L2918) `onQueryImpl`。若 `shouldQuery` 为假，会跳过什么？ |
| 调用与回显 | [2793](../../../../src/screens/REPL.tsx#L2793) → [2802](../../../../src/screens/REPL.tsx#L2802) → [2584](../../../../src/screens/REPL.tsx#L2584) → [4570](../../../../src/screens/REPL.tsx#L4570) | `for await...of` 从哪里取事件？`onQueryEvent` 怎样把消息交给界面？ |

另外两处是[队列提交 3862](../../../../src/screens/REPL.tsx#L3862) 和[历史记录界面 4402](../../../../src/screens/REPL.tsx#L4402)，不是一次普通提交必须再经过的步骤。

## 循环速览

**PowerShell**：第一遍只看 `src\query.ts` 中的五个决策点。

```powershell
Select-String -Path .\src\query.ts -SimpleMatch -Pattern 'deps.callModel', 'needsFollowUp = true', 'if (!needsFollowUp)', 'const toolUpdates', "reason: 'next_turn'" |
  Select-Object LineNumber,Line
```

**VS Code**：打开 `src\query.ts`。

```regex
deps\.callModel|needsFollowUp = true|if \(!needsFollowUp\)|const toolUpdates|reason: 'next_turn'
```

预期 **5 处**：659 调用模型、834 发现工具请求、1062 判断是否可结束、1380 执行工具或收取剩余结果、1725 标记进入下一轮。

想连同**前后各 10 行**一起读，在上面的 PowerShell 命令中去掉管道和 `Select-Object`，给 `Select-String` 加上 `-Context 10,10`。VS Code 则改用下面的多行正则：

```regex
^(?:.*\n){0,10}.*(?:deps\.callModel|needsFollowUp = true|if \(!needsFollowUp\)|const toolUpdates|reason: 'next_turn').*(?:\n.*){0,10}
```

## 循环精读

**PowerShell**：第二遍跟踪每轮初始化、两处结果收集和跨轮传递。

```powershell
$p = 'while \(true\) \{|let needsFollowUp|deps\.callModel|needsFollowUp = true|!needsFollowUp|const toolUpdates|toolResults\.push\($|messages: \[\.\.\.messagesForQuery,'
Select-String -Path .\src\query.ts -CaseSensitive -Pattern $p |
  Select-Object LineNumber,Line
```

**VS Code**：仍在 `src\query.ts` 中查找。

```regex
while \(true\) \{|let needsFollowUp|deps\.callModel|needsFollowUp = true|!needsFollowUp|const toolUpdates|toolResults\.push\($|messages: \[\.\.\.messagesForQuery,
```

预期 **9 处**：307、558、659、834、854、1062、1380、1395、1716。带着[手推表](plan.md#手推两轮)读，特别比较 854 和 1395 两次收集结果的时机。

## 源码路线

以下是 `src\query.ts` 的六段精读范围。先找每段的输入、输出，再看分支。

| 阅读顺序 | 观察点 |
|---|---|
| 1. [219–320：启动](../../../../src/query.ts#L219-L320) | `query()` 如何借 `yield*` 转发 `queryLoop()` 的事件？哪些数据保存在循环外的 `state` 里？ |
| 2. [551–567：初始化](../../../../src/query.ts#L551-L567) → [659：调用模型](../../../../src/query.ts#L659) | 哪些数组每轮重新创建？对照[依赖注入入口](../../../../src/query/deps.ts#L33)，谁提供 `callModel`？ |
| 3. [824–865：识别请求](../../../../src/query.ts#L824-L865) | 找到 `tool_use`、`needsFollowUp` 和流式执行器。第 854 行为何已经可能有结果？ |
| 4. [1062：无工具请求](../../../../src/query.ts#L1062) → [1267–1357：停止条件](../../../../src/query.ts#L1267-L1357) | 哪些情况还会继续？在哪里正常返回？ |
| 5. [1380–1408：执行或收集](../../../../src/query.ts#L1380-L1408) | 对照 `getRemainingResults()` 和 `runTools()`。解释 1386 的 `yield` 与 1395 的 `push` 有什么不同。 |
| 6. [1679–1729：下一轮](../../../../src/query.ts#L1679-L1729) | 查看 `maxTurns` 检查、1716 的三组消息和 1727 的状态更新，再回到 307。 |

## 大文件定位

**PowerShell**：比较启动文件和交互组件，先找函数边界。

```powershell
$p = 'async function (main|run)\(|\.action\(async \(prompt|function REPL\(|const on(Query|Submit) =|function onCancel\('
Select-String -Path .\src\main.tsx, .\src\screens\REPL.tsx -CaseSensitive -Pattern $p |
  ForEach-Object { '{0}:{1}  {2}' -f $_.Filename, $_.LineNumber, $_.Matches[0].Value }
```

**VS Code**：分别在 `src\main.tsx` 和 `src\screens\REPL.tsx` 中查找。

```regex
async function (main|run)\(|\.action\(async \(prompt|function REPL\(|const on(Query|Submit) =|function onCancel\(
```

预期 **7 处**：`main.tsx` 的 585、884、1006 是启动、命令构建和主命令回调；`REPL.tsx` 的 572、2106、2855、3142 是组件、取消、查询和提交。用 `Ctrl+Shift+O` 看符号，`F12` 跳到定义，`Shift+F12` 看引用，`Alt+←` 返回。

## 对照阅读

- **另一条入口**：[非交互式 `-p`](../../../../src/cli/print.ts#L2147) 经 [QueryEngine](../../../../src/QueryEngine.ts#L675) 进入同一个 `query()`。
- **状态与取消**：[预留、启动和结束](../../../../src/utils/QueryGuard.ts#L29-L94) → [取消 A](../../../../src/screens/REPL.tsx#L2118) → [开始 B](../../../../src/screens/REPL.tsx#L2869) → [A 的清理逻辑](../../../../src/screens/REPL.tsx#L2920-L2923)。旧请求为什么不能结束新请求？
- **工具权限**：[参数校验](../../../../src/services/tools/toolExecution.ts#L615) → [权限判断](../../../../src/services/tools/toolExecution.ts#L995)。对照[拒绝结果](../../../../src/services/tools/toolExecution.ts#L1030-L1036)和[获准后执行](../../../../src/services/tools/toolExecution.ts#L1207)。
- **文件读取**：[FileReadTool](../../../../src/tools/FileReadTool/FileReadTool.ts#L496) → [封装结果](../../../../src/tools/FileReadTool/FileReadTool.ts#L652)。找出 `tool_use_id`，解释为什么结果顺序可以不同于请求顺序。
- **工具链分工**：[根项目脚本](../../../../package.json#L12-L19)和[打包脚本](../../../../scripts/build-bundle.ts#L154)分别说明谁启动构建、谁负责打包。
- **第五周再读**：[Explorer 的工具列表](../../../../mcp-server/src/server.ts#L257-L261)与 [`search_source`](../../../../mcp-server/src/server.ts#L334)。区分发现工具和调用具体工具。

## 发布案例

答疑参考：[Ars Technica 对 2026 年 3 月 31 日 Claude Code 打包事故的报道](https://arstechnica.com/ai/2026/03/entire-claude-code-cli-source-code-leaks-thanks-to-exposed-map-file/)。对照 `REPL.tsx` 第 5006 行开头的内联映射标记，区分外部文件和内联数据。复习时试答：如果只检查有没有独立的 `.map` 文件，能否排除交付物内嵌了源码？[回看原理](notes.md#source-maps)
