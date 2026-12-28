# Business Rules — Đăng nhập Admin bằng tài khoản và mật khẩu (USER-005)

> Mã tiếp nối USER-004.

## 1. Validation Rules

| Rule ID | Mô tả | Khi nào áp dụng |
|---|---|---|
| BR-U23 | Chỉ tài khoản **Admin** đăng nhập được bằng mật khẩu. Người dùng thường không có mật khẩu và không tự tạo được | Khi đăng nhập bằng mật khẩu |
| BR-U24 | Tên đăng nhập: 3–50 ký tự, gồm chữ cái không dấu, chữ số và `.` `_` `-`; không phân biệt hoa thường; không trùng nhau | Khi tạo tài khoản Admin |
| BR-U25 | Mật khẩu: 12–64 ký tự, gồm chữ cái không dấu, chữ số, ký hiệu và khoảng trắng; phân biệt hoa thường; không bắt buộc phải có đủ các loại ký tự; không được toàn khoảng trắng | Khi tạo tài khoản Admin, đổi mật khẩu |
| BR-U26 | Đăng nhập thất bại vì bất kỳ lý do nào liên quan tới tài khoản đều báo **cùng một câu**, để người ngoài không dò được tên đăng nhập nào có thật | Khi đăng nhập bằng mật khẩu |
| BR-U27 | Tối đa **10 lần thử trong 15 phút gần nhất** từ cùng một địa chỉ mạng, tính cả lần đúng. Đổi mật khẩu: tối đa 10 lần trong 15 phút cho mỗi Admin. Không khoá tài khoản, để người ngoài không cố tình nhập sai làm Admin thật bị khoá | Khi đăng nhập, đổi mật khẩu |
| BR-U28 | Đổi mật khẩu phải nhập đúng mật khẩu hiện tại; mật khẩu mới phải khác mật khẩu hiện tại | Khi đổi mật khẩu |
| BR-U29 | Đổi mật khẩu chỉ có tác dụng với lần đăng nhập sau; các phiên đang đăng nhập **chưa** bị đăng xuất. Việc đăng xuất thiết bị khác làm ở đợt sau | Khi đổi mật khẩu |
| BR-U30 | Thông tin khai báo ban đầu chỉ dùng khi **chưa có tài khoản nào có mật khẩu**, kể cả tài khoản đã bị thu quyền Admin hoặc đã bị xoá. Sau đó thay đổi khai báo không có tác dụng; muốn tạo lại thì làm theo BC-U08 | Khi hệ thống khởi động |
| BR-U31 | **Tách biệt hai loại tài khoản.** Admin chỉ dùng được phần quản trị cùng các chức năng chung ở §5; mọi chức năng khác của người dùng thường đều bị từ chối, kể cả xoá tài khoản. Người dùng thường không dùng được phần quản trị | Mọi chức năng |

## 2. State Transitions

Không có trạng thái riêng.

## 3. Calculation Rules

Không có.

## 4. Constraints

| Constraint ID | Mô tả |
|---|---|
| BC-U07 | Tài khoản Admin tạo theo UC-U10 là tài khoản riêng, không gắn với tài khoản Google nào; tên hiển thị ban đầu là "Quản trị viên", đổi được trong hồ sơ |
| BC-U08 | Quên mật khẩu: người vận hành vô hiệu tài khoản Admin cũ trong dữ liệu rồi khởi động lại với khai báo mới (UC-U10). Ứng dụng không có chức năng này |
| BC-U09 | Hệ thống ghi nhật ký đăng nhập thành công, thất bại và đổi mật khẩu; không ghi mật khẩu và tên đăng nhập đã nhập sai |

## 5. Authorization Rules

| Actor | Có thể | Không thể |
|---|---|---|
| User | Đăng nhập bằng Google; dùng phần người chơi như hiện tại | Đăng nhập bằng mật khẩu, tạo mật khẩu; vào phần quản trị |
| Admin | Đăng nhập bằng mật khẩu, đổi mật khẩu của chính mình; mọi chức năng quản trị hiện có, gồm xem chi tiết đội; **chức năng chung:** xem / sửa hồ sơ và ảnh đại diện của chính mình, thông báo của mình, danh mục khu vực, thêm / sửa địa điểm và ảnh địa điểm | Đổi mật khẩu của người khác, tạo Admin khác, xoá tài khoản; tạo đội, vào đội, kèo, thương lượng, tuyển mercenary, trò chuyện, đánh giá, report; danh sách địa điểm của người dùng (dùng danh sách quản trị) |
