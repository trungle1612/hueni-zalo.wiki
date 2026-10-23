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
- **Dọn hằng ngày**: rooms with a guest in.
- Row buttons: **Bắt đầu** → **Xong**.

## Job sheet
- Người làm (assignee), checklist (linen, bathroom, floor, supplies, left items/damage).
- Báo hỏng hoặc thiếu đồ + photo.
- **Xong, phòng sẵn sàng** only when assigned and every item ticked → room becomes *Sẵn sàng* on [[Rooms]], with Hoàn tác.

> Mock: staff list fixed; photo and damage report are not stored yet.
