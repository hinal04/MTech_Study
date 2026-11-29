# Session 11: Transfer Learning (SIMPLIFIED)

> BITS Pilani — **SS ZG662: Introduction to AI Systems** — Instructor: Dr. Minati Rath
>
> **Easy-to-understand guide with real examples (not technical jargon)**

---

## Table of Contents

- [11.1 What is Transfer Learning?](#111-what-is-transfer-learning)
- [11.2 Why Use Pretrained Models](#112-why-use-pretrained-models)
- [11.3 Feature Extraction vs Fine-Tuning](#113-feature-extraction-vs-fine-tuning)
- [11.4 When to Use Each Approach](#114-when-to-use-each-approach)
- [11.5 Real-World Examples](#115-real-world-examples)
- [11.6 Domain Shift (When World Changes)](#116-domain-shift-when-world-changes)
- [11.7 Exam Scenarios](#117-exam-scenarios)

---

## 11.1 What is Transfer Learning?

### Simple Definition

**Transfer learning** = Using a model trained on one task/dataset and adapting it for a new task/dataset.

> **Analogy:** Learning to ride a bicycle helps you learn to ride a motorcycle.
> - Both require balance
> - Both use handles and pedals
> - You don't start from zero on the motorcycle
> - You adapt what you know about bicycles
>
> In ML: Learning to identify cats helps identify tigers (similar visual features)

### The Big Idea

```
Traditional Learning:
  Task A: Collect 10,000 images of tigers
          Train model from scratch
          Takes months, costs $100K
          
Transfer Learning:
  Source Task: Model already trained to identify cats (10 million images)
  Target Task: Adapt model for tigers
  Time: Weeks
  Cost: $5K
  
Result: Same quality, 1/20th cost and time!
```

### Where Transfer Learning Applies

✓ **Image Recognition**
  - Pretrained on millions of images (ImageNet)
  - Adapt for: Medical imaging, satellite photos, manufacturing

✓ **Natural Language Processing**
  - Pretrained on billions of text (Wikipedia, books)
  - Adapt for: Sentiment analysis, document classification, Q&A

✓ **Audio**
  - Pretrained on speech (100K hours)
  - Adapt for: Voice recognition in multiple languages

✓ **Video**
  - Pretrained on millions of videos
  - Adapt for: Action recognition, anomaly detection

---

## 11.2 Why Use Pretrained Models

### Cost-Benefit

**Without transfer learning (train from scratch):**
```
Time: 6 months
GPU cost: $100K
Data collection: 10,000 labeled examples
Human labeling cost: $50K
Total: $150K + 6 months
```

**With transfer learning:**
```
Time: 2 weeks
GPU cost: $5K
Data collection: 1,000 labeled examples (90% less)
Human labeling cost: $5K
Total: $10K + 2 weeks
```

**ROI:** 15× faster, 15× cheaper!

### What Gets Transferred?

```
Pretrained Model Learns:
  Layer 1: Edges, colors, textures
           (Low-level features)
  
  Layer 2: Simple shapes, corners
           (Mid-level features)
  
  Layer 3: Objects (eyes, noses)
           (High-level features)
  
  Layer 4: Specific classes (cats, dogs, etc.)
           (Task-specific features)

Transfer to New Task (Tiger Classification):
  
  Reuse Layers 1-2: YES! (edges, shapes, textures same)
  Reuse Layer 3: PARTIALLY (eyes, noses similar)
  Reuse Layer 4: NO! (tiger-specific, not cat-specific)
  
Result:
  Keep layers 1-3 from pretrained model
  Replace layer 4 with new layer for tiger classification
  Train only the new layer
```

### Popular Pretrained Models

| Domain | Model | Trained On | Use For |
|--------|-------|-----------|---------|
| **Images** | ResNet-50 | ImageNet (1.2M images) | Any image classification |
| **Images** | CLIP | 400M image-text pairs | Multi-modal learning |
| **Text** | BERT | Wikipedia + Books | NLP tasks |
| **Text** | GPT | Internet text | Language generation |
| **Audio** | Wav2Vec | 53K hours speech | Speech recognition |
| **Vision** | ViT | ImageNet | Image classification |

---

## 11.3 Feature Extraction vs Fine-Tuning

### Two Approaches

```
                    ┌─────────────────────────────────────┐
                    │  Pretrained Model (from ImageNet)   │
                    │  Trained to identify: Dogs, Cats... │
                    └─────────────────────────────────────┘
                                    │
                        ┌───────────┴────────────┐
                        │                        │
                    Approach 1:            Approach 2:
                 FEATURE EXTRACTION          FINE-TUNING
                    (Freeze)                  (Unfreeze)
                        │                        │
                    Keep layers 1-3        Adjust layers 1-3
                    Fixed (frozen)         Slightly (fine-tune)
                        │                        │
                    Add new layer 4        Replace layer 4
                    (trainable)            (trainable)
                        │                        │
                    Train only layer 4     Train layers 1-4
                    (1 week)               (2-3 weeks)
```

### Approach 1: Feature Extraction (Freeze)

**Idea:** Keep pretrained layers FROZEN. Add new layer on top. Train only new layer.

```
Step 1: Load pretrained model
        └─ Layers 1-4 from ImageNet (trained)

Step 2: Remove layer 4 (ImageNet-specific)
        └─ Layers 1-3 remain (frozen)

Step 3: Add new layer 4 for tigers
        └─ Initialize randomly (trainable)

Step 4: Train on tiger dataset
        ├─ Layer 4 learns tiger patterns
        ├─ Layers 1-3: NO CHANGES (frozen)
        └─ Training time: 1 week

Result: Layer 4 learns to use the dog/cat features for tigers
```

**When to use:**
- Target dataset is SMALL (<1000 examples)
- Target task is SIMILAR to source task (dogs → tigers)
- Fast training needed
- Limited budget

### Approach 2: Fine-Tuning (Unfreeze)

**Idea:** Keep pretrained layers but make them TRAINABLE. Adjust slightly.

```
Step 1: Load pretrained model
        └─ Layers 1-4 from ImageNet (trained)

Step 2: Replace layer 4 for tigers
        └─ Initialize randomly (trainable)

Step 3: Set low learning rate for layers 1-3
        └─ Learning rate = 0.0001 (very slow updates)
        └─ Layer 4 learning rate = 0.001 (faster updates)

Step 4: Train on tiger dataset
        ├─ Layer 4 learns tiger-specific patterns FAST
        ├─ Layers 1-3: SLOWLY adjust to tiger data
        └─ Training time: 2-3 weeks

Result: Both layer 4 AND layers 1-3 adapt to tigers
        (but layers 1-3 change very slightly)
```

**When to use:**
- Target dataset is MEDIUM-LARGE (>1000 examples)
- Target task is DIFFERENT from source task (ImageNet → medical X-ray)
- Want better accuracy (willing to spend more time)
- Have computational budget

---

## 11.4 When to Use Each Approach

### Decision Framework

```
Is your dataset SMALL?
├─ YES → Feature Extraction (freeze)
│        └─ Not enough data to change pretrained layers
│           Risk: Overfitting if you unfreeze
│
└─ NO (medium to large) → Consider:
   
   Is target task SIMILAR to pretrained task?
   ├─ YES (e.g., dog → tiger images) → Feature Extraction
   │        └─ Layers 1-3 already perfect, don't change them
   │
   └─ NO (e.g., X-rays, satellites) → Fine-Tuning
            └─ Visual features are different, need adjustment
```

### Comparison Table

| Criterion | Feature Extraction | Fine-Tuning |
|-----------|------------------|------------|
| **Training Time** | 1 week | 2-3 weeks |
| **Data Needed** | <1000 examples | >1000 examples |
| **GPU Cost** | Low | High |
| **Task Similarity** | High (dog→tiger) | Medium (ImageNet→X-ray) |
| **Risk of Overfitting** | Lower | Higher |
| **Final Accuracy** | Good | Better |

---

## 11.5 Real-World Examples

### Example 1: Medical Imaging (Different Domain)

**Scenario:**
Company wants to detect tumors in X-ray images.

**Challenge:**
- X-rays are very different from natural images (ImageNet)
- Can't use feature extraction (layers too different)

**Solution:** Fine-Tuning

```
Step 1: Start with ImageNet pretrained model
        ├─ Trained on natural images (dogs, cars, etc.)
        └─ Layers 1-3: Know edges, shapes, objects

Step 2: Fine-tune on 5000 X-ray images
        ├─ Layers 1-3: Slowly adjust
        │   "X-ray edges are different from photo edges"
        │   "X-ray shapes are different from photo shapes"
        └─ Layer 4: Learn tumor vs normal

Step 3: Deploy model
        Result: 92% accuracy on tumor detection
```

**What if we used feature extraction instead?**
```
Result: 71% accuracy (much worse)
Reason: X-ray features too different from natural images
        Can't use frozen layers
```

### Example 2: Document Classification (Similar Domain)

**Scenario:**
Company has models trained on general English text (Wikipedia, books).
Now wants to classify company internal documents (emails, reports).

**Challenge:**
- English text is similar (not too different domain)
- But specific business vocabulary and style

**Solution:** Fine-Tuning OR Feature Extraction

```
Option A: Feature Extraction (simpler, faster)
  Time: 3 days
  Accuracy: 88%
  
  Steps:
    1. Use pretrained text model (BERT)
    2. Add new classification layer
    3. Train only new layer on company docs
    4. Done!

Option B: Fine-Tuning (more accurate)
  Time: 2 weeks
  Accuracy: 94%
  
  Steps:
    1. Use pretrained text model (BERT)
    2. Add new classification layer
    3. Fine-tune all layers on company docs
    4. Deploy

Choice: Feature Extraction (88% good enough, much faster)
```

### Example 3: Satellite Imagery (Very Different Domain)

**Scenario:**
Agriculture company wants to identify crop health from satellite images.

**Challenge:**
- Satellite images very different from natural images (colors, resolution, angle)
- Must adapt significantly

**Solution:** Fine-Tuning with More Data

```
Step 1: Start with ImageNet model (best available)
        ├─ Learned low-level features (edges, colors)
        └─ Layer 1-3 likely helpful even if different

Step 2: Collect 10,000 satellite images labeled "healthy" / "stressed"

Step 3: Fine-tune
        ├─ Adjust layers 1-3 (learn satellite-specific features)
        ├─ Train layer 4 (learn crop health classification)
        └─ Training time: 1 month

Step 4: Deploy
        Result: 89% accuracy on crop health

vs Feature Extraction:
  Result: 61% accuracy (not good enough)
  Reason: Domain too different, frozen layers not helpful
```

---

## 11.6 Domain Shift (When World Changes)

### What is Domain Shift?

```
Pretrained on: Dogs and cats (diverse breed, lighting, angles)

Deployed on: Specific scenario
  ├─ Deployment A: Blurry nighttime photos → 71% accuracy (much worse!)
  ├─ Deployment B: Close-up professional photos → 93% accuracy (great!)
  └─ Deployment C: Cartoon images → 45% accuracy (terrible!)
```

**Domain shift** = Deployment data is significantly different from training data

### Types of Domain Shift

#### 1. Visual Shift (Images Look Different)

```
Trained on: Bright, clear photos
Deployed on: Dark, blurry photos
Problem: Model was never trained on darkness
Result: Accuracy drops 20-30%

Solution:
  ├─ Collect some dark/blurry examples
  ├─ Fine-tune for 1 week on these new examples
  └─ Accuracy recovers to 90%+
```

#### 2. Statistical Shift (Distribution Changed)

```
Trained on: 70% golden retrievers, 30% labs
Deployed on: 50% golden, 50% German shepherds
Problem: German shepherds look different
Result: Accuracy drops 15%

Solution:
  ├─ Fine-tune on deployment data
  ├─ Rebalance to 50-50 split
  └─ Accuracy recovers
```

#### 3. Semantic Shift (Meaning Changed)

```
Trained on: "Spam" = obvious junk emails
Deployed on: "Spam" = now includes promotional emails
Problem: Definition changed
Result: Different spam/not-spam boundary

Solution:
  ├─ Retrain model with new definition
  ├─ Collect new labeled data
  └─ Rebuild model
```

### Detecting Domain Shift

```
Monitor Model Performance:

Week 1-4: Accuracy = 92% ✓ (normal)

Week 5-8: Accuracy = 89% (dropped 3%)
          Likely causes:
          ├─ Random variation (normal)
          └─ Check if still acceptable

Week 9-12: Accuracy = 78% (dropped 14%)
           ALERT! Domain shift likely
           ├─ Check if deployment data changed
           ├─ Compare deployment vs training distributions
           └─ Trigger retraining

Action:
  ├─ Fine-tune model on new deployment data
  ├─ Or collect more recent training data
  └─ Deploy updated model
```

---

## 11.7 Exam Scenarios

### Scenario 1: Choosing Between Approaches

**Question:**
```
You have:
- 500 medical X-ray images labeled "tumor" / "normal"
- Pretrained ImageNet model (trained on 1.2M natural images)

What do you do?

A. Train from scratch (10,000 images, 6 months)
B. Feature extraction (freeze layers, train 1 layer, 1 week)
C. Fine-tuning (adjust all layers, 3 weeks)
D. Combine with augmentation (add more synthetic data)
```

**Answer Analysis:**

| Approach | Why |
|----------|-----|
| A. Train from scratch | ✗ Too slow (6 months) + need 10K images |
| **C. Fine-tuning** | ✓ BEST: 500 images enough for fine-tuning, 3 weeks acceptable |
| B. Feature extraction | ~ OKAY BUT NOT BEST: X-rays too different from ImageNet |
| D. Combine with augmentation | ~ Can help, but not primary solution |

**Better analysis:**
```
Is 500 images enough?
├─ Feature extraction needs: 100-500 images (YES, 500 is enough)
├─ Fine-tuning needs: 500+ images (YES, 500 is on edge)
└─ From scratch needs: 5000+ images (NO)

X-rays vs Natural Images?
├─ Feature extraction assumes similar (NO, X-rays different)
├─ Fine-tuning adapts to differences (YES, better)
└─ From scratch learns from scratch (NO, too slow)

Decision: Fine-tuning (C)
  - Enough data
  - Can adapt to X-ray differences
  - 3 weeks acceptable timeline
```

### Scenario 2: Domain Shift Detection

**Question:**
```
Your model accuracy on test set: 94%
Deployed for 3 months:
  Month 1: 92% accuracy
  Month 2: 89% accuracy
  Month 3: 84% accuracy

What happened? What do you do?
```

**Answer Framework:**

```
Diagnosis:
  Steady decline (92% → 89% → 84%) suggests DOMAIN SHIFT
  NOT random variation
  
Possible causes:
  ├─ Deployment users different (different age, region)
  ├─ Data distribution changed (seasonal change)
  ├─ Model got corrupted (unlikely)
  └─ Labeling changed (different definition)

Action Steps:
  Step 1: Analyze deployment data
          "Are users different than training users?"
          
  Step 2: Compare distributions
          "Training: Age 25-45, City users"
          "Deployment: Age 18-65, All regions"
          
  Step 3: Retrain/Fine-tune
          Collect recent labeled data, fine-tune model
          
  Step 4: Deploy updated model
          Accuracy should recover to 92%+
```

### Scenario 3: Transfer Learning for New Task

**Question:**
```
Company has:
- Text classification model (trained on news articles)
- Now needs to: Classify customer reviews (positive/negative)

Can we reuse the news model? How?
```

**Answer:**

```
Can reuse? YES

How similar?
├─ Both are text classification
├─ Both have positive/negative aspect
├─ But news is different from reviews (formality, length, vocab)

Best approach: FINE-TUNING

Steps:
  Step 1: Take pretrained news model
  Step 2: Collect 1000 customer reviews labeled positive/negative
  Step 3: Fine-tune for 1 week
  Step 4: Deploy

Result:
  ├─ Without transfer: Need 2 weeks, 10K reviews
  ├─ With transfer: Need 1 week, 1K reviews
  └─ Saves: 50% time, 90% labeling cost
```

---

## 11.8 Key Takeaways

### Core Concept

Transfer learning = Reuse knowledge from one task for a new task

**Cost:** 10-20% of training from scratch  
**Time:** 20-30% of training from scratch  
**Accuracy:** 90% of from-scratch accuracy (usually)

### Two Approaches

| Approach | Use When | Time | Data Needed |
|----------|----------|------|-------------|
| **Feature Extraction** | Small data, similar task | 1 week | <1000 |
| **Fine-Tuning** | Medium data, different domain | 2-3 weeks | 1000+ |

### When Domain Shift Happens

1. **Monitor** performance continuously
2. **Detect** when accuracy drops >10%
3. **Analyze** if deployment data is different
4. **Retrain** with new data or fine-tune again
5. **Deploy** updated model

### Exam Checklist

Before answering transfer learning questions:
- [ ] How much data do you have?
- [ ] How similar is target task to source task?
- [ ] Is domain shift possible?
- [ ] What's your timeline? (1 week? 3 weeks?)
- [ ] Should you freeze or fine-tune?

