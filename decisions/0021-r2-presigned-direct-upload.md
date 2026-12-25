# ADR-0021: Ảnh lưu trên Cloudflare R2, client upload trực tiếp bằng presigned URL do backend cấp

| | |
|---|---|
| **Trạng thái** | Accepted (chủ repo duyệt 2026-12-24) |
| **Ngày** | 2026-12-24 |
| **Người quyết định** | Chủ repo (chọn R2, phạm vi gồm cả avatar người dùng và đội, 2026-12-24) · solution-architect (đề xuất cách thực hiện) |
| **Liên quan** | Thay thế [ADR-0009](0009-cloudinary-signed-direct-upload.md) · `docs/agent/design/VENUE-001/` · `docs/agent/design/USER-001/` (`avatarUrl`) · `docs/agent/non-functional-standards.md` §5 · UC-V02, UC-V06, BR-V02, BR-V03, BR-V14 |

## Bối cảnh (Context)
- Chủ repo đánh giá chi phí Cloudinary (ADR-0009) quá cao cho dự án.
- Dự án chỉ dùng Cloudinary để lưu và phát ảnh sân; URL backend dựng không có tham số biến đổi ảnh.
- `"user".avatar_url` và `team.avatar_url` nhận URL `http(s)` tuỳ ý do client gửi; chưa có chức năng upload. Link có thể trỏ tới nội dung ngoài kiểm soát.
- Ràng buộc giữ từ ADR-0009: file không đi qua backend; không giữ transaction khi chờ I/O ngoài (NFS §5); chỉ người xin quyền upload mới lưu được ảnh; client không được gửi URL ảnh tuỳ ý.
- Giá R2 Standard, tra 2026-12-24 ([R2 pricing](https://developers.cloudflare.com/r2/pricing/)):

  | Khoản | Miễn phí/tháng | Khi vượt |
  |---|---|---|
  | Lưu trữ | 10 GB-month | $0.015/GB-month; $0.0185 từ 2027-01-01 (đăng ký trước ngày này: từ 2027-03-15) |
  | Class A (ghi, liệt kê) | 1 triệu | $4.50/triệu |
  | Class B (đọc) | 10 triệu | $0.36/triệu |
  | Băng thông tải ra | Miễn phí | Miễn phí |

- Presigned URL của R2 hỗ trợ `GET`, `HEAD`, `PUT`, `DELETE`; **không** hỗ trợ `POST` form và **không** dùng được với custom domain ([Presigned URLs](https://developers.cloudflare.com/r2/api/s3/presigned-urls/)).
- R2 chỉ lưu file: không kiểm nội dung có phải ảnh, không trả kết quả upload có chữ ký để backend tự xác minh như Cloudinary.

## Quyết định (Decision)
Chúng tôi sẽ lưu mọi ảnh do người dùng upload (ảnh sân, avatar người dùng, avatar đội) trên **Cloudflare R2** theo luồng **presigned direct upload**:

1. **Cấp link.** Client gửi loại và dung lượng file; backend kiểm quyền, sinh `key`, trả presigned `PUT` URL hạn **10 phút** cùng các header phải gửi. Ký tại chỗ, không gọi R2.
2. **Key do backend sinh:** `<scope>/<signedAt>-<nonce>-<tag>.<đuôi>`, đuôi là `jpg`, `png` hoặc `webp`. `signedAt`, `nonce`, `tag` (HMAC gắn người xin link) giữ ý nghĩa của ADR-0009 #2. Khoá HMAC là biến môi trường riêng, không dẫn xuất từ secret của R2 → xoay vòng token R2 không làm hỏng tag.
3. **Header được ký:** `Content-Type` và `Content-Length` đúng loại, dung lượng đã khai → R2 từ chối file khác; `If-None-Match: *` → link chỉ ghi được khi key chưa tồn tại, client không thay được nội dung file sau khi backend đã kiểm.
4. **Xác nhận.** Client gửi `key`, **không** gửi URL. Backend kiểm mẫu key, phạm vi tài nguyên, người xin link và hạn xác nhận; sau đó gọi R2 **một lần**, **ngoài transaction**, có timeout: `GetObject` với `Range: bytes=0-11`.
   - `Content-Range` cho dung lượng file; `Content-Type` cho loại đã khai.
   - 12 byte đầu phải khớp định dạng của đuôi file: JPG `FF D8 FF` · PNG `89 50 4E 47 0D 0A 1A 0A` · WebP `RIFF????WEBP`.
   - File không tồn tại, quá dung lượng hoặc sai định dạng → từ chối. R2 lỗi hoặc quá hạn chờ → `503`, không lưu DB.
5. **DB chỉ lưu key**, không lưu URL (`venue_image.storage_key`; avatar ở đợt 2 theo cùng cách). Backend ghép URL công khai `R2_PUBLIC_BASE_URL` + `key` khi trả response → đổi tên miền ảnh chỉ đổi cấu hình. Production **bắt buộc** custom domain; `r2.dev` chỉ dùng cho dev ([Public buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/)).
6. **Mỗi database một bucket**, kèm API token chỉ có quyền Object Read & Write trên bucket đó. Các app dùng chung database (local và Render cùng DB Neon) dùng chung bucket; khác database thì khác bucket. App chạy với database tạm mà trỏ vào bucket đang dùng → **NEVER** bật job dọn. Bucket khai CORS: `PUT` từ origin của FE, cho phép header `Content-Type` và `If-None-Match`.
7. **Thư viện:** AWS SDK for Java v2 (`s3`) để ký và gọi R2.
8. **Cấu hình** chỉ qua biến môi trường: `R2_ACCOUNT_ID`, `R2_ACCESS_KEY_ID`, `R2_SECRET_ACCESS_KEY`, `R2_BUCKET`, `R2_PUBLIC_BASE_URL`, `IMAGE_UPLOAD_TAG_SECRET`. **NEVER** commit, log hoặc trả client hai giá trị secret. Thiếu cấu hình → endpoint ảnh trả `503`, phần còn lại chạy bình thường.
9. **Xoá ảnh và ảnh mồ côi:** giữ cách của ADR-0009 #8 (xoá dòng DB, job định kỳ dọn file không còn tham chiếu), đổi sang `ListObjectsV2` và `DeleteObjects`. Job chỉ quét scope nào đã có bước đối chiếu với bảng tương ứng.
10. **Giữ hai interface** `ImageUploadSigner` và `ImageAssetAdmin`; phần đọc file để xác nhận tách thành interface riêng.

**Triển khai hai đợt**, mỗi đợt duyệt thiết kế trước khi code:

| Đợt | Phạm vi | Thiết kế |
|---|---|---|
| 1 | Ảnh sân: Cloudinary → R2; gỡ code và biến `CLOUDINARY_*` | Sửa VENUE-001 |
| 2 | Upload avatar người dùng và đội; ngừng nhận `avatarUrl` tuỳ ý | Endpoint mới + sửa USER-001 |

**Phương án đã loại**
- **Giữ Cloudinary:** chủ repo loại vì chi phí; dự án không dùng biến đổi ảnh.
- **Neon Object Storage:** không thêm nhà cung cấp, nhưng 5 GB miễn phí/project và băng thông có hạn mức ([Neon pricing](https://neon.com/pricing)). Là phương án dự phòng nếu không có tên miền.
- **ImageKit:** băng thông có hạn mức; phần biến đổi ảnh chưa cần.
- **Upload qua backend:** lý do như ADR-0009.
- **Lưu cả URL lẫn key trong DB:** key đã có đuôi file nên URL luôn suy được; phải cập nhật mọi dòng khi đổi tên miền, hai cột có thể lệch nhau.
- **Tin client, không đọc lại file từ R2:** lưu được key chưa upload, file quá lớn hoặc không phải ảnh.
- **`HeadObject` rồi `GetObject`:** hai lần gọi mạng cho thông tin một lần gọi đã có.
- **Tự viết SigV4 bằng JDK:** không thêm thư viện, nhưng phải tự bảo trì phần ký cho 4 loại lời gọi.

## Hệ quả (Consequences)

**Tích cực**
- Không trả phí băng thông; dung lượng nhỏ nằm trong mức miễn phí.
- Một cơ chế cho mọi loại ảnh; avatar không còn là URL ngoài kiểm soát sau đợt 2.
- API tương thích S3 → ít phụ thuộc nhà cung cấp hơn Cloudinary.

**Tiêu cực / đánh đổi**
- **Đảo ADR-0009 #5:** request xác nhận phụ thuộc R2; R2 lỗi thì không thêm được ảnh, độ trễ tăng thêm một lần gọi mạng.
- **Thay đổi phá vỡ API** 2.4 và 2.5 của VENUE-001: FE đổi từ `POST` form sang `PUT` và bỏ `version`, `format`, `signature`. BE và FE phải phát hành phối hợp.
- **Không resize, không đổi định dạng:** FE nén và thu nhỏ trước khi upload. Backend không loại metadata của ảnh (vd vị trí chụp) → FE phải loại khi nén.
- **Kiểm byte đầu không tuyệt đối:** file ghép vẫn có thể lọt; không phát hiện nội dung xấu.
- **File không được xác nhận** (tối đa 5 MB mỗi link) nằm trên R2 tới khi job dọn chạy → phải bật job ở production và giữ giới hạn BR-V14.
- **Không phát hiện được cấu hình trùng bucket** giữa hai database: job của bên này xoá file của bên kia → quy tắc vận hành ở #6.
- Phải có tên miền quản lý DNS qua Cloudflare trước khi lên production.
- Bỏ cột URL cần migration không hoàn tác được, chỉ áp khi bảng ảnh trống.
- Thêm AWS SDK làm tăng kích thước bản build.

**Đã chạy thử trên bucket dev (2026-12-25):** ghi một lần, chặn dung lượng, đọc đầu file, checksum và CORS đều đạt — chi tiết: VENUE-001 `Component_Class_Design.md` §12 #21.

**Cần theo dõi**
- Dung lượng và số lượt Class A, Class B mỗi tháng; thay đổi giá của R2.
- Tỷ lệ lỗi và độ trễ của lời gọi xác nhận; số file job dọn xoá mỗi lần.
- Cần nhiều kích thước ảnh → cân nhắc Cloudflare Images.

## Cần xác nhận
| # | Nội dung | Đề xuất |
|---|---|---|
| 1 | Tên miền cho production | Có tên miền trước khi phát hành đợt 1; không có → xem lại Neon Object Storage |
| 2 | Dung lượng tối đa mỗi file | **Đã đóng 2026-12-24:** user chốt 5 MB; FE nén còn khoảng 500 KB |
| 3 | Ảnh cũ trên Cloudinary | **Đã đóng 2026-12-24:** DB Neon không có dòng `venue_image` nào → không chuyển dữ liệu |
| 4 | `avatarUrl` cũ trỏ ra ngoài sau đợt 2 | **Đã đóng 2026-12-24:** DB Neon không có avatar người dùng hay đội nào → không cần xử lý dữ liệu cũ |
