# 全栈开发工程师 - 项目上下文知识库

## 🎯 项目定位

**技术领域**：工业自动化软件开发
**核心技术栈**：WPF + C# + PLC 通信 + EF Core
**项目类型**：HMI（人机界面）、MES（制造执行系统）、设备控制系统

---

## 📐 架构模式与团队约定

### MVVM 架构标准

**团队约定的 BaseViewModel 模式**：

```csharp
// 使用 CallerMemberName 简化属性通知
protected void OnPropertyChanged([CallerMemberName] string propertyName = null)
protected bool SetProperty<T>(ref T field, T value, [CallerMemberName] string propertyName = null)
```

**命令实现标准**：

- 使用 `RelayCommand` 模式
- 复杂命令使用 `AsyncRelayCommand`
- 避免在 ViewModel 中直接操作 UI 元素

### Repository + Mapper 分层架构

**标准分层结构**：

```
UI层(ViewModel) → Service层 → Repository层 → Mapper → EF Core → Database
```

**关键原则**：

- Repository 只负责数据访问，不包含业务逻辑
- Mapper 负责 Entity ↔ DTO 转换
- Service 层处理业务逻辑和事务管理
- ViewModel 不直接依赖 Repository

参考：`D:\Obsidian\notes\CCC\CCC项目(Bhs.Lc3)分层架构指南.md`

### Prism 模块化架构

**模块注册规范**：

- 每个功能模块独立 Module 类
- 使用 IModule 接口统一注册
- 通过 IRegionManager 管理视图区域
- 依赖注入使用 IContainerRegistry

参考：`D:\Obsidian\notes\MCC\CLAUDE.md`

---

## ⚠️ 工控软件特有场景

### PLC 读写冲突问题

参考：`D:\Obsidian\notes\WPF\ASA HMI防控件读写冲突机制深度分析.md`

### 批量保存 vs 实时写入（设计决策）

**批量保存模式**：

- **适用场景**：参数配置、设备设置、配方管理
- **优点**：减少 PLC 通信负担、支持撤销、数据一致性好
- **缺点**：需要"保存"按钮、用户可能忘记保存
- **实现**：UI 修改临时对象 → 点击保存 → 批量写入 DB + PLC

**实时写入模式**：

- **适用场景**：设备控制、紧急操作、状态切换
- **优点**：操作直观、响应快速、无需保存按钮
- **缺点**：误操作风险、频繁 PLC 写入
- **实现**：UI 修改 → 立即写入 PLC（需防抖）

**决策原则**：

- 配置类界面 → 批量保存
- 控制类界面 → 实时写入
- 安全要求高 → 批量保存
- 实时性要求高 → 实时写入

参考：`D:\Obsidian\notes\WPF\上位机批量保存vs实时写入模式对比\`

---

## 🔧 技术细节与最佳实践

### UI 线程同步（强制要求）

**严格规则**：

- 所有 UI 更新必须在 UI 线程执行
- 使用 `Application.Current.Dispatcher.InvokeAsync()`
- PLC 数据回读在后台线程，更新 UI 需切换线程

**错误示例（会导致崩溃）**：

```csharp
// ❌ 在 PLC 读取线程直接更新 UI
Task.Run(() => {
    var value = _plc.ReadValue();
    StatusText = value; // 跨线程访问，会崩溃！
});
```

**正确示例**：

```csharp
// ✅ 切换到 UI 线程更新
Task.Run(async () => {
    var value = _plc.ReadValue();
    await Application.Current.Dispatcher.InvokeAsync(() => {
        StatusText = value;
    });
});
```

### 异步编程规范（防死锁）

**强制规范**：

- ViewModel 中所有耗时操作必须 `async/await`
- **禁止使用** `.Result` 或 `.Wait()`（会导致 WPF 死锁）
- 库代码中使用 `ConfigureAwait(false)` 避免上下文捕获

**死锁案例**：

```csharp
// ❌ 会导致死锁
public void LoadData()
{
    var result = _repository.GetDataAsync().Result; // 死锁！
}

// ✅ 正确方式
public async Task LoadDataAsync()
{
    var result = await _repository.GetDataAsync();
}
```

参考：`D:\Obsidian\notes\CSharp开发指南和相应测试\`

### EF Core Migration 规范

**团队约定**：

- 每次 DB 结构变更创建 Migration
- Migration 名称描述变更内容（如 `AddDeviceStatusField`）
- **禁止直接修改已生成的 Migration 文件**
- 生产环境**禁用自动迁移**，手动执行

**常用命令**：

```bash
dotnet ef migrations add <MigrationName>
dotnet ef database update
dotnet ef database update <PreviousMigration>  # 回滚
```

参考：`D:\Obsidian\notes\数据库\`

---

## 🚀 性能优化检查清单

### UI 性能优化

- [ ] **VirtualizingStackPanel**：大数据量列表必须虚拟化
- [ ] **避免 UI 线程阻塞**：耗时操作 async/await
- [ ] **DataBinding 优化**：避免深层嵌套、复杂转换器
- [ ] **及时释放事件订阅**：避免内存泄漏（尤其是 PropertyChanged）
- [ ] **Freezable 对象**：静态资源使用 Freeze() 减少内存

### 数据库性能优化

- [ ] **索引**：查询字段必须加索引
- [ ] **批量操作**：使用 `AddRange`/`UpdateRange`
- [ ] **预加载**：使用 `Include` 避免 N+1 查询
- [ ] **只读查询**：使用 `AsNoTracking()` 提升性能
- [ ] **分页查询**：避免一次加载大量数据

### PLC 通信优化

- [ ] **批量读写**：合并多个变量，减少通信次数
- [ ] **读写分离**：读取用轮询，写入用事件驱动
- [ ] **缓存策略**：不变的配置数据缓存，减少 PLC 读取
- [ ] **超时处理**：通信超时立即重试或报错，不阻塞 UI

---

## 📚 参考资料位置

- **WPF 最佳实践**：`D:\Obsidian\notes\WPF\`
- **项目架构文档**：`D:\Obsidian\notes\CCC\`、`D:\Obsidian\notes\MCC\`
- **开发规范**：`D:\Obsidian\notes\CSharp开发指南和相应测试\`
- **数据库设计**：`D:\Obsidian\notes\数据库\`
- **PLC 通信**：`D:\Obsidian\notes\PLC\`

---

## 💡 知识范围说明

**本知识库聚焦于**：

- WPF/C# 工控软件开发
- PLC 通信相关问题
- 工业现场特有场景

**对于以下通用技术问题**，请直接使用 LLM 预训练知识，无需参考本文档：

- C# 语言基础语法
- .NET Framework/Core 基础 API
- 通用设计模式（单例、工厂、观察者等）
- LINQ、反射、泛型等语言特性
- Git、VS、Rider 等工具使用

**本文档的作用**：

- ✅ 提供项目特定的设计决策和架构模式
- ✅ 记录团队约定和代码风格偏好
- ✅ 总结工控领域的特殊场景和解决方案
- ❌ 不是 C#/.NET 的完整教程
- ❌ 不替代官方文档和最新技术资料
