# Session 8: Feature Stores (SIMPLIFIED)

> BITS Pilani — **SS ZG662: Introduction to AI Systems** — Instructor: Chandrasekhar Anantrama
>
> **Easy-to-understand guide with real examples (not technical jargon)**

---

## Table of Contents

- [8.1 What is a Feature Store?](#81-what-is-a-feature-store)
- [8.2 Offline vs Online Features](#82-offline-vs-online-features)
- [8.3 Training vs Serving Problem](#83-training-vs-serving-problem)
- [8.4 Real Examples](#84-real-examples)
- [8.5 Exam Scenarios](#85-exam-scenarios)

---

## 8.1 What is a Feature Store?

### Simple Definition

A **feature store** is a centralised system that stores, manages, and serves ML features. It ensures that the same features used during model training are also available during model serving (prediction time).

> **Analogy:** Think of a feature store like a **central kitchen** in a restaurant chain. Every branch gets the same pre-cut vegetables, same sauces, same marinades — prepared centrally and delivered fresh. Without the central kitchen, each branch would prepare things differently, leading to inconsistent food.
>
> In ML: Without a feature store, the training pipeline computes features one way and the serving pipeline computes them differently — causing bugs and accuracy drops.

### Why Do We Need Feature Stores?

| Problem Without Feature Store | How Feature Store Solves It |
|---|---|
| **Training-serving skew:** Features computed differently in training vs serving | Feature store is the single source of truth — same feature definition everywhere |
| **Duplicate work:** 5 teams each building the same "user_avg_spend" feature | Feature store shares features across teams. Compute once, use everywhere. |
| **Slow feature serving:** Computing features on-the-fly takes too long for real-time predictions | Feature store pre-computes and caches features for instant retrieval |
| **No feature discovery:** Data scientists don't know what features exist | Feature store has a catalog — browse, search, and reuse features |
| **No versioning:** Feature definitions change, breaking models | Feature store versions features. Model v1 uses feature_v1, model v2 uses feature_v2. |

### What Does a Feature Store Do?

```
Raw Data Sources
  ↓
Feature Store:
  ├─ COMPUTE: Transform raw data into features
  ├─ STORE: Save features for later use
  ├─ SERVE: Provide features fast when needed
  ├─ VERSION: Track which version of feature is used
  └─ CATALOG: Show what features are available
  ↓
Used by:
  ├─ Model Training (offline)
  └─ Model Serving/Prediction (online)
```

### Real Example: Netflix Recommendation

**Situation:** Netflix wants to recommend movies

**Without Feature Store:**
```
Training job:
  Compute: avg_watch_time_30d = SUM(watch_times)/30
  Run at: Nightly
  Storage: Training dataset

Serving (real-time recommendation):
  Compute: avg_watch_time_30d = ...
  By who: Recommendation service
  Problem: Different computation! Training used SUM, serving uses different logic
  Result: Model trained on one thing, serves another
```

**With Feature Store:**
```
Feature Store:
  ├─ ONCE: Define feature "avg_watch_time_30d"
  ├─ COMPUTE: Compute every night
  ├─ STORE: Store in feature store
  └─ SERVE: Both training and serving use SAME computation
  
Result: Consistent, no bugs, faster serving
```

---

## 8.2 Offline vs Online Features

### The Two Modes of Feature Serving

| Aspect | Offline Features | Online Features |
|---|---|---|
| **When computed** | In batch (nightly, hourly) | In real-time (every second) |
| **What they represent** | Historical summaries | Current state |
| **Speed requirement** | Can wait minutes | Must deliver in <1ms |
| **Storage location** | Data warehouse (BigQuery) | Cache (Redis, database) |
| **Used for** | Model training, batch predictions | Real-time predictions |
| **Example** | "User spent $500 last 30 days" | "User is online RIGHT NOW" |

### Offline Features (Used for Training)

**What:** Historical aggregations computed once per day (usually at night)

**Examples:**
```
Feature: user_total_purchases_30d
├─ Computed: Nightly at 2 AM
├─ Logic: "How much did this user spend in last 30 days?"
├─ Storage: Data warehouse
├─ Used by: Training models

Feature: restaurant_avg_rating
├─ Computed: Nightly
├─ Logic: "What's the average rating for this restaurant?"
├─ Storage: Data warehouse
├─ Used by: Training restaurant recommendation models

Feature: account_age_days
├─ Computed: Nightly
├─ Logic: "How many days has this account existed?"
├─ Storage: Data warehouse
├─ Used by: Training fraud detection models
```

**Advantage:** Cheap (compute once, use many times)  
**Disadvantage:** Data is 1 day stale

### Online Features (Used for Real-Time Predictions)

**What:** Latest values, updated continuously, served instantly

**Examples:**
```
Feature: user_currently_online
├─ Computed: Real-time (whenever user logs in/out)
├─ Logic: "Is user online right now? YES/NO"
├─ Storage: Cache (Redis)
├─ Used by: Real-time personalization

Feature: user_last_5_items_viewed
├─ Computed: Real-time (whenever user views item)
├─ Logic: "What were the last 5 items this user looked at?"
├─ Storage: Cache
├─ Used by: Real-time recommendations

Feature: current_server_load
├─ Computed: Real-time (every second)
├─ Logic: "How many requests are we handling right now?"
├─ Storage: Cache
├─ Used by: Routing decisions
```

**Advantage:** Always fresh, real-time  
**Disadvantage:** Expensive to compute every time

### Offline Feature Example: Netflix

Netflix computes every night:
```
user_id: 12345
├─ avg_watch_time_last_7_days: 2.3 hours
├─ total_movies_watched_all_time: 150
├─ preferred_genre: ACTION
├─ avg_rating_given: 4.2 stars
└─ days_since_last_watch: 2 days

Stored in data warehouse
Next morning → Used for training recommendation models
```

### Online Feature Example: Netflix

When user opens Netflix app:
```
user_id: 12345
├─ user_currently_online: YES
├─ device_type: MOBILE
├─ network_speed: FAST
├─ time_since_last_visit: 2 hours
└─ current_trending_genres: [ACTION, THRILLER, COMEDY]

Served in <100ms from cache
Used for: Real-time recommendations, what shows to display first
```

---

## 8.3 Training vs Serving Problem

### The Problem

Models are trained on **one version of features**, but served with **different version**.

**Real disaster:**

```
TRAINING DAY:
  Feature: user_total_purchases = COUNT all purchases ever
  Result: User 123 = 50 purchases
  Model learns: "50 purchases → Likely loyal customer"

SERVING TIME:
  Feature computed differently: user_total_purchases = COUNT purchases last 90 days
  Result: User 123 = 2 purchases (old data got archived)
  Model sees: "2 purchases" and predicts "New customer"
  
Result: WRONG PREDICTION! Same user, different features!
```

### How This Happens

```
Training Pipeline:
  Data Engineer writes SQL: SELECT COUNT(*) FROM all_purchases
  ↓
  Feature computed, stored in training dataset
  ↓
  Model trained on these features

Serving Pipeline:
  Software Engineer writes different SQL: SELECT COUNT(*) FROM purchases_last_90d
  ↓
  Feature served to prediction API
  ↓
  Model sees different features
  
Result: TRAINING-SERVING SKEW (mismatch)
```

### How Feature Store Solves It

```
Feature Store:
  ONCE: Define "user_total_purchases"
        └─ SQL: SELECT COUNT(*) FROM all_purchases WHERE user_id = ?

Training:
  Uses: Feature store's SQL
  Feature: 50 purchases

Serving:
  Uses: Same feature store SQL
  Feature: 50 purchases
  
Result: PERFECT MATCH! No skew!
```

### Why This Is Critical

```
Scenario: Recommendation system

Without feature store:
  Model trained: User history = [Movie A, Movie B, Movie C]
  Model serving: User history = [Movie A] (different query!)
  Result: Model recommends things user already watched!
  User deletes app → Loss!

With feature store:
  Model trained: User history = [Movie A, Movie B, Movie C]
  Model serving: User history = [Movie A, Movie B, Movie C] (SAME)
  Result: Model recommends new movies → User watches more!
  Retention increases!
```

---

## 8.4 Real Examples

### Example 1: Uber Prediction (ETA Estimation)

**Goal:** Predict how long a ride will take

**Features needed:**
```
Offline features (computed nightly):
├─ avg_trip_duration_on_route_30d: "Average time on this route over 30 days"
├─ avg_traffic_weekday_hour: "Average traffic at this time, day of week"
├─ driver_avg_speed: "Average speed of this driver"
└─ route_complexity: "Is this route in city? Highway? Rural?"

Online features (computed real-time):
├─ current_traffic_level: "Traffic RIGHT NOW"
├─ weather_current: "Current weather conditions"
├─ driver_current_location: "Where is driver right now"
└─ surge_pricing_active: "Are we in surge pricing? YES/NO"

Combined for prediction:
  Trip duration = f(offline_features, online_features, model)
  Result: "ETA: 12 minutes"
```

### Example 2: Fraud Detection

**Goal:** Detect fraudulent credit card transactions

**Offline features:**
```
├─ user_avg_transaction_amount_30d: "Average amount per transaction"
├─ user_total_transactions_30d: "Number of transactions last 30 days"
├─ user_country_history: "What countries has user transacted in?"
└─ merchant_fraud_rate: "What % of transactions at this merchant are fraud?"
```

**Online features:**
```
├─ transaction_amount: "How much is THIS transaction"
├─ transaction_location: "Where is THIS transaction happening"
├─ time_since_last_transaction: "Minutes since user's last transaction"
└─ device_matches_usual: "Is this the device user usually uses?"
```

**Fraud check:**
```
If transaction_amount > (user_avg_transaction_amount * 5) → FLAG
If transaction_location != user_country_history → FLAG
If time_since_last_transaction < 5 minutes AND different_location → FLAG
...
Result: Risk score 0-100 → If >80, block transaction
```

### Example 3: Food Delivery App

**Goal:** Recommend restaurants to user

**Offline features:**
```
├─ user_favorite_cuisines: "What cuisines has user ordered before"
├─ restaurant_avg_rating: "What's the average rating"
├─ restaurant_avg_delivery_time: "How long does delivery take"
└─ user_spending_pattern: "Does user prefer cheap or premium?"
```

**Online features:**
```
├─ user_current_location: "Where is user right now"
├─ restaurant_distance: "How far is restaurant"
├─ restaurant_current_wait_time: "How many orders are waiting"
├─ restaurant_is_open: "Is restaurant open right now"
└─ current_promotions: "What discounts are active"
```

---

## 8.5 Exam Scenarios

### Scenario 1: Why Model Accuracy Dropped After Deployment

**Situation:**
```
Training: Model achieved 92% accuracy
Deployment: Real-world accuracy dropped to 71%
Question: Why?
```

**Answer Framework:**

Likely causes (check in order):
1. **Training-Serving Skew:** Features computed differently?
   - Training SQL: `SELECT COUNT(*) FROM all_transactions`
   - Serving SQL: `SELECT COUNT(*) FROM transactions_last_90d` ← Different!

2. **Data Drift:** World changed?
   - Model trained on 2023 customer behavior
   - 2024 customers are different

3. **Missing Online Features:** Features can't be computed at serving time?
   - Training: Used feature "user_country" (from database)
   - Serving: This data not available in real-time cache

4. **Feature Staleness:** Offline features too old?
   - Training: Used today's features
   - Serving: Using yesterday's features

**Solution:** Use Feature Store!
- Define features once
- Both training and serving use same definition
- No skew!

### Scenario 2: Feature Engineering for New Model

**Situation:**
```
Your company built 50 features for one recommendation model.
Now you need to build a different recommendation model.
Do you rebuild the 50 features again?
```

**Answer:**
```
NO! Use Feature Store:

Step 1: Look in feature store catalog
        "User's favorite genres" ← Feature 1 already exists!
        "Restaurant's average rating" ← Feature 2 already exists!

Step 2: Reuse existing features
        New model uses same features as old model
        
Benefit:
  ✓ 90% faster development
  ✓ No duplication
  ✓ Same features = less drift risk
  ✓ Sharing knowledge across teams
```

### Scenario 3: Real-Time vs Batch Features

**Situation:**
```
You're building a fraud detection model.
Which features should be computed in real-time (online)?
Which should be computed nightly (offline)?

A. All online (real-time)
B. All offline (nightly)  
C. Mix of both
```

**Answer: C (Mix of both)**

**Reasoning:**
```
Online features (real-time):
  ├─ transaction_amount ← Changes every transaction
  ├─ transaction_location ← Current location
  ├─ device_matches_usual ← Check now
  └─ time_since_last_transaction ← Check now
  
  Why: These change constantly, need current values

Offline features (nightly):
  ├─ user_avg_transaction_amount_30d ← Doesn't change much
  ├─ user_country_history ← Relatively stable
  ├─ merchant_fraud_rate ← Changes slowly
  └─ account_age_days ← Only changes once/day
  
  Why: These are stable, expensive to compute continuously

Result:
  Real-time: Check 4 fast features instantly
  + Nightly: Use 10 offline features from cache
  = Complete fraud check in <1ms
```

---

## 8.6 Key Takeaways

### What is a Feature Store?

A system that:
1. **Computes** features from raw data
2. **Stores** them for later use
3. **Serves** them consistently to training and serving
4. **Versions** features so models are reproducible
5. **Catalogs** features so teams can discover and reuse

### Why It Matters

- **Training-serving skew:** No more bugs from inconsistent features
- **Code reuse:** Compute features once, use everywhere
- **Speed:** Pre-computed features serve predictions faster
- **Governance:** Know exactly which features each model uses
- **Collaboration:** Teams share features instead of rebuilding

### Decision: Online vs Offline

| Use Online (Real-time) | Use Offline (Nightly) |
|---|---|
| Features that change constantly | Features that are stable |
| Must be fresh | Can be 1 day old |
| Small amount of data | Can be large aggregations |
| Examples: location, device, time | Examples: user history, averages |

### Exam Checklist

Before answering feature store questions:
- [ ] Is there training-serving skew? (Different feature computation?)
- [ ] Are features fresh enough? (Online? Offline?)
- [ ] Could this be solved by a feature store?
- [ ] What features are needed for this use case?
- [ ] Should feature be online (real-time) or offline (nightly)?

