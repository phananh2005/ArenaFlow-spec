# ADR-0019: Thông báo lỗi theo `Accept-Language` (vi/en) — resolver riêng, một bundle `MessageSource`, `ErrorCode` không mang câu chữ

| | |
|---|---|
| **Trạng thái** | Accepted (chủ repo chốt 2026-12-18 sau khi merge PR SYSTEM-003 #101) |
| **Ngày** | 2026-12-16 |
| **Người quyết định** | Chủ repo (chốt phạm vi, ngôn ngữ mặc định, quy tắc chọn ngôn ngữ ưu tiên — 2026-12-13/16; duyệt phương án kỹ thuật — 2026-12-16) · solution-architect (đề xuất) |
| **Liên quan** | SRS `docs/agent/business-spec/SYSTEM-001/` v1.16 BC-S01, AC-S01 · `docs/agent/design/SYSTEM-003/` · [ADR-0014](0014-realtime-chat-stomp-websocket.md) (frame ERROR STOMP, giữ tiếng Việt) · [ADR-0010](0010-publish-fe-docs-to-spec-repo.md) (API_Spec publish cho FE) |

## Bối cảnh (Context)
- BC-S01: `error.message` của mọi mã lỗi và `validationErrors[].message` phải theo ngôn ngữ app chọn (vi/en). Chọn ngôn ngữ được hỗ trợ có ưu tiên cao nhất trong `Accept-Language`, không có thì tiếng Việt. Kênh STOMP và thông báo in-app ngoài phạm vi.
- Hiện trạng:
  - 124 mã trong enum `ErrorCode`, mỗi mã mang sẵn một câu tiếng Việt.
  - 3 câu viết thẳng trong `GlobalExceptionHandler`.
  - 13 ràng buộc tự viết có câu tiếng Việt viết cứng.
  - Khoảng 280 ràng buộc chuẩn đang trả câu tiếng Anh mặc định của Hibernate Validator, và `@Pattern` còn để lộ biểu thức regex trong câu. Hibernate Validator không kèm bản dịch tiếng Việt: jar `hibernate-validator-9.0.2.Final` (phiên bản BOM Spring Boot 4.0.9 khai) không có `ValidationMessages_vi.properties`, kiểm 2026-12-16. Dù có, câu của repo vẫn phải tự soạn để không lộ regex.
- Lỗi 401/403 sinh ở filter Spring Security, chạy trước `DispatcherServlet`.
- Cần một cơ chế chung, vì mọi mã chức năng sau này đều thêm mã lỗi và ràng buộc.

## Quyết định (Decision)
Chúng tôi sẽ:
1. **Chọn ngôn ngữ bằng `LocaleResolver` riêng** (bean `localeResolver`), hàm thuần trên chuỗi header, không lưu ngôn ngữ vào cookie/session. Quy tắc chọn: `design/SYSTEM-003/API_Spec.md` §1.2.
2. **Một bundle Spring `MessageSource`** `i18n/messages`: `messages.properties` là tiếng Việt (bản gốc), `messages_en.properties` là tiếng Anh, `fallback-to-system-locale=false`. Bundle chứa:
   - câu của mã lỗi (`error.<MÃ>`);
   - khoá chuẩn `jakarta.validation.constraints.*.message`, ghi đè câu mặc định của Hibernate Validator;
   - khoá `validation.*` cho ràng buộc tự viết và câu của handler.

   Câu validation được Hibernate Validator dịch lúc kiểm tra, theo locale của request.
3. **`ErrorCode` chỉ mang mã và HTTP status.** Câu chữ chỉ nằm ở bundle. Một component `ErrorMessages` là nơi duy nhất dịch, dùng chung cho `GlobalExceptionHandler`, lỗi filter, và frame STOMP (cố định `vi`).
4. **Không thêm header `Content-Language`** vào response lỗi. Cũng không thêm `Vary: Accept-Language`: [Inference] Spring Security mặc định gửi `Cache-Control: no-cache, no-store` và `SecurityConfig` không tắt header này, nên response lỗi không được cache, thiếu `Vary` không gây trả nhầm ngôn ngữ. Nếu sau này bật cache cho response lỗi thì phải thêm `Vary: Accept-Language`.
5. Test bắt buộc: hai file có cùng tập khoá, mọi `ErrorCode` có khoá, mọi message template của ràng buộc là khoá `{…}` có trong bundle.

**Phương án đã loại:**
- **FE tự dịch theo `error.code`, BE chỉ trả mã:** SRS BC-S01 yêu cầu BE trả câu theo ngôn ngữ app chọn. Câu validation có tham số (`{min}`, `{max}`, `{value}`), FE phải tự dựng lại theo từng loại ràng buộc. Mỗi mã lỗi mới đều phải cập nhật bản dịch ở FE cùng lúc với BE.
- **`AcceptHeaderLocaleResolver` của Spring:** [Inference] khi header sai cú pháp, nó dựa vào `request.getLocales()` của servlet container, và có thể rơi về locale mặc định của JVM. Kết quả khi đó phụ thuộc máy chạy, không khớp quy tắc "không khớp → vi".
- **Câu tiếng Việt giữ trong enum, chỉ tiếng Anh ở bundle:** hai ngôn ngữ nằm ở hai cơ chế khác nhau, khó so cặp. Câu validation tiếng Việt vẫn phải vào bundle, nên vẫn cần bundle.
- **`ValidationMessages.properties` riêng cho validation:** tạo cơ chế thứ hai. [Inference] cách tra bundle mặc định của Hibernate Validator có thể rơi về locale của JVM khi thiếu bản theo locale.
- **Dịch `validationErrors` lúc trả lỗi (tra mã của `FieldError`) thay vì lúc kiểm tra:** phải tự dựng lại tham số `{min}`/`{max}` cho từng loại ràng buộc, lặp việc Hibernate Validator đã làm.

## Hệ quả (Consequences)

**Tích cực**
- Thêm ngôn ngữ thứ ba = thêm một file bundle và một dòng trong tập hỗ trợ.
- Câu validation mặc định thành tiếng Việt và không còn lộ regex.
- Test chặn việc thiếu bản dịch trước khi merge.

**Tiêu cực / đánh đổi**
- Thêm mã lỗi phải sửa hai file bundle, ngoài enum. Đọc enum không còn thấy câu chữ.
- Test validator chạy Hibernate Validator trực tiếp không dùng bundle của repo: khoá `{validation.*}` giữ nguyên chuỗi, khoá `{jakarta.…}` ra câu của Hibernate Validator theo locale JVM. Test đó phải so message template (khoá), không so câu.
- Phụ thuộc cách Spring Boot nối `MessageSource` vào Bean Validation. Đã kiểm trên Boot 4.0.9 bằng test tích hợp: dùng được, không cần khai `LocalValidatorFactoryBean.setValidationMessageSource`. Nâng Spring Boot sau này thì phải chạy tay `ErrorLocalizationIntegrationTest` (cần DB dev qua `.env.dev`), vì repo không có CI chạy test; test đó là chốt chặn.

**Cần theo dõi**
- Có yêu cầu dịch thông báo in-app hoặc frame STOMP → mở rộng phạm vi, xem lại quyết định 3 (locale cố định của STOMP).
- Cần `@DecimalMin` / `@DecimalMax` với `inclusive = false` → khai khoá riêng (bundle không dùng biểu thức EL).
