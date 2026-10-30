# Search · Tìm đặt phòng

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/search.png" alt="Search screen" width="300">

| | |
|---|---|
| Route | `/search` |
| Who | Owner and staff |
| Source | `src/pages/pms/search.tsx` |
| Design | `Search.dc.html` |

Search all bookings of the homestay by name (with or without diacritics), phone, or code (`DP-0004`). The query goes in the request body (never in a URL), sent after typing pauses.

- Empty: *Mở gần đây* (last opened) or *Khách hôm nay*.
- Results grouped: **Đang ở · Sắp đến · Đã qua và đã huỷ**.
- No result: **+ Đặt phòng mới** or clear.
