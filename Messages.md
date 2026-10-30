# Automatic messages · Tin nhắn tự động

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/messages.png" alt="Messages screen" width="300">

| | |
|---|---|
| Route | `/messages` |
| Who | Owner only |
| Source | `src/pages/pms/messages.tsx`, `src/modules/pms/guests.store.ts` |
| Design | `Messages.dc.html` |

Messages sent to guests by Zalo, SMS when the guest does not use Zalo.

## Mẫu tin
Templates with an on/off switch and when they go out: Xác nhận đặt phòng · Nhắc trước ngày đến · Hướng dẫn nhận phòng · Cảm ơn và xin đánh giá · Nhắc chuyển cọc.

Template sheet: edit text, preview filled from a real booking, *Gửi SMS nếu Zalo không gửi được* (short, no diacritics), **Gửi thử**. Saving an edit sends it for Zalo approval; the old template keeps running meanwhile (*Chờ Zalo duyệt bản sửa*).

## Đã gửi
Send log; filter **Tất cả · Lỗi · Qua SMS**. Failed sends explain why (e.g. invalid phone → fix in [[Guest-Profile]]).

> Mock only (#31), hidden in production builds: nothing is actually sent.
