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
- **+ Mời nhân viên**: creates a **mã mời** (staff, one use, 7 days) shown large with **Gửi qua Zalo** (share sheet, text) / **Sao chép mã**. The staff member enters it on Login → Liên kết tài khoản. Never in a URL or log (hueni-zalo #69).
- **Mã mời chưa dùng**: codes still usable, with uses left and expiry; tap to share again, **Thu hồi** to revoke. Owner codes are admin-only.
- Account limit, phone format and duplicates are checked by the server.

## Nhật ký
- The homestay's activity (`GET /places/:id/activity`), newest first, **Xem cũ hơn** for more.

> API (hueni-api #168, #211): `GET /places/:id/memberships`, `PATCH|DELETE /memberships/:id`, `GET|POST /places/:id/invites`, `DELETE /invites/:id`, refund requests `POST /bookings/:id/refund_requests` and approve / reject. Rights travel with each homestay in the session (`permissions`); the app only hides, the server enforces.
