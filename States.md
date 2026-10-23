# States · Tải, mất mạng, lỗi, trống, quyền

| | |
|---|---|
| Design | `States.dc.html` |

Shared patterns used across screens:
- **Loading**: spinner in the button that was pressed.
- **Empty**: plain sentence + the next action (e.g. *+ Đặt phòng mới*).
- **Error**: inline `alert` under the field or section, in plain Vietnamese.
- **No permission**: staff on owner screens see *Bạn chưa có quyền…* with **Về Hôm nay**.
- **Hoàn tác**: every recorded action shows a 6 s toast with Hoàn tác (pauses while pressed or focused).
