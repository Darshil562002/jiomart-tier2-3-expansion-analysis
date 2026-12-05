# JioMart Tier 2/3 Expansion Analysis

**Business question:** Which smaller Indian cities should a quick-commerce retailer expand into, and what has to change for those stores to make money?

![Regional performance dashboard](images/regional_performance_dashboard.png)

> **Data note.** All data in this project is **synthetic**, generated for the study. JioMart is used only as an illustrative example. Nothing here is real company data or implies any affiliation with JioMart or Reliance Retail.

---

## The short answer

Tier 3 stores **lose money** (-4.0% margin vs 13.4% in metros), and logistics is the main reason: each Tier 3 delivery costs **4.5× more** and takes **7.8 hours longer**. Expansion works only if last-mile cost comes down first.

| Region | Transactions | Revenue (₹M) | Margin | Avg delivery time | Avg logistics cost |
|---|---:|---:|---:|---:|---:|
| Metro | 27,221 | 136.19 | 13.40% | 1.75 h | ₹27.89 |
| Tier 2 | 15,203 | 41.81 | 8.61% | 5.08 h | ₹53.68 |
| Tier 3 | 7,576 | 12.78 | **-4.04%** | 9.58 h | ₹124.58 |

## What I'd recommend

1. **Fix last-mile first:** micro-fulfilment centres in Tier 2/3 clusters and a hub-and-spoke model, with local delivery partners.
2. **Change the Tier 3 assortment:** lead with high-margin non-perishables (groceries, home care) to cut spoilage; add fresh lines once transit times fall.
3. **Buy retention, not just reach:** free delivery for repeat customers, tier-based loyalty, WhatsApp marketing.
4. **Move payments off cash-on-delivery:** UPI incentives and buy-now-pay-later partners to cut collection costs.
5. **Price for geography:** location-based pricing to offset logistics cost, and subscription delivery slots to smooth demand.

## How I got there

| Step | What I did |
|---|---|
| Data | Simulated stores, customers, products, transactions and inventory across Metro, Tier 2 and Tier 3 (`data/`) |
| SQL | Schema and analytical queries for regional, category and logistics cuts (`sql_scripts/`) |
| Analysis | Exploratory analysis and 8 visual dashboards on margin, logistics, product mix and customers (`images/`) |
| Models | Random forest and gradient boosting for margin risk and customer lifetime value; k-means for customer segments |

<p>
<img src="images/logistics_analysis.png" width="49%" alt="Logistics analysis">
<img src="images/customer_segmentation.png" width="49%" alt="Customer segmentation">
</p>

## Run it

```bash
pip install -r requirements.txt
jupyter notebook JIOmart_expansion_analysis.ipynb
```

**Built with:** Python · pandas · NumPy · scikit-learn · matplotlib · seaborn · SQL

---

Darshil Shethia · [LinkedIn](https://www.linkedin.com/in/darshildipenshethia/) · MIT licence
