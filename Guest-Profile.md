# Guest profile · Hồ sơ khách

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/guest-profile.png" alt="Guest-Profile screen" width="300">

| | |
|---|---|
| Routes | `/guests` (list), `/guests/:id` (profile of the guest of booking `:id`) |
| Who | Owner and staff |
| Source | `src/pages/pms/guests.tsx`, `src/modules/pms/guests.store.ts` |
| Design | `GuestProfile.dc.html` |

A guest is identified by phone number (else by name). Grouping, visit count, paid / due and search come from the server. Opened from [[More]] or **Hồ sơ khách** on [[Booking-Detail]].

## List
Search by name (with or without diacritics) or phone. Badges: **Khách quen** (returning), **Cần lưu ý** (flagged).

## Profile
- Header: name, first stay month. **Lưu ý / Đánh dấu**: flag the guest with a reason; staff then see *Cần lưu ý: …* on every booking of this guest.
- Stats: Lần ở · Đã trả · Còn nợ.
- **Liên hệ và giấy tờ**: phone, **Gọi** / **Nhắn Zalo**. ID papers (masked, **Hiện** logged) show in mock mode only, until [[Registration]] is connected (#29).
- **Ghi chú cho lễ tân**: saved when leaving the field.
- **Lịch sử đặt phòng**: every booking of the guest → [[Booking-Detail]].
- **+ Đặt phòng cho khách này** → [[Booking-Form]] prefilled (name/phone passed in router state, never in the URL).

> API (hueni-api): list and search `POST /places/:id/guests` (`q` in the body, never in a URL), profile `GET /bookings/:id/guest`, note and flag `PATCH /bookings/:id/guest`.
