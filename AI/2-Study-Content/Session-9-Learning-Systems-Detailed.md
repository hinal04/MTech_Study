# Session 9: Learning Systems (SIMPLIFIED)

> BITS Pilani — **SS ZG662: Introduction to AI Systems** — Instructor: Dr. Minati Rath
>
> **Easy-to-understand guide with real examples (not technical jargon)**

---

## Table of Contents

- [9.1 Types of Learning](#91-types-of-learning)
- [9.2 Supervised Learning](#92-supervised-learning)
- [9.3 Unsupervised Learning](#93-unsupervised-learning)
- [9.4 Reinforcement Learning](#94-reinforcement-learning)
- [9.5 Getting Labels (Labeling Strategies)](#95-getting-labels-labeling-strategies)
- [9.6 Data Drift (When World Changes)](#96-data-drift-when-world-changes)
- [9.7 Real-World Challenges](#97-real-world-challenges)
- [9.8 Exam Scenario Examples](#98-exam-scenario-examples)

---

## 9.1 Types of Learning

### Simple Question: What Data Do You Have?

The type of learning you use depends on **what feedback signals you have available**.

| Type | Have What? | Example | Use When |
|------|-----------|---------|----------|
| **Supervised** | Labeled data (right answers) | "Email is SPAM" label | Clear ground truth exists |
| **Unsupervised** | Only raw data | 1000 customer profiles | Want to find patterns |
| **Reinforcement** | Reward signals | Game score after each move | Sequential decisions with feedback |

---

## 9.2 Supervised Learning (Made Simple)

### What Is It?

Learning from examples where you **know the right answer**.

**Analogy**: Student learning with teacher who corrects them

### How It Works

1. Show system many examples with right answers
   - "This transaction = FRAUD" ← You tell system
   - "This transaction = LEGITIMATE" ← You tell system

2. System finds patterns
   - "Transactions at 3am from new location = likely fraud"

3. Next time: See same pattern → Predict fraud

### Real Example: Email Spam Detection

Data looks like:
```
Email 1: "FREE MONEY NOW!!!" → SPAM ← You labeled
Email 2: "Meeting at 3pm" → NOT SPAM ← You labeled
Email 3: "CLICK HERE!" → SPAM ← You labeled
...
Email 1000: ???
```

System learns:
- Emails with "FREE" → Usually SPAM (80% of time)
- Emails with "meeting" → Usually NOT SPAM

Predicts Email 1000 based on learned patterns

### When To Use

✓ You have labeled data  
✓ Clear right/wrong answers  
✓ Examples: Fraud detection, medical diagnosis, email classification

---

## 9.3 Unsupervised Learning (Made Simple)

### What Is It?

Finding patterns **WITHOUT knowing right answers**.

**Analogy**: Child sorting toys by color without instructions

### How It Works

1. Give system unlabeled data (no right answers)
   - "Customer 1 profile"
   - "Customer 2 profile"
   - "Customer 3 profile"
   - ...

2. System finds: "These 100 customers are similar to each other"
   - "These 200 customers are similar to each other"
   - Creates groups/clusters

3. Result: Discover customer segments
   - "Segment A: Frequent buyers, high spend"
   - "Segment B: Price-sensitive buyers"

### Real Example: Customer Segmentation

No labels needed!

System sees:
- Customer A: Buys premium products, high frequency
- Customer B: Buys discounted products, buys once/year
- Customer C: Buys premium, high frequency (similar to A)

Discovers:
- Group 1: Premium customers (A, C, E, F...)
- Group 2: Budget customers (B, D, G, H...)

Use for: Different marketing to each group

### When To Use

✓ No labeled data available  
✓ Want to discover patterns  
✓ Exploratory analysis  
✓ Examples: Customer segmentation, anomaly detection, grouping documents

---

## 9.4 Reinforcement Learning (Made Simple)

### What Is It?

Learning by **trial-and-error**, getting rewards for good actions.

**Analogy**: Child learning to ride bike (try, fall, adjust, try again)

### How It Works

1. Agent takes action
2. Environment gives reward (+1 for good, -1 for bad)
3. Agent learns: "This action led to reward"
4. Next time: Chooses actions that got rewards before

### Real Example: Game AI

```
Move piece → Game evaluates move
If move good → +10 points ← System learns this was good
If move bad → -5 points ← System learns avoid this
After 1000 games → System learns winning strategy
```

### When To Use

✓ Sequential decisions (each affects next)  
✓ Reward signal available  
✓ Examples: Game playing, robot control, autonomous vehicles

---

## 9.5 Getting Labels (Labeling Strategies)

### The Labeling Problem

To use supervised learning, you need **labeled data** (right answers).

But getting labels is **EXPENSIVE and TIME-CONSUMING**.

### 4 Strategies for Getting Labels

#### 1. Manual Labeling (Hire Experts)

| Metric | Value |
|--------|-------|
| Cost | HIGH ($50-100 per label) |
| Time | SLOW (weeks) |
| Quality | EXCELLENT |
| Scale | LIMITED (only thousands) |

**When use:** Critical decisions (medical, legal, finance)

**Process:**
```
Expert reviews data
Expert says: "This is fraud" or "This is legitimate"
Collect 10,000 labels this way
Train model
```

#### 2. Weak Labels (Use Behavior as Signal)

| Metric | Value |
|--------|-------|
| Cost | FREE |
| Time | INSTANT |
| Quality | NOISY (sometimes wrong) |
| Scale | UNLIMITED |

**How it works:**
- "User rated 5 stars" → Movie is good (but maybe user is generous?)
- "User clicked recommendation" → User interested (but maybe accidental?)
- "User stayed on page" → Content good (but maybe slow to load?)

**Solution:** Use many weak labels, aggregate (voting)
```
5 weak signals say "good" → Probably good
1 weak signal says "bad" → Probably weak signal was wrong
```

#### 3. Active Learning (Smart Sampling)

| Metric | Value |
|--------|-------|
| Cost | MEDIUM (fewer labels needed) |
| Time | MEDIUM |
| Quality | GOOD |
| Scale | LARGE |

**Idea:** Don't label randomly. Label the UNCERTAIN cases!

**Process:**
```
Step 1: Train on 100 labeled examples
Step 2: Run on 1000 unlabeled examples
Step 3: Find 100 examples where model is UNCERTAIN
        (model can't decide between two classes)
Step 4: Label only those 100 uncertain
Step 5: Retrain on all 200
Step 6: Repeat
```

**Result:** Need 90% fewer labels than random sampling!

#### 4. Crowdsourcing (Many Cheap Workers)

| Metric | Value |
|--------|-------|
| Cost | LOW ($0.10 per label) |
| Time | FAST (thousands in parallel) |
| Quality | MEDIUM (varies) |
| Scale | UNLIMITED |

**How:**
```
Break task into small pieces
Post on platform (Amazon MTurk, etc.)
1000 workers label in parallel
Aggregate results (vote: 3 say "good", 2 say "bad" → "good")
```

**Quality control:**
```
Hire 3 people per example
If all 3 agree → Probably right
If they disagree → Need expert review
```

### Choosing Labeling Strategy

| Situation | Best Strategy |
|-----------|--------------|
| Small dataset (<1000) | Manual labeling (quality matters) |
| Medium dataset (1000-100k) | Crowdsourcing + quality checks |
| Large dataset (>100k) | Weak labels + active learning |
| Limited budget | Active learning or weak labels |
| Need high quality | Manual by experts |

---

## 9.6 Data Drift (When World Changes)

### The Problem

Model trained on **old data**, world **changes**

Result: Model becomes **out-of-date**

### Real Example: Fraud Detection

**Training (2023):**
- 90% users from USA, 10% from India
- Fraud patterns specific to USA

**Production (2024):**
- 50% users from USA, 50% from India
- Fraud patterns different in India

**What happens:**
- Model: Still tuned for USA users
- Performance: Drops in India

### Types of Drift

#### Type 1: Data Distribution Shift

```
Training: Most transactions $100-1000
Production: Now includes many $5000+ transactions
Model: Wasn't trained on large transactions
Result: Performs poorly on new range
```

#### Type 2: Concept Drift

```
Training: "High credit score" → "Will repay" (true in 2023)
Production: "High credit score" → "Will repay" (less true in 2024)
              (Economic recession, job losses changed behavior)
World: Changed, not data
Result: Model's learned pattern no longer holds
```

### How to Fix

1. **Monitor**: Track if performance drops
2. **Detect**: When accuracy falls 5-10%
3. **Retrain**: Collect new data, retrain model
4. **Deploy**: Use improved model

Frequency:
- Stable problem: Retrain monthly
- Changing problem: Retrain weekly
- Fast-changing: Retrain daily

---

## 9.7 Real-World Challenges

### Challenge 1: Delayed Feedback

**Problem:** Don't know true label immediately

**Example:**
```
Transaction flagged as fraud
Days 1-30: Investigation happening
Day 31: Confirmed fraud or legitimate
Can only use as training data after 31 days!
```

**Solution:** Use available partial signals meanwhile
- User complaint = fraud signal (even if not 100% confirmed)
- Chargeback = fraud confirmation
- No complaint after 30 days = probably legitimate

### Challenge 2: Feedback Loop (What Model Predicts Changes World)

**Problem:** Model's prediction influences the outcome

**Example:**
```
Model says: "High fraud risk" → System blocks transaction
Result: Can never know what would have happened if approved!
Training data biased toward approved transactions
Next model trained on incomplete data
```

**Solution:**
- Track both predictions and actual outcomes
- Keep records: "Model said fraud" vs "Actually fraud?"
- Use for learning what model got right/wrong

### Challenge 3: Changing Labeling Rules

**Problem:** Definition of "fraud" changes over time

```
2023: Fraud = Confirmed by customer dispute
2024: Fraud = Confirmed by dispute OR flagged by risk team
Different definitions → Inconsistent training data
```

**Solution:**
- Document labeling rules clearly
- Keep version history
- When rules change, note it in training data

---

## 9.8 Exam Scenario Examples

### Scenario 1: E-Commerce Company Fraud Detection

**Context:**
You're building fraud detection for an online marketplace with 10 million monthly transactions. 1 in 500 transactions is fraudulent.

**Key Decisions:**
1. What learning type? → Supervised (clear labels from disputes)
2. Where to get labels? → Weak labels (chargebacks) + Active learning (uncertain cases)
3. What about data drift? → Retrain monthly, monitor fraud patterns
4. How to handle delayed feedback? → Use chargeback data with 30-day delay

**Exam Question Pattern:**
"Your fraud model performs at 85% accuracy but actual fraud loss increased. What could be wrong?"
- **Answer Framework:** 
  - Check 1: Is model measuring right thing? (maybe accuracy isn't aligned with business cost)
  - Check 2: Are labels consistent? (definition of fraud changed?)
  - Check 3: Did world change? (new fraud tactics, different customer regions?)
  - Check 4: Are decision thresholds appropriate? (maybe 85% confident isn't high enough for blocking?)

### Scenario 2: Customer Segmentation (Unsupervised)

**Context:**
Retail company with 1 million customers. No labeled data. Want to personalize marketing.

**Key Decisions:**
1. What learning type? → Unsupervised (find groups naturally)
2. How many segments? → Business determines (not algorithm)
3. Are segments stable? → Must check - if clusters change each month, not reliable
4. What to do with segments? → Each gets different marketing strategy

**Exam Question Pattern:**
"Your clustering algorithm found 7 customer groups. Business expected 5 (Premium, Regular, Budget, Dormant, At-Risk). What's the problem?"
- **Answer Framework:**
  - Algorithm found 7 statistically valid groups
  - But business categories are different from statistical categories
  - Solution: Interpret clusters, map to business meaning, validate usefulness

### Scenario 3: Warehouse Robot Routing (Reinforcement Learning)

**Context:**
Autonomous robots route orders in warehouse. Want to minimize delivery time while respecting capacity.

**Key Decisions:**
1. What learning type? → Reinforcement (sequential decisions)
2. What's the reward? → +1 for each order delivered, -0.5 per distance unit
3. How to explore safely? → Use simulation first, constrain actions in real warehouse
4. How often to retrain? → As volumes and patterns change (weekly)

**Exam Question Pattern:**
"Your robot learned to complete orders faster but now creates warehouse congestion. Why?"
- **Answer Framework:**
  - Reward was: +1 per order (got that right)
  - But didn't penalize congestion
  - Robot optimized what you asked (order speed)
  - Solution: Add penalty for congestion: "−0.1 per congested aisle"
  - This is "reward hacking" - algorithm did exactly what you told it to

---

## 9.9 Summary: Decision Framework

### Choosing Learning Type

**Decision tree:**

```
Do you have labeled data (right answers)?
├─ YES → SUPERVISED LEARNING ✓
└─ NO 
    ├─ Do you have behavior/weak signals?
    │  ├─ YES → UNSUPERVISED + WEAK LABELS
    │  └─ NO
    │     └─ Do you have sequential interactions & rewards?
    │        ├─ YES → REINFORCEMENT LEARNING
    │        └─ NO → Can't use supervised ML, need data!
```

### Production Checklist

Before deploying any learning system:

- [ ] **Data:** Where are labels/signals coming from?
- [ ] **Quality:** How confident are labels? Any inconsistencies?
- [ ] **Drift:** Will world change? How often should I retrain?
- [ ] **Feedback loops:** Does model prediction change future data?
- [ ] **Business impact:** Does model accuracy match business goals?
- [ ] **Monitoring:** How will I know if performance drops?
- [ ] **Decisions:** Who/what makes actual decisions based on model output?

### Key Insight

**The type of learning is determined by WHAT DATA YOU HAVE, not by what you prefer.**

---

