# 实践课2：组织建仓与 Pi Agent 源码分析报告模板

## 一、源码获取

### 1. 小组组织仓库

- 小组组织内的仓库地址：`https://github.com/hunnuOpenSourceSoftware2026`

![小组组织结构与仓库归属](assets/org-repo.png)  

### 2. 本人 clone 的仓库信息
![clone 后的仓库信息](assets/clone-info.png)

### 3. 源码目录结构（截图）

![源码目录结构](assets/dir-tree.png)  

## 二、模块分析

### 1. 构建顺序

根目录 `package.json` 的 `build` 脚本按下列固定顺序构建各子模块：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

- 说明：根 `build` 是一条 `cd`/`&&` 串联的命令序列，逐个进入子包执行其 `npm run build`；顺序满足依赖图的拓扑序，保证被依赖方先产出 `dist/` 与 `.d.ts`。

### 2. 模块分析表

| 子文件夹 | 代码主要实现什么功能 | 本模块 build 执行什么、生成什么 | 直接依赖哪些内部模块 | 依据文件或代码位置 |
|---|---|---|---|---|
| `telemetry` | 厂商中立的遥测契约与类型化 schema 工具：回调式 `TelemetryContext`/`TelemetrySpan` API、`NOOP` 上下文、内存参考实现 `InMemoryTelemetryContext`、跨进程传播与 span link、counter/up-down counter/histogram、可序列化 telemetry schema 与类型推断、适配器一致性测试套件。 | `tsc -p tsconfig.build.json`：把 `src/**/*.ts` 编译为 `dist/`（JS + `.d.ts` + sourcemap）。无代码生成、无资源拷贝。 | 无 | `package.json` 的 `build` 脚本、`tsconfig.build.json`；`src/index.ts`、`src/render.ts`、`src/testing/index.ts`；`README.md` |
| `schema` | 免 `eval` 的 JSON Schema 校验：支持 draft 2020-12 与 draft 7，编译为普通闭包；提供 builders（`str`/`num`/`obj`/`union`…）与 `Static` 类型推断、`coerce`/`parse` 强制转换、可选 `formats` 校验。 | `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`，产出根入口与 `./formats` 子路径。 | 无 | `package.json` 的 `build`、`tsconfig.build.json`；`src/index.ts`、`src/formats/index.ts`；`README.md` |
| `chord` | 跨进程对象运行时/应用框架：contracts、facet 与 host、documents/派生、jobs、links、registries、store、HTTP、workers、插件热重载、web/react/tui 客户端 surface、sqlite、sync、`telemetry-sqlite` 等。 | `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`，按 `exports` 产出多个子路径（`./http`、`./workers`、`./app`、`./web`、`./react`、`./tui`、`./sqlite` 等）。 | `@earendil-works/pi-schema`、`@earendil-works/pi-telemetry` | `package.json` 的 `dependencies`、`tsconfig.build.json`；`src/index.ts` 与各 `src/*/index.ts` |
| `tui` | 终端 UI 框架（差分渲染 + 同步输出防闪烁）：`TUI` 接口与主屏/备用屏渲染器、组件库（`Text`/`Editor`/`Input`/`Markdown`/`SelectList`/`Image`…）、覆盖层、鼠标输入、IME 光标、自动补全、键位识别；`native/` 下为各平台原生剪贴板。 | `npm run build` = `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`。原生模块需另有 `build:native:darwin`/`linux`/`win32`，**不包含**在默认 `build` 中。 | 无（外部依赖 `get-east-asian-width`、`marked`、`marked-cjk-friendly`） | `package.json` 的 `build` 与 `build:native:*`、`tsconfig.build.json`；`README.md` |
| `codemode` | 在 QuickJS(wasm) 沙箱里执行模型编写的 JavaScript，唯一能力是调用注入的 tools：Node/Bun 的 `CodemodeSandbox`（worker 线程）、Cloudflare 的 `RemoteCodemodeSandbox`/`InlineCodemodeSandbox`、`parseCodemodeSource()`、声明渲染等；无 pi 依赖。 | `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`，含 `./portable`、`./cloudflare`、`./source`、`./worker` 子路径。 | 无（外部依赖 `quickjs-wasi`） | `package.json`、`tsconfig.build.json`；`src/index.ts`、`src/portable.ts`、`src/cloudflare.ts`、`src/source.ts`、`src/runtime/` |
| `mcp` | 独立的 MCP(Model Context Protocol) 客户端：传输无关的 client core、stdio/Streamable HTTP/Pipe 传输、内存测试传输、OAuth 子集、把 MCP 工具包装成 LLM/agent 工具、配置校验。 | `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`，含 `./oauth`、`./testing` 子路径。 | 无（外部依赖 `cross-spawn`） | `package.json`、`tsconfig.build.json`；`src/index.ts`；`README.md` |
| `ai` | 统一 LLM API：provider 集合与模型发现、认证解析、流式/非流式调用、工具调用与参数校验、图片/分类/推理、OAuth、token 与成本追踪、上下文序列化/交接。 | `npm run generate-models && npm run build:offline`：先读 `catalog/`（运行 `catalog/generate.ts --strict`）生成模型目录数据，再 `build:offline`（`check:model-data` → `tsc -p tsconfig.build.json` → 清理并拷贝 `src/providers/data` 到 `dist/providers`）。 | `@earendil-works/pi-schema`、`@earendil-works/pi-telemetry` | `package.json` 的 `build`/`generate-models`/`build:offline`；`catalog/generate.ts`；`tsconfig.build.json` |
| `durable` | 持久化 agent harness：conversation/task/document 运行时，提交即提交（原子、崩溃可恢复）、生成与工具任务、子任务、压缩、事件、hooks，以及 storage（memory/sqlite/jsonl/indexeddb）、env、codemode、tools、telemetry 等。 | `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`，含 `./env`、`./codemode`、`./tools`、`./storage/*` 等多个子路径。 | `@earendil-works/chord`、`@earendil-works/pi-ai`、`@earendil-works/pi-codemode`、`@earendil-works/pi-schema`、`@earendil-works/pi-telemetry` | `package.json` 的 `dependencies`；`tsconfig.build.json`（`paths` 指向 `../chord/dist`、`../ai/dist`）；`src/index.ts` |
| `env` | Pi Durable 的远程执行环境：`daemon/` 是一个 Rust 守护进程，经 SSH 部署到远端，用帧协议在远端执行文件操作与命令；客户端 `RemoteExecutionEnv`/`Connection`/`ssh`/`terminal`/`openProcess`。 | `npm run build` = `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`。Rust 守护进程另有独立脚本 `build:daemon`（`cargo build daemon/Cargo.toml`），不在默认 `build` 内。 | `@earendil-works/chord`、`@earendil-works/pi-durable` | `package.json` 的 `build`/`build:daemon`；`tsconfig.build.json`（`paths` 指向 `../chord/dist`、`../durable/dist`）；`src/index.ts`、`daemon/` |
| `agent` | 通用有状态 agent（pi-agent-core）：transport 抽象、状态管理、事件流、工具执行（`parallel`/`sequential`）、steering/follow-up 队列、hooks，以及低层 `agentLoop`。 | `tsc -p tsconfig.build.json`：编译 `src/` 到 `dist/`（根入口 + `package.json`）。 | `@earendil-works/pi-ai`、`@earendil-works/pi-schema` | `package.json` 的 `dependencies`；`tsconfig.build.json`（`paths` 指向 `../ai/dist`）；`src/index.ts`、`agent.ts`、`agent-loop.ts` |
| `coding-agent` | 编码 agent CLI（bin `pi`）：`read`/`bash`/`edit`/`write` 工具、会话管理、交互 TUI、print/JSON/RPC/SDK 模式、扩展/技能/主题/包、图像处理、MCP 与 codemode 接入、导出 HTML、单文件二进制打包。 | `npm run build:unbundled && node ../../scripts/build-coding-agent-bundle.mjs`。`build:unbundled` = `tsc -p tsconfig.build.json` + 给 `dist/cli.js`/`dist/rpc-entry.js` 加可执行位 + `copy-assets`（拷贝主题 JSON、图片、`export-html` 模板与静态资源到 `dist`）。随后用 esbuild 打成 `dist/bundle/cli.js`（`bin pi` 指向它）。 | `@earendil-works/pi-agent-core`、`@earendil-works/pi-ai`、`@earendil-works/pi-codemode`、`@earendil-works/pi-mcp`、`@earendil-works/pi-tui` | `package.json` 的 `build`/`build:unbundled`/`copy-assets`、`bin`；`tsconfig.build.json`；`scripts/build-coding-agent-bundle.mjs` |


### 3. 依赖关系图（使用方 → 被依赖方）

层级划分依据：按“到无内部依赖包的最长依赖路径”分层——底层无内部依赖的包同属基础层；只依赖基础层的为运行时/接口层；再往上为编排层；最上层为集成/应用层。

![依赖关系图](assets/img.png)  

```mermaid
graph BT
  subgraph L0["基础层（无内部依赖）"]
    telemetry
    schema
    tui
    codemode
    mcp
  end
  subgraph L1["运行时/接口层"]
    chord
    ai
  end
  subgraph L2["编排层"]
    agent
    durable
  end
  subgraph L3["集成/应用层"]
    coding-agent
    env
  end

  chord --> schema
  chord --> telemetry
  ai --> schema
  ai --> telemetry
  agent --> ai
  agent --> schema
  durable --> chord
  durable --> ai
  durable --> codemode
  durable --> schema
  durable --> telemetry
  env --> chord
  env --> durable
  coding-agent --> agent
  coding-agent --> ai
  coding-agent --> codemode
  coding-agent --> mcp
  coding-agent --> tui
```


结合分析回答：

**1. 根目录与子模块中的 `npm run build` 分别读取什么配置、执行什么工作？**

- 根目录 `npm run build`：本身**不读 TypeScript 配置**，它是一条用 `cd`/`&&` 串联的 shell 命令序列，按固定顺序进入各子包并调用各自的 `npm run build`。顺序为：`telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent`。根 `tsconfig.base.json` 是所有子包 build 配置的公共基础（`target: ES2024`、`module/moduleResolution: Node16`、`strict`、`declaration`/`declarationMap`/`sourceMap` 等）。`build:offline` 与 `build` 相同，只是把 `ai` 换成 `build:offline`（不重新生成模型数据）。
- 子模块 `npm run build`：读取该子目录的 `tsconfig.build.json`（`extends` 根 `tsconfig.base.json`，设置 `outDir: ./dist`、`rootDir: ./src`），运行 `tsc -p tsconfig.build.json`，把 `src/**/*.ts` 编译为 `dist/` 下的 JS + `.d.ts` + sourcemap。多数包到此为止（`telemetry`、`schema`、`chord`、`tui`、`codemode`、`mcp`、`durable`、`env`、`agent`）。有额外步骤的三个：
  - `ai`：先 `generate-models`（读 `catalog/`，运行 `catalog/generate.ts --strict` 生成模型目录/数据），再 `build:offline`（`check:model-data` → `tsc` → 清理并拷贝 `providers/data`）。
  - `coding-agent`：`build:unbundled`（`tsc` + 加可执行位 + `copy-assets` 拷贝主题/图片/HTML 模板）之后，用 `scripts/build-coding-agent-bundle.mjs`（esbuild）打成 `dist/bundle/cli.js`。
  - `env` 的 Rust 守护进程需要单独执行 `npm run build:daemon`（`cargo build`），默认 `build` 不构建它。

**2. 构建顺序和模块依赖有什么关系？相邻构建的模块是否一定互相依赖？**

- 关系：根 `build` 的顺序基本满足**依赖图的拓扑序**——任何一个模块都排在其直接/间接依赖的模块之后。这样在被依赖方先生成 `dist/` 与 `.d.ts` 后，后续包的 `tsc` 才能通过 `tsconfig.build.json` 的 `paths`（或 workspace 符号链接）解析到它们的类型。例如 `chord` 在 `schema`、`telemetry` 之后；`ai` 在 `schema`、`telemetry` 之后；`durable` 在 `chord`、`ai`、`codemode`、`schema`、`telemetry` 之后；`env` 在 `durable` 之后；`agent` 在 `ai` 之后；`coding-agent` 最后。
- 但“相邻构建”**不等于**“相邻依赖”。反例：`telemetry → schema` 两者都无内部依赖，彼此无关；`schema → chord → tui` 中 `tui` 并不依赖 `chord`；`codemode → mcp` 两者也都无内部依赖，互不相关。原因是这些无内部依赖的包（`tui`、`codemode`、`mcp`）在依赖图上可放在任意位置，顺序只是脚本里写死的固定序列，只需保证“被依赖者先于依赖者”，并不要求相邻项互相依赖。

**3. 选择一条涉及至少三个模块的依赖路径，说明这些模块如何分工。**

选择路径：`coding-agent → pi-agent-core(agent) → pi-ai → pi-schema`（共 4 个模块）。

- `pi-schema`：最底层、无内部依赖的通用 JSON Schema 库，提供 builders 与运行时校验（`compile`/`check`/`Static`）。它负责“把工具的输入契约定义出来并校验参数”。
- `pi-ai`：在 `schema` 之上封装统一 LLM API——provider/模型目录、认证解析、流式调用、工具调用与参数校验。它把 `schema` 产出的 JSON Schema 直接用作工具定义，并依赖 `telemetry` 导出 `AI_TELEMETRY_SCHEMA`、接受父 `TelemetrySpan`。它负责“与各模型厂商对话”。
- `pi-agent-core(agent)`：在 `pi-ai` 之上实现有状态 agent 循环——状态、事件流、工具执行（并行/串行）、steering/follow-up 队列、hooks。它依赖 `pi-ai` 做模型调用，依赖 `pi-schema` 定义工具参数。它负责“把一次次的模型调用和工具执行串成带状态的对话循环”。
- `coding-agent`：最上层集成/应用层，把 `agent` 与 `ai`（以及 `tui`、`mcp`、`codemode`）组合成可直接使用的编码 agent CLI（`pi` 命令），并实现会话管理、具体工具与交互界面。它负责“交付最终产品”。
