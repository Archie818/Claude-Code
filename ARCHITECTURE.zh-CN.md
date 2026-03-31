# Claude Code 架构导读

[English Version](./ARCHITECTURE.md) | [README (EN)](./README.md) | [README（中文）](./README.zh-CN.md)

这是一份面向程序员和 AI 代理的更详细架构说明，用来帮助理解当前仓库中的 Claude Code 源码快照。

本文档严格基于当前仓库里可见的代码来写。由于这个快照没有包含完整的顶层工程元信息，因此像构建命令、发布流程、打包方式这类内容，本文只会在代码足够支持时才描述，不会凭空推断。

## 1. 阅读范围与总体视角

理解这个仓库时，最重要的一点是：不要把它当成一个“扁平的 CLI 工具”，而要把它看成一个分层的应用运行时。

从高层看，Claude Code 大致可以拆成下面几层：

1. 入口层：启动进程并选择运行模式
2. 命令层：定义用户可见命令与路由方式
3. 会话引擎层：管理多轮对话、消息、模型请求和工具调用
4. 工具层：提供 Shell、文件、Web、Agent 等具体能力
5. 任务层：管理长生命周期、可追踪的执行单元
6. 状态与 UI 层：驱动交互式终端体验
7. 服务与集成层：连接 API、MCP、远程 bridge、策略与插件等外部系统

阅读时如果能始终分清这几层，理解成本会低很多。

## 2. 这份源码快照的边界

当前仓库显然保留了主要的 `src/` 源码树，但没有暴露出以下顶层工程文件：

- `package.json`
- 依赖锁文件
- 明确的构建脚本
- 明确的测试脚本
- 完整的发布目录结构

这意味着：

- 架构是可以读清楚的
- 很多职责边界可以从代码中直接看出来
- 但关于构建和分发的结论要谨慎

即便如此，用来做架构学习和源码导读已经足够。

## 3. 最值得先读的总入口文件

如果你刚开始读，优先关注这些文件：

- `src/main.tsx`：CLI 主入口、参数解析、运行模式分发
- `src/entrypoints/cli.tsx`：更轻量的 CLI bootstrap 与快速路径
- `src/commands.ts`：命令注册表
- `src/QueryEngine.ts`：多轮对话与会话主引擎
- `src/query.ts`：更底层的 query loop 与模型/工具协同逻辑
- `src/Tool.ts`：工具抽象和工具执行上下文
- `src/tools.ts`：工具注册表
- `src/Task.ts`：任务抽象与任务状态模型
- `src/tasks.ts`：任务注册表
- `src/state/AppStateStore.ts`：交互式应用状态模型
- `src/entrypoints/mcp.ts`：MCP server 启动入口

这几个文件共同构成了理解全仓库的主骨架。

## 4. 第一层：进程入口与运行模式

### CLI 启动

Claude Code 的 CLI 主路径集中在 `src/main.tsx`，同时 `src/entrypoints/cli.tsx` 也承担了启动分流和快速路径职责。

从源码能看出来，启动设计有两个明显目标：

- 支持很多运行模式
- 让常见启动路径尽量快

代码里能直接看到的例子包括：

- `--version` 这样的快速路径
- 对 bridge、daemon、后台 session、template 等模式的专门分支
- 使用延迟 import，避免每次启动都加载全部模块

所以它更像一个“运行模式路由器”，而不是单一入口函数。

### 运行模式

从当前可见代码推断，运行模式至少包括：

- 正常交互式 CLI 会话
- 非交互 / print 风格流程
- MCP server 模式
- remote / bridge 相关流程
- daemon 或 session 管理流程

读某个模块时，最好先问自己：它属于哪个运行模式？并不是所有子系统都会在每条路径上生效。

## 5. 第二层：命令系统

### 命令是什么

命令层主要由 `src/commands.ts` 和 `src/commands/` 组成。

从架构角度看，命令不是底层执行引擎，而是更靠近用户意图的一层。它主要决定：

- 用户输入如何被识别
- 要走本地逻辑还是提示词驱动逻辑
- 应该触发什么交互或动作

### 命令层为什么重要

命令注册表是理解产品能力面的最快入口之一。当前源码显示它覆盖了很多方向，例如：

- 认证与 onboarding
- review 与 diff 工作流
- 配置与设置
- plugin 与 MCP 管理
- 远程环境支持
- 报告与分析功能

如果你想先回答“这个产品给用户提供了什么入口动作”，命令层最合适。

## 6. 第三层：会话引擎与 Query Loop

### QueryEngine：会话的拥有者

`src/QueryEngine.ts` 里对自己描述得很清楚：一个 `QueryEngine` 对应一段 conversation，会话状态跨多个 turn 持续存在。

从类型和实现可以直接看出它负责：

- 保存可变的消息历史
- 保存文件读取缓存和 usage 统计
- 管理 abort controller
- 记录权限拒绝信息
- 通过 `submitMessage()` 协调每一轮请求
- 组装模型调用和工具调用所需的上下文

如果你想理解 Claude Code 把“会话”建模成什么对象，这里是最核心的文件之一。

### query.ts：单轮执行循环

`src/query.ts` 位于 `QueryEngine` 之下，更像“每一轮对话实际怎么跑”的底层循环。

从文件内容可以看到它处理的关键问题包括：

- 模型请求和响应流
- 消息规范化
- tool use / tool result 的衔接
- auto-compact 和 reactive compact
- token 压力与 max-output 恢复
- hook 执行
- 命令生命周期通知

一个很有帮助的理解方式是：

- `QueryEngine` 负责会话级状态
- `query.ts` 负责 turn 级循环

这种拆分是刻意的，也很合理。

## 7. 第四层：工具系统

### 工具抽象

Claude Code 的核心工具抽象定义在 `src/Tool.ts`。

架构上最关键的一点是：工具调用不是简单地执行一个函数。每次工具调用都运行在一个丰富的 `ToolUseContext` 里，这个上下文携带了：

- 当前命令集合
- 当前工具集合
- app state 的读写接口
- MCP 客户端与资源
- 模型和运行时选项
- 通知钩子
- elicitation 钩子
- 文件状态缓存
- 权限与策略相关上下文

这说明工具在 Claude Code 里是“一等公民”，不是普通 util。

### 工具注册表

工具列表聚合在 `src/tools.ts`。

从代码可以看到几个明显模式：

- 有一个基础工具列表
- 某些工具受 feature gate 控制
- 某些工具受环境条件控制
- 默认预设会基于启用状态计算

当前快照里能直接看到的工具例子包括：

- `BashTool`
- 文件读取、写入、编辑工具
- Notebook 编辑工具
- Web 获取与搜索工具
- Task 输出与 Task 控制工具
- Skill 和 Agent 工具
- MCP 相关工具

这里的总体模式可以总结为：

- 注册表
- 能力契约
- 运行时上下文

### 为什么工具层很关键

很多用户可见行为并不直接写在命令层里，真正“做事”的能力往往在工具层。

所以无论是程序员还是 AI，在分析某个功能时，如果它明显涉及执行动作，优先去 `src/tools/` 看，通常比只盯着 `src/commands/` 更有效。

## 8. 第五层：任务系统

### 任务抽象

任务模型定义在 `src/Task.ts`。

任务和工具要分开理解：

- 工具更像一次能力调用
- 任务更像一个带生命周期、可跟踪的执行单元

从当前可见任务状态里可以看到这些关键字段：

- 类型
- 状态
- 描述
- 开始/结束时间
- 输出文件路径与偏移量
- 是否已通知

任务状态可流转为：

- `pending`
- `running`
- `completed`
- `failed`
- `killed`

### 任务注册表

`src/tasks.ts` 负责注册可用任务实现。

当前源码中可见的任务类型包括：

- `local_bash`
- `local_agent`
- `remote_agent`
- `dream`
- 若干受 feature gate 控制的 workflow / monitor 任务

这说明 Claude Code 不只是“同步工具调用器”，也有处理后台化、委托式执行的基础设施。

### 一个好用的心智模型

可以把两者粗略理解成：

- tool = 现在做一件事
- task = 在一段时间里跟踪并管理一件事

这对理解 agent、后台执行、任务输出文件都很有帮助。

## 9. 第六层：交互式状态与 UI

### AppState

交互式应用状态的主要类型定义在 `src/state/AppStateStore.ts`，React Provider 与状态接线位于 `src/state/AppState.tsx`。

从当前类型定义可见，AppState 覆盖范围很广，包括：

- settings 与模型设置
- 消息与交互状态
- speculation 状态
- MCP 客户端、资源和命令
- plugin 状态
- agent 定义
- file history 与 attribution
- todos
- 通知与 elicitation 队列
- thinking 状态
- session hooks
- bridge、tmux、浏览器等模式相关 UI 状态

这说明终端 UI 并不是“薄渲染层”，而是一个有较强状态管理能力的应用壳层。

### Components

`src/components/` 目录非常大，里面包含大量交互组件、对话框、状态条、视图和消息渲染逻辑。

从架构上意味着：

- REPL 体验高度依赖 UI 状态
- 运行中的状态会被持续投影到界面
- 命令行输入和应用状态渲染是紧密耦合的

如果你在分析 UI 行为，通常要把这几个区域一起看：

- `src/components/`
- `src/state/`
- `src/context/`
- 对应的 hooks

## 10. 第七层：服务层与基础设施层

`src/services/` 和 `src/utils/` 承担了大量真正的运行时复杂度。

从目录名和导入关系看，它们覆盖的内容包括：

- API 调用与重试逻辑
- analytics 与 telemetry
- compact 与上下文管理
- 文件状态与 session 持久化
- 认证与安全存储
- settings 与 policy limits
- 模型选择
- plugin 加载
- memory attachment 与 prompt 构建
- shell 与 sandbox 基础设施

很多“真正的业务编排”并不只写在 `commands/` 或 `tools/`，而是分散在：

- `src/services/`
- `src/utils/`
- `src/query.ts`
- `src/QueryEngine.ts`

这是读这类仓库时非常重要的一点。

## 11. 远程能力、Bridge 与会话互通

`src/bridge/` 足够大，应该被视为一个独立的主子系统。

从文件名和常量可以推断，它主要处理：

- remote control / bridge 基础设施
- bridge 的启用与配置
- 收发消息
- 远程 session 处理
- session ID 兼容与 URL 生成
- trusted device 工作流

同时 `src/constants/product.ts` 里也能看到产品 URL 和 remote session URL 的构造逻辑。

这意味着 Claude Code 的定位不只是本地终端工具，也包括与远程会话表面、配套客户端进行协同的能力。

## 12. MCP：对外能力接口

`src/entrypoints/mcp.ts` 是一个非常重要的外部接口层。

从代码可以看到它会：

- 列出工具
- 校验工具输入
- 通过内部工具运行时调用真实工具
- 通过 stdio transport 把结果返回给外部客户端

这是一个很清晰的架构分界：

- 对内，Claude Code 有自己的 command / tool / task runtime
- 对外，MCP 可以充当兼容层和能力暴露层

如果你是从“复用内部能力”或“与外部系统互操作”的角度研究这个仓库，`src/entrypoints/mcp.ts` 非常值得细读。

## 13. 权限、安全与策略控制

权限系统不是后来补上的，而是深度嵌入在运行时模型里的。

这一点可以从几个地方看出来：

- `src/Tool.ts` 里的 `ToolPermissionContext`
- AppState 里的权限相关状态
- 启动和执行路径里大量的 permission / policy imports
- 工具调用路径会显式接收权限检查函数或回调

这背后反映出几个设计原则：

- 工具执行天然受策略感知
- 不同运行模式会改变权限行为
- 某些 agent 或后台任务必须避免交互式授权弹窗
- 安全约束是运行时状态的一部分，不只是 UI 外壳

分析任意执行路径时，最好总是问这三个问题：

- 当前是什么 permission mode？
- 这条路径能不能弹 UI？
- 它是 interactive、headless、local 还是 remote？

## 14. Feature Flag 与产品变体

代码里广泛使用了 `feature('...')` 判断。

这通常意味着：

- 同一套相关代码会被编译成多个产品变体
- 某些模块会在特定构建中被裁剪掉
- 实际架构会随着 feature 开关而变化

所以当你看到某个模块存在但似乎“到不了”时，不一定是死代码，也可能只是当前构建条件下被 gate 掉了。

## 15. 一次请求的端到端流转

用一个简化版流程来理解，单次请求大致会经历：

1. 进程从 CLI 或某个 entrypoint 启动
2. 启动逻辑选择运行模式并初始化配置、认证、策略状态
3. 当前会话所需的 commands 和 tools 被组装出来
4. 如果是交互模式，则创建 interactive app state
5. 用户输入一条消息或命令
6. `QueryEngine` 组装 turn 级和 session 级执行上下文
7. `query.ts` 进入流式 query loop
8. 模型输出文本，也可能发出 tool-use 请求
9. 工具通过内部工具契约和权限系统被执行
10. 工具结果重新并入消息流
11. UI 状态、任务状态、会话状态被更新
12. 这一轮可能完成、压缩、重试，或继续进入下一次迭代

这条主链路是理解整个仓库最有用的心智模型之一。

## 16. 程序员应该怎么读这个仓库

对人类开发者来说，一个比较稳妥的阅读顺序是：

1. 先看入口和注册表
2. 再看核心抽象：command、tool、task、app state、query engine
3. 选一条具体用户路径做端到端追踪
4. 最后再深入 bridge、MCP、plugin 等大子系统

推荐顺序：

1. `src/main.tsx`
2. `src/commands.ts`
3. `src/Tool.ts`
4. `src/tools.ts`
5. `src/Task.ts`
6. `src/tasks.ts`
7. `src/QueryEngine.ts`
8. `src/query.ts`
9. `src/state/AppStateStore.ts`
10. `src/entrypoints/mcp.ts`

读完这些后，再按兴趣深入：

- 远程与 session：`src/bridge/`
- UI 行为：`src/components/`、`src/state/`、`src/context/`
- 平台与基础设施：`src/services/`、`src/utils/`
- 扩展能力：plugin、skill、MCP、agent 相关目录

## 17. AI 代理应该怎么读这个仓库

对 AI 来说，下面这些检索策略通常最有效：

- 先找注册表，再找实现
- 先找类型定义和聚合入口，再钻具体文件
- 把“有哪些能力”和“能力怎么执行”分开分析
- 显式追踪 feature gate
- 把 `QueryEngine`、`query.ts`、`Tool.ts` 当成调度中枢
- 用目录边界推断模块所有权

比较有效的提问方式包括：

- “找到命令是在哪里注册的”
- “找到工具执行上下文的中心定义”
- “追踪某个工具从注册到执行的路径”
- “解释这个仓库里 tool 和 task 的区别”
- “找出 session state 是哪些文件负责的”
- “追踪 MCP server 如何调用到内部工具”

## 18. 后续值得补充的文档

如果还要继续完善这个仓库的文档，下一批最有价值的内容会是：

- `src/bridge/` 子系统专项导读
- 工具运行时深挖文档
- plugin 与 skill 架构说明
- session / message 模型参考
- 内部术语与 feature flag 词汇表

## 19. 简短总结

把当前这份 Claude Code 源码快照放在一起看，它最适合被理解为：

- 一个多运行模式的 CLI 应用
- 一个带持久会话状态的对话引擎
- 一个以工具为中心的执行运行时
- 一个具备任务管理能力的 agent 系统
- 一个有状态的终端 UI 应用
- 一个可通过 MCP 对外暴露能力的平台
- 一个强依赖权限、策略和远程会话能力的产品系统

只要先抓住注册表和核心抽象，这个仓库就会比表面上容易读很多。
