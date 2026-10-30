# Direct booking page · Trang đặt phòng riêng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/booking-site.png" alt="Booking-Site screen" width="300">

| | |
|---|---|
| Route | `/booking-site` |
| Who | Owner only |
| Source | `src/pages/pms/booking-site.tsx`, `src/modules/pms/sales.store.ts` |
| Design | `BookingSite.dc.html` |

The homestay's own booking page: guests pick dates and rooms and pay a deposit — no commission.

- Switch **Đang nhận đặt phòng online / Tạm ngưng**.
- **Phòng hiển thị**: by Loại phòng; rooms without one are not offered (link to [[Rooms]]).
- **Cọc và giữ phòng**: deposit % (or none: pay at check-in), hold time (off without a deposit), last booking time of the day. Unpaid holds are cancelled automatically.
- A deposit needs the homestay's bank account: the server refuses otherwise and the screen shows its sentence.
- Online bookings show *Giữ chờ cọc đến HH:mm* on [[Today]] and [[Booking-Detail]].
- **Xem trước trên điện thoại khách**: live preview.
- **Lưu thay đổi**.

> API (hueni-api #172): settings = `PATCH /api/v1/places/:id/booking_site` (`open`, `deposit_percent` 0/30/50/100, `hidden_room_types`, `hold_minutes` 15/30/120, `cutoff_hour` 18/20/22), shown in Place detail `booking_site` (owners). The guest page lives on hueni.me (public `/v1/places/:slug/booking_site`, `/v1/places/:slug/bookings`, `/v1/bookings/:token`). Rooms without a Loại phòng are not offered. Deposit is confirmed by hand: record a Chuyển khoản payment (content = booking code without dash), which ends the hold; unpaid holds are cancelled with *Hết hạn giữ chỗ*. Bookings carry `online` and `hold_expires_at`. Guest messages ("khách nhận tin báo") wait for #171; until then the guest follows a status link.
