# API Specification — Đăng nhập Admin bằng mật khẩu và tách biệt màn quản trị


| Mục | Giá trị |
|---|---|
| Mã chức năng | `USER-005` |
| Phạm vi tầng | Backend (Spring Boot REST API). Frontend: ngoài phạm vi repo này |
| Repo | ArenaFlow-be |
| Quy ước áp dụng | `api-convention.md` (envelope, định dạng lỗi, kiểu dữ liệu); quy ước chung và lỗi chung ở USER-001 `API_Spec.md` §1.1, §1.2 |
| Spec nghiệp vụ | `docs/agent/business-spec/USER-005/` — UC-U08..UC-U10, BR-U23..BR-U31 |
| Tác giả / Ngày / Phiên bản | solution-architect · 2026-12-28 · v1.0 (baseline) |

## 1. Tổng quan

Admin đăng nhập ở **màn hình riêng** bằng tên đăng nhập và mật khẩu, và chỉ dùng trang quản trị. Người dùng thường vẫn đăng nhập bằng Google (USER-001 `API_Spec.md` §2.1) và chỉ dùng màn người chơi.

### 1.1. Tách hai khu vực màn hình

| | Người dùng thường | Quản trị viên |
|---|---|---|
| Màn đăng nhập | Nút Google. **Không** có ô mật khẩu, không có link sang màn Admin | Địa chỉ riêng (vd `/admin/login`): tên đăng nhập + mật khẩu. Không có nút Google |
| `role` | `USER` | `ADMIN` |
| Màn hình được mở | Mọi màn người chơi | Chỉ trang quản trị (vd dưới `/admin`) |
| Mở nhầm màn của bên kia | `/admin/…` → chuyển về màn đăng nhập Admin | Màn người chơi → chuyển về trang quản trị |
| API gọi được | Mọi API trừ `/api/v1/admin/*` (`403 AUTH_004`) | `/api/v1/admin/*` và các API ở §3; còn lại `403 AUTH_013` |

- Admin gọi sai URL hoặc sai method ở ngoài `/api/v1/admin/` cũng nhận `403 AUTH_013`, không phải `404` / `405`. Gặp mã này khi đang làm trang quản trị → kiểm lại đường dẫn trước.
- Kiểm `role` ở lớp điều hướng, không chỉ ẩn nút. BE cũng chặn, nên quên kiểm thì người dùng gặp lỗi chứ không lộ dữ liệu.
- Lưu token của hai khu vực ở hai khoá riêng (vd `user.*`, `admin.*`) để đăng nhập bên này không ghi đè bên kia trên cùng trình duyệt.
- Không có đăng ký Admin, quên mật khẩu, xoá tài khoản Admin: không hiện các nút này. Admin quên mật khẩu thì liên hệ người vận hành.
- Token dùng như mọi cách đăng nhập khác, gồm cả làm mới token (USER-001 `API_Spec.md` §2.4). Hết phiên → về màn đăng nhập của đúng khu vực.

## 2. Endpoints

| # | Method + Path | Dùng khi | Ai gọi được |
|---|---|---|---|
| 2.1 | `POST /api/v1/auth/admin-login` | Admin bấm "Đăng nhập" ở màn Admin | Không cần đăng nhập |
| 2.2 | `POST /api/v1/admin/password/change` | Admin đổi mật khẩu trong trang quản trị | Admin |
| 2.3 | `GET /api/v1/admin/teams/{teamId}` | Admin mở chi tiết một đội | Admin |

### 2.1. Đăng nhập Admin — `POST /api/v1/auth/admin-login`

**Dùng khi:** Admin nhập tên đăng nhập, mật khẩu và bấm "Đăng nhập".
**Ai gọi được:** mọi người. Header `Authorization` bị bỏ qua, gửi kèm token cũ không gây lỗi.

**Request body**

| Field | Kiểu | Bắt buộc | Ràng buộc | Ví dụ |
|---|---|---|---|---|
| `username` | string | Có | ≤ 50 ký tự. Không phân biệt hoa thường; khoảng trắng đầu, cuối bị bỏ | `"admin"` |
| `password` | string | Có | ≤ 64 ký tự. Gửi nguyên văn, **không** cắt khoảng trắng | `"<mật khẩu>"` |

```json
{ "username": "admin", "password": "<mật khẩu>" }
```

**Response 200** — cùng kiểu `AuthResponse` với USER-001 `API_Spec.md` §2.1; `role` luôn là `"ADMIN"`, `isNewUser` luôn là `false`

```json
{
  "data": {
    "userId": "0193a1b2-c3d4-7e5f-8a6b-1c2d3e4f5a01",
    "role": "ADMIN",
    "isNewUser": false,
    "accessToken": "<access token>",
    "refreshToken": "<refresh token>",
    "tokenType": "Bearer",
    "expiresIn": 3600
  }
}
```

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 400 | `VALIDATION_ERROR` | Bỏ trống hoặc quá dài | Hiện lỗi ở ô tương ứng |
| 429 | `AUTH_007` | Quá 10 lần thử trong 15 phút từ cùng một mạng, tính cả lần đúng | Khoá nút, đếm ngược theo header `Retry-After` (giây) |
| 401 | `AUTH_009` | Sai tên đăng nhập, sai mật khẩu, hoặc tài khoản không dùng được | Hiện `error.message`, xoá ô mật khẩu. **Không** đoán ô nào sai, **không** tự gọi làm mới token |

### 2.2. Đổi mật khẩu — `POST /api/v1/admin/password/change`

**Dùng khi:** Admin nhập mật khẩu hiện tại và mật khẩu mới. Ô "Nhập lại mật khẩu mới" do FE kiểm, không gửi lên.
**Ai gọi được:** Admin.

**Request body**

| Field | Kiểu | Bắt buộc | Ràng buộc | Ví dụ |
|---|---|---|---|---|
| `currentPassword` | string | Có | ≤ 64 ký tự | `"<mật khẩu cũ>"` |
| `newPassword` | string | Có | 12–64 ký tự; chỉ gồm chữ cái không dấu, chữ số, ký hiệu và khoảng trắng thường; không được toàn khoảng trắng | `"<mật khẩu mới>"` |

```json
{ "currentPassword": "<mật khẩu cũ>", "newPassword": "<mật khẩu mới>" }
```

**Response 204:** không body.

- Token đang dùng vẫn dùng tiếp; các thiết bị khác **không** bị đăng xuất. Không hiện câu "đã đăng xuất khỏi thiết bị khác".
- **Mất mạng giữa chừng:** không tự gửi lại. Mật khẩu có thể đã đổi, gửi lại sẽ nhận `AUTH_010`. Báo Admin đăng nhập lại, thử mật khẩu mới trước.

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 401 | `AUTH_001` | Chưa đăng nhập hoặc token hết hạn | Làm mới token rồi gọi lại |
| 403 | `AUTH_004` | Không phải Admin | Chuyển về màn đăng nhập Admin |
| 400 | `VALIDATION_ERROR` | Bỏ trống, hoặc `newPassword` sai ràng buộc | Hiện lỗi ở ô tương ứng |
| 429 | `AUTH_011` | Quá 10 lần trong 15 phút, tính cả lần đúng | Khoá nút, đếm ngược theo `Retry-After` |
| 422 | `AUTH_010` | Mật khẩu hiện tại sai, hoặc vừa được đổi ở nơi khác | Hiện lỗi ở ô mật khẩu hiện tại |
| 422 | `AUTH_012` | Mật khẩu mới trùng mật khẩu hiện tại | Hiện lỗi ở ô mật khẩu mới |

### 2.3. Chi tiết đội — `GET /api/v1/admin/teams/{teamId}`

**Dùng khi:** Admin mở một đội từ danh sách đội (USER-002 `API_Spec.md` §2.6), vd xem mô tả trước khi khoá đội, xem lý do giải tán. Thay cho `GET /api/v1/teams/{teamId}`, API mà Admin không gọi được nữa.
**Ai gọi được:** Admin; đội ở mọi trạng thái.

**Path params:** `teamId` (UUID, bắt buộc).

**Response 200** — cùng kiểu với response của khoá / mở lại đội (USER-001 `API_Spec.md` §2.19, §2.20): đủ thông tin chi tiết đội, tên thật kèm cờ `isCaptainDeleted`, `isDisbandedByDeleted`.

```json
{
  "data": {
    "teamId": "0193a5c2-7e41-7c3a-9f12-4b8e6d2a1c01",
    "teamName": "Team Alpha",
    "avatarUrl": null,
    "description": "Đá sân 7 tối thứ 4",
    "skillLevels": ["Nhiệt tình"],
    "status": "ACTIVE",
    "inactiveReason": null,
    "captainId": "0193a1b2-c3d4-7e5f-8a6b-1c2d3e4f5a01",
    "captainName": "Nguyễn Văn A",
    "isCaptainDeleted": false,
    "memberCount": 7,
    "createdBy": "0193a1b2-c3d4-7e5f-8a6b-1c2d3e4f5a01",
    "createdAt": "2026-11-02T18:00:00",
    "updatedAt": "2026-11-02T18:00:00",
    "disbandedAt": null,
    "disbandedById": null,
    "disbandedByName": null,
    "isDisbandedByDeleted": false,
    "disbandReason": null
  }
}
```

**Lỗi**

| HTTP | Mã | Khi nào | FE nên làm gì |
|---|---|---|---|
| 403 | `AUTH_004` | Không phải Admin | Chuyển về màn đăng nhập Admin |
| 404 | `TEAM_001` | Đội không tồn tại | Báo không tìm thấy, quay lại danh sách |

Lịch sử thành viên của đội: USER-002 `API_Spec.md` §2.4. Chưa có API cho Admin xem lịch sử chuyển quyền đội trưởng.

## 3. API ngoài `/api/v1/admin/*` mà Admin gọi được

| API | Dùng ở trang quản trị |
|---|---|
| `GET`, `PATCH /api/v1/profile` | Hồ sơ của Admin. `providers` là `[]` |
| `PUT`, `DELETE /api/v1/profile/avatar`, `POST /api/v1/profile/avatar-upload-signatures` | Ảnh đại diện của Admin |
| `/api/v1/profile/notifications` và mọi API con | Thông báo cho Admin: địa điểm cần kiểm tra, tranh chấp mới |
| `GET /api/v1/provinces`, `GET /api/v1/provinces/{provinceId}/wards` | Chọn khu vực khi thêm / sửa địa điểm |
| `POST /api/v1/venues`, `/api/v1/venues/{venueId}` và mọi API con | Thêm, xem, sửa địa điểm và ảnh (VENUE-001). Report địa điểm vẫn trả `403 VENUE_015` cho Admin |
| Kênh realtime `/ws` | Nhận thông báo ngay khi đang mở trang |

Danh sách còn lại dùng bản quản trị: đội → `GET /api/v1/admin/teams` và 2.3, địa điểm → `GET /api/v1/admin/venues`, bộ môn → `GET /api/v1/admin/sports`.

## 4. Mã lỗi mới

| Mã | HTTP | Message (vi) | Message (en) | Endpoint |
|---|---|---|---|---|
| `AUTH_009` | 401 | Tên đăng nhập hoặc mật khẩu không đúng | Incorrect username or password | 2.1 |
| `AUTH_010` | 422 | Mật khẩu hiện tại không đúng | Current password is incorrect | 2.2 |
| `AUTH_011` | 429 | Bạn đổi mật khẩu quá nhiều lần, vui lòng thử lại sau | Too many password change attempts, please try again later | 2.2 |
| `AUTH_012` | 422 | Mật khẩu mới phải khác mật khẩu hiện tại | New password must be different from the current password | 2.2 |
| `AUTH_013` | 403 | Tài khoản quản trị không dùng được chức năng này | Administrator accounts cannot use this feature | Mọi API không nằm trong §3 |

`newPassword` sai ràng buộc → `validationErrors[].message`: "Mật khẩu phải có 12–64 ký tự, không dùng chữ có dấu" / "New password must be 12–64 characters without accented letters".

## 5. Danh sách [cần xác nhận]

Không có.
