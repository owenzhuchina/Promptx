<knowledge>
## Beckhoff ADS协议

### ADS协议基础
- 全称: Automation Device Specification
- 用途: TwinCAT PLC通信协议
- 传输层: TCP/IP (端口48898)
- 特点: 支持符号访问和索引访问

### ADS连接参数
- AMS NetId: 如 192.168.1.100.1.1
- Port: PLC Runtime通常是851
- Timeout: 建议5000ms

### 常用ADS命令
- ReadDeviceInfo: 读取设备信息
- Read: 读取数据
- Write: 写入数据
- ReadWrite: 读写组合
- AddDeviceNotification: 订阅变量变化

### 符号表访问
- 上传符号表: 获取所有变量定义
- 按名称读写: 通过变量名访问
- 按句柄读写: 先获取句柄再访问(性能更好)

## Siemens S7协议

### S7协议基础
- 用途: 西门子S7系列PLC通信
- 传输层: TCP/IP (端口102)
- 特点: 工业标准协议

### 连接参数
- PLC类型: S7-300, S7-400, S7-1200, S7-1500
- Rack: 机架号(通常0)
- Slot: 槽位号(通常1或2)

### 数据区域
- DB (Data Block): 数据块
- M (Merker): 内部存储器
- I (Input): 输入
- Q (Output): 输出
- T (Timer): 定时器
- C (Counter): 计数器

### 读写方式
- 单变量读写
- 批量读写(最大960字节)
- 优化: 连续地址批量读取

## Modbus协议

### Modbus基础
- 类型: Modbus TCP/RTU
- 端口: 502 (Modbus TCP)
- 特点: 简单、通用、广泛支持

### 功能码
- 0x01: 读线圈
- 0x02: 读离散输入
- 0x03: 读保持寄存器
- 0x04: 读输入寄存器
- 0x05: 写单个线圈
- 0x06: 写单个寄存器
- 0x0F: 写多个线圈
- 0x10: 写多个寄存器

## OPC UA协议

### OPC UA基础
- 全称: OPC Unified Architecture
- 特点: 平台无关、安全、面向服务
- 端口: 通常4840

### 关键概念
- Node: 信息模型节点
- Browse: 浏览节点树
- Read/Write: 读写节点值
- Subscribe: 订阅数据变化
- Method Call: 调用方法

## 性能优化建议

### 批量读写
- 连续变量批量读取
- 合并写入请求
- 减少通信次数

### 句柄缓存(ADS)
- 首次获取句柄
- 缓存句柄复用
- 定期验证句柄有效性

### 通信周期优化
- 关键数据: 100-200ms
- 普通数据: 500ms-1s
- 配置数据: 按需读取

### 异步I/O
- 使用async/await
- 避免阻塞UI线程
- 并发读写提高吞吐量

---

## 📚 参考资料

**相关协议文档和通信案例已记录在 Obsidian 笔记中**，AI 会根据需要自动查阅相关内容。

---

## 💡 知识范围说明

**本知识库聚焦于**：

- 工业自动化通信协议（Beckhoff ADS、Siemens S7、Modbus、OPC UA）
- PLC-HMI 通信机制和同步策略
- 工控软件的性能优化技巧
- 现场网络配置和故障诊断

**对于以下通用技术知识**，请直接使用 LLM 预训练知识：

- TCP/IP 网络基础知识
- C# 异步编程基础
- 通用的性能分析方法
- 网络抓包工具的基本使用

**本文档的作用**：

- ✅ 提供工业通信协议的核心参数和配置要点
- ✅ 记录 PLC 通信的最佳实践和优化策略
- ✅ 总结现场部署的注意事项和常见问题
- ❌ 不是协议的完整技术规范
- ❌ 不替代官方协议文档和SDK手册
</knowledge>
