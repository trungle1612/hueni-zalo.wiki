# Login · Đăng nhập

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/login.png" alt="Login screen" width="300">

| | |
|---|---|
| Route | `/login` |
| Who | Everyone signed out |
| Source | `src/pages/pms/login.tsx` |
| Design | `Login.dc.html` |

Zalo identity only, no password. One button: **Đăng nhập bằng Zalo**.

Under the title, one line says who hueni is for (chủ cơ sở lưu trú and their staff) and why sign-in is needed (to know which homestay you belong to and show only its data). The footer links **Điều khoản sử dụng** and **Chính sách bảo mật**, opened in-app (Zalo CP §6.4, hueni-zalo #59).

- Every other screen redirects here while signed out.
- Sign-in is remembered on the device (`localStorage` key `pms.session`: hueni ApiToken, user, homestays with role and rights). `GET /me` on start refreshes homestays added or removed on the web.
- Zalo account not known yet → **Dùng số điện thoại Zalo** links the account the owner created in the web admin (`phone_token`).
- Still unknown → **Tôi là chủ cơ sở mới: đăng ký**: owner sign-up request, then *Đã gửi yêu cầu đăng ký* (edit while pending) or *Yêu cầu chưa được duyệt* (**Gửi lại**).
- Staff without an account: the owner adds them in [[Staff-and-Audit]].
- Sign out from [[More]] → Tài khoản → Đăng xuất. A token the server no longer accepts signs in again quietly once, else signs out.

> API (hueni-api #174): `zmp-sdk getAccessToken` → `POST /api/v1/session` (`access_token`, `phone_token`) → ApiToken; sign-up `POST|PATCH /api/v1/registration` with `X-Registration-Token`. Mock (no `VITE_API_URL`): any tap signs in.
