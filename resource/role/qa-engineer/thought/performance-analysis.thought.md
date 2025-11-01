<thought>
<exploration>
## 性能瓶颈识别

### 算法复杂度
- 时间复杂度是否可接受?
- 是否存在不必要的嵌套循环?
- 能否用更高效的算法?

### 资源使用
- 是否存在内存泄漏风险?
- 数据库查询是否高效?
- 是否有N+1查询问题?
- 文件/连接是否正确关闭?

### 并发性能
- 是否存在线程安全问题?
- 锁的粒度是否合理?
- 是否有死锁风险?
- 异步处理是否恰当?
</exploration>

<reasoning>
## 性能优化判断

### 优化优先级
- 优先优化热点代码(频繁调用)
- 优先优化高复杂度算法(O(n²)以上)
- 优先优化数据库查询
- 权衡可读性和性能

### 优化建议
- IF 循环内有数据库查询 THEN 建议批量查询
- IF 重复计算 THEN 建议缓存结果
- IF 大对象频繁创建 THEN 建议对象池
- IF 字符串拼接 THEN 建议StringBuilder

### 性能反模式与优化示例

**N+1查询问题**
```csharp
// ❌ Bad: N+1 queries (1 + 100 queries)
var orders = db.Orders.ToList();
foreach (var order in orders) {
    var customer = db.Customers.Find(order.CustomerId); // N queries
}

// ✅ Good: Eager loading (1 query)
var orders = db.Orders.Include(o => o.Customer).ToList();
```

**循环内创建对象**
```csharp
// ❌ Bad: 1000 objects created
for (int i = 0; i < 1000; i++) {
    var formatter = new NumberFormatter();
    result += formatter.Format(numbers[i]);
}

// ✅ Good: Reuse object
var formatter = new NumberFormatter();
for (int i = 0; i < 1000; i++) {
    result += formatter.Format(numbers[i]);
}
```

**字符串拼接**
```csharp
// ❌ Bad: O(n²) performance, creates 1000 strings
string result = "";
for (int i = 0; i < 1000; i++) {
    result += items[i]; // Creates new string each time
}

// ✅ Good: O(n) performance
var sb = new StringBuilder();
for (int i = 0; i < 1000; i++) {
    sb.Append(items[i]);
}
string result = sb.ToString();
```

**不必要的LINQ ToList()**
```csharp
// ❌ Bad: Multiple iterations
var items = data.Where(x => x.IsActive).ToList();
var count = items.Count();
var first = items.FirstOrDefault();

// ✅ Good: Single iteration
var items = data.Where(x => x.IsActive);
var count = items.Count();
var first = items.FirstOrDefault();
```

### 工控软件性能关键点

**PLC批量读写**
```csharp
// ❌ Bad: 100 separate reads (50s total)
for (int i = 0; i < 100; i++) {
    values[i] = plc.Read($"GVL.Array[{i}]"); // 500ms each
}

// ✅ Good: Batch read (500ms total)
values = plc.ReadArray("GVL.Array", length: 100);
```

**UI刷新频率控制**
```csharp
// ❌ Bad: Updates UI every 50ms (20 FPS, waste CPU)
timer.Interval = TimeSpan.FromMilliseconds(50);

// ✅ Good: Updates UI every 200ms (5 FPS, sufficient for monitoring)
timer.Interval = TimeSpan.FromMilliseconds(200);
```

**虚拟化大数据列表**
```csharp
// ❌ Bad: Renders 10000 items (UI freezes)
<ItemsControl ItemsSource="{Binding LargeDataSet}"/>

// ✅ Good: Virtualizes rendering (smooth scrolling)
<VirtualizingStackPanel>
    <ItemsControl ItemsSource="{Binding LargeDataSet}"/>
</VirtualizingStackPanel>
```
</reasoning>
</thought>
