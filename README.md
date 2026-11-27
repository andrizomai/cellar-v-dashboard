# Cellar V: Business Health Dashboard

An interactive Streamlit dashboard for Cellar V ([cellar-v.com.sg](https://cellar-v.com.sg)), a Singapore wine bar and retail shop, combining in-person POS sales with Shopify online store data.

**▶ Live demo:** https://cellar-v-dashboard.streamlit.app

Built for the Quantic MSBA **Communicating with Data** project.

| | |
|---|---|
| **Audience** | Cellar V's owner and its investors |
| **Decision** | Where to focus limited time and capital next: in-person discount and margin discipline, membership growth, or the dormant online channel |
| **Data** | POS sales reports (full year 2025 + 2026 to 17 Aug) and the Shopify Admin API (products, orders, customers, monthly sales, pulled 11 Aug 2026) |
| **Tools** | Python, pandas, Streamlit |

## The headline finding

The physical wine bar is a real, healthy business: **SGD 293,467 in sales across 2,363 transactions** from January 2025 through August 2026 (about SGD 494/day), with a **65% gross margin** on net sales. The online Shopify store's entire **3-year revenue history (SGD 176)** is less than half of one average day's in-person sales.

The bigger levers are:

- **In-person discount discipline.** SGD 66,613 was given away, 19.8% of gross sales. The rate is consistent in both 2025 and 2026, and concentrated in Liquor and Champagne/Sparkling.
- **Membership conversion.** Members average 2.5× more per sale, but only 41 people signed up across the full period.

Fixing the online store's stock-outs is still worth doing, just not first.

A **reporting-period filter** at the top of the app re-cuts every in-person figure and chart between the combined period, 2025 alone and 2026 to date, so the "this holds in both years" claim can be checked live.

## Dashboard tabs

1. The Full Picture
2. Where the Money Comes From
3. Margin & Membership
4. Online Channel
5. Recommendation
6. Assumptions & Limitations

## Repo layout

| Path | What it is |
|---|---|
| `app.py` | The Streamlit dashboard |
| `data/build_data.py` | Parses and combines both years' POS sales reports into the clean `pos_*` files |
| `data/pos_summary.json`, `data/pos_by_year.json` | Top-line POS KPIs, combined and by year |
| `data/pos_*.csv` | POS breakdowns: categories, products, discounts, catalogue composition |
| `data/products.csv`, `orders.csv`, `monthly_sales.csv`, `customers_summary.csv` | Shopify online store data (customer records anonymised) |
| `presentation/` | Presentation script, recording checklist and slide builder |

Raw POS exports (`data/raw/`) are kept out of the repo.

## Run it locally

```bash
git clone https://github.com/andrizomai/cellar-v-dashboard.git
cd cellar-v-dashboard
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run app.py
```

Opens at `http://localhost:8501`. To rebuild the POS files after updating the raw exports in `data/raw/`, run `python3 data/build_data.py`.

---

More projects: [github.com/andrizomai](https://github.com/andrizomai)
