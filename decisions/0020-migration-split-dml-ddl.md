# ADR-0020: Migration tách DML và DDL ra file riêng (`seed_` / `backfill_`)

| | |
|---|---|
| **Trạng thái** | Accepted (chủ repo chốt 2026-12-21) |
| **Ngày** | 2026-12-20 |
| **Người quyết định** | Chủ repo (chốt tách DML / DDL và cách dựng lại DB dev, chạy lại Flyway từ V1 — 2026-12-19; chốt quy ước tên `seed_` / `backfill_` và giữ cấu hình Flyway mặc định — 2026-12-20; chốt `Accepted` sau khi Render chạy bản mới — 2026-12-21) · developer (đề xuất) |
| **Liên quan** | Tech-debt #17 (SYSTEM-002) · [ADR-0017](0017-vietnam-local-datetime.md) (Quyết định 5 "giữ V1–V5", phương án loại "Sửa V1–V5") · [ADR-0008](0008-uuid-v7-primary-keys.md) (id UUID v7; seed id cố định đã có ở `V3__seed_administrative_unit.sql`) · [ADR-0016](0016-user-name-search-fold-tsvector-gin.md) (V12) · `docs/agent/design/SYSTEM-002/Component_Class_Design.md` §7 quy tắc 4 · §5.1 của `docs/agent/design/{VENUE-001,REPUTATION-001,MATCH-001,MATCH-002}/Component_Class_Design.md` · `docs/database/schema-design.md` |

## Bối cảnh (Context)
- Tech-debt #17: V1 có `INSERT INTO sport (name, is_active)` không truyền `id`, trong khi `sport.id` không có DEFAULT. Chạy Flyway từ V1 trên DB trống lỗi `23502` ở V1. Kiểm trên PostgreSQL 18.7 trống, 2026-12-19.
- DB dev (Neon `misty-dew-90700890`, database `arenaflow`, branch `main`) cũng là DB của app Render. Trên DB này, V1 ở dạng `BASELINE` (không checksum), và dòng `Bóng đá` (id `b7255c7e-6488-4b2d-ab0b-bda98d2a387f`) được tạo ngoài Flyway. Vì vậy chưa môi trường mới nào dựng được schema từ đầu: DB trống, Neon branch mới, container test.
- V5, V7, V8, V9 có lệnh `UPDATE` backfill xen giữa các lệnh DDL.
- Nguyên tắc chung của Flyway: không sửa migration đã áp. Sửa file làm checksum của file lệch với giá trị đã ghi trong `flyway_schema_history`, nên `validate` lỗi khi ứng dụng khởi động. ADR-0017 Quyết định 5 và SYSTEM-002 CCD §7 quy tắc 4 ghi riêng việc giữ nguyên V1–V5.

## Quyết định (Decision)
Chúng tôi sẽ:
1. **Tách lệnh theo loại:** mỗi file migration chỉ chứa DML (`INSERT` / `UPDATE` / `DELETE` / `MERGE` / `TRUNCATE`) hoặc chỉ chứa DDL (`CREATE` / `ALTER` / `DROP` / `COMMENT ON`). Khối kiểm tra `DO $$ … $$` không chứa DML (vd khối chặn khi `chat_message` còn dữ liệu ở V7_2) được đặt trong file DDL. Khối `DO` có DML (backfill có điều kiện) tính là DML, đặt trong file `backfill_`. DML nằm trong thân hàm (hàm SQL `BEGIN ATOMIC … END`, hoặc hàm PL/pgSQL `AS $$ … $$` kể cả hàm trigger) không tính, vì nó chỉ chạy khi hàm được gọi. Nhưng lệnh **gọi** hàm / thủ tục có ghi dữ liệu ngay lúc migrate (`SELECT f(…)`, `CALL p(…)`) tính là DML, đặt trong file `backfill_`; `CREATE TABLE … AS SELECT` / `SELECT … INTO <bảng mới>` ở mức SQL (tạo bảng kèm nạp dữ liệu; không phải `SELECT … INTO <biến>` trong PL/pgSQL) cũng tính là DML — tạo bảng bằng `CREATE TABLE` ở file DDL, nạp bằng `INSERT … SELECT` ở file `backfill_`. Regex DML của test không có `SELECT` / `CALL`, nên: (a) lệnh gọi này nằm trong file DDL thì test không bắt; (b) file `backfill_` chỉ chứa `CALL p()` / `SELECT f()` thì test báo sai tên. Người viết và người review migration phải tự kiểm; gặp (b) thì mở rộng regex (thêm `CALL`).
2. **Đặt tên:**
   - File DML có phần mô tả bắt đầu bằng `seed_` (dữ liệu ban đầu) hoặc `backfill_` (sửa dữ liệu cũ cho khớp schema mới), và chỉ chứa DML.
   - Mọi tên khác là file DDL.
   - Khi DML phải chạy giữa các bước DDL, dùng cụm `Vn_0` (DDL trước DML) → `Vn_1__seed_…` hoặc `Vn_1__backfill_…` (DML) → `Vn_2__…` (phần DDL còn lại sau DML). File đầu cụm **mang `_0`** (`V1_0__initial_schema.sql`, không phải `V1__…`): IDE xếp tên theo thứ tự chữ, ký tự `1` đứng trước `_`, nên `V1_1__…` hiện trước `V1__…`; với `_0` thì cụm hiện đúng thứ tự `_0` → `_1` → `_2`. Flyway lưu version `1.0`, `5.0`… File không có file con giữ tên không `_0` (`V6__…`). File `_2` không bắt buộc: V1 chỉ có V1_0 → V1_1. File seed đứng riêng (vd `V3__seed_administrative_unit.sql`) vẫn hợp lệ.
   - Flyway so version theo số: 1.0 < 1.1 < 2. Cần chèn thêm DML giữa `_1` (đã áp) và `_2` **chưa áp ở mọi DB chạy code này** → dùng `Vn_1_1__backfill_…` (version n.1.1), không cần `outOfOrder` (xem Hệ quả).
   - Giới hạn hiển thị còn lại, khi xếp theo thứ tự ký tự (vd `ls`): `V10`–`V12` hiện trước `V1_0`; `Vn_1_1` hiện trước `Vn_1`. Chưa kiểm cách IDE của repo xếp. Flyway không bị ảnh hưởng.
3. **Chốt chặn:** `MigrationDmlDdlSeparationTest` (unit test, không cần DB) chặn file trộn hai loại lệnh, file DML đặt sai tên, và file đầu cụm thiếu `_0`.
4. **Ngoại lệ một lần với nguyên tắc "không sửa migration đã áp":** viết lại V1, V5, V7, V8, V9 thành cụm file theo quyết định 1–2, file đầu cụm đổi tên sang `_0`. Với V1, V5, đây cũng là ngoại lệ của ADR-0017 Quyết định 5.
   - Lệnh giữ nguyên văn. Ở V7, V8, V9 giữ cả thứ tự lệnh. Ở V5, mọi lệnh `UPDATE` dồn vào V5_1 và thứ tự DDL được xếp lại, nhưng mỗi `UPDATE` vẫn chạy trước ràng buộc tương ứng.
   - Riêng seed `sport` thêm `id` cố định `b7255c7e-…`, bằng id của dòng đang có trên DB dev. Id này là UUID v4. Seed id cố định đã có tiền lệ ở `V3__seed_administrative_unit.sql` (`00000000-0000-7000-8000-…`), nhưng ADR-0008 chưa ghi; mục Sửa đổi đề xuất bên dưới ghi cả hai.
   - Schema cuối không đổi.
5. **Giữ cấu hình Flyway mặc định:** không bật `outOfOrder`, không bật `group`; mỗi file chạy trong một transaction.

**Phương án đã loại**
- **Giữ các file cũ, chỉ áp quy tắc cho migration mới:** không xử lý được #17, DB trống vẫn lỗi ở V1.
- **Chỉ thêm `id` vào câu `INSERT` của V1, không tách file:** V1 vẫn trộn DML với DDL, trái quy tắc chủ repo đã chốt. V5, V7, V8, V9 vẫn trộn.
- **Thêm migration mới (V13) để seed `sport` hoặc đặt DEFAULT cho `sport.id`:** trên DB trống, V1 lỗi trước khi Flyway chạy tới V13.
- **Bật `outOfOrder=true` để áp các file `_1` / `_2` lên DB cũ:** checksum của V5, V7, V8, V9 vẫn đổi nên validate vẫn lỗi. Bật lâu dài thì thứ tự áp migration khác nhau giữa các môi trường.
- **Chạy `flyway repair` trên DB cũ:** chỉ ghi lại checksum, không áp các file mới theo đúng thứ tự, nên lịch sử của DB dev khác với DB dựng mới.
- **Bật `spring.flyway.group=true` để giữ tính nguyên tử của cả cụm:** [Inference — theo tài liệu Flyway, chưa kiểm trên repo] `group` gom mọi migration đang chờ của một lần `migrate` vào một transaction. Cấu hình áp cho mọi lần chạy về sau, nên gom cả các migration không liên quan với nhau; trên DB dựng mới, cả 21 file chạy trong một transaction dài. Không bật thì một file lỗi chỉ rollback file đó và chạy lại được (đã kiểm — xem Hệ quả), nên cái mất chỉ là khoảng schema trung gian giữa hai file. Chủ repo chọn giữ mặc định (2026-12-20).

## Hệ quả (Consequences)

**Tích cực**
- DB trống dựng được từ V1. Đã kiểm trên container PostgreSQL 18.7 trống ngày 2026-12-20: Flyway áp 21/21 file thành công (cả trước và sau khi đổi tên file đầu cụm sang `_0`), toàn bộ test PASS; test Cloudinary (`VenueControllerTest`) chạy riêng kèm biến `CLOUDINARY_*`, 10/10 PASS.
- Nhìn tên file là biết file chứa DML hay DDL; test chặn tự động khi sai.

**Tiêu cực / đánh đổi**
- Mọi DB đã áp tới V12 phải dựng lại và mất dữ liệu. Không DB nào chạy được code mới khi chưa dựng lại (xem "Điều kiện triển khai").
- Số file migration tăng.
- Mỗi file một transaction: nếu file `_2` lỗi, file đó rollback trọn và schema dừng **giữa hai file** (đã backfill, chưa có ràng buộc). Nếu file `_2` **chưa áp thành công ở DB nào**, sửa file rồi chạy lại `migrate` thì Flyway áp tiếp từ `_2`, không cần `repair`; nếu file đã áp ở DB khác thì không sửa file (checksum ở DB đó sẽ lệch), mà thêm migration mới. `_2` lỗi **do dữ liệu** (không thêm `UPDATE` vào `_2` được vì quyết định 1, không sửa `_1` được vì đã áp) và `_2` **chưa áp ở mọi DB chạy code này** → chèn `Vn_1_1__backfill_…` sửa dữ liệu rồi chạy lại. Khi `_2` đã áp ở một DB khác (vd khi có staging / production) thì cách này không dùng được `[cần xác nhận]` — xem "Cần theo dõi". Đã kiểm trên PostgreSQL 18.7, Flyway 11.14.1, ngày 2026-12-20: chèn lệnh lỗi vào cuối bản sao V5_2 → lịch sử dừng ở `5.1`, không có dòng `5.2` thất bại, các ràng buộc đầu V5_2 không tồn tại; gỡ lệnh lỗi, chạy lại → áp `5.2` tới `12`. Lần thử thứ hai (tên `_0`, cùng ngày): `5.2` lỗi → chèn `V5_1_1__backfill_…` (lệnh không sửa dòng nào) và gỡ lệnh lỗi khỏi `_2` → chạy lại áp `5.1.1` → `5.2` → … → `12`, không bật `outOfOrder`, không `repair`. Lần thử này chỉ chứng minh Flyway xếp và áp được version `n.1.1` chen giữa `n.1` đã áp và `n.2` chưa áp; chưa thử một lỗi do dữ liệu thật được sửa bằng file backfill. Instance chạy migration không khởi động được khi Flyway lỗi (Spring context dừng). Rủi ro còn lại nằm ở nơi khác vẫn ghi vào DB trong lúc schema trung gian: instance bản cũ còn chạy (vd Render: `[cần xác nhận]` nếu deploy không gián đoạn thì instance cũ có thể chạy tới khi một deploy sau thành công, tức tới khi sửa xong `_2` và deploy lại), công cụ / console ghi thẳng vào DB — dữ liệu ghi lúc đó không qua ràng buộc của `_2`, và `_2` có thể lỗi lại khi chạy tiếp.
- Regex của test chỉ bắt lệnh đứng đầu dòng: `WITH … UPDATE` viết trên một dòng, hoặc hai lệnh trên cùng một dòng, sẽ lọt.

**Cần theo dõi**
- Có thêm DB dùng chung (staging, production) trước khi PR này merge → không còn là "một lần" trên một DB; xem lại quyết định 4. Khi có nhiều DB, cách gỡ `_2` lỗi bằng `Vn_1_1` (Hệ quả) không còn đúng nếu `_2` đã áp ở DB khác → chốt cách gỡ lúc đó.
- Migration viết lệnh DML không đứng đầu dòng → mở rộng regex của test.
- Hàm có lệnh DML của quyết định 1 (`INSERT` / `UPDATE` / `DELETE` / `MERGE` / `TRUNCATE`) đứng đầu dòng trong thân — hàm SQL `BEGIN ATOMIC … END` (`convention-backend.md` §5.1), hoặc hàm PL/pgSQL `AS $$ … $$` kể cả hàm trigger — bị test bắt nhầm thành DML (khớp cả regex DML lẫn DDL), dù file là DDL hợp lệ theo quyết định 1 → khi gặp, thu hẹp regex (bỏ qua thân hàm), không đổi quy tắc.

## Điều kiện triển khai (chặn merge / deploy, không chặn code)

Đã làm bước 1–3: sao lưu Neon branch `backup-before-adr0020-2026-12-20` (2026-12-20); dựng lại schema `public` của `arenaflow`, Flyway áp `1.0` → `12`, toàn bộ test PASS (2026-12-20); PR #104 merge, Render chạy bản mới (chủ repo xác nhận 2026-12-21).

1. Sao lưu DB dev: tạo Neon branch từ `main`.
2. Dựng lại schema `public` của database `arenaflow` (branch `main`), rồi chạy Flyway bằng code của PR này; chạy toàn bộ test trên DB đó.
3. Merge PR vào `main`, rồi deploy Render. Trong khoảng giữa bước 2 và bước 3, app Render (đang chạy code `main` cũ) sẽ lỗi Flyway validate nếu khởi động lại. Thứ tự và thời điểm làm bước 2, 3 `[cần xác nhận]`.
4. Nhánh khác có integration test phải rebase lên `main` sau bước 3.
5. Máy đã build trước khi đổi tên phải chạy `./mvnw clean` một lần: Maven không xoá file cũ (`V1__…`) trong `api/target/classes`. Triệu chứng đã thấy 2026-12-20: `MigrationDmlDdlSeparationTest.clusterHeadIsNumberedZero` fail, liệt kê 5 file tên cũ. [Inference] Flyway cũng sẽ thấy hai migration cùng version (1 và 1.0) và dừng. Build mới hoàn toàn (vd Render) không bị.

## Sửa đổi đề xuất cho ADR / tài liệu khác (áp khi ADR này `Accepted` **và** PR tách migration đã merge)

Đã áp 2026-12-21 cùng PR chuyển ADR này sang `Accepted`: ADR-0017, ADR-0008 (mục `Sửa đổi 2026-12-21 — …`), `docs/database/schema-design.md`. `convention-backend.md` §5.2 đã áp ở PR #105. SYSTEM-002 và MERCENARY-001 `Component_Class_Design.md` chưa áp (tech-debt #23).

| Đích | Trạng thái đích | Sửa |
|---|---|---|
| ADR-0017 | Accepted | Bổ sung vào hàng `Sửa đổi` đã có và thêm mục `## Sửa đổi <ngày> — Ngoại lệ một lần: viết lại V1, V5 (ADR-0020)`: Quyết định 5 "giữ V1–V5" và phương án loại "Sửa V1–V5" có ngoại lệ một lần cho V1, V5 theo ADR-0020; migration mới vẫn không sửa file đã áp. Thêm ADR-0020 vào hàng `Liên quan` |
| ADR-0008 | Accepted | Bổ sung vào hàng `Sửa đổi` đã có và thêm mục `## Sửa đổi <ngày> — Seed id cố định trong file seed (ADR-0020)`: ngoại lệ "seed id cố định" cho file seed — `V3__seed_administrative_unit.sql` (dạng v7 `00000000-0000-7000-8000-…`, có từ trước) và `V1_1__seed_sport.sql` (UUID v4, bằng id dòng đã có trên DB dev); id do ứng dụng tạo vẫn là UUID v7. Thêm ADR-0020 vào hàng `Liên quan` |
| SYSTEM-002 `Component_Class_Design.md` dòng 252 (§7 quy tắc 4), 323, 354 | — | Ghi ngoại lệ ADR-0020 và việc V1 nay chạy được trên schema trống (dòng 252, 323). Dòng 354 là ghi chép đối chiếu có ngày: giữ tên `V5__venue_management.sql`, thêm ghi chú "(nay tách thành `V5_0` → `V5_1` → `V5_2`, ADR-0020)". Làm sau khi nhánh `feature/SYSTEM-002-datetime-tech-debt` merge, vì nhánh đó đang sửa cùng tài liệu |
| MERCENARY-001 `Component_Class_Design.md` dòng 437 | — | Tên file `V1__initial_schema.sql` → `V1_0__initial_schema.sql`. Làm sau khi nhánh `feature/MERCENARY-001-batch-limit-rescan` merge |
| `docs/database/schema-design.md` dòng 11 (Conventions, mục ID) | — | Bỏ "đang `Proposed`"; ngoại lệ (2) trỏ sang "ADR-0008 Sửa đổi `<ngày>`" như ngoại lệ (1); thêm một mục vào dòng "Cập nhật" (dòng 5) |
| `convention-backend.md` | — | Thêm §5.2 (quy tắc 1–3) và một dòng Checklist, ở nhánh `chore/agent-framework-…` |
