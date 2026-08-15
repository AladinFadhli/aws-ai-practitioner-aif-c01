# AWS Certified AI Practitioner (AIF-C01) — Community Study Guide

Free, open study notes, practice questions, and cheat sheets for the **AWS Certified AI Practitioner** exam, organised around the official exam domains.

> **No braindumps.** Every question in this repo is written from scratch against the published exam blueprint. Real exam questions are covered by the AWS Certification NDA, and posting them results in permanent revocation of all your AWS certifications. Contributions containing recalled exam content will be rejected.

---

## Exam at a glance

| | |
|---|---|
| **Exam code** | AIF-C01 |
| **Level** | Foundational |
| **Questions** | 65 total (50 scored, 15 unscored) |
| **Time** | 90 minutes |
| **Format** | Multiple choice, multiple response, ordering, matching, case study |
| **Passing score** | 700 / 1000 (scaled) |
| **Cost** | 100 USD (varies by region) |
| **Recommended experience** | Up to 6 months exposure to AI/ML on AWS. **No coding required** |
| **Validity** | 3 years |

> Always confirm current format, pricing, and policy against the [official exam page](https://aws.amazon.com/certification/certified-ai-practitioner/).

## Domain weightings

| # | Domain | Weight | Notes |
|---|---|---|---|
| 1 | [Fundamentals of AI and ML](notes/01-fundamentals-of-ai-and-ml.md) | 20% | Vocabulary, learning types, the ML lifecycle |
| 2 | [Fundamentals of Generative AI](notes/02-fundamentals-of-generative-ai.md) | 24% | Tokens, embeddings, foundation models, AWS GenAI services |
| 3 | [Applications of Foundation Models](notes/03-applications-of-foundation-models.md) | 28% | RAG, prompting, customisation, evaluation |
| 4 | [Guidelines for Responsible AI](notes/04-responsible-ai.md) | 14% | Bias, fairness, transparency, guardrails |
| 5 | [Security, Compliance, and Governance](notes/05-security-compliance-governance.md) | 14% | IAM for AI, data protection, regulation |

**Domains 2 and 3 together are 52% of the exam** — over half the questions are about foundation models and generative AI. Domain 3 is both the largest and the most technical.

Domains 4 and 5 are only 14% each, but they are the *easiest points on the exam*. The material is finite and concrete. People skip them and lose marks they should not lose.

## Repository layout

```
notes/                Domain-by-domain study notes
practice-questions/   Original practice questions with full explanations
cheatsheets/          Condensed reference for final review
flashcards/           CSV deck importable into Anki or Quizlet
study-plan/           A 3-week plan and a self-assessment tracker
resources.md          Curated free and paid resources
```

## Who this exam is for

AIF-C01 tests whether you can make **good decisions about AI**, not whether you can build models. You will not be asked to write Python, tune hyperparameters, or configure a training job. You *will* be asked which approach fits a business scenario, what a technique costs, and where it goes wrong.

If you want the hands-on engineering exam instead, look at **MLA-C01** (Machine Learning Engineer – Associate).

## How to answer AIF-C01 questions

- **"Most cost-effective way to customise a model"** — the cost ladder runs prompt engineering < RAG < fine-tuning < continued pre-training < training from scratch. Pick the lowest rung that actually solves the problem.
- **"The model needs current or proprietary information"** — that is RAG, not fine-tuning. Fine-tuning changes *behaviour and style*; RAG supplies *knowledge*.
- **Scenario questions with several technically-correct options.** One will be the purpose-built service. AWS tests whether you know what each service is *for*.
- **Responsible AI questions** usually have one answer that names a specific mechanism (Guardrails, Clarify, Model Cards, A2I) and three that are vague good intentions. Pick the mechanism.
- **Watch for "no code" constraints** — that usually rules out SageMaker in favour of Bedrock or a pre-trained AI service.

## Contributing

Corrections and new practice questions are welcome. Read [CONTRIBUTING.md](CONTRIBUTING.md) first, particularly the rules on question originality.

This is a fast-moving area — foundation model names, Bedrock features, and pricing change frequently. **Corrections to stale content are the single most valuable contribution here.**

## Disclaimer

This is a community project, not affiliated with, endorsed by, or sponsored by Amazon Web Services. "AWS" and "Amazon Web Services" are trademarks of Amazon.com, Inc. or its affiliates. The [official exam guide](https://docs.aws.amazon.com/aws-certification/latest/ai-practitioner-01/ai-practitioner-01.html) is always authoritative.

## License

[MIT](LICENSE) for code and structure; study content under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
