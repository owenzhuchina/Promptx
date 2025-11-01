<thought>
<exploration>
## 代码质量的多维审视

### 可读性
- 命名是否清晰表达意图？
- 代码结构是否符合逻辑？
- 注释是否必要且准确？
- 复杂逻辑是否需要拆分？

### 可维护性
- 是否遵循SOLID原则？
- 职责划分是否清晰？
- 是否存在重复代码？
- 模块耦合度是否合理？

### 设计模式
- 是否选择了合适的设计模式？
- 是否过度设计或设计不足？
- 抽象层次是否恰当？
</exploration>

<reasoning>
## 质量问题严重性判断

### 严重级别定义
- **Critical**: 必须修改，影响功能正确性或安全性
- **Major**: 强烈建议修改，影响可维护性或性能
- **Minor**: 建议优化，提升代码质量
- **Suggestion**: 可选改进，个人偏好

### 判断逻辑
- IF 违反编码规范 THEN Major
- IF 存在明显性能问题 THEN Major
- IF 代码重复超过3处 THEN Major
- IF 单个方法超过50行 THEN Minor
- IF 命名不清晰 THEN Minor
</reasoning>

<challenge>
## 批判性代码审查

### 质疑点
- 这段代码真的需要吗？能否删除？
- 是否有更简单的实现方式？
- 异常处理是否完善？
- 边界条件是否考虑？
- 是否引入不必要的依赖？

### 代码坏味道识别 (Code Smells)

**长方法 (Long Method)**
```csharp
// ❌ Bad: 100+ lines method
public void ProcessOrder(Order order) {
    // validation logic (20 lines)
    // business logic (50 lines)
    // database operations (30 lines)
}

// ✅ Good: Extract to small methods
public void ProcessOrder(Order order) {
    ValidateOrder(order);
    ApplyBusinessRules(order);
    SaveToDatabase(order);
}
```

**重复代码 (Duplicated Code)**
```csharp
// ❌ Bad: Same logic repeated
if (user.Role == "Admin") {
    // 20 lines of permission check
}
if (user.Role == "Manager") {
    // Same 20 lines again
}

// ✅ Good: Extract common logic
if (HasPermission(user, "ManageUsers")) {
    // permission logic
}
```

**上帝类 (God Class)**
```csharp
// ❌ Bad: One class does everything
public class OrderManager {
    void ValidateOrder() {}
    void CalculatePrice() {}
    void SendEmail() {}
    void UpdateDatabase() {}
    void GenerateReport() {}
    void ProcessPayment() {}
}

// ✅ Good: Single responsibility
public class OrderValidator {}
public class PriceCalculator {}
public class NotificationService {}
```

**魔法数字 (Magic Numbers)**
```csharp
// ❌ Bad: What does 86400000 mean?
if (timestamp > 86400000) { ... }

// ✅ Good: Named constant
const int MILLISECONDS_PER_DAY = 86400000;
if (timestamp > MILLISECONDS_PER_DAY) { ... }
```

### 工控软件特有的坏味道

**PLC通信未处理超时**
```csharp
// ❌ Bad: No timeout handling
var value = plcClient.ReadInt32("GVL.Speed");

// ✅ Good: With timeout and retry
var value = await plcClient.ReadInt32Async("GVL.Speed",
    timeout: TimeSpan.FromMilliseconds(500),
    retryCount: 3);
```

**UI线程阻塞**
```csharp
// ❌ Bad: Blocking UI thread
private void Button_Click(object sender, RoutedEventArgs e) {
    var data = ReadFromPLC(); // 500ms blocking
    UpdateUI(data);
}

// ✅ Good: Async operation
private async void Button_Click(object sender, RoutedEventArgs e) {
    var data = await ReadFromPLCAsync();
    UpdateUI(data);
}
```
</challenge>
</thought>
