# Easily Confused Concepts — AIF-C01

The pairs that decide borderline passes. Read this the morning of the exam.

---

### RAG vs Fine-tuning — the single most tested distinction
- **RAG** adds **knowledge** at inference time. Use for current, proprietary, or frequently changing facts. Enables citation. Cheaper.
- **Fine-tuning** changes **behaviour, style, tone, and format** by updating weights. Needs labelled data. More expensive. Does not solve "the model doesn't know about our new policy."

### Cost ladder for customisation
Prompt engineering < RAG < fine-tuning < continued pre-training < training from scratch.
**Pick the lowest rung that solves the problem.**

### Fine-tuning vs Continued pre-training
- **Fine-tuning** — *labelled* examples, task-specific behaviour.
- **Continued pre-training** — large volumes of *unlabelled* domain text, general domain fluency.

### Knowledge cutoff vs Context window
- **Knowledge cutoff** — the date the training data ends. Fixed property of the model.
- **Context window** — how many tokens it can consider in a single request. Fixed property of the model, but about *capacity*, not *time*.

### Temperature vs Top-p vs Top-k
All control output diversity. **Temperature** reshapes the probability distribution; **top-p** restricts to the smallest set of tokens summing to probability p; **top-k** restricts to the k most likely tokens. "Too random" → lower all of them.

### Parameters vs Hyperparameters
- **Parameters** — learned during training (weights).
- **Hyperparameters** — set before training (learning rate, epochs, batch size).

### Overfitting vs Underfitting
- **Overfitting** — great on training data, poor in production. High variance.
- **Underfitting** — poor on both. High bias (statistical sense).

### Precision vs Recall
- **Precision** — of what we flagged, how much was right? Optimise when **false positives** are costly.
- **Recall** — of what was actually there, how much did we find? Optimise when **false negatives** are costly.

### ROUGE vs BLEU vs BERTScore
- **ROUGE** — summarisation (recall-oriented overlap).
- **BLEU** — translation (precision-oriented overlap).
- **BERTScore** — semantic similarity via embeddings; catches paraphrase the other two miss.

### Bedrock vs SageMaker JumpStart
- **Bedrock** — serverless, API-first, least operational overhead.
- **JumpStart** — infrastructure control, deeper customisation, more work.

### Bedrock Knowledge Bases vs Bedrock Agents
- **Knowledge Bases** — retrieve information to ground an answer.
- **Agents** — plan and *take actions*, calling APIs and functions. Agents can use knowledge bases.

### Guardrails vs Clarify vs Model Monitor
- **Guardrails** — filter generative AI inputs/outputs at runtime.
- **Clarify** — detect bias and explain predictions, around training.
- **Model Monitor** — detect drift after deployment.

### AI Service Cards vs Model Cards
- **AI Service Cards** — AWS documenting **AWS's** services.
- **Model Cards** — you documenting **your** models.

### Artifact vs Audit Manager
- **Artifact** — download **AWS's** compliance reports.
- **Audit Manager** — collect evidence for **your** audit.

### CloudTrail vs CloudWatch vs Config
- **CloudTrail** — who invoked what.
- **CloudWatch** — how it's performing.
- **Config** — what the configuration is and was.

### Macie vs Comprehend (for PII)
- **Macie** — scans **S3 storage** for sensitive data at scale.
- **Comprehend** — detects PII **within text you send it**.

### Prompt injection vs Data poisoning vs Jailbreaking
- **Prompt injection** — hostile instructions in input or retrieved content, at runtime.
- **Data poisoning** — corrupting training or retrieval data, beforehand.
- **Jailbreaking** — crafting input to bypass safety restrictions.

### Bias — two different meanings
- **Fairness bias** — systematic unfairness across groups.
- **Statistical bias** — model too simple, causing underfitting.
Read the question's context to tell which is meant.

### Transformer vs Diffusion
- **Transformer** — most LLMs and text generation.
- **Diffusion** — most image generation.

### Real-time vs Batch vs Asynchronous vs Serverless inference
- **Real-time** — persistent endpoint, low latency, interactive.
- **Batch** — large offline volumes, cheapest per record.
- **Asynchronous** — queued, large payloads, tolerant of delay.
- **Serverless** — scales to zero, intermittent traffic.
