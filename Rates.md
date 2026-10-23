# Rates · Loại phòng và giá

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/rates.png" alt="Rates screen" width="300">

| | |
|---|---|
| Route | `/rates` |
| Who | Owner only (staff see *Chỉ chủ cơ sở mở được trang này*) |
| Source | `src/pages/pms/rates.tsx`, `src/modules/pms/setup.store.ts` |
| Design | `Rates.dc.html` |

Prices apply to **new bookings**; existing bookings keep the price they were quoted. Three tabs:

## Loại phòng
- Room types = rooms of the homestay grouped by *Loại phòng* (set in [[Room-Form]]): room count, max guests, weekday · weekend (T6, T7) price. Mixed prices show *từ …*.
- Tap a type → price sheet. Saving updates every room of that type (lists the rooms and how many upcoming bookings keep the old price). Logged to [[Staff-and-Audit]], with Hoàn tác.
- **Xem thử giá**: pick a type and a date to see the night price, season included.

## Mùa và ngày lễ
- Seasons (e.g. Tết, 30/4–1/5, Mùa hè): name, from–to, + %. Add / edit / delete with Hoàn tác.
- End date must be after start date.

## Phụ thu và chính sách
- Phụ thu theo khách, Dịch vụ tính thêm (read-only lists).
- Ở dài ngày switch (applied automatically when creating a booking).
- Chính sách huỷ: Linh hoạt · Vừa phải · Nghiêm.

> Mock: seasons affect the preview only. Bookings will price seasons once hueni-api does.
