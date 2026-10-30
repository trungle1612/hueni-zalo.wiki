# Calendar · Lịch phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/calendar.png" alt="Calendar screen" width="300">

| | |
|---|---|
| Route | `/calendar` (tab **Lịch**) |
| Who | Owner and staff |
| Source | `src/pages/pms/calendar.tsx` |
| Design | `Calendar.dc.html` |

Rooms × days grid. 7 days on wide screens, 5 days on phones under 420 px. Arrows move a week; today's column is tinted.

## Bars
| Legend | Meaning |
|---|---|
| Ruby tint | Đang ở (in house) |
| Blue | Đã cọc / đã thanh toán, or already checked out |
| Amber with `!` | Chưa cọc (direct booking, not checked in, no deposit) |
| Grey | Trả hôm nay · Bảo trì |

- No Giữ chỗ with hueni-api (#127): a booking is confirmed or cancelled.
- Tap a bar → peek sheet with guest, dates, status, link to [[Booking-Detail]].
- Tap an empty future cell → **Đặt nhanh** sheet: name, phone, nights stepper (capped at the next booking), price (owner), deposit. Full form: [[Booking-Form]].
