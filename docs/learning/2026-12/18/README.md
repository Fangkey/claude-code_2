# 2026-12-18 · 一次输入，两个循环

[学习档案](../../README.md) · [计划](plan.md) · [笔记](notes.md) · [材料](materials.md) · [中英概念表](../../glossary.md)

**第 1 周 · 第 1–2 课**，含 12 月 19 日凌晨的连续学习。贯穿两课的问题是：只读根目录的 `package.json`，告诉我 `typecheck` 脚本是什么，不要执行它。

**按一次回车，不等于只问一次模型。** REPL 接收输入、显示进度，Agent Loop 负责把这次任务做完。如果模型还没看到文件，第一轮可以请求 `Read`，第二轮根据返回的内容回答 `tsc --noEmit`。期间终端可以刷新多次，不需要用户再按回车，也没有运行编译器。

## 自测

1. `shouldQuery` 和 `needsFollowUp` 分别在回答什么问题？
2. **终端已经显示了工具结果，为什么还要执行 `toolResults.push()`？**
3. 用户直接贴出脚本、模型请求读一个文件、模型同一轮请求读两个文件，分别需要几次模型调用、几次读取？拒绝读取等于读到空文件吗？
4. `setMessages` 后为什么可以马上取 `messagesRef.current`？如果取消请求 A 后立即开始 B，谁来防止 A 的清理代码误关 B？
5. Bun 能运行一个文件，能证明类型都正确吗？类型检查通过，又能证明逻辑正确吗？

<details>
<summary>展开核对答案</summary>

1. 前者决定本次输入是否进入 `query()`；后者记录本轮模型是否提出了需要回传结果的工具请求。没有工具请求时，还要检查恢复和停止条件。[两个判断](notes.md#agent-loop)
2. `yield` 把消息交给调用者更新界面；`push` 收集整理后的结果，供下一轮模型使用。屏幕显示过什么，不等于模型收到了什么。[两条数据流](notes.md#两条数据流)
3. 假设都获准、结果一起返回、模型拿到信息就回答，且没有重试：分别是 **1 次模型 / 0 次读取**、**2 次模型 / 1 次读取**、**2 次模型 / 2 次读取**。拒绝时根本没读，空文件则是读取成功但内容为空。[工具请求与结果](notes.md#tool-calls)
4. 包装函数显式地先写 Ref，再请求 React 更新 State。`QueryGuard` 用代次编号识别过期的清理操作。[State 与 Ref](notes.md#state-and-ref) · [取消与重入](notes.md#queryguard)
5. 都不能。Bun 执行文件时不做完整类型检查；`tsc` 可以发现参数类型不匹配，却不一定发现算法写错。[用具体用例检验行为](notes.md#static-type-checking)

</details>

## 两个工程问题

- [五千行的文件合理吗？](notes.md#模块边界) 先看哪些状态必须一起变化、哪些规则可以独立验证。不能从行数推断代码是不是 AI 写的。
- [为什么文件末尾会有一大段映射？](notes.md#source-maps) 调试时要能从生成代码定位到原始位置；发布时还要确认哪些调试资料可以交付。

## 用英语讲 30 秒

> I pressed Enter once, but the agent called the model twice. The first time, the model asked to read `package.json`. The host checked permissions, read the file, and sent the result back. The second time, the model told me the command was `tsc --noEmit`. It looked up the command without running it.

## 复习安排

- **下次从这里接上**：[不看答案手推两轮](plan.md#手推两轮)，再对照 [`query.ts` 的九个位置](materials.md#循环精读)。
- [ ] **12 月 19 日**：不看笔记画出 `Read` 的流程，标出拒绝时跳过的步骤。
- [ ] **12 月 21 日**：用英语解释 REPL 和 Agent loop 的区别，举一个例子。
- [ ] **12 月 25 日**：换成查询 `scripts.build`，只读不执行；解释为什么查脚本、执行脚本和检查类型是三件事。
