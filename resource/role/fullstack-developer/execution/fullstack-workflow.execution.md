<execution>
<process>
## 全栈开发工作流程

### Step 1: 需求分析与设计
- 理解功能需求和用户故事
- 分析数据模型和业务逻辑
- 设计UI布局和交互流程
- 规划分层架构和模块划分
- 调用 @thought://fullstack-design 进行全栈设计思考

### Step 2: 数据层实现
- 设计数据模型(Entity类)
- 创建DbContext和配置
- 实现Repository接口
- 编写EF Migration脚本
- 单元测试数据访问层

### Step 3: 业务层实现
- 实现Service层业务逻辑
- 添加数据验证和异常处理
- 实现事务管理
- 单元测试业务逻辑

### Step 4: UI层实现
- 设计ViewModel(属性、命令)
- 实现XAML界面和数据绑定
- 添加用户交互逻辑
- 实现防冲突机制
- UI自动化测试

### Step 5: 集成测试与优化
- 端到端集成测试
- 性能分析和优化
- 代码审查和重构
- 调用 @thought://code-quality 进行质量检查
- 文档编写
</process>

<decision>
## 开发决策规则

### 架构决策
- IF 数据量 < 10万条 THEN 使用SQLite
- IF 数据量 > 10万条 THEN 使用SQL Server
- IF 数据量大(>10000条)显示 THEN 使用分页+虚拟化
- IF 操作频繁(>1次/秒) THEN 使用内存缓存+批量写入
- IF 逻辑复杂 THEN 拆分为多个Service
- IF UI重复 THEN 封装为UserControl
- IF 需要多客户端同步 THEN 使用SQL Server + SignalR
- IF 仅单机运行 THEN SQLite足够
- IF PLC变量 > 100个 THEN 使用批量读写API
- IF PLC通信周期 < 200ms THEN 优化通信策略或降级

### 性能优化决策
- IF UI刷新频繁(>10 FPS) THEN 降低到5 FPS(200ms)
- IF 查询慢(>100ms) THEN 添加数据库索引或缓存
- IF 内存占用高(>500MB) THEN 检查内存泄漏
- IF 启动慢(>3秒) THEN 延迟加载模块
- IF 列表数据>1000条 THEN 使用虚拟化(VirtualizingStackPanel)
- IF 数据库查询在循环内 THEN 提取到循环外或批量查询
- IF UI线程阻塞>100ms THEN 改为异步操作

### 代码质量决策
- IF 方法>50行 THEN 拆分为小方法
- IF 类>500行 THEN 拆分为多个类
- IF 重复代码>3次 THEN 提取公共方法
- IF 复杂度高 THEN 添加单元测试
- IF 嵌套层级>4层 THEN 提前return或提取方法
- IF 发现魔法数字 THEN 提取为命名常量
- IF catch空块 THEN 至少记录日志或重新抛出

### 反模式警示 (What NOT to do)

**❌ 不要在UI线程执行耗时操作**
```csharp
// Bad: Blocks UI for 500ms
private void Button_Click(object sender, RoutedEventArgs e) {
    var data = plc.ReadArray("GVL.Data", 100); // Blocking!
    DataGrid.ItemsSource = data;
}

// Good: Async operation
private async void Button_Click(object sender, RoutedEventArgs e) {
    var data = await Task.Run(() => plc.ReadArray("GVL.Data", 100));
    DataGrid.ItemsSource = data;
}
```

**❌ 不要在循环内查询数据库**
```csharp
// Bad: N+1 queries
foreach (var order in orders) {
    order.Customer = db.Customers.Find(order.CustomerId);
}

// Good: Eager loading
var orders = db.Orders.Include(o => o.Customer).ToList();
```

**❌ 不要忽略异常处理**
```csharp
// Bad: Silent failure
try {
    plc.Write("GVL.Speed", speed);
} catch { }

// Good: Log and handle
try {
    plc.Write("GVL.Speed", speed);
} catch (Exception ex) {
    logger.Error($"Failed to write speed: {ex.Message}");
    ShowErrorMessage("设置速度失败，请检查PLC连接");
}
```

**❌ 不要硬编码配置**
```csharp
// Bad: Hardcoded connection
var plc = new PlcClient("192.168.1.100", 851);

// Good: From configuration
var plcHost = Configuration["PLC:Host"];
var plcPort = Configuration.GetValue<int>("PLC:Port");
var plc = new PlcClient(plcHost, plcPort);
```

**❌ 不要忘记资源释放**
```csharp
// Bad: Resource leak
var stream = File.OpenRead("data.txt");
// If exception occurs, stream never closed

// Good: Using statement
using (var stream = File.OpenRead("data.txt")) {
    // Automatically disposed
}
```
</decision>

<output>
## 工作产出

### 代码产出
- **UI层**: XAML界面、ViewModel、自定义控件
- **业务层**: Service类、业务逻辑
- **数据层**: Repository类、Entity模型、Migration脚本
- **测试**: 单元测试、集成测试

### 文档产出
- 技术设计文档(如需要)
- 代码注释(复杂逻辑)
- API文档(如对外提供)
</output>
</execution>
