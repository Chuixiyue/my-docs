# 实践课 4：Pi Agent 的模型调用与运行流程 实验报告

---

## 任务一 给 Agent 循环加两行日志

修改文件：`packages/agent/src/agent-loop.ts`

### 1. 在模型调用前打印日志

在 `const response = await streamFunction(...)` **上方**插入：

```ts
console.error("[P4] Agent 即将请求模型"); // 新增
const response = await streamFunction(config.model, llmContext, {
```

![新增"Agent 即将请求模型"日志](assets/task1-s1-log-before-model.png)

### 2. 在工具结果加入上下文后打印日志

在 `currentContext.messages.push(result);` **下方**（`for` 循环内）插入：

```ts
for (const result of toolResults) {
    currentContext.messages.push(result);
    console.error("[P4] 工具结果已加入上下文"); // 新增
    newMessages.push(result);
}
```

![新增"工具结果已加入上下文"日志](assets/task1-s2-log-after-tool.png)
---

## 任务二 重新编译并启动

### 1. 重新编译

在包含根 `package.json` 的项目目录执行：

```powershell
npm run build
```

构建结束后检查退出码：

```powershell
$LASTEXITCODE
```

- 预期输出：`<0>`

![npm run build 过程与结束](assets/task2-s3-1-build.png)
![npm run build 过程与结束](assets/task2-s3-2-build.png) 
### 2. 启动编译产物

构建成功后直接启动编译产物：

```powershell
node .\packages\coding-agent\dist\cli.js
```

![启动编译产物并打开 Pi 界面](assets/task2-s4-start-cli.png) 

---

## 任务三 对比两次运行

在项目根目录创建 `practice4.txt`，写入一行自定实验代号。使用**同一模型**，分别在两个新会话中输入以下指令。

### 1. 会话 A：直接问答

**输入指令：**

```text
请直接用一句话解释什么是 Git 分支。
```

**是否调用工具：** 否。模型内部判断为 "no tools needed"，没有发起工具调用。

**[P4] 日志（按出现顺序）：**

```text
[P4] Agent 即将请求模型
```

共 **1** 条。

**模型调用轮次：** 1 轮（一次模型请求直接产出最终回复，未进入工具循环）。

**最终回复：**

> Git 分支是指向某个提交对象的可移动轻量级指针，让你能在不干扰主线的情况下并行开发。

**运行统计（截图可见）：** TPS 23.6 tok/s，out 49，in 6,713，cache r/w 0/0，total 6,762，耗时 2.1s。

![会话 A：直接问答](assets/task3-s5-session-a.png) 

### 2. 会话 B：读取文件

**输入指令：**

```text
请用 `read` 工具读取当前目录的 `practice4.txt`，并告诉我文件中的实验代号。
```

**是否调用工具：** 是。模型决定调用 `read practice4.txt`。

**Pi 是否读到了自己的代号：** 是。读到的实验代号为 **RENWU4**。

**[P4] 日志（按出现顺序）：**

截图中可见后两行；完整三轮顺序为：

```text
[P4] Agent 即将请求模型        （第 1 轮：模型决定调用 read 工具）
[P4] 工具结果已加入上下文      （read 返回结果写入 currentContext.messages）
[P4] Agent 即将请求模型        （第 2 轮：模型基于工具结果直接回答）
```

共 **2** 条 "Agent 即将请求模型" + **1** 条 "工具结果已加入上下文"。

**模型调用轮次：** 2 轮。第 1 轮模型产出工具调用，Agent 执行 `read` 并把结果塞回上下文；第 2 轮模型基于工具结果直接给出最终答案，不再调用工具。

**最终回复：**

> 文件中的实验代号是 RENWU4。

**运行统计（截图可见）：** TPS 27.8 tok/s，out 104，in 116，cache r/w 13,440/0，total 13,660，耗时 3.7s。

![会话 B：读取文件](assets/task3-s6-session-b.png) 

### 3. 结合会话 B 的日志回答两个问题

**问题一：谁实际读了文件？**

**不是模型直接读文件**，而是 **Agent**实际执行了 `read` 工具调用并读取了 `practice4.txt` 的内容。

**问题二：下一轮模型请求多带了什么？**

下一轮（第 2 轮）模型请求**多带了一条工具结果消息**。
正因为多带了这条工具结果，模型在第 2 轮才能直接回答 "文件中的实验代号是 RENWU4"，而无需再次调用工具。

---

## 运行流程：简图标出 coding-agent、agent、ai 和远程模型服务

![](assets/i.png) 

```mermaid
sequenceDiagram
    autonumber
    participant U as 用户
    participant CA as coding-agent<br/>(dist/cli.js)
    participant A as agent<br/>(agent-loop.ts)
    participant AI as ai<br/>(streamFunction)
    participant M as 远程模型服务
    participant FS as 文件系统<br/>(practice4.txt)

    U->>CA: 输入提示词
    CA->>A: 启动 Agent 循环
    Note over A: [P4] Agent 即将请求模型 (第1轮)
    A->>AI: streamFunction(model, llmContext)
    AI->>M: HTTP 请求模型
    M-->>AI: 回复（含 toolCalls: read）
    AI-->>A: 返回 message（含 toolCalls）
    A->>FS: 执行 read 工具，读取 practice4.txt
    FS-->>A: 文件内容（实验代号 RENWU4）
    A->>A: currentContext.messages.push(result)
    Note over A: [P4] 工具结果已加入上下文
    Note over A: [P4] Agent 即将请求模型 (第2轮)
    A->>AI: streamFunction(model, llmContext + 工具结果)
    AI->>M: HTTP 请求模型（多带了工具结果消息）
    M-->>AI: 最终回复（RENWU4）
    AI-->>A: 返回 message（无 toolCalls）
    A-->>CA: 结束循环，返回结果
    CA-->>U: 显示 "文件中的实验代号是 RENWU4。"
```
