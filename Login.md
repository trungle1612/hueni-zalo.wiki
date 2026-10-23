# Login · Đăng nhập

<img src="https://raw.githubusercontent.com/wiki/trungle1612/hueni-zalo/images/login.png" alt="Login screen" width="300">

| | |
|---|---|
| Route | `/login` |
| Who | Everyone signed out |
| Source | `src/pages/pms/login.tsx` |
| Design | `Login.dc.html` |

Zalo identity only, no password. One button: **Đăng nhập bằng Zalo**.

- Every other screen redirects here while signed out.
- Sign-in is remembered on the device (`localStorage` key `pms.signedIn`).
- Sign out from [[More]] → Tài khoản → Đăng xuất.

> Mock: sign-in waits 1.2 s and succeeds. Real flow: `zmp-sdk getAccessToken` → hueni-api maps to `users.zalo_id`.
