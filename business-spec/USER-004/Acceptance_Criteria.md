# Acceptance Criteria — Ảnh đại diện người dùng và đội (USER-004)

## 1. Definition of Done (DoD)

- [ ] UC-U06, UC-U07, UC-T09, UC-T10 và các use case sửa trong `Use_Cases.md` được implement
- [ ] BR-U18..BR-U22, BR-T22, BR-T23, BC-U06, BC-T07 được tuân thủ
- [ ] Mọi nơi đang hiển thị ảnh đại diện hiển thị đúng ảnh mới
- [ ] Ảnh đã thay / đã xoá và ảnh tải dở được dọn; ảnh đang dùng không bao giờ bị dọn
- [ ] Unit + integration tests PASS; code review PASS

## 2. Functional Acceptance Criteria

| Mã | Given | When | Then |
|---|---|---|---|
| AC-U06-01 | User chưa có ảnh | Tải lên một ảnh PNG 500 KB rồi lưu | Hồ sơ và mọi nơi hiển thị User dùng ảnh mới |
| AC-U06-02 | User đang có ảnh A | Tải lên và lưu ảnh B | Chỉ hiển thị B; thông tin khác của hồ sơ không đổi |
| AC-U06-03 | File 2,1 MB | Bắt đầu tải | Báo "Ảnh vượt quá dung lượng cho phép"; ảnh hiện tại không đổi |
| AC-U06-04 | File không phải ảnh nhưng khai là PNG | Tải lên rồi lưu | Báo "Ảnh tải lên không hợp lệ"; ảnh hiện tại không đổi |
| AC-U06-05 | X đã tải lên một ảnh nhưng chưa lưu | Y lưu ảnh đó cho mình | Bị từ chối "Ảnh tải lên không hợp lệ" |
| AC-U06-06 | User đã bắt đầu tải đủ số lần của BR-U19 | Bắt đầu thêm một lần | Bị từ chối; vẫn lưu được ảnh đã tải lên trước đó và vẫn xoá được ảnh |
| AC-U06-07 | Dịch vụ lưu ảnh tạm ngưng sau khi đã tải lên | Lưu, rồi lưu lại khi dịch vụ hoạt động | Lần đầu báo tạm thời chưa đổi được; lần sau thành công, không phải tải lại |
| AC-U07-01 | User có ảnh | Xoá ảnh | Không còn ảnh; ứng dụng hiện ảnh mặc định |
| AC-U07-02 | User không có ảnh | Xoá ảnh | Thành công, không có gì thay đổi |
| AC-T09-01 | X là đội trưởng đội A đang hoạt động | Tải lên và lưu ảnh cho A | Mọi nơi hiển thị A dùng ảnh mới |
| AC-T09-02 | Y là thành viên thường, hoặc Admin không phải đội trưởng của A | Đặt / xoá ảnh của A | Bị từ chối; ảnh không đổi |
| AC-T09-03 | Đội A bị khoá hoặc đã giải tán | X đặt / xoá ảnh của A | Bị từ chối; ảnh cũ vẫn hiển thị |
| AC-T09-04 | X bắt đầu tải ảnh cho A, rồi chuyển quyền đội trưởng cho Y | X lưu ảnh | Bị từ chối; ảnh không đổi |
| AC-T09-05 | X là đội trưởng của A và B, bắt đầu tải ảnh cho A | X lưu ảnh đó cho B | Bị từ chối "Ảnh tải lên không hợp lệ" |
| AC-T01-01 | User tạo đội mới | Tạo xong | Đội chưa có ảnh; đội trưởng đặt được ảnh ngay sau đó |

## 3. Non-Functional Acceptance Criteria

- Hiệu năng: theo chuẩn số truy vấn của dự án — thiết kế kỹ thuật chứng minh.
- Bảo mật: không ai đặt được ảnh đại diện trỏ ra ngoài hệ thống.

## 4. Test Scenarios (đồng thời)

1. **Hai thiết bị cùng đổi ảnh:** ảnh lưu sau cùng được dùng, không lỗi dữ liệu.
2. **Lưu ảnh đội cùng lúc Admin khoá đội:** hoặc ảnh được lưu trước khi khoá, hoặc bị từ chối; không có kết quả khác.
3. **Đổi ảnh cùng lúc sửa hồ sơ / thông tin đội:** cả hai thay đổi đều được giữ.

## 5. Quyết định đã chốt

| Câu | Chủ đề | Kết quả |
|---|---|---|
| Q-01 | Dung lượng tối đa | 2 MB (user chốt 2026-12-25) |
| Q-02 | Xoá ảnh về mặc định | Có (user chốt 2026-12-25) |
| Q-03 | Ảnh khi tạo đội | Tạo đội trước, đặt ảnh sau (user chốt 2026-12-25) |
| Q-04 | Loại file | JPEG, PNG, WebP như ảnh sân (user chốt 2026-12-25) |
| Q-05 | Giới hạn số lần tải (BR-U19) | 20 lần / 10 phút mỗi người, đếm riêng với ảnh sân (user duyệt 2026-12-25) |
| Q-06 | Admin gỡ ảnh đại diện phản cảm của người khác | **Chưa làm** ở USER-004; tách thành chức năng riêng nếu cần (user duyệt 2026-12-25) |
