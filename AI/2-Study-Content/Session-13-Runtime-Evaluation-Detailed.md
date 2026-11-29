# Session 13: Runtime Evaluation (SIMPLIFIED)

> BITS Pilani — **SS ZG662: Introduction to AI Systems** — Instructor: Dr. Minati Rath
>
> **Easy-to-understand guide with real examples (not technical jargon)**

---

## Table of Contents

- [13.1 What is Runtime Evaluation?](#131-what-is-runtime-evaluation)
- [13.2 Key Metrics to Track](#132-key-metrics-to-track)
- [13.3 Detecting Model Degradation](#133-detecting-model-degradation)
- [13.4 Data Drift vs Concept Drift](#134-data-drift-vs-concept-drift)
- [13.5 Monitoring Dashboard](#135-monitoring-dashboard)
- [13.6 Alerting & Thresholds](#136-alerting--thresholds)
- [13.7 Exam Scenarios](#137-exam-scenarios)

---

## 13.1 What is Runtime Evaluation?

### The Problem

```
Model in Lab (Test Set):
  Accuracy: 95%
  Precision: 92%
  Recall: 94%
  ✓ Looks great!

Model in Production (Real Users):
  Accuracy: 71%
  Precision: 65%
  Recall: 68%
  ✗ What happened?!
```

**Runtime evaluation** = Monitoring model performance AFTER it's deployed to production

### Why It's Critical

Models don't work in a vacuum. The real world changes constantly:

```
Training Data (2023):
  ├─ User demographics: 60% from India, 40% from USA
  ├─ Average income: ₹50,000
  └─ Common fraud patterns: Card cloning, phishing

Production Data (2024):
  ├─ User demographics: 30% from India, 70% from USA
  ├─ Average income: ₹70,000 (economic growth)
  └─ Common fraud patterns: Account takeover, synthetic identity

Result: Model trained on old patterns, world has changed
Performance drops 20-30% because model is obsolete
```

### Three Layers of Monitoring

```
LAYER 1: MODEL PERFORMANCE
├─ Does model still make good predictions?
├─ Accuracy, Precision, Recall on new data
└─ Measured against test set baseline

LAYER 2: DATA QUALITY
├─ Is input data clean and similar to training?
├─ Missing values, outliers, distribution shifts
└─ Early warning before performance drops

LAYER 3: BUSINESS IMPACT
├─ Are business goals being met?
├─ Revenue, user satisfaction, fraud loss
└─ What matters to business, not just model metrics
```

---

## 13.2 Key Metrics to Track

### Model Performance Metrics

#### For Classification Problems

```
Daily Tracking:
├─ Accuracy: What % of predictions correct?
├─ Precision: Of predicted fraud, what % actually fraud?
├─ Recall: Of actual fraud, what % did we catch?
├─ F1 Score: Balance between precision and recall
└─ ROC-AUC: How well does model distinguish classes?

Alert Thresholds:
├─ Drop 5%: Investigate (normal variation)
├─ Drop 10%: Schedule retrain (something changed)
├─ Drop 20%: Emergency! Rollback model (crisis mode)
```

#### For Regression Problems

```
Daily Tracking:
├─ MAE: Average error in absolute units
├─ RMSE: Penalizes large errors more
├─ R²: Percentage of variance explained
└─ MAPE: Percentage error (normalized)

Alert Thresholds:
├─ Error +10%: Monitor
├─ Error +20%: Retrain
├─ Error +50%: Rollback
```

### Business Metrics

```
Example: Fraud Detection

Track:
├─ Fraud Loss: Total $ lost to undetected fraud
├─ False Alarms: Number of legitimate users blocked
├─ Customer Satisfaction: Rating/complaints
├─ False Positive Rate: % of blocked legitimate users
└─ Investigation Cost: $ spent on manual reviews

Target:
├─ Fraud loss < $1M/month
├─ False positives < 2% of transactions
├─ Customer satisfaction > 4.5/5
└─ Investigation cost < $500k/month
```

### Data Quality Metrics

```
Track Daily:
├─ Missing Value Rate: % of nulls in features
│  Alert: If > 5% (was 1% in training)
├─ Outlier Rate: % of extreme values
│  Alert: If > 10% (was 2% in training)
├─ Feature Distribution: Mean, median, std dev
│  Alert: If mean changes by >20%
└─ Class Distribution (imbalance): % fraud vs legitimate
   Alert: If fraud rate changes from 0.1% to 0.05% or 0.2%
```

---

## 13.3 Detecting Model Degradation

### Degradation Patterns

#### Pattern 1: Sudden Drop (System Problem)

```
Timeline:
  Week 1-10: Accuracy = 94% (stable)
  Week 11: Accuracy = 71% (sudden drop!)

Likely Causes:
├─ Bug in production code
├─ Feature pipeline broke
├─ Model file corrupted
├─ Database query wrong
└─ Feature store offline

Diagnosis:
├─ Check deployment logs for errors
├─ Verify features computed correctly
├─ Run model on test set (should still work)
└─ Rollback to previous version if confirmed bug

Action: ROLLBACK IMMEDIATELY
        (restore previous model)
```

#### Pattern 2: Gradual Drift (Data Changed)

```
Timeline:
  Week 1: Accuracy = 94%
  Week 2: Accuracy = 93%
  Week 3: Accuracy = 92%
  Week 4: Accuracy = 90% (trend)

Likely Causes:
├─ User behavior changing
├─ New market segment entered
├─ Competitor activity affecting data
├─ Seasonality effect
├─ Gradual economic change

Diagnosis:
├─ Compare training vs production distributions
├─ Check for new feature values not in training
├─ Analyze error patterns (which users affected?)
└─ Verify model still works on test set

Action: SCHEDULE RETRAIN
        (collect new data, retrain model)
        (usually 1-2 weeks)
```

#### Pattern 3: Seasonal Spike (Expected)

```
Timeline:
  Week 1-13: Accuracy = 94% (stable)
  Week 14: Accuracy = 86% (drop) ← Black Friday
  Week 15: Accuracy = 85% (drop) ← Black Friday continues
  Week 16: Accuracy = 92% (recovery) ← Back to normal

Likely Causes:
├─ Seasonal event (holiday, festival)
├─ Unusual but expected
├─ Temporary change in behavior

Diagnosis:
├─ Check calendar for special events
├─ Compare to same week last year
├─ See if same pattern repeats
└─ Normal spike or unusual?

Action: DOCUMENT & MONITOR
        (create seasonal model variant if large effect)
        (or expand training data with seasonal data)
```

### Statistical Tests for Degradation

```
Test 1: Comparison to Baseline
  Current week accuracy: 90%
  Baseline (training): 94%
  Difference: 4%
  
  Is 4% significant?
  ├─ Statistical test (t-test): p-value = 0.03
  ├─ p < 0.05 means significant (not random)
  └─ Action: Investigate

Test 2: Change Detection
  Week N accuracy: 92%
  Week N-1 accuracy: 93%
  Week N-2 accuracy: 93%
  
  Is this a change or normal variation?
  ├─ Run CUSUM test (cumulative sum)
  ├─ Detects small but consistent changes
  └─ Alert if change detected

Test 3: Kolmogorov-Smirnov Test
  Compare input distributions:
  ├─ Training: Mean = 50k, Std = 15k
  ├─ Production: Mean = 55k, Std = 18k
  ├─ KS test: p-value = 0.0001
  └─ Distributions significantly different!
```

---

## 13.4 Data Drift vs Concept Drift

### Data Drift (Distribution Changed)

**What it is:** Input data distribution changed, but relationship is still valid

```
Example: Fraud Detection

Training Data (2023):
  Average transaction: $500
  Income distribution: 50-200k
  Age distribution: 25-65 years old

Production Data (2024):
  Average transaction: $750 (20% higher!)
  Income distribution: 60-250k (shifted up)
  Age distribution: 20-70 years old

What Happened:
  ├─ Economy grew (everyone spending more)
  ├─ Younger and older users joined
  ├─ But relationship unchanged: high income → less fraud still true
  
Solution: RETRAIN
  ├─ Collect new data with current distributions
  ├─ Model will adapt to new ranges
  ├─ Relationships learned in training still valid
```

### Concept Drift (Relationship Changed)

**What it is:** Relationship between input and output changed fundamentally

```
Example: Loan Default Prediction

Training (2023):
  "High credit score → Will repay"
  (true in stable economy)

Production (2024):
  "High credit score → Will repay"
  (less true in recession!)
  
What Happened:
  ├─ Economic recession hit
  ├─ Even rich people defaulting on loans
  ├─ Job losses, market crashes
  ├─ Learned relationship no longer valid
  
Solution: RETRAIN + FEATURE ENGINEERING
  ├─ Add new features (unemployment rate, market volatility)
  ├─ Collect new data from recession period
  ├─ Model will learn new patterns
```

### How to Distinguish

```
Decision Tree:

Is model accuracy dropping?
├─ YES → Check if input data changed
│        ├─ YES → DATA DRIFT
│        │        (retrain with new data)
│        └─ NO → CONCEPT DRIFT
│                (relationship changed)
│
└─ NO → No problem, monitor normally
```

---

## 13.5 Monitoring Dashboard

### Real-Time Dashboard Example

```
╔════════════════════════════════════════════════════════╗
║           FRAUD DETECTION - LIVE DASHBOARD             ║
╠════════════════════════════════════════════════════════╣
║                                                        ║
║  TODAY'S PERFORMANCE:                                 ║
║  ┌────────────────────────────────────────────┐       ║
║  │ Accuracy:    92% (↓ 2% vs yesterday) ⚠️   │       ║
║  │ Precision:   87% (↓ 3% vs yesterday) ⚠️   │       ║
║  │ Recall:      89% (OK)                     │       ║
║  │ F1 Score:    88% (↓ 2% vs yesterday) ⚠️   │       ║
║  └────────────────────────────────────────────┘       ║
║                                                        ║
║  BUSINESS IMPACT:                                     ║
║  ┌────────────────────────────────────────────┐       ║
║  │ Fraud Loss Today:  $850,000  ✓ OK        │       ║
║  │ False Alarms:      150 users  ⚠️ Up 20%  │       ║
║  │ Avg Investigation: 15 min     ✓ OK        │       ║
║  │ Customer Rating:   4.3/5      ⚠️ Down     │       ║
║  └────────────────────────────────────────────┘       ║
║                                                        ║
║  DATA QUALITY:                                        ║
║  ┌────────────────────────────────────────────┐       ║
║  │ Missing Values:  0.8% (↑ from 0.2%) ⚠️    │       ║
║  │ Outliers:        1.5% (normal)             │       ║
║  │ Feature Drift:   Low (normal)              │       ║
║  │ Distribution:    Stable ✓                  │       ║
║  └────────────────────────────────────────────┘       ║
║                                                        ║
║  SYSTEM HEALTH:                                       ║
║  ┌────────────────────────────────────────────┐       ║
║  │ API Latency:     85ms  ✓ OK                │       ║
║  │ Model Uptime:    99.98%  ✓ OK              │       ║
║  │ Feature Store:   Online  ✓ OK              │       ║
║  │ Last Retrain:    5 days ago                │       ║
║  └────────────────────────────────────────────┘       ║
║                                                        ║
║  ALERTS:                                              ║
║  ┌────────────────────────────────────────────┐       ║
║  │ ⚠️  Precision dropped 3% - investigate    │       ║
║  │ ⚠️  Missing values increased 4x           │       ║
║  │ ⚠️  Customer satisfaction down 5%         │       ║
║  │ ✓   No critical alerts                     │       ║
║  └────────────────────────────────────────────┘       ║
║                                                        ║
╚════════════════════════════════════════════════════════╝
```

### Weekly Trend Chart

```
Accuracy Trend (Last 4 Weeks):

Week 1:  94% ████████████████████
Week 2:  93% ███████████████████
Week 3:  92% ██████████████████
Week 4:  90% ████████████████

Trend: Gradual decline (-1% per week)
Action: Monitor, retrain scheduled for next week
```

---

## 13.6 Alerting & Thresholds

### Alert Levels

```
LEVEL 1: YELLOW ALERT (Investigate)
├─ Performance drops 5-10%
├─ Data distribution shifted slightly
├─ No immediate action needed
├─ Action: Look into what changed
└─ Timeline: Review this week

LEVEL 2: ORANGE ALERT (Schedule Retrain)
├─ Performance drops 10-20%
├─ Clear data drift detected
├─ Model still acceptable, but degrading
├─ Action: Plan retrain for next week
└─ Timeline: Retrain in 3-5 days

LEVEL 3: RED ALERT (Emergency)
├─ Performance drops >20%
├─ Sudden drop (not gradual)
├─ Model unacceptable
├─ Action: Rollback immediately!
└─ Timeline: Revert now, investigate later
```

### Threshold Examples

```
FRAUD DETECTION THRESHOLDS:

Yellow Alert (Investigate):
├─ Accuracy drops below 90% (was 94%)
├─ Precision drops below 85% (was 90%)
├─ False positive rate rises above 3%
└─ Fraud loss exceeds $1.5M/day

Orange Alert (Schedule Retrain):
├─ Accuracy drops below 88%
├─ Precision drops below 82%
├─ False positive rate above 5%
└─ Fraud loss exceeds $2M/day

Red Alert (Emergency Rollback):
├─ Accuracy drops below 85%
├─ Precision drops below 75%
├─ False positive rate above 10%
└─ Fraud loss exceeds $5M/day
```

---

## 13.7 Exam Scenarios

### Scenario 1: Accuracy Dropped 15%

**Question:**
```
Your fraud detection model:
  Test accuracy: 94%
  Deployed 6 months ago
  Production accuracy now: 79%
  
What happened? What do you do?
```

**Answer Framework:**

```
DIAGNOSIS:
1. 15% drop is significant (not random)
2. Gradual over 6 months (not sudden bug)
3. Suggests DATA DRIFT or CONCEPT DRIFT

INVESTIGATION:
Step 1: Check if data changed
  ├─ Compare training data to current production
  ├─ Training: 50% fraud = 0.1%, avg txn = $500
  ├─ Production: fraud = 0.05%, avg txn = $750
  └─ YES! Data distribution shifted

Step 2: Check if relationship still valid
  ├─ Run model on recent data with new labels
  ├─ See if patterns still apply
  ├─ Example: "high income → less fraud" still true?
  └─ YES, relationships still valid → DATA DRIFT

SOLUTION:
Step 1: Schedule retrain (immediate)
  ├─ Collect new data from last 6 months
  ├─ Include new distribution patterns
  ├─ Expected improvement: 5-8%

Step 2: Monitor during retrain
  ├─ Continue using old model
  ├─ Track performance daily
  ├─ No rollback needed (not emergency)

Step 3: After retrain
  ├─ Test new model on holdout data
  ├─ Verify accuracy recovers to >90%
  ├─ Deploy new model
```

### Scenario 2: Sudden Accuracy Drop from 95% to 60%

**Question:**
```
Your model accuracy:
  Week 1-20: 95% (stable)
  Week 21: 60% (sudden!)
  
What happened? What do you do?
```

**Answer:**

```
DIAGNOSIS:
1. Sudden drop = not gradual drift
2. 35% drop = severe problem
3. Likely BUG, not data drift

INVESTIGATION:
Step 1: Identify the change (what happened at week 21?)
  ├─ Check deployment logs (did we deploy something?)
  ├─ Check feature pipeline (did it break?)
  ├─ Check database (did schema change?)
  ├─ Check feature store (is it offline?)
  └─ Found: Feature pipeline updated, bug introduced

Step 2: Verify bug hypothesis
  ├─ Run model on test set (should be 95%)
  ├─ Test still shows 95%
  └─ Confirms: Problem is in feature computation, not model

SOLUTION:
Step 1: ROLLBACK IMMEDIATELY
  ├─ Revert to previous model version
  ├─ Restore previous feature pipeline
  ├─ Redeploy within 30 minutes
  └─ Accuracy should jump back to 95%

Step 2: Fix the bug
  ├─ Investigate what changed in deployment
  ├─ Fix the bug in test environment
  ├─ Thoroughly test before redeployment

Step 3: Prevent future incidents
  ├─ Add feature quality checks before serving
  ├─ Canary deploy (test on 1% traffic first)
  ├─ Monitor immediately after deployment
```

### Scenario 3: Performance Fine But Customers Unhappy

**Question:**
```
Your recommendation system:
  Accuracy: 92% (unchanged)
  Precision: 89% (unchanged)
  Recall: 94% (unchanged)
  
But: Customer satisfaction dropped 20%
     Users complaining: "Same recommendations every day"
     Usage dropped 15%

What's the problem?
```

**Answer:**

```
DIAGNOSIS:
Model metrics are GOOD, but business metrics are BAD
This means: MODEL accuracy ≠ USER satisfaction

LIKELY PROBLEMS:
1. Diversity Issue
   ├─ Model always recommends top 10 popular items
   ├─ Accuracy high (popular = relevant)
   ├─ But boring → users unhappy

2. Cold-start Problem
   ├─ New users getting poor recommendations
   ├─ Algorithm requires history
   ├─ New users frustrated

3. Echo Chamber
   ├─ Recommending similar items
   ├─ User watches romance → recommend all romance
   ├─ Limited exploration

SOLUTION:
Add diversity metric:
├─ Track % of unique recommendations
├─ Track % of new/discovery recommendations
├─ Track user session length

Modify algorithm:
├─ Blend popularity + diversity (80% personalized, 20% exploration)
├─ For new users: use content-based recommendations first
├─ Gradually personalize as we learn preferences

Monitor business metrics:
├─ Customer satisfaction ✓ (should improve)
├─ Usage/engagement ✓ (should improve)
├─ Accuracy might drop 2-3% (acceptable tradeoff)
```

---

## 13.8 Key Takeaways

### Core Concept

**Runtime evaluation** is not optional — it's critical for production success

```
Model Performance != Business Success

Need BOTH:
├─ Model metrics (accuracy, precision, recall)
└─ Business metrics (revenue, satisfaction, usage)

Both can tell different stories!
```

### Monitoring Checklist

Before deploying any model:

- [ ] Define success metrics (model + business)
- [ ] Set alert thresholds for each metric
- [ ] Create monitoring dashboard
- [ ] Plan retrain frequency
- [ ] Identify rollback strategy
- [ ] Test on-call procedures
- [ ] Document investigation process
- [ ] Set up automated alerts

### Decision Tree for Degradation

```
Is performance dropping?
├─ YES (sudden) → Check for bugs → Rollback if confirmed
├─ YES (gradual) → Check for drift → Schedule retrain
└─ NO → Continue normal monitoring
```

### Production Reality

```
✗ Perfect model in lab
✗ Deploy once and forget
✗ Monitor only accuracy

✓ Good model that degrads slowly
✓ Monitor continuously
✓ Retrain frequently
✓ Track business impact
✓ Have rollback plan
```

