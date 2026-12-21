
# EDA Interview Prep: E-Commerce Orders (Task 5)

A concise, high-signal Q&A guide to walk hiring managers through your methodology, statistical reasoning, data-quality trade-offs, and revenue impact.

---

## 1. 60-Second Project Pitch
> "I audited and explored 500 e-commerce orders from 2025 across 118 customers, 4 categories, and 5 regions. The biggest operational takeaway isn't just that Electronics leads completed revenue—it's that only 66.0% of orders completed (17.2% cancelled, 16.8% pending), and a small set of high-value outliers heavily skews revenue (mean $112.10 vs. median $79.37, max $1,372.36). I documented missingness in `country` (3.0%) and `discount_pct` (2.0%), checked correlations, and delivered a PDF + GitHub package with concrete remediation steps."

---

## 2. Data Quality & Ingestion Trade-Offs

### Q1. How did you handle missing values in `country` (3.0%) and `discount_pct` (2.0%)?
* **Top-performer answer:** Separate **BI reporting** from **modeling**.
  * `country` (15 missing): Keep rows in executive dashboards as `'Unknown'` so order counts reconcile to 500; exclude or flag in geo-targeted campaigns.
  * `discount_pct` (10 missing): Validate with engineering whether `NaN` means *no promotion* (`0.0`) or *logging failure* (median `0.05` / indicator flag), then run a sensitivity check before training.

### Q2. Why keep the 5 high-revenue scaled records instead of deleting them?
* **Top-performer answer:** In e-commerce, extreme values can be real B2B/bulk orders or pricing bugs. Dropping them silently risks erasing high-margin accounts. I flagged them via boxplots, showed that `revenue` SD (`123.86`) exceeds its mean (`112.10`), and recommended separate whale segmentation plus log transforms for linear/CLV models.

---

## 3. Statistics & Visual Interpretation

### Q3. What do the correlation heatmap and pairplot tell you about revenue drivers?
* **Top-performer answer:** `unit_price` (`r = 0.66`) and `quantity` (`r = 0.52`) are the strongest positive linear correlates with `revenue`, while `discount_pct` has a weak negative correlation (`r = -0.12`).
* **Nuance to volunteer:** Correlation is observational and linear—it doesn't prove discounting *reduces* revenue without controlling for category mix, price tiers, and basket size.

### Q4. Why report median and IQR alongside mean and standard deviation?
* **Top-performer answer:** Both `unit_price` and `revenue` are strongly right-skewed with upper-tail outliers (max `381.21` and `1,372.36`). Median (`79.37`) represents a typical order; mean (`112.10`) reflects total budget/forecast exposure.

### Q5. What stands out in the category revenue breakdown?
* **Top-performer answer:** `Electronics` (37.2% of orders) dominates completed revenue (~15.6k), followed by `Home & Kitchen` (25.8%), `Accessories` (21.6%), and `Fashion` (15.4%). High-ticket items drive top-line scale, while lower-ticket categories need volume or margin checks before expanding promos.

---

## 4. Product & Business Impact

### Q6. If you had one week with the growth & ops teams, what would you do first?
1. **Fulfillment / Checkout audit:** Break down `Cancelled` (86) and `Pending` (84) by `payment_method` (`Card` 43.8%, `UPI` 29.6%, `COD` 17.0%, `NetBanking` 9.6%) and `country` (`India` 37.2%, `USA` 24.4%).
2. **Schema validation:** Add non-null checks and enum validation on `country` and `discount_pct` at ingestion.
3. **Revenue reconciliation:** Verify `revenue` formulas and separate whale/bulk orders from consumer cohorts before forecasting.

---

## 5. Rapid-Fire Follow-Ups (Know Your Caveats)
* **Data realism:** Note that this is a 500-row synthetic/simulated 2025 dataset with 5 injected `4.5×` revenue outliers—be upfront about sample size and external validity.
* **Next analyses:** Time-series seasonality (monthly completed revenue), cancellation rate by payment method, and RFM segmentation filtered to `status == 'Completed'`.
