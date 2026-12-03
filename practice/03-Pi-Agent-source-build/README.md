# 实践课3：Pi Agent 源码获取、依赖安装与本地编译 实验报告

## 任务一 实验准备：检查和安装开发工具

### 1. 检查现有环境

![检查 Node.js / npm / Git 版本](assets/task1-s1-versions.png)

## 任务二 下载课程仓库源码

### 1.确认源码来源和版本

![确认源码来源和版本](assets/clone-info.png)

## 任务三 阅读配置，确认安装与编译的依据

### 1. 观察关键文件

![engines.node 与 scripts.build 定义](assets/task3-s3-config.png) 
![engines.node 与 scripts.build 定义](assets/task3-s3-config2.png) 

### 2. 报告问题

**问题一：Node.js 版本要求在哪里？**

Node.js 的版本要求写在**仓库根目录 `package.json` 的 `engines.node` 字段**，本项目为：

```json
"engines": {
  "node": ">=22.19.0"
}
```

**问题二：`npm run build` 实际从哪里读取命令？**

从**根目录 `package.json` 的 `scripts.build`** 读取。它是一串用 `&&` 连接的 shell 命令，按固定顺序 `cd` 进入各子包并执行每个子包**自己的 `npm run build`**：

```text
telemetry → schema → chord → tui → codemode → mcp → ai → durable → env → agent → coding-agent
```

而每个子包的 `npm run build` 又从**该子包的 `packages/<name>/package.json` 的 `scripts.build`** 读取具体命令。


## 任务四 安装项目依赖

![安装项目依赖的输出](assets/task4-s4-install.png)

## 任务五 本地编译与构建产物验证

### 1. 首次构建

![npm run build 的过程](assets/task5-s5-build.png)  

### 2. 检查并运行构建产物

![构建结束输出、退出码、产物存在与版本号](assets/task5-s5.png) 

## 任务六 启动本地源码版本并完成一次会话

### 1. 先验证源码入口

![pi-test 启动、界面、提示词与回复](assets/task6-1.png) 

### 2. 启动交互界面并完成一次会话

启动的Pi 界面：
![pi-test 启动、界面、提示词与回复](assets/task6-2.png) 

发送的提示词：请用一句话说明源码和编译产物的区别。只回答问题，不修改文件。
![pi-test 启动、界面、提示词与回复](assets/task6-3.png)

### 3. 报告说明

**问题一：本次如何确保运行的是本地源码？**

本次使用**仓库根目录的 `.\pi-test.bat`** 启动，而不是直接输入 `pi`。原因是 `pi` 可能启动第一次实践课安装的**全局版本**，无法单独证明运行的就是本次下载的源码。

**问题二：源码入口与 `dist/bundle/cli.js` 入口分别适合什么场景？**

- **源码入口（`.\pi-test.bat` → `packages/coding-agent/src/cli.ts`）：适合开发与调试。** 它由 `source-resolver.ts` 直接从 `src` 运行，改完源码**无需先构建**即可见效，便于即时验证、断点调试、查看与源码对应的调用栈与行号。
- **构建产物入口（`node .\packages\coding-agent\dist\bundle\cli.js`，即 `bin pi` 指向的文件）：适合验证构建结果与运行发布形态。** 它是 `npm run build` 经 `tsc` 编译并用 esbuild 打包后的产物，适合确认构建是否成功、验证最终单文件交付形态、以及更接近用户实际安装运行（依赖已打包、启动更快）的场景。