# Skill 2: 代码库分析（DeepWiki风格）

## 适用场景
本模板适用于开源项目分析、代码库架构解读、技术栈研究等场景。
主要分析内容包括：
1. 代码仓库的整体架构与模块划分
2. 核心功能实现逻辑与代码流程
3. 技术选型与设计模式
4. 代码质量与最佳实践

## 核心特征
- **由表及里**：从项目概览→架构设计→核心模块→具体实现
- **重视可视化**：大量使用Flowchart展示代码逻辑、调用关系
- **代码为证**：关键论述需配合代码片段
- **实践导向**：不仅分析"是什么"，更解释"为什么这样设计"

## 必要结构模块

### 1. 项目概览（Grid展示关键信息）

````grid
block_type: grid
grid_column:
 - width_ratio: 50
   content: |
     ```callout
     block_type: callout
     background_color: 5
     border_color: 5
     emoji_id: book
     content: |
       **项目基本信息**
       - **项目名称**：【项目全称】
       - **开发语言**：【主要编程语言+版本】
       - **Star数**：【GitHub Stars】（截至【日期】）[[n]](url)
       - **活跃度**：【最近commit时间+频率】[[n]](url)
       - **许可证**：【开源协议】
     ```
 - width_ratio: 50
   content: |
     ```callout
     block_type: callout
     background_color: 3
     border_color: 3
     emoji_id: dart
     content: |
       **核心特性**
       - 【特性1】：【简要说明】
       - 【特性2】：【简要说明】
       - 【特性3】：【简要说明】
       - **适用场景**：【主要应用领域】
       - **技术亮点**：【独特的技术优势】
     ```
````

### 2. 技术栈与依赖（表格呈现）

| 类别 | 技术/库 | 版本 | 用途说明 | 替代方案 |
|------|---------|------|----------|----------|
| 核心框架 | 【框架名】 | 【版本号】 | 【用途】 | 【可选替代】 |
| 数据库 | 【数据库】 | 【版本号】 | 【用途】 | 【可选替代】 |
| 缓存 | 【缓存方案】 | 【版本号】 | 【用途】 | 【可选替代】 |
| 消息队列 | 【MQ】 | 【版本号】 | 【用途】 | 【可选替代】 |
| ... | ... | ... | ... | ... |

```callout
block_type: callout
background_color: 2
border_color: 2
emoji_id: bulb
content: |
  **技术选型分析**
  
  【分析为什么选择这些技术栈，各自的优势，以及在项目中如何协同工作。2-3段详细分析。】
```

### 3. 架构设计（Mindmap全局视图）

```whiteboard
block_type: whiteboard
diagram_type: 1
mermaid_text: |
  mindmap
    root((项目名称))
      表现层
        Web界面
        API接口
        CLI工具
      业务逻辑层
        核心服务
          服务A
          服务B
        工具模块
          工具X
          工具Y
      数据访问层
        ORM封装
        缓存管理
        数据校验
      基础设施层
        配置管理
        日志系统
        监控告警
```

架构采用【架构模式名称】设计，将系统划分为【层数】个主要层次[[n]](url)。这种分层设计的核心优势在于【说明优势】，同时也带来了【说明权衡取舍】。每一层都有明确的职责边界，上层依赖下层服务，下层对上层无感知，确保了系统的可维护性和可扩展性。

### 4. 目录结构解析（代码块展示）

```
project-root/
├── src/                    # 源代码目录
│   ├── core/              # 核心业务逻辑
│   │   ├── engine.py      # 【核心引擎，负责...】
│   │   ├── processor.py   # 【数据处理器，负责...】
│   │   └── validator.py   # 【数据校验，负责...】
│   ├── api/               # API接口层
│   │   ├── routes.py      # 【路由定义】
│   │   ├── handlers.py    # 【请求处理】
│   │   └── middleware.py  # 【中间件】
│   ├── models/            # 数据模型
│   ├── utils/             # 工具函数
│   └── config/            # 配置文件
├── tests/                 # 测试代码
│   ├── unit/             # 单元测试
│   └── integration/      # 集成测试
├── docs/                  # 文档
├── requirements.txt       # Python依赖
└── README.md             # 项目说明
```

目录结构遵循【某种约定，如MVC、DDD等】的组织原则。核心业务逻辑集中在 `src/core/` 目录，这个设计使得【说明好处】。值得注意的是【指出特殊之处】。

### 5. 核心模块深度分析

针对每个核心模块，使用以下结构：

#### 模块名称

**功能职责**：【1-2句话说明该模块的核心职责】

**关键类/函数**：

```python
class CoreEngine:
    """核心引擎类
    
    负责协调各个处理器，实现主要业务流程。
    采用责任链模式处理请求。
    """
    
    def __init__(self, config: Config):
        self.processors = []
        self.config = config
        self._init_processors()
    
    def process(self, data: InputData) -> OutputData:
        """主处理流程
        
        Args:
            data: 输入数据
            
        Returns:
            处理后的输出数据
        """
        # 【关键逻辑】
        pass
```

**执行流程**（Flowchart）：

```whiteboard
block_type: whiteboard
diagram_type: 3
mermaid_text: |
  flowchart TD
    Start([process方法入口]) --> Validate{数据验证}
    Validate -->|有效| PreProcess[预处理]
    Validate -->|无效| Error[抛出ValidationError]
    PreProcess --> Loop{遍历processors}
    Loop -->|有下一个| Execute[执行processor.run]
    Execute --> Check{检查结果}
    Check -->|成功| Loop
    Check -->|失败| Rollback[回滚操作]
    Rollback --> Error
    Loop -->|处理完成| PostProcess[后处理]
    PostProcess --> Cache[更新缓存]
    Cache --> Return([返回结果])
    Error --> Return
```

上述流程图展示了 `CoreEngine.process()` 方法的完整执行路径。关键设计点包括：
1. **数据验证前置**：在实际处理前进行严格校验，避免无效数据进入系统
2. **责任链模式**：通过遍历processors列表，每个processor处理特定逻辑
3. **错误回滚**：任何环节失败都会触发回滚，保证数据一致性
4. **缓存更新**：处理成功后更新缓存，提升后续请求性能

**设计模式分析**：

该模块采用了【设计模式名称】，这种设计的优势在于【具体分析】。在实际代码中的体现是【结合代码说明】。

### 6. 性能优化分析（Grid对比）

````grid
block_type: grid
grid_column:
 - width_ratio: 50
   content: |
     ```callout
     block_type: callout
     background_color: 1
     border_color: 1
     emoji_id: loud_sound
     content: |
       **优化前**
       
       - **响应时间**：平均800ms
       - **并发能力**：200 QPS
       - **内存占用**：持续增长至500MB
       - **主要瓶颈**：【具体问题】
     ```
 - width_ratio: 50
   content: |
     ```callout
     block_type: callout
     background_color: 4
     border_color: 4
     emoji_id: rocket
     content: |
       **优化后**
       
       - **响应时间**：平均120ms（提升85%）
       - **并发能力**：1500 QPS（提升650%）
       - **内存占用**：稳定在150MB
       - **优化手段**：【具体措施】
     ```
````

### 7. 最佳实践与坑点提醒

```callout
block_type: callout
background_color: 2
border_color: 2
emoji_id: triangular_flag_on_post
content: |
  **使用建议**
  
  ✅ **推荐做法**
  - 【建议1】：【具体说明】
  - 【建议2】：【具体说明】
  
  ⚠️ **常见陷阱**
  - 【陷阱1】：【说明+解决方案】
  - 【陷阱2】：【说明+解决方案】
```

## 写作要点强化

### Flowchart使用原则
- **仅用于代码逻辑分析**：函数执行流程、算法步骤、调用链
- **节点数控制**：单个流程图不超过15个节点
- **清晰标注**：每个分支的条件都要明确标注
- **配合代码**：流程图前后必须有代码片段或文字说明

### 代码片段原则
- **精选关键代码**：只展示最核心的部分，省略次要逻辑
- **添加注释**：为代码添加清晰的中文注释
- **保持完整性**：展示的代码要能独立理解，不要断章取义

### Mindmap vs Flowchart选择
- **Mindmap（思维导图）**：用于展示整体架构、模块关系、知识体系
- **Flowchart（流程图）**：用于展示具体代码执行流程、条件分支、循环逻辑

## 组件使用建议

### 高频使用组件
1. **Flowchart** - 代码执行流程的核心可视化工具
2. **代码块** - 展示关键实现细节
3. **Mindmap** - 展示架构全局视图
4. **Grid+Callout** - 对比优化前后的性能
5. **表格** - 技术栈对比、API文档

### 避免过度使用
- 不要为每个函数都画流程图，只选择核心逻辑
- 代码块不要太长，超过50行考虑精简或分段

## 质量检查清单

写完后检查：
- [ ] 至少有1-2个Mindmap展示整体架构
- [ ] 核心模块都有对应的Flowchart
- [ ] 每个代码块都有充分的注释
- [ ] 设计模式分析到位，说明了"为什么"
- [ ] 性能数据真实可靠
- [ ] 目录结构清晰，每个目录都有说明
- [ ] 避免了单纯堆砌API文档，有深度分析
