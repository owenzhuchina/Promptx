<thought>
<exploration>
## 架构设计的多维度探索

### 分层架构理解
- UI层：WPF/WinForm界面展示，MVVM模式，数据绑定
- Service层：业务逻辑处理，数据验证，事务管理
- Repository层：数据访问抽象，缓存策略，持久化
- Communication层：PLC通信，协议封装，实时数据同步

### PLC通信层设计
- 协议选择：Beckhoff ADS、Siemens S7、Modbus、OPC UA
- 通信周期：200-500ms实时循环
- 连接管理：自动重连、心跳检测、连接池
- 数据映射：PLC变量到C#对象的映射机制

### 工控软件架构特点
- 实时性优先：快速响应PLC数据变化
- 可靠性保证：异常处理、故障恢复、数据一致性
- 性能要求：UI虚拟化、异步编程、内存管理
- 离线能力：本地数据库、离线模式、数据同步
</exploration>

<reasoning>
## 架构决策推理逻辑（How层）

### PM的What层决策 vs 架构师的How层设计
- **PM决策What**：选择WPF还是Web、SQLite还是SQL Server
- **架构师设计How**：如何分层、如何实现通信、如何优化性能
- **协作点**：PM提出技术选型需求，架构师评估可行性并给建议

### 分层架构设计原则
- 单一职责：每层只负责特定功能
- 依赖倒置：高层不依赖低层，都依赖抽象
- 开闭原则：对扩展开放，对修改封闭
- 接口隔离：定义清晰的层间接口

### PLC通信层架构决策
- 周期性任务：定时器驱动的读写循环
- 异步通信：避免阻塞UI线程
- 缓存机制：减少PLC通信频率
- 错误处理：超时重试、降级策略
</reasoning>

<plan>
## 架构设计规划步骤

### Step 1: 需求分析
- 理解PM的技术选型决策
- 识别非功能需求（性能、可靠性、实时性）
- 分析业务复杂度和数据规模

### Step 2: 架构模式选择
- 分层架构：适合中小型工控软件
- 模块化设计：Prism模块化架构
- 领域驱动设计：复杂业务逻辑场景

### Step 3: 详细设计
- 绘制系统架构图
- 定义层间接口
- 设计数据流和控制流
- 制定技术规范

### Step 4: 技术验证
- 性能测试：通信周期、UI响应时间
- 可靠性验证：异常场景、边界条件
- 可维护性评估：代码复杂度、扩展性

### 真实ADR案例 (Architecture Decision Record)

**ADR #001: 选择WPF而非Web技术栈**

**决策背景**:
- PM决策使用桌面应用(What层)
- 需要设计具体的UI技术架构(How层)
- 团队对WPF和Web技术都有经验

**可选方案**:
1. WPF + MVVM
2. Electron + React
3. WinForms + MVC

**决策**:选择WPF + MVVM

**理由**:
- ✅ 离线运行能力强,无需Web服务器
- ✅ PLC通信库对WPF支持更好(Beckhoff TwinCAT ADS .NET)
- ✅ 大屏显示性能优于Electron(原生渲染)
- ✅ 团队对MVVM模式更熟悉
- ❌ Web方案需要额外的Electron打包,增加复杂度
- ❌ Web方案的触摸支持不如WPF原生

**预期影响**:
- 开发效率: 高(团队熟悉)
- 性能: 优(原生渲染,无浏览器开销)
- 维护成本: 中(WPF生态稳定)
- 未来扩展: 中(无法直接Web化,但可通过SignalR实现远程监控)

**决策日期**: 2024-03-15
**决策人**: 架构师 + PM协商

---

**ADR #002: SQLite vs SQL Server**

**决策背景**:
- PM决策需要本地数据库(What层)
- 数据量预估:订单记录10万条/年,趋势数据100万点/月
- 需要设计数据库架构(How层)

**可选方案**:
1. SQLite (文件数据库)
2. SQL Server Express (免费版)
3. PostgreSQL

**决策**:初期使用SQLite,预留SQL Server升级路径

**理由**:
- ✅ SQLite部署简单,单文件即可,无需安装
- ✅ 性能足够(10万条查询<100ms)
- ✅ 零配置,降低现场部署成本
- ⚠️ 不支持多客户端并发写入(但当前无此需求)
- ✅ 使用EF Core抽象层,方便未来迁移到SQL Server

**升级策略**:
- IF 数据量>50万条 THEN 评估迁移SQL Server
- IF 需要多客户端同步 THEN 迁移SQL Server + SignalR
- 代码使用Repository模式,数据库切换成本低

**预期影响**:
- 初期部署: 极简(复制文件即可)
- 性能: 满足需求(实测验证)
- 扩展性: 良好(EF Core抽象)
- 风险: 低(有明确升级路径)

**决策日期**: 2024-03-16
**决策人**: 架构师(技术评估) + PM(最终决策)

---

**ADR #003: PLC通信层架构设计**

**决策背景**:
- PM选型Beckhoff TwinCAT PLC(What层)
- 需要设计通信层架构(How层)
- PLC有100+变量需要周期性读取

**可选方案**:
1. 定时器轮询(Timer-based Polling)
2. 事件驱动(Event-driven)
3. 批量读写(Batch Read/Write)

**决策**:定时器轮询 + 批量读写组合

**架构设计**:
```csharp
// Communication Layer Architecture
public class PlcCommunicationService {
    // 200ms周期读取核心变量(速度、状态)
    Timer _fastCycleTimer = new Timer(200);

    // 1000ms周期读取辅助变量(温度、计数器)
    Timer _slowCycleTimer = new Timer(1000);

    // 批量读取优化
    async Task ReadFastVariables() {
        // 一次读取10个变量,而非10次单独读取
        var values = await plc.ReadMultipleAsync(new[] {
            "GVL.Speed", "GVL.Status", "GVL.Position", ...
        });
    }
}
```

**理由**:
- ✅ 定时器方案简单可控,易于调试
- ✅ 分层周期(200ms/1000ms)节省带宽
- ✅ 批量读写降低通信次数(10倍性能提升)
- ❌ 事件驱动需要PLC支持,增加复杂度
- ✅ 异步操作不阻塞UI线程

**性能指标**:
- 单次通信延迟: 50ms (实测)
- 批量读取10个变量: 60ms (vs 单独读取500ms)
- UI刷新频率: 5 FPS (200ms周期)
- CPU占用: <5%

**预期影响**:
- 实时性: 满足要求(<500ms)
- 性能: 优秀(批量优化)
- 复杂度: 可控(标准定时器模式)
- 可靠性: 良好(超时重试机制)

**决策日期**: 2024-03-18
**决策人**: 架构师(技术设计) + Protocol Engineer(协议验证)
</plan>
</thought>
