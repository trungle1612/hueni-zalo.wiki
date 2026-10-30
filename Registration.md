# Registration · Khai báo lưu trú

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/registration.png" alt="Registration screen" width="300">

| | |
|---|---|
| Route | `/registration` (also from [[Today]] task and [[More]]) |
| Who | Owner and staff |
| Source | `src/pages/pms/registration.tsx`, `src/modules/pms/ops.store.ts` |
| Design | `Registration.dc.html` |

Everyone sleeping here tonight (in house + today's arrivals), one line per guest. Deadline banner: before 23:00; guests arriving after 23:00 before 08:00 next morning.

## Groups
| Group | Guest status | Action |
|---|---|---|
| Cần xử lý | Thiếu giấy tờ · Bị trả lại (with reason) | **Quét** / **Sửa** |
| Sẵn sàng gửi | Papers saved | checkbox to pick |
| Đã gửi | Đang chờ xác nhận · Đã xác nhận | — |

Footer: **Gửi khai báo cho N khách**. When every guest of a booking is confirmed, the booking is marked *Đã khai báo lưu trú*.

## Papers sheet
- **CCCD / VNeID** or **Hộ chiếu**.
- **Quét giấy tờ** (camera) or **Nhập tay**: name, date of birth, nationality, ID number; passport adds visa and entry date.
- Lists only ever show the last 4 digits. Document photos are not kept after reading.

> Mock only (#29), hidden in production builds: scanning fills sample data; sending confirms after 2.5 s. The real submission channel is set by the Bộ Công an guidance.
