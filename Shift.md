# Shift handover · Giao ca

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/shift.png" alt="Shift screen" width="300">

| | |
|---|---|
| Route | `/shift` |
| Who | Owner and staff |
| Source | `src/pages/pms/shift.tsx`, `src/modules/pms/ops.store.ts` |
| Design | `Shift.dc.html` |

Shift from the clock: Ca sáng 06–14 · Ca chiều 14–22 · Ca đêm 22–06.

## Tiền mặt theo app
Opening cash + today's **cash** payments − cash expenses = **Phải có trong két**. Transfers and cards are listed separately, not in the till. **+ Ghi khoản chi**: amount + reason.

## Đếm tiền trong két
- **Nhập tổng** or **Đếm theo mệnh giá** (500k … 10k).
- Result: *Khớp với app* / *Thiếu* / *Thừa*. Any difference requires a note (owner is notified).

## Bàn giao
- Next person, amount left in the till (cannot exceed counted); the rest goes to the owner.
- **Chốt ca và bàn giao** → summary screen *Đã chốt ca*.

> Mock: opening cash fixed at 1.000.000đ; staff list fixed; one closed shift per day per homestay.
