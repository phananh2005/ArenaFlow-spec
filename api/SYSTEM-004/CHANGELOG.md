# CHANGELOG — SYSTEM-004 Tính năng chưa sẵn sàng và cách hiển thị

## [v1.1] — 2026-12-28

**Type:** MINOR (không đổi endpoint, field, mã lỗi) · **Tóm tắt:** Đăng nhập Google đã sẵn sàng; FE không cần chờ thêm.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | §4 — mục 4.1 Đăng nhập bằng Google | Bỏ giới hạn | Chờ thông báo rồi mới thử → dùng được ngay | BE đã xác minh token Google thật; việc FE phát triển không phụ thuộc BE đang chạy ở máy chủ nào | Gọi `POST /api/v1/auth/oauth` theo USER-001 `API_Spec.md` §2.1, với BE chạy ở bất kỳ đâu, kể cả trên máy mình; giữ `loginGoogle: 'READY'` |

### Ảnh hưởng
- Các mục 4.2–4.5 giữ nguyên số và nội dung.
- Đăng nhập bằng Facebook và số điện thoại vẫn khoá (§2.1, §2.2): Facebook trả `503 AUTH_006`, số điện thoại trả `503 AUTH_008`.
- App chạy trên trình duyệt vẫn phải gọi API qua proxy của dev server (§5).
