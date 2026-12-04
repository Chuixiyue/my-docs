# 实践 05：Pi Agent 源码泛读与功能定位 实验报告

---

## A. 单轮交互与工具调用（复用实践 04）

### 1. 准备 handoff.txt

在工作目录创建 `handoff.txt`，写入：

```text
待办：补充 README 的启动说明
启动命令：npm run demo -- --profile renwu-5
```

### 2. 运行观察

启动本地构建的 Pi，在新会话输入：

> 请用 `read` 工具读取当前目录的 `handoff.txt`，原样告诉我待办和启动命令。

![A 阶段：read 工具读取 handoff.txt](assets/task-a-read-handoff.png)

### 3. 图 1：单轮工具调用的代码级时序图

以下时序图以实际读取 `handoff.txt` 的那一轮为例。五条生命线：用户、交互与会话层、Agent 执行层、模型请求层、`read` 工具。箭头和注释标注了真实的函数/语句；同一层内的跨文件调用用注释标出。

![](assets/img1.png)

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant IM as 交互与会话层<br/>interactive-mode.ts
    participant AG as Agent 执行层<br/>agent.ts + agent-loop.ts
    participant AI as 模型请求层<br/>ai (streamFunction)
    participant M as 远程模型服务
    participant RT as read 工具<br/>core/tools/read.ts
    participant FS as 文件系统

    U->>IM: 在编辑器输入提示词并回车
    Note over IM: defaultEditor.onSubmit (L3325)<br/>→ 非 / 命令 → 正常提交
    IM->>IM: this.session.prompt(text) (L3494)
    Note over IM: AgentSession.prompt() → agent.prompt()

    IM->>AG: Agent.prompt(message)
    Note over AG: agent.ts L382 → runPromptMessages()<br/>→ runAgentLoop(messages, ctx, config, ...)

    rect rgb(60, 40, 20)
    Note over AG: ===== 第 1 轮模型请求 =====
    AG->>AG: convertToLlm(messages) 生成 llmContext
    AG->>AG: console.error("[P4] Agent 即将请求模型")  ← 实践04加的日志
    AG->>AI: streamFunction(config.model, llmContext, {...})
    AI->>M: HTTP POST（携带 system+user 消息 + read 工具声明）
    M-->>AI: 流式响应（assistant 消息，含 toolCalls: read）
    AI-->>AG: 返回 message（content 含 toolCall）
    end

    rect rgb(20, 50, 40)
    Note over AG: ===== 执行工具调用 =====
    AG->>AG: executeToolCalls(currentContext, message, ...)
    Note over AG: agent-loop.ts L520<br/>找到 name="read" 的工具定义
    AG->>RT: readTool.execute({ path: "handoff.txt" })
    Note over RT: read.ts createReadToolDefinition.execute()
    RT->>RT: resolveReadPathAsync(path, cwd)
    RT->>FS: ops.access(absolutePath)  检查可读性
    RT->>FS: ops.createReadStream(absolutePath)  ← 默认走流式读取
    Note over RT: readLocalFileChunks()<br/>fsOpen + handle.createReadStream<br/>selectLinesFromStream() 按行解码
    FS-->>RT: 文件内容（待办 / 启动命令两行）
    RT-->>AG: { content: [{type:"text", text: "..."}], details }
    AG->>AG: currentContext.messages.push(result)
    AG->>AG: console.error("[P4] 工具结果已加入上下文")  ← 实践04加的日志
    end

    rect rgb(60, 40, 20)
    Note over AG: ===== 第 2 轮模型请求 =====
    AG->>AG: 新的 llmContext 比上一轮多了 toolResult 消息
    AG->>AG: console.error("[P4] Agent 即将请求模型")
    AG->>AI: streamFunction(config.model, llmContext + 工具结果, {...})
    AI->>M: HTTP POST（多带一条 toolResult 消息）
    M-->>AI: 流式响应（最终文本回复，无 toolCalls）
    AI-->>AG: 返回 message（纯文本回复）
    end

    AG->>AG: finishTurn → agent_end
    AG-->>IM: 发出 message_update / message_end 事件
    Note over IM: subscribeToAgent → handleEvent()<br/>message_update: streamingComponent.updateContent()<br/>message_end: 流式组件定型、工具结果展示
    IM-->>U: 界面显示 "handoff.txt 内容如下：待办：... 启动命令：..."
```

**说明要点：**

- **输入入口**：[interactive-mode.ts](file:///e:/code/Source/pi-hunnu-2026/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3325) 的 `defaultEditor.onSubmit`，最终调用 `this.session.prompt(text)`。
- **启动循环**：[agent.ts](file:///e:/code/Source/pi-hunnu-2026/packages/agent/src/agent.ts#L382) 的 `Agent.prompt()` → `runPromptMessages()` → `runAgentLoop()`。
- **模型与文件边界**：模型请求层 `streamFunction`（`ai` 包）通过 HTTP 与远端模型服务通信；文件系统调用只发生在 `read` 工具内部。
- **read 工具实际走流式读取**：[read.ts](file:///e:/code/Source/pi-hunnu-2026/packages/coding-agent/src/core/tools/read.ts#L68-L73) 的 `defaultReadOperations.createReadStream = readLocalFileChunks`，对文本文件且 range 可流式时调用 `selectLinesFromStream(ops.createReadStream(...))`，底层用 `fsOpen` + `handle.createReadStream`，**不是**一次性 `readFile` 读入缓冲区。
- **显示回复**：回到 [interactive-mode.ts](file:///e:/code/Source/pi-hunnu-2026/packages/coding-agent/src/modes/interactive/interactive-mode.ts#L3525) 的 `subscribeToAgent` → `handleEvent`，在 `message_update`（L3649）和 `message_end`（L3685）分支更新并最终定型流式组件，用户即看到回复。

---

## B. 恢复上次会话，继续写 README

### 1. 恢复原会话（加 `-c`）

退出 Pi，在同一项目目录用 `-c` 重新打开：

```powershell
node .\packages\coding-agent\dist\cli.js -c
```

确认终端里能看到 A 阶段的聊天记录后，输入：

> 接着上次的待办，给 README 起草一条启动说明，写出交接单里的完整启动命令。只用这次会话已有的信息。不要调用工具。如果缺少命令，请直接说明。

**恢复会话的观察结果：**

- 终端中显示了 A 阶段的聊天记录（包括读取 `handoff.txt` 的结果）。
- 模型**没有调用工具**（没有出现 `read` 工具调用，也没有 "工具结果已加入上下文" 日志）。
- 模型基于已恢复的会话历史，直接给出了 README 启动说明草稿，包含完整命令：

  ```bash
  npm run demo -- --profile renwu-5
  ```

- 运行统计（截图可见）：TPS 41.3 tok/s，out 300，in 142，cache r/w 6,784/0，total 7,226，耗时 7.3s。
- 证据支持：回答包含了 A 阶段的完整命令且没有重新读文件 → 使用了已恢复的会话历史。

![B 阶段-左：恢复会话后直接回答](assets/task-b-restore-session.png)

### 2. 新建会话（`/new`）

用 `/new` 开始新会话，在同一项目目录、用同一模型输入完全相同的话。

**新建会话的观察结果：**

- `/new` 后聊天历史为空。
- 模型**没有调用工具**。
- 模型诚实回答：**没有本次会话的待办或交接单信息**，这是当前会话第一条消息，没有可用历史上下文，无法获知 "上次待办" 或 "交接单" 里记录的启动命令，并请求用户贴出交接单内容。
- `[P4]` 日志仅出现 1 条 "Agent 即将请求模型"（无工具调用、无 "工具结果已加入上下文"）。
- 运行统计（截图可见）：TPS 40.6 tok/s，out 198，in 89，cache r/w 6,656/0，total 6,943，耗时 4.9s。

![B 阶段-右：新建会话后无法回答](assets/task-b-new-session.png)

### 3. 图 2：恢复旧会话与新建会话的对照图

两条分支都从 "A 阶段已经结束，Pi 已经读到并回答了启动命令" 开始。

![](assets/img2.png)

```mermaid
flowchart TD
    Start([A 阶段结束：Pi 已读到并回答了启动命令<br/>会话已持久化到 .jsonl 文件])

    Start --> Left["退出 Pi"]
    Start --> Right["在 Pi 内输入 /new"]

    %% ===== 左分支：恢复旧会话 =====
    Left --> L1["node dist/cli.js -c"]
    L1 --> L2["args.ts 解析 --continue / -c<br/>parsed.continue = true"]
    L2 --> L3["main.ts<br/>SessionManager.continueRecent(cwd, sessionDir)"]
    L3 --> L4["findMostRecentSession(dir)<br/>找到最近的 .jsonl 会话文件"]
    L4 --> L5["new SessionManager(cwd, dir, mostRecent, true)<br/>从文件加载全部 entries"]
    L5 --> L6["buildSessionProjection()<br/>从 entries 重建 messages"]
    L6 --> L7["agent.state.messages = projection.messages<br/>Agent 获得完整历史（含 read 结果）"]
    L7 --> L8["用户输入：接着上次的待办..."]
    L8 --> L9["session.prompt(text) → agent.prompt()"]
    L9 --> L10["llmContext = 系统消息 + A阶段全部历史 + 本次提问"]
    L10 --> L11["模型请求携带历史中的启动命令"]
    L11 --> L12["模型直接回答：npm run demo -- --profile renwu-5<br/>（不调用工具）"]

    %% ===== 右分支：新建会话 =====
    Right --> R1["handleClearCommand()<br/>runtimeHost.newSession()"]
    R1 --> R2["SessionManager.create(cwd, sessionDir)<br/>创建新的空 .jsonl 会话文件"]
    R2 --> R3["新 SessionManager，entries 为空"]
    R3 --> R4["agent.state.messages = [系统消息]<br/>Agent 无历史"]
    R4 --> R5["用户输入：完全相同的提问"]
    R5 --> R6["session.prompt(text) → agent.prompt()"]
    R6 --> R7["llmContext = 系统消息 + 本次提问<br/>（不含 A 阶段历史）"]
    R7 --> R8["模型请求中没有启动命令"]
    R8 --> R9["模型回答：无可用上下文，无法获知命令<br/>（不调用工具）"]

    L12 --> End([对比结论])
    R9 --> End

    style L10 fill:#3a2a1a,stroke:#d4a040
    style R7 fill:#1a2a3a,stroke:#4090d4
    style L12 fill:#2a3a1a,stroke:#7cb342
    style R9 fill:#3a1a2a,stroke:#c05070
```
