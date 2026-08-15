# AI Services at a Glance — AIF-C01

What each service does, and the phrase in a question that points to it.

## Generative AI

| Service | What it is | Question signal |
|---|---|---|
| **Amazon Bedrock** | Serverless API access to foundation models from many providers | "Foundation models", "generative AI", "least operational overhead" |
| **Bedrock Knowledge Bases** | Managed RAG pipeline | "Ground responses in our documents", "managed RAG" |
| **Bedrock Agents** | Multi-step task execution and tool/API calling | "Complete a multi-step task", "call our APIs" |
| **Bedrock Guardrails** | Safety filters on prompts and responses | "Block topics", "filter harmful content", "redact PII" |
| **Bedrock Model Evaluation** | Automatic and human evaluation of models | "Compare models", "human review of quality" |
| **Bedrock Flows** | Visual orchestration of generative AI workflows | "Build a workflow visually" |
| **Provisioned Throughput** | Reserved Bedrock capacity | "Guaranteed throughput", "steady high volume" |
| **Amazon Q Developer** | AI assistant for coding and AWS guidance | "Help developers write code" |
| **Amazon Q Business** | AI assistant grounded in enterprise data | "Answer employee questions from company data" |
| **SageMaker JumpStart** | Deploy and fine-tune FMs with infrastructure control | "Full control over model hosting" |
| **PartyRock** | Free no-code GenAI playground | "Experiment", "no code", "free" |
| **Amazon Nova / Titan** | Amazon's own foundation model families | — |

## Classic ML platform

| Service | What it is | Question signal |
|---|---|---|
| **SageMaker AI** | Build, train, tune, deploy custom models | "Custom model on our own data" |
| **SageMaker Canvas** | No-code ML for analysts | "Business analysts", "no code", "predictions" |
| **SageMaker Studio** | ML development environment | "IDE for ML" |
| **SageMaker Data Wrangler** | Visual data prep and feature engineering | "Prepare and transform training data" |
| **SageMaker Feature Store** | Central repository of curated features | "Reuse features across teams" |
| **SageMaker Ground Truth** | Data labelling with human workforces | "Label our dataset" |
| **SageMaker Clarify** | Bias detection and explainability | "Detect bias", "explain predictions" |
| **SageMaker Model Monitor** | Drift and quality monitoring in production | "Performance declining over time", "drift" |
| **SageMaker Model Cards** | Document a model's intent, data, limitations | "Document our model for governance" |
| **Amazon A2I** | Human review workflows for predictions | "Human in the loop", "review low-confidence results" |

## Pre-trained AI services

| Service | Task | Question signal |
|---|---|---|
| **Rekognition** | Image and video analysis | "Detect objects/faces in images" |
| **Textract** | Document text, forms, tables | "Extract data from scanned documents/invoices" |
| **Comprehend** | NLP — sentiment, entities, topics, PII in text | "Analyse sentiment", "extract entities from text" |
| **Transcribe** | Speech → text | "Transcribe audio" |
| **Polly** | Text → speech | "Read text aloud", "generate voice" |
| **Translate** | Language translation | "Translate between languages" |
| **Lex** | Conversational chatbots | "Build a chatbot with intents" |
| **Kendra** | Intelligent enterprise search | "Search across enterprise content" |
| **Personalize** | Recommendations | "Recommend products to users" |
| **Forecast** | Time-series forecasting | "Predict future demand" |
| **Fraud Detector** | Fraud detection | "Detect fraudulent transactions" |

## Security and governance for AI

| Service | Purpose |
|---|---|
| **IAM** | Who can invoke which models and access which data |
| **KMS** | Encryption of training data, model artefacts, outputs |
| **Macie** | Discover PII in S3 before it becomes training data |
| **PrivateLink / VPC endpoints** | Keep AI service traffic off the public internet |
| **CloudTrail** | Audit log of model invocations and API calls |
| **CloudWatch** | Metrics, logs, and alarms |
| **Config** | Configuration compliance over time |
| **Audit Manager** | Continuous evidence collection for audits |
| **Artifact** | Download AWS compliance reports and the BAA |
| **Organizations + SCPs** | Restrict which accounts and Regions may use AI services |

## Service selection ladder

1. **Pre-trained AI service** — a purpose-built API exists for the task. Cheapest, fastest, no ML skills.
2. **Bedrock** — you need generative capability or a foundation model.
3. **SageMaker** — you need a custom model trained on your own data.

When a question stresses **"least operational overhead"** or **"no ML expertise"**, move *up* this list. When it stresses **"full control"** or **"custom model"**, move down.
