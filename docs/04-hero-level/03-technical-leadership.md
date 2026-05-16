# 03. Technical Leadership

## 🎯 Mục tiêu học tập
- Phát triển kỹ năng lãnh đạo kỹ thuật (Technical Leadership)
- Học cách mentor và phát triển team members
- Master kỹ năng code review hiệu quả
- Ra quyết định kỹ thuật đúng đắn (Technical Decision Making)
- Quản lý technical debt và chất lượng codebase

---

## 1. Vai trò của Technical Leader

### 1.1. Individual Contributor (IC) vs Tech Lead

| Aspect | Senior IC | Tech Lead |
|--------|-----------|-----------|
| **Focus** | Code quality, individual output | Team output, system architecture |
| **Responsibility** | Own tasks/features | Own project/product success |
| **Time Allocation** | 80-90% coding | 40-60% coding, rest on leadership |
| **Success Metric** | Features delivered, bugs fixed | Team velocity, system reliability |
| **Communication** | With PM, designers | With stakeholders, management, team |

### 1.2. Responsibilities của Tech Lead

1. **Technical Direction**: Define architecture, technology choices.
2. **Quality Assurance**: Code reviews, testing standards, best practices.
3. **Team Development**: Mentoring, skill development, career growth.
4. **Delivery**: Ensure timely, high-quality releases.
5. **Communication**: Bridge between technical team and business stakeholders.
6. **Risk Management**: Identify and mitigate technical risks early.

---

## 2. Effective Code Review

### 2.1. Tại sao Code Review quan trọng?
- **Knowledge Sharing**: Team members learn from each other.
- **Bug Detection**: Catch issues before production.
- **Code Quality**: Maintain consistency and best practices.
- **Bus Factor**: Multiple people understand the codebase.

### 2.2. Code Review Checklist

#### **Functionality**
- [ ] Code does what it's supposed to do.
- [ ] Edge cases handled (null, empty, max values).
- [ ] Error handling appropriate.
- [ ] No hardcoded values (use config/env variables).

#### **Design & Architecture**
- [ ] Follows existing patterns and conventions.
- [ ] Proper separation of concerns.
- [ ] No premature optimization or over-engineering.
- [ ] Database queries optimized (indexes, N+1).

#### **Readability**
- [ ] Clear, descriptive naming (variables, functions, classes).
- [ ] Functions are small and do one thing.
- [ ] Comments explain "why", not "what".
- [ ] Code is self-documenting where possible.

#### **Testing**
- [ ] Unit tests cover happy path and edge cases.
- [ ] Integration tests for critical flows.
- [ ] Tests are deterministic and fast.
- [ ] Test names describe the scenario.

#### **Security**
- [ ] Input validation and sanitization.
- [ ] No SQL injection vulnerabilities.
- [ ] Authentication/authorization checks in place.
- [ ] Sensitive data not logged.

### 2.3. Best Practices cho Code Review

#### **Cho Reviewer**
```markdown
✅ DO:
- Review within 24 hours (unblock teammates).
- Start with positive feedback.
- Ask questions instead of giving orders ("What if we...?" vs "Change this").
- Focus on important issues first (logic, security, performance).
- Use suggestions feature (GitHub/GitLab) cho minor fixes.
- Approve với comments cho non-blocking issues.

❌ DON'T:
- Nitpick on formatting (use linter/auto-formatter).
- Require changes that are purely preference-based.
- Review when tired or frustrated.
- Leave vague comments ("This is wrong" - explain why).
```

#### **Cho Author**
```markdown
✅ DO:
- Keep PRs small (< 400 lines ideally).
- Write clear description with context and testing steps.
- Self-review before requesting review.
- Respond to all comments (even if just "acknowledged").
- Be open to feedback, don't take it personally.

❌ DON'T:
- Submit huge PRs (hard to review thoroughly).
- Get defensive about feedback.
- Argue without data/reasoning.
- Merge without addressing blocking comments.
```

### 2.4. Ví dụ Code Review Comments

❌ **BAD Comment**:
> "This is inefficient. Change it."

✅ **GOOD Comment**:
> "I notice this loop is O(n²) because we're searching the list repeatedly. 
> Consider using a Set/Set for O(1) lookups, which would bring overall complexity to O(n).
> Example: `const uniqueSet = new Set(items)`"

❌ **BAD Comment**:
> "Why did you do it this way?"

✅ **GOOD Comment**:
> "Curious about the choice to use polling here instead of WebSocket. 
> Was there a specific constraint? Just want to make sure we're not missing 
> an opportunity for real-time updates if that's needed."

---

## 3. Mentoring & Team Development

### 3.1. Levels of Mentorship

1. **Teaching**: Share knowledge, explain concepts.
2. **Coaching**: Ask guiding questions, help them find answers.
3. **Sponsoring**: Advocate for their growth, create opportunities.
4. **Empowering**: Step back, let them lead and make decisions.

### 3.2. Growth Framework cho Engineers

```text
Junior Engineer:
- Needs clear tasks and guidance.
- Focus: Learning fundamentals, asking questions.
- Support: Pair programming, detailed code reviews.

Mid-level Engineer:
- Can handle features independently.
- Focus: System design, best practices.
- Support: Architecture discussions, mentor juniors.

Senior Engineer:
- Owns complex systems/projects.
- Focus: Technical leadership, cross-team collaboration.
- Support: Strategic decisions, mentoring others.

Staff/Principal Engineer:
- Sets technical direction across org.
- Focus: Long-term vision, solving org-wide challenges.
- Support: Executive alignment, industry trends.
```

### 3.3. Effective 1-on-1 Meetings

**Structure (30-45 mins)**:
1. **Personal Check-in** (5 mins): How are you doing? Work-life balance?
2. **Wins & Challenges** (10 mins): What went well? What's blocking you?
3. **Growth Discussion** (10 mins): Skills to develop, career goals.
4. **Feedback Exchange** (10 mins): Give and receive feedback.
5. **Action Items** (5 mins): Summarize next steps.

**Tips**:
- Consistency is key (weekly/bi-weekly, same time).
- Let the mentee drive the agenda.
- Take notes and follow up on action items.
- Create psychological safety (no judgment zone).

### 3.4. Delegating Effectively

**Delegation Matrix**:
```text
┌─────────────────┬──────────────────┬─────────────────────┐
│ Task Type       │ Delegate To      │ Level of Oversight  │
├─────────────────┼──────────────────┼─────────────────────┤
│ Critical/Risky  │ Senior engineers │ Close collaboration │
│ Growth Opportunity │ Stretch assignee │ Regular check-ins   │
│ Routine         │ Junior engineers │ Periodic review     │
│ High Visibility │ Yourself or senior│ Direct involvement  │
└─────────────────┴──────────────────┴─────────────────────┘
```

**Delegation Process**:
1. Explain the **what** and **why**, not just the **how**.
2. Define success criteria clearly.
3. Agree on check-in cadence.
4. Provide resources and support.
5. Let them make mistakes (within safe bounds).
6. Debrief afterwards (lessons learned).

---

## 4. Technical Decision Making

### 4.1. Decision Framework

**RAPID Framework**:
- **R**ecommend: Who proposes the solution?
- **A**gree: Who must approve (veto power)?
- **P**erform: Who executes the decision?
- **I**nput: Who provides input (consulted)?
- **D**ecide: Who makes the final call?

### 4.2. When to Make Decisions

| Decision Type | Speed | Approach |
|---------------|-------|----------|
| **Reversible** (two-way door) | Fast | Decide quickly, iterate based on feedback |
| **Irreversible** (one-way door) | Slow | Gather data, consult experts, deliberate |
| **High Impact** | Slow | Involve stakeholders, document rationale |
| **Low Impact** | Fast | Delegate to team, don't overthink |

### 4.3. Architecture Decision Records (ADR)

Template cho ADR:
```markdown
# ADR-001: Choose PostgreSQL as Primary Database

## Status
Accepted

## Context
We need a relational database for our e-commerce platform. Requirements:
- ACID compliance for transactions
- Complex queries support
- JSON field support for flexible schema
- Strong community and ecosystem

## Decision
Use PostgreSQL 15+

## Alternatives Considered
- **MySQL**: Good but less advanced features (window functions, CTEs).
- **MongoDB**: Flexible but lacks ACID guarantees for multi-document transactions.
- **CockroachDB**: Promising but less mature ecosystem.

## Consequences
### Positive
- Rich feature set (window functions, full-text search, GIS).
- Strong consistency guarantees.
- Large talent pool.

### Negative
- More complex to operate than MySQL.
- Connection pooling required (PgBouncer).

### Risks Mitigated
- Single point of failure → Use managed service (RDS/Aurora).
- Performance at scale → Plan for read replicas and sharding.
```

### 4.4. Build vs Buy Analysis

**Questions to ask**:
1. Is this our core competency?
2. What's the total cost of ownership (TCO)?
3. How critical is customization?
4. What's the time-to-market requirement?
5. What are the security/compliance implications?

**Example Analysis**:
```text
Building Auth System In-house:
Pros: Full control, no vendor lock-in, customized UX.
Cons: 6 months dev time, ongoing maintenance, security liability.
Cost: ~$500K/year (3 engineers + infra + security audits).

Using Auth0/Cognito:
Pros: Ready in days, security handled, compliance built-in.
Cons: Monthly cost, less flexibility, vendor dependency.
Cost: ~$50K/year for 100K MAU.

Decision: Buy (unless auth is core differentiator).
```

---

## 5. Managing Technical Debt

### 5.1. Types of Technical Debt

1. **Deliberate Debt**: Conscious trade-off for speed ("We'll refactor later").
2. **Inadvertent Debt**: Didn't know better at the time (lack of experience).
3. **Bit Rot**: Code degrades over time as requirements change.
4. **Architectural Debt**: Wrong technology/design choices.

### 5.2. Tracking Technical Debt

**Debt Register**:
```markdown
| ID | Description | Impact | Effort | Priority | Owner | Target Date |
|----|-------------|--------|--------|----------|-------|-------------|
| TD-001 | No pagination on /api/users | High (perf) | Low | P1 | Alice | Q1 2025 |
| TD-002 | Hardcoded API keys in code | Critical (security) | Medium | P0 | Bob | Immediate |
| TD-003 | Monolithic service, hard to scale | High (scalability) | High | P2 | Team | Q2 2025 |
```

### 5.3. Strategies to Pay Down Debt

1. **Boy Scout Rule**: "Leave the code cleaner than you found it."
2. **Dedicated Sprints**: Allocate 1-2 sprints per quarter for debt reduction.
3. **20% Time**: Reserve 20% of each sprint for refactoring/improvements.
4. **Debt Ceiling**: Cap on acceptable debt level (e.g., max 10% of backlog).
5. **Prevent New Debt**: Enforce code review standards, automated quality gates.

### 5.4. Communicating Debt to Stakeholders

**Do**:
- Frame in business terms (risk, cost, velocity impact).
- Quantify impact where possible ("This causes 20% slower page loads").
- Propose concrete plans with timelines.
- Link to business goals (customer satisfaction, revenue).

**Don't**:
- Complain without solutions.
- Use jargon without explanation.
- Promise perfection (aim for "better", not "perfect").

---

## 6. Checklist đánh giá kỹ năng

- [ ] Conduct effective code reviews (constructive, timely).
- [ ] Mentor junior engineers (growth observed).
- [ ] Facilitate technical discussions and decision-making.
- [ ] Write Architecture Decision Records (ADRs).
- [ ] Track and manage technical debt systematically.
- [ ] Delegate tasks appropriately based on team skills.
- [ ] Run productive 1-on-1 meetings.
- [ ] Balance feature delivery with technical excellence.
- [ ] Communicate technical concepts to non-technical stakeholders.
- [ ] Handle conflicts within the team constructively.

---

## 7. Bài tập thực hành

### Level 1: Basic
- Review 5 PRs từ team members với detailed feedback.
- Write ADR cho một quyết định kỹ thuật nhỏ.
- Conduct 1-on-1 với mentee (nếu có) hoặc peer.

### Level 2: Intermediate
- Lead technical design session cho feature mới.
- Create technical debt register cho project.
- Mentor junior engineer qua pair programming session.
- Present technical proposal to stakeholders.

### Level 3: Advanced
- Drive major architectural migration (monolith → microservices).
- Establish engineering standards và quality gates cho org.
- Build career development framework cho engineering team.
- Handle crisis situation (production outage, security incident).

---

## 8. Tài nguyên học tập
- **Books**: "The Manager's Path" (Camille Fournier), "Accelerate" (Nicole Forsgren), "An Elegant Puzzle" (Will Larson).
- **Articles**: Martin Fowler's blog, Google Engineering Practices.
- **Courses**: "Engineering Management" (Pluralsight), "Leading Technical Organizations".
- **Communities**: LeadDev, StaffEng.com, r/engineeringmanagement.
- **Podcasts**: The Engineering Leadership Podcast, Software Engineering Daily.
