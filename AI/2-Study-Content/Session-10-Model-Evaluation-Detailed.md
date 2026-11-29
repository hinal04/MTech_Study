# Session 10: Model Evaluation (SIMPLIFIED)

> BITS Pilani — **SS ZG662: Introduction to AI Systems** — Instructor: Dr. Minati Rath
>
> **Easy-to-understand guide with real examples (not technical jargon)**

---

## Table of Contents

- [10.1 Why Model Evaluation Matters](#101-why-model-evaluation-matters)
- [10.2 Classification Metrics (Binary Choice Problems)](#102-classification-metrics-binary-choice-problems)
- [10.3 Classification Metrics (Multi-class)](#103-classification-metrics-multi-class)
- [10.4 Regression Metrics (Number Prediction)](#104-regression-metrics-number-prediction)
- [10.5 Ranking Metrics (Ordering Problems)](#105-ranking-metrics-ordering-problems)
- [10.6 Train vs Test vs Validation](#106-train-vs-test-vs-validation)
- [10.7 Real-World Challenges](#107-real-world-challenges)
- [10.8 Exam Scenarios](#108-exam-scenarios)

---

## 10.1 Why Model Evaluation Matters

### The Problem

```
Your model says: "92% accuracy"

But is it GOOD?
  ├─ 92% good for detecting cancer? NO (must be 99%+)
  ├─ 92% good for recommending movies? YES (great!)
  ├─ 92% good for fraud detection? NO (must catch all)
  └─ 92% good for email classification? YES (acceptable)
```

**Same number, completely different meanings depending on use case!**

### Model Evaluation Answers

**Core questions:**
1. **Does model make correct predictions?** (Accuracy)
2. **For wrong predictions, what kind of mistakes?** (Precision vs Recall)
3. **Which mistakes are costly?** (Business impact)
4. **Is model better than baseline?** (Comparison)
5. **Will model work on new data?** (Generalization)

---

## 10.2 Classification Metrics (Binary Choice Problems)

### Scenario: Fraud Detection

**Two possible outcomes:**
- Transaction is FRAUD
- Transaction is LEGITIMATE

**What can the model do?**
```
ACTUAL        | Model Says FRAUD  | Model Says LEGITIMATE
FRAUD         | ✓ Correct (TP)   | ✗ MISSED (FN)
LEGITIMATE    | ✗ FALSE ALARM (FP)| ✓ Correct (TN)
```

Where:
- **TP** = True Positive (caught fraud correctly)
- **FN** = False Negative (missed fraud)
- **FP** = False Positive (blocked legitimate transaction)
- **TN** = True Negative (let legitimate through correctly)

### Metric 1: Accuracy

**Simple:** "Out of 100 transactions, how many did model get right?"

```
Accuracy = (TP + TN) / (TP + TN + FP + FN) × 100%

Example:
  TP = 80 (caught 80 frauds correctly)
  TN = 9900 (let 9900 legitimate through)
  FP = 10 (wrongly blocked 10 legitimate)
  FN = 10 (missed 10 frauds)
  
  Accuracy = (80 + 9900) / 10000 = 99%
```

**Problem:** With 1 fraud per 1000 transactions, even stupid model that says "all legitimate" gets 99.9% accuracy!

**When to use:** When fraud and legitimate are roughly equally common

### Metric 2: Precision

**Question:** "When model says FRAUD, how often is it actually fraud?"

```
Precision = TP / (TP + FP) × 100%

Interpretation:
  ├─ 80% precision = "80% of transactions I blocked were actually fraudulent"
  └─ 20% were false alarms (blocked legitimate users by mistake)

Example from above:
  Precision = 80 / (80 + 10) = 88.9%
  
  Meaning: "My fraud detector blocks a lot of legitimate users"
```

**Use when:** Cost of false alarms is high
- Example: Blocking a customer's card costs customer trust
- Low precision = Angry customers = Lost business

### Metric 3: Recall

**Question:** "Out of all fraud transactions, how many did model catch?"

```
Recall = TP / (TP + FN) × 100%

Interpretation:
  ├─ 80% recall = "I catch 80% of fraud"
  └─ 20% fraud slips through

Example from above:
  Recall = 80 / (80 + 10) = 88.9%
  
  Meaning: "10 frauds get through my filter"
```

**Use when:** Cost of missing fraud is high
- Example: Missed fraud = Customer loses money, bank liable
- Low recall = Fraud losses = Huge problem

### Metric 4: F1 Score

**Problem:** High precision OR high recall alone is not enough

```
Good fraud detector needs BOTH:
  ├─ HIGH PRECISION (don't block innocent users)
  └─ HIGH RECALL (catch fraudsters)

F1 combines them:
  F1 = 2 × (Precision × Recall) / (Precision + Recall)
  
Example: If Precision = 90%, Recall = 85%
  F1 = 2 × (0.9 × 0.85) / (0.9 + 0.85) = 87.3%
```

**Use when:** You need balance between precision and recall

### Decision: Which Metric to Use?

| Scenario | Best Metric | Why |
|----------|------------|-----|
| **Fraud Detection** | Recall (catch all fraud) | Missing fraud = huge loss |
| **Email Spam** | Precision (avoid false flags) | False flagging = user annoyance |
| **Medical Diagnosis** | Recall (catch all diseases) | Missing disease = death |
| **Product Recommendation** | Precision (show relevant items) | Bad recommendations = user unhappy |
| **Search Results** | Precision (top results relevant) | Irrelevant results = waste time |
| **Resume Screening** | Recall (don't miss talent) | Missing good candidate = loss |

### Confusion Matrix (Visual Summary)

```
                  Predicted FRAUD  |  Predicted LEGIT
Actual FRAUD      TP = 80          |  FN = 10 (MISSED)
Actual LEGIT      FP = 10 (FALSE)  |  TN = 9900

Accuracy:   (80 + 9900) / 10000 = 99.0%
Precision:  80 / (80 + 10) = 88.9%  "Of predicted fraud, 88.9% correct"
Recall:     80 / (80 + 10) = 88.9%  "Of actual fraud, caught 88.9%"
```

---

## 10.3 Classification Metrics (Multi-class)

### Scenario: Email Classification

**Three possible outcomes:**
- Email is SPAM
- Email is IMPORTANT
- Email is NORMAL

**Metrics:**

| Email Type | Precision | Recall | Meaning |
|-----------|-----------|--------|---------|
| **SPAM** | 95% | 85% | "95% of emails I mark spam ARE spam" / "I catch 85% of spam" |
| **IMPORTANT** | 88% | 92% | "88% of emails I mark important ARE important" / "I catch 92% of important emails" |
| **NORMAL** | 91% | 89% | "91% are actually normal" / "I catch 89% of normal emails" |

**Overall:**
- **Macro Average:** (95 + 88 + 91) / 3 = 91.3% (all classes equally important)
- **Weighted Average:** Weighted by number of emails of each type

### When to Use

**Use for:** Problems with 3+ categories

**Examples:**
- Sentiment: Positive, Neutral, Negative
- Intent: Purchase, Question, Complaint, Feedback
- Document type: Invoice, Receipt, Contract, Report

---

## 10.4 Regression Metrics (Number Prediction)

### Scenario: Price Prediction

**Task:** Predict house price. Actual: ₹50 lakh. Model predicts: ₹51 lakh

**Metrics:**

#### Metric 1: Mean Absolute Error (MAE)

```
Average of |Actual - Predicted|

Example:
  House 1: Actual 50L, Predicted 51L → Error = 1L
  House 2: Actual 60L, Predicted 59L → Error = 1L
  House 3: Actual 70L, Predicted 68L → Error = 2L
  
  MAE = (1 + 1 + 2) / 3 = 1.33L
  
Interpretation: "On average, model is off by ₹1.33 lakh"
```

**When to use:** When you care about average error

#### Metric 2: Root Mean Squared Error (RMSE)

```
Similar to MAE but penalizes large errors more

Example (same as above):
  RMSE = √((1² + 1² + 2²) / 3) = √(6/3) = 1.41L
  
Why higher than MAE? Because it squares errors first,
so large errors (like 2L) are penalized more
```

**When to use:** When you want to avoid occasional huge errors

#### Metric 3: R² Score (R-squared)

```
Percentage of variance explained by model (0 to 100%)

R² = 1 - (Prediction Error / Average Error if Always Guessed Mean)

Example:
  Average house price = 60L
  
  Stupid model: Always predict 60L
    Error = √((50-60)² + (60-60)² + (70-60)²) = 7.07L
  
  Your model: Predict 51L, 59L, 68L
    Error = 1.41L
  
  R² = 1 - (1.41 / 7.07) = 80%
  
Interpretation: "My model explains 80% of price variation"
```

**When to use:** To compare models. R² = 100% = perfect, R² = 0% = no better than guessing

### Decision: Which Metric for Regression?

| Scenario | Best Metric | Why |
|----------|------------|-----|
| **Price Prediction** | R² | Want to know how much variation explained |
| **Delivery Time** | MAE | Average error matters most |
| **Stock Price** | RMSE | Big errors very costly |
| **Model Comparison** | R² | Easy to compare models |

---

## 10.5 Ranking Metrics (Ordering Problems)

### Scenario: Search Results

**Task:** Google shows 10 results. User clicks on result #3.

**Problem:** Accuracy doesn't work (there are 1000s of possible orderings)

### Metric 1: Mean Reciprocal Rank (MRR)

```
Where is the first correct result?

Example:
  Query 1: Correct result at position 2 → Score = 1/2 = 0.5
  Query 2: Correct result at position 1 → Score = 1/1 = 1.0
  Query 3: Correct result at position 5 → Score = 1/5 = 0.2
  
  MRR = (0.5 + 1.0 + 0.2) / 3 = 0.57
  
Interpretation: "On average, correct result at position 1.75 (1/0.57)"
```

**Use when:** User finds item by clicking first relevant result

### Metric 2: NDCG (Normalized Discounted Cumulative Gain)

```
How well are results ranked?

Considers:
  ├─ Position (top results better)
  ├─ Relevance (some results more relevant than others)
  └─ Comparison to perfect ranking

NDCG = 60% means "My ranking is 60% as good as perfect ranking"

Example:
  Perfect ranking: [Very Relevant, Relevant, Somewhat Relevant, ...]
  My ranking:      [Relevant, Very Relevant, Somewhat Relevant, ...]
  
  NDCG = 95% (pretty close to perfect, but slightly off order)
```

**Use when:** Multiple results have different relevance levels

### Metric 3: Precision@K

```
"Out of top K results, how many are relevant?"

Example:
  Precision@5 = "Out of top 5 results, 4 are relevant" = 80%
  Precision@10 = "Out of top 10 results, 7 are relevant" = 70%
```

**Use when:** Users only look at top few results

---

## 10.6 Train vs Test vs Validation

### The Split

```
All Data
  ↓
├── 60% → Training Data (model learns from this)
├── 20% → Validation Data (model checks itself during development)
└── 20% → Test Data (final evaluation, never shown to model)

Golden Rule: Test data must be completely hidden from model!
```

### Training Data

**What it does:** Model learns from this data

```
Example (10 emails):
  Email 1: "FREE MONEY" → SPAM ← Model sees this
  Email 2: "Meeting 3pm" → LEGIT ← Model sees this
  ...
  Email 10: "Confirm receipt" → LEGIT ← Model sees this

Model learns: "FREE → SPAM" and "Meeting → LEGIT"
```

### Validation Data

**What it does:** During development, check "Am I overfitting?"

```
Example (10 new emails):
  Email 11: "FREE OFFER" → Predict: SPAM ✓ Correct!
  Email 12: "FREE MEETING" → Predict: SPAM ✗ Wrong! (but word "meeting" in training)
  
If performance on validation data is much worse than training,
→ Model is overfitting
→ Solution: Simplify model, add more training data
```

### Test Data

**What it does:** Final evaluation "Will this work in real world?"

```
Example (10 final emails):
  Email 21: "Limited Time" → Predict: SPAM ✓
  Email 22: "Call me today" → Predict: LEGIT ✓
  ...
  
Test accuracy = 95%
  
This is REAL accuracy if model is deployed!
```

### Why Three Splits?

```
Training Only → Overfitting risk
  "Model memorized training data, doesn't generalize"

Training + Test Only → Can't diagnose problems
  "Model does badly on test, but why? Overfitting? Too simple? Bad features?"

Training + Validation + Test → Complete picture
  Compare:
    Training accuracy: 98% (model learned)
    Validation accuracy: 92% (slight overfitting)
    Test accuracy: 90% (real-world performance)
```

---

## 10.7 Real-World Challenges

### Challenge 1: Class Imbalance

**Problem:** 1 in 1000 is fraud

```
Stupid model: Always say "LEGITIMATE"
  Accuracy: 999/1000 = 99.9%
  Recall: 0% (caught 0 frauds)
  
Your model:  Catches 90% of fraud, blocks 2% of legitimate
  Accuracy: 889.1/1000 = 88.9%
  Recall: 90%
  
Problem: Stupid model has higher accuracy, but is useless!
```

**Solution:** Don't use accuracy for imbalanced problems. Use Precision + Recall.

### Challenge 2: Different Costs for Errors

**Example: Medical Diagnosis**

```
Disease detection:
  ├─ False Negative (miss disease): Patient dies → VERY COSTLY
  ├─ False Positive (false alarm): Patient gets second test → CHEAP
  
Result: Optimize for RECALL (catch all disease), accept lower precision
```

**Example: Spam Detection**

```
Email spam:
  ├─ False Positive (block legit email): User misses important email → BAD
  ├─ False Negative (spam gets through): User deletes it → OKAY
  
Result: Optimize for PRECISION (don't block legit), accept lower recall
```

### Challenge 3: Metric Gaming

**Problem:** Optimizing metric doesn't optimize business

```
Recommendation system:
  Metric: Precision = 95% (shows relevant items)
  But: Always shows same 10 popular items (boring)
       Users leave app even though precision is high
  
Solution: Add diversity metric
  "Show relevant items AND variety"
```

### Challenge 4: Offline vs Online Performance

```
Offline (test data):
  Accuracy: 92%

Online (real users):
  Accuracy: 71%

Why different?
  ├─ Test data is static, real world changes (data drift)
  ├─ Online has different data distribution than test
  ├─ User behavior different than training data
  └─ Real-time features missing or stale
```

---

## 10.8 Exam Scenarios

### Scenario 1: Which Metric to Report?

**Question:** "Medical AI detects cancer. What should we report?"

**Analysis:**
```
Options:
A. Accuracy: 95%
B. Precision: 92%
C. Recall: 98%
D. F1 Score: 95%

Best answer: C. Recall: 98%

Why:
  ├─ False Negative (miss cancer) → Patient dies → VERY COSTLY
  ├─ False Positive (false alarm) → Patients get more tests → MANAGEABLE
  └─ Must optimize for RECALL (catch all disease)
  
Acceptable answer: Report all metrics, but emphasize recall
```

### Scenario 2: Why Test Accuracy Different From Training?

**Scenario:**
```
Training accuracy: 98%
Test accuracy: 72%

What happened?
```

**Answer Framework:**

Likely causes (check in order):

1. **Overfitting:** Model memorized training data
   - Fix: Simplify model, add regularization, more training data

2. **Data Drift:** Test data distribution is different
   - Training: Old customer data (2023)
   - Test: New customer data (2024)
   - Fix: Retrain with new data

3. **Wrong Train-Test Split:** Test leak during training
   - Fix: Ensure test data was never shown to model during training

4. **Different Feature Computation:** Train used different features than test
   - Fix: Use feature store to ensure consistency

5. **Model Degradation:** Model was fine before, test shows it got worse
   - Fix: Check if hyperparameters changed, dependencies changed

### Scenario 3: Precision vs Recall Trade-off

**Question:**
```
Your fraud model:
  Option A: 95% Precision, 60% Recall (rarely blocks legitimate users)
  Option B: 70% Precision, 95% Recall (catches almost all fraud)
  
Which to choose?
```

**Answer:**

Depends on business:
```
Option A good if:
  ├─ False alarms are VERY costly (angry customers)
  ├─ It's okay if some fraud slips through
  └─ Example: Premium customers who leave if blocked

Option B good if:
  ├─ Fraud loss is VERY costly (company loses money)
  ├─ False alarms are acceptable
  └─ Example: Accounts where fraud = major loss

Decision: Analyze costs
  Cost of false positive (block legit) = $100
  Cost of false negative (allow fraud) = $10,000
  
  Option A: 100 false+ × $100 + 60 frauds × $10,000 = $610,000
  Option B: 1 fraud × $10,000 + 300 false+ × $100 = $40,000
  
  Choose Option B (lower total cost)
```

### Scenario 4: Creating Test Set

**Question:**
```
You have data from January to December.
How should you split for train-test?

A. Random split (60% train, 40% test)
B. Temporal split (Jan-Sep train, Oct-Dec test)
C. Stratified split (maintain class distribution)
```

**Answer: B. Temporal split (depends on use case)**

```
If predicting future behavior:
  ├─ WRONG: Random split
  │  Problem: Future data in training set
  │  Result: Model seems good in test, fails in production
  │
  └─ CORRECT: Temporal split
     Problem: Model trained on past, tested on future
     Result: Realistic performance estimate

If static classification:
  ├─ CORRECT: Random split with stratification
  │  Ensures train and test have same class distribution
  │
  └─ MAY BE WRONG: Temporal split
     If past and future are truly similar
```

---

## 10.9 Key Takeaways

### Core Metrics

| Problem Type | Use | Metric |
|--------------|-----|--------|
| **Binary Classification** | "Catch fraud" | Recall |
| **Binary Classification** | "Block spam" | Precision |
| **Binary Classification** | "Balanced" | F1 or ROC-AUC |
| **Multi-class** | "Email type" | Macro F1 or Weighted F1 |
| **Regression** | "Price prediction" | R² or RMSE |
| **Ranking** | "Search results" | NDCG or MRR |

### Evaluation Workflow

```
Step 1: Choose metric based on BUSINESS GOAL
        (not based on what's easiest to compute)

Step 2: Split data into train, validation, test
        (maintain temporal order if relevant)

Step 3: Train model on training data
        
Step 4: Tune hyperparameters using validation data
        
Step 5: Report final performance on TEST data
        (never adjust model based on test results!)

Step 6: Monitor performance in production
        (accuracy may drop due to data drift)
```

### Exam Checklist

Before answering evaluation questions:
- [ ] What is the business goal? (What mistakes are costly?)
- [ ] What metric aligns with this goal?
- [ ] Is there class imbalance? (Use precision/recall, not accuracy)
- [ ] Is there temporal component? (Use temporal split, not random)
- [ ] Are train and test distributions same? (Check for data drift)
- [ ] Could model be overfitting? (Compare train vs test vs validation)

