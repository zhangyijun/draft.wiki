基于对代码的分析，我为您制定了详细的SessionProcessor文档编写计划。
文档概述
SessionProcessor是OpenCode核心的AI流式响应处理器，负责管理工具调用、推理过程、文本生成、错误重试和状态跟踪。文档将提供完整的处理流程说明、状态转换图和关键特性分析。
文档结构大纲
1. 概述与架构定位
- SessionProcessor在OpenCode中的角色和职责
- 与Session、MessageV2、SessionStatus等模块的关系
- 主要使用场景：SessionPrompt和SessionCompaction
2. 核心数据结构
- 输入参数：assistantMessage、sessionID、model、abort
- 内部状态：toolcalls（工具调用映射）、snapshot（快照）、blocked（阻塞标志）、attempt（重试次数）
- 类型定义：Info、Result、StreamInput、TBD
3. 处理流程详解
- 创建阶段：create()函数初始化处理器
- 主循环：process()方法的事件处理循环
- 事件类型处理（28种事件）：
  - 会话状态：start、finish
  - 推理过程：reasoning-start、reasoning-delta、reasoning-end
  - 工具调用：tool-input-start、tool-call、tool-result、tool-error
  - 文本生成：text-start、text-delta、text-end
  - 步骤跟踪：start-step、finish-step
  - 错误处理：error
4. 状态管理系统
4.1 会话状态（SessionStatus）
- idle：空闲状态
- busy：处理中状态
- retry：重试等待状态（包含attempt、message、next）
4.2 工具调用状态生命周期
pending → running → completed/error
- pending：工具调用创建，等待执行
- running：工具开始执行
- completed：工具成功完成
- error：工具执行失败
4.3 处理结果状态
- "stop"：停止处理（错误或阻塞）
- "continue"：继续处理
5. 错误处理与重试机制
- 错误类型识别：APIError、Permission.RejectedError等
- 重试逻辑：基于错误类型和重试头信息的智能退避
- 阻塞处理：权限拒绝导致的流程停止
6. 关键特性详解
- Doom Loop检测：同一工具连续3次相同调用的防止机制
- 权限检查系统：doom_loop、edit、bash等权限验证
- 快照跟踪：通过Snapshot.track()记录文件变更
- 会话摘要生成：自动生成会话和消息摘要
7. 使用示例与集成
- 在SessionPrompt中的使用流程
- 在SessionCompaction中的压缩处理
- 代码示例：创建和处理流式响应
流程图与状态图设计
1. 整体处理流程图（Mermaid）
```mermaid
flowchart TD
    A[创建SessionProcessor] --> B[开始流式处理]
    B --> C{接收事件}
    C --> D[推理事件]
    C --> E[工具调用事件]
    C --> F[文本生成事件]
    C --> G[步骤跟踪事件]
    C --> H[错误事件]
    
    D --> D1[创建/更新推理部分]
    E --> E1[管理工具生命周期]
    F --> F1[处理文本流]
    G --> G1[跟踪步骤和快照]
    H --> H1[错误处理和重试]
    
    D1 --> I{是否完成?}
    E1 --> I
    F1 --> I
    G1 --> I
    H1 --> I
    
    I -->|继续| C
    I -->|停止| J[清理资源]
    J --> K[返回结果]
```
2. 会话状态转换图（Mermaid）

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> busy: 开始处理
    busy --> retry: 可重试错误
    busy --> idle: 处理完成
    retry --> busy: 重试等待结束
    retry --> idle: 重试超时/取消
```
3. 工具调用状态转换图（Mermaid）
```mermaid
stateDiagram-v2
    [*] --> pending: tool-input-start
    pending --> running: tool-call
    running --> completed: tool-result
    running --> error: tool-error
    completed --> [*]
    error --> [*]
```