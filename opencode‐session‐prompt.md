基于对 SessionPrompt 模块的代码分析，以下是详细处理流程、流程图与状态图：
1. 概述与职责
SessionPrompt 是 OpenCode 会话处理的核心模块，负责：
- 接收用户输入并创建消息
- 管理 AI 响应的流式处理循环
- 协调工具调用、子任务、压缩等操作
- 维护会话状态和错误处理
主要文件：packages/opencode/src/session/prompt.ts:1486
2. 核心函数分析
2.1 入口函数：SessionPrompt.prompt()
```
export const prompt = fn(PromptInput, async (input) => {
  const message = await createUserMessage(input)  // 创建用户消息
  if (input.noReply === true) return message
  return loop(input.sessionID)                    // 进入主处理循环
})
```
2.2 主处理循环：SessionPrompt.loop()
```
export const loop = fn(Identifier.schema("session"), async (sessionID) => {
  const abort = start(sessionID)                  // 启动会话，设置中断信号
  using _ = defer(() => cancel(sessionID))        // 确保清理
  
  let step = 0
  while (true) {
    SessionStatus.set(sessionID, { type: "busy" }) // 设置为处理中状态
    
    // 获取并分析消息流
    let msgs = await MessageV2.filterCompacted(MessageV2.stream(sessionID))
    
    // 查找关键消息
    let lastUser: MessageV2.User | undefined
    let lastAssistant: MessageV2.Assistant | undefined
    let lastFinished: MessageV2.Assistant | undefined
    
    // 处理四种主要情况
    if (task?.type === "subtask") { /* 子任务处理 */ }
    else if (task?.type === "compaction") { /* 压缩处理 */ }
    else if (lastFinished && SessionCompaction.isOverflow(...)) { /* 上下文溢出处理 */ }
    else { /* 正常AI处理 */ }
  }
})
```
3. 处理流程图
```mermaid
flowchart TD
    Start[SessionPrompt.prompt被调用] --> CreateMsg[创建用户消息]
    CreateMsg --> CheckNoReply{noReply=true?}
    CheckNoReply -->|是| ReturnMsg[直接返回用户消息]
    CheckNoReply -->|否| LoopStart[进入loop主循环]
    
    LoopStart --> Init[初始化会话状态<br/>设置abort信号]
    Init --> WhileLoop[While true循环]
    
    WhileLoop --> GetMsgs[获取并过滤消息流]
    GetMsgs --> FindKeys[查找关键消息<br/>lastUser/lastAssistant/lastFinished]
    FindKeys --> CheckConditions{检查处理条件}
    
    CheckConditions -->|子任务| Subtask[执行TaskTool处理子任务]
    CheckConditions -->|压缩任务| Compaction[调用SessionCompaction处理压缩]
    CheckConditions -->|上下文溢出| Overflow[自动创建压缩任务]
    CheckConditions -->|正常处理| Normal
    
    Subtask --> ContinueCheck{结果检查}
    Compaction --> ContinueCheck
    Overflow --> ContinueCheck
    
    Normal --> Prepare[准备AI处理]
    Prepare --> CreateProcessor[创建SessionProcessor]
    CreateProcessor --> PrepareSystem[准备系统提示]
    PrepareSystem --> PrepareTools[准备工具集]
    PrepareTools --> PrepareParams[准备模型参数]
    PrepareParams --> InvokeProcessor[调用processor.process]
    InvokeProcessor --> ProcessResult{处理结果}
    
    ProcessResult -->|"stop"| BreakLoop[跳出循环]
    ProcessResult -->|"continue"| ContinueCheck
    
    ContinueCheck -->|继续| WhileLoop
    ContinueCheck -->|停止| Cleanup[清理资源<br/>压缩会话]
    Cleanup --> ReturnResult[返回最终结果]
    
    BreakLoop --> Cleanup
    
    ReturnMsg --> End[结束]
    ReturnResult --> End
```
4. 状态转换图
```mermaid
stateDiagram-v2
    [*] --> idle: 初始状态
    
    idle --> busy: 调用prompt()或loop()<br/>开始处理
    busy --> idle: 处理完成<br/>或手动cancel()
    
    busy --> retry: SessionProcessor遇到<br/>可重试错误（APIError等）
    retry --> busy: 重试等待结束<br/>继续处理
    retry --> idle: 重试超时<br/>或用户取消
    
    note right of busy
        处理中状态：
        - 执行工具调用
        - 流式生成响应
        - 处理子任务/压缩
    end note
    
    note right of retry
        重试状态包含：
        - attempt: 重试次数
        - message: 错误信息
        - next: 下次重试时间
        基于错误头信息智能退避
    end note
```
5. 四种主要处理路径
5.1 子任务处理（Subtask）
触发条件：消息中包含 "subtask" 类型的部分
if (task?.type === "subtask") {
  // 创建助手消息
  // 调用TaskTool执行子任务
  // 更新工具状态（running → completed/error）
}
5.2 压缩处理（Compaction）
触发条件：消息中包含 "compaction" 类型的部分
```
if (task?.type === "compaction") {
  const result = await SessionCompaction.process(...)
  if (result === "stop") break
}
```
5.3 上下文溢出处理（Context Overflow）
触发条件：令牌数超过模型限制
```
if (lastFinished && SessionCompaction.isOverflow(...)) {
  await SessionCompaction.create({ auto: true })
  continue
}
```
5.4 正常AI处理（Normal Processing）
触发条件：上述条件均不满足
```
const processor = SessionProcessor.create({ ... })
const system = await resolveSystemPrompt({ ... })
const tools = await resolveTools({ ... })
const params = await Plugin.trigger("chat.params", ...)
const result = await processor.process({
  // 流式处理配置
  messages: [...],
  tools: ...,
  model: wrapLanguageModel(...)
})
if (result === "stop") break
```
6. 关键特性
6.1 智能工具解析
- 工具修复：自动修复大小写错误的工具名（第518-538行）
- 动态工具启用：基于agent配置和通配符过滤工具
- MCP工具集成：支持Model Context Protocol工具
6.2 插件系统集成
- chat.params：修改聊天参数
- tool.execute.before/after：工具执行前后钩子
- chat.message：消息创建钩子
6.3 错误处理与重试
- 智能退避：基于错误头信息计算重试延迟
- 权限检查：doom_loop检测（连续3次相同工具调用）
- 阻塞处理：权限拒绝时停止流程
6.4 会话管理
- 自动标题生成：首次对话时使用small_model生成标题
- 会话摘要：跟踪文件变更和代码差异
- 状态广播：通过Bus.publish发布状态变更事件
7. 代码位置参考
- 主循环入口：packages/opencode/src/session/prompt.ts:234 (loop函数)
- 状态管理：packages/opencode/src/session/status.ts
- 消息处理：packages/opencode/src/session/message-v2.ts
- 处理器集成：packages/opencode/src/session/prompt.ts:441 (SessionProcessor.create)
- 工具解析：packages/opencode/src/session/prompt.ts:656 (resolveTools函数)
这个架构实现了高度模块化的会话处理，将状态管理
▣  Plan · deepseek-reasoner · 1m 52s