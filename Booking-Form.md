# Booking form · Đặt phòng mới / Sửa đặt phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/booking-form.png" alt="Booking-Form screen" width="300">

| | |
|---|---|
| Routes | `/bookings/new`, `/bookings/:id/edit` |
| Who | Owner and staff (price editable by owner only) |
| Source | `src/pages/pms/booking-form.tsx` |
| Design | `NewBooking.dc.html`, `EditBooking.dc.html` |

One form for new and edit.

- Guest name, phone (returning guest suggested by phone match), guest count, source.
- Dates; room chips with the reason a room is unavailable (*có khách*, *bảo trì*). First free room preselected.
- **Giữ chỗ / Đã xác nhận**.
- Price per night (owner), deposit (new only). hueni-api: `bookings.price` (blank = room price; a new booking also takes the room's T6–T7 price, no weekend field), `bookings.deposit` (Đã cọc, owner and staff, editable until payments exist).
- Edit mode counts changes; saving shows a summary; leaving unsaved asks to discard.

## Rules
- Manual bookings cannot overlap another booking on the same room (`dateProblem`).
- OTA bookings are never edited here; overlaps with them are shown as conflicts.
