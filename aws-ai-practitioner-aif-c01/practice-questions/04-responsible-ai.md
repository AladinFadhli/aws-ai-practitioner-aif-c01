# Practice Questions — Domain 4: Guidelines for Responsible AI

10 original questions covering 14% of the exam. These are gettable marks — aim for 9/10.

---

**1.** A generative AI application must refuse to discuss competitor products and must redact customer phone numbers from responses. Which feature provides this?

A. SageMaker Clarify
B. Amazon Bedrock Guardrails
C. Amazon Macie
D. SageMaker Model Monitor

<details><summary>Answer</summary>

**B.** Guardrails supports denied topics, content filters, word filters, and PII redaction on both prompts and responses. *C* Macie finds PII in S3 storage, not in live model output.
</details>

---

**2.** A hiring model was trained on historical decisions from a company whose past hiring skewed heavily toward one demographic. What is the primary risk?

A. Overfitting
B. The model will perpetuate and potentially amplify historical bias
C. The model will hallucinate
D. The context window will be exceeded

<details><summary>Answer</summary>

**B.** Models learn the patterns present in their training data, including discriminatory ones. This is data bias leading to allocative harm.
</details>

---

**3.** Where would you find AWS's own documentation of an AI service's intended use cases, limitations, and responsible design considerations?

A. SageMaker Model Cards
B. AWS AI Service Cards
C. AWS Artifact
D. AWS Config

<details><summary>Answer</summary>

**B.** AI Service Cards document *AWS's* services. *A* Model Cards are where *you* document *your own* models — the distinction is the whole point of this question.
</details>

---

**4.** A bank must be able to explain to a regulator why any individual loan application was declined. Which trade-off should guide model selection?

A. Choose the highest-accuracy model regardless of architecture
B. Favour interpretability, potentially accepting slightly lower performance
C. Choose the largest available foundation model
D. Avoid all machine learning

<details><summary>Answer</summary>

**B.** In regulated decision-making, explainability requirements can outweigh marginal accuracy gains. *D* overcorrects — ML is permitted, it just has to be explainable and auditable.
</details>

---

**5.** Which TWO services support building human review into an AI workflow? (Select TWO)

A. Amazon Augmented AI (A2I)
B. Amazon Polly
C. Amazon SageMaker Ground Truth
D. AWS Budgets
E. Amazon Translate

<details><summary>Answer</summary>

**A and C.** A2I builds human review workflows for predictions; Ground Truth provides human labelling workforces. The others are unrelated to human oversight.
</details>

---

**6.** Which service detects bias in a training dataset before a model is built?

A. Amazon SageMaker Clarify
B. Amazon Bedrock Guardrails
C. Amazon CloudWatch
D. Amazon Rekognition

<details><summary>Answer</summary>

**A.** Clarify analyses bias in both data and models, and provides explainability. *B* Guardrails operates at inference time on generative AI outputs, not on training data.
</details>

---

**7.** In which scenario is human-in-the-loop review most important?

A. Generating alternative subject lines for a marketing email
B. Recommending a treatment plan for a patient
C. Summarising internal meeting notes
D. Suggesting synonyms in a writing tool

<details><summary>Answer</summary>

**B.** High-stakes decisions — medical, legal, financial, hiring — require human oversight because the cost of an error is severe and irreversible.
</details>

---

**8.** A deployed model's accuracy has been quietly declining over several months as customer behaviour shifted. Which service is designed to detect this?

A. SageMaker Model Monitor
B. AWS CloudTrail
C. AWS Artifact
D. Amazon Comprehend

<details><summary>Answer</summary>

**A.** Model Monitor detects data drift, model quality drift, and bias drift in production. *B* records who called what, which will not reveal degrading accuracy.
</details>

---

**9.** Which TWO practices improve transparency for users of an AI-powered application? (Select TWO)

A. Disclosing that the user is interacting with an AI system
B. Hiding the model's known limitations to maintain user confidence
C. Documenting known limitations and intended use cases
D. Removing all feedback mechanisms to reduce noise
E. Presenting all outputs as verified fact

<details><summary>Answer</summary>

**A and C.** *B*, *D*, and *E* each actively reduce transparency — *E* is particularly harmful given that models produce confident-sounding errors.
</details>

---

**10.** Which TWO approaches reduce the environmental impact of an AI workload? (Select TWO)

A. Using a pre-trained foundation model rather than training from scratch
B. Always selecting the largest available model
C. Right-sizing and using efficient hardware such as AWS Inferentia or Trainium
D. Running training jobs continuously regardless of demand
E. Duplicating the workload across every AWS Region

<details><summary>Answer</summary>

**A and C.** Reusing pre-trained models avoids enormous training cost, and efficient purpose-built silicon reduces energy per inference. *B*, *D*, and *E* all increase consumption without benefit.
</details>

---

**Scoring:** 9–10 solid · 7–8 review · under 7 re-read [Domain 4 notes](../notes/04-responsible-ai.md) — this domain is quick to fix.
