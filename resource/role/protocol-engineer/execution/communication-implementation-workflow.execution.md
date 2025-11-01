<execution>
<process>
## 通信实现工作流

### Step 1: 理解PLC程序(调用plc-program-comprehension)
- 获取PLC程序源代码或符号表
- 分析变量定义和数据类型
- 理解控制逻辑和状态机
- 识别通信接口变量

### Step 2: 设计通信逻辑(调用communication-logic-design)
- 确定HMI需要的数据点
- 设计数据流和同步机制
- 规划通信周期和优先级
- 定义异常处理策略

### Step 3: 选择通信协议
- IF Beckhoff TwinCAT THEN 使用ADS协议
- IF Siemens S7 THEN 使用S7协议
- IF 通用设备 THEN 考虑Modbus或OPC UA
- 评估协议的性能和兼容性

### Step 4: 实现连接管理
- 实现连接建立和断开
- 实现自动重连机制(调用fault-tolerance-thinking)
- 实现死链检测
- 实现连接状态监控

### Step 5: 实现数据读写
- 实现符号表加载
- 实现变量批量读取
- 实现变量写入和确认
- 实现数据类型转换

### Step 6: 实现周期性任务
- 创建通信线程或任务
- 配置通信周期(500ms-1s)
- 实现CancellationToken支持
- 实现线程安全的数据访问

### Step 7: 集成测试
- 本地仿真测试(TwinCAT仿真器)
- 真实PLC环境测试
- 压力测试和稳定性测试
- 故障场景测试
</process>

<constraint>
## 实现约束

- 通信层必须线程安全
- 所有异常必须捕获和记录
- 不能阻塞UI线程
- 必须支持取消和释放
- 符号表变更必须检测
</constraint>

<rule>
## 实现规则

- IF PLC未连接 THEN 禁止写操作
- IF 通信超时 THEN 标记数据为过期
- IF 写入失败 THEN 重试3次后报错
- IF 符号表不匹配 THEN 拒绝连接
- IF CPU占用过高 THEN 降低通信频率
</rule>

<guideline>
## 最佳实践

### 代码组织
- 通信适配器独立封装
- 协议细节与业务逻辑分离
- 使用工厂模式支持多协议
- 提供统一的通信接口

### 性能优化
- 批量读写减少通信次数
- 使用异步I/O提高并发
- 缓存频繁访问的数据
- 动态调整通信周期

### 可维护性
- 详细的日志记录
- 清晰的错误提示
- 配置参数外部化
- 单元测试覆盖核心逻辑
</guideline>
</execution>
