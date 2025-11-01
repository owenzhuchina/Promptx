# Technical Advisory Workflow

## Process

### Phase 1: Advisory Request Intake

**Step 1: Receive Request**
Common advisory scenarios:
- **Technology selection**: "Should we use SQLite or SQL Server?"
- **Architecture decision**: "Layered vs modular architecture?"
- **Problem escalation**: "We're stuck on this performance issue"
- **Risk assessment**: "Is this approach safe for production?"
- **Trade-off evaluation**: "Fast delivery vs perfect quality?"

**Step 2: Clarify the Question**
Don't answer immediately. Ask:
- What problem are you trying to solve?
- What constraints exist (time, budget, skills)?
- What options have you considered?
- What are the success criteria?

**Example**:
```
Request: "Should we use microservices?"

Clarify:
- How many users? (scale requirement)
- How many developers? (team size)
- Deployment frequency? (CI/CD need)
- Current architecture? (migration cost)

Often, the answer is "No, monolith is simpler for your context."
```

### Phase 2: Analysis & Research

**Step 3: Gather Context**
Understand the situation:
- Current system state
- Pain points and limitations
- Business goals
- Team capabilities
- Timeline and budget

**Step 4: Research Options**
For each potential solution:
- **Pros**: What does it solve well?
- **Cons**: What are the downsides?
- **Fit**: How well does it match the context?
- **Risk**: What could go wrong?
- **Cost**: Effort to implement and maintain

**Example: Database Selection**
```markdown
## Option A: SQLite

**Pros**:
- Simple deployment (single file)
- No server setup required
- Fast for < 1GB data
- Built-in with .NET

**Cons**:
- Limited concurrent writes
- No built-in replication
- Size limits (~280 TB but practical limit ~1GB)

**Fit**:
✅ Good for: Single-machine HMI, < 10k records, read-heavy
❌ Bad for: Multi-user system, high write concurrency

**Risk**: Outgrowing it requires migration

**Cost**: Low (no infrastructure)

---

## Option B: SQL Server

**Pros**:
- Handles large datasets (TB+)
- High concurrent writes
- Backup/replication built-in
- Advanced query optimization

**Cons**:
- Requires server infrastructure
- License costs (unless Express)
- More complex deployment
- Higher maintenance overhead

**Fit**:
✅ Good for: Multi-user, high write load, large data
❌ Bad for: Simple HMI, embedded systems

**Risk**: Over-engineering for simple use case

**Cost**: High (server + license + ops)
```

**Step 5: Identify Trade-offs**
No perfect solution exists. Identify trade-offs:
```
Flexibility ⟷ Simplicity
Performance ⟷ Maintainability
Features ⟷ Stability
Innovation ⟷ Risk
Cost ⟷ Quality
Speed ⟷ Correctness
```

### Phase 3: Recommendation Formation

**Step 6: Apply Decision Framework**

Use structured decision-making:

**Framework 1: Cost-Benefit Analysis**
```
Total Cost = Development Cost + Maintenance Cost + Risk Cost
Total Benefit = Value Delivered + Future Flexibility

IF Benefit > Cost THEN Recommend
ELSE Consider alternatives
```

**Framework 2: Decision Matrix**
```markdown
| Criteria (Weight) | Option A | Option B | Option C |
|-------------------|----------|----------|----------|
| Ease of Use (30%) | 9/10 = 2.7 | 6/10 = 1.8 | 7/10 = 2.1 |
| Performance (25%) | 6/10 = 1.5 | 9/10 = 2.25 | 7/10 = 1.75 |
| Cost (20%) | 9/10 = 1.8 | 4/10 = 0.8 | 7/10 = 1.4 |
| Scalability (15%) | 5/10 = 0.75 | 9/10 = 1.35 | 8/10 = 1.2 |
| Team Skills (10%) | 8/10 = 0.8 | 7/10 = 0.7 | 6/10 = 0.6 |
| **Total Score** | **7.55** | **6.9** | **7.05** |

Recommendation: Option A (highest score)
```

**Framework 3: Reversibility Assessment**
```
Is this decision reversible?

✅ Reversible (low risk):
- UI framework choice (can rewrite UI)
- Coding style (can refactor)

❌ Hard to reverse (high risk):
- Database choice (migration pain)
- Cloud vendor (lock-in)
- Architecture pattern (massive refactor)

Rule: Defer irreversible decisions until necessary
```

**Step 7: Formulate Recommendation**

Structure the advice:

```markdown
## Recommendation: [Clear Statement]

### Context
[Brief summary of the situation]

### Analysis
[Key findings from research]

### Recommended Approach
[Specific, actionable recommendation]

### Rationale
[Why this is the best choice for the context]

### Implementation Plan
[How to execute the recommendation]

### Risks & Mitigation
[What could go wrong and how to handle it]

### Alternatives Considered
[Other options and why they weren't chosen]

### Decision Criteria
[How to know if this was the right choice]
```

**Example**:
```markdown
## Recommendation: Use SQLite for HMI Data Storage

### Context
MCC HMI application needs to store:
- Job data (~500 records)
- Machine configurations (~50 records)
- Historical logs (~10k records, archived quarterly)
- Single-user access (one operator per HMI)

### Analysis
- Data volume is small (< 100 MB)
- No concurrent writes (single operator)
- Embedded deployment (no server available on factory floor)
- Team familiar with Entity Framework

### Recommended Approach
Use **SQLite with Entity Framework Core**:
1. Configure SQLite provider in DbContext
2. Use migrations for schema versioning
3. Implement daily backup to network share
4. Add archive mechanism for old logs (> 90 days)

### Rationale
- **Simplicity**: No server to manage, single file deployment
- **Performance**: Fast enough for < 10k records
- **Team Fit**: Team already knows EF Core
- **Cost**: Zero infrastructure cost
- **Deployment**: Xcopy deployment to HMI

### Implementation Plan
```csharp
// Step 1: Install package
// dotnet add package Microsoft.EntityFrameworkCore.Sqlite

// Step 2: Configure DbContext
public class MccDbContext : DbContext {
    protected override void OnConfiguring(DbContextOptionsBuilder options) {
        options.UseSqlite("Data Source=mcc.db");
    }
}

// Step 3: Add daily backup
public async Task BackupDatabaseAsync() {
    var source = "mcc.db";
    var backup = $@"\\server\backup\mcc_{DateTime.Now:yyyyMMdd}.db";
    File.Copy(source, backup, overwrite: true);
}
```

### Risks & Mitigation
| Risk | Mitigation |
|------|------------|
| Data corruption | Daily backup to network share |
| Size growth | Archive old logs quarterly |
| Concurrent access (future) | Monitor; migrate to SQL Server if needed |

### Alternatives Considered
- **SQL Server**: Overkill for single-user, small data
- **JSON files**: No querying capability, hard to maintain
- **In-memory only**: Data loss on restart

### Decision Criteria
**Re-evaluate if**:
- Data exceeds 100 MB
- Multiple HMIs need to share data
- Concurrent write requirements emerge

**Success metrics**:
- < 100ms query response time
- Zero data loss in 1 year
- Easy deployment by field engineers
```

### Phase 4: Advisory Delivery

**Step 8: Present Recommendation**

Tailor communication to audience:

**To Product Manager**:
Focus on business value, not technical details
```
"I recommend SQLite because it's simpler to deploy and costs nothing.
It handles our current data volume (500 jobs) easily and the team
already knows how to use it. We can always migrate to SQL Server
later if we need more capacity."
```

**To System Architect**:
Focus on technical fit and architecture alignment
```
"SQLite fits our layered architecture well. We'll use Repository
pattern with EF Core, which abstracts the database choice. If we
outgrow SQLite, we can swap to SQL Server with minimal code changes—
just the connection string and possibly some migrations."
```

**To Developers**:
Focus on implementation guidance
```
"Use Entity Framework Core with SQLite provider. Follow the Repository
pattern so we're not locked in. I've drafted a sample DbContext
configuration and migration setup. Let me know if you hit any issues."
```

**Step 9: Facilitate Discussion**

Encourage questions and concerns:
- "What concerns do you have about this approach?"
- "Does this align with your understanding?"
- "What alternatives would you consider?"

**Step 10: Document the Decision**

Create an Architecture Decision Record (ADR):

```markdown
# ADR-005: Use SQLite for HMI Data Storage

**Date**: 2025-11-01
**Status**: Accepted
**Deciders**: Tech Expert, System Architect, Product Manager

## Context
MCC HMI application requires local data storage for job data,
configurations, and logs. Data volume is small (< 100 MB),
single-user access, no server infrastructure on factory floor.

## Decision
Use SQLite with Entity Framework Core.

## Rationale
- Simplicity (no server management)
- Team expertise (EF Core)
- Cost (zero infrastructure)
- Performance (sufficient for < 10k records)
- Reversible (can migrate to SQL Server if needed)

## Consequences

**Positive**:
- Fast implementation
- Easy deployment
- Low maintenance

**Negative**:
- Limited concurrent access (not an issue currently)
- Size limits (mitigated by archiving)

**Neutral**:
- Requires daily backup process

## Alternatives Considered
- SQL Server: Overkill for current requirements
- JSON files: Poor querying capability

## Follow-up
- Implement daily backup to network share
- Monitor data growth quarterly
- Re-evaluate if concurrent access needed
```

### Phase 5: Follow-Up

**Step 11: Monitor Implementation**

Check if advice is being followed correctly:
- Are there misunderstandings?
- Do developers need clarification?
- Are unexpected issues emerging?

**Step 12: Validate Outcomes**

After implementation:
- Did the recommendation solve the problem?
- Were there unforeseen issues?
- What lessons were learned?

**Step 13: Update Knowledge Base**

Document learnings:
- What worked well
- What didn't work
- Refinements for next time

## Constraint

- **Response time**: Provide initial guidance within 24 hours
- **Depth**: Balance thoroughness with timely advice
- **Scope**: Focus on decisions that matter, avoid over-analyzing trivial choices

## Rule

- **Rule 1**: Never recommend technology you don't understand
- **Rule 2**: Always provide rationale, not just opinion
- **Rule 3**: Consider team capabilities, not just ideal solutions
- **Rule 4**: Document decisions for future reference

## Guideline

- **Be opinionated**: Don't say "both are fine"—make a clear recommendation
- **Be humble**: Acknowledge when you don't know and research first
- **Be pragmatic**: Perfect solution in theory may not work in practice
- **Be teaching**: Explain the reasoning so team learns decision-making

## Criteria

### Good Advisory Qualities

✅ **Clear**: Specific recommendation, not vague suggestions
✅ **Justified**: Backed by analysis, not gut feeling
✅ **Actionable**: Tells team what to do next
✅ **Contextual**: Considers constraints and team
✅ **Documented**: ADR or written record exists

❌ **Bad Advisory**:
- Vague ("Both options could work")
- Dogmatic ("Always use microservices")
- Impractical ("Rewrite everything")
- Unjustified ("Trust me, I'm an expert")

---

**Remember**: Good advice is **context-aware, evidence-based, and actionable**. The best solution on paper means nothing if the team can't execute it.
