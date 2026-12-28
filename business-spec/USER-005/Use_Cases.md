# Use Cases — Đăng nhập Admin bằng tài khoản và mật khẩu (USER-005)

> Quy tắc được trích bằng mã — chi tiết trong `Business_Rules.md`.

## UC-U08: Admin đăng nhập bằng tên đăng nhập và mật khẩu

**Actor:** Admin

**Preconditions:** Đã có tài khoản Admin (UC-U10).

**Main Flow:**
1. Admin mở màn đăng nhập Admin, nhập tên đăng nhập và mật khẩu.
2. Hệ thống kiểm số lần thử (BR-U27).
3. Hệ thống kiểm tên đăng nhập và mật khẩu (BR-U23, BR-U26).
4. Hệ thống đăng nhập Admin; ứng dụng mở trang quản trị.

**Postconditions:** Admin có phiên đăng nhập như mọi cách đăng nhập khác.

**Exception Flows:**

**1a. Bỏ trống tên đăng nhập hoặc mật khẩu:** hệ thống yêu cầu nhập đủ. Quay về bước 1.

**2a. Đã thử quá số lần cho phép:** hệ thống báo thử lại sau và cho biết thời gian chờ, kể cả khi lần này nhập đúng.

**3a. Tên đăng nhập không tồn tại, mật khẩu sai, hoặc tài khoản không còn là Admin / đã bị xoá:** hệ thống báo cùng một câu "Tên đăng nhập hoặc mật khẩu không đúng" (BR-U26). Quay về bước 1.

---

## UC-U09: Admin đổi mật khẩu

**Actor:** Admin

**Preconditions:** Admin đã đăng nhập và có mật khẩu.

**Main Flow:**
1. Admin nhập mật khẩu hiện tại và mật khẩu mới. Ứng dụng yêu cầu nhập lại mật khẩu mới để tránh gõ nhầm.
2. Hệ thống kiểm mật khẩu hiện tại và mật khẩu mới (BR-U25, BR-U28).
3. Hệ thống lưu mật khẩu mới.

**Postconditions:** Lần đăng nhập sau phải dùng mật khẩu mới. Các phiên đang đăng nhập giữ nguyên (BR-U29).

**Exception Flows:**

**2a. Mật khẩu hiện tại sai:** hệ thống báo sai, không đổi gì. Quay về bước 1. Số lần nhập sai cũng bị giới hạn (BR-U27).

**2b. Mật khẩu mới không đạt BR-U25 hoặc trùng mật khẩu hiện tại:** hệ thống nêu lý do. Quay về bước 1.

---

## UC-U10: Tạo tài khoản Admin đầu tiên

**Actor:** System (theo khai báo của người vận hành)

**Main Flow:**
1. Người vận hành khai báo tên đăng nhập và mật khẩu ban đầu trong cấu hình.
2. Khi khởi động, hệ thống thấy chưa có tài khoản nào có mật khẩu.
3. Hệ thống tạo tài khoản Admin với thông tin đã khai báo.

**Postconditions:** Admin đăng nhập được theo UC-U08.

**Exception Flows:**

**1a. Không khai báo gì:** hệ thống khởi động bình thường, không tạo Admin.

**1b. Chỉ khai báo một trong hai, hoặc giá trị không đạt BR-U24 / BR-U25:** hệ thống không khởi động và nêu rõ mục sai, không in mật khẩu.

**2a. Đã có tài khoản có mật khẩu:** hệ thống không tạo thêm và không đổi mật khẩu hiện có, kể cả khi khai báo đã thay đổi (BR-U30).

---

## Sửa use case đã có trong SYSTEM-001

| Use case | Thay đổi |
|---|---|
| UC-U03 Xoá tài khoản | Chỉ dành cho người dùng thường; Admin bị từ chối (BR-U31) |
| Mọi use case của người chơi (đội, kèo, thương lượng, tuyển mercenary, trò chuyện, đánh giá) | Admin không dùng được (BR-U31) |
