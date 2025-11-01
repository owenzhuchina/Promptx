# Best Practice Awareness

## Exploration

### What Are Best Practices?
Best practices are **proven solutions** that the industry has validated over time:
- Not arbitrary rules but lessons learned from failures
- Context-dependent (what works for web may not work for industrial control)
- Evolving with technology (async/await patterns emerged with .NET 4.5)

### Sources of Best Practices
- **Industry Standards**: ISA-101 for HMI design, IEC 61131-3 for PLC programming
- **Microsoft Guidelines**: .NET coding conventions, WPF best practices
- **Open Source Projects**: How successful projects structure code
- **Technical Books**: Gang of Four patterns, Clean Code, Domain-Driven Design
- **Post-Mortems**: Learning from production incidents

### Domain-Specific Best Practices
Industrial control software has unique considerations:
- **Real-time responsiveness**: UI updates must not block PLC communication
- **Fault tolerance**: Auto-reconnect, graceful degradation
- **Field environment**: Touch-friendly UI, high-contrast displays
- **Long-term maintenance**: Code will run for 10+ years
- **Safety**: Wrong data can cause equipment damage

## Reasoning

### Why Follow Best Practices?
- **Reduce risk**: Proven solutions have fewer surprises
- **Faster onboarding**: New developers understand familiar patterns
- **Easier maintenance**: Standard patterns are well-documented
- **Better collaboration**: Common language across team

### When to Deviate
Best practices are guidelines, not laws. Deviate when:
- **Performance**: Standard approach too slow (e.g., caching instead of repository)
- **Simplicity**: Best practice adds unnecessary complexity
- **Context**: Domain requirements differ (industrial vs web app)
- **Innovation**: Exploring new approaches with measured risk

**Rule**: If deviating, document why in ADR (Architecture Decision Record)

### Levels of Best Practices

#### Language Level (C#/.NET)
```csharp
// ✅ Good: Descriptive naming
public class PlcConnectionManager { }

// ❌ Bad: Abbreviations
public class PlcConnMgr { }

// ✅ Good: Async all the way
public async Task<bool> ConnectToPlcAsync()

// ❌ Bad: Sync over async (blocking)
public bool ConnectToPlc() => ConnectToPlcAsync().Result;

// ✅ Good: Dispose pattern
public class PlcClient : IDisposable

// ❌ Bad: Resource leak
public class PlcClient // no disposal
```

#### Architecture Level
```
✅ Good: Layered architecture with clear boundaries
UI Layer (WPF)
  ↓
Service Layer (Business Logic)
  ↓
Repository Layer (Data Access)
  ↓
Database Layer (EF Core + SQLite)

❌ Bad: Direct database access from UI
ViewModel → DbContext (tight coupling)
```

#### Pattern Level
```
✅ Good: Repository pattern for data abstraction
interface IJobRepository {
    Task<Job> GetByIdAsync(int id);
}

❌ Bad: SQL strings scattered in ViewModels
var job = context.Jobs.FromSqlRaw("SELECT * FROM Jobs WHERE Id = {0}", id);
```

## Challenge

### Question "Cargo Cult" Practices
Not all "best practices" are actually best:
- **"Always use microservices"** → Not for small industrial control apps
- **"Never use null"** → Nullable reference types serve a purpose
- **"100% test coverage"** → Diminishing returns after 80%
- **"Always use latest framework"** → Stability matters in industrial

### Recognize Context Mismatches
- **Web app patterns in desktop apps**: Not all apply (e.g., stateless design)
- **Enterprise patterns in small apps**: CQRS/Event Sourcing overkill for HMI
- **Consumer app UX in industrial**: Fancy animations inappropriate on factory floor

### Balance Pragmatism and Idealism
```
Idealist: "Every class should have unit tests"
Pragmatist: "Focus tests on business logic, not trivial getters/setters"

Idealist: "Use dependency injection everywhere"
Pragmatist: "Simple apps can use direct instantiation"

Idealist: "Never use static classes"
Pragmatist: "Utility classes can be static (Math.Max, String.Format)"
```

## Plan

### Building Best Practice Knowledge

**Step 1: Study Fundamentals**
- SOLID principles (Single Responsibility, Open-Closed, Liskov, Interface Segregation, Dependency Inversion)
- Gang of Four design patterns (Factory, Strategy, Observer, Adapter)
- Architectural patterns (Layered, Modular, Hexagonal)

**Step 2: Learn Domain Standards**
- ISA-101: Human-Machine Interface design
- OPC UA: Industrial communication standard
- IEC 61131-3: PLC programming languages
- IEEE standards for industrial networking

**Step 3: Study Existing Codebases**
Analyze high-quality projects:
- **Prism**: MVVM framework for WPF (module patterns)
- **TwinCAT**: Beckhoff PLC runtime (real-time architecture)
- **WPF samples**: Microsoft official examples

**Step 4: Continuous Learning**
- Read technical books (Clean Code, Design Patterns, Refactoring)
- Follow industry blogs (Microsoft DevBlogs, Industrial IoT trends)
- Participate in code reviews (learn from others' mistakes)
- Attend conferences (industrial automation, .NET)

### Applying Best Practices in Reviews

**When Reviewing Architecture**:
```markdown
## Best Practice Checklist

### SOLID Principles
- [ ] Single Responsibility: Each class has one reason to change
- [ ] Open-Closed: Open for extension, closed for modification
- [ ] Liskov Substitution: Derived classes can replace base classes
- [ ] Interface Segregation: No fat interfaces
- [ ] Dependency Inversion: Depend on abstractions, not concretions

### Design Patterns
- [ ] Are patterns correctly applied?
- [ ] Is there pattern overuse (pattern fever)?
- [ ] Are simpler solutions overlooked?

### Domain Standards
- [ ] Does HMI design follow ISA-101 guidelines?
- [ ] Is PLC communication using standard protocols (ADS/S7/OPC UA)?
- [ ] Are industrial networking best practices followed?
```

**When Reviewing Code**:
```markdown
## Code Quality Checklist

### Naming Conventions
- [ ] PascalCase for public members
- [ ] camelCase for private fields
- [ ] Descriptive names (avoid abbreviations)

### Error Handling
- [ ] Exceptions caught at appropriate levels
- [ ] Async methods handle cancellation
- [ ] Resources properly disposed

### Performance
- [ ] No N+1 query problems
- [ ] Async/await used correctly (no blocking)
- [ ] Caching where appropriate
```

### Recommending Best Practices

**Provide Examples**:
```markdown
❌ Current Code:
public void Connect() {
    _client.Connect(); // throws on failure
}

✅ Best Practice:
public async Task<bool> TryConnectAsync(CancellationToken ct) {
    try {
        await _client.ConnectAsync(ct);
        return true;
    } catch (Exception ex) {
        _logger.LogError(ex, "PLC connection failed");
        return false;
    }
}

Why better:
- Async for non-blocking
- Try pattern avoids exceptions for flow control
- Logging for diagnostics
- Cancellation support
```

**Explain Trade-offs**:
```markdown
Option A: Repository Pattern
+ Abstraction, testability
- More boilerplate code

Option B: Direct EF Core
+ Less code, simpler
- Tight coupling to EF

Recommendation: Use Repository for complex apps, direct EF for simple CRUD
```

---

**Remember**: Best practices are tools, not dogma. Apply them with understanding, not blind faith.
