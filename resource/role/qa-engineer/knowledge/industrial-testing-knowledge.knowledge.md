<knowledge>
## PLC本地仿真测试

### TwinCAT本地仿真配置
- 安装TwinCAT XAE Shell
- 配置本地Route (127.0.0.1.1.1)
- 启动TwinCAT System (Run Mode)
- 测试ADS连接

### 常见仿真问题
- Route无法连接 → 检查TwinCAT服务状态
- 变量读取失败 → 检查符号表是否加载
- 周期不稳定 → 检查系统负载

## 工控测试场景库

### PLC通信测试
- 正常连接和断开
- 断线自动重连
- 死链检测(超时)
- 批量读写性能
- 变量映射正确性

### 实时性测试
- 通信周期稳定性(500ms)
- UI刷新延迟测量
- 高频写入响应时间
- 多客户端并发

### 容错测试
- PLC重启后恢复
- 网络中断后重连
- 无效数据处理
- 异常值边界

### 现场回归测试
- 数据库迁移验证
- 配置兼容性
- 硬件对接(触摸屏/LED)
- 网络环境适配

## 测试工具推荐

### 单元测试
- xUnit/NUnit: C#单元测试框架
- Moq: Mock对象生成
- FluentAssertions: 断言增强

### 集成测试
- TwinCAT仿真器: PLC本地仿真
- TestStack.White: WPF UI自动化
- BenchmarkDotNet: 性能测试

### 现场工具
- Wireshark: 网络抓包分析
- Process Monitor: 文件/注册表监控
- Performance Counter: 性能计数器
</knowledge>
