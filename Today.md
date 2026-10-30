# Today · Hôm nay

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/today.png" alt="Today screen" width="300">

| | |
|---|---|
| Route | `/` (tab **Hôm nay**) |
| Who | Owner and staff |
| Source | `src/pages/pms/today.tsx`, `src/modules/pms/components/stay-sheet.tsx` |
| Design | `Main.dc.html` |

The daily board: who arrives, who leaves, what needs doing. Switch **Hôm nay / Ngày mai** at the top. Search icon opens [[Search]].

## Sections
- **OTA band** (pinned, red): a channel failed to sync → opens [[Channels]].
- **Stats**: Chờ đến · Chờ đi · Đang ở (x / open rooms) · Cần dọn (tomorrow: *Sẽ cần dọn*).
- **Cần xử lý · n**: conflicts, guests arriving to a dirty room, guests without lưu trú (→ [[Registration]], mock only until #29). Top 3 shown, then *Xem thêm*.
- **Nhận phòng** and **Trả phòng** lists with **Nhận** / **Trả** buttons, or a status badge. Arrivals show *chưa cọc*, or *giữ chờ cọc đến HH:mm* for an online booking waiting for its deposit ([[Booking-Site]]).

## Check-in / check-out sheet
Opens when something needs a decision:
- Warnings: room still occupied, room dirty, conflict, more guests than capacity.
- Guest count, total / paid / due, payment method (*Khách trả bằng*) when money is due.
- Buttons: **Đã thu X, nhận phòng**, **…, ghi nợ**, **Đổi phòng…**.
- After check-out the room becomes *Cần dọn*. Every action has a 6 s **Hoàn tác** toast.
- Each action is a request; the server's answer replaces the local copy, and a refusal shows its sentence.

## Rules
- Guests arriving after midnight count for the previous day until 06:00.
- `end_date` is exclusive: the checkout day is free.
