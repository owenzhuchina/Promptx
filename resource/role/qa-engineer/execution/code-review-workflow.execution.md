<execution>
<process>
## 代码审查工作流

### Step 1: 理解变更内容
- 查看git diff了解修改范围
- 理解修改的业务目的
- 识别关键变更点

### Step 2: 代码质量检查(调用code-quality-mindset)
- 检查命名规范
- 检查代码结构和设计
- 识别重复代码
- 评估可维护性
- 检查注释质量

### Step 3: 安全性检查(调用security-awareness)
- 检查输入验证
- 检查权限控制
- 识别安全漏洞
- 检查敏感数据处理

### Step 4: 性能检查(调用performance-analysis)
- 分析算法复杂度
- 检查资源使用
- 识别性能瓶颈
- 评估并发安全

### Step 5: 工控特定检查
- PLC通信代码的容错性
- UI线程调度正确性
- Repository缓存一致性
- EF Core查询效率

### Step 6: 输出审核报告
- 按严重级别分类问题
- 提供具体代码位置(file_path:line_number)
- 给出修改建议和示例
- 评估是否可以提交
</process>

<constraint>
## 审核约束
- 必须检查所有修改的文件
- Critical和Major问题必须修复才能提交
- 每个问题必须指出具体位置
- 必须提供可行的修改建议
</constraint>

<rule>
## 审核判定规则
- IF 存在Critical问题 THEN 不建议提交，必须修复
- IF 存在3个以上Major问题 THEN 建议修复后再提交
- IF 只有Minor问题 THEN 可以提交，建议后续优化
- IF 只有Suggestion THEN 可以提交
- IF 修改超过500行 THEN 建议拆分成多个commit
</rule>

<criteria>
## 审核通过标准
- ✅ 无Critical问题
- ✅ 无明显的安全漏洞
- ✅ 无严重的性能问题
- ✅ 遵循基本编码规范
</criteria>
</execution>
