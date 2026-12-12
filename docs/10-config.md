# 10 — Configuration

## 1. Profiles / Environments

| Profile | ใช้ที่ | ลักษณะ |
|---|---|---|
| `dev` | เครื่อง developer | docker compose เฉพาะ Postgres + Redis + Mailpit, seed demo, Swagger เปิด, log text |
| `sit` | VPS ทดสอบ (หรือ VPS เดียวกันคนละ compose project) | เหมือน prod + seed demo + Swagger เปิด (basic auth ที่ Caddy) |
| `prod` | VPS จริง | ไม่มี seed, Swagger ปิด, log JSON |

กติกา: **ค่า secret ทุกตัวมาจาก environment variable เท่านั้น** — ห้ามอยู่ใน `application*.yml` หรือ git
ไฟล์ `.env.example` ในแต่ละ repo ต้องอัปเดตทุกครั้งที่เพิ่ม env ใหม่ (CI เช็คว่า key ใน `.env.example` ครบตาม `@ConfigurationProperties`)

## 2. Backend Environment Variables (`vendora-api`)

| Variable | ตัวอย่าง | บังคับ | หมายเหตุ |
|---|---|---|---|
| `SPRING_PROFILES_ACTIVE` | `prod` | ✅ | |
| `BASE_DOMAIN` | `vendora.app` | ✅ | ใช้สร้าง URL ใน email/QR |
| `DB_URL` | `jdbc:postgresql://postgres:5432/vendora` | ✅ | |
| `DB_USERNAME` / `DB_PASSWORD` | `vendora_app` / — | ✅ | user แอป (ไม่ใช่ owner) |
| `FLYWAY_USERNAME` / `FLYWAY_PASSWORD` | `vendora_owner` / — | ✅ | user สำหรับ migration |
| `DB_POOL_MAX` | `20` | | Hikari max pool |
| `REDIS_HOST` / `REDIS_PORT` / `REDIS_PASSWORD` | `redis` / `6379` / — | ✅ | |
| `JWT_SECRET_CURRENT` | base64 ≥ 32 bytes | ✅ | `JwtSecretGuard` ตรวจ |
| `JWT_SECRET_PREVIOUS` | base64 | | ใช้ช่วง rotate |
| `JWT_KID_CURRENT` | `2026-12` | ✅ | |
| `JWT_ACCESS_TTL` | `PT15M` | | |
| `JWT_REFRESH_TTL_STAFF` / `_CUSTOMER` | `P14D` / `P30D` | | |
| `GUEST_COOKIE_SECRET` | base64 ≥ 32 bytes | ✅ | HMAC cookie `vg` |
| `SMTP_HOST` / `SMTP_PORT` / `SMTP_USERNAME` / `SMTP_PASSWORD` | `smtp-relay.brevo.com` / `587` | ✅ | STARTTLS |
| `MAIL_FROM` | `Vendora <no-reply@vendora.app>` | ✅ | |
| `UPLOAD_ROOT` | `/data/uploads` | ✅ | volume |
| `STORAGE_PROVIDER` | `local` | | `local` (default) หรือ `cloudinary` |
| `CLOUDINARY_CLOUD_NAME` / `CLOUDINARY_API_KEY` / `CLOUDINARY_API_SECRET` / `CLOUDINARY_FOLDER` | — | เมื่อ provider = cloudinary | ห้าม commit |
| `LOG_DIR` | `/app/logs` | | ที่เก็บไฟล์ log (sit/prod) |
| `TRUSTED_PROXY_REGEX` | `172\.1[6-9]\.\d+\.\d+` | ✅ | IP ของ Caddy ใน docker network (Tomcat RemoteIpValve ใช้ regex) |
| `SEED_DEFAULT_PASSWORD` | — | dev/sit | DevSeedRunner |
| `BOOTSTRAP_SUPER_ADMIN_EMAIL` / `_PASSWORD` | — | ครั้งแรก | สร้าง SUPER_ADMIN ถ้ายังไม่มี (แล้วลบ env ออก) |
| `JAVA_TOOL_OPTIONS` | `-XX:MaxRAMPercentage=70` | | heap ตาม RAM limit ของ container (G1 default) |

## 3. `application.yml` (โครง — ค่า default ที่ปลอดภัย)

```yaml
spring:
  application.name: vendora-api
  threads.virtual.enabled: true
  main.keep-alive: true
  jpa:
    open-in-view: false                     # บังคับ — กัน lazy load ใน controller/serializer
    hibernate.ddl-auto: validate            # schema มาจาก Flyway เท่านั้น
    properties:
      hibernate:
        jdbc.batch_size: 50
        order_inserts: true
        order_updates: true
        default_batch_fetch_size: 50
        query.fail_on_pagination_over_collection_fetch: true
        session.events.log.LOG_QUERIES_SLOWER_THAN_MS: 200
  datasource:
    url: ${DB_URL}
    username: ${DB_USERNAME}
    password: ${DB_PASSWORD}
    hikari:
      maximum-pool-size: ${DB_POOL_MAX:20}
      minimum-idle: 5
      connection-timeout: 3000
      max-lifetime: 1800000
      data-source-properties:
        options: "-c statement_timeout=10000 -c lock_timeout=3000"   # กัน query ค้าง/lock ค้าง
  flyway:
    user: ${FLYWAY_USERNAME}
    password: ${FLYWAY_PASSWORD}
    locations: classpath:db/migration
  data.redis:
    host: ${REDIS_HOST}
    port: ${REDIS_PORT:6379}
    password: ${REDIS_PASSWORD}
    timeout: 500ms
  servlet.multipart:
    max-file-size: 5MB
    max-request-size: 6MB
  mail:
    host: ${SMTP_HOST}
    port: ${SMTP_PORT:587}
    username: ${SMTP_USERNAME}
    password: ${SMTP_PASSWORD}
    properties.mail.smtp.starttls.enable: true
  jackson:
    default-property-inclusion: non_null
    deserialization.fail-on-unknown-properties: false   # override ต่อ DTO สำคัญ

server:
  port: 8080
  forward-headers-strategy: framework
  shutdown: graceful
  compression.enabled: false                # Caddy บีบอัดให้
  tomcat:
    max-swallow-size: 6MB
    remoteip.internal-proxies: ${TRUSTED_PROXY_REGEX}

management:
  endpoints.web.exposure.include: health,info,prometheus
  endpoint.health.probes.enabled: true
  server.port: 8081                         # ไม่ผ่าน Caddy — เข้าถึงจาก docker network เท่านั้น

springdoc:
  api-docs.enabled: false                   # เปิดใน dev/sit
  swagger-ui.enabled: false

vendora:
  base-domain: ${BASE_DOMAIN}
  security:
    jwt:
      current-kid: ${JWT_KID_CURRENT}
      current-secret: ${JWT_SECRET_CURRENT}
      previous-secret: ${JWT_SECRET_PREVIOUS:}
      access-ttl: ${JWT_ACCESS_TTL:PT15M}
      refresh-ttl-staff: ${JWT_REFRESH_TTL_STAFF:P14D}
      refresh-ttl-customer: ${JWT_REFRESH_TTL_CUSTOMER:P30D}
    guest-cookie-secret: ${GUEST_COOKIE_SECRET}
    login:
      max-attempts: 5
      lock-duration: PT15M
  storage:
    root: ${UPLOAD_ROOT}
    public-url-prefix: /files
    product-image-max-bytes: 5242880
    slip-max-bytes: 2097152
  outbox:
    poll-interval: PT5S
    batch-size: 20
    max-attempts: 5
  sse:
    heartbeat: PT20S
    emitter-timeout: PT30M
  cache:
    menu-ttl: PT10M
    company-status-ttl: PT60S
  reports:
    max-days: 92
    max-months: 36
    max-years: 10
    export-max-rows: 100000
```

ค่าทางธุรกิจ (limit, TTL) อยู่ใน `vendora.*` ผ่าน `@ConfigurationProperties` + `@Validated` — **ห้ามมี magic number กระจายในโค้ด**

## 4. Frontend Environment

### `apps/storefront` (Next.js)

| Variable | ตัวอย่าง | หมายเหตุ |
|---|---|---|
| `API_INTERNAL_URL` | `http://api:8080/api/v1` | server-side fetch (ใน docker network) |
| `NEXT_PUBLIC_API_BASE` | `/api/v1` | browser (same-origin) |
| `NEXT_PUBLIC_BASE_DOMAIN` | `vendora.app` | สร้างลิงก์แชร์ |
| `NEXT_PUBLIC_FILES_BASE` | `/files` | รูป |

### `apps/backoffice` (Vite — ค่า build-time)

| Variable | ตัวอย่าง |
|---|---|
| `VITE_API_BASE` | `/api/v1` (web) · `https://vendora.app/api/v1` (Capacitor build) |
| `VITE_BASE_PATH` | `/admin/` |
| `VITE_STOREFRONT_ORIGIN` | `https://vendora.app` (สร้างลิงก์ `/s/{slug}`, QR) |

ห้ามใส่ secret ใดใน `NEXT_PUBLIC_*` / `VITE_*` — ค่าพวกนี้ถูกฝังใน JS ที่ทุกคนอ่านได้

## 5. Deploy-level (`vendora-deploy/.env`)

| Variable | หมายเหตุ |
|---|---|
| `BASE_DOMAIN` | Caddy site address |
| `ACME_EMAIL` | email สำหรับ Let's Encrypt |
| `API_IMAGE`, `STOREFRONT_IMAGE`, `BACKOFFICE_IMAGE` | `ghcr.io/<org>/vendora-api:v0.1.0` (pin version, ไม่ใช้ `latest`) |
| `POSTGRES_PASSWORD` | superuser ของ container (ใช้ตอน init เท่านั้น) |
| `SIT_BASIC_AUTH_HASH` | Caddy basic auth hash สำหรับ Swagger บน SIT |
| `BACKUP_TARGET` | ปลายทาง rsync/rclone นอก VPS |
| ค่าทั้งหมดใน §2 | ส่งต่อให้ container `api` |

## 6. Secret Generation & Rotation

```bash
openssl rand -base64 48   # JWT_SECRET_CURRENT, GUEST_COOKIE_SECRET
openssl rand -base64 32   # DB/Redis passwords
```

- JWT rotate (ทุก 6 เดือน หรือเมื่อสงสัยรั่ว): ย้าย current → previous, ใส่ current ใหม่ + kid ใหม่ → deploy → หลัง 15 นาที (access TTL) ลบ previous
- `GUEST_COOKIE_SECRET` เปลี่ยน = guest ทุกคนหลุดประวัติบนเครื่อง (ยอมรับได้ ทำเมื่อจำเป็นเท่านั้น)
- DB password เปลี่ยน: `ALTER ROLE` → อัปเดต `.env` → `docker compose up -d api`
