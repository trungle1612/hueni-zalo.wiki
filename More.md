# More · Thêm

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/more.png" alt="More screen" width="300">

| | |
|---|---|
| Route | `/more` (tab **Thêm**) |
| Who | Owner and staff (setup group hidden from staff) |
| Source | `src/pages/pms/more.tsx` |
| Design | `More.dc.html` |

Menu of the extended modules. Homestay switcher in the header (when you have more than one). Production builds drop entries still on mock data (Khai báo lưu trú, Tin nhắn tự động) and groups left empty.

| Group | Item | Screen |
|---|---|---|
| Vận hành hằng ngày | Khai báo lưu trú (badge: N chưa gửi) | [[Registration]] |
| | Giao ca | [[Shift]] |
| | Buồng phòng (N phòng cần dọn) | [[Housekeeping]] |
| Khách và bán phòng | Hồ sơ khách | [[Guest-Profile]] |
| | Đặt phòng theo đoàn | [[Group-Booking]] |
| | Kênh bán phòng (badge: N kênh lỗi) | [[Channels]] |
| | Trang đặt phòng trực tiếp · owner | [[Booking-Site]] |
| | Tin nhắn tự động · owner | [[Messages]] |
| Thiết lập · chủ cơ sở | Loại phòng và giá | [[Rates]] |
| | Thêm phòng | [[Room-Form]] |
| | Nhân viên và nhật ký | [[Staff-and-Audit]] |
| Tài khoản | Name, role, homestay · **Đăng xuất** → [[Login]] · **Xoá tài khoản**: confirm sheet saying what goes (name, phone, Zalo link, memberships) and what the homestay keeps (bookings, payments, Hoạt động as "Người dùng đã xoá"); owners are told a last owner's bookings, payments and guests go too. `DELETE /api/v1/me` (hueni-api #192), then signed out → [[Login]] | |
