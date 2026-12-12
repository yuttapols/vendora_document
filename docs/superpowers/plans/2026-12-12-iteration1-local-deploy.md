# Iteration 1 — Local SIT-like Stack + E2E Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** รัน Vendora v0.1.0 ครบทั้งระบบบนเครื่องนี้ด้วย Docker Compose + Caddy ในรูปเดียวกับ production (path-based, HTTPS) และพิสูจน์ exit criteria ของ Iteration 1 ด้วย E2E test อัตโนมัติ

**Architecture:** ไฟล์ deploy อยู่ใน `vendora_backend/deploy/` เพราะผู้ใช้แยก repo ไว้แค่ back/front. compose ใช้โครงจาก doc 11 §3 แต่ปรับให้รันบน local:
- Caddy ใช้ `tls internal` บนโดเมน `vendora.localhost`
- มี Mailpit แทน SMTP จริง
- ไม่มี uptime-kuma
- image build จาก source ของทั้ง 2 repo บนเครื่องนี้ ไม่ดึงจาก GHCR

E2E ใช้ Playwright อยู่ใน `vendora_frontend/e2e/` และยิงไปที่ stack นี้

**Tech Stack:** Docker Compose v2, Caddy 2 (`caddy:2-alpine`), `postgres:17-alpine`, `redis:7-alpine`, `axllent/mailpit`, Dockerfile แบบ multi-stage (`eclipse-temurin:25-jdk` → `eclipse-temurin:25-jre-alpine`, `node:26-alpine`), Playwright

**Spec:** doc 11 §3, §4, §7, §9 และ doc 10 §4–§6, doc 08 §8. Exit criteria ดูจาก doc 01 §Iteration 1 กติกา local-only อยู่ใน [`2026-12-12-iteration1-overview.md`](2026-12-12-iteration1-overview.md)

## Global Constraints

- ห้ามใช้ registry ภายนอกเพื่อ push image. image ใช้ tag `vendora-api:0.1.0-local`, `vendora-storefront:0.1.0-local`, `vendora-backoffice:0.1.0-local` ที่ build บนเครื่องนี้เท่านั้น (pin tag ห้ามใช้ `latest`)
- Postgres และ Redis ไม่เปิด `ports:` ออกนอก compose network (doc 11 §3). debug DB ใช้ `docker compose exec postgres psql`
- `.env` และ `.env.api` ห้าม commit. ใน repo มีแค่ `.env.example`. secret สร้างด้วย `openssl rand -base64 48` (doc 10 §6)
- API container: `read_only: true`, `tmpfs: /tmp`, user non-root, memory limit ตาม doc 11 §3
- Caddy เขียนทับ `X-Forwarded-For` (`header_up X-Forwarded-For {remote_host}`) และใส่ security headers ตาม doc 08 §8
- Commit ในรูป `type(scope): VDR-{nnn} subject` ห้าม push

## Review Focus

1. **Cookie `Secure` ใช้กับ http ไม่ได้:** `rt` และ `vg` ต้องทำงานใน stack นี้ จึงต้องเข้าผ่าน `https://vendora.localhost` เท่านั้น และต้อง trust root CA ของ Caddy บนเครื่องนี้. ถ้าเข้าทาง `http://` ให้ redirect ไป https. test: VDR-152 `smoke.sh` ตรวจ `Set-Cookie` ว่ามี `Secure` และ login → refresh ผ่าน
2. **IP ของ client หลัง Caddy:** rate limit/lockout ต้องเห็น IP ของ client ไม่ใช่ IP ของ Caddy (ถ้าเห็นเป็น Caddy ทุกคนจะติด limit ร่วมกัน). `TRUSTED_PROXY_REGEX` ต้องตรงกับ subnet ของ compose network. test: VDR-152 ส่ง `X-Forwarded-For: 1.2.3.4` จากนอก stack แล้วต้องไม่ถูกเชื่อ (Caddy เขียนทับ)
3. **migration รอบแรกบน volume ว่าง:** `docker compose up` ครั้งแรกต้องให้ postgres init role ให้เสร็จก่อน api รัน Flyway (healthcheck + `depends_on: service_healthy`). test: VDR-152 `reset.sh && up.sh` ต้องเขียวโดยไม่ต้อง restart เอง
4. **logo ที่อัปโหลดต้องอยู่รอดหลัง restart และ Caddy ต้องเสิร์ฟได้:** volume `uploads` ต้องใช้ร่วมกันระหว่าง api (เขียน) กับ caddy (อ่าน), path `public/` ต้องตรงกัน. test: VDR-153 `signup-to-storefront.spec.ts` ตรวจว่ารูป logo โหลดได้ 200
5. **ร้านถูกระงับระหว่างที่ staff เปิดหน้าหลังบ้านค้างไว้:** request ถัดไปภายใน 60 วินาทีต้องได้ข้อความ "ร้านถูกระงับ" ไม่ใช่หน้าขาว. test: VDR-153 `suspend.spec.ts`

---

### Task VDR-151: Dockerfiles + compose + Caddyfile (local)

**Files:**
- Create: `vendora_backend/Dockerfile`, `vendora_backend/.dockerignore`
- Create: `vendora_frontend/apps/storefront/Dockerfile`, `vendora_frontend/apps/backoffice/Dockerfile`, `vendora_frontend/.dockerignore`
- Create: `vendora_backend/deploy/{docker-compose.yml,Caddyfile,.env.example,.env.api.example,.env.storefront.example,postgres/init/01-roles.sh,postgres/postgresql.conf,redis/redis.conf,README.md}`

**Interfaces:**
- Produces: `vendora_backend/Dockerfile` — stage build `./mvnw -B -DskipTests package`, runtime `eclipse-temurin:25-jre-alpine`, user `app` (uid 10001), `EXPOSE 8080 8081`, `JAVA_TOOL_OPTIONS=-XX:MaxRAMPercentage=70`, มี `wget` สำหรับ healthcheck
- Produces: storefront image (Next `output: 'standalone'`, `node server.js`, user non-root, port 3000); backoffice image มี `/app/dist` ที่ build ด้วย `VITE_BASE_PATH=/admin/`, `VITE_API_BASE=/api/v1`, `VITE_STOREFRONT_ORIGIN=https://vendora.localhost`
- Produces: `deploy/docker-compose.yml` = doc 11 §3 โดยปรับดังนี้:
  - ใช้ `build:` อ้าง context `..` (api) และ `../../vendora_frontend` (web) พร้อม `image:` tag `*:0.1.0-local`
  - ตัด `uptime-kuma` ออก
  - เพิ่ม `mailpit` (ports `127.0.0.1:8026:8025` เท่านั้น)
  - Caddy ports `127.0.0.1:80:80`, `127.0.0.1:443:443`
  - network `backend` ใช้ subnet คงที่ `172.28.0.0/16` เพื่อให้ `TRUSTED_PROXY_REGEX=172\.28\.\d+\.\d+`
- Produces: `deploy/Caddyfile` = doc 11 §4 โดยปรับดังนี้:
  - site `vendora.localhost` + `tls internal`
  - global option `local_certs`
  - เพิ่ม `redir http→https`
  - ตัด block `uptime`
  - Mailpit ไม่ผ่าน Caddy (เปิดที่ `127.0.0.1:8026` โดยตรง)
- `.env.api.example`: `SPRING_PROFILES_ACTIVE=sit`, `BASE_DOMAIN=vendora.localhost`, `SMTP_HOST=mailpit`, `SMTP_PORT=1025`, `UPLOAD_ROOT=/data/uploads`, `SEED_DEFAULT_PASSWORD=` (ให้ผู้ใช้ใส่เอง) และ secret ทุกตัวเป็นค่าว่างที่ต้องเติม — `JwtSecretGuard` จะทำให้ไม่ start ถ้าลืมเติม (ถือเป็นการทดสอบ guard บน profile `sit` ไปในตัว)
- `01-roles.sh` อ่าน `VENDORA_OWNER_PASSWORD`/`VENDORA_APP_PASSWORD` จาก env แล้วสร้าง role ตามที่ backend VDR-101 ใช้ (logic เดียวกับ `vendora_backend/docker/postgres-init/01-roles.sql` แต่ไม่มี password ฝังในไฟล์)

- [ ] **Step 1: เขียน Dockerfile ทั้ง 3 ตัว แล้ว build**

Run: `cd /Users/iesuser/work_spec/GIT/vendora_backend/deploy && docker compose build`
Expected: build สำเร็จได้ 3 image tag `0.1.0-local`

- [ ] **Step 2: เขียน compose + Caddyfile + example env** แล้ว `cp .env.example .env` ฯลฯ และเติม secret ด้วย `openssl rand -base64 48`
- [ ] **Step 3: รัน** `docker compose up -d && docker compose ps`

Expected: ทุก service `healthy`/`running`, `backoffice-assets` `exited (0)`

- [ ] **Step 4: Trust CA ของ Caddy (ครั้งเดียว ต้องให้ผู้ใช้อนุมัติเพราะแตะ Keychain)**

Run: `docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt && sudo security add-trusted-cert -d -r trustRoot -k /Library/Keychains/System.keychain ./caddy-root.crt`
Expected: `curl -sS https://vendora.localhost/api/v1/public/health` ได้ `"status":"UP"` โดยไม่ต้องใส่ `-k`

- [ ] **Step 5: Commit** (2 repo)
  - `vendora_backend`: `chore(deploy): VDR-151 local compose stack with caddy`
  - `vendora_frontend`: `chore(build): VDR-151 storefront and backoffice dockerfiles`

---

### Task VDR-152: Scripts — up / reset / smoke / backup-restore

**Files:**
- Create: `vendora_backend/deploy/scripts/{up.sh,reset.sh,smoke.sh,backup.sh,restore.sh}`

**Interfaces:**
- Produces: `up.sh` = `docker compose build && docker compose up -d` แล้วรอจนทุก service healthy (timeout 180s)
- Produces: `reset.sh` = `docker compose down -v` (ลบ volume ของ stack นี้เท่านั้น ต้องพิมพ์ยืนยัน `yes`)
- Produces: `smoke.sh` ทำงานดังนี้ (ทุกข้อใช้ `curl -fsS` และ `set -euo pipefail`):
  1. `GET /api/v1/public/health` = UP
  2. `GET /api/v1/public/shops/vendora-coffee` theme `vendora`
  3. `GET /api/v1/public/shops/baan-somtam` theme `sunset`
  4. login `owner.coffee@vendora.local` → มี `Set-Cookie: rt=…; Secure; HttpOnly; SameSite=Strict`
  5. refresh ด้วย cookie jar + `Origin`/`X-Requested-With` → 200
  6. `GET /admin/` → 200 HTML, `GET /s/vendora-coffee` → 200 HTML
  7. `GET /api/v1/docs` บน profile sit → ต้องไม่เปิดให้เข้าแบบไม่มี auth (ตาม doc 10 Swagger ที่ SIT ต้องอยู่หลัง basic auth — local ให้ปิด springdoc ใน `sit` แทน)
  8. response มี header `Strict-Transport-Security` และ `X-Content-Type-Options`
  9. ส่ง `X-Forwarded-For: 1.2.3.4` แล้ว login ผิด 1 ครั้ง → audit `LOGIN_FAILED` ล่าสุดต้องไม่มี ip `1.2.3.4` (query ผ่าน `docker compose exec postgres psql`)
- Produces: `backup.sh` = `pg_dump -Fc` ผ่าน `docker compose exec` ลง `deploy/backups/vendora-{timestamp}.dump` + tar volume `uploads` (โฟลเดอร์ `backups/` อยู่ใน `.gitignore`) — ไม่มี rsync ออกนอกเครื่อง; `restore.sh <dump>` = `pg_restore --clean --if-exists` ลง DB ใหม่ตามขั้นตอนใน doc 11 §7.2

- [ ] **Step 1: เขียน `smoke.sh`** แล้ว Run กับ stack ที่ยังไม่มี seed (`SEED_DEFAULT_PASSWORD` ว่าง) → Expected: FAIL ที่ข้อ 2 (ไม่มีร้าน)
- [ ] **Step 2: เติม `SEED_DEFAULT_PASSWORD`** ใน `.env.api`, `docker compose up -d api` → Run `scripts/smoke.sh` → Expected: ผ่านครบทุกข้อ
- [ ] **Step 3: Run** `scripts/reset.sh && scripts/up.sh && scripts/smoke.sh` (Review Focus #3) → Expected: ผ่านโดยไม่ต้องแก้มือ
- [ ] **Step 4: Run** `scripts/backup.sh && scripts/restore.sh deploy/backups/<ไฟล์ล่าสุด> && scripts/smoke.sh` → Expected: ผ่าน
- [ ] **Step 5: Commit** `chore(deploy): VDR-152 local stack scripts and smoke test`

---

### Task VDR-153: E2E — exit criteria ของ Iteration 1

**Files:**
- Create: `vendora_frontend/e2e/{package.json,playwright.config.ts,helpers/{mailpit.ts,api.ts,auth.ts}}`
- Create: `vendora_frontend/e2e/tests/{signup-to-storefront.spec.ts,lockout-and-refresh.spec.ts,suspend.spec.ts,locale-theme.spec.ts,staff-invite.spec.ts}`

**Interfaces:**
- Produces: `playwright.config.ts` — `baseURL: https://vendora.localhost`, projects `chromium-desktop` (1440×900), `mobile` (iPhone 15 393), `tablet` (iPad 820×1180). `ignoreHTTPSErrors: false` (ต้อง trust CA แล้วจาก VDR-151)
- Produces: `helpers/mailpit.ts` — `latestLinkTo(recipient: string, pathPrefix: string): Promise<string>` ผ่าน Mailpit API `http://127.0.0.1:8026/api/v1/messages` (เฉพาะ local)
- Produces: `helpers/api.ts` — `suspendShop(slug, reason)` / `activateShop(slug)` ผ่าน console API ด้วย `super@vendora.local`
- ข้อมูลทดสอบ: ทุก run ใช้ slug/email ที่ไม่ซ้ำ (`e2e-${Date.now()}`) เพื่อให้รันซ้ำได้โดยไม่ต้อง reset

- [ ] **Step 1: เขียน spec ทั้ง 5 ไฟล์**

```ts
// signup-to-storefront.spec.ts — exit criterion 1 + Review Focus #4
test('signup → verify email → wizard → storefront shows name, logo, theme, hours', async ({ page }) => {
  // สมัครที่ /signup → เปิดลิงก์ verify จาก Mailpit → wizard: อัปโหลด logo (fixtures/logo.png), เวลา 09:00-21:00,
  // PromptPay 0812345678, theme 'ocean', ภาษา en → publish
  // ไป /s/{slug}: expect ชื่อร้าน, img[alt=logo] โหลดได้ (response 200), CSS var --primary ของ ocean, เวลา 09:00–21:00
});
// lockout-and-refresh.spec.ts — exit criterion 3
test('5 wrong passwords lock the account for 15 minutes', …);        // ครั้งที่ 6 เห็นข้อความล็อก
test('reusing an old refresh token revokes the whole family', …);    // ผ่าน API: rotate แล้วใช้ตัวเก่า → 401 ER-001-006 REFRESH_REUSED, ตัวใหม่ก็ใช้ไม่ได้
// suspend.spec.ts — exit criterion 4 + Review Focus #5
test('suspending a shop blocks staff within 60s and storefront shows closed', async ({ page }) => {
  // staff login เปิดหน้า settings ค้าง → suspendShop → กด save/navigate ภายใน 60 วิ → เห็นข้อความ ER-002-004 COMPANY_SUSPENDED
  // /s/{slug} → เห็น "ปิดให้บริการชั่วคราว" ไม่เห็นเวลาเปิด → activateShop ใน afterEach
});
// locale-theme.spec.ts — exit criterion 5
test('language switch changes every Iteration 1 page', …);  // วนทุก route ของ iteration 1 (รายการคงที่ใน test) สลับ en → ต้องไม่เหลืออักษรไทยใน <main> ยกเว้นชื่อร้าน/ข้อมูลผู้ใช้
test('theme change in settings reflects on storefront', …); // เปลี่ยน preset → reload /s/{slug} → --primary เปลี่ยน
// staff-invite.spec.ts
test('owner invites employee who accepts and logs in', …);
```

- [ ] **Step 2: Run** (stack จาก VDR-152 ต้องรันอยู่) `pnpm --filter e2e exec playwright install chromium && pnpm --filter e2e test` → Expected: ครั้งแรกจะมีที่ FAIL ให้แก้ bug ใน api/web ตาม task ที่รับผิดชอบ (commit ใช้รหัส VDR ของ task นั้น) แล้ว rebuild stack
- [ ] **Step 3: Run จนเขียวทุก project** (desktop, mobile, tablet) → Expected: `5 passed` ต่อ project
- [ ] **Step 4: Commit** `test(e2e): VDR-153 iteration 1 exit criteria e2e suite`

---

### Task VDR-154: ปิด Iteration 1 (local)

**Files:**
- Modify: `vendora_backend/README.md`, `vendora_frontend/README.md` (วิธีรัน local stack, บัญชี seed, Mailpit, E2E)
- Modify: `vendora_document/docs/01-scope-roadmap.md` (ติ๊ก exit criteria ที่ผ่าน + หมายเหตุว่า "SIT = local stack" จนกว่าจะขึ้น VPS)

- [ ] **Step 1: Run ครบชุด** — `vendora_backend/scripts/ci-local.sh`, `vendora_frontend/scripts/ci-local.sh`, `deploy/scripts/smoke.sh`, `pnpm --filter e2e test` → Expected: เขียวทั้งหมด (แนบ output สรุปในรายงานให้ผู้ใช้)
- [ ] **Step 2: Demo ให้ผู้ใช้ดู** บน `https://vendora.localhost` (signup → wizard → หน้าร้าน, console suspend) — ผู้ใช้ทดสอบบนมือถือ/แท็บเล็ตจริงได้ ถ้าเปิด stack ให้เข้าจาก LAN (ต้องขออนุมัติก่อน เพราะเปลี่ยน port binding จาก `127.0.0.1`)
- [ ] **Step 3: ขออนุมัติผู้ใช้ก่อน** merge `feature/*` → `main` และสร้าง tag `v0.1.0` ใน local ทั้ง 2 repo — **ห้าม push**
- [ ] **Step 4: Commit** `docs: VDR-154 close iteration 1 on local stack`

---

## Deferred — ต้องได้รับอนุมัติแยก (ไม่อยู่ในแผนนี้)

- GitHub Actions CI + build/push image ไป GHCR (doc 11 §6)
- เตรียม VPS + DNS + Let's Encrypt + SMTP provider จริง + SPF/DKIM/DMARC (doc 11 §5)
- Uptime Kuma, backup ออกนอกเครื่อง (`BACKUP_TARGET`)
- push ไป remote `origin` ของ `vendora_backend` / `vendora_frontend`

## Self-Review (ทำแล้ว)

- **Coverage:** exit criteria ทั้ง 5 ข้อของ doc 01 มี E2E spec ครบ: signup, lockout+reuse, suspend, locale+theme. ข้อ isolation พิสูจน์ใน backend VDR-119. ข้อ "deploy ขึ้น SIT" ใช้ local stack แทน (บันทึกไว้ใน VDR-154)
- **Consistency:** compose ทุกจุดใช้ชื่อ `TRUSTED_PROXY_REGEX`, `SEED_DEFAULT_PASSWORD` และ role `vendora_owner`/`vendora_app` ตรงกับ backend VDR-101/118. path ลิงก์ในอีเมล (`/admin/verify-email` ฯลฯ) ตรงกับ backend VDR-109 และ web VDR-136
- **Review Focus:** ทุกข้อมีจุดตรวจแล้วใน VDR-152 หรือ VDR-153
