# Domain 3 — Applications of Foundation Models (28%)

The largest and most technical domain. If you only have time to master one file, make it this one.

---

## 3.1 Design considerations for foundation model applications

### Selecting a model

Criteria the exam expects you to weigh:

| Criterion | Why it matters |
|---|---|
| **Cost** | Price per input/output token; larger is not always better |
| **Latency** | Interactive chat needs speed; batch summarisation does not |
| **Modality** | Text only? Images? Audio? Multimodal? |
| **Context window** | How much input the model can consider at once |
| **Customisation support** | Can it be fine-tuned? |
| **Performance on your task** | Benchmark on *your* data, not general leaderboards |
| **Language support** | Does it handle your users' languages well? |
| **Responsible AI properties** | Documented limitations, safety behaviour |

### Inference parameters

These are tested directly.

| Parameter | Effect | Raise it when… |
|---|---|---|
| **Temperature** | Randomness/creativity of output. Low = focused and deterministic; high = diverse and creative | You want creative variety. **Lower** it for factual, consistent answers |
| **Top-p (nucleus sampling)** | Considers the smallest set of tokens whose probabilities sum to p | You want to control diversity more smoothly than with temperature |
| **Top-k** | Considers only the k most likely next tokens | Same purpose, hard cutoff |
| **Max tokens / response length** | Caps output length | You need longer output — but note it caps cost too |
| **Stop sequences** | Strings that halt generation | You need output to end at a delimiter |

Exam signal: **"outputs are too random and inconsistent"** → lower the temperature. **"Outputs are repetitive and bland"** → raise it.

### Retrieval-Augmented Generation (RAG)

RAG grounds the model in your own data at inference time, without changing the model.

**How it works:**
1. Documents are **chunked** into passages
2. Each chunk is converted to an **embedding** and stored in a **vector database**
3. At query time, the user's question is embedded and used to **retrieve** the most semantically similar chunks
4. Those chunks are inserted into the **prompt** as context
5. The model answers using that context

**Why it matters — RAG solves:**
- Knowledge cutoff (add current information)
- No access to proprietary data (add your documents)
- Hallucination (ground answers in retrieved sources)
- Citation (you can show where an answer came from)

**Vector store options on AWS:**
- **Amazon OpenSearch Service / OpenSearch Serverless**
- **Amazon Aurora PostgreSQL with pgvector**
- **Amazon RDS for PostgreSQL with pgvector**
- **Amazon Neptune Analytics**
- **Amazon DocumentDB**
- **Amazon MemoryDB**
- **Amazon Kendra** (managed intelligent search, can serve as a retriever)

**Amazon Bedrock Knowledge Bases** manages this whole pipeline for you — ingestion, chunking, embedding, vector storage, and retrieval.

### Agents

**Bedrock Agents** let a foundation model break a request into steps, call APIs or Lambda functions, consult knowledge bases, and assemble a result. Use when a task requires *taking actions*, not just producing text — "check inventory, then place the order, then email confirmation."

---

## 3.2 Prompt engineering

### Components of a good prompt

- **Instructions** — what to do
- **Context** — background information the model needs
- **Input data** — the thing to act on
- **Output indicator/format** — how to structure the response
- **Negative prompting** — explicitly stating what *not* to do

### Techniques

| Technique | What it is |
|---|---|
| **Zero-shot** | Ask directly with no examples |
| **Few-shot** | Include a handful of input/output examples in the prompt |
| **Chain-of-thought** | Ask the model to reason step by step; improves multi-step reasoning |
| **Prompt templates** | Reusable parameterised prompts for consistency |
| **Role prompting** | "You are an experienced tax accountant…" |

Rough ladder of effort: zero-shot → few-shot → chain-of-thought → RAG → fine-tuning. **Start at the cheapest rung that works.**

### Prompt engineering risks

| Risk | What it is |
|---|---|
| **Prompt injection** | Malicious instructions embedded in user input or retrieved content that hijack the model's behaviour |
| **Jailbreaking** | Crafting input to bypass safety restrictions |
| **Prompt leaking** | Tricking the model into revealing its system prompt |
| **Poisoning** | Corrupting training or retrieval data to influence outputs |
| **Exposure** | Sensitive data inadvertently included in prompts or logs |

Mitigations: input validation and sanitisation, **Bedrock Guardrails**, least-privilege permissions for agents, treating retrieved content as untrusted, and human review for high-stakes outputs.

---

## 3.3 Customising foundation models

This is the highest-yield table in the entire exam. Learn the ordering.

| Approach | What it changes | Relative cost | Use when |
|---|---|---|---|
| **Prompt engineering** | Nothing — just the input | Lowest | Always try first |
| **RAG** | Adds external knowledge at inference | Low–medium | The model needs *facts* it doesn't have: current, proprietary, or frequently changing |
| **Fine-tuning** | Model weights, using labelled examples | High | You need consistent *style, format, tone, or domain behaviour* |
| **Continued pre-training** | Model weights, using large unlabelled domain data | Very high | Deep domain adaptation (e.g. legal, medical language) |
| **Training from scratch** | Everything | Extreme | Almost never for this exam's scenarios |

### The distinction the exam tests hardest

**RAG adds knowledge. Fine-tuning changes behaviour.**

- "The assistant must answer using our internal policy documents, which are updated weekly" → **RAG**. Fine-tuning would need retraining every week and still wouldn't cite sources.
- "The assistant must always respond in our brand voice using our specific report structure" → **fine-tuning**.
- "The assistant must do both" → RAG on a fine-tuned model.

### Fine-tuning variants

- **Instruction tuning** — training on instruction/response pairs so the model follows directions better
- **Domain adaptation / continued pre-training** — further pre-training on unlabelled domain text
- **Transfer learning** — reusing a model trained on one task as the starting point for another
- **RLHF** — using human preference feedback to align outputs

Fine-tuning requires **labelled, curated, high-quality data**. Data preparation is usually the dominant cost and the most common reason fine-tuning projects fail.

---

## 3.4 Evaluating foundation model performance

### Automated metrics

| Metric | Measures | Used for |
|---|---|---|
| **ROUGE** | Overlap with reference text (recall-oriented) | Summarisation |
| **BLEU** | Overlap with reference text (precision-oriented) | Translation |
| **BERTScore** | Semantic similarity using embeddings | Broader text generation; catches paraphrase that ROUGE/BLEU miss |
| **Perplexity** | How well the model predicts a sample | Language modelling quality |

### Human evaluation

Automated metrics miss tone, helpfulness, factual accuracy, and safety. **Human evaluation remains the gold standard** for subjective quality, and the exam expects you to know that. **Amazon Bedrock Model Evaluation** supports both automatic metrics and human review workflows.

### Business metrics

Ultimately the model is judged on outcomes, not scores:
- User satisfaction and adoption
- Task completion rate
- Average revenue per user
- Cross-domain performance
- Conversion rate
- Efficiency: cost per interaction, time saved per task

A question that offers both a technical metric and a business metric usually wants the business one when the stakeholder is a business stakeholder.

---

## Quick self-check

1. Outputs are too random and inconsistent. Which parameter do you change, and in which direction?
2. A chatbot must answer from a policy library updated weekly. RAG or fine-tuning?
3. Order these by cost: fine-tuning, prompt engineering, continued pre-training, RAG.
4. Which metric is designed for evaluating summarisation?
5. What is prompt injection?
6. Which Bedrock feature lets a model call APIs and complete multi-step tasks?

<details><summary>Answers</summary>

1. Lower the temperature (and/or top-p).
2. RAG — the knowledge changes frequently and needs citation.
3. Prompt engineering < RAG < fine-tuning < continued pre-training.
4. ROUGE.
5. Malicious instructions hidden in user input or retrieved content that override the model's intended behaviour.
6. Bedrock Agents.
</details>

➡️ Next: [Domain 4 — Guidelines for Responsible AI](04-responsible-ai.md)
