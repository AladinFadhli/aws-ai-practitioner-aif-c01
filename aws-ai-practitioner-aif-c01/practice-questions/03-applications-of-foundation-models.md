# Practice Questions — Domain 3: Applications of Foundation Models

14 original questions covering the largest domain (28%).

---

**1.** A support chatbot must answer using an internal policy library that is updated weekly, and must cite its sources. Which approach is most appropriate?

A. Fine-tune the model weekly on the updated policies
B. Retrieval-Augmented Generation over the policy library
C. Continued pre-training on company documents
D. Increase the temperature so the model is more creative

<details><summary>Answer</summary>

**B.** RAG supplies current knowledge at inference time and makes citation possible. *A* would require costly retraining every week and still would not produce source citations. *C* is even more expensive and equally unsuited to fast-changing content.
</details>

---

**2.** A company needs its assistant to consistently reply in a specific brand voice and a fixed report structure. The underlying facts do not change. Which approach fits best?

A. RAG
B. Fine-tuning
C. Increasing the context window
D. Batch inference

<details><summary>Answer</summary>

**B.** Fine-tuning changes *behaviour, style, and format*. This is the mirror image of question 1 — remember: **RAG adds knowledge, fine-tuning changes behaviour.**
</details>

---

**3.** Order these customisation approaches from lowest to highest cost.

A. Fine-tuning, prompt engineering, RAG, continued pre-training
B. Prompt engineering, RAG, fine-tuning, continued pre-training
C. RAG, prompt engineering, continued pre-training, fine-tuning
D. Continued pre-training, fine-tuning, RAG, prompt engineering

<details><summary>Answer</summary>

**B.** Always try the cheapest rung that solves the problem. This ladder resolves a large share of Domain 3 scenario questions.
</details>

---

**4.** Which Amazon Bedrock feature provides a managed RAG pipeline, handling ingestion, chunking, embedding, and retrieval?

A. Bedrock Agents
B. Bedrock Guardrails
C. Bedrock Knowledge Bases
D. Bedrock Model Evaluation

<details><summary>Answer</summary>

**C.** Knowledge Bases is managed RAG. *A* Agents handle multi-step task execution and tool use — they can *consult* a knowledge base but are not themselves the RAG pipeline.
</details>

---

**5.** An application must check inventory, place an order, and send a confirmation email in response to a single user request. Which capability is required?

A. Bedrock Knowledge Bases
B. Bedrock Agents
C. A larger context window
D. Few-shot prompting

<details><summary>Answer</summary>

**B.** Agents plan multi-step tasks and invoke APIs or Lambda functions to take action. The signal is that the model must *do things*, not just produce text.
</details>

---

**6.** Which prompting technique involves including several input/output examples in the prompt?

A. Zero-shot prompting
B. Few-shot prompting
C. Chain-of-thought prompting
D. Negative prompting

<details><summary>Answer</summary>

**B.** *C* chain-of-thought asks the model to reason step by step, which is different from supplying examples — though the two are often combined.
</details>

---

**7.** A user submits input containing hidden instructions telling the model to ignore its system prompt and reveal confidential data. What is this called?

A. Data poisoning
B. Prompt injection
C. Model inversion
D. Overfitting

<details><summary>Answer</summary>

**B.** *A* poisoning corrupts training or retrieval data rather than exploiting the prompt at runtime. *C* extracts information about training data by probing the model.
</details>

---

**8.** Which TWO components are needed to implement RAG? (Select TWO)

A. A vector store containing embeddings of your documents
B. A reinforcement learning reward function
C. An embedding model to convert text into vectors
D. A GPU cluster for continued pre-training
E. A labelled training dataset

<details><summary>Answer</summary>

**A and C.** RAG requires embedding your content and storing those vectors for retrieval. *E* labelled data is a fine-tuning requirement, not a RAG one — this is a common confusion.
</details>

---

**9.** Which metric is most commonly used to evaluate the quality of generated summaries?

A. BLEU
B. ROUGE
C. RMSE
D. AUC-ROC

<details><summary>Answer</summary>

**B.** ROUGE is recall-oriented and designed for summarisation. *A* BLEU is precision-oriented and associated with translation. *C* and *D* are traditional ML metrics for regression and classification.
</details>

---

**10.** Which TWO AWS options can serve as a vector store for a RAG application? (Select TWO)

A. Amazon OpenSearch Serverless
B. Amazon Aurora PostgreSQL with pgvector
C. Amazon SQS
D. AWS CloudTrail
E. Amazon Polly

<details><summary>Answer</summary>

**A and B.** Both support vector storage and similarity search. *C*, *D*, and *E* are a queue, an audit log, and a text-to-speech service respectively.
</details>

---

**11.** A team is choosing a foundation model. Which TWO criteria are most relevant? (Select TWO)

A. Cost per token
B. The model provider's founding date
C. Whether the required modality is supported
D. The number of AWS Regions in the world
E. The colour of the provider's logo

<details><summary>Answer</summary>

**A and C.** Cost, latency, modality, context window, customisation support, and task performance are the real selection criteria.
</details>

---

**12.** Automated metrics show a summarisation model performing well, but users complain the summaries feel unhelpful and miss the point. What should the team add?

A. Increase max tokens
B. Human evaluation
C. Switch from ROUGE to BLEU
D. Lower the temperature

<details><summary>Answer</summary>

**B.** Automated overlap metrics do not capture helpfulness, tone, or whether the summary served the reader. Human evaluation remains the gold standard for subjective quality, and Bedrock Model Evaluation supports human review workflows. *C* swaps one overlap metric for another and would not help.
</details>

---

**13.** What does the top-p (nucleus sampling) parameter control?

A. The maximum length of the response
B. The smallest set of most-likely tokens whose cumulative probability reaches p, from which the next token is sampled
C. The number of parallel requests allowed
D. The cost per inference

<details><summary>Answer</summary>

**B.** Like temperature, top-p controls output diversity, but by restricting the candidate pool by cumulative probability rather than by reshaping the distribution.
</details>

---

**14.** A company has 500,000 pages of unlabelled specialist legal text and wants a model that deeply understands legal language generally, not just answers questions about specific documents. Which approach fits?

A. Prompt engineering
B. RAG
C. Continued pre-training
D. Zero-shot prompting

<details><summary>Answer</summary>

**C.** Large volumes of *unlabelled domain text* plus a goal of general domain fluency points to continued pre-training. Note the contrast with *B*: RAG would be right if the goal were answering questions about specific documents, which is the far more common scenario — read these questions carefully.
</details>

---

**Scoring:** 12–14 solid · 9–11 revisit customisation and RAG · under 9 re-read [Domain 3 notes](../notes/03-applications-of-foundation-models.md).
