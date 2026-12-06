# Threshold analysis (judge: gpt-5-mini, 89 items)
| Metric | Mean | Pass >=3 | Pass >=4 | Pass >=5 |
|---|---|---|---|---|
| Intent resolution | 4.92 | 100% | 100% | 92.4% |
| Relevance | 4.96 | 100% | 100% | 96.4% |
| Groundedness | 4.77 | 95.1% | 95.1% | 86.9% |
Pass rates are over scored items (66/55/61). Portal counts unscored items as not passed (88%/74%/83%).
Recommendation: keep 3 for CI gating; track >=4 for groundedness as the release bar. Raise judge capacity so every item is scored.
