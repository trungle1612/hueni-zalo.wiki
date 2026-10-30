# hueni-zalo

Zalo Mini App for running a homestay's day: rooms, bookings, check-in/out, cleaning, money. Front-end for hueni-api; the mini PMS behind hueni.me's *Phòng trống*.

- Stack: Zalo Mini App (zmp-sdk, zmp-ui), React 18, Vite, TypeScript, zustand, SCSS.
- All UI copy in Vietnamese. Sign-in with Zalo only (no password).
- **Status: connected to hueni-api `/api/v1`** (`src/modules/pms/api.ts`, `remote.ts`), except [[Registration]] (#29), [[Messages]] (#31) and the folio's Chứng từ (#30, #31). Those are listed in `MOCK_ONLY` (`src/modules/pms/live.ts`): hidden in production builds, shown in `vite dev`.
- `vite dev` without `VITE_API_URL` runs every screen on in-memory mock data (`src/modules/pms/*.store.ts`).
- The server owns the rules: the app shows its Vietnamese `message` as-is when it refuses.
- Design: *Simple PMS* canvas (23 artboards) + *Simple PMS* design system. Styles in `src/modules/pms/pms.scss`.

## Roles
| Role | Can |
|---|---|
| Owner (`manage`) | Everything, incl. prices, report, setup, Hoàn tác of check-in/out |
| Staff (`operate`) | Daily operations; owner-only screens show a permission message. Extra rights per person (set in [[Staff-and-Audit]]): **Giảm giá** (up to 10%), **Hoàn tiền** without approval, **Xem báo cáo** |

## Navigation
Tab bar: **Hôm nay · Lịch · Phòng · Báo cáo · Thêm**. The homestay switcher sits in the header when a user has more than one.

## Screens

### Core
| Screen | Route | Who |
|---|---|---|
| [[Login]] | `/login` | all |
| [[Today]] · Hôm nay | `/` | all |
| [[Calendar]] · Lịch phòng | `/calendar` | all |
| [[Rooms]] · Phòng | `/rooms` | all |
| [[Room-Form]] · Thêm/sửa phòng | `/rooms/new`, `/rooms/:id/edit` | owner |
| [[Booking-Detail]] · Chi tiết đặt phòng | `/bookings/:id` | all |
| [[Booking-Form]] · Đặt phòng mới / Sửa | `/bookings/new`, `/bookings/:id/edit` | all |
| [[Search]] · Tìm đặt phòng | `/search` | all |
| [[Report]] · Báo cáo | `/report` | owner |
| [[More]] · Thêm | `/more` | all |

### Daily operations
| Screen | Route | Who |
|---|---|---|
| [[Registration]] · Khai báo lưu trú | `/registration` | all |
| [[Shift]] · Giao ca | `/shift` | all |
| [[Housekeeping]] · Buồng phòng | `/housekeeping` | all |

### Guests and sales
| Screen | Route | Who |
|---|---|---|
| [[Guest-Profile]] · Hồ sơ khách | `/guests`, `/guests/:id` | all |
| [[Folio]] · Phiếu tính tiền | `/bookings/:id/folio` | all |
| [[Group-Booking]] · Đặt phòng theo đoàn | `/groups/new`, `/groups/:id` | all |
| [[Channels]] · Kênh bán phòng | `/channels` | all (edit: owner) |
| [[Booking-Site]] · Trang đặt phòng riêng | `/booking-site` | owner |
| [[Messages]] · Tin nhắn tự động | `/messages` | owner |

### Setup
| Screen | Route | Who |
|---|---|---|
| [[Rates]] · Loại phòng và giá | `/rates` | owner |
| [[Staff-and-Audit]] · Nhân viên và nhật ký | `/staff` | owner |

Shared patterns (loading, empty, error, permission, Hoàn tác): [[States]].

## Domain rules (from hueni-api)
- `end_date` is exclusive: the checkout day is free.
- Late arrivals after midnight count for the previous day until 06:00.
- Manual bookings cannot overlap; OTA bookings that overlap are shown as conflicts, never rejected.
- No Giữ chỗ: a booking is confirmed or cancelled (hueni-api #127); whether money came in is *Đã cọc* / *Chưa cọc*. A cancelled booking can be restored (Khôi phục) if its nights are still free.
- Cancelled and OTA-removed bookings stay as history.
- Bảo trì blocks a room from today through its expected end date (hueni-api #121); afterwards the room needs cleaning.
- A price change applies to new bookings; upcoming bookings keep their quoted price (`bookings.price` / `weekend_price`, hueni-api #120). A room move keeps the quote.
- Friday and Saturday nights use the room's weekend price (T6–T7); blank = weekday price. Seasons (hueni-api #163): + the season's % on its nights, the higher % when seasons overlap; each night keeps the % it was booked at, so editing a season never reprices existing bookings. Ở dài ngày: 7+ nights take 10% off when the homestay had it on at booking time. Night price = quote × (1 + season %) × (1 − 10%), rounded to 1.000 ₫. Phụ thu theo khách and Chính sách huỷ are display only (never billed, never change refunds).
- Revenue = each night at its booking's quoted price; bookings made while the room had no price follow the room's current price.
- Guest data stays in the app: never in URLs or share links. ID numbers are masked; viewing the full number is logged.
