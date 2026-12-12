# 02 — Business Logic

กติกาทุกข้อในเอกสารนี้ **บังคับที่ backend (service layer)** — frontend ตรวจซ้ำได้เพื่อ UX แต่ห้ามพึ่ง
รหัส `BR-xx` ใช้อ้างอิงใน test name และ PR

## 1. Company / Shop

| ID | กติกา |
|---|---|
| BR-C1 | `slug` unique ทั้งระบบ (case-insensitive), regex `^[a-z0-9](?:[a-z0-9-]{1,38}[a-z0-9])$` (3–40 ตัว), ห้ามใช้คำสงวน: `admin, api, app, console, files, s, www, static, assets, login, signup, help, support, vendora, mail` |
| BR-C2 | `slug` เปลี่ยนได้โดย ADMIN_COMPANY ไม่เกิน 1 ครั้ง/30 วัน (QR โต๊ะใช้ token ไม่ผูก slug แต่ link ที่แชร์ไปแล้วจะเสีย — UI ต้องเตือน) |
| BR-C3 | `shop_type` เลือกตอนสมัคร **เปลี่ยนไม่ได้ใน MVP** (เปลี่ยนต้องให้ SUPER_ADMIN ทำ และเฉพาะร้านที่ยังไม่มี order) |
| BR-C4 | สถานะร้าน: `PENDING_VERIFICATION` → (verify email) → `ACTIVE` ⇄ `SUSPENDED` (SUPER_ADMIN เท่านั้น) |
| BR-C5 | หน้าร้านรับออเดอร์ได้เมื่อ: `status = ACTIVE` และ `is_published = true` และ `is_temporarily_closed = false` และอยู่ในเวลาเปิดตาม `business_hours` (ตาม timezone ร้าน) |
| BR-C6 | ร้าน `SUSPENDED`: staff ทุกคนเรียก API ร้านไม่ได้ (`ER-002-004 COMPANY_SUSPENDED`), หน้าร้านแสดง "ปิดให้บริการชั่วคราว", ข้อมูลไม่ถูกลบ |
| BR-C7 | ต้องเปิดอย่างน้อย 1 ช่องทางชำระเงินก่อน publish ได้; เปิด PromptPay ต้องมี PromptPay ID ที่ valid (เบอร์มือถือ 10 หลัก หรือเลขบัตร/เลขผู้เสียภาษี 13 หลัก); เปิดโอนต้องมีครบ ธนาคาร/ชื่อบัญชี/เลขบัญชี |
| BR-C8 | ร้านมี ADMIN_COMPANY ที่ ACTIVE อย่างน้อย 1 คนเสมอ — disable/ลดสิทธิ์คนสุดท้ายไม่ได้ |
| BR-C10 | ตอนสมัคร: `theme_preset` = default ตามประเภท (`RETAIL_QUEUE` → `vendora`, `DINE_IN_TABLE` → `sunset`), `default_locale` = ภาษาที่ใช้ตอนสมัคร, สร้าง `company_payment_settings` (เงินสดเปิด) และ `business_hours` 7 วัน (10:00–20:00) ให้แก้ใน wizard |
| BR-C9 | `plan`, `trial_ends_at` มีใน schema แต่ **MVP ไม่มี logic ใด ๆ อ่านค่านี้** (default `plan = 'FREE'`, `trial_ends_at = NULL`) |

### Shop type → Capability

| Capability | RETAIL_QUEUE | DINE_IN_TABLE |
|---|---|---|
| `QUEUE_ORDERING` | ✅ | ❌ |
| `TABLE_ORDERING` | ❌ | ✅ |
| `STOCK` | ✅ | ✅ |
| `POINTS` | ตาม setting | ตาม setting |

Endpoint ที่ต้องใช้ capability ที่ร้านไม่มี → `ER-002-008 CAPABILITY_NOT_ENABLED`

## 2. Staff & Customer Accounts

| ID | กติกา |
|---|---|
| BR-U1 | Staff login ด้วย email (unique ทั้งระบบ) + password; พนักงานเพิ่มโดย invite email → ตั้งรหัสเอง (link อายุ 72 ชม.) |
| BR-U2 | Password: 8–72 ตัว, มีตัวอักษรและตัวเลข, ไม่ซ้ำ email |
| BR-U3 | Login ผิด 5 ครั้งต่อบัญชี → lock 15 นาที (Redis), นับแยกต่อ IP ด้วย (20 ครั้ง/15 นาที) |
| BR-U4 | Disable user / เปลี่ยน role / เปลี่ยนรหัส → `token_version + 1` → access token เก่าใช้ไม่ได้ทันที, refresh token ทั้งหมดถูก revoke |
| BR-U5 | Customer สมัครต่อร้าน: phone (`^0[0-9]{8,9}$`) **หรือ** email อย่างน้อย 1 อย่าง + password; unique ภายในร้าน; เบอร์เดียวกันสมัครได้หลายร้าน (คนละ account) |
| BR-U6 | Customer ที่สมัครด้วย phone อย่างเดียวลืมรหัส → ให้ ADMIN_COMPANY reset ให้ (ไม่มี SMS); สมัครด้วย email → reset ผ่าน email |
| BR-U7 | Guest ได้ `guest_id` (UUID) ใน signed cookie อายุ 90 วัน — ใช้ดูออเดอร์ของตัวเองย้อนหลังบนเครื่องนั้น; สมัครสมาชิกภายหลัง → ออเดอร์ guest บนเครื่องนั้นในร้านนั้น **ถูกผูกเข้าบัญชี** (ไม่ย้อนให้ point) |

## 3. Catalog & Options

| ID | กติกา |
|---|---|
| BR-P1 | ราคาเป็นสตางค์ `0 ≤ price ≤ 10,000,000` (1 แสนบาท); ชื่อ th บังคับ, en optional (fallback เป็น th) |
| BR-P2 | สินค้าแสดงต่อลูกค้าเมื่อ: `deleted_at IS NULL` และ category active; สั่งได้เมื่อ `is_available = true` และ (ไม่ track stock หรือ `stock_qty > 0`) |
| BR-P3 | Option group: `0 ≤ min_select ≤ max_select`, `max_select ≥ 1`; `min_select ≥ 1` = บังคับเลือก |
| BR-P4 | Option มี `price_delta ≥ 0`; option ที่ `is_available = false` เลือกไม่ได้ |
| BR-P5 | ลบสินค้า = soft delete (`deleted_at`) — order เก่ายังอ้างถึงได้ผ่าน snapshot |
| BR-P6 | รูปสินค้า: jpeg/png/webp ตรวจจาก magic bytes, ≤ 5 MB ต้นฉบับ → server resize เป็น 1200px + thumbnail 400px, strip EXIF |

## 4. Stock

| ID | กติกา |
|---|---|
| BR-S1 | Stock นับต่อสินค้า (ไม่ใช่ต่อ option) เฉพาะสินค้าที่ `track_stock = true` |
| BR-S2 | ตอนลูกค้าสั่ง (PLACED): ตรวจว่า `stock_qty ≥ qty` (ไม่ตัด) — ไม่พอ → `ER-003-006 INSUFFICIENT_STOCK` พร้อมรายการสินค้าที่ไม่พอ |
| BR-S3 | **ตัด stock เมื่อพนักงานรับออเดอร์** (PLACED → PREPARING) แบบ atomic: `UPDATE products SET stock_qty = stock_qty - :q WHERE id = :id AND stock_qty >= :q` — ถ้าแถวไหน update ไม่ได้ → rollback ทั้งออเดอร์ → `ER-003-006 INSUFFICIENT_STOCK` (พนักงานเลือกยกเลิกหรือติดต่อลูกค้า) |
| BR-S4 | ยกเลิกออเดอร์ที่ตัด stock แล้ว → คืน stock เต็มจำนวน; ยกเลิกออเดอร์ที่ยังไม่ตัด → ไม่ทำอะไรกับ stock |
| BR-S5 | ทุกการเปลี่ยน `stock_qty` ต้องเขียน `stock_movements` ใน transaction เดียวกัน (`qty_change`, `qty_after`, `reason`, ผู้ทำ) |
| BR-S6 | ปรับ stock ด้วยมือ: `RESTOCK` (+), `ADJUST` (± พร้อมเหตุผลบังคับ); ห้ามทำให้ติดลบ |
| BR-S7 | Low stock = `track_stock AND stock_qty <= low_stock_threshold` (threshold default 5) → แสดง badge + อยู่ใน dashboard |
| BR-S8 | `stock_qty = 0` → หน้าร้านแสดง "หมด" อัตโนมัติ (ไม่ต้องปิด available เอง) |

## 5. Ordering

### 5.1 คำนวณยอด (ทุกครั้งที่สร้าง order — ห้ามรับยอดจาก client)

```
option_total(item)  = Σ option.price_delta            (จาก DB ณ เวลาสั่ง)
line_total(item)    = (product.price + option_total) × quantity
order.subtotal      = Σ line_total
bill.subtotal       = Σ order.subtotal   (เฉพาะ order ที่ไม่ CANCELLED)
bill.discount       = points_redeemed × company.points_redeem_satang_per_point
bill.total          = bill.subtotal − bill.discount          (≥ 0)
```

- ทุกค่าเป็น `long` สตางค์ — ไม่มีการปัดเศษใน MVP เพราะไม่มี % (ไม่มี VAT/service charge)
- Client ส่งมาแค่ `productId`, `optionIds[]`, `quantity`, `note` — ถ้าส่ง price มา backend **ไม่อ่าน** (DTO ไม่มี field นี้)
- ราคา + ชื่อ ถูก snapshot ลง `order_items` / `order_item_options` ตอนสร้าง

### 5.2 Validation ตอนสั่ง

| ID | กติกา |
|---|---|
| BR-O1 | ร้านรับออเดอร์ได้ตาม BR-C5 ไม่งั้น `ER-002-006 SHOP_CLOSED` |
| BR-O2 | 1–50 รายการต่อ order, quantity 1–99 ต่อรายการ, note ≤ 200 ตัว |
| BR-O3 | ทุก option ต้องอยู่ใน group ของสินค้านั้น, จำนวนที่เลือกต่อ group อยู่ใน `[min, max]`, ไม่เลือกซ้ำ → ไม่งั้น `ER-003-005 INVALID_OPTION_SELECTION` |
| BR-O4 | Header `Idempotency-Key` (UUID) บังคับ — key เดิมภายใน 24 ชม. คืน order เดิม (Redis) |
| BR-O5 | Rate limit: 5 order/นาที และ 30 order/ชั่วโมง ต่อ (IP + guest_id/customer_id) ต่อร้าน |
| BR-O6 | Guest ต้องกรอกชื่อเล่น (1–40 ตัว) สำหรับ Type A, เบอร์โทร optional; Type B ไม่บังคับ (ใช้ชื่อโต๊ะ) |

### 5.3 Type A — Queue Order

1 order = 1 bill เสมอ สร้างพร้อมกันใน transaction เดียว

**เลขคิว**: `{queue_prefix}{NNN}` เช่น `A001` — running ต่อร้านต่อ `business_date` (วันตาม timezone ร้าน)
ออกเลขด้วย counter atomic (ดู `06` ตาราง `counters`) — เกิน 999 → `A1000` (ไม่ตัด)

```mermaid
stateDiagram-v2
    [*] --> PLACED: ลูกค้าสั่ง
    PLACED --> PREPARING: พนักงานรับ (ตัด stock)
    PLACED --> CANCELLED: ลูกค้ายกเลิก / พนักงานยกเลิก
    PREPARING --> READY: ทำเสร็จ
    PREPARING --> CANCELLED: พนักงานยกเลิก (คืน stock)
    READY --> COMPLETED: ลูกค้ารับของ (ต้อง bill PAID)
    COMPLETED --> [*]
    CANCELLED --> [*]
```

| ID | กติกา |
|---|---|
| BR-QA1 | ลูกค้ายกเลิกเองได้เฉพาะตอน `PLACED`; พนักงานยกเลิกได้ตอน `PLACED`/`PREPARING` (เหตุผลบังคับ) |
| BR-QA2 | `READY → COMPLETED` ทำได้เมื่อ `bill.payment_status = PAID` เท่านั้น → ไม่งั้น `ER-004-003 BILL_NOT_PAID` |
| BR-QA3 | ยกเลิก order ที่ bill ยังมี payment `PENDING` → payment นั้นถูก `REJECTED` อัตโนมัติ (reason = "order cancelled"); bill PAID แล้วยกเลิกไม่ได้ ต้อง void payment ก่อน |
| BR-QA5 | วิธีจ่ายที่ลูกค้าเลือกตอน checkout เก็บเป็น `bills.preferred_payment_method` เท่านั้น — **ยังไม่สร้าง payment**; payment `PENDING` เกิดเมื่อลูกค้ากด "แจ้งชำระแล้ว" (PromptPay/โอน) หรือพนักงานรับเงินสด เพื่อไม่ให้หน้า Payments มีรายการที่ลูกค้ายังไม่ได้จ่ายจริง |
| BR-QA4 | ป้ายสถานะฝั่งลูกค้า: PLACED = "ร้านได้รับออเดอร์แล้ว", PREPARING = "กำลังเตรียม", READY = "พร้อมรับ", COMPLETED = "เสร็จสิ้น" |

### 5.4 Type B — Table Order

- โต๊ะมี `qr_token` สุ่ม 32 byte (base64url) — URL `/s/{slug}/t/{qr_token}`; regenerate ได้ (QR เก่าใช้ไม่ได้ทันที)
- ต่อโต๊ะมี bill `OPEN` ได้ไม่เกิน 1 ใบ (partial unique index)
- ลูกค้าสั่งรอบแรก → ถ้าโต๊ะยังไม่มี bill OPEN → สร้างอัตโนมัติ (เว้นแต่ร้านตั้ง `table_order_requires_open_bill = true` → ต้องให้พนักงานกด "เปิดโต๊ะ" ก่อน ไม่งั้น `ER-004-006 TABLE_NOT_OPEN`)
- ทุกรอบสั่ง = 1 order ผูกกับ bill ของโต๊ะ

```mermaid
stateDiagram-v2
    [*] --> PLACED: ลูกค้าสั่งรอบนี้
    PLACED --> PREPARING: ครัวรับ (ตัด stock)
    PLACED --> CANCELLED
    PREPARING --> SERVED: เสิร์ฟแล้ว
    PREPARING --> CANCELLED: (คืน stock)
    SERVED --> [*]
    CANCELLED --> [*]
```

```mermaid
stateDiagram-v2
    [*] --> OPEN: order แรก / พนักงานเปิดโต๊ะ
    OPEN --> OPEN: สั่งรอบเพิ่ม / ขอเช็คบิล (bill_requested_at)
    OPEN --> CLOSED: payment PAID
    OPEN --> VOID: ADMIN_COMPANY ยกเลิกทั้งบิล (ไม่มี order ที่ไม่ CANCELLED หรือเหตุผลบังคับ)
    CLOSED --> [*]
    VOID --> [*]
```

| ID | กติกา |
|---|---|
| BR-TB1 | ระหว่าง bill มี payment `PENDING` → ห้ามสั่งรอบเพิ่ม (`ER-004-005 BILL_PAYMENT_IN_PROGRESS`) เพื่อไม่ให้ยอดเปลี่ยนระหว่างจ่าย |
| BR-TB2 | ปิด bill (PAID) ได้แม้มี order ยัง `PLACED`/`PREPARING` แต่ UI ต้องเตือน; order ที่ค้างจะถูก mark `SERVED` อัตโนมัติ |
| BR-TB3 | QR โต๊ะถาวร → คนที่ถ่ายรูป QR ไว้สั่งจากที่อื่นได้: กันด้วย rate limit ต่อโต๊ะ (10 order/10 นาที), ปุ่ม "ปิดรับออเดอร์โต๊ะนี้", regenerate QR, และ setting `table_order_requires_open_bill` |
| BR-TB4 | ลูกค้าที่ login สมาชิกและสั่งในบิลโต๊ะ → `bill.customer_id` = สมาชิกคนแรกที่สั่ง (ใช้รับ point); พนักงานเปลี่ยนเป็นสมาชิกอื่นได้ก่อนชำระ |
| BR-TB5 | ลูกค้ากด "เรียกเช็คบิล" → set `bill_requested_at` → table board ไฮไลต์ + SSE event |

## 6. Payment

```mermaid
stateDiagram-v2
    [*] --> PENDING: ลูกค้าเลือก PromptPay/โอน แล้วกด "แจ้งชำระ" / พนักงานเริ่มรับเงิน
    PENDING --> PAID: พนักงาน Confirm
    PENDING --> REJECTED: พนักงาน Reject (เหตุผลบังคับ)
    PAID --> VOIDED: ADMIN_COMPANY void (เหตุผลบังคับ)
    REJECTED --> [*]
    VOIDED --> [*]
```

| ID | กติกา |
|---|---|
| BR-PM1 | Payment ผูกกับ bill; ต่อ bill มี payment ที่ `PENDING` หรือ `PAID` ได้ไม่เกิน 1 รายการ (partial unique index) — REJECTED/VOIDED เก็บเป็นประวัติไม่จำกัด |
| BR-PM2 | `amount = bill.total` ณ ตอนสร้าง payment — จ่ายบางส่วน/แบ่งจ่าย ไม่รองรับใน MVP |
| BR-PM3 | `CASH`: พนักงานสร้าง + confirm ในขั้นเดียว, ต้องกรอก `cash_received ≥ amount`, `change = cash_received − amount` |
| BR-PM4 | `PROMPTPAY` / `BANK_TRANSFER`: ลูกค้าสร้าง (status PENDING) แนบสลิปได้ (optional, ≤ 1 รูป, แทนที่ได้ขณะ PENDING); พนักงานสร้างแทนลูกค้าได้ |
| BR-PM5 | Confirm → payment `PAID` + `confirmed_by`, `confirmed_at`; bill `payment_status = PAID`, `paid_at`, `status = CLOSED` (ทั้ง 2 ประเภท); ออก receipt; บวก daily sales; ให้ point — **ทั้งหมดใน transaction เดียว** |
| BR-PM6 | Reject → `reject_reason` (1–200 ตัว), bill `payment_status = UNPAID` → ลูกค้าเห็นเหตุผล + จ่ายใหม่ได้ |
| BR-PM7 | Void (ADMIN_COMPANY): payment `VOIDED`, bill กลับ `status = OPEN`, `payment_status = UNPAID`, receipt mark `voided_at`, ลบยอดจาก daily sales, หัก point ที่ให้ไป, คืน point ที่แลก — transaction เดียว + audit log; Type B ถ้าโต๊ะมี bill OPEN ใบใหม่อยู่แล้ว → `ER-004-008 TABLE_HAS_OPEN_BILL` (ให้ปิดบิลใหม่ก่อน) |
| BR-PM8 | ใช้ optimistic lock (`version`) — 2 พนักงานกด confirm พร้อมกัน คนที่สองได้ `ER-000-005 CONCURRENT_UPDATE` |
| BR-PM9 | PromptPay QR สร้างที่ backend ตามมาตรฐาน EMVCo (Tag 29, amount Tag 54, CRC16-CCITT) จาก `promptpay_id` + `bill.total` — สร้างใหม่ทุกครั้ง ไม่เก็บ |
| BR-PM10 | สลิปเป็น **ข้อมูลส่วนตัว**: เก็บ private (ไม่เสิร์ฟผ่าน public path), ดูได้เฉพาะ staff ของร้านนั้นและลูกค้าเจ้าของ bill |

## 7. Receipt

| ID | กติกา |
|---|---|
| BR-R1 | ออก receipt อัตโนมัติเมื่อ bill PAID — 1 receipt ต่อ bill ที่ PAID (void แล้วจ่ายใหม่ → receipt ใหม่ เลขใหม่) |
| BR-R2 | เลข `{YYYY}-{NNNNNN}` running ต่อร้านต่อปี (ตาม business date) ไม่ซ้ำ ไม่ข้าม (counter atomic) |
| BR-R3 | `snapshot` (JSONB) เก็บทุกอย่างที่พิมพ์: ข้อมูลร้าน, รายการ+ตัวเลือก, ยอด, ส่วนลด, วิธีชำระ, เงินรับ/ทอน, ผู้ยืนยัน, เวลา — ห้ามแก้หลังออก |
| BR-R4 | พิมพ์ซ้ำได้ไม่จำกัด → `print_count + 1`, ตั้งแต่ครั้งที่ 2 พิมพ์คำว่า "สำเนา / COPY" |
| BR-R5 | Kitchen ticket ไม่ใช่เอกสารการเงิน ไม่มีเลข running — พิมพ์จาก order ได้ทุกเมื่อ, QR = URL หน้าออเดอร์ `/s/{slug}/o/{public_token}` |

## 8. Points

| ID | กติกา |
|---|---|
| BR-PT1 | ใช้ได้เมื่อ `points_enabled = true` และ bill มี `customer_id` |
| BR-PT2 | Earn = `floor(bill.total / points_earn_satang_per_point)` คิดจากยอด **หลังหักส่วนลด** — ให้ตอน bill PAID |
| BR-PT3 | Redeem: ต้องเป็นจำนวนเต็ม `1 ≤ points ≤ balance` และ `points × redeem_value ≤ bill.subtotal`; ทำได้ก่อนสร้าง payment เท่านั้น; ตัด balance ทันทีด้วย `UPDATE customers SET points_balance = points_balance - :p WHERE id = :id AND points_balance >= :p` |
| BR-PT4 | Bill ถูก void/ยกเลิก → คืน point ที่แลก + หัก point ที่ได้ (balance ติดลบไม่ได้ — ถ้าไม่พอหักเหลือ 0 และบันทึก ADJUST) |
| BR-PT5 | ทุกการเปลี่ยน balance เขียน `point_transactions` (EARN/REDEEM/REVERSAL/ADJUST) พร้อม `balance_after` ใน transaction เดียว; EARN ได้ครั้งเดียวต่อ payment (unique), REDEEM ได้ครั้งเดียวต่อ bill ที่ยัง active (เช็ค `bills.points_redeemed = 0` + optimistic lock) |
| BR-PT6 | เปลี่ยนอัตราสะสมมีผลกับ bill ที่ PAID หลังจากเปลี่ยน ไม่ย้อนหลัง |

## 9. Reports

| ID | กติกา |
|---|---|
| BR-RP1 | ยอดขายนับเมื่อ payment `PAID` เท่านั้น ตาม `business_date` ของเวลาที่ confirm (timezone ร้าน) |
| BR-RP2 | `daily_sales` + `daily_product_sales` อัปเดตแบบเพิ่ม/ลด (upsert) ใน transaction เดียวกับ confirm/void — รายเดือน/รายปี = `SUM` จาก daily (ไม่คิวรีจาก orders ดิบ) |
| BR-RP3 | ช่วงวันที่: รายวัน ≤ 92 วัน, รายเดือน ≤ 36 เดือน, รายปี ≤ 10 ปี ต่อ 1 request |
| BR-RP4 | Stock report: คงเหลือปัจจุบัน + low stock + movement สรุปเข้า/ออกตามช่วง (รายวัน/เดือน/ปี) จาก `stock_movements` |
| BR-RP5 | Export CSV: UTF-8 BOM, ค่าที่ขึ้นต้นด้วย `= + - @ \t \r` ต้อง prefix `'` (กัน CSV injection), จำกัด 100,000 แถว |
| BR-RP6 | มี job `rebuild daily sales` (SUPER_ADMIN สั่งได้ต่อร้าน + ช่วงวัน) คำนวณใหม่จาก payments จริง ใช้แก้กรณีข้อมูลเพี้ยน |

## 10. Notifications (Email)

| Event | ผู้รับ | MVP |
|---|---|---|
| ยืนยัน email สมัครร้าน | เจ้าของร้าน | ✅ Iter 1 |
| Invite พนักงาน / reset password | staff | ✅ Iter 1 |
| Reset password สมาชิก (สมัครด้วย email) | customer | ✅ Iter 1 |
| สรุปออเดอร์ + ลิงก์ติดตาม (ถ้ากรอก email) | guest/customer | ✅ Iter 3 |
| ใบเสร็จ (ถ้ามี email) | guest/customer | ✅ Iter 5 |
| แจ้งออเดอร์ใหม่ทาง email | ร้าน (setting, default ปิด) | ✅ Iter 4 |

- ทุก email เขียนลง `notification_outbox` **ใน transaction เดียวกับ business event** แล้ว worker ส่งทีหลัง (ไม่ส่ง SMTP ใน request)
- Retry: 1m, 5m, 30m, 2h, 12h → ครบ 5 ครั้ง = `DEAD` (แสดงใน console)
- ภาษา email = locale ของผู้รับ (staff: `users.locale`, ลูกค้า: ภาษาที่ใช้ตอนสั่ง)
