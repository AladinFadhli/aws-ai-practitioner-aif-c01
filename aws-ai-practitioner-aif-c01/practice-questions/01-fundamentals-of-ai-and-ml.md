# Practice Questions — Domain 1: Fundamentals of AI and ML

10 original questions covering 20% of the exam.

---

**1.** A model achieves 97% accuracy on its training data but only 64% on new production data. What is the most likely cause?

A. Underfitting
B. Overfitting
C. Insufficient hyperparameters
D. Data drift in the training set

<details><summary>Answer</summary>

**B.** Strong training performance combined with weak generalisation is the definition of overfitting — the model memorised the training data. *A* underfitting would show poor performance on *both*. *D* drift describes production data changing over time, which is a different failure mode.
</details>

---

**2.** A retailer has millions of unlabelled customer transaction records and wants to discover natural customer segments. Which type of machine learning applies?

A. Supervised learning
B. Unsupervised learning
C. Reinforcement learning
D. Transfer learning

<details><summary>Answer</summary>

**B.** No labels plus "discover natural groupings" means clustering, which is unsupervised. *A* would require labelled segments already existing — but if they existed, there would be nothing to discover.
</details>

---

**3.** A medical screening model must avoid missing cases of a serious disease, even if that means more false alarms. Which metric should be prioritised?

A. Precision
B. Recall
C. Accuracy
D. Mean absolute error

<details><summary>Answer</summary>

**B.** Recall measures how many actual positives were found. Missing a case is a false negative, and recall is the metric that penalises those. *A* precision would be the priority if false *positives* were the costly error. *D* is a regression metric and doesn't apply to classification.
</details>

---

**4.** Which statement best describes the relationship between AI, machine learning, and deep learning?

A. They are three independent fields
B. Deep learning contains machine learning, which contains AI
C. AI contains machine learning, which contains deep learning
D. Machine learning and AI are identical; deep learning is unrelated

<details><summary>Answer</summary>

**C.** AI is the broadest term, ML is a subset of AI, and deep learning is a subset of ML. Generative AI sits inside deep learning.
</details>

---

**5.** Which TWO are examples of situations where machine learning is **not** the appropriate solution? (Select TWO)

A. Calculating sales tax according to a published rate table
B. Predicting next quarter's demand from years of sales history
C. Determining whether a number is prime
D. Classifying support tickets by topic
E. Detecting objects in warehouse camera footage

<details><summary>Answer</summary>

**A and C.** Both have exact deterministic answers computable by a rule — using ML would add cost, latency, and the possibility of being wrong, for no benefit. *B*, *D*, and *E* all involve patterns better learned than specified.
</details>

---

**6.** An application must score 40 million records overnight, with no requirement for immediate responses. Which inference type is most appropriate?

A. Real-time inference
B. Batch inference
C. Asynchronous inference
D. Serverless inference

<details><summary>Answer</summary>

**B.** Large volume, offline, latency-tolerant is the batch use case, and it is cheaper than maintaining a persistent endpoint. *A* would mean paying for an always-on endpoint you don't need.
</details>

---

**7.** Which AWS service detects bias in datasets and models and provides explanations for individual predictions?

A. Amazon SageMaker Model Monitor
B. Amazon SageMaker Clarify
C. Amazon SageMaker Ground Truth
D. Amazon Comprehend

<details><summary>Answer</summary>

**B.** Clarify covers both bias detection and feature-attribution explainability. *A* Model Monitor watches for drift *after* deployment — related but distinct.
</details>

---

**8.** A company wants to extract text, form fields, and tables from millions of scanned invoices. Which service requires the least effort?

A. Amazon SageMaker with a custom vision model
B. Amazon Textract
C. Amazon Rekognition
D. Amazon Comprehend

<details><summary>Answer</summary>

**B.** Textract is purpose-built for document text, form, and table extraction. *C* Rekognition analyses images generally but is not the document-extraction service. *A* would work but requires far more effort — and "least effort" is the qualifier deciding this question.
</details>

---

**9.** What is the difference between a parameter and a hyperparameter?

A. Parameters are set before training; hyperparameters are learned during training
B. Parameters are learned during training; hyperparameters are set before training
C. They are the same thing
D. Hyperparameters apply only to deep learning

<details><summary>Answer</summary>

**B.** Weights are learned (parameters). Learning rate, batch size, and number of epochs are chosen beforehand (hyperparameters). *A* reverses them.
</details>

---

**10.** A team is evaluating two models. Model A has slightly higher F1 score but costs eight times more per inference. What should primarily guide the decision?

A. Always choose the higher F1 score
B. Always choose the cheaper model
C. Whether the accuracy improvement justifies the cost against the business objective
D. The size of the model in parameters

<details><summary>Answer</summary>

**C.** Model selection is a business decision, not purely a technical one. The exam consistently rewards weighing technical metrics against business value and cost. *A* and *B* are both absolutist rules that ignore context.
</details>

---

**Scoring:** 8–10 solid · 6–7 review the notes · under 6 re-read [Domain 1 notes](../notes/01-fundamentals-of-ai-and-ml.md).
