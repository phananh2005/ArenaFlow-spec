# Overview — Ảnh đại diện người dùng và đội (USER-004)

| Mục | Giá trị |
|---|---|
| Mã chức năng | `USER-004` |
| Domain | User Management, Team Management |
| Spec gốc | `docs/agent/business-spec/SYSTEM-001/` (UC-U02, UC-T01, UC-V02, BR-V15, BC-U02) · `docs/agent/business-spec/USER-002/` (BR-T11) |
| Tác giả | business-analyst agent |
| Ngày / Phiên bản | 2026-12-25 · v1.0 (baseline — user duyệt 2026-12-25) |
| Nguồn yêu cầu | Đợt 2 của quyết định lưu ảnh (ADR-0021); chủ dự án chốt các điểm ở `Acceptance_Criteria.md` §5 ngày 2026-12-25 |

## 1. Tổng quan

Người dùng tải ảnh đại diện của mình, đội trưởng tải ảnh đại diện của đội, trực tiếp trong ứng dụng. Trước đây hai nơi này chỉ nhận một đường dẫn ảnh do người dùng tự nhập, hệ thống không kiểm soát được nội dung phía sau.

## 2. Objectives (Mục tiêu)

- Đặt, thay và xoá được ảnh đại diện mà không cần dịch vụ lưu ảnh bên ngoài.
- Mọi ảnh đại diện hiển thị trong ứng dụng đều là file đã được hệ thống kiểm tra.

## 3. Actors

| Actor | Vai trò trong chức năng |
|---|---|
| User (kể cả Admin) | Đặt, thay, xoá ảnh đại diện của chính mình |
| Đội trưởng (Team Captain) | Đặt, thay, xoá ảnh đại diện của đội mình |

## 4. In Scope

- UC-U06, UC-U07: đặt / thay, xoá ảnh đại diện cá nhân.
- UC-T09, UC-T10: đặt / thay, xoá ảnh đại diện đội.
- Sửa UC-U02, UC-T01 và chức năng sửa thông tin đội: không còn nhập đường dẫn ảnh.

## 5. Out of Scope

- Cắt, xoay, thu nhỏ ảnh ở phía hệ thống: ứng dụng làm trước khi tải lên.
- Tự động phát hiện ảnh có nội dung xấu.
- Báo cáo ảnh đại diện; Admin gỡ ảnh đại diện của người khác (`Acceptance_Criteria.md` §5 Q-06).
- Lịch sử các ảnh đại diện đã dùng.

## 6. Assumptions

- Chưa có người dùng hay đội nào có ảnh đại diện (kiểm 2026-12-24) → không có dữ liệu cũ cần chuyển.
- Ứng dụng tự hiển thị ảnh mặc định khi chưa có ảnh đại diện.

## 7. Constraints

- Mọi nơi đang hiển thị ảnh đại diện giữ nguyên cách hiển thị, kể cả quy tắc che ảnh của người đã xoá tài khoản (BC-U02).

## 8. Quyết định đã chốt

Xem `Acceptance_Criteria.md` §5.
