# Data Model (Conceptual) — Đăng nhập Admin bằng tài khoản và mật khẩu (USER-005)

> Chỉ ghi phần **thay đổi** so với `SYSTEM-001/Data_Model_Conceptual.md`.

## Entity mới: Thông tin đăng nhập bằng mật khẩu

| Thuộc tính | Bắt buộc | Ghi chú |
|---|---|---|
| Tên đăng nhập | Có | BR-U24 |
| Mật khẩu | Có | Lưu ở dạng không đọc ngược lại được |
| Lần đổi mật khẩu gần nhất | Có | Để tra cứu |

**Quan hệ:** mỗi User có tối đa một thông tin đăng nhập bằng mật khẩu; chỉ User có vai trò Admin mới dùng được (BR-U23).

**Vòng đời:** tạo ở UC-U10 → đổi ở UC-U09. Không tự xoá.
