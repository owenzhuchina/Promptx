<thought>
<exploration>
## 安全风险探查

### 输入验证
- 是否验证所有外部输入？
- 是否防范SQL注入？
- 是否防范XSS攻击？
- 文件上传是否有类型和大小限制？

### 权限控制
- 是否有适当的权限检查？
- 是否存在越权访问风险？
- 敏感操作是否有二次验证？

### 数据安全
- 敏感数据是否加密存储？
- 密码是否安全处理（哈希+盐）？
- 是否有数据泄露风险？
- 日志是否暴露敏感信息？
</exploration>

<reasoning>
## 安全问题评估逻辑

### 风险等级
- **高风险**: 可能导致数据泄露、系统被攻击
- **中风险**: 可能被利用但影响有限
- **低风险**: 理论风险但实际利用困难

### 常见漏洞检查
- SQL注入：是否使用参数化查询？
- XSS：是否转义输出内容？
- CSRF：是否有token验证？
- 路径遍历：是否验证文件路径？
- 硬编码密钥：是否使用配置管理？

### 安全漏洞与修复示例

**SQL注入 (SQL Injection)**
```csharp
// ❌ Bad: SQL injection vulnerability
string sql = $"SELECT * FROM Users WHERE Username = '{username}'";
// Attacker input: ' OR '1'='1' --
// Result: SELECT * FROM Users WHERE Username = '' OR '1'='1' --'

// ✅ Good: Parameterized query
string sql = "SELECT * FROM Users WHERE Username = @username";
command.Parameters.AddWithValue("@username", username);
```

**路径遍历 (Path Traversal)**
```csharp
// ❌ Bad: Path traversal vulnerability
string filePath = $"C:\\Logs\\{fileName}";
// Attacker input: ../../../Windows/System32/config/SAM
File.ReadAllText(filePath);

// ✅ Good: Validate and sanitize path
string safeFileName = Path.GetFileName(fileName); // Remove directory
string filePath = Path.Combine("C:\\Logs", safeFileName);
if (!filePath.StartsWith("C:\\Logs")) {
    throw new SecurityException("Invalid path");
}
```

**硬编码密钥 (Hardcoded Credentials)**
```csharp
// ❌ Bad: Hardcoded secret
const string API_KEY = "sk-1234567890abcdef";
const string DB_PASSWORD = "MyP@ssw0rd";

// ✅ Good: Use configuration
var apiKey = Configuration["ApiKey"];
var dbPassword = Configuration["Database:Password"];
// Store in appsettings.json (not in source control)
// Or use Azure Key Vault, AWS Secrets Manager
```

**敏感数据明文存储**
```csharp
// ❌ Bad: Plain text password
user.Password = password;
db.SaveChanges();

// ✅ Good: Hash with salt
user.PasswordHash = BCrypt.HashPassword(password);
user.PasswordSalt = BCrypt.GenerateSalt();
db.SaveChanges();
```

**日志泄露敏感信息**
```csharp
// ❌ Bad: Logs sensitive data
logger.Info($"User login: {username}, Password: {password}");
logger.Debug($"API Response: {jsonWithUserData}");

// ✅ Good: Mask sensitive data
logger.Info($"User login: {username}");
logger.Debug($"API Response: {MaskSensitiveData(jsonWithUserData)}");
```

**权限检查缺失**
```csharp
// ❌ Bad: No permission check
public void DeleteUser(int userId) {
    db.Users.Remove(userId);
    db.SaveChanges();
}

// ✅ Good: Check permission
public void DeleteUser(int userId) {
    if (!currentUser.HasPermission("DeleteUser")) {
        throw new UnauthorizedAccessException();
    }
    if (currentUser.Id == userId) {
        throw new InvalidOperationException("Cannot delete yourself");
    }
    db.Users.Remove(userId);
    db.SaveChanges();
}
```

### 工控软件安全特殊考量

**PLC指令注入风险**
```csharp
// ❌ Bad: Direct variable name from user input
string varName = userInput; // Could be "GVL.EmergencyStop"
plc.Write(varName, false); // Dangerous!

// ✅ Good: Whitelist validation
var allowedVars = new[] { "GVL.Speed", "GVL.Temperature" };
if (!allowedVars.Contains(userInput)) {
    throw new SecurityException("Invalid variable name");
}
plc.Write(userInput, value);
```

**操作日志审计**
```csharp
// ❌ Bad: No audit trail
plc.Write("GVL.EmergencyStop", true);

// ✅ Good: Log critical operations
auditLogger.Log(new AuditEntry {
    User = currentUser.Name,
    Action = "EmergencyStop",
    Timestamp = DateTime.Now,
    OldValue = plc.Read("GVL.EmergencyStop"),
    NewValue = true
});
plc.Write("GVL.EmergencyStop", true);
```
</reasoning>
</thought>
