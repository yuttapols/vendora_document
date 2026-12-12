# 09 — Error Handling

ใช้ pattern เดียวกับโปรเจกต์ Share Money ที่ทีมคุ้นอยู่แล้ว (`ApiResponse` + `ErrorCode` enum + `GlobalExceptionHandler`)
เพิ่มเติม: HTTP status ที่ถูกต้อง, `fieldErrors`, `requestId`, ข้อความ 2 ภาษา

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
  "errorCode": "ERR_INSUFFICIENT_STOCK",
  "errorDesc": "Insufficient stock",
  "displayMessage": "สินค้าบางรายการมีไม่พอ",
  "data": { "items": [ { "productId": 101, "name": "ครัวซองต์", "available": 1, "requested": 3 } ] },
  "requestId": "01JF3K9Q2V7R8XW4"
}
```

**Validation error**
```json
{
  "status": "E",
  "errorCode": "ERR_VALIDATION",
  "errorDesc": "Validation failed",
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
| `errorCode` | `0000` สำเร็จ · `ERR_*` business · ตัวเลข HTTP เป็น string สำหรับ system error |
| `errorDesc` | คำอธิบายภาษาอังกฤษคงที่ (สำหรับ dev/log) |
| `displayMessage` | ข้อความให้ผู้ใช้ แปลตาม `Accept-Language` (th/en) |
| `data` | payload / รายละเอียด error (เช่น `fieldErrors`, รายการ stock ไม่พอ) |
| `requestId` | ใช้ตามหาใน log (ไม่มีใน success เพื่อลดขนาด — อยู่ใน header `X-Request-Id` เสมอ) |

**HTTP status ต้องถูกต้องเสมอ** (ไม่ส่ง 200 พร้อม error) — client/monitoring ใช้ status ได้ตรง ๆ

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
    public String code() { return "ERR_" + name(); }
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
| `BusinessException` | ตาม enum | `ERR_*` |
| `MethodArgumentNotValidException`, `ConstraintViolationException`, `HandlerMethodValidationException` | 400 | `ERR_VALIDATION` + fieldErrors |
| `HttpMessageNotReadableException` (JSON เสีย) | 400 | `ERR_MALFORMED_REQUEST` |
| `MissingRequestHeaderException` (`Idempotency-Key`) | 400 | `ERR_IDEMPOTENCY_KEY_REQUIRED` |
| `MaxUploadSizeExceededException` | 413 | `ERR_FILE_TOO_LARGE` |
| `ObjectOptimisticLockingFailureException` | 409 | `ERR_CONCURRENT_UPDATE` |
| `DataIntegrityViolationException` | 409 | map ชื่อ constraint → code (ตาราง §3.1), ไม่รู้จัก → `ERR_DATA_CONFLICT` |
| `AuthenticationException` / JWT invalid | 401 | `"401"` |
| `AccessDeniedException` | 403 | `"403"` |
| `NoResourceFoundException`, `NoHandlerFoundException` | 404 | `"404"` |
| `HttpRequestMethodNotSupportedException` | 405 | `"405"` |
| `RequestNotPermitted` / rate limit | 429 | `ERR_RATE_LIMITED` |
| `Exception` (อื่นทั้งหมด) | 500 | `"500"` + log ERROR พร้อม stack trace (ไม่ส่ง stack ให้ client) |

Filter-level error (JWT ผิดใน `JwtAuthFilter`, ไม่มีสิทธิ์ที่ `SecurityFilterChain`) → ใช้ `AuthenticationEntryPoint` / `AccessDeniedHandler` ที่เขียน `ApiResponse` รูปแบบเดียวกัน

### 3.1 DB constraint → error code

| Constraint | errorCode |
|---|---|
| `companies_slug_key` | `ERR_SLUG_TAKEN` |
| `users_email_key` | `ERR_EMAIL_TAKEN` |
| `customers_company_id_phone_key` / `_email_key` | `ERR_CUSTOMER_ALREADY_EXISTS` |
| `uq_categories_name` | `ERR_CATEGORY_NAME_DUPLICATE` |
| `uq_products_sku` | `ERR_SKU_DUPLICATE` |
| `uq_tables_name` | `ERR_TABLE_NAME_DUPLICATE` |
| `uq_bills_open_table` | `ERR_TABLE_HAS_OPEN_BILL` |
| `uq_payments_active_per_bill` | `ERR_PAYMENT_ALREADY_ACTIVE` |
| `products_stock_qty_check` | `ERR_INSUFFICIENT_STOCK` |
| `customers_points_balance_check` | `ERR_INSUFFICIENT_POINTS` |

ชื่อ constraint ที่ไม่มีชื่อชัด (เช่น `*_check1`) → ตั้งชื่อเองใน migration ถัดไปเมื่อต้อง map (ตอนเขียน V1 จริงให้ตั้งชื่อ constraint ที่ map ไว้ทุกตัว)

## 4. Error Code Catalog

### Common / Validation
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_VALIDATION` | 400 | กรุณาตรวจสอบข้อมูลที่กรอก |
| `ERR_MALFORMED_REQUEST` | 400 | รูปแบบคำขอไม่ถูกต้อง |
| `ERR_IDEMPOTENCY_KEY_REQUIRED` | 400 | คำขอไม่สมบูรณ์ กรุณาลองใหม่ |
| `ERR_NOT_FOUND` | 404 | ไม่พบข้อมูล |
| `ERR_CONCURRENT_UPDATE` | 409 | ข้อมูลถูกแก้ไขโดยผู้อื่น กรุณารีเฟรชแล้วลองใหม่ |
| `ERR_DATA_CONFLICT` | 409 | ข้อมูลขัดแย้งกับที่มีอยู่ |
| `ERR_RATE_LIMITED` | 429 | ทำรายการบ่อยเกินไป กรุณารอสักครู่ |
| `ERR_FILE_TOO_LARGE` | 413 | ไฟล์มีขนาดใหญ่เกินกำหนด |
| `ERR_UNSUPPORTED_FILE_TYPE` | 415 | รองรับเฉพาะไฟล์รูป JPG, PNG, WEBP |

### Auth / Account
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_INVALID_CREDENTIALS` | 401 | อีเมลหรือรหัสผ่านไม่ถูกต้อง |
| `ERR_ACCOUNT_LOCKED` | 423 | บัญชีถูกล็อกชั่วคราว กรุณาลองใหม่ใน {0} นาที |
| `ERR_ACCOUNT_DISABLED` | 403 | บัญชีนี้ถูกระงับการใช้งาน |
| `ERR_EMAIL_NOT_VERIFIED` | 403 | กรุณายืนยันอีเมลก่อนเข้าสู่ระบบ |
| `ERR_TOKEN_EXPIRED` | 401 | เซสชันหมดอายุ กรุณาเข้าสู่ระบบใหม่ |
| `ERR_REFRESH_REUSED` | 401 | ตรวจพบการใช้งานผิดปกติ กรุณาเข้าสู่ระบบใหม่ |
| `ERR_ACTION_TOKEN_INVALID` | 400 | ลิงก์ไม่ถูกต้องหรือหมดอายุแล้ว |
| `ERR_PASSWORD_POLICY` | 400 | รหัสผ่านต้องมี 8 ตัวขึ้นไป และมีทั้งตัวอักษรและตัวเลข |
| `ERR_CURRENT_PASSWORD_WRONG` | 400 | รหัสผ่านปัจจุบันไม่ถูกต้อง |
| `ERR_EMAIL_TAKEN` | 409 | อีเมลนี้ถูกใช้แล้ว |
| `ERR_CUSTOMER_ALREADY_EXISTS` | 409 | เบอร์โทรหรืออีเมลนี้สมัครสมาชิกร้านนี้แล้ว |
| `ERR_LAST_ADMIN` | 409 | ร้านต้องมีผู้ดูแลอย่างน้อย 1 คน |
| `ERR_TENANT_MISMATCH` | 403 | บัญชีนี้ไม่ใช่สมาชิกของร้านนี้ |

### Company / Shop
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_SLUG_TAKEN` | 409 | ชื่อร้านใน URL นี้ถูกใช้แล้ว |
| `ERR_SLUG_RESERVED` | 400 | ไม่สามารถใช้ชื่อนี้ได้ |
| `ERR_SLUG_CHANGE_TOO_SOON` | 409 | เปลี่ยนชื่อ URL ได้ 1 ครั้งทุก 30 วัน |
| `ERR_COMPANY_SUSPENDED` | 403 | ร้านนี้ถูกระงับการใช้งาน กรุณาติดต่อ Vendora |
| `ERR_SHOP_NOT_PUBLISHED` | 404 | ไม่พบร้านค้า |
| `ERR_SHOP_CLOSED` | 409 | ร้านปิดอยู่ในขณะนี้ |
| `ERR_PUBLISH_REQUIREMENTS` | 409 | กรุณาตั้งค่าช่องทางชำระเงินอย่างน้อย 1 ช่องทางก่อนเปิดร้าน |
| `ERR_CAPABILITY_NOT_ENABLED` | 409 | ฟีเจอร์นี้ไม่รองรับสำหรับประเภทร้านของคุณ |
| `ERR_PAYMENT_METHOD_DISABLED` | 409 | ร้านไม่ได้เปิดรับช่องทางชำระนี้ |

### Catalog / Stock
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_CATEGORY_NOT_EMPTY` | 409 | ย้ายหรือลบสินค้าในหมวดนี้ก่อน |
| `ERR_CATEGORY_NAME_DUPLICATE` | 409 | มีหมวดหมู่ชื่อนี้แล้ว |
| `ERR_SKU_DUPLICATE` | 409 | รหัสสินค้านี้ถูกใช้แล้ว |
| `ERR_PRODUCT_UNAVAILABLE` | 409 | สินค้า "{0}" ไม่พร้อมจำหน่าย |
| `ERR_INVALID_OPTION_SELECTION` | 400 | กรุณาเลือกตัวเลือกของ "{0}" ให้ถูกต้อง |
| `ERR_INSUFFICIENT_STOCK` | 409 | สินค้าบางรายการมีไม่พอ |
| `ERR_STOCK_NOT_TRACKED` | 409 | สินค้านี้ไม่ได้เปิดนับสต็อก |

### Ordering / Table
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_ORDER_INVALID_STATUS` | 409 | ไม่สามารถทำรายการนี้กับออเดอร์สถานะปัจจุบันได้ |
| `ERR_ORDER_TOO_MANY_ITEMS` | 400 | สั่งได้ไม่เกิน 50 รายการต่อครั้ง |
| `ERR_BILL_NOT_PAID` | 409 | ออเดอร์นี้ยังไม่ได้ชำระเงิน |
| `ERR_BILL_NOT_OPEN` | 409 | บิลนี้ปิดแล้ว |
| `ERR_BILL_PAYMENT_IN_PROGRESS` | 409 | กำลังรอยืนยันการชำระเงิน ยังสั่งเพิ่มไม่ได้ |
| `ERR_TABLE_NOT_OPEN` | 409 | กรุณาแจ้งพนักงานเพื่อเปิดโต๊ะ |
| `ERR_TABLE_ORDERING_DISABLED` | 409 | โต๊ะนี้ปิดรับออเดอร์ชั่วคราว |
| `ERR_TABLE_HAS_OPEN_BILL` | 409 | โต๊ะนี้มีบิลที่ยังเปิดอยู่ |
| `ERR_TABLE_NOT_FOUND` | 404 | QR นี้ใช้ไม่ได้แล้ว กรุณาแจ้งพนักงาน |

### Payment / Receipt / Points
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_PAYMENT_INVALID_STATUS` | 409 | รายการชำระนี้ถูกดำเนินการไปแล้ว |
| `ERR_PAYMENT_ALREADY_ACTIVE` | 409 | บิลนี้มีรายการชำระที่รอยืนยันหรือชำระแล้ว |
| `ERR_CASH_INSUFFICIENT` | 400 | จำนวนเงินที่รับน้อยกว่ายอดที่ต้องชำระ |
| `ERR_SLIP_NOT_ALLOWED` | 409 | ร้านนี้ไม่เปิดรับการแนบสลิป |
| `ERR_POINTS_DISABLED` | 409 | ร้านนี้ยังไม่เปิดระบบสะสมแต้ม |
| `ERR_INSUFFICIENT_POINTS` | 409 | แต้มไม่เพียงพอ |
| `ERR_POINTS_EXCEED_BILL` | 400 | ใช้แต้มเกินยอดบิลไม่ได้ |
| `ERR_POINTS_ALREADY_REDEEMED` | 409 | บิลนี้ใช้แต้มไปแล้ว |

### Report / Console
| Code | HTTP | ข้อความ (th) |
|---|---|---|
| `ERR_REPORT_RANGE_TOO_LARGE` | 400 | ช่วงวันที่ยาวเกินกำหนด |
| `ERR_EXPORT_TOO_LARGE` | 400 | ข้อมูลมากเกินไป กรุณาลดช่วงวันที่ |
| `ERR_SHOP_TYPE_LOCKED` | 409 | เปลี่ยนประเภทร้านไม่ได้เพราะมีออเดอร์แล้ว |

## 5. Frontend Handling

`packages/api-client` ห่อ fetch → แปลงทุก response เป็น `Result` หรือ throw `ApiError { httpStatus, errorCode, displayMessage, data, requestId }`

| สถานการณ์ | พฤติกรรม |
|---|---|
| 400 `ERR_VALIDATION` | map `fieldErrors` เข้า React Hook Form (`setError`) — แสดงใต้ช่อง |
| 401 | single-flight refresh → retry 1 ครั้ง → ยังไม่ได้ = ไปหน้า login (เก็บ return URL) |
| 403 `ERR_COMPANY_SUSPENDED` | หน้าเต็ม "ร้านถูกระงับ" |
| 409 `ERR_CONCURRENT_UPDATE` | toast + refetch ข้อมูลหน้านั้นอัตโนมัติ |
| 409 `ERR_INSUFFICIENT_STOCK` (storefront) | เปิด dialog แสดงรายการที่ไม่พอ ให้ลดจำนวน/ลบออกจากตะกร้า |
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
