# Contributing

Thanks for helping. This repo exists so people can prepare for AWS certification without paying for it — every correction makes that better.

## The one hard rule: no exam content

**Do not submit questions recalled from a real AWS exam**, in any form — not reworded, not "inspired by," not "I think it was something like." Doing so violates the AWS Certification Agreement, can permanently revoke the certifications of everyone involved, and would get this repository taken down.

Every question here is written from the published exam blueprint. If you cannot point to the exam-guide task statement a question tests, it does not belong here.

Pull requests that appear to contain recalled exam content will be closed without discussion.

## What we're looking for

**Always welcome:**
- Corrections where AWS has changed a service, price, limit, or name
- Better explanations, especially of *why the wrong answers are wrong*
- New practice questions tied to a specific exam-guide task statement
- Clearer analogies for concepts people commonly trip on
- Typos, broken links, formatting fixes

**Ask first (open an issue):**
- New top-level sections or restructuring
- Translations — very welcome, but let's coordinate so we don't get three half-finished ones
- Adding images or diagrams (they're harder to keep current than text)

**Not accepted:**
- Recalled exam questions (see above)
- Links to dump sites, "premium" question banks, or paid content you own
- Full copies of AWS documentation — link to it and summarise instead
- Content for a different certification (open a new repo, and tell us — we'll link to it)

## How to contribute

1. Fork the repository and create a branch: `git checkout -b fix/rag-vs-finetuning-wording`
2. Make your change
3. Commit with a clear message describing *what changed and why*
4. Open a pull request using the template

## Style guide

- **British or American English are both fine** — just be internally consistent within a file.
- **Cite AWS documentation** for factual claims that could change. Link to `docs.aws.amazon.com`, not to a blog.
- **Prefer tables** for anything comparative. They're how this material is actually tested.
- **Keep explanations to the exam's depth.** AIF-C01 is foundational — deriving attention mechanisms or writing training code is out of scope and makes the notes harder to revise from.
- **State the discriminator.** When two services are confusable, say explicitly which word in a question points to which service.

### Practice question format

```markdown
**N.** Question text, one clear scenario.

A. Option
B. Option
C. Option
D. Option

<details><summary>Answer</summary>

**B.** Why B is right. Then why the most tempting wrong answer is wrong.
</details>
```

Every question needs: exactly one defensible correct answer (or clearly marked "Select TWO"), plausible distractors that represent real misconceptions, and an explanation that addresses at least one wrong answer.

## Accuracy over volume

A repo with 50 correct questions is worth more than one with 500 questions of which 40 are wrong. If you aren't sure a claim is current, check the docs before submitting — or open an issue instead of a PR and flag the uncertainty.

## Code of conduct

By participating you agree to the [Code of Conduct](CODE_OF_CONDUCT.md). Short version: be decent to people, especially beginners.
