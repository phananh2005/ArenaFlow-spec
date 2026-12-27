# API Specification — Tính năng chưa sẵn sàng và cách hiển thị


| Mục | Giá trị |
|---|---|
| Mã chức năng | `SYSTEM-004` |
| Phạm vi tầng | Backend (Spring Boot REST API). Frontend: ngoài phạm vi repo này |
| Repo | ArenaFlow-be |
| Quy ước áp dụng | `api-convention.md` (envelope lỗi §4.4, mã lỗi §6); [ADR-0022](../../decisions/0022-verify-google-facebook-token.md) |
| Spec nghiệp vụ | `docs/agent/business-spec/SYSTEM-001/` — BR-U01, BR-R04, BR-V11, Overview §5; `docs/agent/business-spec/USER-003/` — BC-U05 |
| Tác giả / Ngày / Phiên bản | developer · 2026-12-27 · **v1.0** (baseline) |

## 1. Tổng quan

Tài liệu này cho FE biết tính năng nào **chưa dùng được** ở thời điểm hiện tại và app nên hiển thị gì cho người dùng. Tính năng không có tên ở đây thì làm theo API_Spec của mã tương ứng.

Mã này không thêm endpoint, không thêm mã lỗi.

### 1.1. Quy tắc hiển thị

**Mọi tính năng chưa dùng được vẫn hiện trên app**, nhưng khoá lại và có ghi chú. FE không ẩn nút.

| Nhóm | Nghĩa | Ghi chú tiếng Việt | Ghi chú tiếng Anh |
|---|---|---|---|
| `COMING_SOON` (§2) | Đã có kế hoạch làm | "Đang phát triển" | "Coming soon" |
| `UNSUPPORTED` (§3) | Chưa có kế hoạch, hoặc đã quyết định chưa làm ở bản này | "Chưa hỗ trợ" | "Not supported yet" |
| `LIMITED` (§4) | Dùng được nhưng kết quả chưa đầy đủ | Câu riêng ở từng mục | — |

**Nút bị khoá (`COMING_SOON`, `UNSUPPORTED`):**
- Hiện mờ, không bấm được, ghi chú nằm ngay cạnh tên nút và luôn nhìn thấy. Không chỉ dùng màu hay tooltip.
- Không gọi API, không mở màn hình khác, không hiện thông báo lỗi.
- Không ghi thời gian dự kiến.
- Chỉ hiện với người sẽ được dùng tính năng đó. Vd nút của đội trưởng thì chỉ đội trưởng thấy.

```jsx
<button disabled>
  Tiếp tục với Facebook <small>(Đang phát triển)</small>
</button>
```

### 1.2. Cách lấy tình trạng

BE **không có** API trả danh sách này. FE khai báo tình trạng trong cấu hình của app theo §2–§4. Khi một tính năng được mở, `CHANGELOG.md` của mã này có mục mới; FE đổi cấu hình rồi phát hành lại.

```js
// Ví dụ cấu hình ở FE
export const FEATURES = {
  loginGoogle: 'READY',
  loginFacebook: 'COMING_SOON',
  loginPhone: 'COMING_SOON',
  profilePhone: 'COMING_SOON',
  pushNotification: 'COMING_SOON',
  cancelInvitation: 'UNSUPPORTED',
  onlinePayment: 'UNSUPPORTED',
};
```

## 2. Đang phát triển — hiện nút khoá, ghi "Đang phát triển"

| # | Tính năng | Màn hình | Chữ trên nút |
|---|---|---|---|
| 2.1 | Đăng nhập bằng Facebook | Đăng nhập | "Tiếp tục với Facebook (Đang phát triển)" |
| 2.2 | Đăng nhập bằng số điện thoại | Đăng nhập | "Tiếp tục với số điện thoại (Đang phát triển)" |
| 2.3 | Thêm, đổi số điện thoại | Hồ sơ cá nhân | "Thêm số điện thoại (Đang phát triển)" |
| 2.4 | Thông báo đẩy khi app đóng | Cài đặt thông báo | "Thông báo khi đóng ứng dụng (Đang phát triển)" |

### 2.1. Đăng nhập bằng Facebook

- Không tải SDK Facebook, không mở cửa sổ đăng nhập Facebook.
- Hợp đồng API đã có sẵn ở USER-001 `API_Spec.md` §2.1 và dự kiến không đổi khi mở. FE có thể viết trước phần gọi API, để sau công tắc cấu hình.
- App bản cũ vẫn gọi với `provider = "FACEBOOK"` → `503 AUTH_006`. Hiện `error.message` của response, **không** tự thử lại, và gợi ý đăng nhập bằng Google.
- **Khi mở Facebook sau này:** mỗi cách đăng nhập là một tài khoản riêng. Người đã đăng ký bằng Google mà bấm Facebook sẽ vào tài khoản mới, không thấy đội và kèo cũ. FE nên nhắc "Hãy dùng đúng cách bạn đã đăng ký".

### 2.2. Đăng nhập bằng số điện thoại

- Không hiện ô nhập số điện thoại và ô nhập mã OTP; chỉ hiện nút khoá.
- App bản cũ vẫn gọi `send-otp`, `verify-otp` → `503 AUTH_008` (USER-001 `API_Spec.md` §2.2, §2.3). Hiện `error.message` và gợi ý đăng nhập bằng Google.

### 2.3. Thêm, đổi số điện thoại

- Chưa có API. `phoneNumber = null` trong hồ sơ → hiện nút khoá ở vị trí số điện thoại.
- Ảnh hưởng tới tìm người bằng số điện thoại (4.4) và huy hiệu xác minh (4.5).

### 2.4. Thông báo đẩy khi app đóng

- Thông báo trong app vẫn chạy bình thường khi app đang mở (NOTIFICATION-001 `API_Spec.md`).
- App đóng thì không nhận được gì. FE không xin quyền gửi thông báo của điện thoại hay trình duyệt ở giai đoạn này.
- Mở lại app: tải lại danh sách thông báo và số chưa đọc.

## 3. Chưa hỗ trợ — hiện nút khoá, ghi "Chưa hỗ trợ"

Các tính năng này chưa có API.

| # | Tính năng | Màn hình | Chữ trên nút | Câu giải thích kèm theo |
|---|---|---|---|---|
| 3.1 | Liên kết thêm cách đăng nhập vào một tài khoản | Hồ sơ cá nhân | "Liên kết Google / Facebook (Chưa hỗ trợ)" | "Mỗi cách đăng nhập hiện là một tài khoản riêng" |
| 3.2 | Khôi phục tài khoản đã xoá | Đăng nhập, sau khi nhận `403 AUTH_003` | "Khôi phục tài khoản (Chưa hỗ trợ)" | Trước khi xoá tài khoản: "Bạn sẽ không tự khôi phục được" |
| 3.3 | Huỷ lời mời vào đội đã gửi | Tìm người để mời, dòng có nhãn "Đã được mời" | "Huỷ lời mời (Chưa hỗ trợ)" | — |
| 3.4 | Khôi phục đội đã giải tán | Chi tiết đội đã giải tán | "Khôi phục đội (Chưa hỗ trợ)" | Trước khi giải tán: "Không thể hoàn tác" |
| 3.5 | Đội phó | Quản lý thành viên | "Đặt làm đội phó (Chưa hỗ trợ)" | — |
| 3.6 | Đặt sân qua app | Chi tiết địa điểm | "Đặt sân (Chưa hỗ trợ)" | "Vui lòng liên hệ trực tiếp với sân" |
| 3.7 | Thanh toán, giữ tiền cọc trong app | Chi tiết kèo, thương lượng | "Thanh toán (Chưa hỗ trợ)" | "ArenaFlow chỉ ghi lại thoả thuận, hai đội tự thanh toán" |
| 3.8 | Xoá thông báo | Danh sách thông báo | "Xoá (Chưa hỗ trợ)" | "Thông báo tự xoá sau 30 ngày" |
| 3.9 | Tắt từng loại thông báo | Cài đặt thông báo | "Tuỳ chỉnh loại thông báo (Chưa hỗ trợ)" | — |
| 3.10 | Tìm kiếm trong tin nhắn | Trò chuyện | "Tìm tin nhắn (Chưa hỗ trợ)" | — |
| 3.11 | Xuất tin nhắn | Trò chuyện | "Xuất tin nhắn (Chưa hỗ trợ)" | — |
| 3.12 | Sửa, xoá đánh giá đã gửi | Đánh giá đã gửi | "Sửa đánh giá (Chưa hỗ trợ)" | Trước khi gửi: "Không sửa được sau khi gửi" |
| 3.13 | Sửa, xoá report đã gửi | Report đã gửi | "Rút report (Chưa hỗ trợ)" | Trước khi gửi: "Không sửa được sau khi gửi" |
| 3.14 | Môn khác ngoài bóng đá | Chọn bộ môn | "Môn khác (Chưa hỗ trợ)" | — |

3.14: danh sách môn dùng được luôn lấy từ `GET /api/v1/sports`; FE chỉ thêm một dòng "Môn khác" bị khoá ở cuối, không tự liệt kê tên môn.

## 4. Dùng được nhưng có giới hạn

| # | Tính năng | Giới hạn hiện tại | FE nên làm gì |
|---|---|---|---|
| 4.1 | Đăng nhập bằng Google | BE đã hỗ trợ, nhưng server dev dùng chung **chưa cập nhật** bản này | Viết theo USER-001 `API_Spec.md` §2.1 và hiện nút bình thường. Chờ mục mới trong `CHANGELOG.md` rồi mới thử trên server dev |
| 4.2 | Chọn tỉnh/thành, phường/xã | Mới có dữ liệu mẫu: **5 tỉnh/thành** (Cần Thơ, Đà Nẵng, Hà Nội, Hải Phòng, TP. Hồ Chí Minh) và **50 phường/xã** | Dưới ô chọn, hiện "Danh sách khu vực đang được bổ sung". Không tự chép danh sách vào app; luôn lấy từ USER-003 `API_Spec.md` §2.1, §2.2 |
| 4.3 | Thêm địa điểm sân | Bắt buộc chọn phường/xã, nên sân ở khu vực chưa có dữ liệu **chưa thêm được** | Hiện "Khu vực của bạn chưa được hỗ trợ, vui lòng quay lại sau". Không hướng dẫn chọn tạm phường khác, vì sân sẽ bị ghi sai khu vực |
| 4.4 | Tìm người để mời bằng số điện thoại | Người đăng ký bằng Google không có số điện thoại, nên tìm theo số **không ra** những người này | Gợi ý trong ô tìm: "Nhập tên người chơi". Tìm theo số không có kết quả → hiện "Không tìm thấy. Hãy thử tìm theo tên" |
| 4.5 | Huy hiệu xác minh của đội và cá nhân | Một điều kiện là tài khoản có số điện thoại, mà hiện chưa có cách thêm số → tài khoản đăng ký bằng Google **chưa đạt được** | `verification.isVerified = false` → ở hồ sơ của **chính mình / đội mình** hiện huy hiệu mờ, ghi "Huy hiệu xác minh (Đang phát triển)". Ở hồ sơ người khác, đội khác: không ghi "Chưa xác minh", vì dễ hiểu nhầm là không đáng tin |

## 5. Lưu ý kỹ thuật cho app chạy trên trình duyệt

Phần này không hiển thị cho người dùng.

- **Gọi API từ tên miền khác:** BE chưa cho phép, trình duyệt sẽ chặn request. Khi dev, FE gọi qua proxy của dev server. Trước khi phát hành, FE gửi BE danh sách địa chỉ cần cho phép (vd `http://localhost:5173`, `https://app.example.com`).
- **Kênh realtime `/ws`:** mặc định cũng chỉ nhận kết nối cùng tên miền; dùng chung danh sách địa chỉ ở trên.

## 6. Mã lỗi liên quan

Các mã dưới đây đã có, không thêm mới. Dùng làm lớp dự phòng khi app chưa khoá đúng tính năng.

| Mã | HTTP | Khi nào | FE nên làm gì |
|---|---|---|---|
| `AUTH_006` | 503 | Cách đăng nhập chưa mở, hoặc Google/Facebook không phản hồi | Facebook → hiện `error.message`, gợi ý dùng Google. Google → hiện `error.message`, cho thử lại |
| `AUTH_008` | 503 | Đăng nhập bằng số điện thoại đang tắt | Hiện `error.message`, gợi ý dùng Google; khoá nút theo §2 |

FE xử lý theo `error.code`, chỉ dùng `error.message` để hiển thị (SYSTEM-003 `API_Spec.md` §1.4).

## 7. Danh sách [cần xác nhận]

| # | Nội dung | Ai trả lời |
|---|---|---|
| 1 | `[cần xác nhận]` Danh sách địa chỉ FE cần BE cho phép (§5) | FE |
| 2 | `[cần xác nhận]` Ngày mở đăng nhập Facebook. Chưa có ngày thì FE **không** ghi thời gian dự kiến trên app | BE |
