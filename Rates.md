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
- Tap a type → price sheet. Saving updates every room of that type (lists the rooms and how many upcoming bookings keep the old price). Logged in the homestay's activity.
- **Xem thử giá**: pick a type and a date to see the night price, season included.

## Mùa và ngày lễ
- Seasons (e.g. Tết, 30/4–1/5, Mùa hè): name, from–to, + %. Add / edit / delete.
- End date on or after start date.

## Phụ thu và chính sách
- **Phụ thu theo khách**: add / edit / delete (name, price, unit; 0 = *Miễn phí*). Display only.
- **Dịch vụ tính thêm**: the homestay's service catalog (read-only; set on the web admin).
- **Ở dài ngày** switch: 7+ nights 10% off, applied by the server when a booking is made.
- **Chính sách huỷ**: three choices; label and text come from the server. Display only.

> API (hueni-api #163): `GET|POST places/:id/seasons`, `PATCH|DELETE seasons/:id`, `GET|POST places/:id/surcharges`, `PATCH|DELETE surcharges/:id`, `PATCH places/:id/rules` (`long_stay`, `cancel_policy`). Bookings price seasons and Ở dài ngày server-side (see [[Home]] domain rules); the policy and surcharges are display only.
