# Bank Transaction Fraud Analysis

Analysis of bank transaction fraud, covering model performance, the transaction patterns most associated with fraud, and the effect of the decision threshold on recall.

## Model performance

| Metric | Score |
| --- | --- |
| ROC AUC | 0.9455 |
| PR AUC | 0.4991 |

## Fraud patterns

- **Gift Cards — 7.3%**: gift-card transactions showed a 7.3% fraud rate.
- **No Auth — 6.45%**: transactions with no authentication showed a 6.45% fraud rate.
- **IP mismatch — 11.6x**: an IP mismatch was associated with 11.6x higher fraud risk.

## Threshold and recall

At the selected decision threshold, the model achieved **72% recall**, balancing fraud detection against the volume of transactions flagged for review.

## Key takeaways

- Strong ranking performance (ROC AUC 0.9455) with PR AUC of 0.4991 on an imbalanced fraud problem.
- Gift-card purchases, missing authentication and IP mismatches are the clearest fraud signals to prioritise in monitoring rules.
- Threshold choice matters: the selected operating point captures 72% of fraud (recall).
