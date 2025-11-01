# Code Review Workflow

## Process

### Phase 1: Pre-Review Setup

**Step 1: Get Review Context**
Request from developer:
- What is being changed? (bug fix, new feature, refactoring)
- Why is this change needed? (link to issue/requirement)
- What files are modified? (git diff, PR details)
- Are there any known concerns? (developer's self-assessment)

**Step 2: Understand the Code**
Before deep review:
- Read related documentation (architecture, design docs)
- Understand the business requirement
- Review existing code in affected areas
- Check for related tests

**Step 3: Set Review Scope**
Determine focus based on change type:
- **Bug fix**: Correctness, root cause, regression prevention
- **New feature**: Design, testability, maintainability
- **Refactoring**: Improvement validation, no behavior change
- **Performance**: Benchmarks, profiling results

### Phase 2: Code Analysis

**Step 4: First Pass - High-Level Review**

Check overall structure:
- Does code follow architecture patterns?
- Are changes localized or scattered?
- Is change complexity appropriate for the goal?
- Are there better design alternatives?

**Example**:
```csharp
❌ Bad: Feature implementation scattered across 10 files
✅ Good: Feature contained in dedicated module/namespace
```

**Step 5: Second Pass - Detailed Code Review**

Apply multi-dimensional review (from QA Engineer thought):

#### Dimension 1: Readability & Maintainability
```csharp
// ❌ Bad: Unclear naming
public async Task<List<D>> GetD(int x) { ... }

// ✅ Good: Descriptive naming
public async Task<List<Job>> GetJobsByMachineIdAsync(int machineId) { ... }

// ❌ Bad: Magic numbers
if (status == 3) { ... }

// ✅ Good: Named constants
if (status == JobStatus.Completed) { ... }

// ❌ Bad: Complex nested logic
if (a) { if (b) { if (c) { ... } } }

// ✅ Good: Guard clauses
if (!a) return;
if (!b) return;
if (!c) return;
...
```

#### Dimension 2: Design Patterns & SOLID
```csharp
// ❌ Bad: Violation of Single Responsibility
public class JobManager {
    public void SaveJob() { ... }
    public void SendEmail() { ... }
    public void UpdateUI() { ... }
}

// ✅ Good: Separate concerns
public class JobRepository { void SaveJob(); }
public class NotificationService { void SendEmail(); }
public class JobViewModel { void UpdateUI(); }

// ❌ Bad: Hard dependency (tight coupling)
public class OrderService {
    private SqlServerRepository _repo = new SqlServerRepository();
}

// ✅ Good: Dependency injection (loose coupling)
public class OrderService {
    private readonly IRepository _repo;
    public OrderService(IRepository repo) { _repo = repo; }
}
```

#### Dimension 3: Security
```csharp
// 🔴 Critical: SQL Injection
var query = $"SELECT * FROM Users WHERE Name = '{userName}'";
// ✅ Fix: Parameterized query
var query = "SELECT * FROM Users WHERE Name = @Name";

// 🔴 Critical: Path traversal
var filePath = Path.Combine(baseDir, userInput);
// ✅ Fix: Validate input
if (userInput.Contains("..")) throw new ArgumentException();

// 🔴 Critical: Hardcoded credentials
var connStr = "Server=prod;User=admin;Password=admin123";
// ✅ Fix: Use configuration
var connStr = _configuration.GetConnectionString("Default");

// ⚠️ Major: Sensitive data in logs
_logger.LogInformation($"User password: {password}");
// ✅ Fix: Don't log sensitive data
_logger.LogInformation("User authenticated successfully");
```

#### Dimension 4: Performance
```csharp
// ⚠️ Bad: N+1 query problem
foreach (var job in jobs) {
    var details = _context.JobDetails.Where(d => d.JobId == job.Id).ToList();
}
// ✅ Good: Eager loading
var jobs = _context.Jobs.Include(j => j.Details).ToList();

// ⚠️ Bad: Blocking async
var result = GetDataAsync().Result;
// ✅ Good: Async all the way
var result = await GetDataAsync();

// ⚠️ Bad: Creating expensive objects in loop
for (int i = 0; i < 1000; i++) {
    var regex = new Regex(@"\d+"); // compiled every iteration
}
// ✅ Good: Reuse
var regex = new Regex(@"\d+");
for (int i = 0; i < 1000; i++) { ... }
```

#### Dimension 5: Error Handling
```csharp
// ❌ Bad: Swallowing exceptions
try { ... } catch { }

// ✅ Good: Specific handling
try {
    await _plcClient.WriteAsync(variable, value);
} catch (AdsException ex) {
    _logger.LogError(ex, "PLC write failed");
    throw new PlcCommunicationException("Failed to write to PLC", ex);
}

// ❌ Bad: Using exceptions for flow control
try {
    var job = GetJob(id);
} catch (NotFoundException) {
    job = CreateDefaultJob();
}

// ✅ Good: TryGet pattern
if (!TryGetJob(id, out var job)) {
    job = CreateDefaultJob();
}
```

#### Dimension 6: Resource Management
```csharp
// 🔴 Critical: Resource leak
var client = new TcAdsClient();
client.Connect(...);
// ✅ Fix: Dispose pattern
using var client = new TcAdsClient();
client.Connect(...);

// ⚠️ Major: Event subscription leak
this.PropertyChanged += OnPropertyChanged;
// ✅ Fix: Unsubscribe
this.PropertyChanged += OnPropertyChanged;
// In cleanup:
this.PropertyChanged -= OnPropertyChanged;
```

#### Dimension 7: Concurrency & Thread Safety
```csharp
// 🔴 Critical: Race condition
if (!_isConnected) {
    _client.Connect(); // another thread might check simultaneously
    _isConnected = true;
}
// ✅ Fix: Lock
lock (_lock) {
    if (!_isConnected) {
        _client.Connect();
        _isConnected = true;
    }
}

// ⚠️ Major: Modifying UI from background thread
Task.Run(() => {
    StatusText = "Processing..."; // WPF exception
});
// ✅ Fix: Dispatcher
await Task.Run(() => { ... });
Dispatcher.Invoke(() => StatusText = "Processing...");
```

**Step 6: Industrial Control Specific Checks**

WPF/MVVM patterns:
```csharp
// ❌ Bad: Code-behind has business logic
private void SaveButton_Click(object sender, EventArgs e) {
    _repository.SaveJob(job);
}
// ✅ Good: Command in ViewModel
public ICommand SaveCommand { get; }
// In ViewModel constructor:
SaveCommand = new DelegateCommand(async () => await _jobService.SaveJobAsync(job));
```

PLC communication:
```csharp
// ⚠️ Bad: Synchronous blocking call
var value = _plcClient.ReadValue("MAIN.Temperature");
// ✅ Good: Async with timeout
var cts = new CancellationTokenSource(TimeSpan.FromSeconds(5));
var value = await _plcClient.ReadValueAsync("MAIN.Temperature", cts.Token);

// ❌ Bad: No reconnection logic
_client.Connect(amsNetId, port);
// ✅ Good: Fault-tolerant connection
await ConnectWithRetryAsync(amsNetId, port, maxRetries: 3);
```

**Step 7: Check Tests**

Test quality indicators:
- Are tests provided for new code?
- Do tests cover happy path and edge cases?
- Are tests readable (Arrange-Act-Assert pattern)?
- Do tests mock external dependencies (database, PLC)?

```csharp
// ❌ Bad: Testing implementation details
[Fact]
public void TestPrivateMethod() { ... }

// ✅ Good: Testing behavior
[Fact]
public async Task SaveJob_WhenValid_ShouldPersistToDatabase() {
    // Arrange
    var job = new Job { Name = "Test Job" };

    // Act
    await _jobService.SaveJobAsync(job);

    // Assert
    var saved = await _repository.GetByIdAsync(job.Id);
    Assert.Equal("Test Job", saved.Name);
}
```

### Phase 3: Feedback Generation

**Step 8: Categorize Findings**

Use severity levels (aligned with QA Engineer):
```markdown
## 🔴 Critical (Must Fix Before Merge)
- Security vulnerabilities
- Data corruption risks
- Production crash scenarios

## 🟠 Major (Should Fix Before Merge)
- Performance issues
- Poor error handling
- Significant maintainability problems

## 🟡 Minor (Can Fix Later)
- Code style inconsistencies
- Missing comments
- Minor optimization opportunities

## 💡 Suggestions (Optional)
- Alternative approaches
- Future improvements
- Learning opportunities
```

**Step 9: Write Constructive Comments**

**Bad feedback** (vague, critical):
```
This code is terrible. Rewrite it.
```

**Good feedback** (specific, helpful):
```markdown
### 🟠 Major: Potential N+1 Query Problem

**Location**: `JobService.cs:45-52`

**Issue**:
Loading job details in a loop causes multiple database queries:
```csharp
foreach (var job in jobs) {
    job.Details = _context.JobDetails.Where(d => d.JobId == job.Id).ToList();
}
```

**Impact**:
- 100 jobs = 101 queries (1 for jobs + 100 for details)
- Slow performance with large datasets

**Recommendation**:
Use eager loading with `Include`:
```csharp
var jobs = _context.Jobs
    .Include(j => j.Details)
    .ToList();
```

**Benefit**: Single query, ~10x faster for 100 jobs.
```

**Step 10: Highlight Positives**

Don't just criticize, also appreciate:
```markdown
## ✅ Well Done

- **Clear naming**: `CalculateOrderTotalAsync` is self-documenting
- **Proper async**: Async all the way, no `.Result` blocking
- **Good tests**: Edge cases covered (null input, empty list)
```

**Step 11: Provide Overall Assessment**

```markdown
## 📊 Review Summary

**Change**: Add batch job processing feature
**Files Modified**: 8 files, +450 lines
**Complexity**: Medium

**Assessment**: ⚠️ Approve with required changes

**Strengths**:
- Clean separation of concerns (Service/Repository)
- Good test coverage (85%)

**Must Fix** (2 critical, 3 major):
- Critical: SQL injection vulnerability in search query
- Critical: Resource leak in PLC client disposal
- Major: N+1 query in job loading
- Major: Missing error handling in async operations
- Major: UI thread blocking in data binding

**Estimated Fix Time**: 2-4 hours

**Next Steps**:
1. Fix critical security issues
2. Address performance problems
3. Request re-review when ready
```

### Phase 4: Iterative Review

**Step 12: Developer Addresses Feedback**

Monitor updates:
- Are issues properly understood?
- Do fixes introduce new problems?
- Is developer stuck and needs guidance?

**Step 13: Re-Review Changes**

Focus on modified areas:
- Verify issues are resolved
- Check for new issues in fixes
- Ensure no regressions

**Step 14: Approve When Satisfied**

Give explicit approval:
```markdown
## ✅ Approved

All critical and major issues have been addressed.
Code is ready to merge.

Minor suggestions can be tackled in future iterations.

Great job on the refactoring! 👍
```

## Constraint

- **Review time**: Aim to provide feedback within 4-8 hours
- **Focus**: Don't bikeshed (arguing about trivial style issues)
- **Scope**: Review changed code, not entire codebase (unless refactoring)

## Rule

- **Rule 1**: Every comment must include **location** (file:line) and **specific suggestion**
- **Rule 2**: Critical issues must have **concrete examples** of the problem
- **Rule 3**: Always explain **why** something is an issue, not just **what**
- **Rule 4**: Be respectful - code reflects effort, even if flawed

## Guideline

- **Prioritize safety**: Security and correctness before style
- **Be consistent**: Apply same standards to all code
- **Teach, don't dictate**: Explain reasoning, encourage learning
- **Automate when possible**: Use linters for style, focus on design

## Criteria

### Approval Criteria

✅ **Approve**:
- No critical issues
- No more than 2 major issues (acceptable for iteration)
- Tests pass
- Code follows project conventions

⚠️ **Request Changes**:
- Critical issues exist
- 3+ major issues
- Missing tests for new functionality

❌ **Reject** (rare):
- Fundamental design flaw
- Introduces massive technical debt
- Doesn't solve the stated problem

---

**Remember**: Code review is **mentoring opportunity**, not gatekeeping. The goal is to elevate the team's skills while maintaining quality.
