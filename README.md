# PhonePe Transaction Insights

Exploratory data analysis of India's digital payments using the public **PhonePe Pulse** dataset (2018–2024): where payments are growing, which payment types drive volume versus value, and what that means for marketing and expansion.

**Notebook:** [`PhonePe_Transaction_Insights_EDA.ipynb`](PhonePe_Transaction_Insights_EDA.ipynb) (all outputs saved, so the charts and tables show on GitHub without running anything).

## Business questions

1. Which states and districts drive transaction volume and value, and which are underpenetrated?
2. How has digital payment usage grown from 2018 to 2024, and is there a seasonal pattern?
3. Which payment types (merchant, peer-to-peer, recharge and bills, financial services) carry the most volume and the most value?
4. Where do many users register but transact little (an activation gap)?

## Data

Source: [PhonePe Pulse](https://github.com/PhonePe/pulse), PhonePe's official open dataset, cloned directly in the notebook.

| Table built from the JSON files | Rows |
| --- | --- |
| Aggregated transactions (state × year × quarter × payment type) | 5,034 |
| Aggregated users (registered users, app opens) | 1,008 |
| District-level transactions | 20,604 |
| State master table (joined, one row per state-quarter) | 1,008 |

Coverage: 36 states and union territories, 2018 to 2024, 4 quarters each, 5 payment types. No duplicates or missing values after loading.

## Method

- Loaded nested JSON files from the Pulse repository into pandas DataFrames.
- Cleaned and standardized state names, converted amounts to lakhs, built a year-quarter time index, log-transformed the heavily skewed amounts, and flagged high-value state-quarters (top 25% by amount).
- Built charts with Matplotlib, Seaborn and Plotly (distributions, top states, growth trends, payment-type mix, quarterly seasonality, users vs. amount, state × year heatmap, top districts). Each chart is followed by the insight and its business impact.

## Key findings

- **Volume and value come from different payment types.** Merchant payments are about **55% of all transactions** but only about **19% of transaction value**. Peer-to-peer payments carry about **77% of the value**.
- **Value is concentrated geographically.** A few states (Telangana, Maharashtra, Karnataka) account for a disproportionate share of transaction value, while large states such as Uttar Pradesh and Bihar are underpenetrated.
- **Strong growth.** Transaction count and value both grew sharply from 2018 to 2024, especially after 2020.
- **Seasonality.** Q4 (October to December, the festive season) has the highest transaction activity.
- **Activation gap.** Some states have many registered users but relatively low transaction value, so engagement matters as much as acquisition.

## Recommendations

1. Focus acquisition on large, underpenetrated states (Uttar Pradesh, Bihar, Madhya Pradesh), with vernacular support.
2. Run activation campaigns (onboarding journeys, referral offers) for high-registration, low-usage states.
3. Plan festive-season (Q4) campaigns and merchant offers 6 to 8 weeks ahead.
4. Grow merchant payments in tier-2 and tier-3 cities, since they lead in volume and have room to grow in value.

## How to run

Open the notebook in Google Colab, or run it locally:

```bash
pip install pandas numpy matplotlib seaborn scipy plotly jupyter
jupyter notebook PhonePe_Transaction_Insights_EDA.ipynb
```

The notebook clones the PhonePe Pulse repository itself (internet access needed on first run).

## Tools

Python, pandas, NumPy, Matplotlib, Seaborn, Plotly, SciPy, Google Colab.

---
Author: Nagubandi Gopi Mahith · [GitHub](https://github.com/Gopimahith) · [LinkedIn](https://linkedin.com/in/nagubandi-gopi-mahith)
