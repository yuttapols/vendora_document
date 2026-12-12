# 09 — Error Handling

ใช้ pattern เดียวกับโปรเจกต์ Share Money ที่ทีมคุ้นอยู่แล้ว (`ApiResponse` + `ErrorCode` enum + `GlobalExceptionHandler`)
เพิ่มเติม: HTTP status ที่ถูกต้อง, `fieldErrors`, `requestId`, ข้อความ 2 ภาษา

## 0. Request Format (คู่กับ Response — ใช้ทุก endpoint)

Body ของ request คือข้อมูลล้วน ไม่มี envelope. ค่ากลางส่งทาง header และ response ส่งค่าเดิมกลับให้จับคู่กันได้:

| Header (request) | ค่า | ใช้ทำอะไร | ใน response |
|---|---|---|---|
| `Accept-Language` | `th` \| `en` (ค่าอื่น → `th`) | ภาษาของ `displayMessage`, validation message และข้อความ success | header `Content-Language` |
| `X-Request-Id` | `^[0-9A-Za-z-]{8,64}$` (ไม่ส่ง/ไม่ตรง → server สร้าง ULID ใหม่) | ไล่ log frontend ↔ backend | header `X-Request-Id` + field `requestId` |
| `X-Client` | `backoffice` \| `storefront` \| `native` | log / สถิติ | — |
| `X-Client-Version` | เช่น `0.1.0` | log, บังคับอัปเดต app ในอนาคต | — |
| `X-Requested-With` | `vendora` | กัน CSRF ของ endpoint ที่ใช้ cookie | — |
| `Authorization` | `Bearer {accessToken}` | auth | — |

```
POST /api/v1/admin/staff/invite
Accept-Language: th
X-Request-Id: 9f2c4e1a-...
X-Client: backoffice
X-Client-Version: 0.1.0
Content-Type: application/json

{ "email": "a@x.com", "fullName": "สมชาย", "role": "EMPLOYEE" }

HTTP/1.1 200
X-Request-Id: 9f2c4e1a-...
Content-Language: th
{ "status": "C", "errorCode": "0000", "errorDesc": "SUCCESS", "displayMessage": "ส่งคำเชิญแล้ว", "data": { ... }, "requestId": "9f2c4e1a-..." }
```

- ชื่อ field และรูปแบบค่าเหมือนกันทั้งขาไปและขากลับ: `camelCase`, เวลา ISO-8601 UTC, เงินเป็น satang (`…Satang`), enum เป็นตัวพิมพ์ใหญ่
- **Validation 2 ชั้น:** frontend ตรวจเพื่อ UX เท่านั้น แต่ backend ตรวจซ้ำทุกกฎเสมอ ทั้ง shape (Bean Validation) และ business (service) ห้ามเชื่อ frontend อย่างเดียว
- `Content-Language` ที่ backend ส่งกลับ = ภาษาที่ใช้สร้างข้อความ

## 1. Response Format

**สำเร็จ**
```json
{
  "status": "C",
  "errorCode": "0000",
  "errorDesc": "SUCCESS",
  "displayMessage": "บันทึกข้อมูลเรียบร้อย",
  "data": { }
}
```

**Business error**
```json
{
  "status": "E",
  "errorCode": "ER-003-006",
  "errorDesc": "Requested quantity exceeds remaining stock",
  "displayMessage": "สินค้าบางรายการมีไม่พอ",
  "data": { "items": [ { "productId": 101, "name": "ครัวซองต์", "available": 1, "requested": 3 } ] },
  "requestId": "01JF3K9Q2V7R8XW4"
}
```

**Validation error**
```json
{
  "status": "E",
  "errorCode": "ER-000-001",
  "errorDesc": "Request fields failed validation; see data.fieldErrors",
  "displayMessage": "กรุณาตรวจสอบข้อมูลที่กรอก",
  "data": { "fieldErrors": [ { "field": "items[0].quantity", "code": "Max", "message": "ต้องไม่เกิน 99" } ] },
  "requestId": "01JF3K9Q2V7R8XW4"
}
```

**System error** (route ไม่พบ, auth, uncaught)
```json
{
  "status": "E",
  "errorCode": "500",
  "errorDesc": "Internal server error",
  "displayMessage": "ระบบขัดข้อง กรุณาลองใหม่อีกครั้ง (รหัสอ้างอิง 01JF3K9Q2V7R8XW4)",
  "data": null,
  "requestId": "01JF3K9Q2V7R8XW4"
}
```

| Field | ความหมาย |
|---|---|
| `status` | `C` = complete, `E` = error |
| `errorCode` | `0000` สำเร็จ · `ER-MMM-NNN` business (ดู §4) · ตัวเลข HTTP เป็น string สำหรับ system error |
| `errorDesc` | สาเหตุของ error ภาษาอังกฤษคงที่ (ทำไมถึงเกิด — สำหรับ dev/log/support) |
| `displayMessage` | ข้อความให้ผู้ใช้ แปลตาม `Accept-Language` (th/en) |
| `data` | payload / รายละเอียด error (เช่น `fieldErrors`, รายการ stock ไม่พอ) |
| `requestId` | ใช้ตามหาใน log (ไม่มีใน success เพื่อลดขนาด — อยู่ใน header `X-Request-Id` เสมอ) |

**HTTP status ต้องถูกต้องเสมอ** (ไม่ส่ง 200 พร้อม error) — client/monitoring ใช้ status ได้ตรง ๆ

### 1.1 ข้อความเก็บใน DB (`app_messages`)

ข้อความที่ผู้ใช้เห็นทุกชนิด แก้ได้โดยไม่ต้อง deploy:
- `error.*`
- `validation.*`
- `warning.*`
- `success.*`
- `email.*`

| หัวข้อ | รายละเอียด |
|---|---|
| ที่เก็บ | ตาราง `app_messages (message_key, locale, category, message)` ทั้ง th และ en (ดู `06` §3.1) |
| ที่อ่าน | `DbMessageSource` (cache ใน memory, sync ข้าม instance ผ่าน Redis `msg:version`) |
| fallback | `messages_{th,en}.properties` ใช้เฉพาะเมื่อ DB ไม่มี key หรือ DB ล่ม |
| frontend | `GET /api/v1/public/messages?locale=` (มี ETag) แล้วใช้ข้อความ error/validation/warning/success จาก backend ทั้งหมด ส่วน label ของ UI ยังอยู่ใน JSON ของ frontend |
| แก้ไข | SUPER_ADMIN แก้ที่ Console › Messages (`PUT /console/messages/{key}`) มี audit และมีผลทันที ห้ามเพิ่ม/ลบ key จาก UI เพราะ key มาจากโค้ด |
| key ใหม่ | เพิ่มด้วย migration `INSERT … ON CONFLICT DO NOTHING` (ไม่ทับข้อความที่ admin แก้แล้ว) |

## 2. กติกาเลือกประเภท error

- **กติกาธุรกิจที่ตั้งชื่อได้** (stock ไม่พอ, ร้านปิด, สถานะไม่ถูก) → `BusinessException(ErrorCode.X)` จาก **service layer เท่านั้น**
- **ปัญหาระบบ/โครงสร้าง** (ไม่ได้ login, ไม่พบ route, method ผิด, exception ไม่คาดคิด) → system error ใช้เลข HTTP
- Controller ห้าม throw / ห้าม try-catch เพื่อแปลง error เอง — `GlobalExceptionHandler` ที่เดียว
- Error code ใหม่ = เพิ่ม enum constant + ข้อความใน `messages_th/en.properties` + เพิ่มในตาราง §4 (PR เดียวกัน)

## 3. Backend Implementation

```java
public enum ErrorCode {
    VALIDATION(HttpStatus.BAD_REQUEST, "Validation failed"),
    INSUFFICIENT_STOCK(HttpStatus.CONFLICT, "Insufficient stock"),
    // ...
    ;
    private final HttpStatus httpStatus;
    private final String description;
    public String code() { return code; }          // "ER-002-001" — เลขถาวร
    public String messageKey() { return "error." + name(); }
}

public class BusinessException extends RuntimeException {
    private final ErrorCode errorCode;
    private final Object details;          // ใส่ลง data (optional)
    private final Object[] messageArgs;    // สำหรับข้อความที่มีตัวแปร
}
```

`GlobalExceptionHandler` (`@RestControllerAdvice`) mapping:

| Exception | HTTP | errorCode |
|---|---|---|
| `BusinessException` | ตาม enum | `ER-MMM-NNN` |
| `MethodArgumentNotValidException`, `ConstraintViolationException`, `HandlerMethodValidationException` | 400 | `ER-000-001 VALIDATION` + fieldErrors |
| `HttpMessageNotReadableException` (JSON เสีย) | 400 | `ER-000-002 MALFORMED_REQUEST` |
| `MissingRequestHeaderException` (`Idempotency-Key`) | 400 | `ER-000-003 IDEMPOTENCY_KEY_REQUIRED` |
| `MaxUploadSizeExceededException` | 413 | `ER-000-008 FILE_TOO_LARGE` |
| `ObjectOptimisticLockingFailureException` | 409 | `ER-000-005 CONCURRENT_UPDATE` |
| `DataIntegrityViolationException` | 409 | map ชื่อ constraint → code (ตาราง §3.1), ไม่รู้จัก → `ER-000-006 DATA_CONFLICT` |
| `AuthenticationException` / JWT invalid | 401 | `"401"` |
| `AccessDeniedException` | 403 | `"403"` |
| `NoResourceFoundException`, `NoHandlerFoundException` | 404 | `"404"` |
| `HttpRequestMethodNotSupportedException` | 405 | `"405"` |
| `RequestNotPermitted` / rate limit | 429 | `ER-000-007 RATE_LIMITED` |
| `Exception` (อื่นทั้งหมด) | 500 | `"500"` + log ERROR พร้อม stack trace (ไม่ส่ง stack ให้ client) |

Filter-level error (JWT ผิดใน `JwtAuthFilter`, ไม่มีสิทธิ์ที่ `SecurityFilterChain`) → ใช้ `AuthenticationEntryPoint` / `AccessDeniedHandler` ที่เขียน `ApiResponse` รูปแบบเดียวกัน

### 3.1 DB constraint → error code

| Constraint | errorCode |
|---|---|
| `companies_slug_key` | `ER-002-001 SLUG_TAKEN` |
| `users_email_key` | `ER-001-010 EMAIL_TAKEN` |
| `customers_company_id_phone_key` / `_email_key` | `ER-001-011 CUSTOMER_ALREADY_EXISTS` |
| `uq_categories_name` | `ER-003-002 CATEGORY_NAME_DUPLICATE` |
| `uq_products_sku` | `ER-003-003 SKU_DUPLICATE` |
| `uq_tables_name` | `ER-004-009 TABLE_NAME_DUPLICATE` |
| `uq_bills_open_table` | `ER-004-008 TABLE_HAS_OPEN_BILL` |
| `uq_payments_active_per_bill` | `ER-005-002 PAYMENT_ALREADY_ACTIVE` |
| `products_stock_qty_check` | `ER-003-006 INSUFFICIENT_STOCK` |
| `customers_points_balance_check` | `ER-005-006 INSUFFICIENT_POINTS` |

ชื่อ constraint ที่ไม่มีชื่อชัด (เช่น `*_check1`) → ตั้งชื่อเองใน migration ถัดไปเมื่อต้อง map (ตอนเขียน V1 จริงให้ตั้งชื่อ constraint ที่ map ไว้ทุกตัว)

## 4. Error Code Catalog

รูปแบบ `ER-MMM-NNN` — `MMM` = module, `NNN` = รายการใน module เช่น `ER-001-002` = module auth, รายการที่ 2 (บัญชีถูก lock). **เลขถาวร ห้ามเปลี่ยนหรือนำกลับมาใช้ซ้ำ** (frontend/app ใช้เลขนี้ตัดสินใจ).
`errorDesc` ใน response = สาเหตุภาษาอังกฤษ (คอลัมน์ Cause), `displayMessage` = ข้อความผู้ใช้จาก `app_messages` ตามภาษา.
ไฟล์นี้กับ `ErrorCode.java` / `V2__app_messages.sql` สร้างจากแหล่งเดียวกัน — แก้ข้อความที่ผู้ใช้เห็นทำได้ที่ Console › Messages

### ER-000-xxx · Common / Validation

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-000-001` | `VALIDATION` | 400 | ข้อมูลที่ส่งมาไม่ผ่านการตรวจ (ว่าง/ยาวเกิน/รูปแบบผิด) ดูรายละเอียดใน data.fieldErrors | Request fields failed validation; see data.fieldErrors | กรุณาตรวจสอบข้อมูลที่กรอก | Please check the information you entered. |
| `ER-000-002` | `MALFORMED_REQUEST` | 400 | body ไม่ใช่ JSON ที่ถูกต้อง, parameter ผิดชนิด หรือขาด parameter ที่บังคับ | Body is not valid JSON, a parameter has the wrong type, or a required parameter is missing | รูปแบบคำขอไม่ถูกต้อง | The request format is invalid. |
| `ER-000-003` | `IDEMPOTENCY_KEY_REQUIRED` | 400 | ไม่ได้ส่ง header Idempotency-Key ใน endpoint ที่สร้าง order/payment | Idempotency-Key header is missing on an endpoint that creates orders or payments | คำขอไม่สมบูรณ์ กรุณาลองใหม่ | The request is incomplete. Please try again. |
| `ER-000-004` | `NOT_FOUND` | 404 | ไม่มีข้อมูลนี้ หรือข้อมูลเป็นของร้านอื่น (ตอบ 404 เพื่อไม่บอกใบ้ว่ามี id นี้อยู่) | Resource does not exist or belongs to another shop | ไม่พบข้อมูล | Not found. |
| `ER-000-005` | `CONCURRENT_UPDATE` | 409 | มีคนแก้ข้อมูลเดียวกันก่อนหน้าเพียงเสี้ยววินาที (optimistic lock version ไม่ตรง) | Record was modified by another request after it was loaded (optimistic lock) | ข้อมูลถูกแก้ไขโดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ | This data was changed by someone else. Please refresh and try again. |
| `ER-000-006` | `DATA_CONFLICT` | 409 | ชน constraint ใน DB ที่ยังไม่มี error code เฉพาะ | Database constraint violated with no specific business mapping | ข้อมูลขัดแย้งกับที่มีอยู่ | This conflicts with existing data. |
| `ER-000-007` | `RATE_LIMITED` | 429 | เรียกถี่เกิน rate limit ของ IP/ผู้ใช้/อีเมล ให้รอตาม header Retry-After | Too many requests from this IP/user/email within the rate-limit window; retry after Retry-After seconds | ทำรายการบ่อยเกินไป กรุณารอสักครู่ | Too many attempts. Please wait a moment. |
| `ER-000-008` | `FILE_TOO_LARGE` | 413 | ไฟล์ใหญ่เกินกำหนดของประเภทนั้น (logo/สลิป 2 MB, รูปสินค้า 5 MB) | Uploaded file exceeds the size limit for this upload type | ไฟล์มีขนาดใหญ่เกินกำหนด | The file is too large. |
| `ER-000-009` | `UNSUPPORTED_FILE_TYPE` | 415 | เนื้อไฟล์จริงไม่ใช่ JPG/PNG/WEBP (ตรวจจาก magic bytes ไม่ใช่นามสกุล) หรือเปิดรูปไม่ได้ | File content is not a JPEG, PNG or WEBP image (checked by magic bytes) or cannot be decoded | รองรับเฉพาะไฟล์รูป JPG, PNG, WEBP | Only JPG, PNG and WEBP images are supported. |

### ER-001-xxx · Auth / Account

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-001-001` | `INVALID_CREDENTIALS` | 401 | login ไม่ผ่าน: ไม่พบอีเมล/เบอร์ รหัสผ่านผิด หรือบัญชียังไม่ได้ตอบรับคำเชิญ (ตอบข้อความเดียวกันเพื่อไม่บอกใบ้) | Login failed: email/phone not found, password wrong, or account not yet activated | อีเมลหรือรหัสผ่านไม่ถูกต้อง | Incorrect email or password. |
| `ER-001-002` | `ACCOUNT_LOCKED` | 423 | บัญชีถูกล็อก 15 นาที เพราะใส่รหัสผิดติดกัน 5 ครั้ง (หรือ IP เดียวผิดรวม 20 ครั้งใน 15 นาที) | Account locked for 15 minutes after 5 consecutive failed logins (or 20 failures from one IP in 15 minutes) | บัญชีถูกล็อกชั่วคราว กรุณาลองใหม่ใน {0} นาที | Your account is temporarily locked. Please try again in {0} minutes. |
| `ER-001-003` | `ACCOUNT_DISABLED` | 403 | บัญชีถูกปิดใช้งานโดยผู้ดูแลร้านหรือ Vendora | Account was disabled by the shop admin or Vendora | บัญชีนี้ถูกระงับการใช้งาน | This account has been disabled. |
| `ER-001-004` | `EMAIL_NOT_VERIFIED` | 403 | เจ้าของร้านยังไม่ได้กดลิงก์ยืนยันอีเมลหลังสมัคร | Shop owner has not clicked the email verification link yet | กรุณายืนยันอีเมลก่อนเข้าสู่ระบบ | Please verify your email before signing in. |
| `ER-001-005` | `TOKEN_EXPIRED` | 401 | access token หรือ refresh token หมดอายุ | Access or refresh token has expired | เซสชันหมดอายุ กรุณาเข้าสู่ระบบใหม่ | Your session has expired. Please sign in again. |
| `ER-001-006` | `REFRESH_REUSED` | 401 | มีการใช้ refresh token ที่ถูกเปลี่ยนไปแล้วซ้ำ (สงสัยถูกขโมย) ระบบ logout ทุกเครื่องของบัญชีนี้ | An already-rotated refresh token was used again; all sessions of this account were revoked | ตรวจพบการใช้งานผิดปกติ กรุณาเข้าสู่ระบบใหม่ | Unusual activity detected. Please sign in again. |
| `ER-001-007` | `ACTION_TOKEN_INVALID` | 400 | ลิงก์ยืนยัน/เชิญ/รีเซ็ตรหัส ไม่มีอยู่ หมดอายุ (24 ชม./72 ชม./30 นาที) ถูกใช้แล้ว หรือใช้ผิดประเภท | Verify/invite/reset link is unknown, expired, already used, or for another purpose | ลิงก์ไม่ถูกต้องหรือหมดอายุแล้ว | This link is invalid or has expired. |
| `ER-001-008` | `PASSWORD_POLICY` | 400 | รหัสผ่านไม่ผ่านนโยบาย: 8–72 ตัว ไม่เกิน 72 byte มีทั้งตัวอักษรและตัวเลข ไม่เหมือนอีเมล และไม่ใช่รหัสยอดนิยม | Password must be 8-72 characters, at most 72 bytes, contain a letter and a digit, differ from the email, and not be a common password | รหัสผ่านต้องมี 8–72 ตัว มีทั้งตัวอักษรและตัวเลข และต้องไม่เดาง่ายหรือเหมือนอีเมล | Use 8–72 characters with letters and numbers. Avoid common passwords and your email. |
| `ER-001-009` | `CURRENT_PASSWORD_WRONG` | 400 | ใส่รหัสผ่านปัจจุบันผิดตอนเปลี่ยนรหัส | Current password supplied for change-password does not match | รหัสผ่านปัจจุบันไม่ถูกต้อง | Your current password is incorrect. |
| `ER-001-010` | `EMAIL_TAKEN` | 409 | อีเมลนี้มีบัญชีพนักงานอยู่แล้ว (อีเมล staff ห้ามซ้ำทั้งระบบ) | Email is already used by another staff account (emails are unique across all shops) | อีเมลนี้ถูกใช้แล้ว | This email is already in use. |
| `ER-001-011` | `CUSTOMER_ALREADY_EXISTS` | 409 | เบอร์หรืออีเมลนี้สมัครสมาชิกร้านนี้ไปแล้ว | Phone or email is already registered as a member of this shop | เบอร์โทรหรืออีเมลนี้สมัครสมาชิกร้านนี้แล้ว | This phone number or email is already registered at this shop. |
| `ER-001-012` | `LAST_ADMIN` | 409 | การ disable หรือลดสิทธิ์จะทำให้ร้านไม่เหลือ ADMIN_COMPANY ที่ใช้งานได้ | Action would leave the shop without an active ADMIN_COMPANY | ร้านต้องมีผู้ดูแลอย่างน้อย 1 คน | A shop must have at least one administrator. |
| `ER-001-013` | `TENANT_MISMATCH` | 403 | token ของลูกค้าเป็นของร้านอื่น ไม่ใช่ร้านใน URL | Customer token belongs to a different shop than the one in the URL | บัญชีนี้ไม่ใช่สมาชิกของร้านนี้ | This account is not a member of this shop. |

### ER-002-xxx · Company / Shop

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-002-001` | `SLUG_TAKEN` | 409 | ชื่อ URL ร้าน (slug) ถูกร้านอื่นใช้แล้ว | Shop URL (slug) is already used by another shop | ชื่อร้านใน URL นี้ถูกใช้แล้ว | This shop URL is already taken. |
| `ER-002-002` | `SLUG_RESERVED` | 400 | slug เป็นคำสงวนของระบบ เช่น admin, api, console | Slug is a reserved word (admin, api, console, ...) | ไม่สามารถใช้ชื่อนี้ได้ | This name cannot be used. |
| `ER-002-003` | `SLUG_CHANGE_TOO_SOON` | 409 | เปลี่ยน slug ไปแล้วภายใน 30 วันที่ผ่านมา | Slug was already changed within the last 30 days | เปลี่ยนชื่อ URL ได้ 1 ครั้งทุก 30 วัน | The shop URL can be changed once every 30 days. |
| `ER-002-004` | `COMPANY_SUSPENDED` | 403 | ร้านถูก Vendora ระงับ staff จึงเรียก API ของร้านไม่ได้ | Shop is suspended by Vendora; staff APIs are blocked | ร้านนี้ถูกระงับการใช้งาน กรุณาติดต่อ Vendora | This shop has been suspended. Please contact Vendora. |
| `ER-002-005` | `SHOP_NOT_PUBLISHED` | 404 | ร้านยังไม่ publish หรือยังไม่ยืนยันอีเมล ลูกค้าจึงยังไม่เห็น | Shop is not published or not verified yet, so it is hidden from customers | ไม่พบร้านค้า | Shop not found. |
| `ER-002-006` | `SHOP_CLOSED` | 409 | ร้านปิดชั่วคราว หรืออยู่นอกเวลาเปิด | Shop is temporarily closed or outside business hours | ร้านปิดอยู่ในขณะนี้ | The shop is currently closed. |
| `ER-002-007` | `PUBLISH_REQUIREMENTS` | 409 | ยังไม่เปิดช่องทางชำระเงินสักช่อง จึง publish ร้านไม่ได้ | Shop cannot be published until at least one payment method is enabled | กรุณาตั้งค่าช่องทางชำระเงินอย่างน้อย 1 ช่องทางก่อนเปิดร้าน | Please set up at least one payment method before opening your shop. |
| `ER-002-008` | `CAPABILITY_NOT_ENABLED` | 409 | ฟีเจอร์นี้ไม่รองรับประเภทร้านนี้ (เช่น ร้าน A เรียก API โต๊ะ) | Feature is not available for this shop type | ฟีเจอร์นี้ไม่รองรับสำหรับประเภทร้านของคุณ | This feature is not available for your shop type. |
| `ER-002-009` | `PAYMENT_METHOD_DISABLED` | 409 | ร้านไม่ได้เปิดรับช่องทางชำระที่เลือก | Shop has not enabled the requested payment method | ร้านไม่ได้เปิดรับช่องทางชำระนี้ | The shop does not accept this payment method. |

### ER-003-xxx · Catalog / Stock

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-003-001` | `CATEGORY_NOT_EMPTY` | 409 | หมวดยังมีสินค้าอยู่ จึงลบไม่ได้ | Category still contains products | ย้ายหรือลบสินค้าในหมวดนี้ก่อน | Move or delete the products in this category first. |
| `ER-003-002` | `CATEGORY_NAME_DUPLICATE` | 409 | มีหมวดชื่อเดียวกันในร้านนี้แล้ว | Another category in this shop has the same name | มีหมวดหมู่ชื่อนี้แล้ว | A category with this name already exists. |
| `ER-003-003` | `SKU_DUPLICATE` | 409 | มีสินค้ารหัส SKU เดียวกันในร้านนี้แล้ว | Another product in this shop has the same SKU | รหัสสินค้านี้ถูกใช้แล้ว | This product code is already in use. |
| `ER-003-004` | `PRODUCT_UNAVAILABLE` | 409 | สินค้าปิดขาย ถูกลบ หรือหมดสต็อก | Product is unavailable, deleted, or out of stock | สินค้า "{0}" ไม่พร้อมจำหน่าย | "{0}" is not available. |
| `ER-003-005` | `INVALID_OPTION_SELECTION` | 400 | ตัวเลือกที่ส่งมาผิดกติกา min/max ของกลุ่ม หรือไม่ใช่ตัวเลือกของสินค้านี้ | Selected options violate the option group's min/max rules or do not belong to the product | กรุณาเลือกตัวเลือกของ "{0}" ให้ถูกต้อง | Please choose valid options for "{0}". |
| `ER-003-006` | `INSUFFICIENT_STOCK` | 409 | จำนวนที่สั่งมากกว่าสต็อกที่เหลือ | Requested quantity exceeds remaining stock | สินค้าบางรายการมีไม่พอ | Some items are out of stock. |
| `ER-003-007` | `STOCK_NOT_TRACKED` | 409 | ปรับสต็อกสินค้าที่ไม่ได้เปิดนับสต็อก | Stock adjustment requested for a product without stock tracking | สินค้านี้ไม่ได้เปิดนับสต็อก | Stock tracking is not enabled for this product. |

### ER-004-xxx · Ordering / Table

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-004-001` | `ORDER_INVALID_STATUS` | 409 | สถานะออเดอร์ตอนนี้ทำ action นี้ไม่ได้ (เช่น ยกเลิกออเดอร์ที่ทำเสร็จแล้ว) | Action is not allowed in the order's current status | ไม่สามารถทำรายการนี้กับออเดอร์สถานะปัจจุบันได้ | This action is not allowed for the order's current status. |
| `ER-004-002` | `ORDER_TOO_MANY_ITEMS` | 400 | ออเดอร์มีรายการเกิน 50 รายการ | Order contains more than 50 line items | สั่งได้ไม่เกิน 50 รายการต่อครั้ง | You can order up to 50 items at a time. |
| `ER-004-003` | `BILL_NOT_PAID` | 409 | ต้องชำระเงินก่อนจึงจะทำ action นี้ได้ | Action requires the bill to be paid first | ออเดอร์นี้ยังไม่ได้ชำระเงิน | This order has not been paid. |
| `ER-004-004` | `BILL_NOT_OPEN` | 409 | บิลถูกปิดไปแล้ว | Bill is already closed | บิลนี้ปิดแล้ว | This bill is closed. |
| `ER-004-005` | `BILL_PAYMENT_IN_PROGRESS` | 409 | บิลมีการชำระที่รอยืนยัน จึงสั่งเพิ่มไม่ได้ | Bill has a pending payment, so new orders are blocked | กำลังรอยืนยันการชำระเงิน ยังสั่งเพิ่มไม่ได้ | A payment is awaiting confirmation. You cannot add more orders yet. |
| `ER-004-006` | `TABLE_NOT_OPEN` | 409 | ร้านตั้งให้พนักงานต้องเปิดโต๊ะก่อนลูกค้าสั่ง | Shop requires staff to open the table before ordering | กรุณาแจ้งพนักงานเพื่อเปิดโต๊ะ | Please ask staff to open the table. |
| `ER-004-007` | `TABLE_ORDERING_DISABLED` | 409 | พนักงานปิดรับออเดอร์ของโต๊ะนี้ | Ordering is disabled for this table | โต๊ะนี้ปิดรับออเดอร์ชั่วคราว | Ordering at this table is temporarily disabled. |
| `ER-004-008` | `TABLE_HAS_OPEN_BILL` | 409 | โต๊ะนี้มีบิลที่ยังเปิดอยู่ | Table already has an open bill | โต๊ะนี้มีบิลที่ยังเปิดอยู่ | This table still has an open bill. |
| `ER-004-009` | `TABLE_NAME_DUPLICATE` | 409 | มีโต๊ะชื่อเดียวกันในร้านนี้แล้ว | Another table in this shop has the same name | มีโต๊ะชื่อนี้แล้ว | A table with this name already exists. |
| `ER-004-010` | `TABLE_NOT_FOUND` | 404 | QR token ไม่มีอยู่ หรือโต๊ะถูกลบ/สร้าง QR ใหม่แล้ว | QR token is unknown or the table was deleted/regenerated | QR นี้ใช้ไม่ได้แล้ว กรุณาแจ้งพนักงาน | This QR code is no longer valid. Please ask staff. |

### ER-005-xxx · Payment / Receipt / Points

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-005-001` | `PAYMENT_INVALID_STATUS` | 409 | รายการชำระไม่ได้อยู่สถานะรอยืนยันแล้ว (ยืนยัน/ปฏิเสธ/void ไปแล้ว) | Payment is not PENDING (already confirmed, rejected or voided) | รายการชำระนี้ถูกดำเนินการไปแล้ว | This payment has already been processed. |
| `ER-005-002` | `PAYMENT_ALREADY_ACTIVE` | 409 | บิลมีรายการชำระที่รอยืนยันหรือชำระแล้วอยู่ | Bill already has a PENDING or PAID payment | บิลนี้มีรายการชำระที่รอยืนยันหรือชำระแล้ว | This bill already has a pending or completed payment. |
| `ER-005-003` | `CASH_INSUFFICIENT` | 400 | เงินสดที่รับน้อยกว่ายอดที่ต้องชำระ | Cash received is less than the amount due | จำนวนเงินที่รับน้อยกว่ายอดที่ต้องชำระ | The amount received is less than the amount due. |
| `ER-005-004` | `SLIP_NOT_ALLOWED` | 409 | ร้านปิดการแนบสลิป | Shop has disabled slip upload | ร้านนี้ไม่เปิดรับการแนบสลิป | This shop does not accept payment slips. |
| `ER-005-005` | `POINTS_DISABLED` | 409 | ร้านยังไม่เปิดระบบแต้ม | Shop has not enabled loyalty points | ร้านนี้ยังไม่เปิดระบบสะสมแต้ม | This shop has not enabled points. |
| `ER-005-006` | `INSUFFICIENT_POINTS` | 409 | แต้มคงเหลือไม่พอ | Customer's points balance is lower than requested | แต้มไม่เพียงพอ | Not enough points. |
| `ER-005-007` | `POINTS_EXCEED_BILL` | 400 | ใช้แต้มเกินยอดบิล | Redeemed points would exceed the bill total | ใช้แต้มเกินยอดบิลไม่ได้ | Points cannot exceed the bill total. |
| `ER-005-008` | `POINTS_ALREADY_REDEEMED` | 409 | บิลนี้ใช้แต้มไปแล้ว | Points were already redeemed on this bill | บิลนี้ใช้แต้มไปแล้ว | Points have already been used for this bill. |

### ER-006-xxx · Report / Console

| Code | Name | HTTP | สาเหตุ (ทำไมถึงเกิด) | Cause (errorDesc) | ข้อความ (th) | Message (en) |
|---|---|---|---|---|---|---|
| `ER-006-001` | `REPORT_RANGE_TOO_LARGE` | 400 | ช่วงวันที่ของรายงานยาวเกินกำหนด (92 วัน / 36 เดือน / 10 ปี) | Report date range exceeds the allowed maximum (92 days / 36 months / 10 years) | ช่วงวันที่ยาวเกินกำหนด | The date range is too long. |
| `ER-006-002` | `EXPORT_TOO_LARGE` | 400 | export เกิน 100,000 แถว | Export would exceed 100,000 rows | ข้อมูลมากเกินไป กรุณาลดช่วงวันที่ | Too much data. Please shorten the date range. |
| `ER-006-003` | `SHOP_TYPE_LOCKED` | 409 | เปลี่ยนประเภทร้านไม่ได้เพราะร้านมีออเดอร์แล้ว | Shop type cannot change because the shop already has orders | เปลี่ยนประเภทร้านไม่ได้เพราะมีออเดอร์แล้ว | The shop type cannot be changed because orders already exist. |

## 5. Frontend Handling

`packages/api-client` ห่อ fetch → แปลงทุก response เป็น `Result` หรือ throw `ApiError { httpStatus, errorCode, displayMessage, data, requestId }`

| สถานการณ์ | พฤติกรรม |
|---|---|
| 400 `ER-000-001 VALIDATION` | map `fieldErrors` เข้า React Hook Form (`setError`) — แสดงใต้ช่อง |
| 401 | single-flight refresh → retry 1 ครั้ง → ยังไม่ได้ = ไปหน้า login (เก็บ return URL) |
| 403 `ER-002-004 COMPANY_SUSPENDED` | หน้าเต็ม "ร้านถูกระงับ" |
| 409 `ER-000-005 CONCURRENT_UPDATE` | toast + refetch ข้อมูลหน้านั้นอัตโนมัติ |
| 409 `ER-003-006 INSUFFICIENT_STOCK` (storefront) | เปิด dialog แสดงรายการที่ไม่พอ ให้ลดจำนวน/ลบออกจากตะกร้า |
| 429 | toast "รอสักครู่" + disable ปุ่มตาม `Retry-After` |
| 5xx / network | toast พร้อม `requestId` + ปุ่มลองใหม่; mutation ที่มี `Idempotency-Key` retry ได้ปลอดภัย |
| อื่น ๆ | toast `displayMessage` (backend แปลภาษาให้แล้ว) |

- ห้ามแสดง `errorDesc` / stack ให้ผู้ใช้ปลายทาง
- Storefront มี `error.tsx` / `not-found.tsx` ต่อ route segment; backoffice มี ErrorBoundary ต่อ feature (หน้าหนึ่งพังไม่ลากทั้งแอป)

## 6. Logging Errors

| ประเภท | Log level | เนื้อหา |
|---|---|---|
| Business error (4xx) | `INFO` (ไม่มี stack) | errorCode, path, companyId, principal |
| 401/403 ซ้ำ ๆ จาก IP เดียว | `WARN` | IP, path (ใช้จับ brute force) |
| Tenant mismatch / 404 บน resource ร้านอื่น | `WARN` | เป็นสัญญาณของ bug หรือการลอง IDOR |
| 5xx | `ERROR` + stack trace | requestId, path, companyId |
| Outbox DEAD | `ERROR` | template, recipient (mask), lastError |
