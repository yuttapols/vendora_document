# 04 — UI Design

เอกสารนี้กำหนด **โครง, ระบบสี/ธีม, layout ต่อประเภทร้าน, responsive, ภาษา** — รายละเอียด visual สุดท้าย
(spacing ละเอียด, illustration, motion) เจ้าของโปรเจกต์/designer ตัดสินเองได้ ตราบที่ไม่ขัดกฎในหน้านี้

**Mockup หน้าจอ (design canvas):** https://claude.ai/artifact/KwCyyjQMGpMWmnj1vGTfVk — 48 artboard แบ่ง 5 หน้า
(Flow ภาพรวม / หลังบ้าน / หน้าลูกค้า / งานพิมพ์ & Console / Landing & States) ใช้เป็น reference ภาพประกอบ wireframe ในเอกสารนี้

## 1. Brand — Vendora

อ้างอิงจาก brand board ("Run Your Store Smarter", โลโก้ V + ตะกร้า)

| Token | Hex | ใช้ที่ |
|---|---|---|
| `brand-blue` | `#2563EB` | ปุ่มหลัก, link, active state ของ Vendora |
| `brand-teal` | `#14B8A6` | gradient คู่กับ blue, success-ish highlight, chart series 2 |
| `brand-orange` | `#F59E0B` | accent: badge แจ้งเตือน, "ขอเช็คบิล", ของที่ต้องสนใจ |
| `brand-gray` | `#64748B` | ข้อความรอง, icon เฉย ๆ |
| `brand-navy` | `#0B1E3F` | sidebar หลังบ้าน, ตัวหนังสือโลโก้, ปุ่ม primary แบบ dark (ตาม mockup "Create New Item") |
| `brand-gradient` | `linear-gradient(135deg, #2563EB 0%, #14B8A6 100%)` | splash app (landing ใช้โทนมืดม่วง/เขียวมะนาวของตัวเองตาม CARD_CASCADE_LANDING_BRIEF) |

Semantic (ทั้งระบบ ไม่เปลี่ยนตาม theme ร้าน): `success #16A34A`, `warning #F59E0B`, `danger #DC2626`, `info #0284C7`

**Typography**

| ใช้ | Font | หมายเหตุ |
|---|---|---|
| UI ละติน | **Plus Jakarta Sans** (400/500/600/700) | ใกล้เคียง mockup |
| UI ไทย | **Noto Sans Thai** (400/500/600/700) | `font-family: "Plus Jakarta Sans", "Noto Sans Thai", system-ui, sans-serif` |
| งานพิมพ์ใบเสร็จ | **Sarabun** (400/700) | อ่านชัดบน thermal, สระ/วรรณยุกต์ไม่ลอย |
| ตัวเลขเงิน/ตาราง | `font-variant-numeric: tabular-nums` | ตัวเลขเรียงตรงคอลัมน์ |

**หลังบ้านใช้ชุดของตัวเอง** (เจ้าของสั่งปรับหน้าตา 2026-12-12, token อยู่ที่ `packages/config/backoffice.css`)

| ใช้ | ค่า |
|---|---|
| สีหลัก / ไฮไลต์ | ม่วง `#5B4DF8` / เขียวมะนาว `#C4F14E` |
| พื้นหน้า / การ์ด / sidebar | `#F2F3F7` / ขาว / เกือบดำ มีทั้ง light และ dark |
| ตัวอักษร | เนื้อหา **Inter**, หัวข้อและตัวเลขใหญ่ **Plus Jakarta Sans**, เลขคิว/รหัส **JetBrains Mono**, ไทย **Noto Sans Thai** |
| มุม | การ์ด 16px, ปุ่มและช่องกรอก 10px, ป้ายเต็มวง |

ดูทุกชิ้นได้ที่ `/admin/ui-kit` ตอนรัน dev (ไม่อยู่ใน build จริง)

Self-host ฟอนต์ทั้งหมด (ไม่เรียก Google Fonts CDN — เร็วกว่าและไม่รั่ว IP ผู้ใช้), subset เฉพาะ latin + thai, `font-display: swap`

## 2. Theme ของร้าน (ADMIN_COMPANY เลือกได้)

### 2.1 หลักการ

- Brand Vendora ใช้ที่ **landing, console และหลังบ้านทั้งหมด** — คงที่
- **Theme ร้าน** มีผลกับ: storefront ทั้งหมด, หัวใบเสร็จออนไลน์ (ไม่เปลี่ยนสีหลังบ้านแล้ว ตั้งแต่ 2026-12-12)
- ADMIN_COMPANY เลือกจาก **preset** หรือ **ใส่สีหลักเอง** (color picker + hex) ใน `Settings › Theme & Language` พร้อม preview หน้าร้านสด (มือถือ + แท็บเล็ต)
- เก็บใน DB: `companies.theme_preset`, `companies.theme_primary_hex` (null = ใช้สีของ preset)

### 2.2 Preset (ทุกตัวผ่าน contrast ≥ 4.5:1 กับตัวหนังสือขาว)

| Preset | Primary | Accent | บรรยากาศ | Default ของ |
|---|---|---|---|---|
| `vendora` | `#2563EB` | `#14B8A6` | สะอาด ทันสมัย | **RETAIL_QUEUE** |
| `sunset` | `#C2410C` | `#F59E0B` | อบอุ่น เจริญอาหาร | **DINE_IN_TABLE** |
| `ocean` | `#0F766E` | `#38BDF8` | สดชื่น คาเฟ่ | |
| `berry` | `#BE123C` | `#F472B6` | ขนม/เบเกอรี่ | |
| `forest` | `#15803D` | `#A3E635` | ออร์แกนิก/สุขภาพ | |
| `plum` | `#7C3AED` | `#F59E0B` | ชานม/ร้านวัยรุ่น | |
| `charcoal` | `#334155` | `#F59E0B` | มินิมอล/พรีเมียม | |

### 2.3 การสร้าง palette จากสีเดียว (frontend `packages/ui/theme`)

```
input: primaryHex
1. แปลงเป็น OKLCH → สร้าง scale primary-50 … primary-950 (คง hue, ไล่ L)
2. on-primary = เลือก #FFFFFF หรือ #0B1E3F ตัวที่ contrast กับ primary สูงกว่า (WCAG 2.x)
3. ถ้า custom color ทำให้ทั้งสองตัวได้ contrast < 4.5 → ปรับ L ของ primary ลงทีละ 2% จนผ่าน แล้วแจ้ง admin ว่า "ปรับให้อ่านง่ายขึ้น"
4. เขียนเป็น CSS variables บน <html data-theme>:
   --primary, --primary-50..950, --on-primary, --accent, --ring
```

Backend validate แค่รูปแบบ `^#[0-9A-Fa-f]{6}$` — การคำนวณ contrast ทำที่ frontend (ฟังก์ชันเดียวใช้ร่วม storefront/backoffice)
Storefront ฝัง CSS variables ใน SSR HTML → ไม่มี "แฟลชสีผิด" ตอนโหลด

### 2.4 Dark mode

หลังบ้านและหน้าของ Vendora (landing, สมัคร) เริ่มที่ light เสมอ มีปุ่มสลับ 2 แบบ: light / dark (ไม่มี "ตาม OS") · Storefront (ทุกหน้าของร้าน) มีปุ่มสลับ light / dark และปุ่มภาษาแบบมีธง เหมือนหน้าของ Vendora ใช้ค่าเดียวกัน (cookie `vendora.dark`) · ใน dark ถ้าสีหลักของร้านกลืนกับพื้น (ต่างกันไม่ถึง 3:1) ระบบปรับปุ่มให้สว่างขึ้นเอง
(สีร้านคุมง่ายกว่า, รูปอาหารดูดีบนพื้นสว่าง)

## 3. Layout หลังบ้าน (ตาม mockup "Inventory Management")

```
┌──────────────┬───────────────────────────────────────────────────────────────────┐
│ [V] Vendora  │  ▣ Items Library            ร้าน: บ้านส้มตำ ▾     🔔3   (avatar)  │ ← top bar
│              ├───────────────────────────────────────────────────────────────────┤
│ ⌂ Dashboard  │ ┌ Categories ⊕ ┐ ┌────────────────────────────────────────────────┐│
│ ▤ Queue/Tables│ │▌ เครื่องดื่ม  │ │ (⊕ เพิ่มสินค้า)               🔍  ☰ ▦  [Filter >]││
│ ☰ Orders     │ │   10 รายการ ⋯ │ │ ▌ อาหารจานหลัก  54 รายการ                       ││
│ ฿ Payments ③ │ │▌ อาหารจานหลัก │ │ ‹ ส้มตำ │ ยำ │ ลาบ │ ต้ม │ ปิ้งย่าง ›            ││
│ ▣ Catalog  ▾ │ │   54 รายการ ⋯ │ │ # ☐ รูป  ชื่อสินค้า   หมวด   ราคา  Stock  ⋯     ││
│   • Items    │ │▌ ของหวาน      │ │ 01 ☐ [img] ส้มตำไทย  ส้มตำ  ฿60   ∞     👁 ⋯   ││
│   • Options  │ │   8 รายการ  ⋯ │ │ 02 ☑ [img] ตำปู      ส้มตำ  ฿70   12    👁 ⋯   ││
│ ▦ Stock      │ └───────────────┘ │ …                                               ││
│ ◔ Reports  ▾ │                   │ [⇩ Export CSV >]        Show [20▾] ‹ 1 2 3 4 › ││
│ 👥 Customers │                   └────────────────────────────────────────────────┘│
│ 👤 Staff     │                                                                     │
│ ⚙ Settings   │                                                                     │
│ ─────────    │                                                                     │
│ ? Help       │                                                                     │
└──────────────┴───────────────────────────────────────────────────────────────────┘
  sidebar navy                content พื้นขาว, การ์ดมุมโค้ง 12–16px, เส้นแบ่งแถวแบบ dashed อ่อน
```

องค์ประกอบ (ปรับตามที่เจ้าของสั่ง 2026-12-12 ภาพด้านบนใช้ดูโครงเท่านั้น):
- Sidebar เข้มพับได้ แบ่งเมนูเป็นกลุ่มมีหัวข้อ, เมนูย่อยมีเส้นนำซ้าย, item active มีพื้นไฮไลต์ + ไอคอนเขียวมะนาว, ล่างสุดเป็นการ์ดผู้ใช้กับเลขเวอร์ชันแอป (ออกจากระบบอยู่ที่เมนู avatar บน top bar ที่เดียว แล้วกลับไปหน้า landing)
- Top bar: ปุ่มเมนู, ค้นหาเมนู (⌘K), ภาษา (มีธงชาตินำหน้า ทุกหน้าที่สลับภาษาได้), light/dark, กระดิ่ง, avatar
- หัวหน้าเพจ (เหมือนกันทุกเมนู): breadcrumb อยู่บน ตามด้วยชื่อหน้าและคำอธิบาย 1 บรรทัด, ปุ่มของหน้าอยู่ขวา
- รายการทุกหน้าใช้การ์ดตารางเดียวกัน (จอ < 1024px เป็นรายการ) · หน้าตั้งค่า: หัวข้ออยู่ซ้าย ช่องกรอกอยู่ขวา
- Secondary panel (เช่น Categories) เป็นการ์ดซ้อนมี drag handle `⋮⋮` + จำนวน + เมนู `⋯` + แถบสีซ้ายบอก active
- Toolbar: ปุ่ม primary สีม่วงมุม 10px, search, toggle list/grid, Filter
- ตาราง: checkbox, thumbnail 56×40 มุมโค้ง, แถวที่เลือกพื้นฟ้าอ่อน, action `👁` + `⋯`, pagination + per page, Export CSV ด้านล่างซ้าย

### 3.1 เมนู sidebar แยกตามประเภทร้าน

| เมนู | RETAIL_QUEUE (A) | DINE_IN_TABLE (B) |
|---|---|---|
| Dashboard | ✅ (การ์ด: ยอดวันนี้, คิวที่รอ, pending payment, low stock) | ✅ (การ์ด: ยอดวันนี้, โต๊ะที่เปิด, ขอเช็คบิล, pending payment) |
| งานหน้าร้าน | **Queue Board** | **Table Board** + Tables (จัดการโต๊ะ/QR) |
| Orders, Payments, Catalog, Stock, Reports, Customers, Staff, Settings | ✅ | ✅ |
| Settings เฉพาะ | Queue prefix | เปิดโต๊ะต้องให้พนักงานเปิดก่อน, จำนวนโต๊ะ |

### 3.2 Queue Board (Type A) — แท็บเล็ตแนวนอน

```
┌ Queue Board ─────────────── วันนี้ 42 คิว · รอชำระ 3 ──── [🔊 เปิดเสียง] ┐
│ ใหม่ (4)            │ กำลังเตรียม (3)        │ พร้อมรับ (2)               │
│ ┌──────────────┐    │ ┌──────────────┐       │ ┌──────────────┐           │
│ │ A043   2 นาที│    │ │ A040   9 นาที│       │ │ A038  ✓ชำระแล้ว│          │
│ │ น้องมายด์     │    │ │ ลาเต้ ×2      │       │ │ [รับของแล้ว]   │          │
│ │ ฿185 ⏳รอชำระ │    │ │ [พร้อมรับ]    │       │ └──────────────┘           │
│ │ [รับออเดอร์]  │    │ └──────────────┘       │                            │
│ └──────────────┘    │                        │                            │
└──────────────────────────────────────────────────────────────────────────┘
การ์ดใหม่ขอบ --accent กระพริบ 3 ครั้ง · การ์ดเกิน 15 นาทีขึ้นเวลาเป็นสีแดง · มือถือ: แท็บแทนคอลัมน์
```

### 3.3 Table Board (Type B)

```
┌ Table Board ─────────── เปิดอยู่ 5/12 · ขอเช็คบิล 1 ───────────────────────┐
│ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐   │
│ │ โต๊ะ 1  │ │ โต๊ะ 2  │ │ โต๊ะ 3  │ │ โต๊ะ 4  │ │ โต๊ะ 5  │ │ โต๊ะ 6  │   │
│ │  ว่าง   │ │ ฿540    │ │ ฿1,280  │ │  ว่าง   │ │ ฿320    │ │  ว่าง   │   │
│ │         │ │ 🍳 2 รอบ│ │🧾ขอบิล! │ │         │ │ ⏳ใหม่ 1│ │         │   │
│ └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘ └─────────┘   │
└──────────────────────────────────────────────────────────────────────────┘
สถานะสี: ว่าง=gray-100 · มีบิล=primary-100 · มีรอบใหม่รอรับ=accent ขอบกระพริบ · ขอเช็คบิล=orange เต็มการ์ด
แตะโต๊ะ → drawer ขวา: รอบสั่งทั้งหมด + สถานะ + [รับรอบนี้] [เสิร์ฟ] [พิมพ์ ticket] [รับชำระ] [ปิดรับออเดอร์โต๊ะนี้]
```

### 3.4 Payment confirmation

```
┌ Payments  [Pending (3)] [ทั้งหมด] ── filter: วิธีชำระ ▾ วันที่ ▾ 🔍 เลขคิว/โต๊ะ ──────┐
│ A041 · PromptPay · ฿185 · 3 นาทีก่อน · 📎สลิป    → แตะ = panel ขวา                  │
│ โต๊ะ 3 · โอน · ฿1,280 · 1 นาทีก่อน · ไม่มีสลิป                                     │
├───────────────────────────────── panel ─────────────────────────────────────────────┤
│ [รูปสลิป ซูมได้]   ยอดที่ต้องได้รับ ฿185.00   บัญชีร้าน KBank ...1234                │
│ [✓ ยืนยันได้รับเงิน]      [✕ ปฏิเสธ] → เลือกเหตุผล: ยอดไม่ตรง / ไม่พบรายการ / อื่น ๆ   │
└────────────────────────────────────────────────────────────────────────────────────┘
```

### 3.5 Reports

- Tab: **รายวัน · รายเดือน · รายปี · กำหนดช่วงเอง**
- KPI cards: ยอดสุทธิ, จำนวนบิล, ยอดเฉลี่ย/บิล, ส่วนลด point
- กราฟแท่งยอดขายตามช่วง (1 series, สี `--primary`), donut ตามวิธีชำระ (เงินสด/PromptPay/โอน), ตารางสินค้าขายดี top 10
- Stock report: ตาราง สินค้า | ยกมา | เข้า | ออก | คงเหลือ + filter low stock
- ปุ่ม Export CSV ทุกตาราง

## 4. Storefront — แยกตามประเภทร้าน

### 4.1 Type A — หน้าร้าน (มือถือ)

```
┌──────────────────────────┐
│ [logo] Vendora Coffee  🌐TH│  ← header สี --primary, ปุ่มภาษา
│ เปิดอยู่ · ปิด 20:00       │
├──────────────────────────┤
│ [กาแฟ][ชา][เบเกอรี่][...] │  ← chip sticky, active = --primary
├──────────────────────────┤
│ ┌────┐ ลาเต้เย็น          │
│ │img │ ฿65        [ + ]   │  ← แตะทั้งแถวเปิด bottom sheet
│ └────┘                    │
│ ┌────┐ ครัวซองต์   หมด    │
│ └────┘                    │
├──────────────────────────┤
│ 🛒 ดูตะกร้า · 3 · ฿185  ▶ │  ← floating bar สี --primary (แสดงเมื่อมีของ)
└──────────────────────────┘
```

หน้าติดตาม (Type A): เลขคิวใหญ่กลางจอ (font 64px), step bar 4 ขั้น, กล่องชำระเงินด้านล่าง, ปุ่ม "บันทึกลิงก์/แชร์"

### 4.2 Type B — หน้าโต๊ะ (มือถือ)

```
┌──────────────────────────┐
│ บ้านส้มตำ         🌐TH    │
│ 🍽 โต๊ะ 5 · ยอดสะสม ฿320  │  ← แถบโต๊ะ สี --accent อ่อน, แตะดูบิล
├──────────────────────────┤
│ [ส้มตำ][ยำ][ลาบ][เครื่องดื่ม]│
│ … grid 2 คอลัมน์ รูปใหญ่  │  ← ร้านอาหารใช้ grid รูปเด่น (Type A ใช้ list)
├──────────────────────────┤
│ 🛒 ส่งออเดอร์ · 2 · ฿130 ▶│
└──────────────────────────┘
หน้าบิลโต๊ะ: รอบที่ 1 ✓เสิร์ฟแล้ว / รอบที่ 2 🍳กำลังทำ … [สั่งเพิ่ม] [🧾 เรียกเช็คบิล]
```

| ความต่าง | Type A | Type B |
|---|---|---|
| รายการสินค้า default | List (รูปเล็ก, อ่านเร็ว) | Grid 2 คอลัมน์ (รูปใหญ่) |
| ปุ่มหลักตะกร้า | "สั่งและชำระเงิน" | "ส่งออเดอร์" (จ่ายทีหลัง) |
| ข้อมูลผู้สั่ง | ชื่อเล่นบังคับ | ไม่ต้อง |
| หน้าหลังสั่ง | เลขคิว + สถานะ + ชำระ | บิลโต๊ะรวมทุกรอบ + เรียกเช็คบิล |
| Theme default | `vendora` | `sunset` |

### 4.3 แท็บเล็ต / desktop (storefront)

≥ 768px: เมนูกลาง + ตะกร้าเป็น side panel ขวาค้างไว้ · ≥ 1024px: หมวดหมู่เป็น sidebar ซ้าย

## 5. Responsive

| Breakpoint | ความกว้าง | หลังบ้าน | Storefront |
|---|---|---|---|
| base | < 640 | sidebar เป็น drawer (☰) + **bottom nav 4 เมนูหลัก** (Board, Orders, Payments, More); ตาราง → การ์ดรายการ | 1 คอลัมน์, bottom sheet |
| `sm` | ≥ 640 | เหมือน base | grid 2 คอลัมน์ |
| `md` | ≥ 768 | **แท็บเล็ตแนวตั้ง**: sidebar เป็น icon rail 72px, secondary panel → chip แนวนอน | ตะกร้า side panel |
| `lg` | ≥ 1024 | **แท็บเล็ตแนวนอน**: sidebar ยังเป็น icon rail, board 3 คอลัมน์ | หมวดหมู่ sidebar |
| `xl` | ≥ 1280 | **desktop**: sidebar เต็ม 260px (พับได้), ตารางแสดงทุกคอลัมน์ | content max-width 1200 |

กฎ:
- Touch target ≥ 44×44px (ปุ่มบน board ≥ 48px — พนักงานกดด้วยนิ้วระหว่างทำงาน)
- ตารางบนจอเล็ก: ซ่อนคอลัมน์รอง ไม่ใช้ horizontal scroll เป็นทางหลัก
- ทดสอบอย่างน้อย: iPhone SE (375), iPhone 15 (393), iPad 10th (820×1180 ทั้ง 2 แนว), Android tablet 800×1280, desktop 1440
- Backoffice เป็น **PWA**: manifest + service worker (cache เฉพาะ app shell), ติดตั้งลงหน้าจอแท็บเล็ตได้, ใช้ Wake Lock API กันจอดับบนหน้า board

## 6. ภาษา (i18n)

- รองรับ **ไทย (`th`, default) และ อังกฤษ (`en`)** ทั้ง storefront, backoffice, console, email, error message
- UI string: backoffice ใช้ `i18next` + `react-i18next`, storefront ใช้ `next-intl` — ไฟล์แปลเป็น JSON แยก namespace ต่อหน้า, key ภาษาอังกฤษแบบ `orders.status.preparing`
- **ห้าม hardcode ข้อความในคอมโพเนนต์** (ESLint rule `i18next/no-literal-string` สำหรับ JSX)
- ภาษาที่เลือก: landing/สมัครร้าน → เริ่มที่ไทยเสมอ (ไม่ดูภาษาของ browser); หน้าร้าน → เริ่มที่ `companies.default_locale`; เปลี่ยนด้วยปุ่ม 🌐 เก็บใน cookie `NEXT_LOCALE`; backoffice → ไทยจนกว่าจะ login แล้วตาม `users.locale`
- **เนื้อหาของร้าน** (ชื่อหมวด/สินค้า/ตัวเลือก/รายละเอียด) มี field `_en` optional → ถ้าว่างแสดงภาษาไทย
- Backend: `Accept-Language` → `displayMessage` ของ error แปลตามภาษา (`messages_th.properties`, `messages_en.properties`)
- รูปแบบ: เงิน `Intl.NumberFormat(locale, { style: 'currency', currency: 'THB' })` → `฿1,280.00`; วันที่ไทยใช้ปี พ.ศ. ในการแสดงผล (`th-TH-u-ca-buddhist`) แต่ API ส่ง ISO-8601 เสมอ; เวลาแสดงตาม timezone ร้าน

## 7. งานพิมพ์ (Receipt / Ticket / QR sheet)

```
80mm (≈ 72mm พิมพ์ได้)            58mm (≈ 48mm พิมพ์ได้)
┌──────────────────────┐          ┌────────────────┐
│     [logo ขาวดำ]      │          │   บ้านส้มตำ     │
│      บ้านส้มตำ        │          │ ใบเสร็จรับเงิน   │
│ โทร 08x-xxx-xxxx      │          │ 2026-000123    │
│ ใบเสร็จรับเงิน          │          │ โต๊ะ 3          │
│ เลขที่ 2026-000123     │          │ ส้มตำไทย ×2 120 │
│ 12/12/2569 18:42      │          │  + ไม่เผ็ด       │
│ โต๊ะ 3                │          │ ...            │
│──────────────────────│          │ รวม      1,280 │
│ ส้มตำไทย      ×2  120.00│          │ เงินสด   1,500 │
│   + ไม่เผ็ด             │          │ ทอน       220 │
│ ...                   │          │ ผู้รับ: น้องเอ   │
│──────────────────────│          └────────────────┘
│ รวม           1,280.00│
│ ส่วนลด point    -20.00│
│ สุทธิ          1,260.00│
│ เงินสด 1,500 ทอน 240  │
│ ผู้รับเงิน: น้องเอ       │
│ {receipt_footer}      │
└──────────────────────┘
```

- CSS: `@page { size: 80mm auto; margin: 0 }` (หรือ 58mm ตาม setting `receipt_paper_width`), body ขาวดำล้วน, ฟอนต์ Sarabun 12–13px (58mm: 11px), ไม่มีรูปพื้นหลัง
- Kitchen ticket: เลขคิว/ชื่อโต๊ะตัวใหญ่ 28px, รายการ + ตัวเลือก + หมายเหตุ ตัวหนา, **QR 30mm** ลิงก์หน้าออเดอร์, ไม่มีราคา (setting เปิดให้แสดงได้)
- QR sheet โต๊ะ (A4): grid 2×3 ต่อหน้า, ชื่อร้าน + "โต๊ะ X" + QR 60mm + "สแกนเพื่อสั่งอาหาร / Scan to order", ใช้สี theme ร้านได้
- เครื่องประจำร้าน: แนะนำ Chrome + flag `--kiosk-printing` เพื่อพิมพ์ทันทีไม่มี dialog (เขียนไว้ในคู่มือร้าน)
- QR สร้างฝั่ง client ด้วย `qrcode` (SVG) — ไม่ต้องยิง API

## 8. Component Library

- **shadcn/ui** (Radix + Tailwind v4) อยู่ใน `packages/ui` ใช้ร่วม 2 แอป: Button, Input, Select, Dialog, Sheet (bottom sheet/drawer), Tabs, Table (TanStack Table), Badge, Toast (sonner), Skeleton, Command (search), DatePicker
- Icon: **lucide-react** ชุดเดียวทั้งระบบ
- Chart: **Recharts** (backoffice เท่านั้น — ไม่โหลดใน storefront)
- Empty state ทุกหน้ามีข้อความ + ปุ่ม action ถัดไป ("ยังไม่มีสินค้า → เพิ่มสินค้าแรก")
- Loading: skeleton ไม่ใช้ spinner เต็มหน้า; ปุ่มที่ยิง API ต้อง disable + spinner ในปุ่ม กันกดซ้ำ

## 9. Accessibility ขั้นต่ำ

- Contrast ข้อความ ≥ 4.5:1 (ระบบ theme บังคับ), focus ring มองเห็นได้ (`--ring`)
- ทุก icon-only button มี `aria-label` (แปลตามภาษา)
- สถานะไม่สื่อด้วยสีอย่างเดียว — มี icon/ข้อความกำกับเสมอ (สำคัญกับ board)
- เสียงแจ้งเตือนต้องมีปุ่มเปิด (browser บล็อก autoplay จนกว่าผู้ใช้จะแตะ 1 ครั้ง) + มี visual cue คู่กันเสมอ

## 10. Performance budget (frontend)

| หน้า | Budget |
|---|---|
| Storefront เมนู (4G กลาง, มือถือกลาง) | LCP < 2.0s, JS ≤ 120 KB gz (first load), CLS < 0.05 |
| Backoffice first load | ≤ 300 KB gz JS (route-based code splitting; Recharts/console lazy) |
| รูปสินค้า | `next/image` / `<img srcset>` ขนาด 400/800/1200, `loading="lazy"` นอก viewport แรก |
