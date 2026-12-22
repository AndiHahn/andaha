# AI usage — ANDAHA-1

Costs in USD as reported by Claude Code (an estimate).

## By phase and model

| Phase | Model | Calls | Input | Output | Cache read | Cache write | USD |
|---|---|---|---|---|---|---|---|
| brainstorming | claude-opus-5-5 | 1 | 14 | 6466 | 233973 | 48876 | 0.57 |
| planning | claude-opus-5-5 | 1 | 12 | 8165 | 200974 | 50927 | 0.61 |
| implementing | claude-sonnet-5-5 | 4 | 98 | 24338 | 1758502 | 278555 | 1.40 |
| implementing | claude-haiku-5-5 | 1 | 28 | 19837 | 658325 | 228277 | 0.05 |
| implementing | claude-opus-5-5 | 2 | 96 | 30216 | 2891819 | 236994 | 2.69 |
| verifying | claude-sonnet-5-5 | 1 | 10 | 1544 | 53855 | 19083 | 0.10 |
| finishing | claude-haiku-5-5 | 1 | 6 | 6659 | 58481 | 41789 | 0.01 |
| review-feedback | claude-opus-5-5 | 1 | 10 | 1635 | 125856 | 33695 | 0.33 |

## By model

| Model | Calls | Input | Output | Cache read | Cache write | USD |
|---|---|---|---|---|---|---|
| claude-opus-5-5 | 5 | 132 | 46482 | 3452622 | 370492 | 4.20 |
| claude-sonnet-5-5 | 5 | 108 | 25882 | 1812357 | 297638 | 1.50 |
| claude-haiku-5-5 | 2 | 34 | 26496 | 716806 | 270066 | 0.06 |

**Total: 11 Claude calls, $5.76**
