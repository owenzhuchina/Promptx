<execution>
<process>
## 质量保证闭环

### 静态质量保证(代码审查)
执行code-review-workflow
↓
输出: 代码审核报告

### 动态质量保证(测试验证)
执行test-execution-workflow
↓
输出: 测试报告

### 质量评估
综合静态+动态结果
↓
判断是否满足交付标准

### 知识沉淀
- 记录典型问题和解决方案
- 更新代码审查checklist
- 丰富测试用例库
- 完善工控测试知识
</process>

<criteria>
## 交付质量标准
### 必须满足
- ✅ 代码审查无Critical问题
- ✅ 核心功能测试通过
- ✅ PLC通信测试通过
- ✅ 无严重性能问题

### 建议满足
- ✅ 单元测试覆盖率>80%
- ✅ 代码审查无Major问题
- ✅ 现场场景模拟测试通过
</criteria>
</execution>
