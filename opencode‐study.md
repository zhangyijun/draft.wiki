基于分析，OpenCode项目的主要模块和技术方案如下：
主要模块
1. 核心引擎 (packages/opencode)
- AI代理系统：build/plan双模式代理
- 工具框架：文件操作、代码搜索、Git集成等
- LSP集成：语言服务器协议支持
- 会话管理：对话和任务执行
2. 用户界面层
- 控制台 (packages/console)：Web管理界面
- 桌面应用 (packages/desktop)：桌面客户端
- 企业版 (packages/enterprise)：企业级功能
- 文档网站 (packages/web)：Astro文档站点
3. SDK和集成
- 多语言SDK (packages/sdk)：Go/JS/Python客户端
- 插件系统 (packages/plugin)：扩展支持
- 编辑器扩展 (packages/extensions)：Zed等编辑器插件
- Slack集成 (packages/slack)：Slack机器人
4. 基础设施
- UI组件库 (packages/ui)：共享组件
- 工具库 (packages/util)：通用工具函数
- 构建脚本 (packages/script)：发布和构建
技术方案
1. 运行时和语言
- Bun：主要运行时（替代Node.js）
- TypeScript：类型安全开发
- SolidJS：前端框架（性能优先）
2. AI和模型
- Vercel AI SDK：统一AI接口
- 多模型支持：OpenAI、Anthropic、Google、Azure等
- MCP协议：Model Context Protocol集成
3. 架构模式
- 客户端-服务器：TUI/Web/Desktop客户端 + 无服务器后端
- 微服务：认证、API、日志分离部署
- 事件驱动：Webhook和实时消息
4. 云原生部署
- Cloudflare Workers：无服务器函数
- PlanetScale：MySQL兼容数据库
- SST框架：基础设施即代码
- Turbo：monorepo构建管理
5. 核心特点
- 终端优先：专为TUI优化
- 模型无关：支持任意AI提供商
- 开源生态：100%开源，社区驱动
- 插件化：工具和扩展系统

Zod在OpenCode中的核心用法
1. 类型定义和验证（Type Definition & Validation）
在packages/opencode/src/project/project.ts:11-25：

```
export const Info = z
  .object({
    id: z.string(),
    worktree: z.string(),
    vcsDir: z.string().optional(),
    vcs: z.literal("git").optional(),
    time: z.object({
      created: z.number(),
      initialized: z.number().optional(),
    }),
  })
  .meta({
    ref: "Project",
  })
export type Info = z.infer<typeof Info>
```

关键点：
- z.object() 定义对象结构
- z.string()、z.number() 定义基本类型
- .optional() 表示可选字段
- z.literal("git") 表示必须是字面值"git"
- z.infer<typeof Info> 从schema推导TypeScript类型
2. 运行时验证（Runtime Validation）
在packages/opencode/src/tool/tool.ts:50-60：

```
toolInfo.execute = (args, ctx) => {
  try {
    toolInfo.parameters.parse(args)  // 运行时验证
  } catch (error) {
    if (error instanceof z.ZodError && toolInfo.formatValidationError) {
      throw new Error(toolInfo.formatValidationError(error), { cause: error })
    }
    throw new Error(
      `The ${id} tool was called with invalid arguments: ${error}.\nPlease rewrite the input so it satisfies the expected schema.`,
      { cause: error },
    )
  }
  return execute(args, ctx)
}
```
3. 工具参数定义（Tool Parameter Definition）
在packages/opencode/src/tool/read.ts:21-25：
```
parameters: z.object({
  filePath: z.string().describe("The path to the file to read"),
  offset: z.coerce.number().describe("The line number to start reading from (0-based)").optional(),
  limit: z.coerce.number().describe("The number of lines to read (defaults to 2000)").optional(),
}),
```
特点：
- .describe() 提供参数描述（用于AI理解）
- .coerce.number() 自动类型转换
- .optional() 可选参数
4. 复杂类型组合（Complex Type Composition）
在packages/opencode/src/session/message.ts中：
```
export const ToolInvocation = z.discriminatedUnion("state", [ToolCall, ToolPartialCall, ToolResult]).meta({
  ref: "ToolInvocation",
})
```
高级特性：
- z.discriminatedUnion() 区分联合类型
- .meta({ ref: "..." }) 添加元数据
- 嵌套对象和数组
5. 实际使用示例
在packages/opencode/src/project/project.ts:33-40：
```
const project: Info = {
  id: "global",
  worktree: "/",
  vcs: Info.shape.vcs.parse(Flag.OPENCODE_FAKE_VCS),  // 使用schema验证
  time: {
    created: Date.now(),
  },
}```
6. API文档集成（OpenAPI Integration）
在packages/opencode/src/server/project.ts:18：
schema: resolver(Project.Info.array()),  // 自动生成OpenAPI schema
Zod的设计模式
1. Schema-First设计
// 1. 先定义schema
`const UserSchema = z.object({ name: z.string(), age: z.number() })`
// 2. 推导类型
`type User = z.infer<typeof UserSchema>`
// 3. 运行时验证
const user = UserSchema.parse(data)
2. 类型安全存储
在packages/opencode/src/storage/storage.ts中：
`await Storage.write<Info>(["project", "global"], project)  // 泛型类型安全`
3. 错误处理
```
try {
  const validated = schema.parse(data)
} catch (error) {
  if (error instanceof z.ZodError) {
    // 处理验证错误
    console.log(error.errors)
  }
}
```
为什么使用Zod？
1. 单一来源：Schema定义同时提供类型和验证
2. 开发者体验：优秀的TypeScript集成
3. 运行时安全：确保数据符合预期格式
4. AI友好：.describe()提供自然语言描述
5. 可扩展：支持复杂验证逻辑
项目中的典型模式
```
// 模式1：定义导出schema和类型
export const Schema = z.object({ ... })
export type Type = z.infer<typeof Schema>
// 模式2：工具参数定义
parameters: z.object({
  param1: z.string().describe("描述"),
  param2: z.number().optional(),
})
// 模式3：API响应验证
responses: {
  200: {
    content: {
      "application/json": {
        schema: resolver(Schema),  // 自动生成OpenAPI
      },
    },
  },
}
```
这种模式确保了从工具参数到API响应的全链路类型安全。

Project模块提供的服务/功能
1. 项目信息管理 (project.ts)
- 项目信息定义：定义项目数据结构（ID、工作目录、VCS信息、时间戳）
- 项目发现：从目录自动检测Git项目
- 项目标识生成：基于Git根提交生成唯一项目ID
- 项目存储：持久化存储项目信息到Storage
- 全局项目支持：为非Git目录提供"global"项目
2. 项目实例管理 (instance.ts)
- 上下文管理：提供项目级上下文（目录、工作树、项目信息）
- 实例缓存：按目录缓存项目实例
- 依赖注入：通过provide()方法提供项目上下文
- 状态管理：项目级状态创建和清理
- 资源清理：实例和状态的释放管理
3. 项目状态管理 (state.ts)
- 状态注册：按项目键注册状态对象
- 生命周期管理：状态初始化和清理
- 并发安全：多实例状态隔离
- 错误处理：状态清理时的错误捕获
4. 版本控制系统集成 (vcs.ts)
- Git信息获取：获取当前分支信息
- 分支变更监听：监控Git HEAD文件变化
- 事件发布：分支变更时发布事件
- 状态管理：VCS状态的生命周期管理
5. 项目初始化系统 (bootstrap.ts)
- 模块初始化：协调各模块的初始化顺序
- 插件系统：插件初始化
- 共享系统：Share和ShareNext初始化
- 代码格式化：格式化系统初始化
- LSP集成：语言服务器初始化
- 文件监控：文件变化监听初始化
- VCS初始化：版本控制系统初始化
- 命令监听：监听初始化命令
6. HTTP API服务 (server/project.ts)
- 项目列表API：GET / 获取所有项目
- 当前项目API：GET /current 获取当前项目信息
- OpenAPI集成：自动生成API文档
7. 核心功能服务
7.1 项目识别服务
- Git仓库检测和解析
- 项目根目录确定
- 唯一标识生成和缓存
7.2 上下文隔离服务
- 多项目并行支持
- 项目间状态隔离
- 资源按项目清理
7.3 生命周期管理
- 项目实例创建和销毁
- 状态初始化和清理
- 事件订阅和发布
7.4 存储服务
- 项目信息持久化
- 键值存储抽象
- 类型安全存储操作
7.5 事件系统集成
- 文件变化事件处理
- 命令执行事件监听
- 分支变更事件发布
8. 辅助功能
8.1 日志服务
- 结构化日志记录
- 性能计时支持
- 错误追踪
8.2 配置管理
- 环境标志处理（如Flag.OPENCODE_FAKE_VCS）
- 项目特定配置
8.3 工具集成
- Bun文件操作
- Shell命令执行（通过$）
- 路径处理工具
9. 设计模式实现
9.1 单例模式
- 项目实例单例管理
- 按目录缓存的单例
9.2 工厂模式
- fromDirectory() 工厂方法
- 项目对象创建
9.3 观察者模式
- 文件变化监听
- 事件订阅/发布
9.4 依赖注入
- 上下文提供模式
- 状态注入
9.5 仓储模式
- Storage抽象层
- 数据持久化管理
10. 跨模块协作
Project模块作为核心基础设施，为以下模块提供支持：
- 工具系统：提供工作目录上下文
- LSP系统：提供项目根目录
- 文件系统：提供项目边界
- 插件系统：提供项目级插件初始化
- 共享系统：提供项目级共享上下文
- 命令系统：响应初始化命令
总结
Project模块提供了12个核心服务：
1. 项目信息定义和验证
2. 项目发现和识别
3. 实例管理和缓存
4. 上下文隔离和注入
5. 状态生命周期管理
6. VCS集成和监控
7. 存储持久化
8. 事件系统集成
9. 初始化协调
10. HTTP API服务
11. 日志和监控
12. 跨模块协作支持
这些服务共同构成了OpenCode的多项目管理基础架构，支持在单个OpenCode实例中同时处理多个项目，每个项目都有独立的状
▣  Plan · deepseek-chat · 1m 3s

基于深入分析，我来为您详细解释OpenCode项目中AI的工作流程，并生成流程图来理解各关键模块的合作关系。
OpenCode AI工作流程详细分析
1. 整体架构概览
OpenCode采用客户端-服务器架构，AI工作流程涉及多个核心模块的协作：
用户输入 → 会话管理 → AI模型 → 工具执行 → 结果返回
2. 核心模块协作流程图
```mermaid
graph TB
    subgraph "用户界面层"
        UI[用户界面/TUI]
        CLI[命令行接口]
    end
    
    subgraph "会话管理层"
        SP[SessionPrompt<br/>会话提示处理]
        SM[Session<br/>会话管理]
        SPROC[SessionProcessor<br/>会话处理器]
    end
    
    subgraph "AI模型层"
        AGENT[Agent<br/>代理系统]
        PROVIDER[Provider<br/>AI提供商]
        MODEL[AI模型]
    end
    
    subgraph "工具执行层"
        TOOLREG[ToolRegistry<br/>工具注册表]
        TOOLS[工具系统<br/>read/edit/bash等]
        PERM[Permission<br/>权限系统]
    end
    
    subgraph "基础设施层"
        INSTANCE[Instance<br/>项目实例]
        STORAGE[Storage<br/>存储系统]
        CONFIG[Config<br/>配置管理]
    end
    
    UI --> SP
    CLI --> SP
    
    SP --> SM
    SM --> SPROC
    
    SPROC --> AGENT
    AGENT --> PROVIDER
    PROVIDER --> MODEL
    
    SPROC --> TOOLREG
    TOOLREG --> TOOLS
    TOOLS --> PERM
    
    INSTANCE --> SM
    INSTANCE --> TOOLS
    STORAGE --> SM
    CONFIG --> AGENT
    CONFIG --> PROVIDER
    
    MODEL -->|流式响应| SPROC
    TOOLS -->|工具结果| SPROC
    SPROC -->|最终响应| SM
    SM -->|更新会话| UI
```
3. 详细工作流程步骤
阶段1：用户输入处理 (SessionPrompt.prompt())
1. 用户输入 → 2. 解析代理/模型配置 → 3. 读取文件引用 → 4. 创建用户消息
关键文件: packages/opencode/src/session/prompt.ts:84-120
```
// 输入验证
const PromptInput = z.object({
  sessionID: Identifier.schema("session"),
  messageID: Identifier.schema("message").optional(),
  model: z.object({ providerID: z.string(), modelID: z.string() }).optional(),
  agent: z.string().optional(),
  // ... 其他参数
})
```
阶段2：会话准备 (Session.create())
1. 获取或创建会话 → 2. 加载代理配置 → 3. 准备系统提示 → 4. 构建工具列表
关键文件: packages/opencode/src/session/index.ts
```
// 会话创建
export async function create(input: {
  title?: string
  projectID?: string
  directory?: string
}): Promise<Info>
```
阶段3：AI模型调用 (SessionProcessor.process())
1. 选择AI提供商 → 2. 加载模型 → 3. 流式调用 → 4. 实时处理事件
关键文件: packages/opencode/src/session/processor.ts:49-150
```
// 流式处理
const stream = streamText(streamInput)
for await (const value of stream.fullStream) {
  switch (value.type) {
    case "text-delta": // 文本生成
    case "reasoning-delta": // 推理过程
    case "tool-call": // 工具调用
    case "tool-result": // 工具结果
  }
}```
阶段4：工具执行 (ToolRegistry.execute())
1. 验证工具参数 → 2. 检查权限 → 3. 执行工具 → 4. 返回结果
关键文件: packages/opencode/src/tool/tool.ts:49-61
```
// 工具执行包装
toolInfo.execute = (args, ctx) => {
  try {
    toolInfo.parameters.parse(args) // Zod验证
  } catch (error) {
    throw new Error(`Invalid arguments: ${error}`)
  }
  return execute(args, ctx)
}
```
阶段5：结果处理和会话更新
1. 更新工具状态 → 2. 计算成本 → 3. 生成摘要 → 4. 持久化存储
4. 关键模块职责详解
4.1 SessionPrompt (会话提示处理)
- 职责: 处理用户输入，准备AI调用
- 关键功能:
  - 解析文件引用并调用read工具
  - 构建系统提示和环境信息
  - 选择代理和模型配置
  - 准备工具列表和权限
4.2 SessionProcessor (会话处理器)
- 职责: 管理AI流式响应和工具调用
- 关键功能:
  - 实时处理流事件（文本、推理、工具）
  - 管理工具调用状态
  - 防止无限循环（doom loop检测）
  - 错误处理和重试机制
4.3 Provider (AI提供商)
- 职责: 统一AI模型接口
- 支持提供商:
  - OpenAI (@ai-sdk/openai)
  - Anthropic (@ai-sdk/anthropic)
  - Google (@ai-sdk/google)
  - Azure (@ai-sdk/azure)
  - Amazon Bedrock (@ai-sdk/amazon-bedrock)
  - OpenRouter (@openrouter/ai-sdk-provider)
4.4 Agent (代理系统)
- 职责: 定义AI代理的行为和权限
- 内置代理:
  - build: 完全访问权限，用于开发
  - plan: 只读权限，用于分析和规划
  - general: 复杂搜索和多步骤任务
4.5 ToolRegistry (工具注册表)
- 职责: 管理和执行工具
- 内置工具:
  - 文件操作: read, write, edit, glob, grep
  - 系统操作: bash, task
  - 代码操作: lsp-diagnostics, lsp-hover
  - Web操作: webfetch, websearch
  - 会话管理: todo
4.6 Permission (权限系统)
- 职责: 控制工具访问权限
- 权限级别:
  - allow: 允许执行
  - ask: 询问用户确认
  - deny: 拒绝执行
- 权限类型:
  - 文件编辑权限
  - Bash命令权限
  - Web访问权限
  - 外部目录访问
5. 数据流详细流程

```mermaid
sequenceDiagram
    participant U as 用户
    participant SP as SessionPrompt
    participant SM as Session
    participant PROC as SessionProcessor
    participant AG as Agent
    participant PV as Provider
    participant AI as AI模型
    participant TR as ToolRegistry
    participant T as 工具
    
    U->>SP: 输入消息
    SP->>SM: 创建/获取会话
    SM->>AG: 加载代理配置
    AG->>PV: 选择AI提供商
    PV->>AI: 加载模型
    
    SP->>PROC: 准备处理器
    PROC->>AI: 流式调用模型
    
    AI-->>PROC: 流式响应
    Note over PROC,AI: 实时处理事件
    
    alt 工具调用
        PROC->>TR: 执行工具
        TR->>T: 验证并执行
        T-->>TR: 工具结果
        TR-->>PROC: 返回结果
        PROC->>AI: 提供工具结果
    end
    
    AI-->>PROC: 最终响应
    PROC->>SM: 更新会话
    SM->>U: 显示结果
```
6. 状态管理和上下文维护
6.1 实例状态管理 (Instance)
- 基于工作目录的隔离状态
- 自动清理和资源管理
- 项目级上下文提供
6.2 会话状态管理 (SessionStatus)
- 实时状态跟踪（空闲、忙碌、重试）
- 事件总线通知
- 用户界面状态同步
6.3 存储系统 (Storage)
- 分层键值存储
- 会话和消息持久化
- 类型安全操作
6.4 会话压缩 (SessionCompaction)
- 当上下文过长时自动压缩
- 消息过滤和摘要生成
- 成本优化
7. 错误处理和恢复机制
7.1 错误类型
- 验证错误: Zod模式验证失败
- 权限错误: 工具访问被拒绝
- 执行错误: 工具执行失败
- 模型错误: AI提供商错误
7.2 恢复策略
- 自动重试: 可配置的重试次数
- 会话回滚: 使用SessionRevert
- 用户确认: 权限询问机制
- 错误传播: 清晰的错误消息
8. 性能优化特性
8.1 流式处理
- 实时文本生成
- 渐进式工具调用
- 即时用户反馈
8.2 缓存机制
- 模型加载缓存
- 文件读取缓存
- 会话状态缓存
8.3 成本控制
- 令牌使用跟踪
- 成本计算和限制
- 会话压缩减少上下文长度
9. 扩展性设计
9.1 插件系统 (Plugin)
- 自定义工具注册
- 自定义AI提供商
- 配置扩展
9.2 MCP集成 (MCP)
- Model Context Protocol支持
- 外部工具集成
- 标准化接口
9.3 配置系统 (Config)
- 用户级配置
- 项目级配置
- 环境变量支持
10. 总结：核心协作模式
OpenCode的AI工作流程体现了模块化、可扩展、类型安全的设计理念：
1. 清晰的职责分离: 每个模块有明确的单一职责
2. 统一的接口设计: 使用Zod确保类型安全
3. 实时交互体验: 流式处理和即时反馈
4. 细粒度权限控制: 基于代理的权限管理
5. 多提供商支持: 统一的AI模型接口
6. 状态持久化: 完整的会话历史记录
7. 错误恢复: 多层错误处理和恢复机制
这种架构使得OpenCode能够高效处理复杂的AI辅助编程任务，同时保持系统的稳定性和可维护性。

基于对代码的深入分析，我来详细解释OpenCode中prompt的loop机制：
OpenCode Prompt Loop机制详细分析
1. Loop的整体架构
OpenCode的prompt loop是一个状态机驱动的循环处理系统，负责管理AI对话的完整生命周期。核心循环在
packages/opencode/src/session/prompt.ts:234-630的loop函数中实现。
2. Loop状态流程图
```mermaid
graph TD
    A[开始Loop] --> B{会话状态检查}
    B -->|空闲| C[获取会话消息]
    B -->|忙碌| D[等待或加入回调]
    
    C --> E[分析消息历史]
    E --> F{检查结束条件}
    F -->|满足| G[退出Loop]
    F -->|不满足| H{处理任务类型}
    
    H -->|子任务| I[执行子任务工具]
    H -->|压缩任务| J[执行会话压缩]
    H -->|上下文溢出| K[自动创建压缩]
    H -->|正常处理| L[准备AI调用]
    
    I --> M[更新任务状态]
    J --> N[处理压缩结果]
    K --> O[创建压缩任务]
    L --> P[调用AI模型]
    
    M --> C
    N -->|继续| C
    N -->|停止| G
    O --> C
    P --> Q[处理AI响应]
    Q --> R[更新会话状态]
    R --> C
    
    G --> S[清理和返回结果]
```
3. Loop的核心状态机
3.1 初始化和状态管理
```
export const loop = fn(Identifier.schema("session"), async (sessionID) => {
  const abort = start(sessionID)  // 启动会话
  if (!abort) {
    // 如果会话已在处理中，加入回调队列等待结果
    return new Promise<MessageV2.WithParts>((resolve, reject) => {
      const callbacks = state()[sessionID].callbacks
      callbacks.push({ resolve, reject })
    })
  }
  
  using _ = defer(() => cancel(sessionID))  // 自动清理
  
  let step = 0
  while (true) {  // 主循环
    // ... 循环逻辑
  }
})
```
3.2 消息历史分析 (prompt.ts:250-277)
```
// 分析消息历史，找到关键消息
let lastUser: MessageV2.User | undefined
let lastAssistant: MessageV2.Assistant | undefined
let lastFinished: MessageV2.Assistant | undefined
let tasks: (MessageV2.CompactionPart | MessageV2.SubtaskPart)[] = []
// 从最新消息向前遍历
for (let i = msgs.length - 1; i >= 0; i--) {
  const msg = msgs[i]
  if (!lastUser && msg.info.role === "user") lastUser = msg.info as MessageV2.User
  if (!lastAssistant && msg.info.role === "assistant") lastAssistant = msg.info as MessageV2.Assistant
  if (!lastFinished && msg.info.role === "assistant" && msg.info.finish)
    lastFinished = msg.info as MessageV2.Assistant
  if (lastUser && lastFinished) break
  
  // 收集待处理的任务（压缩或子任务）
  const task = msg.parts.filter((part) => part.type === "compaction" || part.type === "subtask")
  if (task && !lastFinished) {
    tasks.push(...task)
  }
}
```
3.3 循环结束条件检查 (prompt.ts:270-277)
```
// 检查是否应该退出循环
if (
  lastAssistant?.finish &&
  !["tool-calls", "unknown"].includes(lastAssistant.finish) &&
  lastUser.id < lastAssistant.id
) {
  log.info("exiting loop", { sessionID })
  break  // 退出循环
}
```
结束条件：
1. 存在已完成的assistant消息
2. 完成原因不是tool-calls或unknown
3. user消息在assistant消息之前
4. Loop的四种处理路径
4.1 路径A：子任务处理 (prompt.ts:293-400)
```
// pending subtask
if (task?.type === "subtask") {
  const taskTool = await TaskTool.init()
  // 创建assistant消息
  const assistantMessage = await Session.updateMessage({ ... })
  
  // 执行子任务工具
  const result = await taskTool.execute(
    {
      prompt: task.prompt,
      description: task.description,
      subagent_type: task.agent,
    },
    { ... }
  )
  
  // 更新任务状态
  assistantMessage.finish = "tool-calls"
  assistantMessage.time.completed = Date.now()
  await Session.updateMessage(assistantMessage)
  
  continue  // 继续循环
}
```
4.2 路径B：压缩任务处理 (prompt.ts:402-418)
```
// pending compaction
if (task?.type === "compaction") {
  const result = await SessionCompaction.process({
    messages: msgs,
    parentID: lastUser.id,
    abort,
    agent: lastUser.agent,
    model: {
      providerID: model.providerID,
      modelID: model.id,
    },
    sessionID,
    auto: task.auto,
  })
  if (result === "stop") break  // 压缩失败，停止循环
  continue  // 继续循环
}
```
4.3 路径C：自动压缩触发 (prompt.ts:420-433)
```
// context overflow, needs compaction
if (
  lastFinished &&
  lastFinished.summary !== true &&
  SessionCompaction.isOverflow({ tokens: lastFinished.tokens, model })
) {
  await SessionCompaction.create({
    sessionID,
    agent: lastUser.agent,
    model: lastUser.model,
    auto: true,
  })
  continue  // 继续循环
}
```
溢出检查条件：
1. 存在已完成的assistant消息
2. 消息不是摘要
3. 令牌使用超过模型限制
4.4 路径D：正常AI处理 (prompt.ts:435-618)
这是最主要的处理路径，包含完整的AI调用流程：
```
// normal processing
const agent = await Agent.get(lastUser.agent)
msgs = insertReminders({ messages: msgs, agent })  // 插入系统提醒
// 创建会话处理器
const processor = SessionProcessor.create({
  assistantMessage: await Session.updateMessage({ ... }),
  sessionID: sessionID,
  model,
  abort,
})
// 准备系统提示
const system = await resolveSystemPrompt({ model, agent, system: lastUser.system })
// 准备工具
const tools = await resolveTools({ agent, sessionID, model, tools: lastUser.tools, processor })
// 调用AI模型
const result = await processor.process({
  // ... 配置参数
  messages: [
    ...system.map((x): ModelMessage => ({ role: "system", content: x })),
    ...MessageV2.toModelMessage(filteredMsgs),
  ],
  tools: model.capabilities.toolcall === false ? undefined : tools,
  model: wrapLanguageModel({ ... }),
})
if (result === "stop") break  // 处理失败，停止循环
continue  // 继续循环
```
5. SessionProcessor的内部循环
在processor.process()内部，还有一个处理AI流式响应的循环：
5.1 流事件处理循环 (processor.ts:57-338)
```
const stream = streamText(streamInput)
for await (const value of stream.fullStream) {
  input.abort.throwIfAborted()
  switch (value.type) {
    case "start":  // 开始处理
    case "reasoning-start":  // 推理开始
    case "reasoning-delta":  // 推理过程
    case "reasoning-end":  // 推理结束
    case "tool-input-start":  // 工具输入开始
    case "tool-call":  // 工具调用
    case "tool-result":  // 工具结果
    case "tool-error":  // 工具错误
    case "start-step":  // 步骤开始
    case "finish-step":  // 步骤结束
    case "text-start":  // 文本开始
    case "text-delta":  // 文本生成
    case "text-end":  // 文本结束
    case "finish":  // 处理完成
    case "error":  // 错误
  }
}```
5.2 Doom Loop检测 (processor.ts:145-184)
```
// 检查是否陷入无限循环
const parts = await MessageV2.parts(input.assistantMessage.id)
const lastThree = parts.slice(-DOOM_LOOP_THRESHOLD)
if (
  lastThree.length === DOOM_LOOP_THRESHOLD &&
  lastThree.every(
    (p) =>
      p.type === "tool" &&
      p.tool === value.toolName &&
      p.state.status !== "pending" &&
      JSON.stringify(p.state.input) === JSON.stringify(value.input),
  )
) {
  // 检测到可能的doom loop
  const permission = await Agent.get(input.assistantMessage.mode).then((x) => x.permission)
  if (permission.doom_loop === "ask") {
    await Permission.ask({ ... })  // 询问用户
  } else if (permission.doom_loop === "deny") {
    throw new Permission.RejectedError(...)  // 拒绝执行
  }
}
```
Doom Loop检测条件：
1. 最近3个工具调用
2. 都是同一个工具
3. 参数完全相同
4. 工具状态不是pending
6. Loop的错误处理和恢复
6.1 错误捕获 (processor.ts:339-380)
```
} catch (e: any) {
  log.error("process", { error: e })
  
  // 检查是否需要重试
  const shouldRetry = await SessionRetry.shouldRetry({
    sessionID: input.sessionID,
    error: e,
    attempt: attempt++,
  })
  
  if (shouldRetry) {
    log.info("retrying", { sessionID: input.sessionID, attempt })
    continue  // 重试
  }
  
  // 标记错误
  input.assistantMessage.error = e
  input.assistantMessage.finish = "error"
  await Session.updateMessage(input.assistantMessage)
  
  throw e  // 抛出错误
}
```
6.2 重试机制 (session/retry.ts)
```
export async function shouldRetry(input: {
  sessionID: string
  error: any
  attempt: number
}): Promise<boolean> {
  // 检查错误类型
  if (error instanceof Permission.RejectedError) return false
  if (error instanceof Message.OutputLengthError) return false
  
  // 检查重试次数
  if (attempt >= MAX_RETRIES) return false
  
  // 检查错误是否可重试
  return isRetryableError(error)
}```
7. Loop的清理和结果返回
7.1 循环结束清理 (prompt.ts:620-630)
```
SessionCompaction.prune({ sessionID })  // 清理压缩数据
// 返回最终结果
for await (const item of MessageV2.stream(sessionID)) {
  if (item.info.role === "user") continue
  const queued = state()[sessionID]?.callbacks ?? []
  for (const q of queued) {
    q.resolve(item)  // 通知等待的回调
  }
  return item
}
```
7.2 回调队列管理 (prompt.ts:209-232)
```
export function cancel(sessionID: string) {
  log.info("cancel", { sessionID })
  const s = state()
  const match = s[sessionID]
  if (!match) return
  
  match.abort.abort()  // 中止处理
  for (const item of match.callbacks) {
    item.reject()  // 拒绝所有等待的回调
  }
  delete s[sessionID]
  SessionStatus.set(sessionID, { type: "idle" })
}
```
8. Loop的关键设计模式
8.1 生产者-消费者模式
- 生产者: SessionPrompt.prompt() 创建用户消息
- 消费者: loop() 函数处理消息
- 队列: 回调队列管理并发请求
8.2 状态机模式
- 状态: 空闲、忙碌、处理中、完成、错误
- 转换: 基于消息历史和任务类型的状态转换
- 事件: 流事件驱动状态更新
8.3 责任链模式
```
// 处理路径的责任链
if (task?.type === "subtask") {
  // 处理子任务
} else if (task?.type === "compaction") {
  // 处理压缩
} else if (contextOverflow) {
  // 触发自动压缩
} else {
  // 正常AI处理
}
```
8.4 观察者模式
- 主题: 会话状态变化
- 观察者: 回调队列中的等待者
- 通知: 结果返回时通知所有观察者
9. Loop的性能优化
9.1 懒加载和缓存

```
const state = Instance.state(() => {
  // 状态懒加载
  const data: Record<string, { abort: AbortController; callbacks: any[] }> = {}
  return data
})
```
9.2 流式处理
- 实时处理AI响应
- 渐进式工具调用
- 即时用户反馈
9.3 上下文管理
- 自动会话压缩
- 令牌使用跟踪
- 溢出检测和恢复
10. 总结：Loop的核心价值
OpenCode的prompt loop机制提供了：
1. 健壮的错误处理: 多层错误捕获和恢复
2. 高效的并发管理: 回调队列和状态锁
3. 智能的上下文管理: 自动压缩和溢出处理
4. 安全的工具调用: Doom loop检测和权限控制
5. 灵活的任务处理: 支持子任务和压缩任务
6. 实时的用户体验: 流式处理和即时反馈
这个复杂的循环系统使得OpenCode能够处理长时间、多步骤的AI对话，同时保持系统的稳定性和响应性。
