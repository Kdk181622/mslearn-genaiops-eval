# Model comparison (same 89 queries, same judge)
| Answers from | Intent | Relevance | Groundedness | Run result |
|---|---|---|---|---|
| Dataset answers (baseline) | 4.92 | 4.96 | 4.77 | 67 pass / 22 fail |
| gpt-4.1-mini (v1 prompt) | 4.90 | 4.77 | 4.14 | 81 pass / 7 fail / 1 error |
gpt-4.1-mini used 6,913 input and 13,054 output tokens for 89 answers.
Recommendation: gpt-4.1-mini is fine for simple FAQ-style queries; keep the stronger model where factual accuracy matters (groundedness pass>=5 only 33%).
Note: baseline run was throttled at judge capacity 10, so its fail count is inflated.
