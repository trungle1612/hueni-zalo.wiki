# Group booking · Đặt phòng theo đoàn

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/group-booking.png" alt="Group-Booking screen" width="300">

| | |
|---|---|
| Routes | `/groups/new` (create), `/groups/:id` (view) |
| Who | Owner and staff |
| Source | `src/pages/pms/group-booking.tsx`, `src/modules/pms/sales.store.ts` |
| Design | `GroupBooking.dc.html` |

Several rooms, one contact. Each room is a normal booking tagged with `group_id`, so it shows everywhere (Hôm nay, Lịch, Báo cáo).

## Create
- **Đoàn**: group name, leader name, phone, dates, price.
- **Phòng**: pick at least 2 free rooms (one room → make a normal booking).
- **Tạo đoàn**: all rooms are booked or none (if one fails, nothing is kept).

## View
- **Phòng của đoàn**: each room with guests; change room, *Tính vào đoàn* / *Khách tự trả*, **Bỏ phòng khỏi đoàn** (cancels that booking), **+ Thêm phòng**.
- **Thanh toán**: **Một hoá đơn cho đoàn** or **Tách theo phòng** (each room its own [[Folio]]). Totals = sums of the rooms.
- **Nhận phòng cả đoàn** checks in every room at once. All actions have Hoàn tác.

Groups with money due appear in [[Report]] → *Công nợ chưa thu*.
