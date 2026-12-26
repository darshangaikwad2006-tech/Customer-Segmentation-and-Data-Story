# Customer segmentation with RFM and K-means

VirtualWorks Data Science internship, Task 5. Dataset: `online_store_transactions.csv` (29,045 invoice lines, 2025) and `customers_profile.csv` (2,400 customers), both synthetic and provided by VirtualWorks.

## Data story

**Headline:** 13% of customers (Champions) bring in 57% of net revenue, so keeping them comes first, while 30% of customers are already lapsing.

### The segments (averages per customer)

| Segment | Customers (%) | Recency (days) | Orders | Spend (₹) | In one line |
|---|---|---|---|---|---|
| Champions | 314 (13%) | 48 | 13.9 | 68,738 | Frequent, big spenders; 57% of revenue |
| Steady regulars | 985 (41%) | 105 | 7.5 | 11,504 | The core base; 30% of revenue |
| New customers | 372 (16%) | 26 | 1.6 | 2,816 | Recently joined; 3% of revenue |
| Lapsing customers | 729 (30%) | 248 | 2.9 | 5,295 | Quiet for about 8 months; 10% of revenue |

### 3 recommendations

| Segment | Action | Why (number) | How to measure it |
|---|---|---|---|
| Champions | Send early access or a loyalty perk after 45 days without an order; avoid blanket discounts. | 57% of revenue. 132 of 314 are past 45 days; 75% of their repeat orders came within 30 days. | % ordering within 30 days of contact, against a 20% holdout. |
| New customers | Offer free delivery on a second order, sent a week after the first and valid for 30 days. | 62% have ordered only once. | % placing a second order within 45 days, against a 20% holdout. |
| Lapsing customers | Run one two-message win-back with a capped voucher, highest past spend first; then reduce contact. | 729 people, ₹38.6 lakh of 2025 revenue (10%); average 248 days quiet. | % reordering within 30 days, and revenue minus voucher cost, against a holdout. |

### Limitations

- The data is synthetic and covers one year (2025), so seasonality and longer lapses cannot be judged.
- There is no profit or discount-cost data. Spend is revenue net of returns (₹1.0 lakh, 0.26% of sales).
- Four clusters is a judgement call, and segments overlap.
- New customers have had little time to reorder.
- 344 customers (14%) have an earlier first-order date in the profile file than in the transactions. The two sources should be reconciled.
- City, age group and channel differ little between segments.

A one-page version is in [data_story.pdf](data_story.pdf).

## Method

- **Returns:** subtracted from Monetary; not counted as orders and do not reset Recency.
- **RFM:** recency in days before 2026-01-01, number of sales invoices, net spend.
- **Scaling:** log transform (the features are right-skewed), then standardisation.
- **Clustering:** K-means, k = 2 to 8 compared.

## Why 4 clusters

The elbow curve flattens after k=4. Silhouette is practically tied for k=3 (0.418) and k=4 (0.416), and lower for other values. I chose 4 because it separates the high-value Champions, who need different actions, and gives the same result across random starts.

![Elbow and silhouette](k_selection.png)

## Segments in 2D (PCA)

![Segments](segments_pca.png)

## Run it

```
pip install -r requirements.txt
jupyter notebook customer_segmentation.ipynb
```
