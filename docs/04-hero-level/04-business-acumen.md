# 04. Business Acumen for Engineers

## 🎯 Mục tiêu học tập
- Hiểu mối liên hệ giữa kỹ thuật và business goals
- Giao tiếp hiệu quả với non-technical stakeholders
- Ưu tiên công việc dựa trên business value
- Đo lường impact của technical work
- Phát triển tư duy sản phẩm (Product Mindset)

---

## 1. Understanding the Business

### 1.1. How Companies Make Money

**Business Models phổ biến**:
1. **E-commerce**: Bán sản phẩm vật lý/digital.
   - Metrics: Revenue, Conversion Rate, Average Order Value (AOV), Customer Lifetime Value (CLV).
2. **SaaS (Subscription)**: Thu phí định kỳ.
   - Metrics: MRR/ARR, Churn Rate, CAC (Customer Acquisition Cost), LTV:CAC ratio.
3. **Marketplace**: Kết nối buyers và sellers.
   - Metrics: Gross Merchandise Value (GMV), Take Rate, Liquidity.
4. **Advertising**: Bán ads cho advertisers.
   - Metrics: DAU/MAU, Ad Impressions, CPM, Click-through Rate (CTR).
5. **Freemium**: Free base + paid premium features.
   - Metrics: Free-to-paid conversion rate, Activation rate.

### 1.2. Key Business Metrics (KPIs)

**Finance Basics**:
- **Revenue**: Total money coming in.
- **COGS (Cost of Goods Sold)**: Direct costs to deliver product.
- **Gross Profit**: Revenue - COGS.
- **Operating Expenses**: Salaries, rent, marketing, R&D.
- **Net Profit**: Gross Profit - Operating Expenses.
- **EBITDA**: Earnings Before Interest, Taxes, Depreciation, Amortization.

**Tech-relevant Metrics**:
- **CAC (Customer Acquisition Cost)**: Marketing spend / New customers.
- **LTV (Lifetime Value)**: Average revenue per user × Average retention period.
- **Churn Rate**: % customers who cancel per period.
- **NPS (Net Promoter Score)**: Customer satisfaction metric.
- **Time to Market**: Speed from idea to production.

### 1.3. Exercise: Map Your Work to Business Impact

```text
Feature: Implement one-click checkout

Technical Tasks:
- Add payment tokenization
- Store shipping address
- Create express checkout API

Business Impact:
- Reduce checkout abandonment by 15%
- Increase conversion rate by 5%
- Estimated revenue increase: $500K/year
- Improve customer satisfaction (NPS +10 points)
```

---

## 2. Communicating with Non-Technical Stakeholders

### 2.1. Know Your Audience

| Audience | Care About | Speak Their Language |
|----------|------------|---------------------|
| **CEO/Executives** | Growth, revenue, strategy | ROI, market opportunity, competitive advantage |
| **Product Managers** | User experience, features | User stories, acceptance criteria, timelines |
| **Sales/Marketing** | Customer needs, campaigns | Benefits, differentiation, time to launch |
| **Customers** | Solving their problems | Simplicity, reliability, value |
| **Investors** | Scalability, moat, returns | TAM/SAM/SOM, unit economics, defensibility |

### 2.2. Translation Framework

**Technical → Business**:
```text
❌ "We need to refactor the monolith to microservices."
✅ "This will reduce time-to-market for new features from 4 weeks to 1 week, 
    allowing us to respond faster to customer feedback and market changes."

❌ "We need to upgrade PostgreSQL to version 15."
✅ "This security update prevents potential data breaches that could cost 
    millions in fines and damage our reputation. Downtime required: 2 hours."

❌ "Technical debt is slowing us down."
✅ "Our development velocity has decreased 30% over the last quarter due to 
    legacy code. Investing 2 sprints in refactoring will restore our speed 
    and prevent future bugs that impact customer experience."
```

### 2.3. Saying "No" Effectively

**Framework**: Acknowledge → Explain → Offer Alternative

```text
Stakeholder: "Can we add this feature before launch?"

Response:
"I understand this feature would be valuable for users. (Acknowledge)

However, adding it now would delay launch by 2 weeks and push back 
the revenue-generating features already committed. Our testing also shows 
this adds complexity that increases bug risk. (Explain with data)

Instead, let's add it to the next sprint roadmap. We can ship the core 
product on time and iterate based on real user feedback. Would you like 
me to prepare a quick analysis of the trade-offs? (Offer Alternative)"
```

### 2.4. Presenting Technical Proposals

**Structure**:
1. **Executive Summary** (1 slide): Problem, solution, ask.
2. **Business Context**: Why does this matter? (metrics, customer pain).
3. **Options Considered**: Show you've done homework (build vs buy, alternatives).
4. **Recommended Solution**: Clear recommendation with rationale.
5. **Investment Required**: Time, people, money.
6. **Expected Impact**: Quantified benefits (revenue, cost savings, risk reduction).
7. **Risks & Mitigation**: What could go wrong and how to handle.
8. **Timeline**: Key milestones.
9. **Q&A**.

---

## 3. Prioritization Frameworks

### 3.1. RICE Score

**R**each × **I**mpact × **C**onfidence / **E**ffort

```text
Feature A: One-click checkout
- Reach: 10,000 users/month
- Impact: 3 (massive improvement in conversion)
- Confidence: 80% (based on A/B test data)
- Effort: 4 engineer-weeks

RICE = (10,000 × 3 × 0.8) / 4 = 6,000

Feature B: Dark mode
- Reach: 5,000 users/month
- Impact: 1 (minor UX improvement)
- Confidence: 90% (user requests)
- Effort: 2 engineer-weeks

RICE = (5,000 × 1 × 0.9) / 2 = 2,250

→ Prioritize Feature A (higher RICE score)
```

### 3.2. Value vs Effort Matrix

```text
        │ High Value
        │
  Quick │          Strategic
  Wins  │          Projects
        │
────────┼─────────────────────
        │
  Fill- │          Avoid
  ins   │          (Low ROI)
        │
        └─────────────────────
      Low Effort    High Effort
```

### 3.3. Opportunity Scoring (Jobs to Be Done)

**Formula**: Opportunity = Importance + (Importance - Satisfaction)

Ask users:
1. How important is this job/outcome? (1-5)
2. How satisfied are you with current solutions? (1-5)

```text
Job: "Upload photos quickly from mobile"
- Importance: 4.5
- Satisfaction: 2.0
- Opportunity Score: 4.5 + (4.5 - 2.0) = 7.0 → High priority

Job: "Customize profile theme colors"
- Importance: 2.0
- Satisfaction: 3.5
- Opportunity Score: 2.0 + (2.0 - 3.5) = 0.5 → Low priority
```

---

## 4. Measuring Engineering Impact

### 4.1. DORA Metrics (DevOps Research & Assessment)

1. **Deployment Frequency**: How often do you deploy?
   - Elite: Multiple times per day
   - High: Once per day to once per week
   - Medium: Once per month
   - Low: Less than once per month

2. **Lead Time for Changes**: Time from commit to production.
   - Elite: < 1 hour
   - High: 1 day - 1 week
   - Medium: 1 week - 1 month
   - Low: > 1 month

3. **Change Failure Rate**: % deployments causing failures.
   - Elite: 0-15%
   - High: 16-30%
   - Medium: 31-45%
   - Low: 46-60%

4. **Time to Restore Service**: How long to recover from failure.
   - Elite: < 1 hour
   - High: 1-24 hours
   - Medium: 1-7 days
   - Low: > 7 days

### 4.2. Engineering Metrics Dashboard

```markdown
## Team Velocity
- Story points completed: 45/50 (90%)
- Cycle time: 3.2 days (↓ 0.5 from last sprint)

## Quality
- Bug escape rate: 2% (target: < 5%)
- Test coverage: 85% (↑ 3% from last month)
- Production incidents: 1 (MTTR: 45 mins)

## Delivery
- Features shipped: 8
- Deployment frequency: 12/week
- Lead time: 2.1 days

## Business Impact
- Conversion rate uplift: +3.2%
- Page load improvement: -400ms
- Customer tickets reduced: -15%
```

### 4.3. Connecting Tech Work to Business Outcomes

**Example: Database Migration**

```text
Technical Goal: Migrate from MongoDB to PostgreSQL

Technical Metrics:
- Query performance: 5x faster
- Storage cost: 40% reduction
- Backup time: 90% faster

Business Translation:
- Improved user experience (pages load 2x faster)
- Cost savings: $50K/year infrastructure
- Reduced risk (better data consistency, ACID compliance)
- Faster feature development (SQL joins enable new features)

ROI Calculation:
- Investment: 3 engineers × 6 weeks = $90K
- Annual savings: $50K (infra) + $200K (engineering efficiency) = $250K
- Payback period: 4.5 months
- 3-year ROI: 733%
```

---

## 5. Product Mindset for Engineers

### 5.1. From Output to Outcome

**Output-focused**:
- "I shipped 10 features this quarter."
- "We reduced technical debt by 20%."
- "Code coverage increased to 90%."

**Outcome-focused**:
- "Our features increased user retention by 15%."
- "Reduced technical debt led to 30% faster feature delivery."
- "Higher code coverage prevented 5 potential production bugs."

### 5.2. Ask "Why" Before "How"

```text
PM Request: "Add a chatbot to the website."

Engineer Response:
1. Why do we need a chatbot? (Understand the problem)
   → "Customers have trouble finding product information."

2. Is chatbot the best solution? (Explore alternatives)
   → "Maybe better search, FAQ, or guided navigation would work."

3. How will we measure success? (Define metrics)
   → "Reduce support tickets by 20%, increase conversion by 5%."

4. What's the MVP? (Start small)
   → "Start with FAQ bot for top 10 questions, measure engagement."
```

### 5.3. Customer Empathy

**Ways to understand customers**:
- Sit in on customer support calls.
- Read customer feedback/tickets regularly.
- Participate in user research sessions.
- Use the product yourself (dogfooding).
- Analyze usage data and behavior flows.

**Exercise**: Write a "Day in the Life" story for your typical user.
```text
User: Sarah, 35, small business owner
Goals: Manage inventory efficiently, save time
Frustrations: Clunky interface, slow loading, manual data entry
Success moment: Completing monthly report in 10 minutes instead of 2 hours
```

---

## 6. Checklist đánh giá kỹ năng

- [ ] Giải thích được business model của công ty.
- [ ] Identify key metrics (KPIs) cho product/team.
- [ ] Translate technical concepts to business language.
- [ ] Apply prioritization frameworks (RICE, Value/Effort).
- [ ] Measure and communicate engineering impact.
- [ ] Say "no" diplomatically with data-backed reasoning.
- [ ] Present technical proposals to executives.
- [ ] Think outcome-oriented, not just output.
- [ ] Demonstrate customer empathy in decision-making.
- [ ] Collaborate effectively with PMs and business teams.

---

## 7. Bài tập thực hành

### Level 1: Basic
- Research và document company's business model.
- Identify top 5 KPIs cho team/product.
- Practice explaining recent technical project in business terms.

### Level 2: Intermediate
- Create RICE score comparison cho 3 competing features.
- Build engineering metrics dashboard cho team.
- Present technical proposal to PM/stakeholder.
- Calculate ROI cho technical initiative.

### Level 3: Advanced
- Partner with PM to define product strategy.
- Lead cross-functional initiative with measurable business impact.
- Mentor other engineers on business acumen.
- Influence company-level technical strategy based on business goals.

---

## 8. Tài nguyên học tập
- **Books**: "Inspired" (Marty Cagan), "Lean Analytics", "The Lean Startup".
- **Articles**: Stratechery, a16z blog, First Round Review.
- **Courses**: "Business Foundations" (Coursera), "Product Management for Engineers".
- **Podcasts**: Masters of Scale, How I Built This, The Product Podcast.
- **Practice**: Shadow PM meetings, attend sales calls, read quarterly earnings reports.
