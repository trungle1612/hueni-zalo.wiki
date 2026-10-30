# Housekeeping · Buồng phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/housekeeping.png" alt="Housekeeping screen" width="300">

| | |
|---|---|
| Route | `/housekeeping` |
| Who | Owner and staff |
| Source | `src/pages/pms/housekeeping.tsx`, `src/modules/pms/ops.store.ts` |
| Design | `Housekeeping.dc.html` |

Cleaning jobs for today, grouped by person (*Chưa giao* first).

- **Dọn sau trả phòng**: every room marked *Cần dọn* (created automatically on check-out). *Gấp · khách đến hôm nay* when a guest arrives today.
- **Dọn hằng ngày**: rooms with a guest in. No stored job: its sheet only offers Báo hỏng.
- The server decides which rooms are listed, urgency, order and when a job can finish.
- Row buttons: **Bắt đầu** → **Xong**.

## Job sheet
- Người làm (assignee, from the homestay's members; cannot be cleared), checklist (linen, bathroom, floor, supplies, left items/damage). Disabled while a tap is being saved.
- Báo hỏng hoặc thiếu đồ (note, no photo yet).
- **Xong, phòng sẵn sàng** → room becomes *Sẵn sàng* on [[Rooms]], with Hoàn tác (toast, or later from the finished job's sheet). The server refuses it while the job is not assigned or not fully ticked.

> API (hueni-api): `GET /places/:id/housekeeping`, `PATCH /rooms/:id/cleaning` (assignee, checks, start), `POST /rooms/:id/cleaning/finish|undo`, `PATCH /rooms/:id/damage`.
