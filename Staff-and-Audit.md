# Staff and audit log · Nhân viên và nhật ký

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/staff.png" alt="Staff-and-Audit screen" width="300">

| | |
|---|---|
| Route | `/staff` |
| Who | Owner only |
| Source | `src/pages/pms/staff.tsx`, `src/modules/pms/setup.store.ts` |
| Design | `Audit.dc.html` |

**Chờ duyệt** box on top: refund requests from staff without the refund right (sent from **Huỷ đặt phòng** → *Xin hoàn tiền* on [[Booking-Detail]]) → **Duyệt** / **Từ chối**.

## Nhân viên
- Rows show role, last activity, *Đã khoá*, *Chờ nhận lời mời* (has not linked Zalo yet).
- Person sheet: **Vai trò** (Chủ cơ sở · Nhân viên) and **Quyền thêm** for staff:
  - Giảm giá đến 10% (higher needs the owner)
  - Hoàn tiền không cần duyệt (without it: send a request for the owner to approve)
  - Xem báo cáo doanh thu
- **Khoá tài khoản** / Mở khoá, **Tạo link đăng nhập mới**, **Xoá khỏi** the homestay.
- **+ Mời nhân viên**: name, phone, role → a one-time login link shown once with **Gửi qua Zalo** / **Sao chép link** (never logged). Staff sign in with Zalo, no password.
- Account limit, phone format and duplicates are checked by the server.

## Nhật ký
- The homestay's activity (`GET /places/:id/activity`), newest first, **Xem cũ hơn** for more.

> API (hueni-api #168): `GET|POST /places/:id/memberships`, `PATCH|DELETE /memberships/:id`, refund requests `POST /bookings/:id/refund_requests` and approve / reject. Rights travel with each homestay in the session (`permissions`); the app only hides, the server enforces.
