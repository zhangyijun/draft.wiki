TaskTool 执行流程分析
1. 工具定义与初始化
- 工具ID: "task"
- 描述来源: 从 task.txt 加载，动态插入可用代理列表
- 参数定义:
  - description: 任务简短描述（3-5词）
  - prompt: 代理执行的具体任务
  - subagent_type: 使用的专门代理类型
  - session_id（可选）: 继续现有任务会话
2. 核心执行流程（execute 函数）
阶段1：会话准备
```
// 1. 代理验证
const agent = await Agent.get(params.subagent_type)
// 2. 会话获取/创建
const session = await iife(async () => {
  if (params.session_id) {
    // 尝试继续现有会话
    const found = await Session.get(params.session_id).catch(() => {})
    if (found) return found
  }
  // 创建新会话（作为子会话）
  return await Session.create({
    parentID: ctx.sessionID,
    title: params.description + ` (@${agent.name} subagent)`,
  })
})
```
阶段2：事件监听与元数据管理
```
// 3. 初始元数据更新
ctx.metadata({
  title: params.description,
  metadata: { sessionId: session.id }
})
// 4. 工具执行跟踪
const parts: Record<string, MessageV2.ToolPart> = {}
const unsub = Bus.subscribe(MessageV2.Event.PartUpdated, async (evt) => {
  // 过滤：仅目标会话的非当前消息工具部分
  if (evt.properties.part.sessionID !== session.id) return
  if (evt.properties.part.messageID === messageID) return
  if (evt.properties.part.type !== "tool") return
  
  // 收集工具执行结果
  parts[evt.properties.part.id] = evt.properties.part
  
  // 实时更新元数据
  ctx.metadata({
    title: params.description,
    metadata: {
      summary: Object.values(parts).sort((a, b) => a.id?.localeCompare(b.id)),
      sessionId: session.id,
    },
  })
})
```
阶段3：提示执行配置
```
// 5. 模型选择
const model = agent.model ?? {
  modelID: msg.info.modelID,
  providerID: msg.info.providerID,
}
// 6. 中断处理
function cancel() { SessionPrompt.cancel(session.id) }
ctx.abort.addEventListener("abort", cancel)
using _ = defer(() => ctx.abort.removeEventListener("abort", cancel))
// 7. 工具权限配置
const config = await Config.get()
const tools = {
  todowrite: false,
  todoread: false,
  task: false,
  ...Object.fromEntries((config.experimental?.primary_tools ?? []).map((t) => [t, false])),
  ...agent.tools,  // 代理特定工具配置
}
```
阶段4：子任务执行
```
// 8. 调用子代理
const result = await SessionPrompt.prompt({
  messageID,        // 新消息ID
  sessionID: session.id,  // 子会话ID
  model: { modelID: model.modelID, providerID: model.providerID },
  agent: agent.name,
  tools,            // 过滤后的工具集
  parts: await SessionPrompt.resolvePromptParts(params.prompt),
})
```
阶段5：结果聚合
```
// 9. 收集所有工具执行记录
const all = await Session.messages({ sessionID: session.id })
  .then(msgs => msgs.filter(x => x.info.role === "assistant"))
  .then(msgs => msgs.flatMap(msg => msg.parts.filter((x: any) => x.type === "tool")))
// 10. 构建输出
const text = result.parts.findLast((x) => x.type === "text")?.text ?? ""
const output = text + "\n\n" + [
  "<task_metadata>",
  `session_id: ${session.id}`,
  "</task_metadata>"
].join("\n")
```
3. 主要事件通知

| 事件类型 | 触发时机 | 数据内容 |
|---------|---------|---------|
| ctx.metadata 调用 | 初始化和每次工具更新 | 标题、会话ID、工具执行摘要 |
| MessageV2.Event.PartUpdated | 子会话中任何工具部分更新 | 完整的工具部分数据 |
| SessionPrompt.prompt 内部事件 | 子代理执行期间 | AI响应流、工具调用等 |
| SessionPrompt.cancel | 父任务被中止时 | 会话ID |

4. 执行流程图
```mermaid
flowchart TD
    Start[TaskTool.execute被调用] --> ValidateAgent[验证subagent_type]
    ValidateAgent -->|无效| Error[抛出错误]
    ValidateAgent -->|有效| GetSession{是否有session_id?}
    
    GetSession -->|有| TryResume[尝试恢复现有会话]
    TryResume -->|成功| SessionReady[会话就绪]
    TryResume -->|失败| CreateNew
    GetSession -->|无| CreateNew[创建新子会话]
    
    CreateNew --> SessionReady
    
    SessionReady --> GetCurrentMsg[获取当前消息]
    GetCurrentMsg --> CheckRole{角色是否为assistant?}
    CheckRole -->|否| RoleError[抛出错误]
    CheckRole -->|是| InitMetadata[初始化元数据]
    
    InitMetadata --> SetupEventListeners[设置事件监听器]
    SetupEventListeners --> SubPartUpdated[订阅PartUpdated事件]
    SubPartUpdated --> InitPartsStorage[初始化parts存储]
    
    InitPartsStorage --> DetermineModel[确定模型配置]
    DetermineModel --> SetupAbortHandler[设置中断处理器]
    SetupAbortHandler --> ResolvePrompt[解析prompt部分]
    ResolvePrompt --> GetConfig[获取配置]
    
    GetConfig --> ConfigureTools[配置工具权限]
    ConfigureTools --> FilterTools[过滤工具: 禁用todowrite/todoread/task等]
    
    FilterTools --> CallSubagent[调用SessionPrompt.prompt]
    
    CallSubagent --> SubProcess[子代理处理流程]
    SubProcess --> CollectResults[收集执行结果]
    
    CollectResults --> Unsubscribe[取消事件订阅]
    Unsubscribe --> AggregateTools[聚合所有工具执行]
    AggregateTools --> ExtractText[提取文本输出]
    ExtractText --> BuildOutput[构建最终输出]
    
    BuildOutput --> ReturnResult[返回结果]
    
    %% 事件通知路径
    InitMetadata -->|ctx.metadata| MetaEvent[元数据更新事件]
    SubPartUpdated -->|Bus.subscribe| PartUpdateEvent[工具部分更新事件]
    
    subgraph "事件监听循环"
        PartUpdateEvent --> FilterCheck{过滤条件检查}
        FilterCheck -->|通过| UpdateParts[更新parts存储]
        UpdateParts -->|ctx.metadata| RealTimeMeta[实时元数据更新]
        RealTimeMeta --> PartUpdateEvent
    end
    
    %% 中断处理路径
    SetupAbortHandler -->|ctx.abort.addEventListener| AbortListener[中断监听器]
    AbortListener -->|触发abort| CancelSubsession[调用SessionPrompt.cancel]
    
    %% 结果构建
    ExtractText --> AddMetadata[添加session_id元数据]
    AddMetadata --> BuildOutput
```
5. 关键设计特点
1. 会话隔离：每个任务在独立的子会话中执行，避免上下文污染
2. 实时监控：通过事件订阅实时跟踪工具执行进度
3. 权限控制：自动禁用任务管理相关工具（todowrite/todoread/task），防止递归调用
4. 中断传播：父任务中止时自动取消子会话
5. 结果聚合：收集并汇总所有工具执行记录，提供完整执行摘要
6. 会话延续：支持通过 session_id 继续之前未完成的任务
6. 代码位置参考
- 工具定义：packages/opencode/src/tool/task.ts:14-119
- 事件订阅：第56-68行（MessageV2.Event.PartUpdated）
- 会话管理：第33-43行（获取/创建会话）
- 中断处理：第75-79行（abort事件监听）
- 工具过滤：第91-97行（禁用特定工具）
该设计实现了高度模块化的任务执行，将子任务隔离在独立会话中，同时通
▣  Plan · deepseek-reasoner · 1m 47s