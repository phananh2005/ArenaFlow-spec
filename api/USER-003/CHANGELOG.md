# CHANGELOG — USER-003 Tra cứu cho người dùng

## [v2.5] — 2026-12-26

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Đồng bộ với code USER-001 v7.0 | Không |
| 2 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v2.4 → v2.5 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-003: không đổi.

## [v2.4] — 2026-12-26

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message) · **Tóm tắt:** Sửa ví dụ `avatarUrl` theo dạng URL ảnh của ArenaFlow; cập nhật tài liệu nội bộ BE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Đồng bộ với code USER-004 | Không |
| 2 | `API_Spec.md`, ví dụ JSON có `avatarUrl` | Sửa ví dụ | URL mẫu cũ → `https://images.example.com/avatars/…` | Ảnh đại diện nay lưu trên kho ảnh của ArenaFlow (`USER-004`) | Không; kiểu và tên field không đổi |
| 3 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v2.3 → v2.4 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-003: không đổi.

## [v2.3] — 2026-12-22

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message, header) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Tách lõi giới hạn số lần gọi thành thành phần dùng chung để VENUE-001 dùng lại (tech-debt #10); giới hạn 2.3 giữ nguyên 30 lần / 60 giây / `USER_007` | Không |
| 2 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v2.2 → v2.3 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-003: không đổi. Cùng đợt: VENUE-001 v7.0 (2.4 thêm `429 VENUE_019`).

## [v2.2] — 2026-12-16

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message, header) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Ghi nhận các tài liệu đã đồng bộ sau khi phát hành | Không |
| 2 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v2.1 → v2.2 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-003: không đổi.

## [v2.1] — 2026-12-16

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message, header) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE theo code khi tích hợp, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Đồng bộ thiết kế với code sau tích hợp và review code | Không |
| 2 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v2.0 → v2.1 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-003: không đổi. Cùng đợt: ADR-0016 (cập nhật, còn `Proposed`), USER-001 v5.4 (tài liệu nội bộ BE).

## [v2.0] — 2026-11-21

**Type:** MAJOR (đổi định dạng mọi giá trị thời gian: bỏ `Z`/offset, giá trị theo giờ Việt Nam) · **Tóm tắt:** Thời gian theo giờ Việt Nam, không kèm múi giờ (SYSTEM-002).

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | `API_Spec.md` §1 (quy ước chung), §4 (kiểu `datetime`), `invitedAt`, `joinedAt` | Đổi | Chuỗi ISO-8601 kèm múi giờ, response trả UTC (vd `"2026-11-12T11:00:00Z"`) → giờ Việt Nam, **không** kèm múi giờ, ở cả request và response (vd `"2026-11-12T18:00:00"`); request kèm `Z`/offset → `400 VALIDATION_ERROR` | SRS SYSTEM-001 v1.13 BC-M05 (user chốt 2026-11-21); SYSTEM-002 `API_Spec.md` §1.1 | Đọc và gửi thời gian theo SYSTEM-002 `API_Spec.md` §1.1: hiển thị nguyên giá trị, không đổi theo múi giờ máy; khi so với giờ hiện tại coi là UTC+7 |
| 2 | Ví dụ JSON | Sửa | Giá trị `…Z` đổi sang cùng thời điểm theo giờ Việt Nam (cộng 7 giờ, bỏ `Z`) | Như #1 | Không |
| 3 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Như #1 | Không |
| 4 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v1.1 → v2.0 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- Không đổi endpoint, field, mã lỗi; chỉ đổi định dạng giá trị thời gian.
- Cùng đợt: SYSTEM-002 `API_Spec.md` v1.0 (quy ước thời gian toàn hệ thống, thứ tự phát hành BE/FE).

## [v1.1] — 2026-11-18

**Type:** MINOR (không đổi endpoint, field, mã thành công, mã lỗi, message) · **Tóm tắt:** Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE.

### Thay đổi

| # | Vị trí | Loại | Cũ → Mới | Lý do | FE cần làm gì |
|---|---|---|---|---|---|
| 1 | Tài liệu nội bộ BE | Sửa | Cập nhật tài liệu nội bộ BE, không ảnh hưởng FE | Góp ý review thiết kế 2026-11-17 | Không |
| 2 | Header 3 tài liệu thiết kế USER-003 | Ghi nhận | v1.0 → v1.1 | Đồng bộ phiên bản | Không |

### Ảnh hưởng
- API contract USER-003: không đổi.
