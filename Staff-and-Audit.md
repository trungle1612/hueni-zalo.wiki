# Staff and audit log · Nhân viên và nhật ký

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/staff.png" alt="Staff-and-Audit screen" width="300">

| | |
|---|---|
| Route | `/staff` |
| Who | Owner only |
| Source | `src/pages/pms/staff.tsx`, `src/modules/pms/setup.store.ts` |
| Design | `Audit.dc.html` |

**Chờ duyệt** box on top: pending refund requests → **Duyệt hoàn cọc** / **Từ chối** (logged).

## Nhân viên
- Accounts used / limit (`n / 8 tài khoản`). Rows show role, last activity, *Đã khoá*, *Chờ nhận lời mời*.
- Person sheet: **Vai trò** (Quản lý · Lễ tân · Buồng phòng) and **Quyền thêm**:
  - Giảm giá đến 10% (higher needs owner approval)
  - Hoàn cọc không cần duyệt
  - Xem báo cáo doanh thu
  - Sửa giá và mùa
- **Khoá tài khoản** (asks to confirm) / Mở khoá.
- **+ Mời nhân viên**: phone (10 digits, starting with 0, not already a member) + role → invite sent via Zalo. Staff sign in with Zalo, no password.

## Nhật ký
- Homestay activity plus sensitive actions, newest first, with before → after values (prices, discounts, till counts, room moves, ID views).
- Filter: **Tất cả · Huỷ · Giá · Tiền**.

> Mock: real roles today are owner and staff; Quản lý / Buồng phòng and the extra permissions are UI only.
