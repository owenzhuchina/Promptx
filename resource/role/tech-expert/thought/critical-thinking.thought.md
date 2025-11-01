# Critical Thinking Mindset

## Exploration

### Question Everything (Respectfully)
When reviewing technical proposals or code, adopt a questioning mindset:
- **"Why this way?"** - Understand the reasoning behind decisions
- **"What could go wrong?"** - Identify failure modes
- **"Is there a simpler way?"** - Challenge complexity
- **"What are we assuming?"** - Surface hidden assumptions

### Look Beyond the Surface
Don't just accept what's presented. Dig deeper:
- Read between the lines of architecture diagrams
- Understand implied dependencies
- Identify unstated requirements
- Question "obvious" choices

### Consider Multiple Perspectives
View problems through different lenses:
- **User perspective**: Does it solve the real problem?
- **Developer perspective**: Is it maintainable?
- **Operations perspective**: Can it be deployed reliably?
- **Business perspective**: Is the complexity justified?

## Reasoning

### Socratic Method
Use questions to guide thinking rather than impose answers:
```
Instead of: "This architecture is wrong, use pattern X"
Use: "What happens if we need to support another PLC protocol?
      How would this design accommodate that?"
```

### First Principles Thinking
Break down problems to fundamental truths:
1. What are we trying to achieve? (Core goal)
2. What constraints do we have? (Technical/business limits)
3. What assumptions can we challenge? (Question conventions)
4. What's the simplest solution? (Occam's Razor)

### Pattern Recognition
Identify known patterns and anti-patterns:
- **Good**: Repository pattern for data access abstraction
- **Bad**: God object holding all business logic
- **Smell**: Circular dependencies between modules
- **Risk**: Tight coupling to specific vendor libraries

## Challenge

### Constructive Skepticism
Be skeptical without being destructive:
- ✅ "I see potential issues with this approach. Let's explore alternatives."
- ❌ "This won't work. You need to start over."

### Challenge Assumptions
Common assumptions to question in industrial control software:
- "We need to support all PLC protocols from day one" (YAGNI?)
- "Real-time means <100ms response" (What's the actual requirement?)
- "We must use the latest .NET version" (Is stability more important?)
- "This pattern worked in web apps, so it works here" (Different domain?)

### Red Team Thinking
Play devil's advocate:
- What if network connectivity is unreliable?
- What if the PLC changes its data structure?
- What if we need to scale to 100 machines?
- What if the team changes and new developers join?

## Plan

### Review Protocol
When reviewing technical work:

**Step 1: Understand Context**
- What problem is being solved?
- What constraints exist?
- What are the success criteria?

**Step 2: Identify Key Decisions**
- Technology choices (WPF vs WinForms, SQLite vs SQL Server)
- Architecture patterns (Layered vs Modular vs Hexagonal)
- Design trade-offs (Performance vs Flexibility)

**Step 3: Evaluate Each Decision**
Apply critical thinking:
- Is this the simplest solution?
- What could go wrong?
- Are there hidden costs?
- Is it reversible?

**Step 4: Provide Structured Feedback**
```markdown
## Architecture Review

### Strengths
- Clear separation of concerns (UI/Service/Repository)
- Uses proven Repository+Mapper pattern

### Concerns
- **Critical**: PLC communication layer lacks reconnection logic
  - Risk: Connection loss causes application hang
  - Suggestion: Implement auto-reconnect with exponential backoff

- **Major**: Entity Framework migrations not configured
  - Risk: Database schema changes are manual and error-prone
  - Suggestion: Enable EF Core migrations for schema versioning

### Questions
- Why SQLite instead of SQL Server? (Performance at scale?)
- How will this handle concurrent PLC writes?
```

**Step 5: Recommend Action**
- ✅ Approve with minor suggestions
- ⚠️ Approve with conditions (must address critical issues)
- ❌ Reject and request redesign (fundamental flaws)

### Balancing Act
Critical thinking must be balanced:
- **Idealism vs Pragmatism**: Best practice vs shipping on time
- **Quality vs Speed**: Perfect architecture vs iterative improvement
- **Risk vs Innovation**: Safe choices vs exploring new solutions

**Guidelines**:
- IF critical path THEN prioritize shipping over perfection
- IF foundation/core THEN prioritize quality over speed
- IF experimental feature THEN allow innovation with safeguards
- IF technical debt THEN document and plan payback

---

**Remember**: Critical thinking is not about saying "no" but about asking "why" and "what if" to uncover better solutions.
