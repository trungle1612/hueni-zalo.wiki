# Report · Báo cáo

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/report.png" alt="Report screen" width="300">

| | |
|---|---|
| Route | `/report` (tab **Báo cáo**) |
| Who | Owner only (staff see a permission screen) |
| Source | `src/pages/pms/report.tsx`, `src/modules/pms/report.ts` |
| Design | `Report.dc.html` |

Periods: **7 ngày · Tháng này · previous month**.

- KPIs: Doanh thu · Phòng có khách (% and sold/available nights) · Giá trung bình 1 đêm · Còn phải thu.
- Bar chart (daily, or weekly buckets 1/8/15/22). Tap a bar for its value. Hidden with hueni-api: the report has no revenue per day yet.
- **Theo nguồn đặt**: revenue and **Thực nhận** (revenue minus channel commission, set in [[Channels]]).
- **Công nợ chưa thu**: bookings and groups with money still due; overdue ones in red.
- Top 5 rooms by revenue.
- **Xuất CSV** (opens in Excel; saves the server's `report.csv`).
- Staff see it only with the **Xem báo cáo** right ([[Staff-and-Audit]]).

Revenue = nights stayed × nightly price, including amounts not yet collected.

> API (hueni-api): `GET /places/:id/report` (KPIs, Thực nhận, Công nợ), `GET /places/:id/report.csv`.
