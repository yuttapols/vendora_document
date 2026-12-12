# 13 — Decision Log (ADR)

รูปแบบ: บริบท → ตัดสินใจ → ทางเลือกที่ไม่เลือก → ผลที่ตามมา · สถานะ: `Accepted` / `Superseded by ADR-x`
"ใครตัดสิน" บอกว่าเป็นการตัดสินใจของเจ้าของโปรเจกต์ หรือเป็นข้อเสนอของผู้ออกแบบที่ยังแก้ได้

---

### ADR-001 · Modular monolith บน VPS เครื่องเดียว — `Accepted` (เจ้าของโปรเจกต์)
- **บริบท**: deploy บน VPS ของตัวเอง ไม่ใช้ cloud, ทีมเล็ก, ต้องการ performance ดีและดูแลง่าย
- **ตัดสินใจ**: backend Spring Boot ก้อนเดียว แบ่งโมดูลตาม domain + ArchUnit คุมขอบเขต
- **ไม่เลือก**: microservice (เพิ่ม network hop, deploy/observability ซับซ้อน, ไม่มีประโยชน์ที่ scale นี้)
- **ผล**: แยกโมดูลออกเป็น service ภายหลังได้ถ้าจำเป็น เพราะขอบเขตชัดตั้งแต่แรก

### ADR-002 · Spring Boot API + Next.js storefront + Vite/Capacitor backoffice — `Accepted` (ผู้ออกแบบ; รอเจ้าของยืนยัน)
- **บริบท**: spec ที่แนบมาภายหลังเสนอ Next.js full-stack (Prisma + Auth.js) ซึ่งขัดกับที่ตกลงไว้ก่อนหน้า; เจ้าของยังไม่ได้เลือก และมอบให้ผู้ออกแบบตัดสิน
- **ตัดสินใจ**: คง Spring Boot เป็น backend และรับ feature/phase/quality rule ทั้งหมดจาก spec นั้น
- **เหตุผล**: (1) ต้องมี REST API เดี่ยวให้ app Capacitor (v1.1) ใช้ (2) ทีมคุ้น Spring + pattern จาก Share Money (`ApiResponse`, `ErrorCode`, JWT) (3) Redis สำหรับ rate limit/SSE fan-out/revocation (4) transaction + locking ใน JPA/Postgres ที่ทีมควบคุมได้ละเอียด
- **ไม่เลือก**: Next.js full-stack — เร็วกว่าตอนเริ่ม แต่ API สำหรับ app ต้องจัดระเบียบภายหลัง, Prisma ไม่มี tenant filter ในตัวเทียบเท่า `@TenantId`
- **ผล**: deploy 3 ส่วน (api, storefront, backoffice static) แทน 1 · **ถ้าเจ้าของเลือกกลับเป็น Next.js full-stack** เอกสาร 00–04, 08–09 ใช้ต่อได้เกือบทั้งหมด ต้องเขียน 05, 06 (Prisma), 10, 11 ใหม่

### ADR-003 · ไม่ใช้ Kafka — email ผ่าน transactional outbox ใน Postgres — `Accepted` (ผู้ออกแบบ; เจ้าของถาม)
- **บริบท**: ต้องการ notify ทาง email เท่านั้น (ไม่มี SMS)
- **ตัดสินใจ**: ตาราง `notification_outbox` เขียนใน transaction เดียวกับ event + worker `FOR UPDATE SKIP LOCKED`
- **ไม่เลือก**: Kafka (RAM 1–2 GB, ต้องดูแล, ไม่ได้ transactional กับ DB ฟรี — ยังต้องทำ outbox อยู่ดี), RabbitMQ (เหตุผลเดียวกันในระดับเบากว่า)
- **ทบทวนเมื่อ**: มี consumer หลายระบบ หรือ event > ~100/วินาทีต่อเนื่อง

### ADR-004 · Redis ใช้ revocation / rate limit / cache / pub-sub — ไม่ใช้ตรวจ JWT ทุก request — `Accepted` (ผู้ออกแบบ; เจ้าของถาม)
- **บริบท**: คำถาม "ใช้ Redis เช็ค token เพื่อไม่ต้อง login บ่อยไหม"
- **ตัดสินใจ**: JWT ตรวจในตัว; ความต่อเนื่องของ login มาจาก refresh token; Redis เก็บ `token_version` ให้ revoke ทันที + lockout + rate limit + cache เมนู + SSE fan-out
- **ผล**: Redis ล่มระบบยังทำงานได้ (fallback DB) — รายละเอียด `05` §7

### ADR-005 · Shared schema + `company_id` + Hibernate `@TenantId` + composite FK — `Accepted` (ผู้ออกแบบ; เจ้าของอนุมัติ)
- **ไม่เลือก**: schema-per-tenant (migration × N ร้าน, pool ซับซ้อน), database-per-tenant (เกินจำเป็น), Postgres RLS (ต้อง `SET` ต่อ transaction กับ pool — พิจารณาเป็นชั้นที่ 3 ภายหลัง)
- **ผล**: ต้องมี tenant isolation test บังคับ + กฎ native SQL (`08` §4)

### ADR-006 · Path-based URL `/s/{slug}` ใน MVP, subdomain ใน v1.2 — `Accepted` (เจ้าของ ผ่าน spec)
- **บริบท**: เดิมเสนอ subdomain; spec ระบุ `/s/{shopSlug}` และ `/admin`
- **ตัดสินใจ**: MVP ใช้ domain เดียว path-based → ไม่มี CORS, cert ธรรมดา, cookie first-party; backend หา tenant จาก slug ใน path อยู่แล้ว จึงเพิ่ม subdomain ได้ที่ Caddy + Next middleware โดยไม่แก้ backend
- **ผล**: QR โต๊ะใช้ `qr_token` ไม่ผูก slug → เปลี่ยนเป็น subdomain ภายหลังต้องพิมพ์ QR ใหม่ **เฉพาะถ้า** ยกเลิก path เดิม (แนะนำให้คง path เดิมไว้ redirect)

### ADR-007 · เงินเป็นสตางค์ (`BIGINT`/`long`) — `Accepted` (เจ้าของ ผ่าน spec)
- ไม่มีปัญหาทศนิยม float, คำนวณเร็ว, CHECK constraint ง่าย · ถ้ามี VAT/% ในอนาคต กำหนดกติกาปัดเศษใน ADR ใหม่

### ADR-008 · บัญชีลูกค้าผูกกับร้านเดียว — `Accepted` (เจ้าของ ผ่าน spec)
- **Superseded**: ข้อเสนอเดิมให้ใช้ identity กลางข้ามร้าน
- **ผล**: เบอร์เดียวสมัครได้หลายร้าน (คนละ account), point แยกร้านโดยธรรมชาติ, ไม่มีปัญหาความเป็นส่วนตัวข้ามร้าน

### ADR-009 · Bill เป็นหน่วยการจ่ายเงินของทั้ง 2 ประเภทร้าน — `Accepted` (ผู้ออกแบบ)
- **ตัดสินใจ**: Type A: 1 bill : 1 order, Type B: 1 bill : N order (รอบ) — payment/receipt/points ผูกกับ bill เสมอ
- **ไม่เลือก**: payment ผูกกับ order (Type A) หรือ table session (Type B) แยกกัน → logic ชำระเงินซ้ำ 2 ชุด
- **ผล**: โค้ด payment/receipt/report ชุดเดียว

### ADR-010 · ตัด stock เมื่อพนักงานรับออเดอร์ — `Accepted` (เจ้าของ ผ่าน spec "when an order is confirmed")
- **ตัดสินใจ**: ตรวจ (ไม่ตัด) ตอนสั่ง, ตัดแบบ atomic ตอน PLACED → PREPARING, คืนเมื่อยกเลิก
- **ข้อแลกเปลี่ยน**: ช่วงระหว่างสั่งกับรับ อาจมีคนสั่งเกิน stock ได้ → พนักงานเห็น error ตอนรับ แล้วยกเลิก/ติดต่อลูกค้า (ยอมรับได้สำหรับร้านเล็ก, ไม่ต้องมีระบบ reservation)

### ADR-011 · QR โต๊ะแบบถาวร + มาตรการกันสั่งจากนอกร้าน — `Accepted` (เจ้าของ ผ่าน spec)
- **ไม่เลือก**: QR ต่อการนั่ง (พิมพ์ใหม่ทุกครั้งที่เปิดโต๊ะ) — ปลอดภัยกว่าแต่ร้านต้องพิมพ์ทุกโต๊ะทุกรอบ
- **ผล**: มี setting `table_order_requires_open_bill` ให้ร้านที่ต้องการความปลอดภัยสูงเลือกได้

### ADR-012 · Precomputed `daily_sales` / `daily_product_sales` — `Accepted` (ผู้ออกแบบ)
- **บริบท**: ต้องดูยอดรายวัน/เดือน/ปีเร็วเสมอ
- **ตัดสินใจ**: อัปเดตใน transaction ของ confirm/void; รายเดือน/ปี = SUM จาก daily; มี rebuild job แก้ข้อมูลเพี้ยน
- **ไม่เลือก**: aggregate จาก orders ทุกครั้ง (ช้าลงตามอายุร้าน), materialized view (refresh ทั้งก้อน, ไม่ realtime)

### ADR-013 · SSE แทน WebSocket — `Accepted` (เจ้าของ ผ่าน spec)
- ข้อมูลไหลทางเดียว (server → client), ผ่าน HTTP ปกติ/Caddy ง่าย, reconnect ในตัว · ใช้ `fetch-event-source` เพื่อส่ง Authorization header

### ADR-014 · เก็บไฟล์บน disk ของ VPS ผ่าน `FileStorageService` — `Accepted` (ผู้ออกแบบ)
- **บริบท**: spec ระบุ local disk volume; เจ้าของไม่ต้องการ cloud
- **ผล**: ต้อง backup volume uploads ด้วย (`11` §7); interface เดียวรองรับย้ายไป S3-compatible/Cloudinary ภายหลัง

### ADR-015 · Self-host ฟอนต์/asset — `Accepted` (ผู้ออกแบบ)
- เร็วกว่า CDN ภายนอกบน HTTP/2-3 เดียวกัน, ไม่รั่ว IP ผู้ใช้ให้บุคคลที่สาม, CSP เข้มได้ (`font-src 'self'`)

### ADR-016 · Theme ร้าน = preset หรือสีหลักเดียว + สร้าง palette อัตโนมัติ — `Accepted` (เจ้าของขอให้ร้านเลือกสีได้)
- **ไม่เลือก**: ให้ร้านกำหนดทุกสี (ทำให้อ่านไม่ออก/เสียแบรนด์ง่าย)
- **ผล**: contrast ผ่าน WCAG เสมอ, เก็บแค่ 2 field
