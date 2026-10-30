# Channels · Kênh bán phòng (OTA)

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/channels.png" alt="Channels screen" width="300">

| | |
|---|---|
| Route | `/channels` (from [[More]], [[Rooms]], the OTA band on [[Today]]) |
| Who | Owner and staff; adding/removing links and commission: owner only |
| Source | `src/pages/pms/channels.tsx`, `src/modules/pms/sales.store.ts` |
| Design | `Channels.dc.html` |

Airbnb, Booking.com, Agoda via iCal; synced automatically every hour. **Đồng bộ ngay** syncs every link of the homestay.

## Kênh đã thiết lập
Per channel: status (*Đang chạy* · error · *Chưa kết nối*), last sync, bookings, commission %. Plus **Trang đặt phòng riêng** (no commission) → [[Booking-Site]].

## Channel sheet
- With hueni-api, adding and removing links is done on the web admin; the app shows status and syncs.
- One iCal link per room, with status text; **Thử lại** / **Đồng bộ ngay**. A dead link cannot be retried: paste a new one.
- Add link (must start with `https://` and end with `.ics`). Only the host is kept and shown: full links contain OTA tokens.
- Disconnect a room (Hoàn tác). Commission % feeds *Thực nhận* in [[Report]].

## Conflicts
**Xử lý trùng phòng**: an OTA booking overlaps a direct one. Options: move the direct guest to a free room, or *Giữ nguyên, tôi tự liên hệ* (stays in *Cần xử lý* on [[Today]]). OTA bookings are never rejected.

**Lần đồng bộ gần đây**: sync log.

> API (hueni-api): feeds `GET /places/:id/calendar_feeds`, **Đồng bộ ngay** `POST /calendar_feeds/:id/sync` (too-frequent and failed syncs show the server's sentence), commission % `PATCH /places/:id/commissions`, recent syncs from `GET /places/:id/activity`.
