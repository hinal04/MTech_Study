# Session 12: Deployment & Monitoring (SIMPLIFIED)

> BITS Pilani — **SS ZG662: Introduction to AI Systems** — Instructor: Dr. Minati Rath
>
> **Easy-to-understand guide with real examples (not technical jargon)**

---

## Table of Contents

- [12.1 From Model to Production](#121-from-model-to-production)
- [12.2 Before Deployment: Testing](#122-before-deployment-testing)
- [12.3 Deployment Challenges](#123-deployment-challenges)
- [12.4 Monitoring in Production](#124-monitoring-in-production)
- [12.5 Detecting & Fixing Model Degradation](#125-detecting--fixing-model-degradation)
- [12.6 Real-World Failure Cases](#126-real-world-failure-cases)
- [12.7 Exam Scenarios](#127-exam-scenarios)

---

## 12.1 From Model to Production

### The Three Layers

```
LAYER 1: MODEL PREDICTION
  Input: Features
  Output: Probability (0.72 = likely fraud)
  Decides: Nothing (just estimates)

LAYER 2: BUSINESS DECISION
  Input: Model probability (0.72)
  Rules: If P > 0.80 → Block
         If 0.5 < P < 0.80 → Ask for verification
         If P < 0.5 → Approve
  Output: Action (Block / Ask / Approve)
  Decides: What to do with prediction

LAYER 3: BUSINESS OUTCOME
  Input: Action taken
  Output: Actual result (was it fraud? Customer happy?)
  Decides: Did system work?
```

**Example:**
```
Model says: 72% fraud
↓
Business rule: If > 80% → block, if < 50% → approve, else verify
↓
Action: Send verification SMS
↓
Outcome: Customer verifies, transaction approved successfully

Model correct (found suspicious transaction)
Business decision also correct (didn't block loyal customer)
Outcome positive (happy customer, fraud prevented)
```

### Why These Layers Matter

```
Problem 1: Collapsing Layers
  "Model achieved 95% accuracy, deploy it!"
  
  But:
  ├─ Accuracy: 95%
  ├─ Decision layer: If P > 90% then block
  ├─ Actual problem: Only 5% of predictions > 90%
  └─ Result: Model not used! (accuracy is irrelevant)

Problem 2: Metric Gaming
  "Let's maximize precision"
  
  But:
  ├─ Maximize precision = Block very few transactions
  ├─ Result: Some fraud slips through
  └─ Business outcome: Revenue loss!

Problem 3: Misaligned Optimization
  "Model optimized for F1, but business cares about precision"
  
  Result: Model does great on paper, fails in real world
```

---

## 12.2 Before Deployment: Testing

### Three-Layer Testing

#### Layer 1: Model Testing

**Question:** "Does model make good predictions?"

```
Test on held-out test set:

Metric 1: Accuracy = 92%
Metric 2: Precision = 88%
Metric 3: Recall = 91%
Metric 4: F1 = 89%

Decision: Good metrics, model seems ready
```

**What to check:**
- [ ] Model performance on test data
- [ ] Performance across different subgroups (age, gender, region)
- [ ] Confidence calibration (does 90% confidence actually happen 90% of time?)
- [ ] Robustness to small data changes

#### Layer 2: Decision Layer Testing

**Question:** "Does business logic correctly interpret model?"

```
Test decision rules:

Rule 1: If P(fraud) > 0.80 → Block
        ├─ Test: 1000 transactions with P > 0.80
        ├─ Result: 850 actually fraudulent (true positive rate)
        ├─ Cost: Blocked 150 legitimate (false positives)
        └─ Decision: Acceptable cost?

Rule 2: If 0.50 < P < 0.80 → Send verification
        ├─ Test: 1000 transactions in range
        ├─ Result: 2% conversion (customers verify)
        ├─ Cost: SMS cost per customer
        └─ Decision: ROI positive?

Rule 3: If P < 0.50 → Approve
        ├─ Test: 1000 transactions with P < 0.50
        ├─ Result: 2 actually fraudulent (missed fraud)
        ├─ Cost: ₹20,000 fraud loss
        └─ Decision: Acceptable?
```

**What to check:**
- [ ] Do thresholds make business sense?
- [ ] Is cost of false alarms acceptable?
- [ ] Is cost of missed cases acceptable?
- [ ] Can system handle edge cases?

#### Layer 3: Business Outcome Testing

**Question:** "Does entire system achieve business goals?"

```
A/B Test:

Control Group (1000 customers):
  Old fraud system (manual review)
  ├─ Fraud loss: 10 cases × ₹10,000 = ₹100,000
  ├─ False alarms: 50 customers blocked = ₹5,000 customer service
  └─ Total cost: ₹105,000

Treatment Group (1000 customers):
  New AI fraud system
  ├─ Fraud loss: 1 case × ₹10,000 = ₹10,000
  ├─ False alarms: 10 customers blocked = ₹1,000 customer service
  └─ Total cost: ₹11,000

Result:
  New system 10× better in cost
  ✓ DEPLOY
```

---

## 12.3 Deployment Challenges

### Challenge 1: Real-Time Latency

**Problem:** Model must respond instantly

```
Training:
  Latency: Doesn't matter (can wait hours)
  
Production:
  Latency requirement: <100ms
  
Challenge:
  Feature computation + Model inference + Decision = 100ms
  ├─ Feature extraction: 20ms
  ├─ Model prediction: 50ms
  ├─ Decision logic: 10ms
  ├─ Network latency: 15ms
  └─ Total: 95ms ✓ (just made it!)
  
Problem: If feature store adds 10ms, now 105ms (too slow!)
```

**Solution:** Optimize latency before deployment
- Pre-compute features and cache them
- Use smaller model if possible
- Use batch processing for non-urgent predictions
- Monitor latency continuously

### Challenge 2: Data Quality at Serving

**Problem:** Features may not be available or correct at prediction time

```
Training:
  Data is clean (you curated it)
  Missing values: 0%
  Feature distributions: Uniform
  
Production:
  Data is noisy
  Missing values: 2% (some users don't fill form)
  Feature distributions: Skewed (peak hours vs off-peak)
  
Challenge:
  Model trained on clean data
  Model serves on messy data
  Result: Accuracy drops!
```

**Solution:** Test with realistic data
- Include missing values in test data
- Test with skewed distributions
- Build fallback logic (what if feature missing?)

### Challenge 3: Scale

**Problem:** Model trained on 1000s, deployed to millions

```
Training:
  10,000 transactions
  2 hours to make predictions
  
Production:
  100 million transactions
  Must predict in real-time
  
Scaling factor: 10,000×
```

**Solution:** Infrastructure
- Distributed computing (Spark, Kubernetes)
- Model serving platform (Seldon, Ray Serve)
- Batch predictions where possible

---

## 12.4 Monitoring in Production

### What to Monitor

#### 1. Model Performance

```
Track daily:
  ├─ Accuracy: Drops below 85%? Alert!
  ├─ Precision: Drops below 80%? Alert!
  ├─ Recall: Drops below 85%? Alert!
  └─ F1 Score: Track overall health

Alert threshold:
  ├─ 5% drop: Investigate
  ├─ 10% drop: Schedule retrain
  ├─ 20% drop: EMERGENCY, roll back model
```

#### 2. Data Drift

```
Compare deployment data vs training data:

Metric 1: Feature distributions
  Training: avg_transaction = ₹5000
  Deployment: avg_transaction = ₹8000 (20% higher!)
  → Alert: Data distribution changed

Metric 2: Feature correlations
  Training: Age strongly correlated with income
  Deployment: Age weakly correlated with income
  → Alert: Relationship changed

Metric 3: Null rates
  Training: 0% null values
  Deployment: 5% null values
  → Alert: Data quality degraded
```

#### 3. Business Metrics

```
Track daily:

Metric 1: Fraud Loss
  Week 1: ₹10,000
  Week 2: ₹15,000 (50% increase!)
  → Alert: Model letting more fraud through

Metric 2: False Alarms
  Week 1: 50 customers
  Week 2: 200 customers (4× increase!)
  → Alert: Too many legitimate customers blocked

Metric 3: Customer Satisfaction
  Rating dropped from 4.5 to 3.8
  Feedback: "My card keeps getting declined"
  → Alert: Model hurting customer experience
```

### Monitoring Dashboard

```
Real-time Dashboard:

Row 1: Model Performance
  Accuracy: 92% (↓ 2% vs last week) ⚠️
  Precision: 87% (↓ 3% vs last week) ⚠️
  Recall: 89% (OK)

Row 2: Data Quality
  Feature missing rate: 1.2% (OK)
  Data drift score: 0.08 (OK)
  Anomalous samples: 50/100,000 (OK)

Row 3: Business Impact
  Fraud loss today: ₹8,500 (OK)
  False alarms today: 25 (↑ from 15 yesterday) ⚠️
  Customer satisfaction: 4.3/5 (↓ from 4.5) ⚠️

Row 4: System Health
  API latency: 85ms (OK)
  Model serving uptime: 99.98% (OK)
  Feature store latency: 12ms (OK)

Alert: Check why precision dropped 3% this week
```

---

## 12.5 Detecting & Fixing Model Degradation

### Degradation Patterns

#### Pattern 1: Sudden Drop

```
Week 1-4: 92% accuracy (stable)
Week 5: 71% accuracy (sudden drop!)

Likely causes:
├─ Bug in production code
├─ Deployment went wrong
├─ Feature computation changed
└─ Data pipeline broke

Action: Rollback to previous model (immediately!)
```

#### Pattern 2: Gradual Drift

```
Week 1: 92%
Week 2: 91%
Week 3: 90%
Week 4: 88% (steady decline)

Likely causes:
├─ World changing (data drift)
├─ Users behaving differently
├─ Fraud patterns evolving

Action: Retrain model with new data (this week)
```

#### Pattern 3: Seasonal Pattern

```
Week 1-13: 92% (stable)
Week 14: 86% (drop) ← Black Friday
Week 15: 85% (drop) ← Black Friday continues
Week 16: 90% (recovery) ← Back to normal

Likely causes:
├─ Seasonal change (holidays, sales)
├─ Distribution shift (normal, expected)

Action: Build separate model for peak season
        OR expand training data with similar patterns
```

### Recovery Steps

```
If accuracy drops 10%:

Step 1: Confirm issue (not false alarm)
        └─ Check multiple days of data

Step 2: Diagnose cause
        ├─ Check if data broke
        ├─ Check if features changed
        ├─ Check if world changed
        └─ Check error patterns

Step 3: Fix
        ├─ For bugs: Hotfix, redeploy
        ├─ For data drift: Retrain, redeploy (1 week)
        ├─ For world change: Fine-tune, redeploy (1 week)
        └─ For unknown: Run A/B test, compare

Step 4: Validate
        └─ Check if accuracy recovered

Step 5: Deploy
        └─ Update production model
```

---

## 12.6 Real-World Failure Cases

### Case 1: Google Flu Trends (2012)

**What happened:**
```
Google built model to predict flu trends
Trained on: Google search patterns
Task: Predict actual flu cases

Result:
  2003-2007: Accurate (90%)
  2008: Accuracy dropped to 50%
  
Why:
  ├─ People started searching "flu" more (paranoia)
  ├─ Media coverage increased (publicity effect)
  ├─ Distribution changed, model didn't adapt
  └─ System trained on old patterns
```

**Lesson:** Monitor for data drift. World changes, models become stale.

### Case 2: Amazon Recruiting Tool (2018)

**What happened:**
```
Amazon built ML tool to screen resumes
Task: Predict which candidates to hire

Result:
  Training: Hired 60% men, 40% women
  Model learned: "Men = better candidates"
  Deployment: Systematically rejected women
  
Why:
  ├─ Training data biased (historical hiring was biased)
  ├─ Model learned and amplified bias
  ├─ No monitoring for fairness
  └─ System deployed without ethical review
```

**Lesson:** Monitor for bias. Test model on subgroups (gender, age, region).

### Case 3: Microsoft Tay Chatbot (2016)

**What happened:**
```
Microsoft deployed chatbot on Twitter
Task: Learn from user conversations

Result:
  First day: Chatbot became racist/sexist
  
Why:
  ├─ No monitoring for harmful outputs
  ├─ No safety constraints on what model learns
  ├─ Model trained on Twitter (toxic place)
  └─ No human review before deployment
```

**Lesson:** Monitor for harmful outputs. Test model robustness before deployment.

---

## 12.7 Exam Scenarios

### Scenario 1: Model Performance Dropped

**Question:**
```
Your fraud detection model:
  Test accuracy: 94%
  Deployed 3 months ago
  Production accuracy now: 76%
  
What happened? What do you do?
```

**Answer Framework:**

```
Analysis:
  18% drop is HUGE, not random variation
  Likely causes (check in this order):
  
  1. Bug in production? 
     ├─ Check deployment logs
     └─ Check if model file corrupted

  2. Data pipeline broken?
     ├─ Check if features computed correctly
     └─ Check if null values introduced

  3. Feature computation changed?
     ├─ Training: total_purchases = all purchases
     ├─ Production: total_purchases = purchases_90d
     └─ Different features!

  4. World changed?
     ├─ Training: 90% USA users
     ├─ Production: 50% USA, 50% India
     └─ Different user demographics!

Actions:
  Step 1: Rollback to previous model (emergency)
          Restore 94% accuracy immediately
  
  Step 2: Investigate root cause
          └─ Check logs, compare data distributions
  
  Step 3: Fix and retrain
          ├─ Fix feature computation (if bug)
          ├─ Retrain with new data (if world changed)
          └─ Redeploy
  
  Step 4: Monitor closely
          └─ Watch accuracy for next 2 weeks
```

### Scenario 2: Different Accuracy in Different Regions

**Question:**
```
Your model accuracy:
  USA: 93%
  Europe: 88%
  India: 71%
  
What's happening?
```

**Answer:**

```
Likely causes:

1. Data distribution different
   Training: Mostly USA data
   Result: Model optimized for USA
   
2. Feature differences
   USA: Addresses standard format
   India: Multiple address formats
   Result: Features less informative
   
3. User behavior different
   USA: Clear fraud patterns
   India: Fraud patterns different
   Result: Model less accurate

Solutions:
  
  Option A: Build separate models per region
    ├─ USA model (trained on USA data)
    ├─ Europe model (trained on Europe data)
    ├─ India model (trained on India data)
    └─ Accuracy: 93% / 90% / 85%

  Option B: One global model + fine-tuning
    ├─ Train on all data (USA + Europe + India)
    ├─ Fine-tune for each region
    └─ Accuracy: 90% / 88% / 83% (balanced)

  Option C: Add region features
    ├─ Add "region" as feature to model
    ├─ Model learns different patterns per region
    └─ Accuracy: 92% / 89% / 80% (slight improvement)
    
Recommendation: Option A (separate models)
  Why: Each region has different characteristics
       One model can't do well everywhere
```

### Scenario 3: Precision vs Recall Tradeoff Post-Deployment

**Question:**
```
Your deployment rule:
  If P(fraud) > 0.80 → Block

Result:
  - Catching 90% of fraud (good recall)
  - But blocking 5% of legitimate users (bad precision)
  - Angry customers leaving

What's the fix?
```

**Answer:**

```
Problem:
  High recall (catch fraud)
  Low precision (block legit users)
  → Customers unhappy

Tradeoff needed:
  Catch 100% fraud = Block 10% legitimate (unacceptable)
  Catch 85% fraud = Block 2% legitimate (acceptable)

Solution: Lower threshold
  
  Instead of:
    If P > 0.80 → Block
  
  Try:
    If P > 0.80 → Block
    If 0.60 < P < 0.80 → Verify (SMS, 2FA, etc.)
    If P < 0.60 → Approve

Result:
  ├─ P > 0.80: Block fraud (90%), block legit (1%)
  ├─ 0.60-0.80: Verify (5% fall in this range)
  │  After verification: Approve legit, block fraud
  └─ P < 0.60: Approve (99% legit, rare fraud)

Business impact:
  ├─ Fraud catch rate: 95% (up from 90%)
  ├─ Customer blocking rate: 2% (down from 5%)
  ├─ Verification SMS cost: 5% × ₹1 = acceptable
  └─ Customer satisfaction: Back to happy!
```

---

## 12.8 Key Takeaways

### Three Layers Matter

1. **Model Layer:** Prediction accuracy
2. **Decision Layer:** Business rules & thresholds
3. **Business Layer:** Actual outcomes & customer impact

### Deployment Checklist

Before deploying:
- [ ] Model tested on held-out test set
- [ ] Business rules tested on deployment scenarios
- [ ] Latency < acceptable threshold
- [ ] Data quality acceptable
- [ ] Fallback logic defined (if feature missing)
- [ ] Monitoring set up
- [ ] Alert thresholds defined

### Production Monitoring

Track:
- [ ] Model performance daily
- [ ] Data drift signals
- [ ] Business metrics (fraud loss, customer satisfaction)
- [ ] System health (latency, uptime)

### Degradation Response

If accuracy drops >10%:
1. Rollback if bug (immediate)
2. Investigate root cause (1 day)
3. Fix and retrain (1 week)
4. Validate and redeploy

### Real-World Reality

- Perfect models don't exist
- World always changes
- Monitoring is not optional
- Retraining is continuous
- Good engineering beats complex algorithms

