# ADR-0023: Admin đăng nhập bằng mật khẩu và tách khỏi API của người dùng thường

| | |
|---|---|
| **Trạng thái** | Accepted (chủ repo duyệt 2026-12-28) |
| **Ngày** | 2026-12-28 |
| **Người quyết định** | Chủ repo (yêu cầu mật khẩu cho Admin, tách biệt hai loại tài khoản, gác lại việc thu hồi JWT — 2026-12-28) · solution-architect (đề xuất) |
| **Liên quan** | ADR-0001 (JWT) · ADR-0012 (một instance) · ADR-0022 (Google / Facebook) · `docs/agent/design/USER-005/` |

## Bối cảnh (Context)
- Repo chưa có mật khẩu; `security-backend.md` §3 yêu cầu ADR trước khi thêm.
- Chưa có tài khoản Admin nào và không có chức năng tạo.
- Đến nay Admin gọi được mọi API của người dùng thường (tạo đội, nhận kèo…). Chủ repo muốn Admin chỉ dùng phần quản trị.

## Quyết định (Decision)
Chúng tôi sẽ thêm mật khẩu **chỉ cho Admin**, và tách quyền của hai role theo đường dẫn.

1. **Bảng riêng `admin_credential`**, không thêm cột vào `"user"`: người dùng thường không có dữ liệu mật khẩu, câu đọc `"user"` không kéo theo bản băm.
2. **Băm bằng BCrypt cost 10** qua `PasswordEncoder` của Spring; đã có sẵn trong classpath, không thêm dependency.
3. **Phát cùng loại JWT như ADR-0001, chưa thu hồi khi đổi mật khẩu.** Việc thu hồi để đợt sau.
4. **Role `ADMIN` chỉ gọi được** `/api/v1/admin/**` và một danh sách API chung khai tường minh. Mọi API khác yêu cầu role `USER`, nên API mới mặc định không mở cho Admin.
5. **Admin đầu tiên tạo lúc khởi động** từ `ADMIN_USERNAME`, `ADMIN_PASSWORD`, chỉ khi bảng chưa có dòng nào.
6. **Giới hạn số lần thử theo IP**, không khoá tài khoản.

**Phương án đã loại**
- Chỉ ẩn màn hình ở FE: Admin vẫn gọi thẳng được API.
- Chuyển hết API chung sang `/api/v1/admin/**`: phải nhân đôi API hồ sơ, thông báo, địa điểm mà hành vi giống nhau.
- Liệt kê API bị cấm với Admin: API mới bị quên là mở nhầm.
- Seed Admin bằng migration: bản băm nằm trong Git và giống nhau ở mọi môi trường.
- Khoá tài khoản sau N lần sai: người ngoài cố ý nhập sai để khoá Admin.
- Argon2id: Spring cần thêm Bouncy Castle.

## Hệ quả (Consequences)

**Tích cực**
- Admin không phụ thuộc Google; tài khoản Admin không lẫn vào đội, kèo, đánh giá.

**Tiêu cực / đánh đổi**
- **Đổi mật khẩu không chặn được token đã lộ:** refresh token cũ tự gia hạn được mãi. Trước khi có chức năng thu hồi, chỉ xử lý được bằng đánh dấu xoá tài khoản trong DB (có tác dụng sau tối đa 1 giờ) hoặc đổi `JWT_SECRET` (ngay lập tức, đăng xuất mọi người).
- Thêm một đường đăng nhập có thể bị dò mật khẩu. Giảm thiểu: mật khẩu ≥ 12 ký tự, giới hạn theo IP, một câu lỗi chung.
- Chạy sau proxy mà chưa đặt `CLIENT_IP_HEADER` thì mọi người chung một IP: 10 lần thử của người lạ chặn Admin đăng nhập trong 15 phút. **Phải** đặt biến này ở nơi truy cập được từ ngoài.
- Với `open-in-view=true`, mỗi lần đăng nhập giữ một kết nối DB trong lúc băm; chặn trên bằng giới hạn theo IP.
- Mật khẩu ban đầu nằm trong biến môi trường; nên đổi sau lần đăng nhập đầu rồi gỡ biến.

**Cần theo dõi**
- Thu hồi JWT khi đổi mật khẩu. Hướng đã xem xét: refresh token mang số phiên bản mật khẩu, đổi mật khẩu thì tăng số; không so theo thời điểm phát vì chỉ chính xác tới giây.
- Nhiều Admin → chức năng tạo / khoá Admin.
- Chạy nhiều instance → bộ đếm dùng chung (ADR-0012).
