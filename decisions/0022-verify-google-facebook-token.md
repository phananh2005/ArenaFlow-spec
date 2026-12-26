# ADR-0022: Đăng nhập Google / Facebook bằng token do client gửi, backend xác minh; tắt OTP mock mặc định

| | |
|---|---|
| **Trạng thái** | Accepted (chủ repo duyệt 2026-12-26) |
| **Ngày** | 2026-12-26 |
| **Người quyết định** | Chủ repo (yêu cầu làm Google và Facebook, 2026-12-26) · solution-architect (đề xuất) |
| **Liên quan** | ADR-0001 (JWT, mục "Sửa đổi 2026-11-04") · ADR-0006 · ADR-0012 · `docs/agent/design/USER-001/` v7.0 |

## Bối cảnh (Context)
- `POST /auth/oauth` tin `email` client gửi, không kiểm `oauthToken`; `POST /auth/verify-otp` tin mọi mã 6 số. Ai biết email hoặc số điện thoại đều vào được tài khoản.
- ADR-0001 cấm deploy bản còn mock ra internet và yêu cầu ADR mới khi thay mock. Bản trên Render đang truy cập được từ internet; ngày 2026-12-26 DB Neon có 0 người dùng.
- API stateless, client là app và/hoặc web, chưa chốt nền tảng.

## Quyết định (Decision)
Chúng tôi sẽ để client đăng nhập bằng SDK của Google / Facebook rồi gửi token cho backend. Backend xác minh token, sau đó phát JWT của ArenaFlow như ADR-0001.

1. **Google:** nhận ID token. Kiểm chữ ký RS256 bằng khoá công khai của Google, `iss`, `aud` thuộc danh sách client ID của ArenaFlow, `exp`.
2. **Facebook:** nhận hai loại token, vì SDK trả loại khác nhau:
   - Access token (đăng nhập thường): gọi `debug_token`, kiểm `is_valid`, `app_id`, hạn dùng.
   - ID token (Limited Login trên iOS): kiểm như Google, `aud` = app ID.
3. **Khoá người dùng là ID của nhà cung cấp** (`sub` / `user_id`), không phải email. Email không nhận từ client và không lưu. Không tự gộp tài khoản trùng email.
4. **OTP mock tắt mặc định** ở mọi môi trường, chỉ bật bằng cấu hình tường minh ở máy dev. Thiếu bước này thì lỗ hổng mạo danh vẫn còn dù Google / Facebook đã xác minh thật.
5. **Thiếu cấu hình nhà cung cấp nào thì chỉ nhà cung cấp đó trả `503`**; phần còn lại vẫn chạy. Không có đường lui về mock.
6. **Không thêm dependency:** Nimbus JOSE (đã có) cho ID token, HTTP client của JDK cho Facebook.
7. **Giới hạn số lần gọi `POST /auth/oauth` theo IP**, bộ đếm trong bộ nhớ (một instance, ADR-0012).

**Phương án đã loại**
- `oauth2Login()` của Spring (redirect + server giữ trạng thái đăng nhập): cần session hoặc cookie, kém hợp với app mobile và API stateless.
- Firebase Auth / Google Identity Platform: thêm một nhà cung cấp danh tính và bảng giá riêng, trong khi ArenaFlow đã tự phát JWT.
- `google-api-client`: thêm dependency cho việc Nimbus làm được.
- Nhận `nonce` do client gửi kèm: giá trị này nằm trong ID token, người lấy được token cũng đọc được, nên backend so khớp không chặn thêm được gì. Muốn chống dùng lại token thì nonce phải do backend cấp và lưu.
- Lưu email để liên hệ hoặc gộp tài khoản: chưa chức năng nào dùng; Facebook có thể không trả email.

## Hệ quả (Consequences)

**Tích cực**
- Bỏ được đường mạo danh bằng email và số điện thoại; đáp ứng điều kiện deploy ngoài của ADR-0001 khi OTP mock tắt.
- Google và Facebook ID token xác minh tại chỗ, chỉ gọi mạng khi cần làm mới khoá.

**Tiêu cực / đánh đổi**
- Đổi hợp đồng API: client cũ gửi `email` không đăng nhập được; FE phải phát hành cùng đợt.
- Chưa đăng nhập được bằng số điện thoại ở môi trường deploy cho tới khi có SMS thật.
- Tài khoản mới không có số điện thoại (chưa có chức năng thêm số): không đạt điều kiện số điện thoại của huy hiệu xác minh, và không tìm được theo số điện thoại khi mời vào đội.
- ID token bị lộ dùng lại được tới khi hết hạn. Giảm thiểu bằng HTTPS và không ghi token vào log.
- Đăng nhập Facebook thường phụ thuộc Facebook ở mỗi lần đăng nhập.
- Người dùng dùng cả Google và Facebook có hai tài khoản.

**Cần theo dõi**
- Tích hợp SMS → ADR riêng, gồm giới hạn số lần gửi và nhập sai theo số điện thoại.
- Chạy nhiều instance → bộ đếm dùng chung.
- Cần chống dùng lại token → nonce do backend cấp.
- Cần một tài khoản dùng nhiều cách đăng nhập → chức năng liên kết, yêu cầu đăng nhập trước.
