# Rooms · Phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/rooms.png" alt="Rooms screen" width="300">

| | |
|---|---|
| Route | `/rooms` (tab **Phòng**) |
| Who | Owner and staff |
| Source | `src/pages/pms/rooms.tsx` |
| Design | `Rooms.dc.html` |

Every room's state today, grouped by floor.

- Search by room name; filter **Tất cả / Có khách / Cần dọn / Sẵn sàng / Bảo trì**.
- Each row: state line (*Cần dọn ·* prefix when dirty), **Đã dọn** button on dirty rooms (cleaning jobs: [[Housekeeping]]).
- Header **+ Thêm phòng** (owner) → [[Room-Form]].
- Row **Kênh OTA** → [[Channels]].

## Room sheet
- Status radios: Sẵn sàng · Cần dọn · Bảo trì (reason + expected end date; room blocked on the calendar until then).
  hueni-api (#121): `rooms.housekeeping` = `clean` · `dirty` · `maintenance` + `maintenance_reason` + `maintenance_until`. Blocked from today **through** the end date: not free on hueni.me, no new booking / check-in / room move into it; bookings made earlier stay and show as conflicts. Owner and staff can set it. Setting Sẵn sàng ends it early; if nobody does, the day after the end date the room becomes *Cần dọn*.
- Not changeable while a guest is in the room.
- Owner: **Sửa thông tin phòng** → [[Room-Form]].
