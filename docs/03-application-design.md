# 03 — Application Design

## 1. ภาพรวมระบบในมุมผู้ใช้

```mermaid
flowchart LR
    subgraph Public["Storefront (Next.js) — /s/{slug}"]
      G[Guest / Customer]
    end
    subgraph BO["Backoffice (Vite SPA / PWA → Capacitor app) — /admin"]
      AC[ADMIN_COMPANY]
      EM[EMPLOYEE]
      SA["SUPER_ADMIN — /admin/console"]
    end
    G -- สั่ง / จ่าย / ติดตาม --> API[(Vendora API)]
    AC -- ตั้งค่า / สินค้า / รายงาน --> API
    EM -- board / ยืนยันเงิน / พิมพ์ --> API
    SA -- จัดการทุกร้าน --> API
    API -- SSE events --> BO
    API -- SSE status --> Public
    API -- email (outbox) --> Mail[(SMTP)]
```

| พื้นที่ | URL | ผู้ใช้ | อุปกรณ์หลัก |
|---|---|---|---|
| Landing + สมัครร้าน | `/`, `/signup` | เจ้าของร้านใหม่ | desktop / มือถือ |
| Storefront | `/s/{slug}`, `/s/{slug}/t/{tableToken}`, `/s/{slug}/o/{publicToken}` | Guest / Customer | **มือถือ** (mobile-first) |
| Backoffice | `/admin/*` | ADMIN_COMPANY, EMPLOYEE | **แท็บเล็ต** (iPad ที่เคาน์เตอร์), desktop, มือถือ |
| Console | `/admin/console/*` | SUPER_ADMIN | desktop |
| API | `/api/v1/*` | ทุก frontend + app (อนาคต) | — |

## 2. User Journeys

### 2.1 เจ้าของร้านสมัครและเปิดร้าน (Iteration 1)

```
/signup  → กรอก email, password, ชื่อร้าน, slug (เช็คว่าว่างแบบ realtime), เลือกประเภทร้าน [A | B]
         → email ยืนยัน → คลิกลิงก์ → /admin/onboarding (wizard 5 ขั้น)
            1. ข้อมูลร้าน: logo, เบอร์, ที่อยู่, ภาษาหลัก (th/en)
            2. เวลาเปิด-ปิด 7 วัน
            3. ช่องทางชำระเงิน: เงินสด / PromptPay ID / บัญชีธนาคาร / อนุญาตแนบสลิป
            4. Theme: เลือก preset หรือสีหลักเอง (preview หน้าร้านสด)
            5. (A) ตั้ง prefix คิว  | (B) สร้างโต๊ะเริ่มต้น N โต๊ะ
         → Publish → ไปหน้า /admin/settings/qr: QR หน้าร้าน (ลิงก์ /s/{slug}) + copy ลิงก์ / ดาวน์โหลด PNG / พิมพ์ป้าย A4 2 ภาษา
           (เฉพาะ ADMIN_COMPANY, เปิดดูได้ตลอด, ร้านยังไม่เปิดก็สร้างได้แต่มีคำเตือน)
```

### 2.2 Guest สั่ง — Type A

```
สแกน QR หน้าร้าน / เปิดลิงก์ → /s/{slug}
 → เลือกหมวด (chip แนวนอน sticky) → แตะสินค้า → bottom sheet: ตัวเลือก, จำนวน, หมายเหตุ → เพิ่มลงตะกร้า
 → ตะกร้า (floating bar "ดูตะกร้า · 3 รายการ · ฿185") → Checkout
 → ชื่อเล่น (บังคับ), เบอร์/email (optional), [ใช้ point ถ้า login] → เลือกวิธีจ่าย
 → ยืนยัน → /s/{slug}/o/{publicToken}
     ┌ เลขคิวใหญ่ A012
     ├ สถานะ: ได้รับแล้ว → กำลังเตรียม → พร้อมรับ → เสร็จสิ้น (สด)
     └ การชำระ: [PromptPay QR + แนบสลิป] / [บัญชี + copy + แนบสลิป] / [ชำระที่เคาน์เตอร์]
```

### 2.3 ลูกค้าสั่ง — Type B

```
สแกน QR บนโต๊ะ → /s/{slug}/t/{tableToken}   (header: "โต๊ะ 5")
 → เมนู (เหมือน Type A) → ตะกร้า → "ส่งออเดอร์" (ไม่ต้องกรอกชื่อ, ไม่เลือกวิธีจ่ายตอนนี้)
 → หน้าโต๊ะ: รายการทุกรอบของโต๊ะนี้ + สถานะต่อรอบ + ยอดรวมสะสม
 → สั่งเพิ่มได้เรื่อย ๆ → "เรียกเช็คบิล" → เลือกวิธีจ่าย (PromptPay/โอน แนบสลิปได้ หรือรอพนักงาน)
 → พนักงานยืนยัน → หน้าแสดง "ชำระแล้ว ขอบคุณ" + ลิงก์ใบเสร็จ
```

### 2.4 พนักงานที่เคาน์เตอร์ (แท็บเล็ต)

```
Type A: Queue Board (kanban) ─ ใหม่ │ กำลังเตรียม │ พร้อมรับ ─ เสียงเตือนเมื่อมีออเดอร์ใหม่
        แตะการ์ด → รายละเอียด → [รับออเดอร์] [ยกเลิก] [พิมพ์ใบสั่ง] → [พร้อม] → [รับของแล้ว]
Type B: Table Board (grid โต๊ะ) ─ สี: ว่าง / มีบิล / รอครัว / ขอเช็คบิล
        แตะโต๊ะ → รอบสั่ง + สถานะ → [รับรอบนี้] [เสิร์ฟแล้ว] [พิมพ์ ticket] → [รับชำระ]
ทั้งคู่: Payments (badge จำนวน pending) → ดูสลิป → [ยืนยัน] / [ปฏิเสธ + เหตุผล]
        รับเงินสด: กรอกเงินที่รับ (ปุ่มลัด ฿100/500/1000/พอดี) → เห็นเงินทอน → ยืนยัน → พิมพ์ใบเสร็จ
```

### 2.5 SUPER_ADMIN

```
/admin/console → Dashboard (จำนวนร้าน active/suspended, ร้านใหม่สัปดาห์นี้, ยอดรวมแพลตฟอร์มวันนี้, outbox DEAD)
 → Shops (ค้นหา/กรอง ประเภท/สถานะ) → Shop detail: โปรไฟล์, staff, ยอดขายสรุป, [ระงับ] [เปิด] [reset owner password]
 → Platform users, Audit log, System (health, outbox queue, rebuild daily sales)
```

## 3. Screen Inventory

ตัวย่อสิทธิ์: **SA** = SUPER_ADMIN, **AC** = ADMIN_COMPANY, **EM** = EMPLOYEE, **C** = customer (สมาชิก), **G** = guest

### 3.1 Storefront (`apps/storefront`)

| Route | หน้าจอ | ใคร | ประเภทร้าน | Iter |
|---|---|---|---|---|
| `/s/{slug}` | หน้าร้าน + เมนู | G, C | A, B (B แสดงเมนูอย่างเดียว ไม่มีปุ่มสั่ง ถ้าไม่ได้มาจาก QR โต๊ะ) | 1–2 |
| `/s/{slug}/cart` | ตะกร้า (มือถือ: เต็มจอ / แท็บเล็ต: side panel) | G, C | A, B | 3 |
| `/s/{slug}/checkout` | ข้อมูลผู้สั่ง + วิธีจ่าย + point | G, C | A | 3 |
| `/s/{slug}/o/{publicToken}` | ติดตามออเดอร์ + ชำระเงิน | G, C | A, B | 3 |
| `/s/{slug}/t/{tableToken}` | เมนูของโต๊ะ + สรุปบิลโต๊ะ | G, C | B | 3 |
| `/s/{slug}/t/{tableToken}/bill` | เช็คบิล + วิธีจ่าย | G, C | B | 3 |
| `/s/{slug}/receipt/{publicToken}` | ใบเสร็จ (ดูออนไลน์) | G, C | A, B | 5 |
| `/s/{slug}/orders` | ออเดอร์ของฉัน (guest: จาก cookie, member: ทั้งหมด) | G, C | A, B | 3 |
| `/s/{slug}/login`, `/register` | สมาชิก | G | A, B | 1 |
| `/s/{slug}/me/points` | point + ประวัติ | C | A, B | 6 |

### 3.2 Backoffice (`apps/backoffice`, base `/admin`)

| Route | หน้าจอ | SA | AC | EM | ประเภทร้าน | Iter |
|---|---|---|---|---|---|---|
| `/admin/login`, `/forgot`, `/reset`, `/invite/accept` | Auth | ✅ | ✅ | ✅ | — | 1 |
| `/admin/onboarding` | Wizard เปิดร้าน | | ✅ | | A, B | 1 |
| `/admin` | Dashboard (วันนี้: ยอด, บิล, pending payment, low stock) | | ✅ | ✅ (ไม่เห็นยอดเงินถ้าร้านปิดสิทธิ์) | A, B | 4 |
| `/admin/queue` | Queue board | | ✅ | ✅ | A | 4 |
| `/admin/tables` | Table board | | ✅ | ✅ | B | 4 |
| `/admin/tables/manage` | สร้าง/แก้โต๊ะ, regenerate QR, พิมพ์ QR sheet | | ✅ | | B | 3 |
| `/admin/orders` | ประวัติออเดอร์ + filter | | ✅ | ✅ | A, B | 4 |
| `/admin/payments` | ยืนยันชำระ (tab: Pending / ทั้งหมด) | | ✅ | ✅ | A, B | 4 |
| `/admin/catalog` | Items library (หมวด + ตารางสินค้า — layout ตาม mockup) | | ✅ | 👁 | A, B | 2 |
| `/admin/catalog/items/{id}` | ฟอร์มสินค้า + option groups | | ✅ | | A, B | 2 |
| `/admin/stock` | Stock control: คงเหลือ, low stock, ปรับ stock | | ✅ | ✅ (ถ้า `employee_can_adjust_stock`) | A, B | 2 |
| `/admin/stock/movements` | ประวัติเคลื่อนไหว stock | | ✅ | 👁 | A, B | 2 |
| `/admin/reports/sales` | ยอดขาย รายวัน/เดือน/ปี + ช่วงวัน + CSV | | ✅ | | A, B | 4 |
| `/admin/reports/stock` | รายงาน stock เข้า-ออก + CSV | | ✅ | | A, B | 4 |
| `/admin/customers` | สมาชิก + ปรับ point | | ✅ | 👁 | A, B | 6 |
| `/admin/staff` | พนักงาน: invite, role, disable | | ✅ | | A, B | 1 |
| `/admin/settings/*` | ร้าน, เวลาเปิด, ชำระเงิน, theme & ภาษา, QR หน้าร้าน (`/admin/settings/qr`), ใบเสร็จ, point, ออเดอร์ | | ✅ | | A, B | 1–6 |
| `/admin/print/receipt/{billId}` | หน้าพิมพ์ใบเสร็จ 58/80mm | | ✅ | ✅ | A, B | 5 |
| `/admin/print/ticket/{orderId}` | หน้าพิมพ์ใบสั่ง/kitchen ticket | | ✅ | ✅ | A, B | 5 |
| `/admin/print/tables` | QR sheet A4 | | ✅ | | B | 3 |
| `/admin/console/*` | Console (dashboard, shops, users, audit, system) | ✅ | | | — | 1 |
| `/admin/profile` | โปรไฟล์ + เปลี่ยนรหัส + ภาษา | ✅ | ✅ | ✅ | — | 1 |

👁 = ดูอย่างเดียว

## 4. Permission Matrix (สรุปจาก API — source of truth อยู่ที่ `07-api-specification.md`)

| ความสามารถ | SA | AC | EM | C | G |
|---|---|---|---|---|---|
| จัดการร้านทุกร้าน / ระงับร้าน | ✅ | | | | |
| ตั้งค่าร้าน, theme, ชำระเงิน, พนักงาน | | ✅ | | | |
| จัดการสินค้า/หมวด/ตัวเลือก/โต๊ะ | | ✅ | | | |
| ปรับ stock | | ✅ | ⚙️ | | |
| ดู board, เปลี่ยนสถานะออเดอร์ | | ✅ | ✅ | | |
| ยืนยัน/ปฏิเสธ payment, รับเงินสด | | ✅ | ✅ | | |
| Void payment ที่ PAID | | ✅ | | | |
| ดูรายงานยอดขาย | | ✅ | ⚙️ | | |
| สั่งอาหาร / แจ้งชำระ / แนบสลิป | | | | ✅ | ✅ |
| ดู point / ประวัติ | | | | ✅ | (เฉพาะ cookie) |

⚙️ = ร้านเปิด/ปิดได้ใน settings (`employee_can_adjust_stock`, `employee_can_view_reports` — default ปิดทั้งคู่)

> SUPER_ADMIN **ไม่มีสิทธิ์ทำรายการแทนร้าน** ใน MVP (ไม่ confirm payment / ไม่แก้สินค้า) — ดู/จัดการระดับร้าน
> เท่านั้น เพื่อให้ audit ชัดว่าใครทำอะไรในร้าน; support mode แบบ read-only อยู่ v1.2

## 5. Realtime Events (SSE)

| Event | ส่งให้ | Payload สำคัญ | ผลใน UI |
|---|---|---|---|
| `order.placed` | staff ร้าน | orderId, queueNo/tableName, itemsCount, total | การ์ดใหม่ + **เสียง** + badge |
| `order.status_changed` | staff ร้าน, ลูกค้าเจ้าของ order | orderId, status | ย้ายคอลัมน์ / step bar ลูกค้า |
| `payment.submitted` | staff ร้าน | paymentId, billId, method, hasSlip | badge Payments + เสียงเบา |
| `payment.confirmed` / `payment.rejected` | staff ร้าน, ลูกค้า | billId, status, reason | ลูกค้าเห็นผลทันที |
| `bill.requested` | staff ร้าน | billId, tableName | โต๊ะกระพริบ "ขอเช็คบิล" |
| `bill.closed` | staff ร้าน | billId, tableId | โต๊ะกลับเป็นว่าง |
| `stock.low` | staff ร้าน | productId, qty | toast |

Event ไม่ใช่ source of truth — client ที่ reconnect ต้อง refetch ข้อมูลหน้าปัจจุบันเสมอ (ดู `05` §Realtime)

## 6. Offline / เครือข่ายไม่ดี

- Storefront: ตะกร้าเก็บใน `localStorage` ต่อร้าน; ปุ่มสั่งส่ง `Idempotency-Key` ที่สร้างครั้งเดียวต่อการกด checkout → retry ปลอดภัย
- Backoffice: แสดง banner "การเชื่อมต่อขาดหาย" เมื่อ SSE หลุด > 5 วินาที, reconnect แบบ backoff (1, 2, 5, 10, 30 วิ) แล้ว refetch
- ไม่รองรับการทำงาน offline เต็มรูปแบบ (ไม่มี offline queue) ใน MVP
