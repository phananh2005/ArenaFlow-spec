# Use Cases — Ảnh đại diện người dùng và đội (USER-004)

> Quy tắc được trích bằng mã — chi tiết trong `Business_Rules.md`.

## UC-U06: Đặt / thay ảnh đại diện cá nhân

**Actor:** User

**Preconditions:** User đã đăng nhập.

**Main Flow:**
1. User chọn "Đổi ảnh đại diện" và chọn một file ảnh.
2. Hệ thống kiểm loại và dung lượng của file (BR-U18), rồi cho phép tải lên.
3. Ứng dụng tải ảnh lên.
4. Hệ thống kiểm file đã tải lên (BR-U18, BR-U21) và lưu làm ảnh đại diện.
5. Hệ thống hiển thị ảnh mới.

**Postconditions:**
- User có đúng một ảnh đại diện là ảnh vừa tải lên; ảnh cũ (nếu có) không còn hiển thị (BR-U22).
- Các thông tin khác của hồ sơ không đổi.

**Exception Flows:**

**2a. File không phải loại ảnh được nhận** (kiểm trước 2b, không tính vào giới hạn):
- 2a1. Hệ thống báo chỉ nhận ảnh JPEG, PNG, WebP. Quay về bước 1.

**2b. User đã bắt đầu tải ảnh đại diện quá số lần cho phép** (BR-U19):
- 2b1. Hệ thống báo "Bạn đổi ảnh quá nhanh, vui lòng thử lại sau". Quay về bước 1 khi hết thời gian chờ.

**2c. File quá 2 MB** (có tính vào giới hạn):
- 2c1. Hệ thống báo "Ảnh vượt quá dung lượng cho phép". Quay về bước 1.

**3a. Tải lên thất bại hoặc User bỏ dở:**
- 3a1. Ảnh đại diện hiện tại không đổi. User làm lại từ bước 1.

**4a. File đã tải lên không hợp lệ** (chưa tải lên, nội dung không đúng loại đã khai, không phải do chính User bắt đầu, hoặc đã quá hạn lưu):
- 4a1. Hệ thống báo "Ảnh tải lên không hợp lệ", giữ ảnh hiện tại. Quay về bước 1.

**2d / 4b. Dịch vụ lưu ảnh tạm thời không sẵn sàng:**
- Hệ thống báo tạm thời chưa đổi được ảnh, giữ ảnh hiện tại. Nếu ảnh đã tải lên xong, User thử lưu lại mà không phải tải lại.

---

## UC-U07: Xoá ảnh đại diện cá nhân

**Actor:** User

**Preconditions:** User đã đăng nhập.

**Main Flow:**
1. User chọn "Xoá ảnh đại diện" và xác nhận.
2. Hệ thống bỏ ảnh đại diện của User.
3. Ứng dụng hiển thị ảnh mặc định.

**Postconditions:** User không có ảnh đại diện (BR-U22).

**Exception Flows:**

**2a. User đang không có ảnh đại diện:** coi như thành công, không có gì thay đổi.

---

## UC-T09: Đặt / thay ảnh đại diện đội

**Actor:** Đội trưởng

**Preconditions:** Người thực hiện là đội trưởng đang hoạt động của đội; đội đang hoạt động (BR-T22).

**Main Flow, Postconditions, Exception Flows:** như UC-U06, áp cho ảnh đại diện của đội. Bổ sung:

**1a. Đội không tồn tại:** hệ thống báo "Không tìm thấy đội". Use case kết thúc.

**1b. Đội đã giải tán hoặc đang bị Admin khoá:** hệ thống từ chối như khi sửa thông tin đội. Use case kết thúc.

**1c. Người thực hiện không phải đội trưởng:** hệ thống từ chối như khi sửa thông tin đội. Use case kết thúc.

**4c. Trong lúc tải ảnh, đội bị khoá / giải tán hoặc người thực hiện không còn là đội trưởng:**
- 4c1. Hệ thống kiểm lại điều kiện lúc lưu, từ chối theo 1b hoặc 1c; ảnh đội không đổi.

---

## UC-T10: Xoá ảnh đại diện đội

**Actor:** Đội trưởng

**Preconditions:** như UC-T09.

**Main Flow, Postconditions, Exception Flows:** như UC-U07, áp cho ảnh đại diện của đội; thêm 1a, 1b, 1c của UC-T09.

---

## Sửa use case đã có trong SYSTEM-001

| Use case | Thay đổi |
|---|---|
| UC-U02 Quản lý hồ sơ cá nhân | Bước 3 không gồm ảnh; đổi ảnh theo UC-U06, UC-U07 |
| UC-T01 Tạo đội | Bước 2 không gồm ảnh (BR-T23). Tạo đội xong, đội trưởng đặt ảnh theo UC-T09; ứng dụng có thể gộp hai việc trên một màn hình. Đặt ảnh thất bại thì đội vẫn được tạo |
| Sửa thông tin đội | Không gồm ảnh; đổi ảnh theo UC-T09, UC-T10 |
