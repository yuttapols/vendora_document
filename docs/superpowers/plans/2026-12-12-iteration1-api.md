# Iteration 1 — Backend (`vendora_backend`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** สร้าง backend ของ Vendora v0.1.0: schema, multi-tenant infra, auth ของ staff/customer/guest, signup + onboarding, staff management, console ของ SUPER_ADMIN, email outbox และ seed. ทั้งหมดผ่าน test ด้วย Testcontainers บนเครื่อง local.

**Architecture:** Modular monolith Spring Boot ใน repo `/Users/iesuser/work_spec/GIT/vendora_backend` (package `com.vendora`, artifactId `vendora-api`). โมดูลแบ่งตาม domain และ ArchUnit คุมขอบเขต. Tenant isolation ใช้ 3 ชั้น: Hibernate `@TenantId` + `TenantContext`, repository ที่รับ `companyId` จาก `TenantContext.require()` สำหรับตารางที่ `@TenantId` ใช้ไม่ได้, และ composite FK ใน DB. ทุก response ห่อด้วย `ApiResponse<T>`.

**Tech Stack:** Spring Boot 4.1.1, Java 25, Maven (`./mvnw`), Spring Security 7, nimbus-jose-jwt, Spring Data JPA + Hibernate 7, JdbcClient, PostgreSQL 17, Flyway, Redis 7 (Lettuce), Bucket4j + bucket4j-redis (Lettuce), MapStruct, Spring Mail + Thymeleaf, Apache Tika, Thumbnailator, springdoc-openapi, Testcontainers, ArchUnit, RestAssured, Spotless (palantir-java-format), JaCoCo.

**Spec:** `/Users/iesuser/work_spec/GIT/vendora_document/docs/` — 01 §Iteration 1, 02 §1–§2 (BR-C*, BR-U*), 05, 06 §3–§4, 07 §1–§4 §14–§16, 08, 09, 10, 12. ภาพรวมและกติกา VDR/local-only อยู่ที่ [`2026-12-12-iteration1-overview.md`](2026-12-12-iteration1-overview.md)

## Global Constraints

- Java release `25` (`<maven.compiler.release>25</maven.compiler.release>`), Spring Boot `4.1.1`, virtual threads เปิด (`spring.threads.virtual.enabled: true`)
- Base path `/api/v1`, ทุก endpoint คืน `ApiResponse<T>` (`status`, `errorCode`, `errorDesc`, `displayMessage`, `data`, `requestId`), HTTP status ต้องถูกต้องเสมอ
- Business error = `throw new BusinessException(ErrorCode.X)` จาก service เท่านั้น. `code()` = `"ERR_" + name()`. System error = HTTP number เป็น string
- ทุก error code มีข้อความใน `messages_th.properties` และ `messages_en.properties` (key `error.{NAME}`)
- เงินเป็น `long` satang (Iteration 1 ยังไม่มีเงิน แต่ห้ามใช้ `double` ในที่ใดเลย). เวลาใช้ `Clock` ที่ inject (`@Bean Clock`) ห้ามเรียก `Instant.now()` / `LocalDate.now()` ตรง ๆ
- ทุก controller method มี `@PreAuthorize` (public endpoint ใช้ `@PreAuthorize("permitAll()")`)
- DTO เป็น `record`, map entity ↔ DTO ด้วย MapStruct
- ห้ามต่อ string เป็น SQL. Native SQL/JdbcClient ต้องมี `company_id = :companyId` และรับค่าจาก `TenantContext.require()` เท่านั้น
- Redis key ของข้อมูลร้านขึ้นต้นด้วย `c:{companyId}:`, file path ขึ้นต้นด้วย `{companyId}/`
- `spring.jpa.open-in-view: false`, `spring.jpa.hibernate.ddl-auto: validate`, schema มาจาก Flyway เท่านั้น
- Flyway: ไฟล์ `src/main/resources/db/migration/V{n}__{snake_case}.sql`. **ห้ามแก้ไฟล์ที่ commit แล้ว** ถ้าต้องเปลี่ยนให้เพิ่ม V ถัดไป. Iteration 1 มีแค่ `V1__init_schema.sql`; Iteration 2 เริ่มที่ `V2__…`. ตั้งค่า `spring.flyway.user/password` = `FLYWAY_USERNAME/PASSWORD` (role `vendora_owner`) แยกจาก user ของแอป (`vendora_app` ที่ไม่มีสิทธิ์ DDL), `clean-disabled: true` ทุก profile, `validate-on-migrate: true`, `baseline-on-migrate: false`. Data seed ห้ามอยู่ใน migration (ใช้ `DevSeedRunner`)
- Password: `DelegatingPasswordEncoder` default `bcrypt` cost `12`. Policy BR-U2: 8–72 ตัว, มีทั้งตัวอักษรและตัวเลข, ไม่เท่ากับ email
- ห้าม comment ยกเว้นอธิบาย "ทำไม". Test ใช้ Testcontainers (`postgres:17-alpine`, `redis:7-alpine`) ห้าม H2. ชื่อ test อ้าง business rule เมื่อมี เช่น `BR_C8_cannotDisableLastAdmin`
- Commit: `type(scope): VDR-{nnn} subject` + trailer `Co-Authored-By`. ห้าม push
- ค่า limit/TTL อยู่ใน `vendora.*` `@ConfigurationProperties` + `@Validated` ห้าม magic number
- **Logging (ผู้ใช้สั่งเพิ่ม):**
  - Config ใน `logback-spring.xml`:
    - dev/test log แบบอ่านง่าย
    - sit/prod เป็น JSON (logstash encoder) ทั้งบน console และ rolling file `logs/vendora-api.log` (50MB/ไฟล์, เก็บ 14 วัน, รวมไม่เกิน 1GB, async + `neverBlock`)
  - ทุกบรรทัดมี MDC `requestId`, `companyId`, `userId`: `RequestIdFilter` ใส่ `requestId`, `JwtAuthFilter` ใส่อีก 2 ตัว และ clear ใน `finally`
  - ทุก class ที่มี logic ใช้ `private static final Logger log = LoggerFactory.getLogger(X.class)`
  - Level ตาม doc 09 §6:
    - business error = INFO ไม่มี stack
    - tenant mismatch / 404 ข้ามร้าน / 401–403 ซ้ำจาก IP = WARN
    - 5xx = ERROR + stack
  - Event สำคัญ log INFO 1 บรรทัด: login สำเร็จ/ล้มเหลว, สมัครร้าน, verify, suspend/activate, ส่งอีเมล
  - ห้าม log password, token, เลขบัญชีเต็ม, เบอร์โทรเต็ม (mask `08x-xxx-1234`)
- **Comment:** เขียนเท่าที่จำเป็นให้รู้ว่าทำอะไร สั้น ๆ ไม่ต้องอธิบายยาว
- **Config ง่าย (ผู้ใช้สั่งเพิ่ม):**
  - ทุกค่าที่ต่างกันตาม environment (DB, Redis, SMTP, storage provider, secret, domain) อ่านจาก env เท่านั้น
  - Local dev เก็บในไฟล์ `.env` ไฟล์เดียว: `spring.config.import: optional:file:.env[.properties]` ใน profile dev
  - เปลี่ยน DB = แก้ `DB_URL`/`DB_USERNAME`/`DB_PASSWORD` แล้ว restart ไม่ต้องแก้โค้ด
  - README มีตาราง env ครบทุกตัว (ชื่อ, ค่าตัวอย่าง, ใช้ทำอะไร)
  - ค่า business อยู่ใน `vendora.*` (`VendoraProperties`) ที่เดียว
- **กัน server ล่ม (ผู้ใช้สั่งเพิ่ม):**
  - `GlobalExceptionHandler` จับทุก exception ไม่ให้หลุดถึง Tomcat, `server.error.include-stacktrace: never`
  - Timeout:
    - DB: Hikari `connection-timeout` 3s, `statement_timeout` 10s, `lock_timeout` 3s, `leak-detection-threshold` 30s
    - Redis: 500ms
    - SMTP: connect 5s, read/write 10s
    - Tomcat: `connection-timeout` 10s
  - จำกัดขนาด: multipart 5/6MB, header 16KB, `max-swallow-size`
  - Rate limit ทุก public endpoint (VDR-106)
  - งาน `@Scheduled` (outbox) ต้องจับ exception ในทุกรอบ ไม่ให้ scheduler ตาย + `ErrorHandler` ที่ log ERROR
  - Redis ล่ม:
    - rate limit ทั่วไป fail-open พร้อม log ERROR เพื่อให้ร้านยังขายได้ แต่ login + lockout fail-closed (503) ตาม doc 05 §7
    - cache ให้ fallback ไป DB
    - **ยกเว้น `TokenVersionCache` ที่ต้อง fallback ไป DB เสมอ** (ไม่ fail-open เรื่องสิทธิ์)
  - JVM: `-XX:MaxRAMPercentage=70 -XX:+ExitOnOutOfMemoryError -XX:+HeapDumpOnOutOfMemoryError -XX:HeapDumpPath=/tmp` + container `restart: unless-stopped`
  - `server.shutdown: graceful` (20s)
  - Actuator liveness/readiness ที่ port 8081
  - Test ของข้อนี้:
    - VDR-103 `uncaught_returns500WithRequestIdInMessage`
    - VDR-106 เพิ่ม `redisDown_rateLimitFailsOpen`
    - VDR-109 เพิ่ม `workerSurvivesExceptionInOneRun`

## Review Focus

1. **รหัสผ่านภาษาไทย:** BR-U2 นับ 72 *ตัวอักษร* แต่ bcrypt รับได้ 72 *byte*. อักษรไทย 1 ตัวใช้ 3 byte ใน UTF-8 รหัสไทย 30 ตัวจึงทำให้ `BCryptPasswordEncoder` โยน `IllegalArgumentException` → 500. ที่ควรเป็น: ตอบ `ER-001-008 PASSWORD_POLICY` เมื่อเกิน 72 byte. Test อยู่ใน VDR-107 `PasswordPolicyTest`
2. **slug ที่ผู้ใช้พิมพ์ไม่ตรงรูป:** ถ้าพิมพ์ `" Vendora-Coffee "` ระบบควร trim และแปลงเป็นตัวเล็กก่อนเช็ค availability, reserved word และ unique เสมอ ไม่ใช่ตอบว่าไม่ valid. Test อยู่ใน VDR-111 `SlugPolicyTest`
3. **อีเมลตัวพิมพ์ต่างกันต้องไม่หลบ lockout:** login ด้วย `Owner.Coffee@…` ต้องสำเร็จได้ (citext) และนับครั้งที่ผิดรวมกับ `owner.coffee@…`. ที่ทำได้: Redis key ของ lockout ใช้อีเมลที่ lower-case แล้ว. Test อยู่ใน VDR-107
4. **เวลาเปิดร้านที่ข้ามเที่ยงคืน:** เช่น 18:00–02:00. ตอน 01:30 วันอังคาร ร้านต้องนับว่า "เปิด" ตามชั่วโมงของวันจันทร์ และคำนวณตาม `Asia/Bangkok` ไม่ใช่ timezone ของ server. Test อยู่ใน VDR-113 `BusinessHoursEvaluatorTest`
5. **refresh พร้อมกันด้วย token ตัวเดียว (2 แท็บ / double click):** ต้องไม่ออก token ใหม่ 2 ตัวจาก token เดียว. ตัวแรกได้ token ใหม่ ตัวที่สองเข้า reuse detection. ที่ทำได้: lock row ด้วย `SELECT … FOR UPDATE`. ฝั่ง frontend serialize ข้ามแท็บด้วย `navigator.locks` (web VDR-132). Test อยู่ใน VDR-108 `concurrentRefresh_issuesExactlyOneNewToken`

---

## File Structure (สิ่งที่ Iteration 1 สร้าง)

```
vendora_backend/
  pom.xml, mvnw, .mvn/, .gitignore, .env.example, docker-compose.dev.yml, README.md
  docker/postgres-init/01-roles.sql
  scripts/ci-local.sh, scripts/export-openapi.sh
  src/main/java/com/vendora/
    VendoraApplication.java
    common/
      config/        VendoraProperties (record tree ของ vendora.*), ClockConfig
      response/      ApiResponse, PageResponse, CursorResponse
      error/         ErrorCode, BusinessException, GlobalExceptionHandler, ConstraintErrorMapper, FieldErrorDto
      web/           RequestIdFilter, ClientIpResolver, CookieRequestGuard
      i18n/          MessageSourceConfig, Messages
      persistence/   BaseEntity, TenantScopedEntity, JpaConfig
      tenant/        TenantContext, TenantIdentifierResolver, TenantFilter, ShopSlugResolver, CompanyStatusCache
      security/      SecurityConfig, JwtService, JwtProperties, JwtAuthFilter, CurrentPrincipal, PrincipalType,
                     SecurityUtils, JwtSecretGuard, TokenVersionCache, ApiAuthEntryPoint, ApiAccessDeniedHandler,
                     PasswordPolicy, TokenHasher
      ratelimit/     RateLimitRule, RateLimited, RateLimitAspect, RateLimitService
      storage/       FileStorageService, LocalFileStorageService, ImageProcessor, StoredFile
      audit/         AuditLog, AuditLogRepository, AuditLogService, AuditAction
      notification/  OutboxMessage, OutboxRepository, OutboxService, OutboxWorker, EmailSender, SmtpEmailSender, EmailTemplate
    auth/            StaffAuthController, StaffAuthService, LoginAttemptService, RefreshTokenService, RefreshToken(+Repository),
                     ActionTokenService, ActionToken(+Repository), GuestCookieService, CustomerAuthController, CustomerAuthService,
                     AuthCookieWriter, dto/*
    company/         Company, CompanyStatus, ShopType, ThemePreset, CompanyPaymentSettings, BusinessHour (+Repositories),
                     SignupController/Service, SlugPolicy, OnboardingController/Service, SettingsController, CompanySettingsService,
                     PublicShopController, PublicShopService, BusinessHoursEvaluator, Capability, Capabilities, CompanyQueryService, dto/*, mapper/*
    staff/           User, UserRole, UserStatus, UserRepository, StaffController, StaffService, UserAccountService, dto/*, mapper/*
    loyalty/         Customer, CustomerRepository, CustomerAccountService, dto/*
    platform/        PublicHealthController, ConsoleCompanyController, ConsoleUserController, ConsoleAuditController,
                     ConsoleDashboardController, ConsoleSystemController, ConsoleService, BootstrapSuperAdminRunner, DevSeedRunner, dto/*
  src/main/resources/
    application.yml, application-dev.yml, application-sit.yml, application-prod.yml
    db/migration/V1__init_schema.sql
    messages_th.properties, messages_en.properties
    templates/email/{verify-email,invite,reset-password}_{th,en}.html
  src/test/java/com/vendora/
    support/         AbstractIntegrationTest, TestDataFactory, AuthHelper, CapturingEmailSender, MutableClock, TestSecuredController
    architecture/    ModuleBoundaryTest
    tenant/          TenantIsolationTest, TenantEndpointMatrix
    ...ต่อโมดูลตามที่แต่ละ task ระบุ
```

`users` มี `company_id` ที่เป็น NULL ได้ (SUPER_ADMIN) ส่วน `company_payment_settings` และ `business_hours` ใช้ `company_id` เป็น PK จึง **ไม่ใช้** `@TenantId`. Repository ของ entity เหล่านี้ต้องมี `companyId` ทุก method (`findByIdAndCompanyId`, `findByCompanyId`) และ service ส่ง `TenantContext.require()` ให้. `TenantIsolationTest` (VDR-119) เป็นตัวพิสูจน์. Iteration 1 มีแค่ `Customer` ที่ extends `TenantScopedEntity`.

---

### Task VDR-101: Scaffold โปรเจกต์ + dev stack + base test

**Files:**
- Create: `pom.xml`, `mvnw`, `.mvn/wrapper/maven-wrapper.properties`, `.gitignore`, `.env.example`, `README.md`
- Create: `docker-compose.dev.yml`, `docker/postgres-init/01-roles.sql`, `scripts/ci-local.sh`
- Create: `src/main/java/com/vendora/VendoraApplication.java`, `common/config/VendoraProperties.java`, `common/config/ClockConfig.java`
- Create: `src/main/resources/application.yml`, `application-dev.yml`, `application-sit.yml`, `application-prod.yml`
- Create: `src/main/java/com/vendora/platform/PublicHealthController.java`
- Test: `src/test/java/com/vendora/support/AbstractIntegrationTest.java`, `support/MutableClock.java`, `platform/PublicHealthControllerTest.java`

**Interfaces:**
- Produces: `AbstractIntegrationTest` (`@SpringBootTest(webEnvironment = RANDOM_PORT)`, `@ActiveProfiles("test")`, static `PostgreSQLContainer("postgres:17-alpine")` + `GenericContainer("redis:7-alpine")` with `@ServiceConnection`, RestAssured `port` setup, `@Autowired MutableClock clock`, clean DB ด้วย `TRUNCATE … RESTART IDENTITY CASCADE` ทุกตาราง ยกเว้น `flyway_schema_history` ใน `@BeforeEach`, `FLUSHALL` Redis)
- Produces: `MutableClock extends Clock` (`setInstant(Instant)`, `advance(Duration)`) registered เป็น `@Primary @Bean Clock` ใน `@TestConfiguration`
- Produces: `VendoraProperties` record tree ตาม `vendora.*` ของ doc 10 §3 (ใช้เฉพาะ `baseDomain`, `security`, `storage`, `outbox`, `cache` ใน Iteration 1; field อื่นใส่ไว้ได้ไม่ต้องใช้)

- [ ] **Step 1: เตรียม toolchain (ทำครั้งเดียว ต้องได้อนุมัติ download ก่อน — ดู overview)**

Run: `brew install --cask temurin@25 && brew install maven && cd /Users/iesuser/work_spec/GIT/vendora_backend && mvn -N wrapper:wrapper -Dmaven=3.9.11`
Expected: `./mvnw -v` แสดง `Java version: 25` (ตั้ง `JAVA_HOME=$(/usr/libexec/java_home -v 25)` ใน `scripts/ci-local.sh` และ README)

- [ ] **Step 2: เขียน `pom.xml`** — parent `spring-boot-starter-parent:4.1.1`; dependency: web, security, data-jpa, jdbc, validation, data-redis, mail, thymeleaf, actuator, aop, flyway-core + flyway-database-postgresql, postgresql, nimbus-jose-jwt, bucket4j_jdk17-core + bucket4j_jdk17-lettuce, mapstruct + processor, tika-core, thumbnailator, springdoc-openapi-starter-webmvc-ui, logstash-logback-encoder; test: spring-boot-starter-test, spring-security-test, testcontainers-postgresql, testcontainers-junit-jupiter, spring-boot-testcontainers, rest-assured, archunit-junit5. Plugin: spotless (palantir), jacoco (check `service` package line ≥ 0.80), mapstruct `-Amapstruct.defaultComponentModel=spring`. ใส่ version ทุก lib ที่ parent ไม่คุมไว้ใน `<properties>`

- [ ] **Step 3: เขียน `application.yml` ตาม doc 10 §3 ทุกบรรทัด** + `application-dev.yml` (springdoc เปิด, `vendora.security.*` default dev, log แบบ console) + `application-test.yml` ใน `src/test/resources` (secret ทดสอบ 32+ byte, `vendora.outbox.poll-interval: PT1H` เพื่อให้ test เรียก worker เอง)

- [ ] **Step 4: `docker-compose.dev.yml`** — `postgres:17-alpine` (port 5432, mount `docker/postgres-init`), `redis:7-alpine` (port 6379, `--requirepass ${REDIS_PASSWORD}`), `axllent/mailpit` (1025/8025). `01-roles.sql` สร้าง role `vendora_owner` (เป็นเจ้าของ DB, ใช้กับ Flyway) และ `vendora_app` (`GRANT SELECT, INSERT, UPDATE, DELETE` บนทุก table + `USAGE` บน sequence ผ่าน `ALTER DEFAULT PRIVILEGES FOR ROLE vendora_owner`). `.env.example` ใส่ค่า dev ของทุก env ใน doc 10 §2 (`SMTP_HOST=localhost`, `SMTP_PORT=1025`, `BASE_DOMAIN=vendora.localhost`)

- [ ] **Step 5: เขียน test ที่ fail ก่อน**

```java
class PublicHealthControllerTest extends AbstractIntegrationTest {
    @Test void health_returnsUpWrappedInApiResponse() {
        given().get("/api/v1/public/health").then().statusCode(200)
            .body("status", equalTo("C")).body("errorCode", equalTo("0000"))
            .body("data.status", equalTo("UP"));
    }
}
```

- [ ] **Step 6: Run** `./mvnw -q test -Dtest=PublicHealthControllerTest` → Expected: FAIL (compile error: `ApiResponse` ยังไม่มี; ให้สร้าง `ApiResponse` แบบน้อยที่สุดก่อน แล้ว VDR-103 ค่อยทำให้ครบ)

- [ ] **Step 7: Implement** `PublicHealthController` `GET /api/v1/public/health` → `ApiResponse.success(Map.of("status","UP"))` และ `ApiResponse<T>` record แบบน้อยที่สุด. ตอนนี้ยังไม่มี Security config ให้ใช้ `SecurityFilterChain` ชั่วคราวที่ `permitAll` (VDR-105 แทนที่)

- [ ] **Step 8: Run** `./mvnw -q test` → Expected: PASS. `scripts/ci-local.sh` = `./mvnw -B spotless:check verify` (ต้องเขียวทุกครั้งก่อน commit ทุก task)

- [ ] **Step 9: Commit** — `git checkout -b feature/VDR-101-scaffold` แล้ว `git add -A && git commit -m "chore(build): VDR-101 scaffold vendora-api with dev stack"`

---

### Task VDR-102: Flyway V1 schema

**Files:**
- Create: `src/main/resources/db/migration/V1__init_schema.sql`
- Test: `src/test/java/com/vendora/schema/SchemaMigrationTest.java`

**Interfaces:**
- Produces: schema ครบ 25 ตารางตาม doc 06 §3 (รวม catalog/order ที่ Iteration หลังใช้) + ชื่อ constraint ตรงกับที่ `ConstraintErrorMapper` (VDR-103) ใช้

- [ ] **Step 1: Test ที่ fail**

```java
class SchemaMigrationTest extends AbstractIntegrationTest {
    @Autowired JdbcClient jdbc;
    @Test void v1_createsAll25Tables() { /* count information_schema.tables where table_schema='public' and table_name<>'flyway_schema_history' == 25 */ }
    @Test void BR_C1_slugCheckRejectsUppercaseAndTooShort() { /* insert companies slug 'Ab' → DataIntegrityViolationException */ }
    @Test void compositeFk_rejectsCrossTenantReference() { /* 2 companies; insert products of company A referencing category of company B → violation */ }
    @Test void users_superAdminMustHaveNullCompany() { /* role SUPER_ADMIN + company_id → violation; ADMIN_COMPANY + null → violation */ }
    @Test void namedConstraintsExist() { /* pg_constraint has companies_slug_key, users_email_key, customers_company_id_phone_key, customers_company_id_email_key */ }
    @Test void flywayHistory_hasV1Success() { /* flyway_schema_history: version '1', success = true */ }
    @Test void appRole_cannotRunDdl() { /* connect as vendora_app (สร้างใน test init script เดียวกับ docker/postgres-init/01-roles.sql) → CREATE TABLE x() fails with permission denied */ }
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest=SchemaMigrationTest` → Expected: FAIL (no tables)
- [ ] **Step 3: คัดลอก DDL จาก doc 06 §3 ทั้งก้อน** ลง `V1__init_schema.sql` ไม่แก้ semantics. ตั้งชื่อ constraint ที่ doc 09 §3.1 ต้องใช้ให้ตรงชื่อนั้นทุกตัว (`uq_categories_name`, `uq_products_sku`, `uq_tables_name`, `uq_bills_open_table`, `uq_payments_active_per_bill`, `products_stock_qty_check`, `customers_points_balance_check`) และรวม column `preferred_payment_method` ที่เพิ่มทีหลัง
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(db): VDR-102 add V1 init schema`

---

### Task VDR-103: Response / error / i18n / request id

**Files:**
- Create: `common/response/{ApiResponse,PageResponse,CursorResponse}.java`, `common/error/{ErrorCode,BusinessException,GlobalExceptionHandler,ConstraintErrorMapper,FieldErrorDto}.java`
- Create: `common/i18n/{MessageSourceConfig,Messages}.java`, `common/web/RequestIdFilter.java`
- Create: `src/main/resources/messages_th.properties`, `messages_en.properties` (fallback), `src/main/resources/db/migration/V2__app_messages.sql`
- Create: `common/i18n/{DbMessageSource,AppMessage,AppMessageRepository,MessageKey,PublicMessagesController}.java`
- Test: `common/i18n/{DbMessageSourceTest,PublicMessagesTest,MessageCatalogTest}.java`, `common/error/ErrorCodeMessagesTest.java`, `common/error/GlobalExceptionHandlerTest.java`, `support/TestErrorController.java`

**Interfaces:**
- Produces: `record ApiResponse<T>(String status, String errorCode, String errorDesc, String displayMessage, T data, String requestId)`. Static: `success(T data)`, `success(T data, String displayMessage)`, `error(ErrorCode, String displayMessage, Object details, String requestId)`, `systemError(HttpStatus, String displayMessage, String requestId)`. ตอนสำเร็จ: `status="C"`, `errorCode="0000"`, `errorDesc="SUCCESS"`
- Produces: `enum ErrorCode { …; HttpStatus httpStatus(); String description(); String code(); String messageKey(); }` ครบทุกตัวใน doc 09 §4 (ทุกหมวด ใส่ตั้งแต่ตอนนี้)
- Produces: `BusinessException(ErrorCode)`, `BusinessException(ErrorCode, Object details, Object... messageArgs)`
- Produces: `Messages.get(String key, Object... args)` อ่าน locale จาก `LocaleContextHolder` (`AcceptHeaderLocaleResolver`, supported `th`,`en`, default `th`)
- **ข้อความทั้งหมดเก็บใน DB (ผู้ใช้สั่ง: แก้ label ง่าย ทั้ง th/en ทั้ง error/warning/success/validation และ frontend ดึงจาก backend):**
  - Migration `V2__app_messages.sql` สร้างตาราง:
    ```sql
    app_messages (
      message_key VARCHAR(150),
      locale VARCHAR(5) CHECK (locale IN ('th','en')),
      category VARCHAR(12) CHECK (category IN ('ERROR','VALIDATION','WARNING','SUCCESS','INFO','EMAIL')),
      message VARCHAR(1000) NOT NULL,
      updated_at TIMESTAMPTZ NOT NULL DEFAULT now(),
      updated_by BIGINT,
      PRIMARY KEY (message_key, locale)
    )
    ```
    พร้อม `INSERT` ข้อความเริ่มต้นครบทุก key ทั้ง 2 ภาษา. นี่เป็น reference data จึงยกเว้นกฎ "ห้ามมี data ใน migration" ซึ่งใช้กับ demo data เท่านั้น การเพิ่ม key ใหม่ในอนาคตทำด้วย migration `INSERT … ON CONFLICT DO NOTHING` เพื่อไม่ทับข้อความที่ admin แก้ไว้
  - `DbMessageSource extends AbstractMessageSource` เป็น `@Primary MessageSource`:
    - อ่าน `app_messages` ทั้งตารางเข้า cache ใน memory แบบ `Map<locale, Map<key, MessageFormat>>`
    - cache invalidate ข้าม instance ผ่าน Redis key `msg:version` ที่เช็คทุก 30 วิ และ invalidate ทันทีเมื่อแก้จาก console
    - parent fallback = `messages_th/en.properties` ใช้เฉพาะตอน DB ไม่มี key หรือ DB ล่มตอน start (กัน server ล่มเพราะ DB เดียว)
    - `GlobalExceptionHandler`, Bean Validation (ผ่าน `LocalValidatorFactoryBean`), อีเมล และ `ApiResponse.success` ใช้ตัวนี้ตัวเดียว
  - Key แบ่งตามหมวด:
    - `error.*` (ERROR)
    - `validation.*` (VALIDATION)
    - `warning.*` (WARNING) เช่น `warning.slug.changeBreaksLinks`
    - `success.*` (SUCCESS) เช่น `success.saved`, `success.staff.invited`
    - `email.*` (EMAIL subject)
  - `ApiResponse.success(data)` ใช้ `success.default`. Controller ระบุ key ได้ผ่าน `ApiResponse.success(data, MessageKey.of("success.staff.invited"))` ซึ่ง resolve ตามภาษาของ request
  - Endpoint:
    - `GET /api/v1/public/messages?locale=th|en` → `{ version, messages: { key: text } }`
      - ส่งเฉพาะ category ที่ frontend ใช้: VALIDATION, WARNING, SUCCESS, ERROR, INFO
      - มี `ETag` = version และตอบ `304` เมื่อตรงกับ `If-None-Match`
      - มี rate limit PUBLIC_GET
    - Console (VDR-117):
      - `GET /console/messages?q=&category=&locale=` แบบ page
      - `PUT /console/messages/{key}` body `{ th, en }` → audit `MESSAGE_UPDATED` + bump `msg:version`
      - ห้ามลบ key, ห้ามเพิ่ม key ใหม่จาก UI (key มาจากโค้ด)
      - ตรวจ placeholder `{0}` ให้ตรงกับข้อความเดิม ไม่งั้น `VALIDATION`
  - Test เพิ่ม:
    - `DbMessageSourceTest`: `dbMessageOverridesPropertiesFallback`, `missingInDb_fallsBackToProperties`, `updateViaConsole_visibleImmediately`, `placeholderArgsFormatted`
    - `PublicMessagesTest`: `returnsLocaleMap_withEtag_304OnMatch`, `emailCategoryNotExposed`
    - `MessageCatalogTest.everyKeyHasThAndEn` (นับใน DB หลัง migrate)
  - ฝั่ง frontend (web plan VDR-132/135/140):
    - `api-client` มี `loadMessages(locale)` ที่ cache ตาม ETag
    - ข้อความ error/validation/warning/success ทั้งหมดใช้ข้อความจาก backend
    - เฉพาะ label ของ UI (ปุ่ม/เมนู) ยังอยู่ใน JSON ของ frontend
- Produces (ผู้ใช้สั่งเพิ่ม — validation message):
  - `LocalValidatorFactoryBean` ใช้ `DbMessageSource` ตัวเดียวกัน ข้อความ Bean Validation จึงแปลตาม `Accept-Language`
  - DTO ใช้ key แบบ `{validation.required}`, `{validation.size}`, `{validation.email}`, `{validation.pattern.phone}`, `{validation.pattern.slug}`, `{validation.pattern.hex}`, `{validation.pattern.promptpay}`, `{validation.pattern.bankAccount}` ใน `messages_th/en.properties`
  - ทุก constraint ที่ใช้ในโปรเจกต์ต้องมีข้อความทั้ง 2 ภาษา
  - `fieldErrors[]` = `{field, code, message}` และ message แปลแล้ว
  - Test เพิ่ม:
    - `validationFieldMessage_isLocalizedThAndEn`
    - `ErrorCodeMessagesTest.everyValidationKeyHasThaiAndEnglish` (สแกน `validation.*` ใน bundle th ต้องมีใน en ครบ และกลับกัน)
- Produces: `RequestIdFilter` (order สูงสุด): ULID ใหม่ หรือรับ `X-Request-Id` ถ้าตรง `^[0-9A-Za-z-]{8,64}$` → MDC `requestId` + response header `X-Request-Id`
  - อ่าน `X-Client` (ค่าที่รับ: `backoffice|storefront|native`, อื่น ๆ → `unknown`) และ `X-Client-Version` (`^[0-9A-Za-z.+-]{1,32}$`) ใส่ MDC `client`, `clientVersion` (ตั้งค่า logback ให้ใส่ 2 key นี้ด้วย)
  - ภาษาของ request มาจาก `Accept-Language` (th/en, ค่าอื่น → `th`) ใช้กับ displayMessage, validation และข้อความ success
  - Test: `requestIdFromHeaderIsEchoed_invalidOneReplaced`, `clientHeadersAppearInMdc`

- [ ] **Step 1: Test ที่ fail**

```java
class ErrorCodeMessagesTest {
    @ParameterizedTest @EnumSource(ErrorCode.class)
    void everyErrorCodeHasThaiAndEnglishMessage(ErrorCode c) { /* load both bundles; key c.messageKey() present & non-blank in each */ }
    @Test void systemMessagesExist() { /* error.system.400/401/403/404/405/500 in both */ }
}
class GlobalExceptionHandlerTest extends AbstractIntegrationTest {
    @Test void businessException_mapsStatusAndCode()      // TestErrorController throws LAST_ADMIN → 409, errorCode "ER-001-012 LAST_ADMIN"
    @Test void validation_returnsFieldErrors()            // POST {} → 400 ER-000-001 VALIDATION, data.fieldErrors[0].field == "name"
    @Test void malformedJson_returnsMalformedRequest()    // body "{" → 400 ER-000-002 MALFORMED_REQUEST
    @Test void unknownRoute_returnsSystem404()            // GET /api/v1/nope → 404, errorCode "404"
    @Test void slugUniqueViolation_mapsToSlugTaken()      // insert same slug twice via endpoint → 409 ER-002-001 SLUG_TAKEN
    @Test void acceptLanguageEn_returnsEnglishDisplayMessage()
    @Test void uncaught_returns500WithRequestIdInMessage() // displayMessage contains requestId, body has no stack trace
    @Test void everyResponseHasRequestIdHeaderAndField()
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest='ErrorCodeMessagesTest,GlobalExceptionHandlerTest'` → Expected: FAIL
- [ ] **Step 3: Implement** ตาม mapping table doc 09 §3. `ConstraintErrorMapper.map(DataIntegrityViolationException) -> ErrorCode` อ่านชื่อ constraint จาก `org.hibernate.exception.ConstraintViolationException#getConstraintName()` หรือ `PSQLException#getServerErrorMessage().getConstraint()`; ไม่รู้จัก → `DATA_CONFLICT`. ข้อความไทยคัดลอกจาก doc 09 §4 ทุกตัว ภาษาอังกฤษแปลให้สั้นและสุภาพ. `TestErrorController` อยู่ใน test source เท่านั้น (path `/api/v1/__test/**`)
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(common): VDR-103 api response, error handling and i18n messages`

---

### Task VDR-104: Persistence base + tenant context + Customer entity

**Files:**
- Create: `common/persistence/{BaseEntity,TenantScopedEntity,JpaConfig}.java`, `common/tenant/{TenantContext,TenantIdentifierResolver}.java`
- Create: `loyalty/entity/Customer.java`, `loyalty/repository/CustomerRepository.java`
- Test: `common/tenant/TenantScopingTest.java`

**Interfaces:**
- Produces: `BaseEntity` (`id` IDENTITY, `createdAt` `@CreatedDate`, `updatedAt` `@LastModifiedDate`, `@Version int version`). `JpaConfig` เปิด `@EnableJpaAuditing(dateTimeProviderRef = "auditingDateTimeProvider")` และใช้ `Clock`
- Produces: `TenantScopedEntity extends BaseEntity` มี `@TenantId @Column(name="company_id", nullable=false, updatable=false) Long companyId` + getter
- Produces: `final class TenantContext`: `static Optional<Long> current()`, `static long require()` (ไม่มี tenant → `IllegalStateException("No tenant in context")`), `static <T> T callAs(long companyId, Supplier<T>)`, `static void runAs(long companyId, Runnable)`, package-private `set/clear` ให้ `TenantFilter` ใช้. เก็บใน `ThreadLocal`
- Produces: `TenantIdentifierResolver implements CurrentTenantIdentifierResolver<Long>` ลงทะเบียนผ่าน `HibernatePropertiesCustomizer` (`hibernate.tenant_identifier_resolver`). ไม่มี tenant → คืน `TenantIdentifierResolver.NO_TENANT = 0L`, `isRoot()` คืน `false` เสมอ
- **ตัดสินใจ (ต่างจากถ้อยคำใน doc 05 §4.2):** Hibernate 7 ไม่ยอมให้ resolver คืน null จึงใช้ sentinel `0L` แทน ผลยังเป็น fail-closed: ถ้าไม่มี tenant การอ่าน tenant entity จะได้ผลว่าง และการเขียนจะชน FK `companies(id)` จน error
- Produces: `CustomerRepository extends JpaRepository<Customer, Long>`: `Optional<Customer> findByPhone(String)`, `Optional<Customer> findByEmailIgnoreCase(String)`

- [ ] **Step 1: Test ที่ fail**

```java
class TenantScopingTest extends AbstractIntegrationTest {
    @Test void insert_setsCompanyIdFromContext()            // runAs(A) save customer → row.company_id == A
    @Test void find_inOtherTenant_returnsEmpty()            // saved in A; callAs(B, findById) → Optional.empty
    @Test void derivedQuery_isScoped()                      // same phone in A and B; callAs(A, findByPhone) returns A's only
    @Test void noTenant_readReturnsNothing_writeFails()     // outside runAs: findAll() empty; save → DataIntegrityViolationException
    @Test void contextIsClearedAfterRunAs()                 // after runAs, current() empty
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest=TenantScopingTest` → Expected: FAIL
- [ ] **Step 3: Implement** ตาม Interfaces. ใน test ให้สร้าง company ด้วย `TestDataFactory.company(slug, ShopType)` ผ่าน `JdbcClient` (factory นี้โตไปเรื่อย ๆ ในแต่ละ task)
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(tenant): VDR-104 tenant context and hibernate tenant id`

---

### Task VDR-105: Security core — JWT, filters, token version, company status

**Files:**
- Create: `common/security/{SecurityConfig,JwtService,JwtProperties,JwtAuthFilter,CurrentPrincipal,PrincipalType,SecurityUtils,JwtSecretGuard,TokenVersionCache,ApiAuthEntryPoint,ApiAccessDeniedHandler,TokenHasher}.java`
- Create: `common/tenant/{TenantFilter,CompanyStatusCache}.java`, `common/web/CookieRequestGuard.java`
- Create: `company/entity/{Company,CompanyStatus,ShopType,ThemePreset}.java`, `company/repository/CompanyRepository.java`
- Create: `staff/entity/{User,UserRole,UserStatus}.java`, `staff/repository/UserRepository.java`
- Test: `common/security/{JwtServiceTest,JwtSecretGuardTest,SecurityFilterChainTest}.java`, `support/TestSecuredController.java`, `support/AuthHelper.java`

**Interfaces:**
- Produces: `record CurrentPrincipal(PrincipalType type, long id, String role, Long companyId, int tokenVersion)`; `enum PrincipalType { STAFF, CUSTOMER }`
- Produces: `JwtService`: `String issueAccess(CurrentPrincipal p)`, `CurrentPrincipal verify(String jwt)` (โยน `BadCredentialsException` เมื่อ signature/aud/iss ผิด, `CredentialsExpiredException` เมื่อหมดอายุ). Claims: `sub, typ, role, cid (ไม่มีถ้า null), tv, jti, iat, exp, iss=vendora, aud=vendora-api`. Header `kid` = `current-kid`. ตรวจได้ทั้ง current secret และ previous secret (header `kid` ≠ current → ใช้ previous)
- Produces: `JwtSecretGuard implements ApplicationRunner` — profile ไม่ใช่ `dev`/`test` และ secret ว่าง/เท่ากับค่า default ใน `application-dev.yml`/สั้นกว่า 32 byte หลัง base64 decode → `IllegalStateException` (app ไม่ start). ใช้กติกาเดียวกันกับ `GUEST_COOKIE_SECRET`
- Produces: `TokenVersionCache`: `int current(PrincipalType, long id)` (Redis `tv:{typ}:{id}` TTL 1h, miss → DB), `void bump(PrincipalType, long id)` (DB `token_version + 1` + เขียน Redis ใน transaction เดียวกันผ่าน `TransactionSynchronization.afterCommit`)
- Produces: `CompanyStatusCache`: `CompanyStatus status(long companyId)` (Redis `c:{cid}:status` TTL = `vendora.cache.company-status-ttl` 60s), `void evict(long companyId)`
- Produces: `TenantFilter` (หลัง `JwtAuthFilter`) ตาม doc 05 §4.2: `/api/v1/admin/**` → ต้องมี principal STAFF ที่มี role ADMIN_COMPANY/EMPLOYEE และ `cid`, ถ้าร้าน `SUSPENDED` → `ER-002-004 COMPANY_SUSPENDED` 403; `/api/v1/public/shops/{slug}/**` และ `/api/v1/customer/shops/{slug}/**` → ใช้ `ShopSlugResolver` (VDR-113 ทำตัวจริง ตอนนี้ใช้ interface + impl ที่อ่าน DB ตรง); customer ที่ `cid` ≠ ร้านของ slug → `ER-001-013 TENANT_MISMATCH`; clear context ใน `finally`
- Produces: `SecurityUtils.current() -> CurrentPrincipal` (ไม่มี → `AuthenticationCredentialsNotFoundException`), `SecurityUtils.currentStaffId()`, `SecurityUtils.currentCompanyId()`
- Produces: `TokenHasher.sha256Hex(String) -> String` (64 ตัว), `TokenHasher.newOpaqueToken() -> String` (32 byte `SecureRandom` → base64url ไม่มี padding)
- Produces: `CookieRequestGuard.require(HttpServletRequest)` — header `Origin` ต้องเท่ากับ `https://{BASE_DOMAIN}` (profile dev ยอม `http://localhost:5173` และ `http://localhost:3000` ด้วย) และ `X-Requested-With: vendora` ไม่งั้น `AccessDeniedException`
- Produces: `AuthHelper` (test): `String staffToken(long userId)`, `String customerToken(long customerId, long companyId)`, `String superAdminToken(long userId)`
- Role mapping: role → `ROLE_{role}` (`ROLE_SUPER_ADMIN`, `ROLE_ADMIN_COMPANY`, `ROLE_EMPLOYEE`, `ROLE_CUSTOMER`)

- [ ] **Step 1: Test ที่ fail**

```java
class JwtServiceTest {
    @Test void issueThenVerify_roundTripsAllClaims()
    @Test void expiredToken_throwsCredentialsExpired()          // MutableClock +16m
    @Test void wrongAudience_rejected()
    @Test void tokenSignedWithPreviousSecret_stillVerifies()    // kid = previous
    @Test void superAdminToken_hasNoCidClaim()
}
class JwtSecretGuardTest {
    @Test void prodProfileWithDefaultSecret_failsStartup()
    @Test void prodProfileWith16ByteSecret_failsStartup()
    @Test void devProfileWithDefaultSecret_starts()
}
class SecurityFilterChainTest extends AbstractIntegrationTest {
    @Test void noToken_onAdminRoute_returns401System()          // errorCode "401"
    @Test void employeeToken_onConsoleRoute_returns403()
    @Test void tokenVersionBumped_oldAccessTokenRejected()      // bump → same token → 401
    @Test void BR_C6_suspendedCompany_staffGets403Suspended()   // set SUSPENDED + evict → ER-002-004 COMPANY_SUSPENDED
    @Test void suspensionTakesEffectWithinCacheTtl()            // status cached ACTIVE; update DB to SUSPENDED without evict; advance clock/expire key 60s → 403
    @Test void customerTokenOfShopA_onShopBCustomerRoute_returnsTenantMismatch()
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest='JwtServiceTest,JwtSecretGuardTest,SecurityFilterChainTest'` → Expected: FAIL
- [ ] **Step 3: Implement** — `SecurityConfig`: stateless, CSRF ปิด (ใช้ Bearer; cookie endpoints ใช้ `CookieRequestGuard`), `permitAll` สำหรับ `/api/v1/public/**`, `/api/v1/auth/login|refresh|forgot-password|reset-password|accept-invite|verify-email`, `/api/v1/signup/**`, `/api/v1/customer/shops/*/register|login|refresh|forgot-password|reset-password`, `/api/v1/docs/**` (เฉพาะ dev/sit); `/api/v1/console/**` → `hasRole('SUPER_ADMIN')`; ที่เหลือ authenticated. `@EnableMethodSecurity`. Entity `Company`/`User` map เฉพาะ column ที่ Iteration 1 ใช้ แต่ต้องผ่าน `ddl-auto: validate` (map ทุก column ที่ไม่ nullable). Redis ของ `CompanyStatusCache` ใช้ TTL จริง test จึงลบ key เอง (`redis.delete`) เพื่อจำลองว่าครบ 60 วิ
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(security): VDR-105 jwt, auth filters, token version and suspension check`

---

### Task VDR-106: Rate limiting

**Files:**
- Create: `common/ratelimit/{RateLimitRule,RateLimited,RateLimitAspect,RateLimitService}.java`, `common/web/ClientIpResolver.java`
- Test: `common/ratelimit/RateLimitTest.java` (ใช้ `TestSecuredController` เพิ่ม endpoint `/api/v1/__test/limited`)

**Interfaces:**
- Produces: `enum RateLimitRule { STAFF_LOGIN(10, PT1M, IP), CUSTOMER_AUTH(10, PT1M, IP_SLUG), FORGOT_PASSWORD(3, PT1H, EMAIL), SIGNUP(5, PT1H, IP), SLUG_AVAILABILITY(30, PT1M, IP), PUBLIC_GET(120, PT1M, IP), ADMIN(300, PT1M, USER) }` (ค่าจาก doc 08 §7)
- Produces: `@RateLimited(RateLimitRule value, String key = "")`; `key` เป็น SpEL บน argument (เช่น `"#req.email()"`) สำหรับ rule แบบ EMAIL
- Produces: `RateLimitService.consume(RateLimitRule, String key)` — เกิน → `BusinessException(RATE_LIMITED)` + `details = Map.of("retryAfterSeconds", n)`. `GlobalExceptionHandler` ใส่ header `Retry-After`. Redis key `rl:{rule}:{key}`. ใช้ email ที่ lower-case แล้วเป็น key
- Produces: `ClientIpResolver.resolve(HttpServletRequest) -> String` ใช้ `request.getRemoteAddr()` หลัง Tomcat `RemoteIpValve` (ตั้งด้วย `server.forward-headers-strategy: native` + `server.tomcat.remoteip.internal-proxies: ${TRUSTED_PROXY_REGEX}`) ห้ามอ่าน `X-Forwarded-For` เอง
- ADMIN rule ใช้กับทุก `/api/v1/admin/**` ผ่าน `HandlerInterceptor` (ไม่ต้องใส่ annotation ทุก method)

- [ ] **Step 1: Test ที่ fail** — `eleventhCallWithinMinute_returns429WithRetryAfter`, `differentIps_haveSeparateBuckets` (ตั้ง `RemoteIpValve` trust `127.0.0.1` ใน test แล้วส่ง `X-Forwarded-For`), `untrustedForwardedFor_isIgnored`, `bucketRefillsAfterWindow`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=RateLimitTest` → Expected: FAIL
- [ ] **Step 3: Implement** ด้วย `LettuceBasedProxyManager` (bucket4j-redis) + `BucketConfiguration` ของแต่ละ rule
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(security): VDR-106 redis rate limiting`

---

### Task VDR-107: Staff login + lockout + me + password policy

**Files:**
- Create: `auth/controller/StaffAuthController.java`, `auth/service/{StaffAuthService,LoginAttemptService,RefreshTokenService}.java`, `auth/entity/RefreshToken.java`, `auth/repository/RefreshTokenRepository.java`, `auth/web/AuthCookieWriter.java`, `auth/dto/{LoginRequest,LoginResponse,MeResponse,StaffUserDto,CompanySummaryDto}.java`
- Create: `common/security/PasswordPolicy.java`, `company/service/{Capability,Capabilities}.java`, `company/service/CompanyQueryService.java`
- Test: `auth/StaffLoginTest.java`, `common/security/PasswordPolicyTest.java`, `company/CapabilitiesTest.java`

**Interfaces:**
- Consumes: `JwtService`, `TokenHasher`, `RateLimited(STAFF_LOGIN)`, `UserRepository`, `CompanyStatusCache`
- Produces: `POST /api/v1/auth/login` `{email, password}` → `LoginResponse(String accessToken, long expiresIn, StaffUserDto user)` + cookie `rt` (`HttpOnly; Secure; SameSite=Strict; Path=/api/v1/auth; Max-Age=14d`). Body field `refreshToken` ส่งกลับเฉพาะเมื่อมี header `X-Client: native` (ใช้กับ Capacitor v1.1)
- Produces: `GET /api/v1/auth/me` → `MeResponse(StaffUserDto user, CompanySummaryDto company /* null for SUPER_ADMIN */, List<String> capabilities, List<String> permissions)`; `CompanySummaryDto(long id, String slug, String name, String shopType, ThemeDto theme, String status)`; `ThemeDto(String preset, String primaryHex)`
- Produces: `LoginAttemptService`: `void checkNotLocked(String emailLower, String ip)` (→ `ACCOUNT_LOCKED` + messageArgs นาทีที่เหลือ), `void recordFailure(String emailLower, String ip)`, `void reset(String emailLower)`. Redis `la:acct:{email}` (5 ครั้ง → lock `vendora.security.login.lock-duration` 15m), `la:ip:{ip}` (20 ครั้ง/15m)
- Produces: `RefreshTokenService.issue(PrincipalType, long principalId, UUID familyId /* null = family ใหม่ */, String ip, String userAgent) -> String rawToken` (VDR-108 เพิ่ม rotate/revoke)
- Produces: `PasswordPolicy.validate(String password, String email)` → `PASSWORD_POLICY` เมื่อผิด: ยาว < 8 หรือ > 72 ตัว, **UTF-8 เกิน 72 byte**, ไม่มีตัวอักษร (`\p{L}`), ไม่มีตัวเลข, เท่ากับ email (ignore case)
- Produces: `Capabilities.of(ShopType, boolean pointsEnabled) -> Set<Capability>`: RETAIL_QUEUE → `QUEUE_ORDERING, STOCK`; DINE_IN_TABLE → `TABLE_ORDERING, STOCK`; `POINTS` เมื่อ `pointsEnabled`
- Produces: `CompanyQueryService.summary(long companyId) -> CompanySummaryDto` (public service ให้ auth/platform ใช้ — ห้ามใช้ `CompanyRepository` ข้ามโมดูล)
- กติกา login: email ไม่มี / รหัสผิด → `INVALID_CREDENTIALS` (ข้อความเดียวกัน และเรียก `passwordEncoder.matches` กับ dummy hash เมื่อไม่พบ user เพื่อให้เวลาตอบใกล้กัน); status `INVITED` → `INVALID_CREDENTIALS`; `DISABLED` → `ACCOUNT_DISABLED`; ADMIN_COMPANY ที่ `email_verified_at` null → `EMAIL_NOT_VERIFIED`; ร้าน `SUSPENDED` → `COMPANY_SUSPENDED`; สำเร็จ → reset counter, `last_login_at`, audit `LOGIN_SUCCESS`; ผิด → audit `LOGIN_FAILED`
- Produces (สร้างใน task นี้เพราะ login เป็นจุดแรกที่ต้องเขียน audit): `common/audit/{AuditLog,AuditLogRepository,AuditLogService,AuditAction}`. `AuditLogService.record(AuditAction action, Long companyId, String entityType, Long entityId, Map<String,Object> detail)` อ่าน actor, IP และ UA จาก request ปัจจุบัน (`SecurityUtils` + `ClientIpResolver`); ไม่มี principal → `actor_type = GUEST` หรือ `SYSTEM` ตามบริบท. `enum AuditAction` ทั้งชุดอยู่ใน VDR-116 แต่ให้ใส่ทุกค่าตั้งแต่ task นี้. VDR-116/117 ทำส่วนอ่าน

- [ ] **Step 1: Test ที่ fail**

```java
class StaffLoginTest extends AbstractIntegrationTest {
    @Test void login_success_returnsAccessTokenAndRtCookie()       // cookie attrs: HttpOnly, Secure, SameSite=Strict, Path=/api/v1/auth
    @Test void login_emailIsCaseInsensitive()
    @Test void BR_U3_fiveFailures_locksAccountFor15Minutes()      // 6th try with correct pw → 423 ER-001-002 ACCOUNT_LOCKED; clock +15m → 200
    @Test void BR_U3_lockoutCountsAcrossEmailCase()               // 3 fails "Owner@x" + 2 fails "owner@x" → locked
    @Test void BR_U3_twentyFailuresFromOneIp_blocksIp()
    @Test void login_unknownEmailAndWrongPassword_sameErrorCode()
    @Test void login_disabledUser_returnsAccountDisabled()
    @Test void login_unverifiedOwner_returnsEmailNotVerified()
    @Test void login_suspendedCompany_returnsCompanySuspended()
    @Test void me_returnsCompanyThemeAndCapabilities()           // shop A → capabilities contains QUEUE_ORDERING
    @Test void me_superAdmin_hasNullCompany()
    @Test void login_writesAuditLoginSuccess()
}
class PasswordPolicyTest {
    @Test void BR_U2_rejectsShortNoDigitNoLetterAndEqualsEmail()
    @Test void BR_U2_thaiPasswordOver72Bytes_rejectedWithPolicyError()   // "รหัสผ่านยาวมาก" x3 + "1" → PASSWORD_POLICY, not IllegalArgumentException
    @Test void BR_U2_acceptsThaiLettersWithDigit()                        // "ร้านกาแฟ2026" ok
}
class CapabilitiesTest { @Test void retail_hasQueue_dineIn_hasTable_pointsOnlyWhenEnabled() }
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest='StaffLoginTest,PasswordPolicyTest,CapabilitiesTest'` → Expected: FAIL
- [ ] **Step 3: Implement** ตาม Interfaces
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(auth): VDR-107 staff login with lockout and me endpoint`

---

### Task VDR-108: Refresh rotation + reuse detection + logout

**Files:**
- Modify: `auth/service/RefreshTokenService.java`, `auth/controller/StaffAuthController.java`, `auth/repository/RefreshTokenRepository.java`
- Test: `auth/RefreshTokenTest.java`

**Interfaces:**
- Produces: `RefreshTokenService.rotate(String rawToken, PrincipalType expected, String ip, String ua) -> Rotation(String newRawToken, CurrentPrincipal principal)` ตาม doc 05 §6.3. Lock row ด้วย `@Lock(PESSIMISTIC_WRITE) Optional<RefreshToken> findByTokenHash(String)`. Reuse → `revokeFamily(familyId)` + `TokenVersionCache.bump` + `REFRESH_REUSED` ใน `@Transactional(noRollbackFor = BusinessException.class)` เพื่อให้การ revoke ถูก commit ทั้งที่โยน error
- Produces: `RefreshTokenService.revoke(String rawToken)`, `revokeAll(PrincipalType, long principalId)`
- Produces: `POST /api/v1/auth/refresh` (อ่าน cookie `rt` หรือ body `{refreshToken}` เมื่อ `X-Client: native`; ผ่าน `CookieRequestGuard` เมื่อใช้ cookie) → `LoginResponse` + cookie ใหม่. principal ที่ DISABLED หรือร้าน SUSPENDED → revoke + 401/403 ตามรหัสเดิม
- Produces: `POST /api/v1/auth/logout` → revoke token ปัจจุบัน + cookie `rt` ที่ `Max-Age=0`

- [ ] **Step 1: Test ที่ fail**

```java
class RefreshTokenTest extends AbstractIntegrationTest {
    @Test void refresh_rotatesAndOldTokenIsRevokedWithReplacedBy()
    @Test void refreshReuse_revokesWholeFamilyAndBumpsTokenVersion()   // use old token again → 401 ER-001-006 REFRESH_REUSED; newest token also fails; old access token → 401
    @Test void concurrentRefresh_issuesExactlyOneNewToken()             // 2 threads same token via CountDownLatch → exactly one 200, other 401
    @Test void expiredRefresh_returns401()                              // clock +14d+1s
    @Test void refresh_withoutOriginOrXRequestedWith_rejected()
    @Test void refresh_disabledUser_rejected()
    @Test void logout_revokesAndClearsCookie()
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest=RefreshTokenTest` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(auth): VDR-108 refresh rotation with reuse detection and logout`

---

### Task VDR-109: Email outbox + action tokens + templates

**Files:**
- Create: `common/notification/{OutboxMessage,OutboxRepository,OutboxService,OutboxWorker,EmailSender,SmtpEmailSender,EmailTemplate}.java`
- Create: `auth/entity/ActionToken.java`, `auth/repository/ActionTokenRepository.java`, `auth/service/ActionTokenService.java`
- Create: `src/main/resources/templates/email/{verify-email,invite,reset-password}_{th,en}.html`
- Test: `common/notification/OutboxWorkerTest.java`, `auth/ActionTokenServiceTest.java`, `support/CapturingEmailSender.java`

**Interfaces:**
- Produces: `enum EmailTemplate { VERIFY_EMAIL("verify-email"), INVITE("invite"), RESET_PASSWORD("reset-password") }`
- Produces: `OutboxService.enqueue(Long companyId, EmailTemplate t, String recipient, String locale, Map<String,Object> payload)` — ต้องถูกเรียกภายใน transaction ของ business (`@Transactional(propagation = MANDATORY)`)
- Produces: `OutboxWorker.runOnce() -> int sentCount` (`@Scheduled(fixedDelayString = "${vendora.outbox.poll-interval}")` เรียก `runOnce`). Query: native `SELECT … FOR UPDATE SKIP LOCKED LIMIT :batch` (outbox เป็นตาราง platform จึงไม่ต้องมีเงื่อนไข company_id). Backoff `next_attempt_at = now + 2^attempts นาที`, ครบ `vendora.outbox.max-attempts` (5) → `DEAD`
- Produces: `interface EmailSender { void send(String to, String subject, String html); }`; impl `SmtpEmailSender` (JavaMailSender). Subject มาจาก `messages_*.properties` key `email.{template}.subject`
- Produces: `ActionTokenService`: `String create(PrincipalType, long principalId, ActionPurpose purpose) -> rawToken` (อายุ VERIFY_EMAIL 24h, INVITE 72h, RESET_PASSWORD 30m; ออกตัวใหม่ → ตัวเก่าที่ยังไม่ใช้ของ purpose เดียวกัน set `used_at`), `ActionTokenClaim consume(String raw, ActionPurpose expected)` → `ACTION_TOKEN_INVALID` เมื่อไม่พบ/หมดอายุ/ใช้แล้ว/purpose ไม่ตรง; `record ActionTokenClaim(PrincipalType type, long principalId)`
- Link ใน email: verify → `https://{BASE_DOMAIN}/admin/verify-email?token=`, invite → `/admin/accept-invite?token=`, reset staff → `/admin/reset-password?token=`, reset customer → `/s/{slug}/reset-password?token=` (dev ใช้ `http://localhost:5173/admin/...` และ `http://localhost:3000/s/...` ผ่าน property `vendora.links.backoffice-base` / `vendora.links.storefront-base`)
- Template ต้องปลอดภัยถ้าส่งซ้ำ (ไม่มีข้อความแบบ "นี่คืออีเมลแรก") และใช้ `th:text` เท่านั้น (escape อัตโนมัติ)

- [ ] **Step 1: Test ที่ fail** — `OutboxWorkerTest`: `enqueuedInRolledBackTransaction_isNotSent`, `runOnce_rendersLocaleTemplateAndMarksSent` (en → subject ภาษาอังกฤษ), `failure_backsOffThenDeadAfterMaxAttempts`, `twoWorkersInParallel_neverSendSameMessageTwice`. `ActionTokenServiceTest`: `consume_onceOnly`, `expired_inviteAfter72h_invalid`, `newResetToken_invalidatesPrevious`, `wrongPurpose_invalid`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest='OutboxWorkerTest,ActionTokenServiceTest'` → Expected: FAIL
- [ ] **Step 3: Implement** (`CapturingEmailSender` เป็น `@Primary` ใน test config และเลือกได้ว่าจะให้ fail N ครั้งแรก)
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(notification): VDR-109 email outbox, action tokens and templates`

---

### Task VDR-110: Change password, forgot / reset password (staff)

**Files:**
- Modify: `auth/controller/StaffAuthController.java`, `auth/service/StaffAuthService.java`
- Create: `auth/dto/{ChangePasswordRequest,ForgotPasswordRequest,ResetPasswordRequest}.java`
- Test: `auth/StaffPasswordTest.java`

**Interfaces:**
- Produces: `POST /auth/change-password {currentPassword, newPassword}` → ผิด `CURRENT_PASSWORD_WRONG`; สำเร็จ → `PasswordPolicy`, bump token version, `revokeAll`, แล้วออก access + refresh ใหม่ให้เครื่องนี้ (คืน `LoginResponse`)
- Produces: `POST /auth/forgot-password {email}` (`@RateLimited(value = FORGOT_PASSWORD, key = "#req.email()")`) → ตอบ success เสมอ. ส่ง RESET_PASSWORD เฉพาะ user ที่ ACTIVE
- Produces: `POST /auth/reset-password {token, newPassword}` → set hash, bump token version, revokeAll, reset lockout

- [ ] **Step 1: Test ที่ fail** — `changePassword_wrongCurrent_rejected`, `BR_U4_changePassword_killsOtherSessionsButReturnsNewTokens`, `forgot_unknownEmail_sameResponseNoEmail`, `forgot_fourthRequestInHour_rateLimited`, `reset_setsPasswordRevokesSessionsAndUnlocksAccount`, `reset_tokenReuse_invalid`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=StaffPasswordTest` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(auth): VDR-110 change, forgot and reset password`

---

### Task VDR-111: Signup + slug availability + email verification

**Files:**
- Create: `company/controller/SignupController.java`, `company/service/{SignupService,SlugPolicy}.java`, `company/entity/{CompanyPaymentSettings,BusinessHour}.java`, `company/repository/{CompanyPaymentSettingsRepository,BusinessHourRepository}.java`, `company/dto/{SignupRequest,SignupResponse,SlugAvailabilityResponse,ResendVerificationRequest,VerifyEmailRequest}.java`
- Modify: `auth/controller/StaffAuthController.java` (`POST /auth/verify-email`)
- Test: `company/SlugPolicyTest.java`, `company/SignupTest.java`

**Interfaces:**
- Produces: `SlugPolicy.normalize(String raw) -> String` (trim + lower-case แบบ `Locale.ROOT`), `SlugPolicy.check(String normalized) -> Optional<String reason>` โดย reason ∈ `"INVALID_FORMAT"`, `"RESERVED"`. Regex และรายการคำสงวนตาม BR-C1
- Produces: `GET /signup/slug-availability?slug=` (`@RateLimited(SLUG_AVAILABILITY)`) → `SlugAvailabilityResponse(boolean available, String reason /* INVALID_FORMAT | RESERVED | TAKEN | null */, String normalized)`
- Produces: `POST /signup` `SignupRequest(email, password, fullName, shopName, slug, shopType, locale)` (`@RateLimited(SIGNUP)`) ใน 1 transaction: company `PENDING_VERIFICATION` + defaults ตาม BR-C10 (theme ตามประเภท, `default_locale = locale`, payment settings cash เปิด, business_hours 7 วัน 10:00–20:00) + user ADMIN_COMPANY `ACTIVE` ที่ยังไม่ verify + outbox VERIFY_EMAIL → `SignupResponse(long companyId, String slug)`. slug reserved → `SLUG_RESERVED`, ซ้ำ → `SLUG_TAKEN` (จาก constraint), email ซ้ำ → `EMAIL_TAKEN`
- Produces: `POST /auth/verify-email {token}` → `email_verified_at` + company `ACTIVE` (BR-C4) + evict `CompanyStatusCache` → คืน `LoginResponse` (login ให้เลยเพื่อเข้า wizard)
- Produces: `POST /signup/resend-verification {email}` (`@RateLimited(value = FORGOT_PASSWORD, key = "#req.email()")`) → success เสมอ

- [ ] **Step 1: Test ที่ fail**

```java
class SlugPolicyTest {
    @ParameterizedTest @ValueSource(strings = {" Vendora-Coffee ", "VENDORA-COFFEE"}) void normalize_trimsAndLowercases(String s)  // → "vendora-coffee"
    @ParameterizedTest @ValueSource(strings = {"ab", "-abc", "abc-", "a_b_c", "ร้านกาแฟ"}) void BR_C1_invalidFormat(String s)
    @ParameterizedTest @ValueSource(strings = {"admin", "API", "console", "vendora", "s"}) void BR_C1_reserved(String s)
}
class SignupTest extends AbstractIntegrationTest {
    @Test void BR_C10_signupRetail_createsDefaults()       // theme vendora, cash on, 7 hours rows 10:00-20:00, status PENDING_VERIFICATION, outbox VERIFY_EMAIL
    @Test void BR_C10_signupDineIn_defaultsThemeSunset()
    @Test void slugAvailability_reportsTakenReservedInvalid()
    @Test void signup_duplicateSlugDifferentCase_slugTaken()
    @Test void signup_duplicateEmail_emailTaken_andNoCompanyLeft()   // rollback: companies count unchanged
    @Test void BR_C4_verifyEmail_activatesCompanyAndLogsIn()
    @Test void loginBeforeVerify_emailNotVerified()
    @Test void signup_sixthInHourFromSameIp_rateLimited()
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest='SlugPolicyTest,SignupTest'` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(company): VDR-111 shop signup, slug policy and email verification`

---

### Task VDR-112: Onboarding + company settings + logo upload + isolation harness

**Files:**
- Create: `company/controller/{OnboardingController,SettingsController}.java`, `company/service/{OnboardingService,CompanySettingsService}.java`, `company/dto/{OnboardingStatusDto,ProfileDto,BusinessHourDto,OpenStateRequest,PaymentSettingsDto,ThemeDto}.java`, `company/mapper/CompanySettingsMapper.java`
- Create: `common/storage/{FileStorageService,LocalFileStorageService,ImageProcessor,StoredFile}.java`
- Create: `src/test/java/com/vendora/tenant/{TenantEndpointMatrix,TenantIsolationTest}.java` (harness แรก — VDR-119 ทำให้ครบ)
- Test: `company/OnboardingSettingsTest.java`, `common/storage/LocalFileStorageServiceTest.java`

**Interfaces:**
- Produces endpoints ตาม doc 07 §2–§3 (เฉพาะ Iteration 1): `GET /admin/onboarding`, `POST /admin/onboarding/publish`, `GET|PUT /admin/settings/profile`, `POST /admin/settings/logo`, `GET|PUT /admin/settings/business-hours`, `PUT /admin/settings/open-state` (AC, EM), `GET|PUT /admin/settings/payment`, `GET|PUT /admin/settings/theme`. ทุกตัว `hasRole('ADMIN_COMPANY')` ยกเว้น open-state ที่ใช้ `hasAnyRole('ADMIN_COMPANY','EMPLOYEE')`
- `OnboardingStatusDto(boolean profileDone, boolean logoDone, boolean hoursDone, boolean paymentDone, boolean themeDone, boolean published)`; publish ครั้งแรกจะ set `onboarding_completed_at` ด้วย
- `ProfileDto(String name, String nameEn, String phone, String address, String taxId, String defaultLocale, String slug)` — slug เปลี่ยน → `SlugPolicy` + BR-C2: `slug_changed_at` ภายใน 30 วัน → `SLUG_CHANGE_TOO_SOON` (การเปลี่ยนครั้งแรกหลังสมัครทำได้เลย เพราะ `slug_changed_at` เป็น null) + evict `ShopSlugResolver` ทั้ง slug เก่าและใหม่
- `PaymentSettingsDto` ตามคอลัมน์ `company_payment_settings`. Validation BR-C7: PromptPay ID `^(0[0-9]{9}|[0-9]{13})$`, bank ต้องมีครบทั้ง bank/ชื่อบัญชี/เลขบัญชี `^[0-9]{10,15}$`. ปิดทุกช่องทาง → ทำได้เฉพาะเมื่อร้านยังไม่ publish ไม่งั้น `PUBLISH_REQUIREMENTS`
- `ThemeDto(String preset, String primaryHex)` — preset ∈ `ThemePreset`, hex `^#[0-9A-Fa-f]{6}$` หรือ null
- `BusinessHourDto(int dayOfWeek, boolean closed, LocalTime open, LocalTime close)` — PUT ต้องส่งครบ 7 วัน (1..7 ไม่ซ้ำ). `close < open` แปลว่าข้ามเที่ยงคืน. `open == close` → `VALIDATION`
- **Storage แบบสลับ provider ได้ (ผู้ใช้สั่ง: จะต่อ Cloudinary ทีหลัง):**
  - Interface `FileStorageService` มี 3 method:
    - `StoredFile store(long companyId, String folder, ValidatedImage image)`
    - `void delete(String key)`
    - `String publicUrl(String key)`
  - `record StoredFile(String key, String contentType, long bytes, int width, int height)`
  - เลือก impl ด้วย `vendora.storage.provider` (env `STORAGE_PROVIDER`, ค่า `local` (default) | `cloudinary`) ผ่าน `@ConditionalOnProperty`
  - Iteration 1 ทำ `LocalFileStorageService` เท่านั้น
  - `CloudinaryFileStorageService` ทำเมื่อผู้ใช้ส่ง credential มา:
    - env `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` / `CLOUDINARY_FOLDER`
    - วางไว้แค่ property ใน `VendoraProperties.Storage.Cloudinary` (ว่างได้) และยังไม่ใส่ dependency
  - DB เก็บ **storage key** อย่างเดียว ห้ามเก็บ URL: `companies.logo_path` = key เช่น `{companyId}/logo/{uuid}.png`
    - URL สร้างด้วย `publicUrl(key)` ตอนตอบ API
    - เปลี่ยน provider จึงไม่ต้องแก้ DB
- **Validate รูปภาพ:** `ImageValidator.validate(MultipartFile file, ImageRules rules) -> ValidatedImage` ที่ provider ทุกตัวใช้ร่วมกัน
  - `record ImageRules(long maxBytes, int maxPixelsPerSide, int resizeTo)`
  - ลำดับการตรวจ:
    1. ไฟล์ว่าง → `VALIDATION`
    2. เกินขนาด → `FILE_TOO_LARGE`
    3. ชนิดจริงจาก magic bytes ด้วย Tika (ไม่เชื่อ filename/Content-Type) ต้องเป็น `image/jpeg|png|webp` → นอกนั้น `UNSUPPORTED_FILE_TYPE`
    4. อ่านขนาดภาพจาก header ก่อน decode (`ImageIO` reader) ถ้ากว้างหรือสูงเกิน 4000px → `VALIDATION` (กัน decompression bomb ทำ server ล่ม)
    5. decode ไม่ได้ → `UNSUPPORTED_FILE_TYPE`
  - จากนั้น resize ด้วย Thumbnailator และเขียนใหม่เป็น png เพื่อลบ metadata (EXIF/GPS)
  - Logo: ≤ 2 MB, resize เป็น 512px, folder `logo`, ลบไฟล์เก่าหลังเปลี่ยน
  - ค่า limit ทุกตัวอยู่ใน `vendora.storage.*`
  - Test เพิ่ม:
    - `ImageValidatorTest`: `emptyFile_rejected`, `oversizedBytes_fileTooLarge`, `zipNamedPng_unsupportedType`, `hugeDimensions_rejectedBeforeDecode`, `jpegWithExif_metadataStripped`
    - `StorageProviderConfigTest.defaultProviderIsLocal`
- Produces (harness): `TenantEndpointMatrix` — map `"METHOD path-pattern"` → `Probe` (วิธีสร้าง resource ร้าน B + request ที่ยิงด้วย token ร้าน A + ผลที่ต้องได้ `NOT_FOUND | FORBIDDEN | SELF_SCOPED`). `SELF_SCOPED` ใช้กับ endpoint ที่ไม่รับ id (เช่น `/admin/settings/profile`): ยิงด้วย token A แล้วต้องเห็น/แก้แค่ข้อมูลร้าน A ส่วนข้อมูลร้าน B ต้องไม่เปลี่ยน. `TenantIsolationTest.everyAdminAndCustomerEndpointIsInMatrix()` ดึงทุก mapping จาก `RequestMappingHandlerMapping` ที่ขึ้นต้น `/api/v1/admin/` หรือ `/api/v1/customer/` แล้ว fail ถ้าตัวไหนไม่อยู่ใน matrix (ไม่นับ `__test`). **ตั้งแต่ task นี้ ทุก task ที่เพิ่ม endpoint ต้องเพิ่ม row ใน matrix**

- [ ] **Step 1: Test ที่ fail** — `OnboardingSettingsTest`: `onboardingStatus_reflectsDefaultsAfterSignup`, `BR_C7_paymentValidation_and_publishRequirements` (เปิด promptpay โดยไม่มี id → 400 `ER-000-001 VALIDATION`; ปิดทุกช่องทางตอนที่ยังไม่ publish → บันทึกได้ แล้ว publish → 409 `ER-002-007 PUBLISH_REQUIREMENTS`), `publish_setsPublishedAndOnboardingCompleted`, `BR_C2_secondSlugChangeWithin30Days_rejected` (clock +31d → ok), `businessHours_requiresSevenDistinctDays`, `theme_invalidHex_validationError`, `employee_canToggleOpenStateButNotProfile`, `logo_pngResizedAndStoredUnderCompanyFolder`, `logo_executableRenamedAsPng_unsupportedType` (ส่ง bytes ของ zip พร้อม filename `.png`). `LocalFileStorageServiceTest`: `rejectsPathTraversalFolderName`. `TenantIsolationTest`: matrix test + `SELF_SCOPED` probe ของ settings ทุกตัว
- [ ] **Step 2: Run** `./mvnw -q test -Dtest='OnboardingSettingsTest,LocalFileStorageServiceTest,TenantIsolationTest'` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(company): VDR-112 onboarding, settings, logo upload and tenant isolation harness`

---

### Task VDR-113: Public shop endpoint + slug resolver + business hours + guest cookie

**Files:**
- Create: `company/controller/PublicShopController.java`, `company/service/{PublicShopService,BusinessHoursEvaluator}.java`, `company/dto/PublicShopDto.java`
- Create: `common/tenant/ShopSlugResolver.java` (แทน impl ชั่วคราวของ VDR-105), `auth/service/GuestCookieService.java`
- Create: static file serving `GET /files/**` สำหรับ logo (`ResourceHandler` → `vendora.storage.root`; dev เท่านั้น, prod ให้ Caddy เสิร์ฟ)
- Test: `company/BusinessHoursEvaluatorTest.java`, `company/PublicShopTest.java`, `auth/GuestCookieServiceTest.java`

**Interfaces:**
- Produces: `ShopSlugResolver.resolve(String slug) -> ResolvedShop(long companyId, CompanyStatus status, boolean published)` ใช้ Redis `shop:slug:{slug}` TTL 10m; `evict(String slug)`. ไม่พบ → `NOT_FOUND`
- Produces: `BusinessHoursEvaluator.isOpen(List<BusinessHour> hours, ZoneId zone, Instant now) -> boolean` และ `nextOpening(...) -> Optional<ZonedDateTime>`. กติกาเรื่องข้ามเที่ยงคืนเขียนไว้ใน Review Focus #4
- Produces: `GET /public/shops/{slug}` (`@RateLimited(PUBLIC_GET)`) → `PublicShopDto(String slug, String name, String nameEn, String logoUrl, String shopType, ThemeDto theme, String defaultLocale, List<BusinessHourDto> hours, String timezone, boolean isOpenNow, String closedReason /* SUSPENDED | TEMPORARILY_CLOSED | OUTSIDE_HOURS | null */, List<String> paymentMethods, List<String> capabilities)`. ร้าน SUSPENDED → 200 พร้อม `closedReason = "SUSPENDED"` (หน้าร้านแสดงว่า "ปิดให้บริการชั่วคราว" ตาม BR-C6) แต่ไม่ส่ง hours/payment. ร้านที่ยังไม่ publish หรือยังไม่ verify → `SHOP_NOT_PUBLISHED` 404. ห้ามส่งเลขบัญชี/PromptPay ID
- Produces: `GuestCookieService.ensure(HttpServletRequest, HttpServletResponse) -> UUID guestId` — cookie `vg` = `{uuid}.{base64url(HMAC-SHA256(uuid, GUEST_COOKIE_SECRET))}`, `HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=90d`. signature ผิด → ออกตัวใหม่. เรียกใน `GET /public/shops/{slug}`. `Optional<UUID> read(HttpServletRequest)`

- [ ] **Step 1: Test ที่ fail**

```java
class BusinessHoursEvaluatorTest {
    @Test void BR_C5_openWithinSameDayHours()                 // Mon 10-20, Mon 12:00 BKK → open
    @Test void overnight_openAfterMidnightUsesPreviousDay()   // Mon 18:00-02:00, Tue 01:30 BKK → open; Tue 02:30 → closed
    @Test void usesShopTimezoneNotServerTimezone()            // now = 2026-12-14T17:30Z (00:30 Tue BKK)
    @Test void closedDay_isClosed()
}
class PublicShopTest extends AbstractIntegrationTest {
    @Test void publishedShop_returnsProfileThemeHoursAndOpenState()
    @Test void BR_C5_temporarilyClosed_reportsReason()
    @Test void BR_C6_suspendedShop_returnsClosedReasonSuspendedWithoutDetails()
    @Test void unpublishedShop_returns404NotPublished()
    @Test void response_neverContainsBankAccountOrPromptPayId()
    @Test void firstVisit_setsSignedGuestCookie_tamperedCookieReplaced()
    @Test void slugChange_oldSlugReturns404AfterEvict()
}
```

- [ ] **Step 2: Run** `./mvnw -q test -Dtest='BusinessHoursEvaluatorTest,PublicShopTest,GuestCookieServiceTest'` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(company): VDR-113 public shop endpoint, slug resolver and guest cookie`

---

### Task VDR-114: Staff management (invite / accept / patch)

**Files:**
- Create: `staff/controller/StaffController.java`, `staff/service/{StaffService,UserAccountService}.java`, `staff/dto/{StaffDto,InviteStaffRequest,PatchStaffRequest,AcceptInviteRequest}.java`, `staff/mapper/StaffMapper.java`
- Modify: `auth/controller/StaffAuthController.java` (`POST /auth/accept-invite`), `tenant/TenantEndpointMatrix.java`
- Test: `staff/StaffManagementTest.java`

**Interfaces:**
- Produces: `GET /admin/staff` → `List<StaffDto(long id, String email, String fullName, String role, String status, Instant lastLoginAt)>`
- Produces: `POST /admin/staff/invite {email, fullName, role}` (role ∈ ADMIN_COMPANY, EMPLOYEE) → user `INVITED` + outbox INVITE. email มีอยู่แล้วที่ใดก็ตาม → `EMAIL_TAKEN`
- Produces: `PATCH /admin/staff/{id} {role?, status?}` — status ∈ ACTIVE, DISABLED. BR-C8: ห้าม disable หรือลดสิทธิ์ ADMIN_COMPANY ที่ ACTIVE คนสุดท้าย → `LAST_ADMIN` (lock แถว admin ของร้านด้วย `SELECT … FOR UPDATE` กัน 2 request พร้อมกัน). BR-U4: เปลี่ยน role/disable → `TokenVersionCache.bump` + `revokeAll`. id ร้านอื่น → `NOT_FOUND`
- Produces: `POST /admin/staff/{id}/resend-invite` → เฉพาะ INVITED ไม่งั้น `VALIDATION`
- Produces: `POST /auth/accept-invite {token, fullName, password}` → ACTIVE + `email_verified_at` + คืน `LoginResponse`
- Produces: `UserAccountService` (public ให้ platform ใช้): `void sendOwnerPasswordReset(long companyId)`, `List<StaffDto> listByCompany(long companyId)`, `long createOwnerInvite(long companyId, String email, String fullName, String locale)`

- [ ] **Step 1: Test ที่ fail** — `invite_createsInvitedUserAndInviteEmail`, `invite_emailUsedInOtherShop_emailTaken`, `BR_C8_cannotDisableLastAdmin`, `BR_C8_concurrentDisableOfTwoAdmins_oneFails`, `BR_U4_disableUser_oldTokenRejectedImmediately`, `acceptInvite_activatesAndLogsIn`, `acceptInvite_after72h_invalid`, `employee_cannotListStaff_403`, `patchStaffOfOtherShop_404`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=StaffManagementTest` → Expected: FAIL
- [ ] **Step 3: Implement** + เพิ่ม row ใน `TenantEndpointMatrix` (PATCH/resend-invite = NOT_FOUND, GET list = SELF_SCOPED)
- [ ] **Step 4: Run** `./mvnw -q test -Dtest='StaffManagementTest,TenantIsolationTest'` → Expected: PASS
- [ ] **Step 5: Commit** `feat(staff): VDR-114 staff invite, accept and role or status changes`

---

### Task VDR-115: Customer auth per shop

**Files:**
- Create: `auth/controller/CustomerAuthController.java`, `auth/service/CustomerAuthService.java`, `auth/dto/{CustomerRegisterRequest,CustomerLoginRequest,CustomerMeDto,CustomerPatchRequest}.java`
- Create: `loyalty/service/CustomerAccountService.java`
- Modify: `tenant/TenantEndpointMatrix.java`
- Test: `auth/CustomerAuthTest.java`

**Interfaces:**
- Produces endpoints ตาม doc 07 §15 (Iteration 1 ยกเว้น `/me/points`): `POST /customer/shops/{slug}/register {phone?, email?, password, displayName}` (BR-U5: phone `^0[0-9]{8,9}$` หรือ email อย่างน้อย 1 อย่าง; ซ้ำในร้าน → `CUSTOMER_ALREADY_EXISTS`), `POST …/login {identifier, password}` (มี `@` = email ไม่งั้น phone), `POST …/refresh`, `POST …/logout`, `POST …/forgot-password {email}` (เฉพาะบัญชีที่มี email; ตอบ success เสมอ), `POST …/reset-password {token, newPassword}`, `GET|PATCH …/me` → `CustomerMeDto(long id, String displayName, String phone, String email, String locale, int pointsBalance)`
- Cookie `rt` ของ customer: `Path=/api/v1/customer/shops/{slug}`, `Max-Age=30d`, SameSite=Strict. JWT `typ=CUSTOMER`, `role=CUSTOMER`, `cid` = ร้าน
- Login/register ใช้ `@RateLimited(CUSTOMER_AUTH)` ที่ key = IP + slug และ lockout ใช้ `LoginAttemptService` ด้วย key `c:{cid}:{identifierLower}`
- ร้าน SUSPENDED หรือยังไม่ publish → `SHOP_NOT_PUBLISHED`
- Register: อ่าน guestId จาก `GuestCookieService.read` แล้วส่งต่อให้ `CustomerAccountService.register(..., Optional<UUID> guestId)` ซึ่ง Iteration 1 **ยังไม่ทำอะไรกับ guestId** (การผูกออเดอร์เข้า Iteration 3) — ส่ง parameter ไว้ก่อนเพื่อให้ signature คงที่

- [ ] **Step 1: Test ที่ fail** — `BR_U5_registerWithPhoneOnly_ok`, `BR_U5_registerWithoutPhoneOrEmail_validation`, `BR_U5_samePhoneTwoShops_twoAccounts`, `BR_U5_samePhoneSameShop_alreadyExists`, `login_byPhoneAndByEmail`, `customerToken_onOtherShop_tenantMismatch`, `customerToken_onAdminRoute_403`, `refreshCookiePathIsShopScoped`, `forgot_phoneOnlyAccount_noEmailSent`, `suspendedShop_registerRejected`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=CustomerAuthTest` → Expected: FAIL
- [ ] **Step 3: Implement** + row ใน matrix (`/me` = SELF_SCOPED ด้วย customer token ร้าน A ไปยัง slug ร้าน B → `ER-001-013 TENANT_MISMATCH`)
- [ ] **Step 4: Run** `./mvnw -q test -Dtest='CustomerAuthTest,TenantIsolationTest'` → Expected: PASS
- [ ] **Step 5: Commit** `feat(auth): VDR-115 customer register, login and session per shop`

---

### Task VDR-116: Console — companies (list / detail / create / patch / suspend / activate / owner reset)

**Files:**
- Create: `platform/controller/ConsoleCompanyController.java`, `platform/service/ConsoleService.java`, `platform/dto/{ConsoleCompanyRow,ConsoleCompanyDetail,ConsoleCreateCompanyRequest,ConsolePatchCompanyRequest,SuspendRequest}.java`
- Create: `company/service/CompanyAdminService.java` (public service ที่ platform ใช้)
- Test: `platform/ConsoleCompanyTest.java`

**Interfaces:**
- Produces ตาม doc 07 §16: `GET /console/companies?q=&status=&shopType=&page=&size=` → `PageResponse<ConsoleCompanyRow(long id, String slug, String name, String shopType, String status, boolean published, String ownerEmail, Instant createdAt)>` (`q` ค้นใน name ด้วย `ILIKE` + trigram index และค้น slug แบบ prefix, parameter binding เท่านั้น); `GET /console/companies/{id}` → detail + staff (`UserAccountService.listByCompany`) + `sales30d: null` (เติมใน Iteration 5); `POST /console/companies` → สร้างร้าน `ACTIVE` ที่ข้ามการ verify + owner invite; `PATCH /console/companies/{id}` → profile + shopType (BR-C3: เปลี่ยนได้เฉพาะร้านที่ไม่มี order — Iteration 1 นับ `orders` ด้วย `JdbcClient` ที่มี `company_id = :companyId`); `POST /console/companies/{id}/suspend {reason}` → SUSPENDED + `suspended_reason` + evict `CompanyStatusCache` และ `ShopSlugResolver` + audit `COMPANY_SUSPENDED`; `POST …/activate` → ACTIVE + audit; `POST …/owner/reset-password` → `UserAccountService.sendOwnerPasswordReset` + audit
- ทุก action ที่เขียนข้อมูลร้านใช้ `TenantContext.runAs(companyId, …)` และเขียน audit ที่มี `actor_type = SUPER_ADMIN`
- `enum AuditAction { LOGIN_SUCCESS, LOGIN_FAILED, LOGOUT, PASSWORD_CHANGED, PASSWORD_RESET, REFRESH_REUSED, STAFF_INVITED, STAFF_UPDATED, COMPANY_CREATED, COMPANY_UPDATED, COMPANY_SUSPENDED, COMPANY_ACTIVATED, OWNER_RESET_SENT, SETTINGS_UPDATED, SHOP_PUBLISHED }` (สร้างไว้แล้วใน VDR-107; VDR-108 เขียน `REFRESH_REUSED`)

- [ ] **Step 1: Test ที่ fail** — `list_filtersByStatusTypeAndQuery`, `list_queryWithSqlMetacharacters_isSafe` (`q = "%' OR 1=1 --"` → 0 rows ไม่ error), `create_skipsVerifyAndInvitesOwner`, `BR_C4_suspend_staffBlockedAndStorefrontClosed` (staff → 403 ER-002-004 COMPANY_SUSPENDED ทันทีหลัง evict; `GET /public/shops/{slug}` → closedReason SUSPENDED), `activate_restoresAccess`, `BR_C3_changeShopType_onlyWithoutOrders` (insert order row ด้วย SQL → 409 DATA_CONFLICT), `ownerReset_sendsResetEmailToAdminCompany`, `everyConsoleWrite_writesAuditWithSuperAdminActor`, `adminCompanyToken_onConsole_403`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=ConsoleCompanyTest` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(platform): VDR-116 console company management with audit`

---

### Task VDR-117: Console — users, audit logs, dashboard, system, outbox retry

**Files:**
- Create: `platform/controller/{ConsoleUserController,ConsoleAuditController,ConsoleDashboardController,ConsoleSystemController}.java`, `platform/dto/{ConsoleUserDto,CreateSuperAdminRequest,PatchSuperAdminRequest,AuditLogDto,ConsoleDashboardDto,ConsoleSystemDto}.java`
- Test: `platform/ConsoleMiscTest.java`

**Interfaces:**
- Produces: `GET|POST|PATCH /console/users` (SUPER_ADMIN อื่น: สร้างผ่าน invite, PATCH status; ห้าม disable ตัวเอง → `VALIDATION`; เปลี่ยน status → bump token version)
- Produces: `GET /console/audit-logs?companyId=&action=&from=&to=&cursor=` → `CursorResponse<AuditLogDto>` (keyset ด้วย `(created_at, id)` DESC, 50 รายการต่อหน้า)
- Produces: `GET /console/dashboard` → `ConsoleDashboardDto(Map<String,Long> byStatus, Map<String,Long> byShopType, long newLast7Days, long todaySalesSatang /* 0 ใน Iteration 1 */, long outboxDead)`
- Produces: `GET /console/system` → `ConsoleSystemDto(String dbStatus, String redisStatus, long dbSizeBytes, Map<String,Long> outboxByStatus, int sseConnections /* 0 */)`; `POST /console/outbox/{id}/retry` → DEAD → PENDING, `attempts = 0`

- [ ] **Step 1: Test ที่ fail** — `createSuperAdmin_sendsInvite`, `cannotDisableSelf`, `auditLogs_cursorPagination_stableOrder`, `auditLogs_filterByCompanyAndAction`, `dashboard_countsByStatusAndType`, `system_reportsOutboxStats`, `outboxRetry_movesDeadToPending`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=ConsoleMiscTest` → Expected: FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(platform): VDR-117 console users, audit log, dashboard and system`

---

### Task VDR-118: Seed + bootstrap SUPER_ADMIN

**Files:**
- Create: `platform/seed/{DevSeedRunner,BootstrapSuperAdminRunner}.java`
- Test: `platform/SeedTest.java`

**Interfaces:**
- Produces: `BootstrapSuperAdminRunner` (ทุก profile) — ถ้ามี env `BOOTSTRAP_SUPER_ADMIN_EMAIL` + `_PASSWORD` และยังไม่มี SUPER_ADMIN สักคน → สร้าง ACTIVE + verified; มีอยู่แล้ว → ไม่ทำอะไร (log INFO ที่ไม่มี password)
- Produces: `DevSeedRunner` (`@Profile({"dev","sit"})`, idempotent: ข้ามร้านที่มี slug อยู่แล้ว) ใช้ `SEED_DEFAULT_PASSWORD` (ไม่มี → ข้าม seed + log WARN): `super@vendora.local`; `vendora-coffee` (RETAIL_QUEUE, theme vendora, PromptPay `0812345678` + cash, published, ACTIVE) + `owner.coffee@vendora.local` (ADMIN_COMPANY) + `staff.coffee@vendora.local` (EMPLOYEE); `baan-somtam` (DINE_IN_TABLE, theme sunset, cash + bank transfer ที่มีเลขบัญชีตัวอย่าง `1234567890`, published, ACTIVE) + `owner.somtam@vendora.local` + `staff.somtam@vendora.local`. ทุกบัญชี ACTIVE + verified. สินค้า/โต๊ะ/order ยังไม่ seed (overview: นอก scope)

- [ ] **Step 1: Test ที่ fail** — `seed_createsTwoShopsAndFiveAccounts`, `seed_isIdempotent` (รันซ้ำ → จำนวนไม่เปลี่ยน), `seed_withoutPasswordEnv_skips`, `seedAccounts_canLogin`, `bootstrap_createsOnlyWhenNoSuperAdmin`
- [ ] **Step 2: Run** `./mvnw -q test -Dtest=SeedTest` → Expected: FAIL
- [ ] **Step 3: Implement** (test เรียก `run()` ตรง ๆ โดยใส่ properties ผ่าน `@DynamicPropertySource`)
- [ ] **Step 4: Run** → Expected: PASS
- [ ] **Step 5: Commit** `feat(platform): VDR-118 dev seed and super admin bootstrap`

---

### Task VDR-119: Tenant isolation ครบทุก endpoint + ArchUnit + OpenAPI export

**Files:**
- Modify: `src/test/java/com/vendora/tenant/{TenantEndpointMatrix,TenantIsolationTest}.java`
- Create: `src/test/java/com/vendora/architecture/ModuleBoundaryTest.java`, `scripts/export-openapi.sh`, `src/test/java/com/vendora/OpenApiExportTest.java`
- Modify: `README.md` (วิธีรัน dev, seed accounts, Mailpit, Swagger `http://localhost:8080/api/v1/docs`)

**Interfaces:**
- Produces: `target/openapi.json` (springdoc `/api/v1/docs/openapi.json`) ซึ่ง frontend VDR-132 ใช้ generate client. `OpenApiExportTest` เขียนไฟล์นี้ระหว่าง `verify`. `scripts/export-openapi.sh` คัดลอกไฟล์ไปที่ `../vendora_frontend/packages/api-client/openapi.json`
- ArchUnit rules: (1) `common..` ห้าม depend โมดูล domain; (2) class ใน `..repository..` และ `..entity..` ของโมดูล X ใช้ได้เฉพาะใน X; (3) controller ห้ามใช้ repository ตรง; (4) ทุก public method ใน `@RestController` ต้องมี `@PreAuthorize`; (5) ห้ามเรียก `Instant.now()`/`LocalDateTime.now()`/`LocalDate.now()` ที่ไม่มี `Clock`; (6) ทิศทาง dependency ที่อนุญาตใน Iteration 1: `auth → company, staff, loyalty`; `platform → company, staff, auth`; `company → staff` (ห้ามกลับทาง)

- [ ] **Step 1: เติม matrix ให้ครบทุก endpoint `/admin/**` และ `/customer/**` ของ VDR-112–115** แล้วเขียน `ModuleBoundaryTest` ตามกฎ 1–6
- [ ] **Step 2: Run** `./mvnw -q test -Dtest='TenantIsolationTest,ModuleBoundaryTest'` → Expected: PASS ทั้งคู่. ถ้า ArchUnit fail ให้แก้โค้ด ห้ามผ่อนกฎ
- [ ] **Step 3: ตรวจว่า harness จับได้จริง** — เพิ่ม endpoint ปลอม `GET /api/v1/admin/__probe` ใน test source ชั่วคราว → `everyAdminAndCustomerEndpointIsInMatrix` ต้อง FAIL; ลบออก → PASS
- [ ] **Step 4: Run ทั้งหมด** `scripts/ci-local.sh` → Expected: `BUILD SUCCESS`, JaCoCo service ≥ 80%, `target/openapi.json` มีอยู่
- [ ] **Step 5: Smoke ด้วยมือบน dev stack** — `docker compose -f docker-compose.dev.yml up -d && ./mvnw spring-boot:run -Dspring-boot.run.profiles=dev` → login `owner.coffee@vendora.local` ด้วย curl ได้ 200, `GET /api/v1/public/shops/vendora-coffee` ได้ theme `vendora`, signup ใหม่แล้วมี email ใน Mailpit `http://localhost:8026`
- [ ] **Step 6: Commit** `test(tenant): VDR-119 full tenant isolation matrix, architecture rules and openapi export`

---

## Self-Review (ทำแล้ว)

- **Spec coverage (doc 01 Iteration 1, ฝั่ง backend):**
  - schema → VDR-102
  - multi-tenant infra + harness → 104, 105, 112, 119
  - staff auth → 107, 108, 110
  - lockout/rate limit → 106, 107
  - guest + customer → 113, 115
  - signup/verify/wizard → 111, 112
  - staff → 114
  - console → 116, 117
  - outbox + templates → 109
  - seed → 118
  - i18n ของ error → 103
  - ส่วนของ frontend/deploy อยู่ในอีก 2 แผน
- **Endpoint ที่จงใจเลื่อนออกไป:** settings ordering/receipt/points และ reports rebuild (ระบุไว้ใน overview)
- **Type consistency:** `CurrentPrincipal`, `LoginResponse`, `ThemeDto`, `BusinessHourDto` และ `StoredFile` ใช้ชื่อเดียวกันทุก task
  - `AuditLogService`/`AuditAction` สร้างใน VDR-107 และ task ถัดไปใช้ signature เดียวกัน
  - `ShopSlugResolver`: VDR-105 ใช้ impl ชั่วคราว แล้ว VDR-113 แทนด้วยตัวจริง
- **Review Focus:** ทั้ง 5 ข้อมี test ใน task เจ้าของแล้ว (VDR-107 ×2, 111, 113, 108)
