# Practice Questions — Domain 2: Fundamentals of Generative AI

12 original questions covering 24% of the exam.

---

**1.** What is a token in the context of large language models?

A. An authentication credential for the model API
B. Roughly three-quarters of an English word, and the unit models process and bill on
C. A single character of input
D. One complete sentence

<details><summary>Answer</summary>

**B.** Tokens are sub-word units. They matter commercially because Bedrock and similar services bill per input *and* output token. *A* confuses the ML meaning with the security meaning of "token."
</details>

---

**2.** Why do large language models hallucinate?

A. They deliberately deceive users
B. They predict statistically likely next tokens rather than retrieving verified facts
C. Their training data is always incorrect
D. Hallucination only occurs at high temperature settings

<details><summary>Answer</summary>

**B.** The generation process optimises for plausible continuation, and fluency is independent of truth. *D* is tempting — higher temperature can increase it — but hallucination occurs at low temperature too.
</details>

---

**3.** A company wants to build a semantic search feature where "how do I reset my password" matches a document titled "credential recovery procedure," despite sharing no keywords. Which concept makes this possible?

A. Tokenisation
B. Embeddings
C. Temperature
D. Chunking

<details><summary>Answer</summary>

**B.** Embeddings place semantically similar text close together in vector space regardless of shared vocabulary. *D* chunking is part of the pipeline but isn't what creates the semantic match.
</details>

---

**4.** Which TWO statements about Amazon Bedrock are correct? (Select TWO)

A. It provides access to foundation models from multiple providers through a single API
B. It requires you to provision and manage EC2 instances
C. Your prompts and completions are used to train the base foundation models
D. It is serverless
E. It supports only Amazon-built models

<details><summary>Answer</summary>

**A and D.** Bedrock is serverless and multi-provider. *B* is false — that would be closer to SageMaker. *C* is explicitly false and is a fact AWS emphasises. *E* is false; Anthropic, Meta, Mistral, Cohere, AI21, and Stability models are all available.
</details>

---

**5.** An application's responses are too random and inconsistent for a factual customer support use case. Which adjustment helps most?

A. Increase temperature
B. Decrease temperature
C. Increase max tokens
D. Remove stop sequences

<details><summary>Answer</summary>

**B.** Lower temperature makes output more focused and deterministic. *A* would make the problem worse. *C* affects length, not randomness.
</details>

---

**6.** What is a context window?

A. The time period covered by the model's training data
B. The maximum number of tokens the model can consider at once, including prompt and response
C. The number of users who can query the model simultaneously
D. The geographic Region where the model runs

<details><summary>Answer</summary>

**B.** *A* describes the knowledge cutoff, which is a genuinely different concept and the most common wrong pick here.
</details>

---

**7.** A team needs a free, no-code environment to experiment with generative AI app ideas before committing to a build. What should they try?

A. Amazon SageMaker Studio
B. PartyRock
C. Amazon Bedrock Provisioned Throughput
D. AWS CloudFormation

<details><summary>Answer</summary>

**B.** PartyRock is AWS's free no-code playground for building generative AI applications. *A* requires ML tooling knowledge; *C* is a paid capacity commitment, the opposite of low-commitment experimentation.
</details>

---

**8.** Which TWO are genuine limitations of foundation models? (Select TWO)

A. They cannot process text
B. They may produce fluent but factually incorrect output
C. They have a knowledge cutoff and no inherent access to your private data
D. They always produce identical output for identical input
E. They cannot be customised

<details><summary>Answer</summary>

**B and C.** Hallucination and knowledge limitations are the two limitations that drive most architectural decisions on this exam. *D* is backwards — non-determinism is itself a limitation. *E* is false.
</details>

---

**9.** A production workload sends a consistently high volume of requests and needs guaranteed throughput and predictable cost. Which Bedrock pricing mode fits?

A. On-Demand
B. Provisioned Throughput
C. Batch
D. Free Tier

<details><summary>Answer</summary>

**B.** Provisioned Throughput reserves capacity for an hourly commitment. *A* is better for variable or exploratory usage; *C* suits latency-tolerant bulk work.
</details>

---

**10.** Which architecture underlies most modern large language models?

A. Convolutional neural network
B. Transformer
C. Diffusion model
D. Recurrent neural network

<details><summary>Answer</summary>

**B.** Transformers, using attention mechanisms. *C* diffusion underlies most *image* generation — a distinction the exam does test.
</details>

---

**11.** A marketing team wants a service that answers employee questions grounded in the company's internal documents, with minimal development effort. Which is the best fit?

A. Amazon Q Business
B. Amazon SageMaker training job
C. Amazon Polly
D. Amazon Comprehend

<details><summary>Answer</summary>

**A.** Q Business is the enterprise assistant designed to work over your organisation's data. *B* is a build-it-yourself path with far more effort; *C* and *D* address entirely different tasks.
</details>

---

**12.** Which factor most directly drives the cost of a Bedrock on-demand workload?

A. The number of IAM users in the account
B. The number of input and output tokens processed
C. The size of the S3 bucket storing results
D. The number of Availability Zones used

<details><summary>Answer</summary>

**B.** On-demand billing is per token, both directions. This is why prompt efficiency is a genuine cost lever, not just a style preference.
</details>

---

**Scoring:** 10–12 solid · 7–9 review weak areas · under 7 re-read [Domain 2 notes](../notes/02-fundamentals-of-generative-ai.md).
