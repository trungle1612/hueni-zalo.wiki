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
- Services, removable: catalog Nước suối 15.000đ/chai · Giặt ủi 30.000đ/kg · Thuê xe máy 150.000đ/ngày · Nhận phòng sớm 100.000đ · Trả phòng muộn 150.000đ. **+ Thêm dịch vụ** with quantity steppers.
- **Giảm giá**: by % or amount, with reason; cannot exceed room total; staff capped at 10%. Logged with the person's name.
- Every change has Hoàn tác.

## Đã thanh toán
Deposits, payments, refunds. Footer **Thu X** → method + amount; *Đã thu đủ* when settled.

## Chứng từ
- **Phiếu thu**: send to the guest via Zalo.
- **Hoá đơn điện tử**: Cá nhân / Công ty (tax code 10 or 13 digits, company, address, email) → **Xuất hoá đơn**.

OTA bookings: read-only (room total, paid on the OTA).

> Mock: e-invoice provider and receipt sending are simulated.
