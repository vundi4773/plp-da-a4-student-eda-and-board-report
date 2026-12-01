# Week 4 · Finding the story and telling it

Two engagements, one repository.

| | Engagement 1: County education office | Engagement 2: Duka Electronics board |
|---|---|---|
| **Question** | Which learners are most at risk, and what is associated with better results? | What is the H1 2026 sales story, and where should H2 focus? |
| **Data** | `student_performance.csv` (1,200 students, seed 55) | `duka_sales.csv` (1,000 orders, seed 2026) |
| **Deliverables** | `student_eda.ipynb`, charts in `figures/` | `board_report.ipynb`, `reports/duka_board_report.png`, `dashboard.md` |

## How to run

```bash
pip install -r requirements.txt
python generate_data.py          # writes student_performance.csv and duka_sales.csv
jupyter nbconvert --to notebook --execute --inplace student_eda.ipynb
jupyter nbconvert --to notebook --execute --inplace board_report.ipynb
```

Or open each notebook, choose **Restart kernel and run all**. `student_eda.ipynb` saves its charts to `figures/`; `board_report.ipynb` saves `figures/before.png`, `figures/after.png`, `reports/duka_board_report.png` and a clean `duka_sales_clean.csv` (the file used for the Looker Studio dashboard).

## Repository map

| Path | Contents |
|---|---|
| `generate_data.py` | Both data generators (seeds 55 and 2026), unchanged |
| `student_eda.ipynb` | Structure, Univariate, Bivariate, Multivariate, Hypotheses; Findings, Recommendations, Limitations |
| `board_report.ipynb` | Storyboard (audience, decision, Big Idea, SCR), chart code, before/after makeover |
| `figures/` | EDA charts, `before.png`, `after.png` |
| `reports/duka_board_report.png` | One-page board report |
| `dashboard.md` | Looker Studio link and screenshots |

## Engagement 1: five key EDA insights

1. **Study hours is the strongest factor.** r = 0.70 with average score; the trend line gives about +2.1 points per extra hour (R² = 0.50). 21.2% of students in the lowest study quartile are At Risk, versus 0.3% in the highest.
2. **Low attendance is the second warning sign.** Students attending under 70% of days average 66.9 versus 75.4 above 85%; 24% of them are At Risk versus 3%.
3. **Public-school learners carry almost all the risk.** 10.9% of public-school learners are At Risk versus 1.5% of private (94 of the 99 At Risk learners are in public schools). The ~5.5-point score gap persists in every attendance band and study quartile.
4. **County and gender are not useful targeting criteria.** Nairobi has the highest At Risk share (9.2%) and Nakuru the lowest (6.4%), but the difference is within chance (p = 0.92); girls and boys average 72.1 and 71.9.
5. **Risk is concentrated and identifiable.** 86% of At Risk learners either study under 2.9 hours or attend under 70% of days; that rule flags 451 students (38%).

**Recommendations:** (1) target by behaviour (low study time, low attendance), not by county; (2) weight funding toward public schools, but pilot with a comparison group before scaling. All findings are associations, not proven causes; see the *Limitations* section of the notebook.

![Before](figures/before.png) ![After](figures/after.png)

## Engagement 2: one-page board report

![Duka Electronics H1 2026 board report](reports/duka_board_report.png)

### Board Summary

Duka Electronics sold KES 71.8 million across 1,000 orders in January to June 2026. Laptops and tablets bring in 85% of that money, and Nairobi alone provides 36%. Branch performance is uneven: Eldoret, the smallest branch, earns KES 8.8 million, a third of Nairobi's KES 26.1 million. Sales peaked in April at KES 13.5 million, then fell 19% to KES 10.9 million in June. About 94% of that fall comes from laptops. Online orders already make up 32% of revenue. The board must decide where to focus. For the second half we recommend three priorities. First, win laptop sales back, starting in Nairobi and Mombasa. Second, protect tablet sales. Third, sell chargers and headphones as add-ons, because on their own they bring in under 3% of revenue. Please note that six months of data cannot show whether June's dip is a lasting trend, and these figures exclude discounts and costs.

## Dashboard

See [dashboard.md](dashboard.md).
