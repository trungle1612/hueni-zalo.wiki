# Booking detail · Chi tiết đặt phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/booking-detail.png" alt="Booking-Detail screen" width="300">

| | |
|---|---|
| Route | `/bookings/:id` |
| Who | Owner and staff |
| Source | `src/pages/pms/booking.tsx` |
| Design | `Booking.dc.html` |

Header: guest name, code `DP-0001`, room. **Sửa** for editable manual bookings → [[Booking-Form]].

## Sections
- **Status** badge and one plain line (e.g. *Trả phòng hôm nay*).
- **Khách**: phone, guest count, source. **Gọi**, **Nhắn Zalo**, **Hồ sơ khách** → [[Guest-Profile]].
- **Lưu trú**: check-in/out dates and times, amenities, lưu trú status, **Đổi phòng…**.
- **Thanh toán**: nights × price (weekend price noted), services, discount, payments, **Còn phải thu**. **Ghi nhận thanh toán**, **Phiếu tính tiền · dịch vụ · hoá đơn** → [[Folio]]. OTA bookings show "paid via Airbnb / Booking.com".
- **Ghi chú**, **Lịch sử** (activity log).

## Main action (footer)
Trả phòng · Nhận phòng · Xác nhận đặt phòng · Nhận phòng sớm · Khôi phục đặt phòng — whichever applies.

## Sheets
- **Huỷ đặt phòng**: reason + an explicit deposit decision (keep / refund, refund method for owners). Cancelled bookings stay as history.
- **Đổi phòng**: free rooms only, in-house manual bookings.
- **Hoàn tác nhận/trả phòng**: owner, same day only.
