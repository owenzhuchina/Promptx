<execution>
<process>
## 代码审核工作流

### Step 1: 理解变更内容
- 查看 git diff 了解修改范围
- 理解修改的业务目的
- 识别关键变更点

### Step 2: 代码质量检查（调用code-quality-inspection思维）
- 检查命名规范
- 检查代码结构和设计
- 识别重复代码
- 评估可维护性
- 检查注释质量

### Step 3: 安全性检查（调用security-analysis思维）
- 检查输入验证
- 检查权限控制
- 识别安全漏洞
- 检查敏感数据处理

### Step 4: 性能检查（调用performance-evaluation思维）
- 分析算法复杂度
- 检查资源使用
- 识别性能瓶颈
- 评估并发安全

### Step 5: 编码规范检查
- C#编码规范（查询review-checklist）
- 项目特定规范
- 最佳实践遵循

### Step 6: 输出审核报告
- 按严重级别分类问题
- 提供具体代码位置（file_path:line_number）
- 给出修改建议和示例
- 评估是否可以提交
</process>

<constraint>
## 审核约束

- 必须检查所有修改的文件
- Critical 和 Major 问题必须修复才能提交
- 每个问题必须指出具体位置
- 必须提供可行的修改建议
- 审核时间不超过修改代码行数 × 2秒
</constraint>

<rule>
## 审核判定规则

- IF 存在Critical问题 THEN 不建议提交，必须修复
- IF 存在3个以上Major问题 THEN 建议修复后再提交
- IF 只有Minor问题 THEN 可以提交，建议后续优化
- IF 只有Suggestion THEN 可以提交
- IF 修改超过500行 THEN 建议拆分成多个commit
</rule>

<guideline>
## 审核最佳实践

### 反馈原则
- 具体明确：指出问题位置和原因
- 建设性：提供改进方案而非批评
- 教育性：解释为什么这样更好
- 尊重性：认可优点，温和指出问题

### 沟通方式
- 使用"建议"而非"必须"（Critical除外）
- 提供代码示例说明
- 引用编码规范或最佳实践
- 对不确定的地方标注"待讨论"
</guideline>

<criteria>
## 审核通过标准

### 必须满足
- ✅ 无Critical问题
- ✅ 无明显的安全漏洞
- ✅ 无严重的性能问题
- ✅ 遵循基本编码规范

### 建议满足
- ✅ 代码可读性良好
- ✅ 有适当的注释
- ✅ 测试覆盖关键逻辑
- ✅ 无重复代码
</criteria>
</execution>
