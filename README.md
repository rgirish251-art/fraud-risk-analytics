# Fraud Risk Analytics & Investigation Prioritisation

**Girish Ramachandran | Operations Strategy · Business Analytics · AI-Assisted Problem Solving**

> Independent case study based on an earlier analytical exercise. The original findings and the December 2026 reconstruction are distinguished throughout. Only aggregate results are presented; no underlying transaction records or individual account identifiers are included.

## Executive summary

The business question was not how to build a fraud classifier. It was how to narrow a large unlabelled customer population to a small, explainable investigation queue. I approached the problem using customer-level behavioural metrics, transaction-pattern analysis and a structured manual review, with ChatGPT as a thought partner.

The case materials contained 10,300 registered customers, including 300 previously identified fraud accounts (2.91%) and 10,000 accounts not previously identified. My recovered workbook for the latter population contains **674,108 unique transaction attempts across 7,722 transacting accounts and 29 currencies**. The July 2026 submission documented a shortlist of five accounts for further investigation; these were not confirmed fraud cases.

## Data scope and integrity

| Metric | Count |
|---|---:|
| Registered accounts | 10,300 |
| Known fraud accounts | 300 |
| Accounts not previously identified as fraud | 10,000 |
| Unlabelled accounts represented in the recovered transaction workbook | 7,722 |
| Unlabelled accounts absent from this workbook | 2,278 |
| Transaction attempts in the recovered workbook | 674,108 |
| Unique transaction IDs | 674,108 |
| Duplicate transaction IDs | 0 |
| Currencies | 29 |

The recovered workbook contains no transactions belonging to the 300 known-fraud accounts. The known-fraud calibration described in my original report therefore cannot be independently recreated from this workbook alone. It would be misleading to present 674,108 as the entire original assessment dataset.

### Transaction composition

<img width="1600" height="1512" alt="Txn composition" src="https://github.com/user-attachments/assets/07e15559-730e-4dd3-9291-1bd33e858609" />


| Transaction type | Attempts | Share of attempts |
|---|---:|---:|
| Card payment | 429,721 | 63.75% |
| Top-up | 128,769 | 19.10% |
| P2P | 55,902 | 8.29% |
| ATM | 45,088 | 6.69% |
| Bank transfer | 14,628 | 2.17% |

| Transaction outcome | Attempts | Share of attempts |
|---|---:|---:|
| Completed | 574,023 | 85.15% |
| Declined | 43,448 | 6.45% |
| Reverted | 37,478 | 5.56% |
| Failed | 16,104 | 2.39% |
| Pending | 2,471 | 0.37% |
| Cancelled | 495 | 0.07% |
| Recorded | 89 | 0.01% |

The transaction-type percentages above are **by number of attempts**, not monetary value. More than half of the attempts are card payments. A declined attempt is not necessarily fraudulent: payment outcomes require context.

## Hypothesis-led metric design

The first hypothesis was that suspicious activity may involve abrupt escalation in attempted amounts. I defined the Behavioural Anomaly Ratio (BAR) as the average of the three largest attempted amounts divided by the median of all remaining amounts. I included unsuccessful attempts to capture behaviour, not just completed payments.

The second hypothesis was that unusually high declined amounts relative to completed amounts may corroborate other indicators. I defined the Decline Escalation Ratio (DER) as the average declined amount divided by the average completed amount. A high value indicates a potential review signal, not guilt. BAR measures a difference in magnitude, not the timing of an escalation; DER measures relative amounts, not the frequency of declines. A time-window analysis and decline-rate metric would test those hypotheses more directly.

For this reconstruction, BAR is unavailable with fewer than four valid attempts or a non-positive denominator; DER is unavailable if either state group is missing or the completed mean is non-positive. An undefined ratio is not converted to zero.

### Reconstructed distributions using the cached workbook's standard amount field

These are independently recalculated on the 7,722 accounts in the recovered workbook; they are not claims about the original calibration or a deployed fraud model.

| BAR bucket | Accounts | % of 7,722 |
|---|---:|---:|
| 1–<10 | 1,832 | 23.72% |
| 10–<100 | 3,547 | 45.93% |
| 100–<1,000 | 705 | 9.13% |
| ≥1,000 | 176 | 2.28% |
| Unavailable | 1,462 | 18.93% |

| DER bucket | Accounts | % of 7,722 |
|---|---:|---:|
| <1 | 2,825 | 36.58% |
| 1–<10 | 1,452 | 18.80% |
| 10–<100 | 45 | 0.58% |
| 100–<1,000 | 22 | 0.28% |
| ≥1,000 | 22 | 0.28% |
| Unavailable | 3,356 | 43.46% |

BAR could be computed for 6,260 accounts (81.07%), and DER for 4,366 (56.54%). The availability gap itself matters: a method that ignores missing values would silently omit many accounts. An operational process should assign such accounts to a clearly defined alternate review path.

**Currency normalisation caveat:** the cached standard-amount field equals the stored transaction amount multiplied by the FX rate for every row. The accompanying schema describes amounts as integer minor units, so confirm whether the workbook's input amount was already converted using the currency exponent. Until that is reconciled, use these distributions only as a reconstruction of the cached workbook, not a verified USD-denominated result across different currency exponents.

## Original reported investigation funnel

<img width="1600" height="1192" alt="Funnel" src="https://github.com/user-attachments/assets/7b6d40ad-4c7a-4d9f-ba70-55f2ad5506bc" />


| Stage | Count | Interpretation |
|---|---:|---|
| Registered customers | 10,300 | Account population |
| Previously identified cases | 300 | Known-fraud reference population |
| Accounts not previously identified | 10,000 | Unlabelled, not necessarily legitimate |
| Unlabelled accounts shortlisted in original report | 30 | 0.30% of the unlabelled registered population |
| Matching a common behavioural fingerprint | 9 | 30% of the shortlist |
| Recommended for further investigation | 5 | 55.56% of matched accounts; 0.05% of the unlabelled registered population |

The original analysis reported that the highest-scoring 15 known fraud cases concentrated approximately 80% of cumulative BAR and 91% of cumulative DER among known cases. This is score concentration, not precision or recall. Review of a 30-account known-fraud subset surfaced repeated funding-and-transfer-heavy behaviour in nine cases. Searching for a comparable pattern among a shortlisted unknown group produced nine candidates. I excluded cases where isolated extreme cryptocurrency activity appeared to drive the anomaly and prioritised consistent behaviour across more attempts.

This is the original **reported** funnel. The specific ranking combination and the known-fraud histories have not yet been independently reproduced. The exercise did not provide confirmed outcomes for the five recommended accounts, so it would be incorrect to claim that they were fraudsters or that the method prevented losses.

## AI-assisted analysis and accountability

I used AI extensively as an analytical thought partner during the 2026 exercise, while my work focused on business hypotheses, metric definitions, interpretation and investigation prioritisation rather than writing a Python fraud model. For the December 2026 review, the AI assistant read my earlier documentation, processed the workbook, verified account and transaction counts, independently calculated the aggregate buckets and highlighted potential data-quality issues. This report is AI-assisted; I am responsible for reviewing the conclusions and ensuring that any public use complies with the source material's disclosure permissions.

## How I would improve the framework

- Validate currency and time-window definitions, then reproduce the original ranking and its treatment of rare observations.
- Compare the prioritisation method against simple baseline rules on a separate, labelled holdout dataset.
- Measure precision at a fixed investigator capacity, recall, false-positive review cost and stability over time.
- Build an operational dashboard that shows investigation volume, review priority and the reasons behind each alert.

No model-performance or production-impact claims are made here. Data access is restricted. The source records and exercise materials are not distributed with this report. Any external use of the aggregate results must comply with the source material’s disclosure permissions. A future reproducible version will use suitably authorised or independent public data.
