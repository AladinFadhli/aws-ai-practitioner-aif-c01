# Domain 1 — Fundamentals of AI and ML (20%)

Vocabulary and mental models. Most questions here are definitional or "which learning type fits this scenario."

---

## 1.1 Basic AI concepts and terminology

### The nesting

**Artificial Intelligence** ⊃ **Machine Learning** ⊃ **Deep Learning** ⊃ **Generative AI**

- **AI** — any technique that lets machines mimic human intelligence, including rule-based systems that involve no learning at all.
- **ML** — systems that learn patterns from data rather than being explicitly programmed with rules.
- **Deep learning** — ML using multi-layer neural networks. Excels at unstructured data (images, audio, text).
- **Generative AI** — deep learning models that *create* new content rather than only classifying or predicting.
- **Agentic AI** — AI systems that plan multi-step tasks, use tools, and act toward a goal with limited human intervention.

### Core terms

| Term | Meaning |
|---|---|
| **Model** | The artefact produced by training; encodes learned patterns |
| **Algorithm** | The procedure used to learn the model |
| **Training** | Learning parameters from data |
| **Inference** | Using a trained model to produce output on new data |
| **Label** | The known correct answer for a training example |
| **Feature** | An input variable the model uses |
| **Feature engineering** | Creating or transforming features to improve model performance |
| **Parameters** | Values learned during training (weights) |
| **Hyperparameters** | Values set *before* training (learning rate, epochs, batch size) |
| **Epoch** | One full pass through the training dataset |
| **Neural network** | Layers of interconnected nodes; the basis of deep learning |
| **LLM** | Large language model — a foundation model trained on vast text |
| **Bias** (fairness sense) | Systematic unfairness in outputs across groups |
| **Bias** (statistical sense) | Model too simple to capture the pattern → underfitting |
| **Variance** | Model too sensitive to training data → overfitting |

### Fit

- **Underfitting** — the model is too simple; it performs poorly on both training and new data. Fix: more features, a more complex model, longer training.
- **Overfitting** — the model memorises the training data; it performs well on training data and poorly on new data. Fix: more/varied training data, regularisation, early stopping, simplify the model.
- **Good fit / balanced** — performs comparably on training and unseen data.

The exam signal for overfitting: **"high accuracy in testing but poor performance in production."**

### Types of inference

| Type | What it is | Use when |
|---|---|---|
| **Real-time** | Synchronous, low-latency, persistent endpoint | Interactive applications |
| **Batch** | Process a large dataset offline | Scoring millions of records nightly |
| **Asynchronous** | Queued requests, large payloads, longer processing | Big inputs, tolerant of delay |
| **Serverless** | Scales to zero between requests | Intermittent, unpredictable traffic |

---

## 1.2 Types of machine learning

### Supervised learning
Trained on **labelled** data. The model learns to map input → known output.
- **Classification** — predict a category (spam/not spam, which of five defect types)
- **Regression** — predict a continuous number (house price, demand forecast)

### Unsupervised learning
Trained on **unlabelled** data. The model finds structure by itself.
- **Clustering** — group similar items (customer segmentation)
- **Dimensionality reduction** — compress features while keeping signal
- **Anomaly detection** — flag things unlike the rest

### Reinforcement learning
An agent learns by taking actions in an environment and receiving **rewards or penalties**. Used for robotics, game playing, and — importantly for generative AI — **RLHF** (reinforcement learning from human feedback), which aligns model outputs with human preferences.

### Semi-supervised / self-supervised
A small amount of labelled data plus a large amount of unlabelled data. Self-supervised learning (the model generates its own labels from the data structure) is how foundation models are pre-trained.

### Data types

- **Structured** — rows and columns; databases, CSVs
- **Semi-structured** — JSON, XML
- **Unstructured** — text, images, audio, video
- **Time-series** — ordered observations over time
- **Labelled vs unlabelled** — determines whether supervised learning is possible

Labelling is expensive. If a question stresses "we have a lot of data but no labels," think unsupervised — or a foundation model, which was pre-trained for you.

---

## 1.3 The machine learning lifecycle

1. **Identify the business problem** — and decide whether ML is even the right tool.
2. **Frame the ML problem** — classification? regression? Is a deterministic rule better?
3. **Collect data**
4. **Pre-process data** — clean, handle missing values, remove duplicates
5. **Engineer features**
6. **Train the model**
7. **Tune hyperparameters**
8. **Evaluate** against held-out data
9. **Deploy**
10. **Monitor** — watch for drift and degradation, then retrain

Data is usually split into **training / validation / test** sets. The test set must stay unseen until final evaluation, otherwise your performance estimate is inflated.

### When ML is *not* appropriate

A frequently-tested judgement call. Do not use ML when:
- A simple deterministic rule gives the exact answer (tax calculation, sorting)
- You need guaranteed, explainable, 100%-consistent outcomes
- You lack sufficient quality data
- The cost of the ML solution exceeds the value of the improvement

### Evaluation metrics

**Classification:**
- **Accuracy** — proportion correct. Misleading on imbalanced data (99% accuracy is trivial if 99% of cases are negative).
- **Precision** — of the items predicted positive, how many were right? Optimise when **false positives are costly** (e.g. flagging legitimate transactions as fraud).
- **Recall** — of the actual positives, how many did we find? Optimise when **false negatives are costly** (e.g. missing a disease diagnosis).
- **F1 score** — harmonic mean of precision and recall; use when you need balance.
- **AUC-ROC** — how well the model separates classes across thresholds.
- **Confusion matrix** — the table of true/false positives/negatives underlying all of the above.

**Regression:**
- **MSE / RMSE** — mean (root) squared error; penalises large errors heavily
- **MAE** — mean absolute error; more robust to outliers
- **R²** — proportion of variance explained

**Business metrics** matter too, and the exam likes them: cost per inference, ROI, customer satisfaction, conversion rate, task completion time. A model with better F1 that costs ten times more may be the wrong choice.

---

## 1.4 AWS ML services

| Service | What it does |
|---|---|
| **Amazon SageMaker AI** | Full platform to build, train, tune, and deploy custom ML models |
| **SageMaker Studio** | Integrated development environment for ML |
| **SageMaker Data Wrangler** | Visual data preparation and feature engineering |
| **SageMaker Feature Store** | Central repository for curated features |
| **SageMaker Model Monitor** | Detects data and model drift in production |
| **SageMaker Clarify** | Bias detection and explainability |
| **SageMaker JumpStart** | Pre-built models and solutions, one-click deploy |
| **SageMaker Canvas** | No-code ML for business analysts |
| **SageMaker Ground Truth** | Data labelling, including human-in-the-loop |
| **Amazon Augmented AI (A2I)** | Human review workflows for ML predictions |

**Pre-trained AI services** (no ML expertise needed — you call an API):
- **Amazon Rekognition** — image and video analysis
- **Amazon Comprehend** — NLP: sentiment, entities, topics; Comprehend Medical for clinical text
- **Amazon Textract** — extract text, forms, and tables from documents
- **Amazon Transcribe** — speech to text
- **Amazon Polly** — text to speech
- **Amazon Translate** — language translation
- **Amazon Lex** — conversational chatbots
- **Amazon Kendra** — intelligent enterprise search
- **Amazon Personalize** — recommendations
- **Amazon Forecast** — time-series forecasting
- **Amazon Fraud Detector** — fraud detection

**Choosing between them** — the standard exam ladder:
1. A **pre-trained AI service** if one exists for the task (cheapest, fastest, no ML skills)
2. **Bedrock** if you need a foundation model / generative capability
3. **SageMaker** if you need a custom model trained on your own data

---

## Quick self-check

1. A model scores 98% on training data and 62% in production. What is happening?
2. You have a million unlabelled customer records and want to find natural groupings. Which learning type?
3. Missing a fraudulent transaction is far worse than investigating a legitimate one. Optimise precision or recall?
4. Which service detects bias in a dataset or model?
5. Name a situation where you should *not* use ML.

<details><summary>Answers</summary>

1. Overfitting — it memorised the training data.
2. Unsupervised learning (clustering).
3. Recall — you want to catch as many true positives as possible, accepting more false alarms.
4. Amazon SageMaker Clarify.
5. When a deterministic rule produces the exact right answer, when you need guaranteed explainable consistency, or when you lack quality data.
</details>

➡️ Next: [Domain 2 — Fundamentals of Generative AI](02-fundamentals-of-generative-ai.md)
