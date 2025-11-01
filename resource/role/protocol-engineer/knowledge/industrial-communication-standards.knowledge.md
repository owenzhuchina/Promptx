<knowledge>
## PLC变量类型详解

### 基本数据类型
- BOOL: 布尔值 (1位)
- BYTE: 8位无符号整数 (0-255)
- WORD: 16位无符号整数 (0-65535)
- DWORD: 32位无符号整数
- SINT/INT/DINT: 有符号整数 (8/16/32位)
- REAL: 32位浮点数
- LREAL: 64位浮点数
- STRING: 字符串

### 复杂数据类型
- ARRAY: 数组
- STRUCT: 结构体
- ENUM: 枚举
- POINTER: 指针(谨慎使用)

### 变量分类
- Input (I): PLC从硬件读取，HMI只读
- Output (Q): PLC控制硬件，HMI可能写入
- Memory (M): 内部变量，HMI读写皆可
- Global (GVL): 全局变量
- Persistent: 掉电保持变量

## TwinCAT符号表

### 符号表文件
- .tpy文件: XML格式符号表
- 包含: 变量名、类型、地址、注释
- 版本管理: 跟踪符号表变更

### 符号访问方式
- 按名称访问: "MAIN.bStart"
- 按索引组访问: IndexGroup + IndexOffset
- 按句柄访问: 先获取Handle再读写(推荐)

### 符号表解析
- 加载.tpy文件
- 解析XML获取变量定义
- 建立名称到地址的映射
- 缓存常用变量信息

## PLC-HMI通信机制

### 轮询模式
- HMI周期性读取PLC变量
- 周期: 100ms-1s
- 优点: 简单可靠
- 缺点: 可能延迟和浪费带宽

### 事件驱动模式
- PLC变量变化时通知HMI
- 使用ADS Notification机制
- 优点: 实时性好、带宽占用低
- 缺点: 实现复杂

### 混合模式(推荐)
- 关键控制变量: 事件驱动
- 状态监控变量: 轮询
- 配置参数: 按需读取

## 通信与同步最佳实践

### 读写分离
- 避免同时读写同一变量
- 写入后等待PLC确认再读取
- 使用确认标志位

### 版本号机制
- PLC侧维护数据版本号
- HMI检测版本号变化
- 版本号变化时重新读取

### 防写冲突
- HMI写入前锁定变量
- PLC侧校验写入权限
- 冲突时PLC优先

### 确认机制
- 命令变量: bCommand + bCommandAck
- HMI写bCommand=TRUE
- PLC执行后设bCommandAck=TRUE
- HMI检测到Ack后清除Command
- PLC检测到Command=FALSE后清除Ack

## 现场部署注意事项

### 网络配置
- 固定IP地址
- 正确的子网掩码
- 防火墙开放端口
- 网络延迟测试

### PLC连接配置
- 正确的AMS NetId或IP地址
- 正确的端口号
- 超时时间设置(根据现场网络质量)
- 自动重连间隔

### 符号表管理
- 保存PLC符号表文件
- 版本号标识
- 变更时更新HMI端
- 不匹配时报警

### 性能调优
- 根据网络质量调整周期
- 监控CPU和网络占用
- 必要时降低通信频率
- 优化批量读写策略
</knowledge>
