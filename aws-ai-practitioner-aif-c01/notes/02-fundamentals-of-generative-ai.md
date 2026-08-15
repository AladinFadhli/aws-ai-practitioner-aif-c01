# Domain 2 — Fundamentals of Generative AI (24%)

The conceptual core of the exam. Get the vocabulary precise here and Domain 3 becomes much easier.

---

## 2.1 Generative AI concepts

### Foundation models

A **foundation model (FM)** is a large model pre-trained on a vast, broad dataset using self-supervised learning, which can then be adapted to many downstream tasks. **Large language models (LLMs)** are foundation models for text.

The key property: one model, many tasks. This is why the economics differ from traditional ML, where you trained a separate model per task.

### Core vocabulary

| Term | Meaning |
|---|---|
| **Token** | The unit a model reads and generates — roughly ¾ of a word in English. **You are billed per token, input and output** |
| **Embedding** | A numeric vector representing the meaning of text, images, or other data |
| **Vector** | The array of numbers that is an embedding |
| **Vector database** | Stores embeddings and finds semantically similar items |
| **Chunking** | Splitting documents into pieces small enough to embed and retrieve usefully |
| **Context window** | The maximum tokens a model can consider at once (prompt + response) |
| **Prompt** | The input instruction given to the model |
| **Completion / inference** | The model's generated output |
| **Transformer** | The neural architecture behind most modern LLMs; uses attention to weigh relationships between tokens |
| **Diffusion model** | Architecture behind most image generation; iteratively denoises random noise into an image |
| **Multimodal** | Handles more than one data type (e.g. text + image input) |
| **Temperature** | Inference parameter controlling randomness |

**Embeddings are the concept most often under-learned.** Two texts with similar meaning have embeddings that are close together in vector space, even if they share no words. This is what makes semantic search — and therefore RAG — work.

### How LLMs actually generate text

The model predicts the most likely next token given everything before it, appends it, and repeats. It is doing sophisticated pattern completion, not fact lookup. This single fact explains **hallucination**: the model will produce a fluent, plausible, confidently-worded answer even when it has no grounding for it, because fluency and truth are separate properties of its output.

---

## 2.2 Capabilities and limitations

### Common use cases

- **Summarisation** — long documents into briefs
- **Chatbots and virtual assistants**
- **Content generation** — marketing copy, product descriptions
- **Code generation and explanation**
- **Translation**
- **Question answering over documents**
- **Information extraction** — pulling structured fields from unstructured text
- **Image, audio, and video generation**
- **Data augmentation** — generating synthetic training data
- **Search and recommendation** — via embeddings

### Advantages

- **Adaptability** — one model handles many tasks
- **Responsiveness** — results in seconds without a training project
- **Simplicity** — no ML expertise or labelled dataset required
- **Speed to value** — prototype in hours rather than months

### Limitations — expect several questions here

| Limitation | What it means |
|---|---|
| **Hallucination** | Generates confident, fluent, false content |
| **Non-determinism** | The same prompt can produce different outputs |
| **Knowledge cutoff** | Knows nothing after its training data ends |
| **No inherent access to your data** | It has never seen your internal documents |
| **Interpretability** | Hard to explain why a specific output was produced |
| **Bias** | Reflects and can amplify bias in training data |
| **Cost and latency** | Larger models cost more per token and respond more slowly |
| **Context window limits** | Cannot consider unlimited input |
| **Prompt injection risk** | Malicious input can subvert instructions |

The two limitations that drive most architectural answers on this exam: **knowledge cutoff** and **no access to your data**. Both are solved by RAG, not by fine-tuning.

---

## 2.3 AWS generative AI services

### Amazon Bedrock

The central service for this exam. Fully managed, **serverless** access to foundation models from multiple providers through a single API. Key characteristics:

- **Choice of models** — Amazon Nova and Titan, Anthropic Claude, Meta Llama, Mistral, Cohere, AI21, Stability AI, and others
- **No infrastructure to manage**
- **Your data is not used to train the base models**, and does not leave your control
- **Private customisation** — fine-tuned copies of a model are private to you
- Integrates with IAM, KMS, CloudWatch, CloudTrail, and PrivateLink

Bedrock features worth knowing by name:

| Feature | Purpose |
|---|---|
| **Knowledge Bases** | Managed RAG — ingests your data, handles chunking, embedding, and retrieval |
| **Agents** | Multi-step task execution; the model plans and calls APIs/functions |
| **Guardrails** | Configurable safety filters on inputs and outputs |
| **Model Evaluation** | Compare models automatically or with human review |
| **Flows** | Visually build and orchestrate generative AI workflows |
| **Provisioned Throughput** | Reserved capacity for consistent, high-volume workloads |
| **Custom model import / fine-tuning** | Adapt a model with your own data |

### Other services

| Service | What it is |
|---|---|
| **Amazon Q Developer** | Generative AI assistant for coding, debugging, and AWS guidance |
| **Amazon Q Business** | Generative AI assistant grounded in your enterprise data |
| **Amazon SageMaker JumpStart** | Deploy and fine-tune foundation models with more control than Bedrock |
| **PartyRock** | Free, no-code playground for building generative AI apps |
| **Amazon Nova** | Amazon's own family of foundation models |
| **Amazon Titan** | Amazon's earlier FM family, including Titan Embeddings |

**Bedrock vs SageMaker JumpStart:** Bedrock is serverless and API-first — choose it when the question emphasises *least operational overhead*. JumpStart gives you infrastructure control and deeper customisation — choose it when the question emphasises *full control over the model and hosting*.

### Cost considerations

- **On-Demand** — pay per input and output token. Best for variable or exploratory workloads.
- **Batch** — process many requests at a discount, for latency-tolerant work.
- **Provisioned Throughput** — hourly commitment for guaranteed capacity. Best for steady, high-volume production traffic, and **required for some customised models**.

Cost drivers to remember: **number of tokens (in and out), model size/choice, request volume, and whether you're paying for provisioned capacity.** A smaller model with a well-engineered prompt often beats a larger model, at a fraction of the cost.

---

## Quick self-check

1. What is a token, and why does it matter commercially?
2. Why do LLMs hallucinate?
3. Your model needs to answer questions about documents written last week. Fine-tune or RAG?
4. Which Bedrock feature provides managed retrieval-augmented generation?
5. Which pricing mode suits steady, high-volume production traffic?
6. Does Amazon use your Bedrock prompts to train its base models?

<details><summary>Answers</summary>

1. Roughly ¾ of an English word; the unit you are billed on, for both input and output.
2. They predict the statistically likely next token rather than retrieving facts — fluency and truth are independent properties of the output.
3. RAG. Fine-tuning changes behaviour and style, not knowledge of recent documents.
4. Bedrock Knowledge Bases.
5. Provisioned Throughput.
6. No.
</details>

➡️ Next: [Domain 3 — Applications of Foundation Models](03-applications-of-foundation-models.md)
