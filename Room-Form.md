# Room form · Thêm và sửa phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/room-form.png" alt="Room-Form screen" width="300">

| | |
|---|---|
| Routes | `/rooms/new`, `/rooms/:id/edit` |
| Who | Owner only (staff see a permission screen) |
| Source | `src/pages/pms/room-form.tsx`, `saveRoom` / `deleteRoom` in `pms.store.ts` |
| Design | `RoomForm.dc.html` |

## Fields
Số phòng · Tầng (existing or new) · Loại phòng · Số khách tối đa (stepper) · Giá mỗi đêm · Giá T6–T7 (*Như thường* when empty) · Tiện nghi (checkboxes) · Nhận đặt phòng mới (switch) · Ghi chú nội bộ.

## Rules
- Room number required and unique in the homestay; price > 0.
- **Changing a price** applies to new bookings only: upcoming bookings keep the price they were quoted (a notice says how many).
- **Xoá phòng** is blocked while the room has upcoming bookings; otherwise confirm sheet.
- Loại phòng and Tiện nghi use hueni-api's `room_type` / amenity codes. The server checks the rules and its `notices` show after saving (`POST /places/:id/rooms`, `PATCH|DELETE /rooms/:id`).
- Leaving with unsaved changes asks to discard.
