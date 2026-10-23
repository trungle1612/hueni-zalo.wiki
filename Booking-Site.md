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
- **Phòng hiển thị**: room types shown, price and rooms left. At least one must be on.
- **Cọc và giữ phòng**: deposit % (or none: pay at check-in), hold time. Unpaid holds reopen automatically and the guest is told.
- **Xem trước trên điện thoại khách**: live preview.
- **Lưu thay đổi**.

> Mock: page link, QR and online payment are not live yet.
