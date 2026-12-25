# Business Rules — Ảnh đại diện người dùng và đội (USER-004)

> Mã tiếp nối USER-003. BR-U18..BR-U22 áp cho cả ảnh cá nhân lẫn ảnh đội.

## 1. Validation Rules

| Rule ID | Mô tả | Khi nào áp dụng |
|---|---|---|
| BR-U18 | Chỉ nhận ảnh JPEG, PNG, WebP; tối đa **2 MB** mỗi ảnh. Hệ thống kiểm cả loại và dung lượng của file **đã tải lên**, không chỉ dựa vào khai báo của người gửi. Hệ thống giữ nguyên ảnh, không tự thu nhỏ hay chỉnh sửa | Khi đặt / thay ảnh |
| BR-U19 | Mỗi người bắt đầu tải ảnh đại diện tối đa **20 lần trong 10 phút gần nhất**, tính chung ảnh cá nhân và ảnh mọi đội; đếm riêng với ảnh sân (BR-V14). Lần bị từ chối vì vượt giới hạn hoặc vì sai loại file không tính; lần lỗi khác có tính. Lưu ảnh đã tải lên và xoá ảnh không giới hạn | Khi bắt đầu tải ảnh |
| BR-U20 | Ảnh đại diện chỉ có thể là ảnh tải lên qua ứng dụng; không nhận đường dẫn ảnh từ nơi khác | Khi tạo / sửa hồ sơ, đội |
| BR-U21 | Chỉ người đã bắt đầu tải ảnh mới lưu được ảnh đó, và chỉ cho đúng hồ sơ hoặc đội đã chọn lúc bắt đầu. Hạn lưu như ảnh sân | Khi lưu ảnh |
| BR-U22 | Mỗi người, mỗi đội có tối đa **một** ảnh đại diện. Ảnh bị thay hoặc bị xoá ngừng hiển thị ngay trong ứng dụng; file được dọn sau | Khi thay / xoá ảnh |
| BR-T22 | Chỉ đội trưởng đang hoạt động, của đội đang hoạt động, được đặt, thay, xoá ảnh đội; kiểm cả lúc bắt đầu tải lẫn lúc lưu | UC-T09, UC-T10 |
| BR-T23 | Đội mới tạo chưa có ảnh đại diện | Khi tạo đội |

## 2. State Transitions

Không có trạng thái riêng: có ảnh ⇄ không có ảnh.

## 3. Calculation Rules

Không có.

## 4. Constraints

| Constraint ID | Mô tả |
|---|---|
| BC-U06 | Người dùng xoá tài khoản: ảnh đại diện được giữ cùng hồ sơ; hiển thị theo BC-U02 |
| BC-T07 | Đội bị khoá hoặc giải tán: ảnh đại diện giữ nguyên và vẫn hiển thị, không đổi được |

## 5. Authorization Rules

| Actor | Có thể | Không thể |
|---|---|---|
| User | Đặt, thay, xoá ảnh của chính mình | Đổi ảnh của người khác |
| Team Captain | Đặt, thay, xoá ảnh của đội mình đang hoạt động | Đổi ảnh đội khác; đổi ảnh khi đội bị khoá / đã giải tán |
| Admin | Như User với ảnh của chính mình | Đổi hoặc gỡ ảnh của người khác, của đội mình không làm đội trưởng |
