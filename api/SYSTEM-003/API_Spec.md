# API Specification — Ngôn ngữ thông báo lỗi (tiếng Việt / tiếng Anh)


| Mục | Giá trị |
|---|---|
| Mã chức năng | `SYSTEM-003` |
| Phạm vi tầng | Backend (Spring Boot REST API). Frontend: ngoài phạm vi repo này |
| Repo | ArenaFlow-be |
| Quy ước áp dụng | `api-convention.md` (envelope lỗi §4.4, mã lỗi §6, validation §11); [ADR-0019](../../decisions/0019-error-message-i18n-accept-language.md) |
| Spec nghiệp vụ | `docs/agent/business-spec/SYSTEM-001/` (v1.16) — BC-S01 (Business_Rules §4), AC-S01 (Acceptance_Criteria) |
| Tác giả / Ngày / Phiên bản | solution-architect · 2026-12-16 · v1.0 (baseline) · hiện tại **v1.2** (developer · 2026-12-25) — lịch sử thay đổi: `CHANGELOG.md` |

## 1. Tổng quan

Thông báo lỗi trả về theo ngôn ngữ app chọn: **tiếng Việt** hoặc **tiếng Anh**. App chọn ngôn ngữ bằng header chuẩn `Accept-Language`. Không gửi header thì nhận tiếng Việt, giống trước đây (BC-S01).

Thay đổi này áp cho **mọi endpoint** của mọi mã chức năng. Mã này không thêm endpoint, không thêm mã lỗi, không đổi HTTP status, không đổi cấu trúc envelope lỗi.

### 1.1. Field đổi theo ngôn ngữ

| Field trong envelope lỗi | Theo ngôn ngữ? | Ghi chú |
|---|---|---|
| `error.message` | **Có** | Mọi mã lỗi, gồm cả `VALIDATION_ERROR`, `AUTH_*`, `SYS_*` |
| `error.validationErrors[].message` | **Có** | Lỗi theo từng ô nhập |
| `error.code` | Không | Mã cố định. **FE xử lý lỗi theo mã**, không theo câu chữ |
| `error.validationErrors[].field` | Không | Tên field, dùng để gắn lỗi vào ô nhập |
| `error.details`, `error.timestamp`, `error.path` | Không | — |
| HTTP status, header (`Retry-After`, `Allow`) | Không | — |

**Không đổi theo ngôn ngữ (vẫn chỉ tiếng Việt):**
- Dữ liệu của response thành công (tên, mô tả do người dùng nhập, nội dung thông báo trong app…).
- Kênh realtime: thông báo lỗi trong frame `ERROR` của kênh chat và kênh thông báo khi đang mở app.

### 1.2. Cách chọn ngôn ngữ

App gửi header `Accept-Language` (chuẩn HTTP). Header có thể là một ngôn ngữ (`en`) hoặc danh sách có thứ tự ưu tiên (`fr-FR, fr;q=0.9, en;q=0.8`). BE chọn như sau:
1. Bỏ các ngôn ngữ có `q=0` (nghĩa là "không chấp nhận").
2. Đi theo thứ tự ưu tiên (`q` cao trước; cùng `q` thì theo thứ tự viết). Lấy ngôn ngữ **đầu tiên được hỗ trợ**. Biến thể vùng tính theo ngôn ngữ gốc: `en-US`, `en-GB` → tiếng Anh; `vi-VN` → tiếng Việt.
3. Không có ngôn ngữ nào được hỗ trợ, không gửi header, hoặc header sai cú pháp → **tiếng Việt**.

| `Accept-Language` app gửi | Ngôn ngữ thông báo |
|---|---|
| _(không gửi)_ | Tiếng Việt |
| `vi` hoặc `vi-VN` | Tiếng Việt |
| `en-US` | Tiếng Anh |
| `fr-FR, fr;q=0.9, en;q=0.8` | Tiếng Anh |
| `fr` | Tiếng Việt |
| `en;q=0.5, vi;q=0.9` | Tiếng Việt (`vi` có `q` cao hơn) |
| `en;q=0` | Tiếng Việt (`en` bị loại) |
| `*` | Tiếng Việt |
| Giá trị sai cú pháp (vd `en;q=abc`) | Tiếng Việt |

Response lỗi **không** có header `Content-Language`. App đã biết mình gửi ngôn ngữ nào.

### 1.3. Ví dụ

Tìm người để mời bằng số điện thoại sai (USER-003 `API_Spec.md` §2.3), gửi `Accept-Language: en-US`:

```http
GET /api/v1/teams/0190a1b2-0000-7000-8000-000000000001/invitation-candidates?q=%2B84%2012345
Accept-Language: en-US
```

```json
{
  "error": {
    "code": "USER_005",
    "message": "Invalid phone number",
    "details": null,
    "timestamp": "2026-12-16T10:00:00",
    "path": "/api/v1/teams/0190a1b2-0000-7000-8000-000000000001/invitation-candidates",
    "validationErrors": []
  }
}
```

Cùng request, không gửi `Accept-Language` → `"message": "Số điện thoại không hợp lệ"`. `code` vẫn là `USER_005`.

Tạo đội thiếu tên (USER-001 `API_Spec.md` §2.8), gửi `Accept-Language: en`:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Invalid data",
    "details": null,
    "timestamp": "2026-12-16T10:00:00",
    "path": "/api/v1/teams",
    "validationErrors": [
      { "field": "teamName", "message": "Must not be blank" }
    ]
  }
}
```

Không gửi `Accept-Language` → `"message": "Dữ liệu không hợp lệ"`, `validationErrors[0].message` = `"Không được để trống"`.

> Câu chữ trong ví dụ để minh hoạ. Câu chính thức có thể khác. FE không so sánh câu chữ (§1.4).

### 1.4. FE nên làm gì

- **Gửi `Accept-Language`** theo ngôn ngữ đang hiển thị trên app: `vi` hoặc `en`. Nên gửi ở **mọi request**, kể cả request không đăng nhập (đăng nhập, làm mới token).
- **App chạy trên trình duyệt:** trình duyệt tự gửi `Accept-Language` theo cài đặt của máy. Vd giao diện app là tiếng Việt nhưng máy cài tiếng Anh thì thông báo lỗi sẽ ra tiếng Anh. Muốn thông báo lỗi khớp giao diện, FE đặt header này rõ ràng trong mỗi request.
- **Xử lý theo `error.code`**, gắn lỗi ô nhập theo `validationErrors[].field`, chỉ dùng `message` để hiển thị.
- Ở API_Spec của các mã khác, cột "FE nên làm gì" có ghi `Hiện "<câu>"` cho một mã lỗi. Câu đó là bản tiếng Việt của `error.message`. FE hiện `error.message` của response để có đúng ngôn ngữ, không tự viết cứng câu.
- Không cần làm gì để giữ tiếng Việt: không gửi header thì vẫn nhận tiếng Việt.

### 1.5. Thay đổi hành vi so với trước

| Trước | Từ phiên bản có SYSTEM-003 |
|---|---|
| `validationErrors[].message` của phần lớn ràng buộc là **tiếng Anh** (vd `"must not be blank"`, `"size must be between 0 and 100"`), dù không gửi header | Mặc định **tiếng Việt**; gửi `Accept-Language: en` thì nhận tiếng Anh |
| Lỗi định dạng (sai mẫu) có thể kèm biểu thức kiểm tra nội bộ trong câu (vd `must match "^0\d{9}$"`) | Câu chung, không lộ biểu thức (vd "Định dạng không hợp lệ") |
| Lỗi giá trị query param sai kiểu trong các bộ lọc nhiều tham số (vd `before` không phải UUID ở danh sách tin nhắn / thông báo, `status` không thuộc enum ở danh sách địa điểm) trả câu kỹ thuật tiếng Anh | Trả "Giá trị không hợp lệ" / "Invalid value", giống lỗi sai kiểu của path param |
| `error.message` luôn tiếng Việt | Theo ngôn ngữ app chọn (§1.2) |

`code`, `field`, HTTP status và các trường hợp phát sinh lỗi **không đổi**. FE nào đang so sánh `validationErrors[].message` với câu tiếng Anh cũ phải bỏ phép so sánh đó và xử lý theo `field`.

## 2. Endpoints

Không thêm endpoint. Quy tắc §1 áp cho mọi endpoint REST `/api/v1/**` có trả envelope lỗi.

## 3. Hành động theo trạng thái

Không áp dụng (mã này không có đối tượng có trạng thái).

## 4. Kiểu dữ liệu dùng chung

| Header request | Bắt buộc | Giá trị | Ý nghĩa |
|---|---|---|---|
| `Accept-Language` | Không | Theo chuẩn HTTP. Ngôn ngữ được hỗ trợ: `vi`, `en` (kể cả biến thể vùng như `en-US`, `vi-VN`) | Ngôn ngữ của thông báo lỗi (§1.2) |

## 5. Mã lỗi

Không thêm, không bỏ, không đổi mã lỗi hay HTTP status. Mọi mã lỗi đều có bản tiếng Việt và tiếng Anh cùng ý nghĩa, không lộ chi tiết nội bộ. Bản tiếng Việt giữ nguyên câu đang ghi trong API_Spec của từng mã. Bản tiếng Anh không liệt kê ở đây, vì FE không cần dựa vào câu chữ (§1.4).

## 6. Triển khai — FE cần làm gì và khi nào

- Tương thích ngược: app hiện tại không gửi header vẫn nhận tiếng Việt như cũ. Riêng `validationErrors[].message` đổi từ tiếng Anh sang tiếng Việt (§1.5).
- Khi app có giao diện tiếng Anh: gửi `Accept-Language: en` ở mọi request (§1.4).

## 7. Danh sách [cần xác nhận]

_Không có._
