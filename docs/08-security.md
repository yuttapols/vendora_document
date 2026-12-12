# 08 — Security

## 1. Threat Model (สิ่งที่ต้องกันเป็นอันดับแรก)

| # | ภัย | ผลกระทบ | การป้องกันหลัก |
|---|---|---|---|
| T1 | **ข้อมูลรั่วข้ามร้าน** (IDOR ข้าม tenant) | ร้ายแรงสุด — เสียความเชื่อมั่นทั้งแพลตฟอร์ม | `@TenantId`, composite FK, tenant isolation test ทุก endpoint, ตอบ 404 |
| T2 | ปลอมยอด/ราคา/stock จาก client | ร้านเสียเงิน | server คำนวณทุกอย่าง, DTO ไม่มี field ราคา, CHECK constraint ใน DB |
| T3 | ยืนยันการชำระโดยไม่มีสิทธิ์ | ร้านเสียเงิน | เฉพาะ EM/AC ของร้าน, audit log, optimistic lock |
| T4 | ยึดบัญชี staff (brute force, token ถูกขโมย) | ควบคุมร้าน | bcrypt, lockout, rate limit, access 15 นาที, refresh rotation + reuse detection, revoke ทันที |
| T5 | Injection (SQL, XSS, template, CSV, path) | ข้อมูลรั่ว/เสียหาย | §5 |
| T6 | สแปมออเดอร์ / QR โต๊ะถูกใช้จากข้างนอก | ร้านวุ่นวาย, stock เพี้ยน | rate limit, idempotency, ปิดรับออเดอร์ต่อโต๊ะ, regenerate QR, open-bill mode |
| T7 | อัปโหลดไฟล์อันตราย | RCE/XSS | magic bytes, re-encode, ชื่อไฟล์สุ่ม, ไม่เสิร์ฟจาก path ที่ execute ได้ |
| T8 | ข้อมูลส่วนตัว (สลิป, เบอร์, เลขบัญชี) รั่ว | PDPA | สลิป private, mask ใน log/UI, เข้าถึงตาม role |
| T9 | VPS ถูกเจาะ / DB หาย | ทั้งระบบ | firewall, SSH key only, DB/Redis ไม่ expose, backup offsite + ทดสอบ restore |

## 2. Authentication

- Password: `DelegatingPasswordEncoder` default `bcrypt` cost 12 (รองรับเปลี่ยนเป็น argon2 ภายหลังโดย re-hash ตอน login)
- Policy: 8–72 ตัว (bcrypt จำกัด 72 bytes), ต้องมีตัวอักษร + ตัวเลข, เช็คกับรายการรหัสยอดนิยม top 10k (ไฟล์ใน resources)
- Lockout (Redis): 5 ครั้งผิด/บัญชี → 15 นาที; 20 ครั้ง/IP/15 นาที → block IP นั้นจาก login
- ข้อความ login ผิดเหมือนกันทุกกรณี: `ER-001-001 INVALID_CREDENTIALS` (ไม่บอกว่า email มีหรือไม่)
- JWT: HS256, secret ≥ 256 bit จาก env, `kid` รองรับ rotate (เก็บ 2 key: current + previous), ตรวจ `iss`, `aud`, `exp`, `typ`, `tv`
- `JwtSecretGuard`: profile ≠ `dev` แล้วใช้ secret default/สั้นกว่า 32 bytes → **app ไม่ start**
- Refresh token: random 256-bit, เก็บแค่ SHA-256, rotation ทุกครั้ง, reuse → revoke ทั้ง family + token_version++
- Cookie: `rt` → `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth` (staff) / `Path=/api/v1/customer` (customer); `vg` → `HttpOnly; Secure; SameSite=Lax`

## 3. Authorization

1. **Filter level**: path group → `typ` + role ที่อนุญาต (`/admin/**` STAFF ของร้าน, `/console/**` SUPER_ADMIN, `/customer/**` CUSTOMER)
2. **Method level**: `@PreAuthorize("hasAnyRole('ADMIN_COMPANY','EMPLOYEE')")` ทุก controller method — ไม่มี method ไหนไม่มี annotation (ArchUnit ตรวจ)
3. **Service level**: ownership / tenant / setting-based permission (`employee_can_adjust_stock`) / state rule — **ห้ามพึ่ง 1–2 อย่างเดียว**
4. Customer เข้าถึง bill ได้เมื่อ: `bill.customer_id == sub` หรือ cookie `vg` ตรง `guest_id` หรือรู้ `public_token`
5. SUPER_ADMIN ทำ action ในร้านไม่ได้ (ไม่มี role ร้าน) — console endpoint แยกชัด, ทุก action ลง audit

## 4. Tenant Isolation — กฎบังคับ

- ทุก entity ร้าน extends `TenantScopedEntity` (ArchUnit: entity ที่มี field `companyId` ต้อง extends class นี้)
- `companyId` **ไม่รับจาก request body/query เด็ดขาด** (ยกเว้น console ที่มาจาก path + SUPER_ADMIN)
- Native SQL / `JdbcClient` ต้องมี `company_id = :companyId` — ArchUnit/custom test สแกน string SQL ใน repository ของโมดูลร้าน
- Redis key ข้อมูลร้านต้องขึ้นต้น `c:{cid}:`; file path ต้องขึ้นต้น `{cid}/`
- ทุก PR ที่เพิ่ม endpoint ต้องเพิ่มเคสใน `TenantIsolationTest` (test fail ถ้าลืม — `05` §4.4)

## 5. Injection Prevention

| ประเภท | กฎ |
|---|---|
| **SQL** | JPA method/`@Query` แบบ named parameter หรือ `JdbcClient` `.param()` เท่านั้น — **ห้ามต่อ string SQL**; dynamic sort/filter ใช้ whitelist map (`"createdAt" → "o.placed_at"`) ไม่เอาชื่อ column จาก client ไปใส่ตรง ๆ; `LIKE` ต้อง escape `% _ \` |
| **XSS** | React escape อัตโนมัติ — **ห้าม `dangerouslySetInnerHTML`** (ESLint error); ข้อความที่ร้านกรอก (ชื่อ, footer, description) แสดงเป็น text เท่านั้น ไม่รองรับ HTML/Markdown ใน MVP; CSP ตาม §8 |
| **Template (email)** | Thymeleaf `th:text` เท่านั้น ห้าม `th:utext` กับข้อมูลผู้ใช้; ไม่ประกอบ template จาก string ผู้ใช้ |
| **Header / email injection** | validate email ด้วย Bean Validation + ปฏิเสธ `\r \n`; subject ไม่ใส่ข้อมูลผู้ใช้ดิบ |
| **CSV injection** | prefix `'` เมื่อค่าขึ้นต้น `= + - @ \t \r` (BR-RP5) |
| **Path traversal** | ชื่อไฟล์ = UUID ที่ server สร้าง, ไม่ใช้ชื่อไฟล์จาก client ใน path; `loadPrivate` normalize + ตรวจว่าอยู่ใต้ root + prefix `{cid}/` |
| **Log injection** | Logback JSON encoder (escape อัตโนมัติ), ไม่ log body ดิบ |
| **Mass assignment** | controller รับ DTO record เฉพาะ field ที่แก้ได้ — ห้าม bind entity, ห้าม `BeanUtils.copyProperties` จาก request |
| **Deserialization** | Jackson ไม่เปิด default typing, ปฏิเสธ unknown properties ใน DTO สำคัญ (`FAIL_ON_UNKNOWN_PROPERTIES` สำหรับ order/payment) |
| **SSRF** | backend ไม่ fetch URL ที่ผู้ใช้ส่งมา (ไม่มี feature นี้ใน MVP) — ถ้าจะมี ต้องผ่าน ADR |
| **ReDoS** | regex validation ทุกตัว anchored และไม่มี nested quantifier; จำกัดความยาว input ก่อน regex |

## 6. Input Validation

- **ทุกกฎที่ frontend ตรวจ ต้องตรวจซ้ำที่ backend** — frontend ตรวจเพื่อ UX เท่านั้น backend คือผู้ตัดสินสุดท้าย
- **Shape** ด้วย Bean Validation ที่ DTO (`@NotBlank`, `@Size`, `@Pattern`, `@Min/@Max`, `@Email`) ข้อความมาจาก `app_messages` (`validation.*`) ตาม `Accept-Language`
- **Business** ที่ service (unique, ownership, state, stock)
- **DB constraint** เป็นด่านสุดท้าย (CHECK/FK/UNIQUE) — แปลง `DataIntegrityViolationException` เป็น error code ที่เหมาะ (ดู `09`)
- จำกัดขนาด: request JSON ≤ 256 KB, multipart ≤ 5 MB (รูปสินค้า) / 2 MB (สลิป), array items ≤ 50
- **Frontend** (คำสั่งผู้ใช้ 2026-12-12): ทุก input ตรวจด้วย Zod ชุดเดียวกันที่ `packages/api-client/src/validation.ts` ให้ตรง type และขนาดกับ DTO ของ backend (ใช้ `maxLength`, `type`/`inputMode` ที่ตรงชนิด, ตัด control char) ข้อความ error เป็น key `validation.*` ชุดเดียวกับ backend และแสดง `fieldErrors` จาก backend ที่ field นั้น
- **Frontend injection**: ห้าม `dangerouslySetInnerHTML` / `innerHTML` / `eval` / `new Function`; ลิงก์จากข้อมูลผู้ใช้รับเฉพาะ `http:`/`https:`; `?next=` ต้องเป็น path ที่ขึ้นต้นด้วย `/` และไม่ใช่ `//` หรือ `/\`; สร้าง query ด้วย `URLSearchParams` หรือ params ของ client เท่านั้น; token ใน URL อ่านแล้วลบด้วย `history.replaceState`

## 7. Rate Limiting (Bucket4j + Redis)

| Rule | Key | Limit |
|---|---|---|
| staff login | IP | 10/นาที |
| customer login/register | IP + slug | 10/นาที |
| forgot password | email | 3/ชม. |
| signup | IP | 5/ชม. |
| slug availability | IP | 30/นาที |
| **สร้าง order (public)** | IP + guest/customer + slug | 5/นาที, 30/ชม. |
| สั่งต่อโต๊ะ | qrToken | 10/10 นาที |
| แจ้งชำระ / อัปโหลดสลิป | bill publicToken | 5/10 นาที |
| public GET (menu, shop) | IP | 120/นาที |
| admin API ทั่วไป | user | 300/นาที |

เกิน → HTTP 429 `ER-000-007 RATE_LIMITED` + header `Retry-After`
IP จริงมาจาก Caddy (`X-Forwarded-For` ที่ Caddy **เขียนทับ**) + Spring `server.forward-headers-strategy=native` + trust เฉพาะ IP ของ Caddy

## 8. HTTP Security Headers (ตั้งที่ Caddy)

```
Strict-Transport-Security: max-age=31536000; includeSubDomains
X-Content-Type-Options: nosniff
Referrer-Policy: strict-origin-when-cross-origin
X-Frame-Options: DENY
Permissions-Policy: camera=(self), geolocation=(), microphone=()
Content-Security-Policy: default-src 'self'; img-src 'self' data: blob:; style-src 'self' 'unsafe-inline';
  script-src 'self'; connect-src 'self'; font-src 'self'; frame-ancestors 'none'; base-uri 'self'; form-action 'self'
```

Next.js ต้องใช้ nonce สำหรับ inline script (middleware สร้าง nonce ต่อ request) — ห้ามใส่ `'unsafe-inline'` ใน `script-src`

## 9. CSRF

- API ใช้ Bearer token (ไม่อ่านจาก cookie) → ไม่โดน CSRF
- Endpoint ที่ใช้ cookie (`/auth/refresh`, `/customer/.../refresh`, guest `vg`): `SameSite=Strict/Lax` + ตรวจ header `Origin` ต้องเป็น `https://{BASE_DOMAIN}` + บังคับ custom header `X-Requested-With: vendora`
- Guest endpoint ที่แก้ข้อมูล (สร้าง order, ยกเลิก) ต้องมี `Idempotency-Key` / `X-Requested-With` → form ข้ามเว็บส่งแบบ simple request ไม่ได้

## 10. File Upload

1. ตรวจขนาดก่อนอ่าน (Spring multipart limit)
2. Tika ตรวจ magic bytes ∈ {image/jpeg, image/png, image/webp} — ไม่เชื่อ `Content-Type` header หรือนามสกุล
3. Decode ด้วย ImageIO — decode ไม่ได้ = ปฏิเสธ; ปฏิเสธรูปใหญ่กว่า 8000×8000 (decompression bomb)
4. Re-encode (Thumbnailator) → metadata/EXIF (GPS!) หายหมด
5. เก็บชื่อ UUID ใต้ `{cid}/`, public เสิร์ฟด้วย `Content-Type` ที่ถูก + `nosniff`; private ผ่าน API เท่านั้น

## 11. Data Protection (PDPA-minded)

| ข้อมูล | การจัดการ |
|---|---|
| Password, token | hash เท่านั้น, ไม่ log |
| เบอร์โทรลูกค้า | แสดงเต็มเฉพาะ AC; EM เห็น mask `081-xxx-5678`; ไม่แสดงในหน้า public token |
| สลิป | private storage, เข้าถึงตาม §3.4, ลบได้เมื่อร้านขอ (v1.1 retention setting) |
| เลขบัญชีร้าน | แสดงเต็มเฉพาะหน้าชำระเงินของ bill ที่ยังไม่จ่าย |
| Audit log | IP + user agent เก็บ 1 ปี |
| สิทธิ์ลบข้อมูลลูกค้า | AC ลบ/anonymize สมาชิกได้ (ชื่อ → "ลบแล้ว", phone/email → NULL) — ข้อมูลการเงินคงไว้ (v1.1) |

## 12. Infrastructure Security (รายละเอียด `11-deploy.md`)

- UFW: เปิด 22 (จำกัด IP ถ้าทำได้), 80, 443 เท่านั้น; Postgres/Redis อยู่ใน docker network ไม่ publish port
- SSH: key only, ปิด root login, fail2ban
- Redis `requirepass` + `rename-command FLUSHALL ""`, `CONFIG ""`
- Postgres: user แอปไม่ใช่ superuser, ไม่มีสิทธิ์ `CREATE` นอก schema; Flyway ใช้ user แยก (owner)
- Secrets ใน `.env` บน server (`chmod 600`, owner deploy) — ไม่ commit; ใน CI ใช้ GitHub Secrets
- Container รันเป็น non-root, `read_only: true` ที่ทำได้, image pin digest
- Dependency scan: Dependabot/Renovate + `mvn org.owasp:dependency-check` + `pnpm audit` ใน CI (critical = fail)

## 13. Security Checklist (ก่อน release ทุก version)

- [ ] Tenant isolation test ผ่าน และครอบคลุม endpoint ใหม่ทั้งหมด
- [ ] ไม่มี endpoint ที่ไม่มี `@PreAuthorize` (ยกเว้น whitelist public)
- [ ] ไม่มี string concatenation ใน SQL (grep `" +` ใน `@Query`/`JdbcClient`)
- [ ] ไม่มี `dangerouslySetInnerHTML`, `th:utext`
- [ ] Rate limit ครบตาราง §7, ทดสอบด้วยสคริปต์
- [ ] Headers §8 ผ่าน securityheaders.com ≥ A
- [ ] Dependency scan ไม่มี critical/high ที่ยังไม่ประเมิน
- [ ] Secrets ไม่อยู่ใน git (`gitleaks` ใน CI)
- [ ] Backup + restore ทดสอบแล้วในเดือนนั้น
