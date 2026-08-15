# Practice Questions — Domain 5: Security, Compliance, and Governance

10 original questions covering 14% of the exam.

---

**1.** Which service records which IAM principal invoked a foundation model and when?

A. Amazon CloudWatch
B. AWS CloudTrail
C. AWS Config
D. Amazon Macie

<details><summary>Answer</summary>

**B.** CloudTrail is the API audit log — identity, action, time, source IP. *A* CloudWatch tracks metrics and logs about performance; *C* Config records resource configuration state.
</details>

---

**2.** A company must ensure that traffic between its VPC and Amazon Bedrock never traverses the public internet. What should it use?

A. AWS Direct Connect
B. VPC endpoints / AWS PrivateLink
C. Amazon CloudFront
D. AWS WAF

<details><summary>Answer</summary>

**B.** PrivateLink and VPC endpoints keep service traffic on the AWS network. *A* Direct Connect addresses connectivity from an on-premises data centre, which is a different problem.
</details>

---

**3.** Which TWO statements about data privacy in Amazon Bedrock are correct? (Select TWO)

A. Prompts and completions are used to train the base foundation models
B. Prompts and completions are not used to train the base foundation models
C. Fine-tuned models are shared with the model provider
D. Fine-tuned models are private to your account
E. Data is automatically replicated to all AWS Regions

<details><summary>Answer</summary>

**B and D.** These are points AWS emphasises repeatedly and the exam tests directly. *E* is false — your data stays in the Region you select.
</details>

---

**4.** Before using a customer dataset for fine-tuning, a team needs to identify personally identifiable information stored in Amazon S3. Which service?

A. Amazon Macie
B. Amazon GuardDuty
C. Amazon Inspector
D. Amazon Comprehend

<details><summary>Answer</summary>

**A.** Macie discovers and classifies sensitive data in S3. *D* Comprehend can detect PII within text you pass to it, but Macie is the service designed to scan S3 storage at scale.
</details>

---

**5.** A Bedrock Agent has been granted broad IAM permissions across many services. Why is this a significant risk?

A. It increases the token cost of each request
B. A successful prompt injection could cause the agent to take damaging real-world actions
C. It prevents the agent from using knowledge bases
D. It reduces the model's context window

<details><summary>Answer</summary>

**B.** An over-permissioned agent turns a prompt-level vulnerability into an infrastructure-level one. Least privilege matters more, not less, when a model can act.
</details>

---

**6.** Which service continuously collects evidence to support compliance audits?

A. AWS Artifact
B. AWS Audit Manager
C. AWS Trusted Advisor
D. AWS Organizations

<details><summary>Answer</summary>

**B.** Audit Manager collects evidence for *your* audits. *A* Artifact is where you *download AWS's* compliance reports — the pairing is tested in both directions.
</details>

---

**7.** Which TWO controls protect training data at rest and in transit? (Select TWO)

A. Encryption with AWS KMS
B. Setting the model temperature to zero
C. TLS for all API traffic
D. Increasing the context window
E. Using few-shot prompting

<details><summary>Answer</summary>

**A and C.** *B*, *D*, and *E* are inference behaviour settings with no bearing on data protection.
</details>

---

**8.** An organisation must restrict which AWS accounts are permitted to use generative AI services and in which Regions. What is the most appropriate mechanism?

A. Security groups
B. Service Control Policies in AWS Organizations
C. Network ACLs
D. Amazon CloudFront

<details><summary>Answer</summary>

**B.** SCPs set a permissions ceiling across accounts and can restrict services and Regions. *A* and *C* are network controls, not service-authorisation controls.
</details>

---

**9.** What is data lineage, and why does it matter for AI governance?

A. The order in which records were inserted into a database; it improves query speed
B. The record of where data originated and how it was transformed; it supports auditability, reproducibility, and regulatory compliance
C. The physical location of data centres; it determines latency
D. The number of copies of a dataset; it determines durability

<details><summary>Answer</summary>

**B.** Regulators increasingly require organisations to demonstrate what a model was trained on and how that data was handled.
</details>

---

**10.** Under the shared responsibility model applied to a Bedrock workload, which of these is the **customer's** responsibility?

A. Physical security of the data centres hosting the model
B. Patching the underlying model-hosting infrastructure
C. Configuring guardrails, access controls, and deciding how outputs are used
D. Maintaining the availability of the Bedrock service

<details><summary>Answer</summary>

**C.** AWS secures the infrastructure and the managed service; you remain responsible for your data, your configuration, and — crucially — the decisions your application makes with model outputs.
</details>

---

**Scoring:** 9–10 solid · 7–8 review · under 7 re-read [Domain 5 notes](../notes/05-security-compliance-governance.md).
