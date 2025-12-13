# Agent系统实现流程分析

## 概述

agent/agent.ts是OpenCode的代理管理系统，负责定义、配置和管理不同类型的AI代理。它支持内置代理（general、explore、build、plan）和用户自定义代理，提供统一的权限控制、工具配置和代理生成功能。
核心数据结构
1. 代理信息定义 (Agent.Info)
```
{
  name: string;                    // 代理名称
  description?: string;           // 描述说明
  mode: "subagent" | "primary" | "all";  // 代理模式
  builtIn: boolean;               // 是否为内置代理
  topP?: number;                  // 顶P参数
  temperature?: number;          // 温度参数
  color?: string;                // 显示颜色
  permission: {                  // 权限配置
    edit: Config.Permission;     // 编辑权限
    bash: Record<string, Config.Permission>; // Bash命令权限
    webfetch?: Config.Permission; // 网页抓取权限
    doom_loop?: Config.Permission; // 死循环检测权限
    external_directory?: Config.Permission; // 外部目录权限
  };
  model?: {                      // 模型配置
    modelID: string;
    providerID: string;
  };
  prompt?: string;               // 系统提示词
  tools: Record<string, boolean>; // 工具启用状态
  options: Record<string, any>;  // 其他选项
}
```

详细实现流程
1. 状态初始化流程
```mermaid
flowchart TD
    Start[应用启动/首次调用state] --> GetConfig[调用Config.get]
    GetConfig --> SetDefaults[设置默认值]
    
    SetDefaults --> DefineDefaultTools[定义默认工具列表]
    DefineDefaultTools --> DefineDefaultPerm[定义默认权限]
    DefineDefaultPerm --> DefinePlanPerm[定义Plan代理特殊权限]
    
    DefinePlanPerm --> CreateBuiltin[创建内置代理]
    CreateBuiltin --> CreateGeneral[创建general代理]
    CreateGeneral --> CreateExplore[创建explore代理]
    CreateExplore --> CreateBuild[创建build代理]
    CreateBuild --> CreatePlan[创建plan代理]
    
    CreatePlan --> CheckUserConfig{检查用户配置agent}
    CheckUserConfig -->|无配置| ReturnResult[返回内置代理]
    
    CheckUserConfig -->|有配置| ProcessEach[遍历每个配置项]
    ProcessEach --> CheckDisable{disable=true?}
    CheckDisable -->|是| DeleteAgent[从结果中删除该代理]
    CheckDisable -->|否| CheckExist{代理已存在?}
    
    CheckExist -->|不存在| CreateNew[创建新代理基架]
    CreateNew --> MergeConfig
    CheckExist -->|存在| MergeConfig[合并配置项]
    
    MergeConfig --> MergeModel[合并模型配置]
    MergeModel --> MergePrompt[合并提示词]
    MergePrompt --> MergeTools[合并工具配置]
    MergeTools --> MergeDesc[合并描述]
    MergeDesc --> MergeParams[合并温度/topP参数]
    MergeParams --> MergeMode[合并代理模式]
    MergeMode --> MergeColor[合并颜色]
    MergeColor --> MergePermission[合并权限配置]
    MergePermission --> NextConfig{还有配置项?}
    
    NextConfig -->|有| ProcessEach
    NextConfig -->|无| ReturnResult
```
2. 权限合并流程 (mergeAgentPermissions)
```mermaid
flowchart TD
    Start[权限合并函数调用] --> NormalizeBashBase[规范化base.bash权限]
    NormalizeBashBase -->|string类型| ConvertToObject1[转换为{"*": value}]
    NormalizeBashBase -->|object类型| KeepAsIs1[保持原样]
    
    KeepAsIs1 --> NormalizeBashOverride[规范化override.bash权限]
    ConvertToObject1 --> NormalizeBashOverride
    
    NormalizeBashOverride -->|string类型| ConvertToObject2[转换为{"*": value}]
    NormalizeBashOverride -->|object类型| KeepAsIs2[保持原样]
    
    KeepAsIs2 --> MergeDeep[深度合并权限对象]
    ConvertToObject2 --> MergeDeep
    
    MergeDeep --> ProcessBashField{处理合并后的bash字段}
    ProcessBashField -->|string类型| ConvertToDefault[转换为{"*": value}]
    ProcessBashField -->|object类型| MergeWithDefault[与{"*": "allow"}深度合并]
    ProcessBashField -->|undefined| SetDefault[设置为{"*": "allow"}]
    
    ConvertToDefault --> BuildResult
    MergeWithDefault --> BuildResult
    SetDefault --> BuildResult
    
    BuildResult[构建最终权限对象] --> Return[返回合并后的权限]
```

3. 代理获取流程 (Agent.get)
```mermaid
flowchart TD
    Start[Agent.get(agentName)调用] --> GetState[调用state获取状态]
    GetState --> CheckInit{状态是否已初始化?}
    
    CheckInit -->|否| InitState[执行状态初始化流程]
    CheckInit -->|是| LookupAgent[从状态映射中查找代理]
    
    InitState --> LookupAgent
    
    LookupAgent --> Found{代理是否存在?}
    Found -->|是| ReturnAgent[返回代理信息对象]
    Found -->|否| ReturnUndefined[返回undefined]
```

4. 代理生成流程 (Agent.generate)
```mermaid
flowchart TD
    Start[Agent.generate调用] --> GetDefaultModel[获取默认模型]
    GetDefaultModel --> GetLanguage[获取模型语言支持]
    GetLanguage --> PrepareSystem[准备系统提示]
    
    PrepareSystem --> GetExisting[获取现有代理列表]
    GetExisting --> BuildPrompt[构建生成提示]
    
    BuildPrompt --> CallAI[调用generateObject AI生成]
    CallAI --> ParseResult[解析AI返回的JSON]
    ParseResult --> ValidateSchema[验证schema符合性]
    
    ValidateSchema -->|有效| ReturnGenerated[返回生成的对象]
    ValidateSchema -->|无效| ThrowError[抛出验证错误]
```
状态流转图
```mermaid
stateDiagram-v2
    [*] --> Uninitialized: 应用启动
    
    Uninitialized --> Initializing: 首次调用state/get/list
    note right of Initializing
        初始化阶段：
        1. 读取配置
        2. 设置默认值
        3. 创建内置代理
        4. 合并用户配置
    end note
    
    Initializing --> Ready: 初始化完成
    note right of Ready
        就绪状态：
        - 代理配置加载完成
        - 可响应get/list请求
        - 权限规则生效
    end note
    
    Ready --> Regenerating: 调用Agent.generate
    Regenerating --> Ready: 生成完成（不修改状态）
    
    Ready --> ConfigChanged: 配置文件更新
    ConfigChanged --> Reinitializing: 重新初始化状态
    Reinitializing --> Ready: 重新初始化完成
    
    note right of Regenerating
        AI生成代理：
        - 使用默认模型
        - 基于描述生成配置
        - 返回但不存储
    end note
```

主要事件通知机制

1. 隐式状态变更通知
虽然代码中没有显式的事件发布，但状态变更通过以下方式传播：

| 事件类型 | 触发条件 | 传播机制 | 影响范围 |
|---------|---------|---------|---------|
| 配置更新 | opencode.jsonc 文件修改 | Config.get() 重新读取 | 所有代理配置 |
| 代理禁用 | 配置中设置 disable: true | 状态重新计算时过滤 | 特定代理不可用 |
| 权限变更 | 权限配置修改 | mergeAgentPermissions 重新合并 | 代理权限行为变化 |

2. 外部监听方式
- 轮询检查: 通过 Agent.list() 定期获取代理列表
- 配置监听: 依赖文件系统监听配置变化
- 状态依赖: 其他模块通过 Agent.get() 获取最新状态
已有代理表格

| 代理名称 | 模式 | 内置 | 主要用途 | 关键权限 | 工具配置特点 |
|---------|------|------|---------|---------|------------|
| general | subagent | ✓ | 通用多步骤任务执行 | 默认权限 | 禁用 todoread、todowrite |
| explore | subagent | ✓ | 代码库探索和搜索 | 默认权限 | 禁用 todoread、todowrite、edit、write |
| build | primary | ✓ | 主要构建和执行任务 | 默认权限 | 使用所有默认工具 |
| plan | primary | ✓ | 规划和架构设计 | 严格权限控制 | 使用所有默认工具 |

详细权限对比
build (默认权限)
```
{
  edit: "allow",
  bash: { "*": "allow" },
  webfetch: "allow",
  doom_loop: "ask",
  external_directory: "ask"
}
```

plan (严格权限)
```
{
  edit: "deny",  // 禁止编辑文件
  bash: {
    // 仅允许查询和信息收集命令
    "cut*": "allow", "diff*": "allow", "du*": "allow",
    "file *": "allow", "find *": "allow", "git diff*": "allow",
    "git log*": "allow", "git show*": "allow", "git status*": "allow",
    "git branch": "allow", "git branch -v": "allow", "grep*": "allow",
    "head*": "allow", "less*": "allow", "ls*": "allow", "more*": "allow",
    "pwd*": "allow", "rg*": "allow", "sort*": "allow", "stat*": "allow",
    "tail*": "allow", "tree*": "allow", "uniq*": "allow", "wc*": "allow",
    "whereis*": "allow", "which*": "allow",
    // 危险操作需要询问
    "find * -delete*": "ask", "find * -exec*": "ask",
    "find * -fprint*": "ask", "find * -fls*": "ask",
    "find * -fprintf*": "ask", "find * -ok*": "ask",
    "sort --output=*": "ask", "sort -o *": "ask",
    "tree -o *": "ask",
    // 其他命令默认询问
    "*": "ask"
  },
  webfetch: "allow",
  doom_loop: "ask",
  external_directory: "ask"
}
```

## 工具配置特点

1. general代理:
   - 保留大部分工具
   - 禁用任务管理工具（防止递归）
   - 适合复杂多步骤工作流
2. explore代理:
   - 只读工具集
   - 专注于搜索和浏览
   - 防止意外修改代码库
3. build代理:
   - 完整工具集
   - 默认权限宽松
   - 主要执行实现任务
4. plan代理:
   - 完整工具集
   - 严格权限控制
   - 专注于分析和规划

关键设计特点
1. 分层权限系统
- 全局默认权限: 通过 cfg.permission 配置
- 代理特定权限: 每个代理可覆盖权限设置
- 命令级细粒度控制: bash权限支持通配符模式匹配
2. 配置继承机制
- 内置代理为基础: 用户配置在基础上叠加
- 工具继承: 用户配置工具与默认工具合并
- 选项扩展: options 字段支持任意扩展配置
3. 智能代理生成
- 避免冲突: 检查现有代理名称避免重复
- 结构化输出: 生成符合schema的配置对象
- 上下文感知: 基于现有代理生态生成
4. 状态管理
- 惰性初始化: 首次访问时才加载配置
- 单例模式: 通过 Instance.state 保证全局一致
- 配置热更新: 配置变化触发状态重新计算

代码位置参考
- 主入口: packages/opencode/src/agent/agent.ts
- 状态初始化: 第42-214行 (state() 函数)
- 权限合并: 第256-293行 (mergeAgentPermissions 函数)
- 代理获取: 第216-222行 (get() 和 list() 函数)
- 代理生成: 第224-253行 (generate() 函数)

该实现提供了灵活可扩展的代理管理系统，支持从简单的内置代理到复杂的自定义工作流

▣  Plan · deepseek-reasoner · 2m 16s