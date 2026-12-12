# 05 — Technical Design

## 1. Architecture

**Modular monolith** — backend ก้อนเดียว แบ่งโมดูลตาม domain ชัดเจน รันบน VPS เครื่องเดียวด้วย Docker Compose
ไม่มี microservice / Kafka (เหตุผลใน `13-decision-log.md` ADR-001, ADR-003)

```mermaid
flowchart TB
    U[Browser / PWA / Capacitor app] -->|HTTPS 443| C[Caddy<br/>TLS · gzip/zstd · static · routing]
    C -->|/s/*  และ /| SF[storefront<br/>Next.js SSR :3000]
    C -->|/admin/*| BO[(backoffice static files<br/>Vite build)]
    C -->|/files/*| PUB[(public uploads volume)]
    C -->|/api/*| API[vendora-api<br/>Spring Boot :8080]
    SF -->|server-side fetch<br/>http://api:8080| API
    API --> PG[(PostgreSQL 17)]
    API --> RD[(Redis 7)]
    API --> FS[(uploads volume<br/>public + private)]
    API -->|SMTP| MAIL[(SMTP provider)]
```

- **Domain เดียว** path-based: `https://{BASE_DOMAIN}` → ไม่มี CORS, cookie เป็น first-party, cert เดียว (ADR-006)
- Storefront render ฝั่ง server เรียก API ผ่าน network ภายใน docker (`http://api:8080`) — ไม่ออก internet
- Browser เรียก API ผ่าน `/api` (same-origin)

## 2. Tech Stack

### Backend (`vendora-api`)

| หมวด | เลือก | หมายเหตุ |
|---|---|---|
| Runtime | **Java 25 (LTS)**, **Spring Boot 4.x** (patch ล่าสุด ณ วันเริ่ม) | เปิด virtual threads `spring.threads.virtual.enabled=true` |
| Build | Maven, Spotless (google-java-format), Maven Enforcer | |
| Web | Spring Web MVC (REST) + `SseEmitter` | ไม่ใช้ WebFlux — virtual threads พอ และ ecosystem JPA ง่ายกว่า |
| Security | Spring Security 7 + JWT (`nimbus-jose-jwt`), `DelegatingPasswordEncoder` (bcrypt cost 12) | |
| Data | Spring Data JPA + Hibernate 7 (`@TenantId`), `JdbcClient` สำหรับ report/aggregate | |
| DB | **PostgreSQL 17**, HikariCP | |
| Migration | Flyway (`V{n}__desc.sql`) | demo seed ใช้ `DevSeedRunner` (Java, profile `dev`,`sit` เท่านั้น) |
| Cache/Infra | **Redis 7** ผ่าน Spring Data Redis (Lettuce) | ใช้งานตาม §7 |
| Rate limit | Bucket4j + `bucket4j-redis` (Lettuce, CAS) | |
| Validation | Jakarta Bean Validation | |
| Mapping | MapStruct | |
| Email | Spring Mail + Thymeleaf (template th/en) | ส่งผ่าน outbox worker เท่านั้น |
| Image | Thumbnailator (resize/re-encode), Apache Tika core (ตรวจ magic bytes) | |
| API docs | springdoc-openapi → **generate TypeScript client** ให้ frontend | |
| Observability | Actuator (health, metrics, prometheus), Logback JSON (logstash-encoder), MDC `requestId`, `companyId`, `userId` | |
| Test | JUnit 5, Testcontainers (Postgres + Redis), ArchUnit, RestAssured/MockMvc | |

### Frontend (`vendora-web`, pnpm workspaces + Turborepo)

| แอป/แพ็กเกจ | Tech |
|---|---|
| `apps/storefront` | **Next.js** (App Router, stable ล่าสุด), React 19, TypeScript strict, Tailwind v4, `next-intl`, TanStack Query (client parts), `qrcode` |
| `apps/backoffice` | **Vite** + React 19 + TypeScript strict, React Router (data router), TanStack Query + TanStack Table, Zustand (UI state เล็ก ๆ), React Hook Form + Zod, `i18next`, Recharts, `@microsoft/fetch-event-source`, `vite-plugin-pwa`; **Capacitor** (v1.1 build เป็น Android/iOS) |
| `packages/api-client` | `openapi-typescript` + `openapi-fetch` — type generate จาก OpenAPI ของ backend (ห้ามเขียน type API ด้วยมือ) |
| `packages/ui` | shadcn/ui components, theme engine (OKLCH palette + contrast), Tailwind preset, fonts |
| `packages/i18n` | ข้อความที่ใช้ร่วม (สถานะออเดอร์, วิธีชำระ, error code → ข้อความ fallback) |
| `packages/config` | ESLint, Prettier, tsconfig base |

### Infra

Caddy 2 · Docker Compose v2 · Ubuntu 24.04 LTS · GitHub Actions + GHCR · Uptime Kuma (self-host) — รายละเอียด `11-deploy.md`

## 3. Folder Structure

### 3.1 Backend

```
vendora-api/
  pom.xml
  src/main/java/com/vendora/
    VendoraApplication.java
    common/
      response/        ApiResponse, PageResponse
      error/           ErrorCode (enum), BusinessException, GlobalExceptionHandler
      tenant/          TenantContext, TenantIdentifierResolver, TenantFilter, ShopSlugResolver, CrossTenant (annotation)
      security/        SecurityConfig, JwtService, JwtAuthFilter, CurrentPrincipal, SecurityUtils, JwtSecretGuard
      ratelimit/       RateLimiter, @RateLimited aspect
      idempotency/     IdempotencyService
      money/           Money (satang helper), MoneyFormat
      time/            BusinessClock (business date ต่อร้าน)
      storage/         FileStorageService, LocalFileStorageService, ImageProcessor, StoredFile
      counter/         CounterService (queue / receipt running number)
      audit/           AuditLogService, AuditLog entity
      realtime/        EventPublisher (Redis pub/sub), SseHub, SseController
      notification/    OutboxService, OutboxWorker, EmailSender, templates/
      persistence/     BaseEntity, TenantScopedEntity, JpaConfig
      i18n/            MessageSourceConfig
    auth/              staff login/refresh/logout/me/password, customer auth, guest cookie
    platform/          SUPER_ADMIN console: companies, platform users, system, report rebuild
    company/           company profile, settings, business hours, payment settings, theme, onboarding/signup
    staff/             staff users (invite, role, disable)
    catalog/           categories, products, option groups, options, images, public menu (+ cache)
    inventory/         stock adjust, stock movements, stock report
    table/             dining tables, QR token
    ordering/          cart validation, pricing, orders, bills, queue numbers, order tracking
    payment/           payments, PromptPay payload, slips, confirm/reject/void
    receipt/           receipts, receipt snapshot
    loyalty/           customers (member mgmt), points
    report/            daily sales aggregates, sales/stock reports, CSV export
  src/main/resources/
    application.yml, application-dev.yml, application-sit.yml, application-prod.yml
    db/migration/      V1__init_schema.sql, ...
    messages_th.properties, messages_en.properties
    templates/email/   *.html (th/en)
  src/test/java/com/vendora/
    tenant/            TenantIsolationTest (matrix ทุก endpoint)
    architecture/      ModuleBoundaryTest (ArchUnit)
    ...ต่อโมดูล
```

แต่ละโมดูล: `controller/`, `service/`, `repository/`, `entity/`, `dto/`, `mapper/`

**กฎ dependency ระหว่างโมดูล** (ตรวจด้วย ArchUnit):
- ทุกโมดูลใช้ `common` ได้, `common` ห้าม import โมดูลใด ๆ
- โมดูลอื่นเรียกกันผ่าน **service interface สาธารณะ** เท่านั้น ห้ามใช้ repository/entity ของโมดูลอื่นตรง ๆ
- ทิศทางที่อนุญาต: `ordering → catalog, inventory, table, loyalty` · `payment → ordering, receipt, loyalty, report` · `report → (read-only JdbcClient)` · `platform → company, staff, report`
- งาน side effect ข้ามโมดูลที่ไม่ต้องอยู่ใน transaction เดียว (เช่น SSE) ใช้ Spring `ApplicationEvent` + `@TransactionalEventListener(phase = AFTER_COMMIT)`

### 3.2 Frontend

```
vendora-web/
  pnpm-workspace.yaml, turbo.json
  apps/
    storefront/
      src/app/
        (marketing)/page.tsx, signup/            landing + สมัครร้าน
        s/[slug]/
          layout.tsx                              โหลด shop + theme (SSR) + locale
          page.tsx                                เมนู
          cart/, checkout/, orders/, login/, register/, me/points/
          o/[publicToken]/page.tsx                ติดตามออเดอร์
          t/[tableToken]/page.tsx, bill/          โต๊ะ
          receipt/[publicToken]/
      src/components/{menu,cart,order,payment}/
      src/lib/{api,cart-store,sse}.ts
      messages/{th,en}/*.json
    backoffice/
      src/
        app/router.tsx, providers.tsx
        features/
          auth/ onboarding/ dashboard/ queue-board/ table-board/ orders/ payments/
          catalog/ stock/ reports/ customers/ staff/ settings/ print/ console/
        layouts/ (AppShell: Sidebar, TopBar, BottomNav)
        lib/ (api, auth-store, sse, capabilities, sound)
      public/ (manifest, sounds/new-order.mp3)
      capacitor.config.ts                         (v1.1)
      locales/{th,en}/*.json
  packages/ api-client/ ui/ i18n/ config/
```

**Feature folder** แต่ละอัน: `components/`, `api.ts` (hooks TanStack Query), `schema.ts` (Zod), `routes.tsx`
Sidebar/route ที่แสดงมาจาก `capabilities` + role ใน `/api/v1/auth/me` — ห้าม hardcode `shopType` ในคอมโพเนนต์

## 4. Multi-Tenancy

### 4.1 Model

- Schema เดียว, ทุกตารางของร้านมี `company_id BIGINT NOT NULL` (ยกเว้น `companies`, ตาราง platform)
- ทุก tenant entity extends `TenantScopedEntity`:

```java
@MappedSuperclass
public abstract class TenantScopedEntity extends BaseEntity {
    @TenantId
    @Column(name = "company_id", nullable = false, updatable = false)
    private Long companyId;
}
```

Hibernate เติม `company_id = :tenant` ให้ทุก query ของ entity (HQL, Criteria, derived query, `find`) และ set ค่าตอน insert อัตโนมัติ

### 4.2 Tenant resolution (ต่อ request)

| ประเภท request | หา tenant จาก | ตรวจเพิ่ม |
|---|---|---|
| `/api/v1/admin/**` (staff ร้าน) | JWT claim `cid` | role ∈ {ADMIN_COMPANY, EMPLOYEE}, ร้าน ACTIVE (Redis cache) |
| `/api/v1/public/shops/{slug}/**` | slug → companyId (`ShopSlugResolver`, Redis cache) | ร้าน ACTIVE + published |
| `/api/v1/customer/shops/{slug}/**` | slug | JWT `typ=CUSTOMER` และ `cid` == companyId ของ slug ไม่งั้น `ER-001-013 TENANT_MISMATCH` |
| `/api/v1/console/**` | ไม่มี tenant (platform) | role = SUPER_ADMIN |
| `/api/v1/console/companies/{companyId}/**` | `companyId` จาก path | SUPER_ADMIN → `TenantContext.set(companyId)` แบบ explicit + audit |

`TenantFilter` (หลัง `JwtAuthFilter`) set `TenantContext` (ScopedValue/ThreadLocal) → `TenantIdentifierResolver` ส่งให้ Hibernate → clear ใน `finally`
ถ้า request เข้าถึง tenant entity โดยไม่มี tenant → Hibernate โยน exception → 500 (fail closed ไม่ใช่ fail open)

### 4.3 สิ่งที่ `@TenantId` ไม่คุม — ต้องทำเอง

1. **Native SQL / `JdbcClient`** (report, aggregate, counter) → ต้องมี `WHERE company_id = :companyId` เสมอ, รับ `companyId` จาก `TenantContext.require()` เท่านั้น ห้ามรับจาก request
2. **ตารางที่เชื่อมกัน** → composite FK `(company_id, x_id) REFERENCES x(company_id, id)` ใน DB กันการผูกข้ามร้าน แม้ app มี bug (ดู `06`)
3. **Redis key** → ขึ้นต้นด้วย `c:{companyId}:` ทุกตัวที่เป็นข้อมูลร้าน
4. **File path** → `{companyId}/...` และตรวจ ownership ก่อนเสิร์ฟไฟล์ private
5. **SSE channel** → `c:{companyId}:events` — subscriber ได้เฉพาะ channel ของร้านใน JWT

### 4.4 Tenant isolation test (บังคับ)

`TenantIsolationTest` สร้างร้าน A, B พร้อมข้อมูล แล้วยิง **ทุก endpoint ใน `/admin/**` และ `/customer/**`** ด้วย token ร้าน A
ไปที่ resource id ของร้าน B → ต้องได้ 404 (`ER-000-004 NOT_FOUND`) หรือ 403 และ DB ร้าน B ไม่เปลี่ยน
Endpoint ใหม่ที่ไม่ได้ลงทะเบียนใน test matrix → test fail (ดึงรายการ endpoint จาก `RequestMappingHandlerMapping`)

> ตอบ 404 แทน 403 เมื่อ resource อยู่ร้านอื่น — ไม่บอกใบ้ว่า id นั้นมีอยู่

## 5. Shop Type Capability

```java
public enum Capability { QUEUE_ORDERING, TABLE_ORDERING, STOCK, POINTS }

public final class Capabilities {
    public static Set<Capability> of(Company c) { /* ตามตาราง BR ใน 02 §1 + settings */ }
}
```

- Service ใช้ `capabilityGuard.require(QUEUE_ORDERING)` → `ER-002-008 CAPABILITY_NOT_ENABLED`
- `/api/v1/auth/me` ส่ง `capabilities[]` → frontend ใช้สร้างเมนู/route
- เพิ่มประเภทร้านใหม่ในอนาคต = เพิ่ม mapping ไม่ต้องไล่แก้ `if` ทั้งระบบ

## 6. Authentication & Tokens

### 6.1 Token types

| Token | ใคร | รูปแบบ | อายุ | เก็บที่ client |
|---|---|---|---|---|
| Access | staff, customer | JWT HS256, `kid` header | 15 นาที | **memory** (ตัวแปรใน JS) |
| Refresh | staff, customer | random 256-bit, เก็บ SHA-256 ใน DB | staff 14 วัน / customer 30 วัน (sliding, rotate ทุกครั้ง) | web: cookie `HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth` · Capacitor: secure storage แล้วส่งใน body |
| Guest | guest | cookie `vg` = `{guestId}.{HMAC-SHA256}` | 90 วัน | cookie `HttpOnly; Secure; SameSite=Lax; Path=/` |
| Action | verify/invite/reset | random 256-bit, เก็บ hash | verify 24 ชม., invite 72 ชม., reset 30 นาที | ใน link email |

**JWT claims**: `sub` (user/customer id), `typ` (`STAFF`|`CUSTOMER`), `role`, `cid` (company id, ไม่มีสำหรับ SUPER_ADMIN), `tv` (token_version), `jti`, `iat`, `exp`, `iss=vendora`, `aud=vendora-api`

### 6.2 Redis ช่วยอะไรเรื่อง token (ตอบคำถาม "ใช้ Redis เช็ค token ไหม")

- **ไม่ต้องยิง DB/Redis เพื่อตรวจ JWT** — ตรวจ signature + exp ในตัว (เร็ว ~µs)
- ที่ทำให้ "ไม่ต้อง login บ่อย" คือ **refresh token** (silent refresh ก่อน access หมดอายุ)
- Redis ใช้ทำ **revocation ทันที**: เก็บ `tv:{typ}:{id}` = token_version ปัจจุบัน → filter เทียบกับ claim `tv` (Redis GET ~0.2ms, cache miss → DB แล้ว set TTL 1 ชม.)
  disable user / เปลี่ยน role / เปลี่ยนรหัส → `token_version++` + อัปเดต Redis → token เก่าตายทันทีไม่ต้องรอ 15 นาที
- สถานะร้าน `c:{id}:status` (TTL 60s) — ระงับร้านมีผลภายใน ≤ 60 วิ

### 6.3 Refresh rotation + reuse detection

```
POST /auth/refresh (cookie rt)
  → hash → หา refresh_tokens
  → ไม่พบ/หมดอายุ → 401
  → พบแต่ revoked_at != null  ⇒ ถูกขโมยซ้ำ: revoke ทั้ง family_id + token_version++ → 401 ER-001-006 REFRESH_REUSED
  → ปกติ: revoke ตัวนี้ (replaced_by) + ออกตัวใหม่ family เดิม + access ใหม่
```

Frontend: refresh แบบ single-flight (ถ้าหลาย request เจอ 401 พร้อมกัน ให้ refresh ครั้งเดียวแล้ว retry)

### 6.4 Guest

- เข้าหน้าร้านครั้งแรก → API ตั้ง cookie `vg` (ถ้ายังไม่มี) — signed ด้วย `GUEST_COOKIE_SECRET`
- Order ของ guest เก็บ `guest_id`; ดูออเดอร์ได้ 2 ทาง: (1) cookie `vg` ตรงกับ `orders.guest_id` (2) รู้ `public_token` (link/QR)
- ลูกค้าที่รู้ `public_token` เห็น: รายการ, สถานะ, ยอด, วิธีชำระ — **ไม่เห็น** เบอร์โทร/email; การแนบสลิป/แจ้งชำระผ่าน token ทำได้ (เพราะเท่ากับคนถือบิล)

## 7. Redis Usage

| Key | ใช้ทำ | TTL |
|---|---|---|
| `tv:STAFF:{id}`, `tv:CUSTOMER:{id}` | token version (revocation) | 1 ชม. |
| `c:{cid}:status` | สถานะร้าน (ACTIVE/SUSPENDED/published) | 60 วิ |
| `slug:{slug}` | slug → companyId | 10 นาที (evict ตอนเปลี่ยน slug) |
| `c:{cid}:menu:{locale}` | JSON เมนูทั้งร้าน (public) | 10 นาที + evict เมื่อแก้ catalog/stock เปลี่ยนสถานะหมด |
| `rl:{rule}:{key}` | rate limit bucket (Bucket4j) | ตาม rule |
| `la:acct:{email}`, `la:ip:{ip}` | lockout (hash: `n` จำนวนครั้งที่ผิด, `exp` เวลาหมด) | 15 นาที |
| `idem:{cid}:{key}` | idempotency → orderId | 24 ชม. |
| channel `c:{cid}:events` | pub/sub SSE fan-out | — |

- `maxmemory 128mb`, `maxmemory-policy volatile-lru` — **ทุก key ต้องมี TTL**
- Redis ล่ม: JWT ยังตรวจได้ (fallback อ่าน token_version จาก DB), cache miss ไป DB, rate limit **fail-open สำหรับ read / fail-closed สำหรับ login + สร้าง order**, SSE หยุด (client fallback polling 15 วิ)
- AOF `appendfsync everysec` — ข้อมูลใน Redis ทั้งหมดสร้างใหม่ได้ ไม่ใช่ source of truth

## 8. Realtime (SSE)

```
Backoffice ──GET /api/v1/admin/events (Authorization: Bearer)──► SseHub (เก็บ emitter ต่อ companyId)
Storefront ──GET /api/v1/public/shops/{slug}/bills/{publicToken}/events──► SseHub (ต่อ bill)
Service (after commit) ──publish──► Redis channel c:{cid}:events ──► ทุก instance ──► emitter ที่ตรง
```

- ใช้ `@microsoft/fetch-event-source` (ส่ง header Authorization ได้ ไม่ต้องใส่ token ใน URL)
- Heartbeat comment ทุก 20 วิ (กัน proxy ตัด), emitter timeout 30 นาที → client reconnect
- ทุก event มี `id` (ULID) + `type` + `data` (JSON เล็ก) — client ใช้เป็น **สัญญาณให้ refetch** (TanStack Query `invalidateQueries`) ไม่ใช่ข้อมูลหลัก
- Caddy: `flush_interval -1` สำหรับ path events
- ขนาด: 1 แท็บเล็ต = 1 connection, virtual thread รองรับหลักพัน connection สบาย

## 9. Email Outbox

```
business transaction ─INSERT notification_outbox (PENDING)─► COMMIT
OutboxWorker (@Scheduled ทุก 5 วิ, virtual thread):
  SELECT ... WHERE status IN ('PENDING','FAILED') AND next_attempt_at <= now()
  ORDER BY id LIMIT 20 FOR UPDATE SKIP LOCKED
  → render Thymeleaf (locale) → SMTP send → SENT | FAILED(attempts+1, backoff) | DEAD
```

- รับประกัน at-least-once; template ต้องปลอดภัยถ้าส่งซ้ำ
- SMTP: provider ใดก็ได้ (เช่น Brevo, Amazon SES, Mailgun, หรือ SMTP ของโดเมน) — ตั้ง SPF/DKIM/DMARC ให้โดเมน (ดู `11`)
- **ทำไมไม่ Kafka**: โหลด email ระดับหลักร้อย–พันฉบับ/วัน, Kafka ต้องการ RAM ~1–2 GB + ดูแล; outbox ใน Postgres ให้ transactional guarantee ที่ Kafka ไม่ได้ให้ฟรี (ADR-003)

## 10. Ordering — รายละเอียดเทคนิค

- `PricingService.price(cart, companyId)` — โหลดสินค้า + option ทั้งหมดในคำสั่งเดียว (`WHERE id IN (...)` + `JOIN FETCH` groups/options) → validate BR-O3 → คืน `PricedCart` (immutable)
- `OrderService.placeQueueOrder` — `@Transactional`: idempotency check → pricing → stock check (ไม่ตัด) → `CounterService.next(QUEUE, businessDate)` → insert bill + order + items → `notification_outbox` (ถ้ามี email) → publish `order.placed` (after commit)
- `CounterService.next` — atomic upsert:

```sql
INSERT INTO counters (company_id, scope, period_key, last_value)
VALUES (:cid, :scope, :period, 1)
ON CONFLICT (company_id, scope, period_key)
DO UPDATE SET last_value = counters.last_value + 1
RETURNING last_value;
```

- รับออเดอร์ (ตัด stock): loop `UPDATE ... WHERE stock_qty >= :q` ต่อสินค้า **เรียงตาม product_id** (กัน deadlock) → นับแถวที่ update → ไม่ครบ = throw (rollback)
- Optimistic lock `@Version` บน `orders`, `bills`, `payments`, `products`
- Business date: `BusinessClock.today(company)` = `LocalDate.now(ZoneId.of(company.timezone))`

## 11. Payment — PromptPay

- `PromptPayPayload.generate(promptPayId, amountSatang)` → EMVCo string (Tag 00, 01=`12` dynamic, 29 AID `A000000677010111` + phone `0066xxxxxxxxx` หรือ ID 13 หลัก, 53=`764`, 54 amount `0.00` format, 58=`TH`, 63 CRC16-CCITT FALSE)
- Unit test เทียบกับ payload ที่สร้างจากไลบรารีอ้างอิง (`promptpay-qr` ของ npm) อย่างน้อย 5 เคส
- API คืน payload string → frontend render QR (SVG) — backend ไม่สร้างรูป

## 12. File Storage

```
ImageValidator.validate(file, ImageRules) → ValidatedImage   (ใช้ร่วมทุก provider)
FileStorageService
  StoredFile store(companyId, folder, ValidatedImage)       → key {cid}/{folder}/{uuid}.png
  String publicUrl(key)
  void delete(key)
impl เลือกด้วย env STORAGE_PROVIDER:
  local       → LocalFileStorageService (default, /data/uploads)
  cloudinary  → CloudinaryFileStorageService (CLOUDINARY_CLOUD_NAME / _API_KEY / _API_SECRET / _FOLDER) — ทำเมื่อพร้อมต่อ
```

- DB เก็บแค่ storage key ไม่เก็บ URL → เปลี่ยน provider ได้ด้วยการแก้ env อย่างเดียว
- `ImageValidator` ตรวจตามลำดับ:
  1. ไฟล์ว่าง
  2. ขนาด byte
  3. magic bytes ด้วย Tika (jpeg/png/webp)
  4. **ขนาดภาพจาก header ก่อน decode** (เกิน 4000px ปฏิเสธ — กัน decompression bomb ทำ server ล่ม)
  5. decode
  6. resize + re-encode (ลบ EXIF/GPS)

- Upload pipeline: ตรวจขนาด (multipart limit) → Tika ตรวจ magic bytes (jpeg/png/webp เท่านั้น) → decode ด้วย ImageIO (ถ้า decode ไม่ได้ = ปฏิเสธ) → resize + **re-encode** (ทิ้ง EXIF/metadata/polyglot) → เขียนไฟล์ชื่อ UUID → บันทึก path ใน DB
- Public (logo, รูปสินค้า): Caddy เสิร์ฟ `/files/*` ตรง + `Cache-Control: public, max-age=31536000, immutable` (เปลี่ยนรูป = ชื่อไฟล์ใหม่)
- Private (สลิป): ผ่าน API `GET /api/v1/admin/payments/{id}/slip` หรือ public token ของ bill เท่านั้น, `Cache-Control: private, no-store`
- ลบสินค้า/เปลี่ยนรูป → ลบไฟล์เก่า after commit; job รายสัปดาห์เก็บกวาดไฟล์ที่ไม่มี DB อ้างอิง

## 13. Caching Strategy

| ข้อมูล | ที่ไหน | Invalidate |
|---|---|---|
| เมนูร้าน (public) | Redis `c:{cid}:menu:{locale}` | แก้ catalog / stock เปลี่ยนสถานะหมด-มี |
| หน้าร้าน SSR | Next.js `fetch(..., { next: { revalidate: 30, tags: ['shop:{slug}'] } })` | revalidate ตามเวลา (ไม่ต้องยิง webhook ใน MVP) |
| Shop profile/theme | Redis `slug:{slug}` + Next.js 30s | เปลี่ยน settings |
| Static assets | Caddy + browser 1 ปี (hash ในชื่อไฟล์) | build ใหม่ |
| API ที่มีข้อมูลส่วนตัว | ไม่ cache (`Cache-Control: no-store`) | — |

## 14. Reports

- อ่านจาก `daily_sales`, `daily_product_sales` (precomputed ใน transaction ของ confirm/void) ด้วย `JdbcClient`
- รายเดือน: `SELECT date_trunc('month', business_date) ... GROUP BY 1` จาก daily — ร้านที่ขาย 10 ปีมี ≤ 3,650 แถว → เร็วเสมอ
- Stock report ช่วงเวลา: จาก `stock_movements` (index `(company_id, product_id, created_at)`):
  `closing_at(t) = current_qty − Σ qty_change WHERE created_at > t`, `in = Σ qty_change > 0`, `out = Σ |qty_change < 0|` ในช่วง
- CSV: stream ด้วย `StreamingResponseBody` + `JdbcClient` fetch size 1,000 — ไม่โหลดทั้งหมดเข้า memory

## 15. API Conventions

- Base path `/api/v1`, JSON `camelCase`, เงินเป็น **integer satang** ชื่อ field ลงท้าย `Satang` (`totalSatang`)
- เวลา ISO-8601 UTC (`2026-12-12T11:42:00Z`), business date `YYYY-MM-DD`
- Response ห่อ `ApiResponse<T>` เสมอ (`09-error-handling.md`)
- Pagination: `?page=0&size=20` (max 100) → `PageResponse { items, page, size, totalItems }`; list ที่โตไม่จำกัด (orders, payments, movements, audit) ใช้ **keyset** `?cursor=…&size=…` → `{ items, nextCursor }`
- Sort: `?sort=createdAt,desc` — whitelist field ต่อ endpoint
- ID ใน URL: internal `BIGINT` สำหรับหลังบ้าน (ปลอดภัยเพราะ tenant filter), **public_token** สำหรับ link ที่ลูกค้า/QR เห็น
- Idempotency: `Idempotency-Key` บังคับที่ endpoint สร้าง order / payment จากฝั่งลูกค้า
- Request: body เป็นข้อมูลล้วน, ค่ากลางส่งทาง header (`Accept-Language`, `X-Request-Id`, `X-Client`, `X-Client-Version`) — response ส่ง `X-Request-Id` และ `Content-Language` กลับ (รายละเอียด `09` §0)
- Logging: JSON + MDC `requestId`, `companyId`, `userId`, `client`, `clientVersion` (ไฟล์ `logs/vendora-api.log` หมุน 50MB เก็บ 14 วัน)
- กัน server ล่ม: timeout ทุกการเชื่อมต่อ (DB 3s/statement 10s, Redis 500ms, SMTP 5–10s), จำกัดขนาด request, scheduler ไม่ตายเมื่อ error, Redis ล่ม → rate limit fail-open (ยกเว้น login/สร้าง order = 503) แต่การเช็คสิทธิ์ (token version) fallback ไป DB, JVM `ExitOnOutOfMemoryError` + container restart

## 16. Observability

- Log JSON ทุกบรรทัดมี `requestId` (จาก header `X-Request-Id` หรือสร้างใหม่ ส่งกลับใน response), `companyId`, `principal`
- ห้าม log: password, token, เลขบัญชีเต็ม, เบอร์โทรเต็ม (mask `08x-xxx-1234`)
- Metrics (`/actuator/prometheus` เปิดเฉพาะ network ภายใน): HTTP latency, Hikari pool, outbox pending/dead, SSE connections
- Slow query: `log_min_duration_statement = 200ms` ใน Postgres
- Health: `/actuator/health` (liveness/readiness) → Uptime Kuma ping ทุก 60 วิ

## 17. Testing Strategy

| ชั้น | อะไร | บังคับ |
|---|---|---|
| Unit | pricing, PromptPay payload, points calc, capability, state transitions, palette/contrast (frontend) | ✅ ทุก BR ที่เป็นสูตร |
| Integration (Testcontainers) | repository + service + transaction: stock atomic, counter concurrency, confirm/void ครบวง | ✅ |
| Tenant isolation | matrix ทุก endpoint (§4.4) | ✅ gate ใน CI |
| Architecture | ArchUnit module rules, ไม่มี `@Query(nativeQuery)` ที่ไม่มี `company_id` (custom rule ตรวจ string) | ✅ |
| API contract | OpenAPI diff ใน CI — breaking change ต้องเปลี่ยน version | ✅ |
| E2E | Playwright: demo script Type A + Type B (มือถือ + แท็บเล็ต viewport) | ✅ ก่อน release |
| Load | k6 ตาม `01` v1.0 | ✅ ก่อน v1.0 |
