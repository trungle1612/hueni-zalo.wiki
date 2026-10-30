# Folio · Phiếu tính tiền và hoá đơn

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/folio.png" alt="Folio screen" width="300">

| | |
|---|---|
| Route | `/bookings/:id/folio` (from [[Booking-Detail]]) |
| Who | Owner and staff (discount over 10% owner only) |
| Source | `src/pages/pms/folio.tsx`, `src/modules/pms/guests.store.ts` |
| Design | `Folio.dc.html` |

The bill of one booking. Totals feed every screen (`totalOf` / `dueOf` = room + services − discount).

## Khoản tính tiền
- **Tiền phòng** (nights × price).
- Services, removable, from the homestay's catalog (`/places/:id/services`, set by the owner on the web admin). **+ Thêm dịch vụ** with quantity steppers.
- **Giảm giá**: by % or amount, with reason; cannot exceed room total; staff need the discount right and are capped at 10%. Logged with the person's name.

## Đã thanh toán
Deposits, payments, refunds. Footer **Thu X** → method + amount; *Đã thu đủ* when settled.

## Chứng từ
- **Phiếu thu**: send to the guest via Zalo.
- **Hoá đơn điện tử**: Cá nhân / Công ty (tax code 10 or 13 digits, company, address, email) → **Xuất hoá đơn**.

OTA bookings: read-only (room total, paid on the OTA).

> Chứng từ is mock only (#30, #31): hidden in production builds.
