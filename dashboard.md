# Duka Electronics — Looker Studio dashboard

**Public link:** _TODO: paste your "Anyone with the link can view" Looker Studio URL here_

## Screenshots

_TODO: add at least two screenshots to a `screenshots/` folder and embed them here_

![Scorecards and trend](screenshots/dashboard_overview.png)
![Breakdowns and filters](screenshots/dashboard_breakdowns.png)

## How it was built

- **Data source:** `duka_sales_clean.csv` (produced by `board_report.ipynb`; columns include `order_date`, `month`, `branch`, `product`, `channel`, `quantity`, `unit_price`, `revenue`). Upload it to Looker Studio via **Create > Data source > File upload** (or import it to Google Sheets and connect the sheet). Check that `order_date` is typed as *Date* and `revenue`, `quantity` as *Number*.
- **Scorecards:** Total revenue (SUM of `revenue`), Orders (COUNT of `order_id`), Average order value (`SUM(revenue) / COUNT(order_id)`), Units sold (SUM of `quantity`).
- **Trend:** time series of revenue by month (dimension `order_date`, granularity Month).
- **Breakdowns:** bar charts of revenue by product, branch and channel, sorted descending.
- **Filter controls:** drop-down filters for branch, product and channel, plus a date-range control.
- **Design:** same palette as the board report (grey with one orange accent), insight-style chart titles, units in KES millions.
