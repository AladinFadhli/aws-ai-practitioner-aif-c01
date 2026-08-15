# Domain 4 — Guidelines for Responsible AI (14%)

Only 14%, but the material is small and concrete — this is one of the easiest domains to score near-full marks in. Questions usually offer one answer naming a *specific mechanism* and three that are vague good intentions. Pick the mechanism.

---

## 4.1 The dimensions of responsible AI

AWS frames responsible AI around these core dimensions. Know what each one means.

| Dimension | Meaning |
|---|---|
| **Fairness** | Consideration of impacts across different groups of stakeholders |
| **Explainability** | Understanding and evaluating how a system arrives at outputs |
| **Privacy and security** | Data is obtained, used, and protected appropriately |
| **Safety** | Avoiding harmful outputs and misuse |
| **Controllability** | Mechanisms to monitor and steer system behaviour |
| **Veracity and robustness** | Correct outputs, including under unexpected or adversarial input |
| **Governance** | Processes to define, implement, and enforce responsible practices |
| **Transparency** | Stakeholders can make informed choices about their engagement with the system |

### Bias and fairness

**Bias** in the fairness sense is systematic unfairness in outputs across groups. Sources include:

- **Data bias** — training data that under-represents or misrepresents a group
- **Sampling/selection bias** — how the data was collected skews it
- **Labelling bias** — human annotators' own biases encoded in labels
- **Algorithmic bias** — the model amplifies patterns present in the data
- **Feedback loops** — the model's outputs influence future training data

Effects: allocative harm (denying opportunities), quality-of-service disparities, stereotyping, and erosion of user trust.

Mitigations: diverse and representative training data, bias detection before *and after* deployment, disaggregated evaluation across subgroups, human oversight, and clear documentation of limitations.

### Trade-offs

The exam likes trade-off questions. Common ones:

- **Interpretability vs performance** — simpler models (decision trees, linear regression) are easier to explain; deep models often perform better but are opaque. In regulated domains, choose interpretability.
- **Safety vs helpfulness** — aggressive filtering reduces harm but can block legitimate requests.
- **Cost vs accuracy** — a larger model may be marginally better and substantially more expensive.
- **Speed vs thoroughness** — human review improves safety but slows throughput.

---

## 4.2 Transparency and documentation

| Artefact | What it is |
|---|---|
| **AWS AI Service Cards** | AWS-published documentation of an AI service's intended use cases, limitations, responsible design choices, and performance considerations |
| **SageMaker Model Cards** | Your own documentation of a model: intended use, training data, evaluation results, limitations, risk rating |
| **Data Cards / datasheets** | Documentation of dataset provenance, composition, and known gaps |

If a question asks where to find AWS's own documented limitations for a service like Rekognition, the answer is **AI Service Cards**. If it asks how *you* should document *your* model for internal governance, it's **Model Cards**.

---

## 4.3 Tools and mechanisms on AWS

| Tool | What it does |
|---|---|
| **Amazon Bedrock Guardrails** | Configurable filters on prompts and responses: denied topics, harmful content categories, word filters, PII redaction, and contextual grounding checks to reduce hallucination |
| **SageMaker Clarify** | Detects bias in data and models across the lifecycle; provides feature-attribution explainability |
| **SageMaker Model Monitor** | Detects data drift, model quality drift, and bias drift in production |
| **Amazon Augmented AI (A2I)** | Builds human review workflows for low-confidence or high-stakes predictions |
| **SageMaker Ground Truth** | Data labelling with human workforces, supporting label quality and diversity |
| **Bedrock Model Evaluation** | Automatic and human evaluation of model outputs, including for toxicity and robustness |

**Guardrails is the single most-tested item in this domain.** Any question about blocking harmful content, restricting topics, or redacting PII from a generative AI application points to Bedrock Guardrails.

---

## 4.4 Human-centred design

- **Human-in-the-loop** — a person reviews or approves outputs before they take effect. Essential for high-stakes decisions (medical, legal, financial, hiring).
- **Amplified decision-making** — AI supports rather than replaces human judgement.
- **Design for the least-expert user** — assume users will over-trust confident-sounding output.
- **Set expectations** — tell users they are interacting with AI, and that outputs may be wrong.
- **Provide feedback channels** — let users report bad outputs so the system can improve.
- **Escalation paths** — always give users a route to a human.

### Environmental responsibility

Training and serving large models consumes significant energy. Reduce impact by choosing appropriately-sized models, using pre-trained models rather than training from scratch, selecting efficient hardware (AWS Inferentia, Trainium, Graviton), and using serverless or batch inference so resources aren't idle.

---

## Quick self-check

1. Which AWS feature blocks denied topics and redacts PII in a generative AI application?
2. Which service detects bias in training data before you train?
3. What is the difference between an AI Service Card and a Model Card?
4. Name the classic trade-off between simple and deep models.
5. When is human-in-the-loop review most important?

<details><summary>Answers</summary>

1. Amazon Bedrock Guardrails.
2. Amazon SageMaker Clarify.
3. AI Service Cards are AWS's documentation of AWS's own AI services; Model Cards are your documentation of your own models.
4. Interpretability vs performance.
5. High-stakes decisions — medical, legal, financial, hiring — and any low-confidence prediction.
</details>

➡️ Next: [Domain 5 — Security, Compliance, and Governance](05-security-compliance-governance.md)
