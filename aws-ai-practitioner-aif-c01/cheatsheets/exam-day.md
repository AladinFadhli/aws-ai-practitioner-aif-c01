# Exam Day Notes — AIF-C01

## Readiness
You are ready at **80%+** across all five domains, with none below 70%. Book the exam once you get there.

## Format specifics
AIF-C01 uses more question types than most foundational exams: multiple choice, multiple response, **ordering**, **matching**, and **case study**. Ordering and matching questions have no partial credit — get the whole sequence right or score zero. Practise the customisation cost ladder until it's automatic, since it is the most likely ordering question.

## Time
65 questions in 90 minutes ≈ 83 seconds each. Flag anything over 90 seconds and move on. Never leave a blank — there is no penalty for a wrong answer.

## Highest-yield facts to hold in your head
1. **RAG adds knowledge; fine-tuning changes behaviour.**
2. Cost ladder: prompt engineering < RAG < fine-tuning < continued pre-training.
3. Temperature down = more consistent and factual.
4. Guardrails = block topics, filter harmful content, redact PII.
5. Clarify = bias and explainability. Model Monitor = drift after deployment.
6. Bedrock does not use your prompts to train base models.
7. ROUGE = summarisation. BLEU = translation.
8. Precision = false positives are costly. Recall = false negatives are costly.
9. Artifact = AWS's reports. Audit Manager = your evidence.
10. Human evaluation is still the gold standard for subjective quality.

## Question strategy
- **Read the last sentence first** on long scenarios — the actual question usually lives there.
- **Find the qualifier:** "least operational overhead", "most cost-effective", "highest accuracy", "with no code". It decides between two otherwise valid answers.
- **"Least operational overhead"** → managed and serverless: Bedrock over SageMaker, a pre-trained AI service over either.
- **Responsible AI questions** — pick the answer naming a *specific mechanism*, not the one expressing good intentions.
- **Eliminate first.** Two options are usually clearly wrong.
- **Invented service names** are a common distractor. If you have never heard of it, be suspicious.

## Common traps
- Choosing fine-tuning when the scenario is about *current or changing information* (that's RAG).
- Choosing RAG when the scenario is about *style and tone* (that's fine-tuning).
- Confusing knowledge cutoff with context window.
- Picking Comprehend when the question is about scanning S3 at scale (that's Macie).
- Picking Agents when the question only needs retrieval (that's Knowledge Bases).
- Assuming a bigger model is always the right answer — cost and latency are usually part of the question.

## Afterwards
Pass/fail typically appears on screen, with section-level feedback in your certification account within a few days. A failed attempt has a 14-day waiting period — the feedback tells you exactly which domain to fix.

Good luck. This exam rewards knowing what things are *for*, and what they cost.
