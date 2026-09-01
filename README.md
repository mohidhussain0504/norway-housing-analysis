# Norway Housing Market Analysis (2015–2024)

Analysis of Norwegian housing price trends across Oslo, Bergen, Trondheim, and Stavanger, and the relationship between Oslo housing prices and Norges Bank's key policy rate.

## Summary

**Regional price growth (2015–2024):**
- Oslo: **+62.9%** — by far the strongest of the four cities
- Trondheim: **+36.8%**
- Bergen: **+32.7%**
- Stavanger: **+24.8%** — the weakest, consistent with the lingering effect of the 2014–2016 oil price downturn on Rogaland's economy (visible as an actual price *decline* in Stavanger in 2016)

**Oslo prices vs. interest rates:**
The correlation between Oslo's price index and the Norges Bank policy rate is **+0.56** — positive, not negative. Despite the policy rate rising from 0.08% (2021) to 4.50% (2024), Oslo prices continued climbing over the same period (index 152.1 → 162.9), with only a small pullback in 2023 (158.9 → 157.4) before resuming growth in 2024.

This is not evidence that rate hikes *cause* price growth. The more likely explanation is that both series were driven upward over this period by the same broader macroeconomic conditions (a strong post-pandemic economy and inflation), while Oslo's housing supply constraints made prices comparatively insensitive to tighter monetary policy. The 2023 dip is the clearest sign that rate hikes did have *some* dampening effect, just not enough to reverse the underlying trend.

## Data sources

- Housing price index (2015=100): [Statistics Norway (SSB), table 07230](https://www.ssb.no/statbank/table/07230) — "Prisindeks for brukte boliger, etter region, år og boligtype"
- Norges Bank key policy rate, annual average: [Norges Bank](https://www.norges-bank.no/en/topics/statistics/Key-policy-rate-daily/policy-rate-annual/)

## Contents

| File | Description |
|---|---|
| `Analysis_Norway.ipynb` | Full analysis — data loading, price trends, growth calculations, and the interest rate comparison |
| `housing_prices_trend.png` | Price trend by city (2015–2024) |
| `price_growth_by_city.png` | Total price growth by city, bar chart |
| `oslo_prices_vs_interest.png` | Oslo price index vs. Norges Bank policy rate |
| `data/` | Raw price index and policy rate data |

## Methodology & Limitations

- The price series is an index (2015=100), not absolute NOK/m² — SSB does not publish free absolute average price/m² by city at this granularity.
- A single correlation coefficient over 10 annual data points is a weak basis for causal claims; it should be read as descriptive, not explanatory.
- The interest rate series is the annual average of the key policy rate, not the ordinary mortgage rate households actually pay (which includes a bank margin and lags policy rate changes).
