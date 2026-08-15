# Domain 5 — Security, Compliance, and Governance for AI Solutions (14%)

Much of this is standard AWS security applied to AI workloads. If you have done CLF-C02, a good portion is already familiar — focus on the AI-specific parts.

---

## 5.1 Securing AI systems

### Identity and access

- **IAM roles, users, and policies** control who can invoke models, read training data, and deploy endpoints. Apply **least privilege** throughout.
- **SageMaker Role Manager** helps build appropriately-scoped roles for ML personas.
- **Bedrock**: control access to specific models and features with IAM policies. An agent should have only the permissions its task needs — an over-permissioned agent is a serious risk, because prompt injection can then trigger real actions.

### Protecting data

| Control | Purpose |
|---|---|
| **Encryption at rest (KMS)** | Training data, model artefacts, and outputs in S3, EBS, and SageMaker |
| **Encryption in transit (TLS)** | All API traffic |
| **Amazon Macie** | Discover PII in S3 before it becomes training data |
| **VPC / PrivateLink / VPC endpoints** | Keep traffic to Bedrock and SageMaker off the public internet |
| **S3 bucket policies and Block Public Access** | Prevent accidental exposure of datasets |
| **Data masking / anonymisation / tokenisation** | Remove or obscure sensitive fields before training |
| **Bedrock Guardrails PII redaction** | Strip sensitive data from prompts and responses at runtime |

**Data lineage and provenance** — knowing where training data came from, how it was transformed, and who touched it. Increasingly a regulatory requirement, and a common exam theme. Related concepts: **data cataloguing** (AWS Glue Data Catalog), **SageMaker Feature Store** for governed features, and **data retention policies**.

### AI-specific threats

- **Prompt injection** — hostile instructions in user input or retrieved documents
- **Model inversion / extraction** — probing a model to recover training data or replicate it
- **Data poisoning** — corrupting training or retrieval data
- **Membership inference** — determining whether a record was in the training set
- **Over-permissioned agents** — an agent with broad IAM rights amplifies every other vulnerability

### Bedrock data privacy

Points AWS emphasises and the exam repeats:
- Your prompts and completions are **not used to train the base foundation models**
- Your data is **not shared with model providers**
- Fine-tuned models are **private to your account**
- Data stays in the Region you choose

---

## 5.2 Governance and compliance

### Regulatory landscape

You are not expected to be a lawyer, but you should recognise these:

| Framework | Relevance |
|---|---|
| **GDPR** | EU data protection; consent, right to erasure, data residency |
| **HIPAA** | US healthcare data; Bedrock and several AI services are HIPAA-eligible under a BAA |
| **ISO 27001 / SOC 1, 2, 3** | Information security certifications AWS holds |
| **PCI DSS** | Payment card data |
| **EU AI Act** | Risk-tiered regulation of AI systems |
| **NIST AI Risk Management Framework** | Voluntary framework for managing AI risk |
| **ISO/IEC 42001** | AI management system standard |
| **Algorithmic accountability laws** | Emerging requirements to explain and audit automated decisions |

Industry-specific requirements (financial services, healthcare, government) usually mean stricter explainability, auditability, and human oversight.

### Governance services

| Service | Purpose |
|---|---|
| **AWS CloudTrail** | Audit log of every API call — who invoked which model, when |
| **AWS Config** | Records resource configuration and evaluates compliance rules |
| **AWS Audit Manager** | Collects evidence continuously to support audits |
| **AWS Artifact** | Download AWS compliance reports and agreements (including the BAA) |
| **Amazon CloudWatch** | Metrics, logs, and alarms for model invocations and performance |
| **AWS Organizations + SCPs** | Restrict which accounts may use which AI services or Regions |
| **SageMaker Model Cards / Model Registry** | Document and version models through their lifecycle |
| **SageMaker Model Monitor** | Detect drift and quality degradation after deployment |
| **AWS Trusted Advisor** | Account-level best-practice checks |

### Governance practices

- **Policies and standards** — acceptable use, approved models, data classification rules
- **Review cadences** — periodic re-evaluation of deployed models
- **Model inventory** — know every model in production and who owns it
- **Monitoring and drift detection** — models degrade as the world changes
- **Incident response** — a defined path for handling harmful or incorrect outputs
- **Transparency artefacts** — model cards and documented limitations
- **Training** — staff who deploy AI understand its failure modes

### Shared responsibility applied to AI

The model still holds:
- **AWS** secures the infrastructure, the managed service, and the underlying model hosting.
- **You** are responsible for your data, your prompts, your fine-tuning datasets, your access controls, your guardrail configuration, how you use outputs, and whether your application meets the regulations that apply to your industry.

Nobody can outsource responsibility for the *decisions* an AI system informs.

---

## Quick self-check

1. Which service records who invoked a Bedrock model and when?
2. Does AWS use your Bedrock prompts to train its base models?
3. How do you keep traffic between your VPC and Bedrock off the public internet?
4. Which service discovers PII in S3 before it becomes training data?
5. Which service continuously collects evidence for audits?
6. What is data lineage, and why does it matter?

<details><summary>Answers</summary>

1. AWS CloudTrail.
2. No.
3. VPC endpoints / AWS PrivateLink.
4. Amazon Macie.
5. AWS Audit Manager.
6. The record of where data came from and how it was transformed — increasingly required by regulators and essential for reproducing or defending a model's behaviour.
</details>

⬅️ Back to [README](../README.md) · Next: [practice questions](../practice-questions/)
