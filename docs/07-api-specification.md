# 07 — API Specification

- Base: `https://{BASE_DOMAIN}/api/v1` · JSON · ทุก response ห่อ `ApiResponse<T>` (ดู `09`)
- OpenAPI จริง generate จากโค้ด (`/api/v1/docs`, เปิดเฉพาะ dev/sit) — เอกสารนี้คือ **contract ระดับ endpoint + สิทธิ์ + กติกา**
- `Auth` column: `—` = public, `G` = guest cookie (สร้างอัตโนมัติ), `C` = CUSTOMER JWT, `EM` = EMPLOYEE, `AC` = ADMIN_COMPANY, `SA` = SUPER_ADMIN
- ทุก endpoint ใน `/admin/**` ถูก scope ด้วย `cid` ใน JWT อัตโนมัติ (resource ร้านอื่น → 404)

## 1. Auth — Staff (`/auth`)

| Method | Path | Auth | Body / Query | หมายเหตุ |
|---|---|---|---|---|
| POST | `/auth/login` | — | `{ email, password }` | rate limit 10/นาที/IP; คืน `{ accessToken, expiresIn, user }` + set cookie `rt` |
| POST | `/auth/refresh` | cookie `rt` หรือ body `{ refreshToken }` (native) | — | rotate; reuse → `ER-001-006 REFRESH_REUSED` |
| POST | `/auth/logout` | EM/AC/SA | — | revoke refresh ปัจจุบัน + ลบ cookie |
| GET | `/auth/me` | EM/AC/SA | — | `{ user, company: {id, slug, name, shopType, theme, status}, capabilities[], permissions[] }` |
| POST | `/auth/change-password` | EM/AC/SA | `{ currentPassword, newPassword }` | token_version++ (ทุกเครื่อง logout ยกเว้นเครื่องนี้ได้ token ใหม่) |
| POST | `/auth/forgot-password` | — | `{ email }` | ตอบสำเร็จเสมอ (ไม่บอกว่ามี email ไหม), rate limit 3/ชม./email |
| POST | `/auth/reset-password` | — | `{ token, newPassword }` | |
| POST | `/auth/accept-invite` | — | `{ token, fullName, password }` | |
| POST | `/auth/verify-email` | — | `{ token }` | company → ACTIVE |

## 2. Signup / Onboarding

| Method | Path | Auth | Body | หมายเหตุ |
|---|---|---|---|---|
| GET | `/signup/slug-availability?slug=` | — | | `{ available, reason? }` rate limit 30/นาที/IP |
| POST | `/signup` | — | `{ email, password, fullName, shopName, slug, shopType, locale }` | สร้าง company (PENDING_VERIFICATION) + ADMIN_COMPANY + verify email; rate limit 5/ชม./IP |
| POST | `/signup/resend-verification` | — | `{ email }` | |
| GET | `/admin/onboarding` | AC | | สถานะแต่ละขั้น |
| POST | `/admin/onboarding/publish` | AC | | ตรวจ BR-C7 → `is_published = true` |

## 3. Company Settings (`/admin/settings`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET / PUT | `/admin/settings/profile` | AC | ชื่อ th/en, เบอร์, ที่อยู่, tax id, default locale, slug (BR-C2) |
| POST | `/admin/settings/logo` | AC | multipart `file` |
| GET / PUT | `/admin/settings/business-hours` | AC | array 7 วัน |
| PUT | `/admin/settings/open-state` | AC, EM | `{ temporarilyClosed }` |
| GET / PUT | `/admin/settings/payment` | AC | ตาม `company_payment_settings` |
| GET / PUT | `/admin/settings/theme` | AC | `{ preset, primaryHex? }` |
| GET / PUT | `/admin/settings/ordering` | AC | queue prefix, table open rule, notify email, employee permissions |
| GET / PUT | `/admin/settings/receipt` | AC | paper width, footer, ticket show price |
| GET / PUT | `/admin/settings/points` | AC | enabled, earn rate, redeem value |

## 4. Staff (`/admin/staff`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/staff` | AC | |
| POST | `/admin/staff/invite` | AC | `{ email, fullName, role }` → email invite |
| PATCH | `/admin/staff/{id}` | AC | `{ role?, status? }` (BR-C8, BR-U4) |
| POST | `/admin/staff/{id}/resend-invite` | AC | |

## 5. Catalog (`/admin/catalog`) — Iteration 2

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/catalog/categories` | AC, EM | พร้อม `itemCount` (query เดียว `GROUP BY`) |
| POST | `/admin/catalog/categories` | AC | |
| PUT / DELETE | `/admin/catalog/categories/{id}` | AC | delete ได้เมื่อไม่มีสินค้า (soft) → ไม่งั้น `ER-003-001 CATEGORY_NOT_EMPTY` |
| PUT | `/admin/catalog/categories/order` | AC | `{ ids: [] }` จัดลำดับ |
| GET | `/admin/catalog/products?categoryId=&q=&available=&lowStock=&page=&size=&sort=` | AC, EM | |
| GET | `/admin/catalog/products/{id}` | AC, EM | รวม option groups/options |
| POST | `/admin/catalog/products` | AC | รวม option groups ในคำขอเดียวได้ |
| PUT | `/admin/catalog/products/{id}` | AC | `version` บังคับ (optimistic lock) |
| PATCH | `/admin/catalog/products/{id}/availability` | AC, EM | `{ available }` (พนักงานกด "หมด" ได้) |
| DELETE | `/admin/catalog/products/{id}` | AC | soft delete |
| POST | `/admin/catalog/products/{id}/image` | AC | multipart |
| PUT | `/admin/catalog/products/{id}/option-groups` | AC | แทนที่ทั้งชุด (option ที่ถูกใช้ใน order เก่า → snapshot ยังอยู่) |
| POST | `/admin/catalog/products/bulk` | AC | `{ ids, action: ACTIVATE|DEACTIVATE|DELETE|MOVE, categoryId? }` |

## 6. Stock (`/admin/stock`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/stock?lowOnly=&q=&page=` | AC, EM | สินค้าที่ track stock |
| POST | `/admin/stock/{productId}/adjust` | AC, EM⚙️ | `{ type: RESTOCK|ADJUST, quantity, note }` (RESTOCK: quantity > 0; ADJUST: ± และ note บังคับ) |
| GET | `/admin/stock/movements?productId=&reason=&from=&to=&cursor=` | AC, EM | keyset |

## 7. Tables (`/admin/tables`) — Type B

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/tables` | AC, EM | รวมสถานะ bill เปิด (สำหรับ board) |
| POST | `/admin/tables` | AC | `{ name, seats }` หรือ `{ bulkCount, prefix }` |
| PUT / DELETE | `/admin/tables/{id}` | AC | ลบได้เมื่อไม่มี bill OPEN |
| POST | `/admin/tables/{id}/regenerate-qr` | AC | |
| PATCH | `/admin/tables/{id}/ordering` | AC, EM | `{ enabled }` |
| POST | `/admin/tables/{id}/open-bill` | AC, EM | ใช้เมื่อ `table_order_requires_open_bill` |

## 8. Orders & Bills (`/admin`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/board/queue` | AC, EM | ออเดอร์ Type A ที่ยังไม่จบ + payment status |
| GET | `/admin/board/tables` | AC, EM | โต๊ะทั้งหมด + bill เปิด + รอบที่รอ |
| GET | `/admin/orders?status=&channel=&from=&to=&q=&cursor=` | AC, EM | q = queueNo / ชื่อ / โต๊ะ |
| GET | `/admin/orders/{id}` | AC, EM | |
| POST | `/admin/orders/{id}/accept` | AC, EM | PLACED → PREPARING + ตัด stock, `version` บังคับ |
| POST | `/admin/orders/{id}/ready` | AC, EM | Type A |
| POST | `/admin/orders/{id}/complete` | AC, EM | Type A (BR-QA2) |
| POST | `/admin/orders/{id}/serve` | AC, EM | Type B |
| POST | `/admin/orders/{id}/cancel` | AC, EM | `{ reason }` |
| GET | `/admin/bills/{id}` | AC, EM | รวม orders + payments |
| PATCH | `/admin/bills/{id}/customer` | AC, EM | `{ customerId }` (BR-TB4) |
| POST | `/admin/bills/{id}/void` | AC | `{ reason }` |

## 9. Payments (`/admin/payments`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/payments?status=&method=&from=&to=&cursor=` | AC, EM | default status=PENDING |
| GET | `/admin/payments/{id}/slip` | AC, EM | stream รูป, `no-store` |
| POST | `/admin/bills/{billId}/payments/cash` | AC, EM | `{ cashReceivedSatang }` → PAID ทันที |
| POST | `/admin/bills/{billId}/payments` | AC, EM | `{ method: PROMPTPAY|BANK_TRANSFER }` สร้าง PENDING แทนลูกค้า |
| POST | `/admin/payments/{id}/confirm` | AC, EM | `{ version }` |
| POST | `/admin/payments/{id}/reject` | AC, EM | `{ version, reason }` |
| POST | `/admin/payments/{id}/void` | AC | `{ version, reason }` |

## 10. Receipts & Print

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/receipts/{billId}` | AC, EM | snapshot ล่าสุดของ bill |
| POST | `/admin/receipts/{receiptId}/printed` | AC, EM | print_count++ คืน `{ isCopy }` |
| GET | `/admin/orders/{id}/ticket` | AC, EM | ข้อมูล kitchen ticket + URL หน้าออเดอร์ |
| GET | `/admin/tables/qr-sheet?ids=` | AC | ข้อมูลโต๊ะ + URL สำหรับสร้าง QR |

## 11. Reports (`/admin/reports`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/reports/dashboard` | AC, EM | วันนี้: ยอด, บิล, pending payments, low stock count, คิว/โต๊ะเปิด (EM ไม่เห็นยอดเงินถ้าไม่มีสิทธิ์) |
| GET | `/admin/reports/sales?granularity=DAY|MONTH|YEAR&from=&to=` | AC, EM⚙️ | `{ summary, series[], byMethod, topProducts[10] }` ตาม BR-RP3 |
| GET | `/admin/reports/sales/export?granularity=&from=&to=` | AC | CSV |
| GET | `/admin/reports/products?from=&to=&sort=quantity|net&limit=` | AC, EM⚙️ | |
| GET | `/admin/reports/stock?granularity=&from=&to=&lowOnly=` | AC | ต่อสินค้า: opening, in, out, closing |
| GET | `/admin/reports/stock/export?...` | AC | CSV |

## 12. Customers / Points (`/admin/customers`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/customers?q=&cursor=` | AC, EM | ค้นด้วยเบอร์/email/ชื่อ (เบอร์แสดงแบบ mask ให้ EM) |
| GET | `/admin/customers/{id}` | AC | รวม point history |
| POST | `/admin/customers/{id}/points/adjust` | AC | `{ points (±), note }` |
| POST | `/admin/customers/{id}/reset-password` | AC | คืน temp password ครั้งเดียว (BR-U6) |
| PATCH | `/admin/customers/{id}` | AC | `{ status }` |

## 13. Realtime

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/admin/events` | AC, EM | `text/event-stream` events ตาม `03` §5 |
| GET | `/public/shops/{slug}/bills/{publicToken}/events` | — (token) | status order/payment ของ bill นั้น |

## 14. Public Storefront (`/public/shops/{slug}`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| GET | `/public/health` | — | `{ status: "UP" }` สำหรับ uptime monitor (ไม่เปิดเผยรายละเอียดภายใน) |
| GET | `/public/shops/{slug}` | — | profile, theme, hours, isOpenNow, enabled payment methods (ไม่มีเลขบัญชี), capabilities |
| GET | `/public/shops/{slug}/menu?locale=` | — | categories + products + options + availability (Redis cache) |
| POST | `/public/shops/{slug}/orders` | G / C | Type A — header `Idempotency-Key`; body `{ items:[{productId, optionIds[], quantity, note}], guestName, guestPhone?, guestEmail?, note?, pointsToRedeem?, paymentMethod }` → `{ billPublicToken, orderPublicToken, queueNo, totalSatang }` |
| GET | `/public/shops/{slug}/tables/{qrToken}` | G / C | ชื่อโต๊ะ, orderingEnabled, bill เปิด (public token + ยอด) |
| POST | `/public/shops/{slug}/tables/{qrToken}/orders` | G / C | Type B — `Idempotency-Key`; body `{ items[], note? }` |
| POST | `/public/shops/{slug}/tables/{qrToken}/request-bill` | G / C | |
| GET | `/public/shops/{slug}/orders/{orderPublicToken}` | — (token) | หน้าติดตามออเดอร์ / QR บน kitchen ticket — order + items + status + `billPublicToken` |
| GET | `/public/shops/{slug}/bills/{publicToken}` | — (token) | orders + items + status + payments (ไม่มีข้อมูลติดต่อ) |
| GET | `/public/shops/{slug}/bills/{publicToken}/payment-instructions?method=` | — (token) | PROMPTPAY → `{ payload, amountSatang, accountName }` · BANK_TRANSFER → `{ bankName, accountName, accountNo, amountSatang }` |
| POST | `/public/shops/{slug}/bills/{publicToken}/payments` | — (token) | `Idempotency-Key`; `{ method, pointsToRedeem? }` → PENDING |
| POST | `/public/shops/{slug}/bills/{publicToken}/payments/{paymentId}/slip` | — (token) | multipart ≤ 2 MB (client บีบอัดก่อน), ขณะ PENDING เท่านั้น |
| POST | `/public/shops/{slug}/orders/{orderPublicToken}/cancel` | G (cookie ตรง) / C (เจ้าของ) | BR-QA1 |
| GET | `/public/shops/{slug}/my-orders?cursor=` | G / C | guest: จาก cookie, customer: จาก JWT |
| GET | `/public/shops/{slug}/receipts/{billPublicToken}` | — (token) | ใบเสร็จออนไลน์ |

## 15. Customer Auth (`/customer/shops/{slug}`)

| Method | Path | Auth | หมายเหตุ |
|---|---|---|---|
| POST | `/customer/shops/{slug}/register` | G | `{ phone?, email?, password, displayName }` → ผูกออเดอร์ guest (BR-U7) |
| POST | `/customer/shops/{slug}/login` | G | `{ identifier, password }` (phone หรือ email) |
| POST | `/customer/shops/{slug}/refresh` / `logout` | C | cookie `rt` แยก path |
| POST | `/customer/shops/{slug}/forgot-password` / `reset-password` | — | เฉพาะบัญชีที่มี email |
| GET / PATCH | `/customer/shops/{slug}/me` | C | profile, points balance |
| GET | `/customer/shops/{slug}/me/points?cursor=` | C | history |

## 16. Console (`/console`) — SUPER_ADMIN

| Method | Path | หมายเหตุ |
|---|---|---|
| GET | `/console/dashboard` | จำนวนร้านตามสถานะ/ประเภท, ร้านใหม่ 7 วัน, ยอดรวมวันนี้ (sum daily_sales), outbox dead count |
| GET | `/console/companies?q=&status=&shopType=&page=` | |
| POST | `/console/companies` | สร้างร้าน + owner invite (ข้าม verify) |
| GET | `/console/companies/{id}` | profile + staff + สรุปยอด 30 วัน |
| PATCH | `/console/companies/{id}` | แก้ profile, shopType (BR-C3) |
| POST | `/console/companies/{id}/suspend` | `{ reason }` → audit + evict cache |
| POST | `/console/companies/{id}/activate` | |
| POST | `/console/companies/{id}/owner/reset-password` | ส่ง email reset ให้ ADMIN_COMPANY |
| POST | `/console/companies/{id}/reports/rebuild` | `{ from, to }` (BR-RP6) async |
| GET / POST / PATCH | `/console/users` | SUPER_ADMIN อื่น |
| GET | `/console/audit-logs?companyId=&action=&from=&to=&cursor=` | |
| GET | `/console/system` | health, outbox stats, SSE connections, DB size |
| POST | `/console/outbox/{id}/retry` | DEAD → PENDING |

## 17. ตัวอย่าง payload

**POST `/public/shops/vendora-coffee/orders`**

```http
Idempotency-Key: 6f1c2d4e-8a9b-4c3d-9e2f-1a2b3c4d5e6f
Content-Type: application/json
Accept-Language: th
```
```json
{
  "items": [
    { "productId": 101, "optionIds": [9001, 9010], "quantity": 2, "note": "แยกน้ำแข็ง" }
  ],
  "guestName": "มายด์",
  "guestPhone": "0812345678",
  "paymentMethod": "PROMPTPAY"
}
```
```json
{
  "status": "C",
  "errorCode": "0000",
  "errorDesc": "SUCCESS",
  "displayMessage": "ส่งออเดอร์เรียบร้อย",
  "data": {
    "queueNo": "A012",
    "orderPublicToken": "q7Lr2...",
    "billPublicToken": "Zk91a...",
    "subtotalSatang": 15000,
    "discountSatang": 0,
    "totalSatang": 15000,
    "paymentMethod": "PROMPTPAY"
  }
}
```

**GET `/admin/reports/sales?granularity=MONTH&from=2026-01-01&to=2026-12-31`**

```json
{
  "status": "C", "errorCode": "0000", "errorDesc": "SUCCESS", "displayMessage": "Success",
  "data": {
    "summary": { "netSatang": 184520000, "billCount": 9821, "avgBillSatang": 18788, "discountSatang": 120000 },
    "series": [ { "period": "2026-01", "netSatang": 14200000, "billCount": 760 } ],
    "byMethod": { "CASH": 80000000, "PROMPTPAY": 90000000, "BANK_TRANSFER": 14520000 },
    "topProducts": [ { "productId": 101, "name": "ลาเต้เย็น", "quantity": 2210, "netSatang": 14365000 } ]
  }
}
```
