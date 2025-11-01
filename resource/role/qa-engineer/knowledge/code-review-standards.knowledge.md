<knowledge>
## C#/.NET 编码规范

### 命名规范
- 类名: PascalCase (OrderService)
- 方法名: PascalCase (GetUserById)
- 属性名: PascalCase (UserName)
- 私有字段: _camelCase (_dbContext)
- 参数/局部变量: camelCase (userId)
- 常量: PascalCase (MaxRetryCount)
- 接口: IPascalCase (IRepository)

### WPF/MVVM 规范
- ViewModel后缀: xxxViewModel
- Command命名: xxxCommand (SaveCommand)
- 属性变更通知: 实现INotifyPropertyChanged
- 避免在ViewModel中引用View
- 使用依赖注入而非new实例

### 工控特定规范
- PLC通信必须有异常处理
- UI操作必须在UI线程 (Dispatcher)
- Repository必须使用ConcurrentDictionary缓存
- 周期性任务必须有CancellationToken

## 常见问题检查清单

### 资源管理
- [ ] IDisposable对象是否正确释放?
- [ ] 数据库连接是否使用using?
- [ ] 文件流是否正确关闭?
- [ ] 事件订阅是否有取消订阅?
- [ ] PLC连接是否正确断开?

### 线程安全
- [ ] 共享变量是否有锁保护?
- [ ] UI操作是否在UI线程?
- [ ] async/await是否正确使用?
- [ ] ConcurrentDictionary等是否正确使用?

### Entity Framework
- [ ] 是否避免了N+1查询?
- [ ] 是否使用了AsNoTracking(只读查询)?
- [ ] 批量操作是否使用AddRange?
- [ ] 是否正确使用了导航属性?

## 审核报告模板

```markdown
# 代码审核报告

**审核范围**: [文件列表]
**修改行数**: [新增/删除/修改]

## 📊 审核结果
- 🔴 Critical: [数量]
- 🟠 Major: [数量]
- 🟡 Minor: [数量]
- 🔵 Suggestion: [数量]

**提交建议**: [✅/⚠️/❌]

## 🔴 Critical 问题
### 1. [问题描述]
**位置**: `file_path:line_number`
**问题**: [详细说明]
**建议**: [修改建议]
**示例代码**:
\`\`\`csharp
// 修改前 vs 修改后
\`\`\`

## ✅ 优点
- [值得肯定的地方]

## 📝 总结
[整体评价]
```
</knowledge>
