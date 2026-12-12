# 01 — Scope & Roadmap

## 1. Versioning

- ใช้ **SemVer** กับทั้ง `vendora-api` และ `vendora-web` (version ตรงกันทุก release)
- MVP = **v1.0.0** ประกอบด้วย 6 iteration → แต่ละ iteration ปิดด้วย tag `v0.{n}.0`
- Post-MVP = `v1.{n}.0` ต่อ release, bugfix = patch (`v1.0.1`)
- Branch: `main` (deployable เสมอ) · `feature/*` · `release/v0.n` (ถ้าต้อง hotfix ระหว่าง iteration)
- DB migration ผูกกับ version: Flyway `V{n}__*.sql` ห้ามแก้ไฟล์ที่ merge แล้ว

## 2. กติกาคุม scope

1. ทุก feature ต้องอยู่ใน iteration ใด iteration หนึ่งในเอกสารนี้ — ของใหม่เข้า **Backlog** ก่อน แล้วค่อยจัดเข้า version
2. Iteration จบเมื่อ **exit criteria ครบทุกข้อ** + deploy ขึ้น SIT แล้ว demo ได้ ไม่ใช่เมื่อ "เขียนเสร็จ"
3. ห้ามเริ่ม iteration ถัดไปถ้า iteration ปัจจุบันยังมี bug ระดับ tenant leak / เงินผิด ค้างอยู่
4. ห้าม "เผื่อ" — schema เตรียม field ล่วงหน้าได้เฉพาะที่ระบุไว้ใน §5 (subscription fields)

## 3. MVP (v1.0.0) — Iterations

### Iteration 1 · v0.1.0 — Foundation

**In scope**
- Repo ทั้ง 3 + CI (build + test) + deploy skeleton ขึ้น SIT ตั้งแต่ iteration แรก
- Schema หลัก: companies, payment settings, business hours, users, customers, refresh/action tokens, audit, outbox
- Multi-tenant infra: `TenantContext`, Hibernate `@TenantId`, slug resolver, tenant isolation test harness
- Auth staff (login/refresh/logout/me/change-password/forgot-reset), JWT + refresh rotation, lockout, rate limit
- Guest session (signed cookie), customer register/login (phone หรือ email) ต่อร้าน
- **Shop onboarding**: สมัครร้าน (email verify) → wizard: ชื่อ, slug, logo, shop type, เวลาเปิด-ปิด, ช่องทางชำระเงิน, theme, ภาษา
- จัดการพนักงาน (invite ทาง email, disable)
- Console (SUPER_ADMIN) ขั้นต้น: รายการร้าน, ดู/แก้/ระงับร้าน, reset owner password, audit log
- i18n infra (th/en) ทั้ง 2 frontend, theme engine, layout shell หลังบ้านตาม `04-ui-design.md`
- Email outbox + SMTP + template (verify, invite, reset)
- Seed: demo shop Type A + Type B + บัญชี demo

**Exit criteria**
- [ ] สมัครร้านใหม่ → verify email → ผ่าน wizard → หน้า `/s/{slug}` แสดงชื่อ/logo/theme/เวลาเปิด
- [ ] Tenant isolation test: staff ร้าน A เรียก endpoint ของร้าน B ทุกกลุ่ม → ถูกปฏิเสธ (ไม่มี data รั่ว)
- [ ] Login ผิด 5 ครั้ง → lock 15 นาที, refresh token reuse → ทั้ง family ถูก revoke
- [ ] SUPER_ADMIN ระงับร้าน → staff ร้านนั้นเรียก API ไม่ได้ภายใน ≤ 60 วินาที, หน้าร้านแสดง "ปิดให้บริการ"
- [ ] สลับภาษา th/en ได้ทุกหน้า, เปลี่ยน theme แล้วหน้าร้านเปลี่ยนตาม

### Iteration 2 · v0.2.0 — Catalog & Stock

**In scope**
- หมวดหมู่ (sort, active), สินค้า (ชื่อ th/en, ราคา, รูป, รายละเอียด, available toggle)
- ตัวเลือก/ท็อปปิ้ง (option group: min/max select, ราคาบวกเพิ่ม)
- Stock: เปิด/ปิด track ต่อสินค้า, จำนวนคงเหลือ, low-stock threshold, ปรับ stock (เติม/ปรับยอด) พร้อมเหตุผล
- Stock movement ledger + หน้าประวัติ stock
- อัปโหลดรูปสินค้า (resize + strip metadata), หน้าเมนูลูกค้า (อ่านอย่างเดียว ยังสั่งไม่ได้)
- Cache เมนูใน Redis + invalidate เมื่อแก้ catalog

**Exit criteria**
- [ ] ADMIN_COMPANY เพิ่มหมวด/สินค้า/ตัวเลือก/รูป → หน้าร้านแสดงถูกต้องทั้ง th/en ภายใน ≤ 5 วินาที
- [ ] สินค้าที่ stock ≤ threshold แสดงเตือนในหลังบ้าน, stock = 0 → หน้าร้านแสดง "หมด"
- [ ] ทุกการเปลี่ยน stock มี movement record (ใคร, เมื่อไหร่, เท่าไหร่, เหตุผล)
- [ ] หน้าเมนูลูกค้า p95 < 150ms (API) บน VPS SIT

### Iteration 3 · v0.3.0 — Ordering

**In scope**
- Type A: cart → checkout (guest หรือสมาชิก) → เลือกวิธีจ่าย → order + bill + เลขคิวรายวัน
- Type B: สร้างโต๊ะ, สร้าง QR ต่อโต๊ะ (หน้าพิมพ์ QR sheet), สแกน → `/s/{slug}/t/{tableToken}` → สั่งหลายรอบรวมเป็น bill เดียว
- หน้าชำระเงินฝั่งลูกค้า: PromptPay dynamic QR, ข้อมูลบัญชี + copy, อัปโหลดสลิป, "ชำระที่เคาน์เตอร์"
- หน้าติดตามออเดอร์ (guest ผ่าน cookie/link) + live status ผ่าน SSE
- Server คำนวณยอดใหม่ทั้งหมด, validate option, เวลาเปิด-ปิด, idempotency key, rate limit การสั่ง
- Email ใบสั่งซื้อให้ลูกค้า (ถ้ากรอก email)

**Exit criteria**
- [ ] Demo Type A ครบ flow บนมือถือจริง: สั่ง → ได้ `A001` → สถานะเปลี่ยนสดเมื่อหลังบ้านกด (ยังกดผ่าน API/หน้าชั่วคราวได้)
- [ ] Demo Type B: สแกน QR โต๊ะ 2 คนจาก 2 เครื่อง สั่งคนละรอบ → รวมใน bill เดียวของโต๊ะนั้น
- [ ] ส่งราคา/ยอดปลอมจาก client → server ไม่สนใจ ใช้ราคาจาก DB
- [ ] กดสั่งซ้ำด้วย idempotency key เดิม → ได้ order เดิม ไม่เกิด order ซ้ำ
- [ ] เลขคิวไม่ซ้ำภายใต้ load 50 order พร้อมกัน และ reset เมื่อข้ามวันตามเวลาร้าน

### Iteration 4 · v0.4.0 — Back Office

**In scope**
- Live order/queue board (Type A) — SSE + เสียงแจ้งเตือนออเดอร์ใหม่
- Table board (Type B) — โต๊ะว่าง/มีบิลเปิด/ขอเช็คบิล, ยอดค้าง, รายการรอบสั่ง
- เปลี่ยนสถานะออเดอร์ (รับออเดอร์ → stock ถูกตัด, ยกเลิก → stock คืน)
- หน้า Payment confirmation: filter pending, ดูสลิป, Confirm / Reject (เหตุผล), รับเงินสด + เงินทอน
- Void payment ที่ PAID แล้ว (ADMIN_COMPANY เท่านั้น + เหตุผล)
- **Dashboard + รายงานยอดขาย สรุปรายวัน / รายเดือน / รายปี** + เลือกช่วงวันที่: ยอดรวม, จำนวนบิล, ยอดตามวิธีชำระ, สินค้าขายดี, export CSV
- **รายงาน stock**: คงเหลือปัจจุบัน, ใกล้หมด, เคลื่อนไหวเข้า-ออกตามช่วงเวลา (รายวัน/เดือน/ปี), export CSV
- ประวัติออเดอร์ / payment พร้อม search + filter

**Exit criteria**
- [ ] ออเดอร์ใหม่ขึ้น board ภายใน ≤ 2 วินาที พร้อมเสียง บนแท็บเล็ต (iPad Safari + Android Chrome)
- [ ] Confirm payment → ลูกค้าเห็น "ชำระแล้ว" สด, บันทึกผู้ยืนยัน + เวลา; Reject → ลูกค้าเห็นเหตุผลและจ่ายใหม่ได้
- [ ] ยอดรายงานรายวัน/เดือน/ปี ตรงกับผลรวมจาก payment จริง 100% (มี test reconcile)
- [ ] รายงานรายปีของร้านที่มี 50,000 บิล โหลด < 300ms
- [ ] CSV เปิดใน Excel ภาษาไทยไม่เพี้ยน (UTF-8 BOM) และกัน CSV injection

### Iteration 5 · v0.5.0 — Receipts (thermal printer friendly)

**In scope**
- หน้าพิมพ์ HTML สำหรับกระดาษ 58mm และ 80mm ผ่าน `window.print()`
  1. **ใบเสร็จรับเงิน**: ข้อมูลร้าน, รายการ, ยอดรวม, ส่วนลด point, วิธีชำระ, เวลาชำระ, ผู้ยืนยัน, เลขใบเสร็จ
  2. **ใบสั่ง / kitchen ticket**: เลขคิวหรือโต๊ะ, รายการ, ตัวเลือก, หมายเหตุ, **QR เปิดหน้าออเดอร์** ให้ลูกค้าสแกนดูรายการ
- เลขใบเสร็จ running ต่อร้านต่อปี, receipt snapshot (ไม่เปลี่ยนเมื่อแก้สินค้าภายหลัง), นับจำนวนครั้งที่พิมพ์ (reprint)
- QR sheet ของโต๊ะ (A4 หลายโต๊ะต่อหน้า) — ถ้ายังไม่ได้ทำใน Iteration 3
- ฟอนต์ไทย Sarabun สำหรับงานพิมพ์

**Exit criteria**
- [ ] พิมพ์บนเครื่อง thermal 58mm และ 80mm จริง (Chrome desktop) ภาษาไทย/สระ/วรรณยุกต์ไม่ลอย ไม่ตัดขอบ
- [ ] สแกน QR บนใบสั่ง → เปิดหน้าออเดอร์นั้นได้ (ไม่แสดงเบอร์โทรลูกค้า)
- [ ] เลขใบเสร็จไม่ซ้ำ ไม่ข้ามภายใต้ concurrent confirm

### Iteration 6 · v0.6.0 — Points

**In scope**
- ร้านตั้งอัตราสะสม (เช่น 1 point ต่อ 25 บาท) และมูลค่าแลก (เช่น 1 point = 1 บาท), เปิด/ปิด points
- สมาชิกได้ point เมื่อ bill PAID, ยกเลิก/void → หัก point คืน
- แลก point เป็นส่วนลดตอน checkout (Type A) หรือตอนเช็คบิล (Type B)
- หน้า points balance + history ของลูกค้า, หน้าสมาชิกในหลังบ้าน (ค้นหา, ปรับ point พร้อมเหตุผล)

**Exit criteria**
- [ ] จ่าย 260 บาท อัตรา 25 → ได้ 10 point (ปัดลง), void → point ถูกหักคืน
- [ ] แลก point เกินยอด bill หรือเกิน balance ไม่ได้, กดแลกซ้ำพร้อมกัน 2 แท็บไม่ทำให้ balance ติดลบ

### v1.0.0 — MVP Release (hardening)

- [ ] Load test (k6): 50 rps ผสม (เมนู/สั่ง/board) บน VPS 2 vCPU / 4 GB — p95 API < 300ms, error < 0.1%
- [ ] Backup รายวัน + **ทดสอบ restore จริง** 1 ครั้ง, runbook ใน `11-deploy.md` ใช้ได้จริง
- [ ] Security checklist ใน `08-security.md` ผ่านครบ, dependency scan ไม่มี critical
- [ ] Demo script click-through ทั้ง 2 ประเภทร้าน (ดู §6)
- [ ] Production deploy + monitoring (Uptime Kuma) + log rotation

## 4. Post-MVP

| Version | เนื้อหา |
|---|---|
| **v1.1** | หลังบ้านเป็น **app Android/iOS (Capacitor)** สำหรับแท็บเล็ต, พิมพ์ผ่าน Bluetooth/ESC-POS, push notification, auto-accept order, จอ TV แสดงคิว "Now serving", email สรุปยอดรายวันให้เจ้าของร้าน |
| **v1.2** | จองคิวล่วงหน้าตามช่วงเวลา (time slot), **subdomain ต่อร้าน** (`{slug}.{BASE_DOMAIN}`), support mode ให้ SUPER_ADMIN เข้าดูร้านแบบ read-only (audit), service charge / VAT, ใบกำกับภาษีเต็มรูป |
| **v1.3** | **Subscription + ทดลองฟรี 1 เดือน**, plan/limit, billing, หน้า pricing, แจ้งเตือนหมดอายุ |
| Later | แอปลูกค้า, หลายสาขาต่อร้าน, custom domain, stock ระดับวัตถุดิบ (recipe), coupon/โปรโมชั่น |

## 5. Out of scope (MVP) — ห้ามทำ

- ตัดเงินจริง / payment gateway / ตรวจสลิปอัตโนมัติ
- SMS / OTP (ทุกการแจ้งเตือนเป็น email)
- Subscription, billing, trial logic — **เตรียมแค่ field** `companies.plan`, `companies.status`, `companies.trial_ends_at`
- Kafka, microservice, Kubernetes
- หลายสาขา, stock ต่อ option, recipe/วัตถุดิบ
- Native app (มีแค่ PWA ใน MVP)

## 6. Demo script (ใช้ตอนปิด v1.0 — ต้องคลิกได้ครบ)

**Type A — "Vendora Coffee" (`/s/vendora-coffee`)**
1. มือถือ: เปิดหน้าร้าน → เพิ่ม "ลาเต้เย็น (หวานน้อย, +shot)" ×2 → checkout แบบ guest → เลือก PromptPay → เห็น QR ยอดพอดี → อัปโหลดสลิป
2. แท็บเล็ต (employee): เสียงเตือน → ออเดอร์ `A00x` บน board → รับออเดอร์ (stock ลด) → Payments → ดูสลิป → Confirm
3. มือถือ: สถานะเปลี่ยนเป็น "กำลังทำ" และ "ชำระแล้ว" สด → employee กด Ready → Completed → พิมพ์ใบเสร็จ 80mm
4. Admin: Reports → วันนี้ / เดือนนี้ / ปีนี้ ยอดตรง, สินค้าขายดี, export CSV; Stock report แสดงการตัด stock

**Type B — "บ้านส้มตำ" (`/s/baan-somtam`)**
1. Admin: Tables → สร้าง 6 โต๊ะ → พิมพ์ QR sheet
2. มือถือ 2 เครื่องสแกน QR โต๊ะ 3 → สั่งคนละรอบ → table board แสดงโต๊ะ 3 มี bill เปิด + ยอดรวม
3. Employee: พิมพ์ kitchen ticket → ลูกค้าสแกน QR บน ticket เห็นรายการ → เสิร์ฟ → ลูกค้ากด "เรียกเช็คบิล"
4. Employee: รับเงินสด 1,000 → ระบบแสดงเงินทอน → พิมพ์ใบเสร็จ 58mm → โต๊ะกลับเป็นว่าง
5. สมาชิก: สมัครด้วยเบอร์โทร → สั่งรอบใหม่ → จ่าย → เห็น point เพิ่ม

## 7. Backlog (ไอเดียที่ยังไม่จัดเข้า version)

- LINE notify / LINE Official Account integration
- รายงาน export PDF
- แบ่งบิลจ่ายแยกคน (split bill)
- ราคาตามช่วงเวลา (happy hour)
