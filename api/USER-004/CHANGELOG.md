# CHANGELOG — USER-004 Ảnh đại diện người dùng và đội

## [v2.0] — 2026-12-28

**Type:** MAJOR (Admin nhận mã lỗi khác hoặc bị từ chối; người dùng thường không đổi; quy tắc chung ở USER-001 v8.0) · **Tóm tắt:** Admin không dùng API ảnh đội.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | 2.4–2.6 (ảnh đội) | Đổi quyền | Admin nhận `TEAM_002` → `403 AUTH_013` | Tách biệt Admin và người dùng thường (`USER-005`) | Không hiện chức năng ảnh đội ở trang quản trị |

### Ảnh hưởng
- Người dùng thường: không đổi.

## [v1.2] — 2026-12-26

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Dọn phần dữ liệu cũ không còn dùng | Không |
| 2 | Header 3 tài liệu thiết kế USER-004 | Ghi nhận | v1.1 → v1.2 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-004: không đổi.

## [v1.1] — 2026-12-26

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Đồng bộ với code sau khi triển khai | Không |
| 2 | Header 3 tài liệu thiết kế USER-004 | Ghi nhận | v1.0 → v1.1 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-004: không đổi.
