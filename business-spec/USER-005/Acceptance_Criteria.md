# Acceptance Criteria — Đăng nhập Admin bằng tài khoản và mật khẩu (USER-005)

## 1. Definition of Done (DoD)

- [ ] UC-U08, UC-U09, UC-U10 và việc tách biệt quyền (BR-U31) được implement
- [ ] BR-U23..BR-U31, BC-U07..BC-U09 được tuân thủ
- [ ] Đăng nhập Google của người dùng thường không đổi
- [ ] Mật khẩu không xuất hiện trong nhật ký và thông báo lỗi
- [ ] Unit + integration tests PASS; code review PASS

## 2. Functional Acceptance Criteria

| Mã | Given | When | Then |
|---|---|---|---|
| AC-U08-01 | Có Admin `admin` | Đăng nhập đúng tên và mật khẩu | Thành công; dùng được chức năng quản trị |
| AC-U08-02 | Như trên | Nhập `ADMIN` và đúng mật khẩu | Thành công (BR-U24) |
| AC-U08-03 | Như trên | (a) sai mật khẩu; (b) tên không tồn tại | Cả hai báo cùng một câu |
| AC-U08-04 | Tài khoản có mật khẩu nhưng không còn vai trò Admin, hoặc đã bị xoá | Đăng nhập đúng mật khẩu | Báo cùng câu như AC-U08-03 |
| AC-U08-05 | Cùng địa chỉ mạng đã thử 10 lần trong 15 phút | Thử lần thứ 11 với mật khẩu đúng | Bị từ chối, có thời gian chờ |
| AC-U08-06 | Như AC-U08-05 | Admin thử từ địa chỉ mạng khác | Đăng nhập được |
| AC-U09-01 | Admin đã đăng nhập | Đổi mật khẩu hợp lệ | Đăng nhập bằng mật khẩu mới được, bằng mật khẩu cũ không |
| AC-U09-02 | Admin đăng nhập trên thiết bị A và B | Đổi mật khẩu trên A | A và B vẫn đăng nhập (BR-U29) |
| AC-U09-03 | Admin đã đăng nhập | Nhập sai mật khẩu hiện tại | Bị từ chối; mật khẩu không đổi |
| AC-U09-04 | Admin đã đăng nhập | Mật khẩu mới dài 11 ký tự, hoặc trùng mật khẩu hiện tại | Bị từ chối, nêu lý do |
| AC-U09-05 | Người dùng thường (đăng nhập bằng Google) | Đổi mật khẩu | Bị từ chối |
| AC-U10-01 | Chưa có Admin; đã khai báo hợp lệ | Khởi động hệ thống | Có đúng một Admin đăng nhập được |
| AC-U10-02 | Đã có Admin; khai báo đổi sang mật khẩu khác | Khởi động lại | Mật khẩu hiện có không đổi, không có Admin mới |
| AC-U10-03 | Không khai báo | Khởi động | Khởi động bình thường, không có Admin |
| AC-U10-04 | Khai báo thiếu một mục, hoặc mật khẩu ngắn hơn 12 ký tự | Khởi động | Không khởi động; nêu mục sai, không in mật khẩu |
| AC-U31-01 | Admin đã đăng nhập | Tạo đội, xem kèo, xem đội của tôi, trò chuyện, xoá tài khoản | Tất cả bị từ chối; không có gì thay đổi |
| AC-U31-02 | Admin đã đăng nhập | Dùng từng chức năng chung ở `Business_Rules.md` §5 | Dùng được |
| AC-U31-03 | Người dùng thường đã đăng nhập | Mở phần quản trị, đổi mật khẩu | Bị từ chối |
| AC-U31-05 | Đội trưởng biết id của Admin | Mời Admin vào đội | Báo không tìm thấy người dùng; không có lời mời |
| AC-U31-04 | Người dùng thường đã đăng nhập | Dùng chức năng người chơi | Không đổi so với trước |

## 3. Non-Functional Acceptance Criteria

- Bảo mật: thời gian trả lời khi sai tên và khi sai mật khẩu không chênh lệch đủ để dò tên đăng nhập.
- Hiệu năng: theo chuẩn số truy vấn của dự án — thiết kế kỹ thuật chứng minh.

## 4. Test Scenarios (đồng thời)

1. **Hai bản hệ thống khởi động cùng lúc khi chưa có Admin:** chỉ tạo một Admin, cả hai đều khởi động được.
2. **Hai yêu cầu đổi mật khẩu cùng lúc:** không lỗi dữ liệu; đúng một trong hai mật khẩu mới dùng được.

## 5. Quyết định

| Câu | Chủ đề | Kết quả |
|---|---|---|
| Q-01 | Ai dùng mật khẩu | Chỉ Admin; người dùng thường giữ Google (user chốt 2026-12-28) |
| Q-02 | Tạo Admin đầu tiên | Từ khai báo cấu hình khi khởi động (user chốt 2026-12-28) |
| Q-03 | Phạm vi bản đầu | Đăng nhập và đổi mật khẩu; chưa có tạo Admin khác (user chốt 2026-12-28) |
| Q-04 | Độ dài mật khẩu | 12–64 ký tự, không bắt buộc loại ký tự (BR-U25) (user duyệt 2026-12-28) |
| Q-05 | Giới hạn số lần thử | 10 lần / 15 phút theo địa chỉ mạng, không khoá tài khoản (BR-U27) (user duyệt 2026-12-28) |
| Q-06 | Đổi mật khẩu có đăng xuất thiết bị khác | **Chưa làm**, để đợt sau (user chốt lại 2026-12-28, thay quyết định cùng ngày) |
| Q-07 | Admin tự xoá tài khoản | Không cho (BR-U31) (user duyệt 2026-12-28) |
| Q-09 | Quan hệ giữa Admin và phần người dùng thường | Tách biệt hoàn toàn: Admin chỉ vào màn quản trị, không vào màn người dùng thường (user chốt 2026-12-28) |
| Q-08 | Quên mật khẩu | Người vận hành xử lý, ứng dụng không có chức năng này (BC-U08) (user duyệt 2026-12-28) |
