# Claude Code 源码快照

[English README](./README.md) | [Architecture (EN)](./ARCHITECTURE.md) | [架构说明（中文）](./ARCHITECTURE.zh-CN.md)

这个仓库看起来是 Claude Code 的一份源码级快照。根据源码常量和入口信息，Claude Code 是 Anthropic 官方的 Claude 命令行工具。

从当前目录结构来看，这个仓库主要包含核心 `src/` 源码树，但缺少常见的顶层工程元信息，例如 `package.json`、锁文件、构建脚本和发布产物。因此，更适合把它当作“源码阅读与架构研究快照”，而不是一个已经完整可构建、可直接发布的工程仓库。

## 项目概览

Claude Code 可以理解为一个以工具调用为中心的编码助手运行时，主要由以下几部分组成：

- 交互式 CLI 体验
- 丰富的内建命令系统
- 文件、Shell、Web、Task、Agent 等工具运行时
- 本地与远程执行能力
- MCP server 入口，用于与外部客户端互操作

从源码可以确认，默认命令名是 `claude`，主交互入口位于 `src/main.tsx`。

## 当前快照里有什么

这个仓库当前主要包含：

- `src/main.tsx`：CLI 主入口，负责启动和命令注册
- `src/commands.ts`：内建命令聚合注册表
- `src/tools.ts`：工具聚合注册表
- `src/tasks.ts`：任务类型注册入口
- `src/entrypoints/mcp.ts`：MCP server 启动入口
- `src/` 下大量的 UI、bridge、service、tool、workflow 和工具链代码

从代码组织上看，Claude Code 不是一个简单的命令包装器，而是一个完整的应用运行时，包含：

- CLI 与终端 UI 层
- 命令分发与交互流程
- 工具权限与执行体系
- Agent 与 Task 编排
- 远程会话与 bridge 能力
- MCP 集成
- 配置、认证、遥测和策略控制

## 高层架构

### 1. CLI 与启动流程

`src/main.tsx` 和 `src/entrypoints/` 负责 CLI 启动、参数解析和不同运行模式分发。

主要职责包括：

- 解析命令行参数
- 处理若干快速路径命令和 flag
- 初始化认证、配置、策略、遥测等状态
- 启动交互式会话
- 挂载 MCP、remote、daemon、session 等子流程

### 2. 命令系统

`src/commands.ts` 聚合了大量用户可见命令。

从源码目录可以看到命令覆盖范围很广，例如：

- 会话管理
- review / diff 工作流
- 登录与认证
- onboarding 与帮助
- MCP 管理
- 配置与权限
- 远程环境与 teleport
- 统计、报告与 insights

如果想先理解“用户能做什么”，命令层是很好的阅读入口。

### 3. 工具系统

`src/tools.ts` 聚合了 Claude Code 运行时可以调用的能力。

当前快照中可以看到的工具类型包括：

- Shell 执行
- 文件读写与编辑
- Notebook 编辑
- Web 获取与搜索
- Task 控制
- Agent 与 Skill
- Todo / 计划相关能力
- MCP 相关集成

工具系统是 Claude Code 的核心抽象之一。它定义了模型在一次会话里“可以做什么”，以及这些能力如何被校验、授权、调用和记录。

### 4. Task 与 Agent

任务注册在 `src/tasks.ts`，具体实现位于 `src/tasks/`。

从当前源码可以看到的任务类型包括：

- 本地 Shell 任务
- 本地 Agent 任务
- 远程 Agent 任务
- 若干受 feature gate 控制的工作流任务

这说明 Claude Code 不只是同步地调用工具，也支持较长生命周期、可委托的执行单元。

### 5. 远程与 Bridge

仓库中有相当大一部分代码与远程会话、bridge 和兼容层相关，尤其集中在 `src/bridge/`。

这些模块表明 Claude Code 支持：

- 远程会话 URL 与 session 兼容处理
- bridge 通信与传输
- 远程执行与 session 管理
- trusted-device 与连接流程

### 6. MCP 集成

`src/entrypoints/mcp.ts` 负责把 Claude Code 的能力以 MCP server 的形式暴露出去，使外部客户端可以通过 stdio 发现并调用工具。

如果你是在研究 Claude Code 如何作为：

- 独立编码 CLI
- MCP 工具提供者

那么这里是关键入口之一。

## 目录导航建议

源码很多，但以下目录最值得优先阅读：

- `src/commands/`：用户命令
- `src/tools/`：工具实现
- `src/tasks/`：任务实现
- `src/components/`：终端 UI 组件
- `src/bridge/`：远程桥接与会话基础设施
- `src/services/`：API、MCP、策略、后台服务
- `src/utils/`：共享基础设施与通用工具
- `src/entrypoints/`：启动入口
- `src/constants/`：产品、提示词、功能开关等常量

## 推荐阅读顺序

如果你的目标是快速建立整体认知，推荐按下面顺序阅读：

1. `src/main.tsx`
2. `src/commands.ts`
3. `src/tools.ts`
4. `src/tasks.ts`
5. `src/entrypoints/mcp.ts`
6. 再按兴趣进入 `src/bridge/`、`src/services/`、`src/components/`

这个顺序可以帮助你先建立“启动 -> 命令 -> 工具 -> 任务 -> 外部接口”的主骨架，再深入具体能力。

## 关于可构建性

当前快照没有看到以下常见工程文件：

- `package.json`
- 依赖锁文件
- 顶层构建脚本
- 测试命令
- 明确可见的许可证文件

因此，不建议把这个仓库直接当成现成可安装、可运行的完整项目。

如果后续补齐工程元信息，这份 README 还可以继续扩展为：

- 安装说明
- 开发命令
- 测试命令
- 打包与发布步骤

## 这份 README 的用途

这份中文 README 的目标是帮助中文读者快速理解这个仓库目前包含什么，以及应该从哪里开始读。

如果你想继续完善文档，下一步比较有价值的方向包括：

- 添加贡献指南
- 为关键子系统写源码导读
- 为程序员和 AI 代理补充检索路径与阅读建议
- 为 bridge、tools、plugins 等子系统单独补专项文档
