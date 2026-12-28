# API Specification — Ảnh đại diện người dùng và đội


| Mục | Giá trị |
|---|---|
| Mã chức năng | `USER-004` |
| Phạm vi tầng | Backend (Spring Boot REST API) |
| Repo | ArenaFlow-be |
| Quy ước áp dụng | `api-convention.md` (envelope, định dạng lỗi, kiểu dữ liệu) |
| Spec nghiệp vụ | `docs/agent/business-spec/USER-004/` (v1.0 — UC-U06, UC-U07, UC-T09, UC-T10; BR-U18..U22, BR-T22, BR-T23) |
| Phụ thuộc | [`USER-001/API_Spec.md`](../USER-001/API_Spec.md) v6.0 — hồ sơ, đội |
| Tác giả / Ngày / Phiên bản | solution-architect · 2026-12-25 · v1.0 (baseline) · hiện tại **v2.0** (solution-architect · 2026-12-28) — lịch sử thay đổi: `CHANGELOG.md` |

## 1. Tổng quan

Đặt, thay và xoá ảnh đại diện của chính mình và của đội mình làm đội trưởng. File đi thẳng từ ứng dụng lên kho ảnh, giống luồng thêm ảnh sân (`VENUE-001`).

### 1.1. Luồng đặt / thay ảnh

1. **Chuẩn bị:** cắt, nén ảnh còn tối đa 2 MB (nên ≤ 200 KB) và loại bỏ thông tin vị trí chụp trong file — hệ thống giữ nguyên file nhận được.
2. **Xin link:** gọi 2.1 (cá nhân) hoặc 2.4 (đội) → nhận `uploadUrl`, `headers`, `key`.
3. **Upload:** `PUT` nội dung file tới `uploadUrl`, gửi đúng mọi header trong `headers`, **không** gửi `Authorization`.

   | Kho ảnh trả | Nghĩa | FE nên làm gì |
   |---|---|---|
   | 200 | Đã upload | Sang bước 4 |
   | 412 | Link này đã nhận một file trước đó | Đang gửi lại **cùng file** → sang bước 4. Đã đổi sang **file khác** → làm lại từ bước 2, nếu không ảnh được lưu là file cũ |
   | 403 | Link hết hạn, hoặc sai header / dung lượng | Làm lại từ bước 2 |
   | Lỗi mạng, 5xx | Chưa rõ kết quả | `PUT` lại cùng file bằng link cũ khi còn hạn; nhận 412 thì sang bước 4 |

4. **Lưu:** gọi 2.2 hoặc 2.5 với `key` → nhận `avatarUrl` mới.

**Tạo đội kèm ảnh trên một màn hình:** tạo đội trước (USER-001 2.8), rồi làm bước 2–4 với `teamId` vừa nhận. Bước ảnh lỗi thì đội vẫn đã được tạo → cho đặt ảnh lại, **không** tạo đội lần nữa.

### 1.2. Quy ước chung

- Header `Authorization: Bearer <accessToken>` cho mọi endpoint. Envelope, `VALIDATION_ERROR`, `AUTH_001`, `SYS_*`, định dạng thời gian: USER-001 `API_Spec.md` §1.
- Bảng **Lỗi** xếp theo thứ tự kiểm tra: nhiều điều kiện cùng sai thì nhận mã ở dòng trên cùng.
- Mọi field `avatarUrl` ở các API khác không đổi tên và kiểu. Chưa có ảnh → `null`, ứng dụng hiện ảnh mặc định.
- **Không lưu `avatarUrl` lâu dài** và không ghép thêm tham số vào URL. Mỗi lần đổi ảnh là một URL mới.

## 2. Endpoints

| # | Method + Path | Dùng khi | Ai gọi được | Thành công |
|---|---|---|---|---|
| 2.1 | `POST /api/v1/profile/avatar-upload-signatures` | Chọn ảnh cá nhân | Đã đăng nhập | 200 |
| 2.2 | `PUT /api/v1/profile/avatar` | Upload ảnh cá nhân xong | Người đã xin link | 200 |
| 2.3 | `DELETE /api/v1/profile/avatar` | Xoá ảnh cá nhân | Đã đăng nhập | 204 |
| 2.4 | `POST /api/v1/teams/{teamId}/avatar-upload-signatures` | Chọn ảnh đội | Đội trưởng, đội `ACTIVE` | 200 |
| 2.5 | `PUT /api/v1/teams/{teamId}/avatar` | Upload ảnh đội xong | Đội trưởng đã xin link, đội `ACTIVE` | 200 |
| 2.6 | `DELETE /api/v1/teams/{teamId}/avatar` | Xoá ảnh đội | Đội trưởng, đội `ACTIVE` | 204 |

---

### 2.1. Xin link upload ảnh cá nhân — `POST /api/v1/profile/avatar-upload-signatures`

**Dùng khi:** người dùng chọn xong file ảnh (UC-U06 bước 1–2).
**Ai gọi được:** người đã đăng nhập, cho chính mình.

**Request body**

| Field | Kiểu | Bắt buộc | Ràng buộc | Ví dụ |
|---|---|---|---|---|
| `contentType` | string | Có | `image/jpeg` \| `image/png` \| `image/webp` (chữ thường) | `"image/webp"` |
| `fileSize` | integer | Có | > 0; byte; quá 2 097 152 → `IMAGE_003` | `148213` |

```json
{ "contentType": "image/webp", "fileSize": 148213 }
```

Không đổi ảnh hiện tại; gọi lại an toàn trong giới hạn bên dưới, mỗi lần nhận `key` mới.

**Giới hạn số lần gọi (BR-U19):** mỗi người tối đa **20 lần trong 10 phút gần nhất**, tính chung 2.1 và 2.4 của mọi đội, kể cả Admin; đếm riêng với ảnh sân. Mọi lần gọi đều tính, trừ lần bị `401`, `400 VALIDATION_ERROR` và `429`.

**Response 200** — UploadLink (§3.1)

```json
{
  "data": {
    "uploadUrl": "https://<account-id>.r2.cloudflarestorage.com/arenaflow-dev/avatars/users/01935e10-2b7c-7a44-9e15-6c3d8f2b1a90/1798165200-q8Zr0vKd3XyWm5TnBf7LhA-Jc4Np2Qs9Rt6Uv1Wx3Yz5a.webp?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=600&X-Amz-Signature=…",
    "headers": { "Content-Type": "image/webp", "If-None-Match": "*" },
    "key": "avatars/users/01935e10-2b7c-7a44-9e15-6c3d8f2b1a90/1798165200-q8Zr0vKd3XyWm5TnBf7LhA-Jc4Np2Qs9Rt6Uv1Wx3Yz5a.webp",
    "expiresAt": "2026-12-25T09:10:00"
  }
}
```

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | Thiếu field / sai kiểu; `contentType` ngoài danh sách; `fileSize` ≤ 0 | Lỗi ở `contentType` → báo "Chỉ nhận ảnh JPEG, PNG, WebP"; còn lại là lỗi ghép dữ liệu ở FE |
| 429 | `IMAGE_004` | Quá giới hạn số lần gọi. Header `Retry-After` = số giây đến khi gọi lại được | Hiện `message`; tạm khoá nút đổi ảnh trong `Retry-After` giây; không đọc được header này (trình duyệt có thể chặn khi khác tên miền) → khoá 600 giây |
| 503 | `IMAGE_002` | Dịch vụ lưu ảnh chưa sẵn sàng | Báo tạm thời chưa đổi được ảnh, cho thử lại sau |
| 400 | `IMAGE_003` | `fileSize` quá 2 MB | Nén ảnh nhỏ hơn; nên tự kiểm trước khi gọi |
| 404 | `USER_001` | Tài khoản của người gọi đã bị xoá | Đăng xuất |

---

### 2.2. Lưu ảnh cá nhân — `PUT /api/v1/profile/avatar`

**Dùng khi:** ngay sau khi upload xong (UC-U06 bước 4). Ảnh cũ bị thay.
**Ai gọi được:** chính người đã gọi 2.1 để nhận `key`, trong vòng 6 giờ.

**Request body**

| Field | Kiểu | Bắt buộc | Ràng buộc | Ví dụ |
|---|---|---|---|---|
| `key` | string | Có | Không rỗng, ≤ 255; giữ nguyên `key` nhận từ 2.1 | `"avatars/users/01935e10-…/1798165200-q8Zr…-Jc4N….webp"` |

```json
{ "key": "avatars/users/01935e10-2b7c-7a44-9e15-6c3d8f2b1a90/1798165200-q8Zr0vKd3XyWm5TnBf7LhA-Jc4Np2Qs9Rt6Uv1Wx3Yz5a.webp" }
```

**Response 200** — Avatar (§3.2)

```json
{
  "data": {
    "avatarUrl": "https://images.example.com/avatars/users/01935e10-2b7c-7a44-9e15-6c3d8f2b1a90/1798165200-q8Zr0vKd3XyWm5TnBf7LhA-Jc4Np2Qs9Rt6Uv1Wx3Yz5a.webp"
  }
}
```

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | Thiếu `key` / sai kiểu / quá dài | Lỗi ghép dữ liệu ở FE |
| 503 | `IMAGE_002` | Dịch vụ lưu ảnh chưa sẵn sàng, hoặc chưa kiểm tra được file lúc này | Gọi lại 2.2 với cùng `key` sau vài giây, không upload lại |
| 400 | `IMAGE_001` | `key` không phải của người gọi hoặc không phải ảnh cá nhân; quá 6 giờ; chưa upload file; nội dung không đúng loại đã khai | Làm lại từ 2.1; lặp lại với cùng file → báo chọn ảnh khác |
| 400 | `IMAGE_003` | File đã upload quá 2 MB | Nén nhỏ hơn rồi làm lại từ 2.1 |
| 404 | `USER_001` | Tài khoản của người gọi đã bị xoá | Đăng xuất |

**Gửi lại khi lỗi mạng / timeout:** an toàn, cùng `key` cho cùng kết quả. Nên đặt thời gian chờ khoảng 15 giây.

---

### 2.3. Xoá ảnh cá nhân — `DELETE /api/v1/profile/avatar`

**Dùng khi:** người dùng xác nhận xoá ảnh (UC-U07).
**Ai gọi được:** người đã đăng nhập, cho chính mình.

**Request:** không có body. **Response 204**, kể cả khi đang không có ảnh → hiện ảnh mặc định.

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 404 | `USER_001` | Tài khoản của người gọi đã bị xoá | Đăng xuất |

---

### 2.4. Xin link upload ảnh đội — `POST /api/v1/teams/{teamId}/avatar-upload-signatures`

**Dùng khi:** đội trưởng chọn xong file ảnh đội (UC-T09).
**Ai gọi được:** đội trưởng của đội đang `ACTIVE`. Admin → `403 AUTH_013` (USER-005).

**Path params:** `teamId` (UUID, bắt buộc).

Request, response, giới hạn số lần gọi: như 2.1; `key` bắt đầu bằng `avatars/teams/{teamId}/`.

```json
{ "contentType": "image/png", "fileSize": 96120 }
```

```json
{
  "data": {
    "uploadUrl": "https://<account-id>.r2.cloudflarestorage.com/arenaflow-dev/avatars/teams/0193a1c0-1111-7abc-9def-0123456789ab/1798165200-Lm3Pq7Rs1Tu5Vw9Xy2Za4B-Cd6Ef8Gh0Ij2Kl4Mn6Op8Q.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Expires=600&X-Amz-Signature=…",
    "headers": { "Content-Type": "image/png", "If-None-Match": "*" },
    "key": "avatars/teams/0193a1c0-1111-7abc-9def-0123456789ab/1798165200-Lm3Pq7Rs1Tu5Vw9Xy2Za4B-Cd6Ef8Gh0Ij2Kl4Mn6Op8Q.png",
    "expiresAt": "2026-12-25T09:10:00"
  }
}
```

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | `teamId` không phải UUID; còn lại như 2.1 | Như 2.1 |
| 429 | `IMAGE_004` | Như 2.1 | Như 2.1, kể cả khi không đọc được `Retry-After` (khoá 600 giây) |
| 503 | `IMAGE_002` | Như 2.1 | Như 2.1 |
| 400 | `IMAGE_003` | Như 2.1 | Như 2.1 |
| 404 | `TEAM_001` | Đội không tồn tại | Báo, quay về danh sách đội |
| 422 | `TEAM_016` | Đội đã giải tán | Ẩn nút đổi ảnh, tải lại chi tiết đội |
| 422 | `TEAM_015` | Đội đang bị tạm ngưng | Ẩn nút đổi ảnh, tải lại chi tiết đội |
| 403 | `TEAM_002` | Người gọi không phải đội trưởng | Ẩn nút đổi ảnh, tải lại chi tiết đội |

---

### 2.5. Lưu ảnh đội — `PUT /api/v1/teams/{teamId}/avatar`

**Dùng khi:** ngay sau khi upload xong (UC-T09). Ảnh cũ bị thay.
**Ai gọi được:** người đã gọi 2.4 cho đúng đội này trong vòng 6 giờ, và **hiện vẫn** là đội trưởng.

**Path params:** `teamId` (UUID, bắt buộc). Request, response, cách gửi lại: như 2.2.

```json
{ "key": "avatars/teams/0193a1c0-1111-7abc-9def-0123456789ab/1798165200-Lm3Pq7Rs1Tu5Vw9Xy2Za4B-Cd6Ef8Gh0Ij2Kl4Mn6Op8Q.png" }
```

```json
{
  "data": {
    "avatarUrl": "https://images.example.com/avatars/teams/0193a1c0-1111-7abc-9def-0123456789ab/1798165200-Lm3Pq7Rs1Tu5Vw9Xy2Za4B-Cd6Ef8Gh0Ij2Kl4Mn6Op8Q.png"
  }
}
```

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | `teamId` không phải UUID; thiếu `key` / sai kiểu / quá dài | Lỗi ghép dữ liệu ở FE |
| 503 | `IMAGE_002` | Như 2.2 | Gọi lại 2.5 với cùng `key` sau vài giây |
| 400 | `IMAGE_001` | Như 2.2, hoặc `key` thuộc đội khác | Làm lại từ 2.4 |
| 400 | `IMAGE_003` | File đã upload quá 2 MB | Nén nhỏ hơn rồi làm lại từ 2.4 |
| 404 | `TEAM_001` | Đội không tồn tại | Báo, quay về danh sách đội |
| 422 | `TEAM_016`, `TEAM_015` | Đội vừa giải tán / vừa bị tạm ngưng | Báo, tải lại chi tiết đội |
| 403 | `TEAM_002` | Người gọi không còn là đội trưởng | Báo, tải lại chi tiết đội |
| 409 | `TEAM_014` | Đội đang được sửa đồng thời | Gọi lại 2.5 với cùng `key` |

---

### 2.6. Xoá ảnh đội — `DELETE /api/v1/teams/{teamId}/avatar`

**Dùng khi:** đội trưởng xác nhận xoá ảnh đội (UC-T10).
**Ai gọi được:** đội trưởng của đội đang `ACTIVE`.

**Path params:** `teamId` (UUID, bắt buộc). Không có body. **Response 204**, kể cả khi đội đang không có ảnh.

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | `teamId` không phải UUID | Lỗi ghép dữ liệu ở FE |
| 404 | `TEAM_001` | Đội không tồn tại | Báo, quay về danh sách đội |
| 422 | `TEAM_016`, `TEAM_015` | Đội đã giải tán / đang bị tạm ngưng | Báo, tải lại chi tiết đội |
| 403 | `TEAM_002` | Người gọi không phải đội trưởng | Báo, tải lại chi tiết đội |
| 409 | `TEAM_014` | Đội đang được sửa đồng thời | Gọi lại |

## 3. Kiểu dữ liệu

### 3.1. UploadLink

| Field | Kiểu | Null? | Mô tả |
|---|---|---|---|
| `uploadUrl` | string | Không | Địa chỉ `PUT` file; ai có link đều dùng được trong thời hạn → không log, không chia sẻ |
| `headers` | object | Không | Header phải gửi nguyên văn khi `PUT` |
| `key` | string | Không | Gửi lại ở bước lưu; FE không phân tích hay sửa |
| `expiresAt` | string (datetime) | Không | Hạn chót bắt đầu upload (10 phút), giờ Việt Nam |

### 3.2. Avatar

| Field | Kiểu | Null? | Mô tả |
|---|---|---|---|
| `avatarUrl` | string | Có | URL ảnh vừa lưu; `null` khi server chưa cấu hình địa chỉ xem ảnh |

### 3.3. Hành động theo trạng thái đội

| Trạng thái đội | Đội trưởng | Thành viên, Admin, người khác |
|---|---|---|
| `ACTIVE` | Đặt, thay, xoá ảnh | Chỉ xem |
| `INACTIVE` | Chỉ xem | Chỉ xem |
| `DISBANDED` | Chỉ xem | Chỉ xem |

## 4. Mã lỗi mới

| Mã | HTTP | Thông báo (vi) | Thông báo (en) |
|---|---|---|---|
| `IMAGE_001` | 400 | Ảnh tải lên không hợp lệ | Invalid uploaded photo |
| `IMAGE_002` | 503 | Dịch vụ lưu ảnh tạm thời không khả dụng | The photo storage service is temporarily unavailable |
| `IMAGE_003` | 400 | Ảnh vượt quá dung lượng cho phép | Photo exceeds the allowed file size |
| `IMAGE_004` | 429 | Bạn đổi ảnh quá nhanh, vui lòng thử lại sau | You are changing photos too fast, please try again later |

`TEAM_*`, `USER_001`: USER-001 `API_Spec.md`. Ảnh sân vẫn dùng `VENUE_005`, `VENUE_012`, `VENUE_019`, `VENUE_020`.

## 5. Danh sách [cần xác nhận]

Không còn.
