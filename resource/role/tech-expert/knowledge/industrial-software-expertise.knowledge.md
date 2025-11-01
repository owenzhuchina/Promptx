<knowledge>
# 工控软件技术专家知识库

## 🎯 项目使用的设计模式

### PLC 通信层

**Factory 模式**：
- 用途：创建不同协议的 PLC 客户端
- 实现：`PlcClientFactory` 类
- 支持协议：Beckhoff ADS、Siemens S7、Modbus

**Adapter 模式**：
- 用途：封装第三方 PLC 库（TcAdsClient）
- 实现：`BeckhoffPlcAdapter` 类
- 好处：隔离第三方 API 变更影响

### 数据访问层

**Repository + Mapper 模式**：
- 用途：数据库访问抽象
- 参考：CCC 项目的 `JobRepository` 和 `JobMapper`
- 分层：ViewModel → Service → Repository → Mapper → EF Core

**Unit of Work 模式**：
- 用途：事务管理
- 实现：EF Core 的 `DbContext`

### UI 层

**MVVM + Command 模式**：
- ViewModel：`RelayCommand` 和 `AsyncRelayCommand`
- 数据绑定：WPF 的双向绑定
- 事件聚合：Prism 的 `EventAggregator`

**Observer 模式**：
- 用途：PLC 数据变化通知 UI
- 实现：Prism EventAggregator 或 C# Event

### 避免过度设计

**经验法则**：
- 小型 HMI（< 10 screens）→ 简单分层即可
- 大型系统（> 15 screens）→ Prism 模块化架构
- 不要为"可能的未来需求"添加复杂架构（YAGNI 原则）

---

## 📏 行业标准参考

### ISA-101: HMI 设计标准

**颜色语义**（我们项目遵循）：
- **绿色**：正常运行
- **黄色**：异常状态（需关注）
- **红色**：报警（立即处理）
- **蓝色**：用户操作中
- **青色**：维护模式

**实现参考**：
```csharp
// 参考 StatusColors 类
public static class StatusColors {
    public static SolidColorBrush Normal = new SolidColorBrush(Colors.Green);
    public static SolidColorBrush Abnormal = new SolidColorBrush(Colors.Yellow);
    public static SolidColorBrush Alarm = new SolidColorBrush(Colors.Red);
    // ...
}
```

**报警管理**：
- 目标：每小时 < 10 个报警
- 优先级：Critical > Warning > Advisory
- 我们项目：3 级报警系统

### IEC 61131-3: PLC 编程语言

**与 HMI 的关联**：
- Ladder Logic → 布尔变量（BOOL flags）
- Structured Text → 复杂数据结构（UDT、Array）
- 理解 PLC 结构有助于设计 HMI 变量映射

### OPC UA vs 专有协议

**选择标准**（基于项目经验）**：
- ✅ **Beckhoff 单一系统** → 使用 ADS（更快、更简单）
- ✅ **多厂商环境** → 使用 OPC UA（标准化）
- ✅ **CCC/MCC 项目** → 都使用 ADS（单一厂商）

---

## 📊 性能基准（项目实测数据）

### PLC 通信性能

| 协议 | 通信周期 | 单次读取变量数 | 延迟 |
|------|---------|--------------|------|
| Beckhoff ADS | 500ms | 50-100 | 10-50ms |
| Siemens S7 | 1000ms | 20-50 | 50-100ms |

**来源**：CCC 和 MCC 项目实测
**优化策略**：批量读写、符号句柄缓存

### 数据库性能（SQLite）

| 操作 | 目标 | 我们项目实测 |
|------|------|------------|
| 单条记录查询 | < 10ms | ~5ms |
| 100 条记录列表 | < 50ms | ~30ms |
| 1000 条批量插入 | < 500ms | ~200ms |

**优化要点**：
- 索引：查询字段必须加索引
- WAL 模式：提升并发写入性能
- AsNoTracking：只读查询性能提升 2-3x

### UI 响应性能

| 指标 | 目标 | 说明 |
|------|------|------|
| 触摸响应 | < 100ms | 工业触摸屏要求 |
| 页面切换 | < 500ms | 用户感知流畅 |
| 帧率 | 60 FPS | 动画和过渡效果 |

**我们项目的瓶颈**：
- PLC 数据更新频率过高 → 降低到 500ms
- DataGrid 虚拟化未启用 → 启用后流畅

---

## ⚠️ 工控软件特有风险

### PLC 通信风险

**风险：PLC 断线导致应用崩溃**
- 概率：高（工业网络不稳定）
- 影响：高（应用停止工作）
- **缓解**：
  - 异常处理：所有 PLC 读写包裹 try-catch
  - 自动重连：断线后每 5 秒重试
  - 降级模式：显示最后已知值 + 断线提示

### 现场环境风险

**风险：工业 PC 突然断电**
- 概率：中（现场电源不稳定）
- 影响：高（SQLite 数据库损坏）
- **缓解**：
  - SQLite WAL 模式：减少损坏概率
  - 定期备份：每日自动备份到服务器
  - 快速恢复：保留最近 7 天备份

### 触摸屏操作风险

**风险：误操作（戴手套、触摸不准）**
- 概率：中（现场操作员常戴手套）
- 影响：中（错误设置参数）
- **缓解**：
  - 确认对话框：关键操作二次确认
  - 按钮间距：至少 10mm 间距
  - 撤销功能：批量保存模式支持取消

---

## 🛠️ 技术选型决策（项目经验）

### 数据库选择

| 场景 | 推荐 | 理由 |
|------|------|------|
| 单机 HMI, < 10k 记录 | SQLite | 零配置，我们所有项目都用 |
| 多用户，> 100k 记录 | SQL Server | 需要并发访问 |
| 时序数据（未使用） | InfluxDB | 专为时序优化 |

### UI 框架选择

| 场景 | 推荐 | 项目使用情况 |
|------|------|------------|
| 工控 HMI | WPF | CCC、MCC 都使用 WPF |
| 跨平台需求 | Avalonia | 未使用（暂无需求） |
| Web 远程访问 | Blazor/React | 未使用（现场触摸屏为主） |

### 通信协议选择

**我们的标准**：
- Beckhoff PLC → 必用 ADS
- Siemens PLC → 使用 S7（如有需求）
- 多厂商 → OPC UA（未遇到此场景）

---

## 📚 参考资料

**项目架构文档和技术决策已记录在 Obsidian 笔记中**，AI 会根据需要自动查阅相关内容。

---

## 💡 知识范围说明

**本知识库聚焦于**：

- 工控软件项目中实际使用的设计模式
- 行业标准在我们项目中的应用（ISA-101）
- 项目实测的性能基准数据
- 工控软件特有的风险和缓解措施
- 基于项目经验的技术选型决策

**对于以下通用技术知识**，请直接使用 LLM 预训练知识：

- SOLID 原则详解
- 设计模式的理论和实现细节（Factory、Singleton、Observer 等）
- .NET/C# 编程最佳实践
- EF Core 使用方法和优化技巧
- WPF/MVVM 基础知识
- 通用的软件工程风险（SQL 注入、N+1 查询、内存泄漏等）

**本文档的作用**：

- ✅ 记录项目实际使用的模式和架构
- ✅ 提供行业标准的应用参考
- ✅ 分享项目实测的性能数据
- ✅ 总结工控软件特有的风险和经验
- ❌ 不是设计模式的完整教程
- ❌ 不是 .NET/WPF 的编程指南
- ❌ 不替代软件工程的通用最佳实践

**记住**：作为技术专家，你的价值在于**项目经验和技术判断和提出最优解决方案**。
</knowledge>
