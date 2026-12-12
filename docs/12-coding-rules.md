# 12 — Coding Rules

กฎในหน้านี้ **บังคับ** — PR ที่ผิดกฎไม่ merge ข้อไหนตรวจด้วยเครื่องได้ ให้ตรวจใน CI (ระบุไว้ท้ายข้อ)

## 1. กฎกลางทุก repo

1. **Scope**: ทำเฉพาะสิ่งที่อยู่ใน iteration ปัจจุบัน (`01-scope-roadmap.md`) — ไอเดียใหม่จดลง Backlog ไม่แอบทำ
2. **ไม่เขียน comment** อธิบายว่าโค้ดทำอะไร — เขียนเฉพาะ "ทำไม" ที่ไม่ obvious (constraint, เหตุผลทางธุรกิจ, workaround พร้อมลิงก์)
3. ตั้งชื่อสื่อความหมาย, 1 class/component = 1 หน้าที่, function ยาวเกิน ~40 บรรทัดให้พิจารณาแยก
4. ไม่เพิ่ม abstraction ล่วงหน้า (interface ที่มี impl เดียวโดยไม่มีเหตุผล — ยกเว้น `FileStorageService` ที่ระบุไว้แล้ว)
5. ห้าม `TODO` ลอย ๆ — ต้องมีเลข issue: `// TODO(#123): ...`
6. Commit: Conventional Commits (`feat(ordering): ...`, `fix(payment): ...`), PR เล็ก (< ~400 บรรทัดที่ไม่ใช่ generated)
7. ทุกการตัดสินใจเชิงสถาปัตยกรรมใหม่ → เพิ่ม ADR ใน `13-decision-log.md` ใน PR เดียวกัน

## 2. Backend (Java / Spring)

### 2.1 โครงสร้าง & Layer

- Controller: รับ/validate DTO (`@Valid`), เรียก service, ห่อ `ApiResponse` — **ไม่มี business logic, ไม่ throw, ไม่ try-catch**
- Service: business rule + `@Transactional` (อยู่ที่ service public method เท่านั้น, read-only ใช้ `@Transactional(readOnly = true)`)
- Repository: query เท่านั้น
- DTO เป็น Java `record`, ไม่ส่ง entity ออก controller (ArchUnit)
- MapStruct สำหรับ mapping ตรงไปตรงมา — ห้ามแปลงด้วยมือถ้า MapStruct ทำได้
- ใช้ของกลางใน `common/` เสมอ: `ApiResponse`, `BusinessException`/`ErrorCode`, `SecurityUtils`, `TenantContext`, `AuditLogService`, `FileStorageService`, `CounterService`, `BusinessClock`, `OutboxService`, `EventPublisher`
- โค้ดที่ 2 โมดูลใช้ร่วม → ย้ายเข้า `common/` ทันที ไม่ copy
- Module boundary ตาม `05` §3.1 (ArchUnit ✅)

### 2.2 เงิน & เวลา

- เงินเป็น `long` สตางค์ทุกชั้น (entity, DTO, คำนวณ) — **ห้าม `double`/`float`** (ArchUnit: field ชื่อ `*Satang` ต้องเป็น `long`/`Long`; ห้าม field type `double` ใน entity) ✅
- แปลงเป็นบาทเฉพาะตอนแสดงผล (frontend) / ใส่ PromptPay payload (`Money.toBahtString`)
- ห้าม `LocalDateTime.now()` / `new Date()` — ใช้ `Clock` ที่ inject (test ได้) และ `BusinessClock` สำหรับวันทางธุรกิจ ✅ (ArchUnit)

### 2.3 Transaction & Concurrency

- การเขียนที่ต้องสอดคล้องกัน (order + bill + items, confirm + receipt + daily_sales + points + outbox) อยู่ใน **transaction เดียว**
- ห้ามเรียก I/O ภายนอก (SMTP, HTTP) ใน transaction — ใช้ outbox / `@TransactionalEventListener(AFTER_COMMIT)`
- นับ/ตัดจำนวน (stock, points, counter) ด้วย **atomic conditional UPDATE** ไม่ใช่ read-modify-write ใน Java
- Entity ที่หลายคนแก้มี `@Version`; API ที่แก้ต้องรับ `version` จาก client
- Lock หลายแถว: เรียงตาม id เสมอ (กัน deadlock)

## 3. กฎกัน Injection (สรุป — รายละเอียด `08` §5)

| ✅ ทำ | ❌ ห้าม |
|---|---|
| `@Query("... where o.status = :status")` + `@Param` | `"... where status = '" + status + "'"` |
| `jdbcClient.sql("... where company_id = :cid").param("cid", cid)` | `String.format` / `+` / text block ที่แทรกค่า ใน SQL |
| Sort ผ่าน whitelist `Map<String,String>` | `ORDER BY ${sortField}` จาก client |
| Escape `% _ \` ก่อนใส่ `LIKE` | ส่ง search term ดิบเข้า `LIKE` |
| React แสดง text ปกติ | `dangerouslySetInnerHTML` (ESLint error ✅) |
| Thymeleaf `th:text` | `th:utext` กับข้อมูลผู้ใช้ (grep ใน CI ✅) |
| ชื่อไฟล์ UUID จาก server | ใช้ `originalFilename` ใน path |
| DTO record เฉพาะ field ที่แก้ได้ | bind request เข้า entity / `copyProperties` |

CI: Semgrep rules (`java.lang.security.audit.sqli`, `react-dangerouslysetinnerhtml`) + grep ต้องห้าม ✅

## 4. กฎ Multi-tenant (ห้ามพลาด)

1. Entity ร้าน extends `TenantScopedEntity` ✅ (ArchUnit)
2. ห้ามรับ `companyId` จาก request (ยกเว้น console path + SUPER_ADMIN) — ใช้ `TenantContext.require()` ✅ (ArchUnit: DTO ห้ามมี field `companyId`)
3. Native SQL / JdbcClient มี `company_id = :companyId` ✅ (custom test สแกน SQL string)
4. Endpoint ใหม่ = เพิ่มเคสใน `TenantIsolationTest` ✅ (test fail ถ้าไม่มี)
5. Redis key ขึ้นต้น `c:{cid}:`, file path ขึ้นต้น `{cid}/`

## 5. กฎ Performance

### Backend
- **N+1**: ดึง association ด้วย `JOIN FETCH` / `@EntityGraph` เฉพาะจุด; default `FetchType.LAZY` ทุก `@ManyToOne`/`@OneToMany` ✅ (ArchUnit); `default_batch_fetch_size=50`
- เปิด Hibernate statistics ใน test integration → assert จำนวน query ของ endpoint หลัก (เมนู ≤ 4 query, board ≤ 3, place order ≤ 12) ✅
- `open-in-view: false` ✅
- ทุก list มี pagination (max 100); list ที่โตไม่จำกัดใช้ **keyset** ไม่ใช่ offset
- ห้าม `findAll()` บนตารางร้านโดยไม่มีเงื่อนไข/limit
- Query ทุกตัวต้องมี index รองรับ — PR ที่เพิ่ม query ใหม่บนตารางใหญ่ (orders, payments, stock_movements, audit_logs) แนบ `EXPLAIN (ANALYZE)` จากข้อมูล seed ขนาดใหญ่
- Report อ่านจาก `daily_*` ไม่ aggregate จากตารางดิบ
- Select เฉพาะคอลัมน์ที่ใช้สำหรับ list ใหญ่ (projection / record)
- Cache เฉพาะที่ระบุใน `05` §13 — cache ใหม่ต้องระบุ key, TTL, จุด invalidate ใน PR
- ไม่ทำงานหนักใน request: email → outbox, resize รูป → ทำใน request ได้ (เล็ก) แต่จำกัดขนาด
- Bulk insert/update ใช้ JDBC batch (`hibernate.jdbc.batch_size=50`)

### Frontend
- Storefront: Server Components เป็นค่าเริ่มต้น, `"use client"` เฉพาะส่วนที่ต้อง interactive (ตะกร้า, bottom sheet)
- Bundle budget ตาม `04` §10 — CI ใช้ `size-limit` ✅
- รูปผ่าน `next/image` / `srcset` + lazy load
- TanStack Query: ตั้ง `staleTime` ตามชนิดข้อมูล (เมนู 30 วิ, board 0 + SSE invalidate), ห้าม polling ถี่กว่า 10 วิ
- ตารางยาว (> 200 แถว) ใช้ virtualization
- ห้าม import ทั้ง library เมื่อใช้ฟังก์ชันเดียว (lodash, date-fns ใช้ path import)
- Recharts / หน้า console lazy-load
- Validation ของ input ทุกฟอร์มใช้ schema จาก `packages/api-client/src/validation.ts` ห้ามเขียน regex ซ้ำในหน้า และกฎ injection ฝั่ง frontend ตาม `08` §6 (คำสั่งผู้ใช้ 2026-12-12)

## 6. กฎกัน Tech Debt

| กฎ | ตรวจ |
|---|---|
| Format อัตโนมัติ: Spotless (Java), Prettier (TS) | CI ✅ |
| Lint: ESLint strict + `@typescript-eslint/no-explicit-any` = error, `i18next/no-literal-string` (JSX) | CI ✅ |
| TypeScript `strict: true`, ห้าม `@ts-ignore` (ใช้ `@ts-expect-error` + เหตุผล) | CI ✅ |
| API type มาจาก `packages/api-client` (generated) เท่านั้น — ห้ามเขียน interface API ด้วยมือ | review |
| OpenAPI diff: breaking change ต้องผ่าน review + bump version | CI ✅ |
| Flyway: ไฟล์ที่ merge แล้วห้ามแก้ (checksum) — แก้ด้วย migration ใหม่ | Flyway validate ✅ |
| Dependency: Renovate รายสัปดาห์, major upgrade มี PR แยก | bot |
| ไม่มี dead code / feature flag ค้างเกิน 1 version | review |
| Error code ใหม่ต้องอยู่ใน enum + messages th/en + `09` | test ตรวจ key ครบทุก enum ✅ |
| ข้อความ UI ใหม่ต้องมีทั้ง th และ en | test เทียบ key ไฟล์แปล ✅ |
| Test coverage: service layer ≥ 80% line (ไม่ไล่ตัวเลข แต่ห้ามลด) | JaCoCo ✅ |

## 7. Testing Rules

- ทุก BR ใน `02-business-logic.md` มี test อย่างน้อย 1 ตัว ชื่อ test อ้าง BR: `BR_S3_acceptOrder_rollsBackWhenAnyItemInsufficient()`
- Integration test ใช้ Testcontainers (Postgres 17 + Redis 7 จริง) — ห้ามใช้ H2
- Bug fix ต้องมี test ที่ fail ก่อนแก้
- Concurrency test สำหรับ: counter, stock deduct, payment confirm, points redeem
- Frontend: Vitest + Testing Library สำหรับ logic/component สำคัญ (cart, theme contrast, money format), Playwright สำหรับ demo flow

## 8. Pull Request Checklist

```
- [ ] อยู่ใน scope ของ iteration ปัจจุบัน (ระบุ: Iteration __)
- [ ] Tenant: endpoint ใหม่อยู่ใน TenantIsolationTest / ไม่มี companyId จาก request
- [ ] Security: @PreAuthorize ครบ, ไม่มี SQL concat, input validate ครบ shape + business
- [ ] Money เป็น satang (long), ยอดคำนวณที่ server
- [ ] Performance: ไม่มี N+1 (query count test), มี index, มี pagination
- [ ] Error: ใช้ ErrorCode ใหม่/เดิม + ข้อความ th/en
- [ ] i18n: ข้อความใหม่มี th + en
- [ ] Test: BR ที่เกี่ยวข้องมี test, ผ่านหมด
- [ ] Docs: อัปเดต 02/06/07/09 ถ้ากติกา/schema/API/error เปลี่ยน, ADR ถ้าเป็นการตัดสินใจใหม่
- [ ] Migration backward-compatible 1 version
```

## 9. Definition of Done (ต่อ feature)

1. โค้ด + test ผ่าน CI ทั้งหมด
2. ทำงานถูกบน มือถือ (375px) + แท็บเล็ต (820px) + desktop, ทั้ง th/en, ทั้ง theme preset อย่างน้อย 2 ตัว
3. Deploy ขึ้น SIT แล้วทดลองตาม exit criteria ของ iteration
4. เอกสารที่เกี่ยวข้องอัปเดตแล้ว

## 10. เครื่องมือ AI ที่แนะนำระหว่างพัฒนา (Claude Code)

ใช้ skill ที่ติดตั้งอยู่แล้วก่อน — ไม่จำเป็นต้องดึง skill แปลกใหม่จาก GitHub (skill = คำสั่งที่ agent ทำตาม
ควรอ่านทุกบรรทัดก่อนติดตั้งเหมือน dependency)

| งาน | Skill |
|---|---|
| เขียน feature แบบ test-first | `superpowers:test-driven-development` / `mattpocock-skills:tdd` |
| วางแผน iteration จากเอกสารนี้ | `superpowers:writing-plans` |
| Review ก่อน merge | `review`, `code-review` |
| Security review ของ branch | `security-review` |
| วัด performance หน้าเว็บ | `benchmark` |
| QA บน browser จริง | `qa` |
| ตรวจ UI ตาม design | `design-review` |
