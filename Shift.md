# Shift handover · Giao ca

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/shift.png" alt="Shift screen" width="300">

| | |
|---|---|
| Route | `/shift` |
| Who | Owner and staff |
| Source | `src/pages/pms/shift.tsx`, `src/modules/pms/ops.store.ts` |
| Design | `Shift.dc.html` |

A shift is everything since the last **Chốt ca**, not a clock window.

## Tiền mặt theo app
Opening cash + **cash** taken − cash refunded − cash expenses = **Phải có trong két** (the server's sum). Transfers and cards are listed separately, not in the till. **+ Ghi khoản chi**: amount + reason; the writer or an owner can edit or delete it.

## Đếm tiền trong két
- **Nhập tổng** or **Đếm theo mệnh giá** (500k … 10k).
- Result: *Khớp với app* / *Thiếu* / *Thừa*. Any difference requires a note (owner is notified).

## Bàn giao
- Next person (from the homestay's members), amount left in the till (cannot exceed counted); the rest goes to the owner.
- **Chốt ca và bàn giao** → summary screen *Đã chốt ca* with the close the server returned. Closing more than once a day is fine.

> API (hueni-api): `GET /places/:id/shift`, `POST /places/:id/shift/close` (count, keep, `handed_to_id`, note), `POST /places/:id/cash_expenses`, `PATCH|DELETE /cash_expenses/:id`, people from `GET /places/:id/members`. The server checks keep ≤ counted and the note on a difference. Not shown yet: per-payment cash lines; till differences on [[Today]].
