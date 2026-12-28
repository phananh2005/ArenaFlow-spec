# Overview — Đăng nhập Admin bằng mật khẩu và tách biệt màn quản trị (USER-005)

| Mục | Giá trị |
|---|---|
| Mã chức năng | `USER-005` |
| Domain | User Management |
| Spec gốc | `docs/agent/business-spec/SYSTEM-001/` (UC-U01, UC-U03, BR-U02, Overview §6) |
| Tác giả | business-analyst agent |
| Ngày / Phiên bản | 2026-12-28 · v1.1 (v1.0 user duyệt 2026-12-28; v1.1 cùng ngày: tách biệt Admin và người dùng thường, gác lại việc đăng xuất thiết bị khác) |
| Nguồn yêu cầu | Chủ dự án yêu cầu 2026-12-28; các điểm đã chốt ở `Acceptance_Criteria.md` §5 |

## 1. Tổng quan

Admin đăng nhập ở một màn hình riêng bằng tên đăng nhập và mật khẩu. Người dùng thường tiếp tục đăng nhập bằng Google và không có mật khẩu. Hai bên tách biệt hoàn toàn: Admin chỉ dùng phần quản trị, người dùng thường chỉ dùng phần người chơi. Trước đây hệ thống chưa có cách nào để một Admin đăng nhập nếu không đi qua Google.

## 2. Objectives (Mục tiêu)

- Admin vào được trang quản trị mà không cần tài khoản Google.
- Admin không vào được màn người dùng thường và ngược lại.
- Có Admin đầu tiên ngay khi cài đặt hệ thống, không phải sửa dữ liệu bằng tay.
- Đường đăng nhập bằng mật khẩu không làm yếu bảo mật của tài khoản người dùng thường.

## 3. Actors

| Actor | Vai trò trong chức năng |
|---|---|
| Admin | Đăng nhập bằng mật khẩu, đổi mật khẩu của chính mình |
| Người vận hành | Khai báo tên đăng nhập và mật khẩu ban đầu khi cài đặt hệ thống |
| System | Tạo tài khoản Admin đầu tiên khi khởi động |

## 4. In Scope

- UC-U08: Admin đăng nhập bằng tên đăng nhập và mật khẩu.
- UC-U09: Admin đổi mật khẩu.
- UC-U10: hệ thống tạo tài khoản Admin đầu tiên.
- Tách biệt quyền: Admin không dùng được chức năng của người chơi (BR-U31).

## 5. Out of Scope

- Đăng ký, đăng nhập bằng mật khẩu cho người dùng thường.
- Admin tạo hoặc khoá tài khoản Admin khác; màn hình quản lý Admin.
- Quên mật khẩu, gửi email / SMS đặt lại mật khẩu: người vận hành xử lý (BC-U08).
- Xác thực hai bước.
- Đăng xuất các thiết bị khác khi đổi mật khẩu: để làm sau (user chốt 2026-12-28).

## 6. Assumptions

- Hiện chưa có tài khoản Admin nào (kiểm 2026-12-28).
- Ứng dụng có màn đăng nhập Admin riêng; màn đăng nhập của người dùng thường không hiện ô mật khẩu.

## 7. Constraints

- Đăng nhập xong, Admin dùng các chức năng quản trị như hiện tại; các chức năng quản trị không đổi.
- Mật khẩu không bao giờ được hiển thị lại, ghi vào nhật ký hay lưu ở dạng đọc được.
