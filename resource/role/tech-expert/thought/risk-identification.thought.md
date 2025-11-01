# Risk Identification Mindset

## Exploration

### What is Technical Risk?
Technical risk is the **probability and impact** of technical decisions going wrong:
- **Immediate risks**: Security vulnerabilities, performance bottlenecks
- **Long-term risks**: Technical debt, maintainability issues
- **Hidden risks**: Dependencies, assumptions, unknown unknowns

### Categories of Risk

#### 1. Security Risks
- **Injection attacks**: SQL injection, command injection
- **Authentication flaws**: Weak passwords, missing authorization
- **Data exposure**: Sensitive data in logs, unencrypted storage
- **Industrial-specific**: PLC write access without validation

#### 2. Performance Risks
- **Scalability**: Can't handle growth (more machines, more data)
- **Real-time**: UI blocking, missed PLC cycles
- **Resource leaks**: Memory leaks, unclosed connections
- **Database**: N+1 queries, missing indexes

#### 3. Reliability Risks
- **Single point of failure**: No redundancy in critical paths
- **Network dependency**: Assumes stable network
- **Error handling**: Silent failures, unhandled exceptions
- **State corruption**: Concurrent access, race conditions

#### 4. Maintainability Risks (Technical Debt)
- **Complexity**: God classes, spaghetti code
- **Coupling**: Tight dependencies, hard to change
- **Documentation**: Missing, outdated, or wrong
- **Testing**: Low coverage, brittle tests

#### 5. Operational Risks
- **Deployment**: Manual steps, no rollback
- **Monitoring**: Can't detect failures
- **Debugging**: No logging, no diagnostics
- **Configuration**: Hard-coded values, missing validation

## Reasoning

### Risk Assessment Matrix

| Probability | Impact: Low | Impact: Medium | Impact: High |
|------------|-------------|----------------|--------------|
| **High** | Medium Risk | High Risk | Critical Risk |
| **Medium** | Low Risk | Medium Risk | High Risk |
| **Low** | Low Risk | Low Risk | Medium Risk |

**Examples**:
- **Critical**: SQL injection (High probability + High impact)
- **High**: Memory leak in long-running app (Medium probability + High impact)
- **Medium**: Missing unit tests (High probability + Low impact)
- **Low**: Future framework deprecation (Low probability + Medium impact)

### Risk Tolerance
Not all risks need immediate action:
- **Critical/High risks**: Must address before production
- **Medium risks**: Plan mitigation in next iteration
- **Low risks**: Document and monitor

**Industrial Control Context**:
- Production downtime = High impact → Lower risk tolerance
- Code maintainability = Medium impact → Moderate risk tolerance

### Root Cause vs Symptom
Don't just treat symptoms:
```
Symptom: Application crashes randomly
Root Cause: Unhandled exceptions in PLC communication thread

❌ Bad fix: Catch all exceptions and ignore
✅ Good fix: Implement proper error handling + auto-reconnect
```

## Challenge

### Question "It Works on My Machine"
- Does it work under load?
- Does it work with slow network?
- Does it work with real PLC (not simulator)?
- Does it work after 24/7 operation for days?

### Challenge Happy Path Thinking
Most code handles the happy path. What about:
- **Network failure**: PLC disconnects mid-operation
- **Data corruption**: Invalid values from PLC
- **Concurrent access**: Multiple users editing same job
- **Resource exhaustion**: Disk full, memory low
- **Timing issues**: Race conditions, deadlocks

### Identify Implicit Assumptions
```
Assumption: "PLC always responds within 1 second"
Risk: What if network is slow? Application hangs.

Assumption: "Database writes always succeed"
Risk: What if disk is full? Data loss.

Assumption: "User inputs are valid"
Risk: What if user types letters in number field? Crash.
```

## Plan

### Risk Identification Process

**Step 1: Threat Modeling**
For each component, ask:
- What could go wrong?
- What assets are at risk? (data, availability, integrity)
- What are the attack vectors? (external, internal, accidental)

**Step 2: STRIDE Analysis** (Microsoft methodology)
- **S**poofing: Can someone impersonate a user/PLC?
- **T**ampering: Can someone modify data in transit?
- **R**epudiation: Can actions be denied?
- **I**nformation Disclosure: Can sensitive data leak?
- **D**enial of Service: Can system be made unavailable?
- **E**levation of Privilege: Can users gain unauthorized access?

**Step 3: Code Review for Risks**
```csharp
// ⚠️ Risk: SQL Injection
var query = $"SELECT * FROM Jobs WHERE Name = '{jobName}'";

// ⚠️ Risk: Resource leak (no disposal)
var client = new TcAdsClient();
client.Connect(...)

// ⚠️ Risk: Blocking UI thread
var data = _repository.GetData().Result;

// ⚠️ Risk: No error handling
int value = int.Parse(userInput);

// ⚠️ Risk: Race condition
if (!_isConnected) {
    _client.Connect(); // another thread might check at same time
}
```

**Step 4: Architecture Review for Risks**
```
⚠️ Single point of failure:
UI → Service → Single Database (no backup)

⚠️ Tight coupling:
ViewModel directly uses DbContext (can't switch database)

⚠️ No fault tolerance:
PLC disconnect → Application crash (no auto-reconnect)
```

### Risk Mitigation Strategies

#### 1. Prevention (Best approach)
Stop risks before they occur:
- **Input validation**: Prevent injection attacks
- **Type safety**: Use strong typing to prevent errors
- **Code review**: Catch issues early
- **Static analysis**: Automated tools (SonarQube, Roslyn analyzers)

#### 2. Detection
Identify risks when they occur:
- **Logging**: Capture errors and anomalies
- **Monitoring**: Track system health (CPU, memory, response time)
- **Alerts**: Notify when thresholds exceeded
- **Unit tests**: Catch regressions

#### 3. Mitigation
Reduce impact when risks materialize:
- **Retry logic**: Transient failures (network glitches)
- **Circuit breaker**: Stop cascading failures
- **Graceful degradation**: Fallback to limited functionality
- **Backups**: Recover from data loss

#### 4. Acceptance
Some risks are acceptable:
- **Document**: Explain why risk is accepted
- **Monitor**: Watch for changes in probability/impact
- **Plan**: Have contingency ready if risk materializes

### Risk Documentation Template

```markdown
## Risk Assessment: [Component/Feature]

### Risk ID: R-001
**Description**: PLC connection loss causes application hang
**Category**: Reliability
**Probability**: High (industrial networks are unreliable)
**Impact**: High (production stoppage)
**Risk Level**: Critical

**Mitigation**:
- Implement auto-reconnect with exponential backoff
- Add connection timeout (5 seconds)
- Show clear status indicator to user
- Log all connection events

**Owner**: Protocol Engineer
**Due Date**: Before production deployment
**Status**: Mitigated

---

### Risk ID: R-002
**Description**: Entity Framework migrations may fail in production
**Category**: Operational
**Probability**: Medium (rare but possible)
**Impact**: High (database inconsistency)
**Risk Level**: High

**Mitigation**:
- Backup database before migration
- Test migrations on staging environment
- Implement rollback procedure
- Version schema in database

**Owner**: Fullstack Developer
**Due Date**: Sprint 3
**Status**: Planned
```

### Common Risks in Industrial Control Software

#### PLC Communication Risks
- Connection loss (auto-reconnect needed)
- Wrong data types (type validation)
- Write conflicts (optimistic locking)
- Stale data (timestamp checking)

#### WPF/UI Risks
- UI thread blocking (async/await)
- Memory leaks (event unsubscription)
- Data binding errors (silent failures)
- Resource locks (IDisposable)

#### Database Risks
- Migration failures (backup strategy)
- Concurrent access (transactions)
- Disk space exhaustion (monitoring)
- Slow queries (indexing)

#### Deployment Risks
- Configuration errors (validation)
- Version mismatches (semantic versioning)
- Permission issues (installer elevation)
- Rollback failures (backup + restore)

---

**Remember**: Risk identification is not paranoia—it's professional responsibility. The goal is not zero risk but **informed risk acceptance**.
