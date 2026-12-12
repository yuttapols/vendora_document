# Iteration 1 — Frontend (`vendora_frontend`) Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** สร้าง frontend ของ Vendora v0.1.0 ใน monorepo เดียว:
- storefront (Next.js) — landing, signup และหน้าร้าน `/s/{slug}` ที่แสดงชื่อ/logo/theme/เวลาเปิด/สถานะ พร้อม login และสมัครสมาชิกของลูกค้า
- backoffice (Vite SPA) — login และหน้าที่เกี่ยวกับรหัสผ่าน, wizard onboarding, settings, staff, console ของ SUPER_ADMIN

ทั้งสองแอปรองรับ th/en และ theme ของร้าน และใช้งานบนมือถือกับแท็บเล็ตได้

**Architecture:** pnpm workspace + Turborepo ที่ `/Users/iesuser/work_spec/GIT/vendora_frontend` ทุกแอปเรียก API ผ่าน `/api/v1` แบบ same-origin (dev ใช้ Vite proxy และ Next rewrites ชี้ไปที่ `http://localhost:8080`) client ของ API generate จาก OpenAPI ของ backend เครื่องมือคำนวณ theme อยู่ใน `packages/ui` และใช้ร่วมกันทั้ง 2 แอป

**Tech Stack:** pnpm 10, Turborepo, TypeScript strict, React 19, Next.js (App Router) + next-intl, Vite + React Router + TanStack Query/Table + Zustand + React Hook Form + Zod + i18next, Tailwind v4, shadcn/ui (Radix), culori (OKLCH), openapi-typescript + openapi-fetch, vite-plugin-pwa, Vitest + Testing Library + MSW, ESLint (`eslint-plugin-i18next`), Prettier, size-limit

**Spec:** `/Users/iesuser/work_spec/GIT/vendora_document/docs/`
- 04 §1–§6 และ §8–§10
- 05 §3.2, §6
- 07 §1–§4, §14–§16
- 09 §5
- 10 §4
- 12 §5 (Frontend)
- design canvas https://claude.ai/artifact/KwCyyjQMGpMWmnj1vGTfVk — artboard ที่เกี่ยวกับ Iteration 1: Login, Signup, Onboarding, ForgotPassword, InviteAccept, Staff, Settings, ThemeSettings, Sidebar, StoreA/StoreB (ส่วนหัวร้าน), StoreLogin, Console, ConsoleShop, ConsoleDashboard, ConsoleUsers, ConsoleAudit, Landing, States

ภาพรวมของแผนและกติกา VDR กับ local-only อยู่ที่ [`2026-12-12-iteration1-overview.md`](2026-12-12-iteration1-overview.md)

## Global Constraints

- TypeScript `strict: true`, ห้ามใช้ `any` (`@typescript-eslint/no-explicit-any: error`)
- **ห้ามเขียนข้อความลงในคอมโพเนนต์ตรง ๆ** (`i18next/no-literal-string: error` ใน JSX) ข้อความทั้งหมดอยู่ใน `locales/{th,en}/*.json` (backoffice) และ `messages/{th,en}/*.json` (storefront) key เป็นภาษาอังกฤษแบบ `onboarding.steps.payment`
- **Header ทุก request (ผู้ใช้สั่ง):** ทุก call ผ่าน `api-client` ตัวเดียว (ห้ามเรียก `fetch` ตรง)
  - `Accept-Language: th|en` = ภาษาที่ผู้ใช้เลือกอยู่ตอนนี้ (สลับภาษาแล้ว request ถัดไปต้องใช้ค่าใหม่ทันที)
  - `X-Request-Id` (UUID ใหม่ทุก request)
  - `X-Client: backoffice|storefront|native`
  - `X-Client-Version` (version จาก `package.json` ฝังตอน build)
  - `X-Requested-With: vendora`
  - `Authorization: Bearer …` เมื่อ login แล้ว
  - Storefront ฝั่ง server (SSR) ส่ง `Accept-Language` ตาม locale ที่เลือกให้หน้านั้น และส่งต่อ cookie ของ request
  - Test (VDR-132): `everyRequestSendsLocaleRequestIdClientHeaders`, `localeSwitch_nextRequestUsesNewLanguage`
- Access token เก็บใน memory เท่านั้น ห้ามเก็บใน `localStorage`/`sessionStorage` refresh ใช้ cookie `rt` เสมอ และส่ง header `X-Requested-With: vendora` ทุก request
- เงินแสดงด้วย `Intl.NumberFormat(locale, { style: 'currency', currency: 'THB' })` และรับค่าเป็น satang (`number` จำนวนเต็ม) วันที่ภาษาไทยใช้ `th-TH-u-ca-buddhist` และแสดงตาม timezone ของร้าน
- เมนูและ route ของ backoffice สร้างจาก `capabilities` และ `role` ที่ได้จาก `/auth/me` ห้ามเช็ค `shopType` ในคอมโพเนนต์
- Breakpoint ตาม doc 04 §5: base < 640, `md` ≥ 768 (sidebar เป็น icon rail 72px), `lg` ≥ 1024 (sidebar 240px) ปุ่มกดได้ไม่เล็กกว่า 44×44px
- Storefront ใช้ Server Components เป็นค่าเริ่มต้น และใส่ `"use client"` เฉพาะส่วนที่ต้องโต้ตอบ CSS variables ของ theme ฝังมากับ SSR HTML เพื่อไม่ให้สีผิดแวบขึ้นมาตอนโหลด
- ห้ามใส่ secret ใน `NEXT_PUBLIC_*` หรือ `VITE_*`
- ทุก input ตรวจด้วย Zod จาก `packages/api-client/src/validation.ts` ให้ตรง type/ขนาดกับ backend และกัน injection ตาม doc 08 §6 (คำสั่งผู้ใช้ 2026-12-12)
- Storefront เป็น light mode อย่างเดียว ส่วน backoffice มี light/dark ตาม OS และมีปุ่มสลับที่จำค่าไว้ใน `localStorage` key `vendora.colorScheme`
- Font: Noto Sans Thai Looped (UI) และ Sarabun (ใบพิมพ์) self-host subset latin+thai, `font-display: swap` ตาม doc 04 §1 ห้ามเรียก Google Fonts CDN
- Commit ใช้รูปแบบ `type(scope): VDR-{nnn} subject` ห้าม push

## Review Focus

1. **สีหลักที่ร้านเลือกเองแล้วอ่านไม่ออก:** เช่น `#FFFF00` ตัวหนังสือบนปุ่มต้องยังอ่านได้ คือปรับ L ลงทีละ 2% จน contrast ≥ 4.5:1 และแสดงข้อความว่า "ปรับให้อ่านง่ายขึ้น" ในหน้า Theme Test อยู่ใน VDR-133
2. **เปิดหลายแท็บแล้ว access token หมดพร้อมกัน:** ต้องไม่ถูก logout แต่ละแท็บต้อง refresh ทีละแท็บด้วย `navigator.locks.request('vendora-refresh')` ถ้าแท็บหลังได้ lock แล้วพบว่ามีแท็บอื่น refresh ไปแล้ว ให้ลองใหม่ด้วย cookie ใหม่ Test อยู่ใน VDR-132
3. **กด reload ในหน้าที่ต้อง login:** token ใน memory หายไป app ต้องเรียก `/auth/refresh` ให้เสร็จก่อนตัดสินใจ redirect ไปหน้า login จึงจะไม่เห็นหน้า login แวบขึ้นมาแล้วกลับเข้าหน้าเดิม Test อยู่ใน VDR-135
4. **ชื่อร้านภาษาไทยยาวบนจอ 360px:** เช่น "ร้านก๋วยเตี๋ยวเรือป้าแดงสูตรต้นตำรับอยุธยา" ต้องตัดบรรทัดหรือใส่ ellipsis โดยไม่ล้นขอบ และไม่ดันปุ่มภาษาออกนอกจอ Test อยู่ใน VDR-141
5. **ภาษาของ storefront:** ครั้งแรกใช้ `default_locale` ของร้าน เมื่อลูกค้ากดสลับภาษาให้เก็บใน cookie `NEXT_LOCALE` และใช้ต่อทุกร้าน (ไม่ใช่กลับไปใช้ภาษาของร้านทุกครั้ง) ถ้า `Accept-Language` ไม่ใช่ th หรือ en ให้ใช้ default ของร้าน Test อยู่ใน VDR-140

---

## File Structure

```
vendora_frontend/
  package.json (packageManager: pnpm@10.x, scripts: dev/build/test/lint/typecheck/gen:api), pnpm-workspace.yaml, turbo.json, .npmrc, .gitignore, .nvmrc (26)
  scripts/ci-local.sh
  packages/
    config/       tsconfig.base.json, eslint.config.js, prettier.config.js, tailwind-preset.css
    api-client/   openapi.json (คัดลอกจาก backend), src/schema.d.ts (generated), src/client.ts, src/errors.ts, src/refresh.ts, src/index.ts
    ui/           src/theme/{presets.ts,palette.ts,contrast.ts,cssVars.ts}, src/components/* (shadcn), src/fonts/*, src/index.ts
    i18n/         src/format.ts (money/date/time), src/locales.ts
  apps/
    backoffice/   vite.config.ts, index.html, src/main.tsx, src/app/{router.tsx,providers.tsx,RequireAuth.tsx},
                  src/lib/{api.ts,auth-store.ts,capabilities.ts,i18n.ts,theme.ts},
                  src/layouts/{AppShell.tsx,Sidebar.tsx,TopBar.tsx,BottomNav.tsx,menu.ts},
                  src/features/{auth,onboarding,dashboard,settings,staff,console}/..., locales/{th,en}/*.json, public/manifest.webmanifest
    storefront/   next.config.ts, middleware.ts, src/i18n/request.ts, src/app/(marketing)/{page.tsx,signup/page.tsx},
                  src/app/s/[slug]/{layout.tsx,page.tsx,login/page.tsx,register/page.tsx,reset-password/page.tsx},
                  src/lib/{api.ts,shop.ts,customer-session.ts}, src/components/shop/*, messages/{th,en}/*.json
```

---

### Task VDR-131: Monorepo scaffold + tooling

**Files:**
- Create: root `package.json`, `pnpm-workspace.yaml`, `turbo.json`, `.npmrc` (`engine-strict=true`), `.nvmrc`, `.gitignore`, `scripts/ci-local.sh`, `README.md`
- Create: `packages/config/{tsconfig.base.json,eslint.config.js,prettier.config.js,tailwind-preset.css,package.json}`
- Create: skeleton package.json ของ `packages/{api-client,ui,i18n}` และ `apps/{backoffice,storefront}`
- Test: `packages/config/eslint.test.ts`

**Interfaces:**
- Produces: `pnpm -w run ci` = `turbo run lint typecheck test build` ซึ่ง `scripts/ci-local.sh` เรียกใช้ ต้องผ่านทุกครั้งก่อน commit
- Produces: ESLint flat config ที่ทุก package import ได้ มีกฎ `i18next/no-literal-string` (mode `jsx-text-only`), `no-explicit-any` และ `react-hooks`

- [ ] **Step 1: ติดตั้ง pnpm** (ต้องได้อนุมัติ download ก่อน ดู overview) `npm install -g pnpm@10` แล้ว `pnpm -v` ต้องแสดง `10.x`
- [ ] **Step 2: เขียน test ที่ fail** `eslint.test.ts` ใช้ ESLint API lint โค้ด `const A = () => <p>สวัสดี</p>` ต้องได้ error `i18next/no-literal-string` และ `<p>{t('x')}</p>` ต้องไม่มี error
- [ ] **Step 3: Run** `pnpm --filter @vendora/config test` ต้อง FAIL
- [ ] **Step 4: Implement** config ทั้งหมด
- [ ] **Step 5: Run** `pnpm install && pnpm -w run ci` ต้อง PASS (แอปยังว่าง แต่ lint/typecheck ต้องผ่าน)
- [ ] **Step 6: Commit** `git checkout -b feature/VDR-131-monorepo` แล้ว `chore(build): VDR-131 pnpm turborepo scaffold`

---

### Task VDR-132: `packages/api-client` — typed client + refresh ครั้งเดียวข้ามแท็บ

**Files:**
- Create: `packages/api-client/{openapi.json,src/schema.d.ts,src/client.ts,src/errors.ts,src/refresh.ts,src/index.ts}`
- Test: `packages/api-client/src/{client.test.ts,refresh.test.ts}`

**Interfaces:**
- Consumes: `openapi.json` จาก backend VDR-119 (`../vendora_backend/scripts/export-openapi.sh`)
- Produces: `pnpm gen:api` = `openapi-typescript openapi.json -o src/schema.d.ts`
- Produces: `createApiClient(opts: { baseUrl: string; getAccessToken: () => string | null; refresh: () => Promise<string | null>; onSessionExpired: () => void; locale: () => 'th' | 'en' })` คืน `ApiClient` ซึ่งเป็น `openapi-fetch` ที่ middleware ทำ 4 อย่าง:
  1. ใส่ `Authorization`
  2. ใส่ `Accept-Language`
  3. ใส่ `X-Requested-With: vendora`
  4. แตก `ApiResponse` คืนเฉพาะ `data` ถ้า `status === 'E'` ให้โยน `ApiError`
- เจอ 401 ที่ `errorCode` เป็น `"401"` หรือ `ER-001-005 TOKEN_EXPIRED` → `refresh()` 1 ครั้งแล้วยิงซ้ำ 1 ครั้ง ถ้ายังไม่ผ่านให้เรียก `onSessionExpired()`
- Produces (ผู้ใช้สั่ง — ข้อความมาจาก backend): `loadMessages(locale): Promise<Record<string,string>>`
  - เรียก `GET /public/messages?locale=` และ cache ใน memory + `localStorage` key `vendora.messages.{locale}` พร้อม ETag
  - ส่ง `If-None-Match` ทุกครั้งที่เปิดแอปหรือสลับภาษา
  - `msg(key, args?)` คืนข้อความที่ format แล้ว; ไม่พบ key ให้คืน key ตรง ๆ
  - ข้อความ error/validation/warning/success ทั้งหมดในทั้ง 2 แอปใช้ `msg()` หรือ `displayMessage` ของ server
  - JSON ฝั่ง frontend เก็บแค่ label ของ UI
  - Test: `loadMessages_usesEtagAndCache`, `msg_formatsArgs_missingKeyReturnsKey`
- Produces: `class ApiError extends Error { status: number; errorCode: string; displayMessage: string; data: unknown; requestId?: string; fieldErrors(): Record<string, string> }`
- Produces: `createRefresher(doRefresh: () => Promise<string | null>): () => Promise<string | null>` — ในแท็บเดียวกัน ทุกคนที่เรียกพร้อมกันได้ promise ตัวเดียวกัน ข้ามแท็บใช้ `navigator.locks.request('vendora-refresh', …)` ถ้าไม่มี `navigator.locks` ให้ทำงานแบบแท็บเดียว

- [ ] **Step 1: เขียน test ที่ fail** (ใช้ MSW)
  - `unwrapsDataOnSuccess`
  - `throwsApiErrorWithDisplayMessageOnStatusE`
  - `fieldErrors_mapsValidationDetails` — `data.fieldErrors[{field:'email',message:'x'}]` ต้องได้ `{email:'x'}`
  - `on401_refreshesOnceAndRetries`
  - `refreshFails_callsOnSessionExpired`
  - `sendsAcceptLanguageAndXRequestedWith`
  - `refresh.test.ts`:
    - `concurrentCallers_shareOneRefresh` — เรียกพร้อมกัน 5 ครั้ง ต้อง `doRefresh` แค่ 1 ครั้ง
    - `crossTab_serializedViaNavigatorLocks` — mock `navigator.locks` ว่ามี 2 คนเข้าคิว ต้องเรียงกันและคนที่สองเห็นผลของคนแรก
- [ ] **Step 2: Run** `pnpm --filter @vendora/api-client test` ต้อง FAIL
- [ ] **Step 3: Implement** แล้ว generate `schema.d.ts` จาก `openapi.json` จริง
- [ ] **Step 4: Run** ต้อง PASS และ `pnpm --filter @vendora/api-client typecheck` ต้องผ่าน
- [ ] **Step 5: Commit** `feat(api-client): VDR-132 typed api client with single-flight refresh`

---

### Task VDR-133: `packages/ui` — theme engine + base components + fonts

**Files:**
- Create: `packages/ui/src/theme/{presets.ts,palette.ts,contrast.ts,cssVars.ts}`
- Create: `packages/ui/src/components/{button,input,label,card,dialog,sheet,select,switch,badge,table,toast,tabs,form-field,color-picker}.tsx`
- Create: `packages/ui/src/fonts/` (woff2 subset) + `fonts.css`
- Test: `packages/ui/src/theme/{palette.test.ts,contrast.test.ts}`

**Interfaces:**
- Produces: `PRESETS: Record<ThemePresetName, { primary: string; accent: string }>` ค่าตรงตาม doc 04 §2.2 ทั้ง 7 ตัว (`vendora #2563EB/#14B8A6`, `sunset #C2410C/#F59E0B`, `ocean #0F766E/#38BDF8`, `berry #BE123C/#F472B6`, `forest #15803D/#A3E635`, `plum #7C3AED/#F59E0B`, `charcoal #334155/#F59E0B`)
- Produces: `contrastRatio(a: string, b: string): number` (WCAG 2.x relative luminance)
- Produces: `buildPalette(input: { preset: ThemePresetName; primaryHex?: string | null }): ThemePalette` ตาม algorithm ใน doc 04 §2.3 คืน `{ primary, scale: Record<50|100|…|950, string>, onPrimary: '#FFFFFF' | '#0B1E3F', accent, ring, adjusted: boolean }`
  - สร้าง scale ใน OKLCH ด้วย `culori` โดยคง hue และไล่ค่า L
  - `onPrimary` คือสีที่ได้ contrast สูงกว่าระหว่างสองตัว
  - ถ้าทั้งสองตัวได้ < 4.5 ให้ลด L ทีละ 0.02 จนผ่าน และตั้ง `adjusted = true`
- Produces: `toCssVars(p: ThemePalette): Record<string, string>` คืน `--primary`, `--primary-50` … `--primary-950`, `--on-primary`, `--accent`, `--ring` และ `cssVarsToStyle(vars)` สำหรับ SSR (`<html style>`)
- Components ใช้ token `--primary` และ `--on-primary` เท่านั้น ห้ามใช้สีของ brand ตรง ๆ ยกเว้น sidebar navy ที่ใช้ `--brand-navy` ซึ่งคงที่

- [ ] **Step 1: เขียน test ที่ fail**
  - `allPresets_onPrimaryContrastAtLeast4_5`
  - `presetDefaults_matchDoc04` — ค่า hex ตรงทุกตัว
  - `customYellow_isAdjustedUntilReadable` — `#FFFF00` ต้องได้ `adjusted === true` และ contrast ≥ 4.5
  - `customDarkBlue_notAdjusted`
  - `scale_isMonotonicInLightness` — 50 ต้องสว่างกว่า 950
  - `invalidHex_fallsBackToPreset`
- [ ] **Step 2: Run** `pnpm --filter @vendora/ui test` ต้อง FAIL
- [ ] **Step 3: Implement** และสร้าง component ด้วย shadcn CLI แบบ copy-in (ไม่ติดตั้งเป็น dependency) แล้วปรับให้ใช้ token
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(ui): VDR-133 oklch theme engine, base components and fonts`

---

### Task VDR-134: `packages/i18n` — format helpers

**Files:**
- Create: `packages/i18n/src/{format.ts,locales.ts,index.ts}`
- Test: `packages/i18n/src/format.test.ts`

**Interfaces:**
- Produces: `type Locale = 'th' | 'en'`, `SUPPORTED_LOCALES`, `resolveLocale(candidates: (string | undefined)[], fallback: Locale): Locale`
- Produces: `formatMoney(satang: number, locale: Locale): string` (`128000` → `฿1,280.00`), `formatDate(iso: string, locale: Locale, timeZone: string): string` (ภาษาไทยแสดงปี พ.ศ.), `formatTime(hhmm: string, locale: Locale): string`, `dayName(isoDay: 1..7, locale: Locale): string`

- [ ] **Step 1: เขียน test ที่ fail**
  - `money_th_and_en`
  - `money_rejectsNonInteger` — `12.5` ต้องโยน error
  - `date_th_usesBuddhistYear` — `2026-12-12` ต้องมี `2569`
  - `date_usesShopTimezone` — `2026-12-12T17:30:00Z` ใน Asia/Bangkok ต้องเป็นวันที่ 13
  - `resolveLocale_prefersFirstSupported`
- [ ] **Step 2: Run** `pnpm --filter @vendora/i18n test` ต้อง FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(i18n): VDR-134 locale and money/date formatting helpers`

---

### Task VDR-135: Backoffice shell — auth store, boot, AppShell, เมนูตาม capability, ภาษา, dark mode

**Files:**
- Create: `apps/backoffice/{vite.config.ts,index.html,src/main.tsx,src/app/{router.tsx,providers.tsx,RequireAuth.tsx}}`
- Create: `apps/backoffice/src/lib/{api.ts,auth-store.ts,capabilities.ts,i18n.ts,theme.ts}`
- Create: `apps/backoffice/src/layouts/{AppShell.tsx,Sidebar.tsx,TopBar.tsx,BottomNav.tsx,menu.ts}`
- Create: `apps/backoffice/src/features/dashboard/DashboardPlaceholder.tsx`, `locales/{th,en}/{common,nav}.json`, `public/manifest.webmanifest`
- Test: `apps/backoffice/src/layouts/menu.test.ts`, `src/app/RequireAuth.test.tsx`, `src/lib/auth-store.test.ts`

**Interfaces:**
- Consumes: `createApiClient`, `createRefresher` (VDR-132), `buildPalette`/`toCssVars` (VDR-133)
- Produces: `useAuth` (Zustand):
  - state: `{ status: 'booting' | 'anonymous' | 'authenticated'; accessToken: string | null; me: MeResponse | null }`
  - actions: `login(email, password)`, `logout()`, `bootstrap()` (เรียก `/auth/refresh` แล้วตามด้วย `/auth/me` ถ้าไม่ผ่านให้เป็น `anonymous`), `setSession(loginResponse)`
- Produces: `buildMenu(me: MeResponse): MenuItem[]` ใน `menu.ts`
  - SUPER_ADMIN ได้เมนู Console: Dashboard, Shops, Users, Audit, System
  - ADMIN_COMPANY ได้ Dashboard, Settings, Staff
  - EMPLOYEE ได้ Dashboard
  - ถ้ามี capability `QUEUE_ORDERING` ให้เพิ่ม Queue Board เป็นรายการแบบ `disabled` พร้อม badge "เร็ว ๆ นี้"
  - ถ้ามี `TABLE_ORDERING` ให้เพิ่ม Table Board และ Tables ในรูปแบบเดียวกัน
  - เมนูของ Iteration 2+ (Orders/Payments/Catalog/Stock/Reports/Customers) แสดงเป็น disabled ตาม doc 04 §3.1 เพื่อให้เห็นโครงจริง
  - `MenuItem = { key: string; labelKey: string; to?: string; icon: string; disabled?: boolean; children?: MenuItem[] }`
- Produces: `RequireAuth({ roles?: Role[] })` ระหว่าง `booting` ให้แสดง splash (ห้าม redirect) ถ้า `anonymous` ให้ไป `/admin/login?next=` ถ้า role ไม่ตรงให้ไปหน้า 403
- Produces: `applyTheme(theme: ThemeDto)` เขียน CSS variables ลงบน `document.documentElement` ส่วน `applyColorScheme('light' | 'dark' | 'system')` ใช้ class `dark`
- Router มี base path `/admin/` route หลังบ้านอยู่ใต้ AppShell ส่วนหน้า auth อยู่นอก AppShell
- ภาษาเริ่มต้นใช้ `me.user.locale` ปุ่มสลับภาษาใน TopBar เรียก `PATCH`… **ไม่มี endpoint นี้ใน Iteration 1** จึงให้เปลี่ยนเฉพาะฝั่ง client และเก็บใน `localStorage` key `vendora.locale` (การบันทึกลง `users.locale` ฝั่ง server ทำใน Iteration 2 ตอนมีหน้า profile)
- Layout ตาม doc 04 §3 และ §5:
  - < 768: drawer + BottomNav 4 เมนู
  - 768–1023: icon rail 72px
  - ≥ 1024: sidebar 240px พับได้
  - สีและรูปทรงตาม artboard Sidebar/Dashboard ของ design canvas
- Vite dev proxy `/api` ไปที่ `http://localhost:8080` (`changeOrigin: false` เพื่อให้ `Origin` เป็น `http://localhost:5173` ตรงกับที่ backend dev ยอมรับ)

- [ ] **Step 1: เขียน test ที่ fail**
  - `menu_retailAdmin_hasQueueBoardNotTableBoard`
  - `menu_dineInAdmin_hasTableBoardAndTables`
  - `menu_employee_hasNoSettingsOrStaff`
  - `menu_superAdmin_hasOnlyConsole`
  - `RequireAuth_whileBooting_showsSplashNotRedirect` (Review Focus #3)
  - `RequireAuth_anonymous_redirectsWithNext`
  - `bootstrap_refreshSuccess_loadsMe`
  - `bootstrap_refreshFails_becomesAnonymous`
  - `logout_clearsTokenFromMemory`
- [ ] **Step 2: Run** `pnpm --filter backoffice test` ต้อง FAIL
- [ ] **Step 3: Implement** และใส่ PWA manifest (ชื่อ Vendora, `start_url` `/admin/`, `display: standalone`) โดยใช้ `vite-plugin-pwa` ที่ cache เฉพาะ app shell
- [ ] **Step 4: Run** `pnpm --filter backoffice test && pnpm --filter backoffice build` ต้อง PASS
- [ ] **Step 5: Commit** `feat(backoffice): VDR-135 app shell, auth bootstrap and capability menu`

---

### Task VDR-136: Backoffice — หน้า auth (login, forgot, reset, accept invite, verify email)

**Files:**
- Create: `apps/backoffice/src/features/auth/{LoginPage,ForgotPasswordPage,ResetPasswordPage,AcceptInvitePage,VerifyEmailPage}.tsx`, `features/auth/{api.ts,schema.ts}`, `locales/{th,en}/auth.json`
- Test: `apps/backoffice/src/features/auth/{LoginPage.test.tsx,VerifyEmailPage.test.tsx,schema.test.ts}`

**Interfaces:**
- Consumes: endpoints ใน doc 07 §1 จาก `api-client` และ `useAuth.setSession`
- Produces: route `/admin/login`, `/admin/forgot-password`, `/admin/reset-password?token=`, `/admin/accept-invite?token=`, `/admin/verify-email?token=` (path ตรงกับลิงก์ในอีเมลที่ backend VDR-109 สร้าง)
- Produces: `passwordSchema` (Zod) ใน `schema.ts`
  - 8–72 ตัว มีตัวอักษรและตัวเลข และไม่เกิน 72 byte เมื่อเข้ารหัส UTF-8
  - ข้อความ error ใช้ key `auth.password.policy`
  - backend ยังคงเป็นตัวตัดสินสุดท้าย
- หลัง verify, accept หรือ reset สำเร็จ ให้ `setSession` แล้วไปต่อ
  - ร้านที่ `onboarding_completed_at` ยังว่าง (ดูจาก `GET /admin/onboarding`) ให้ไป `/admin/onboarding`
  - SUPER_ADMIN ให้ไป `/admin/console`
  - นอกนั้นไป `/admin`
- `ER-001-002 ACCOUNT_LOCKED` แสดง `displayMessage` จาก server ตรง ๆ (มีจำนวนนาทีอยู่แล้ว)
- `ER-000-007 RATE_LIMITED` ให้ปิดปุ่มไว้ตามจำนวนวินาทีใน `Retry-After`

- [ ] **Step 1: เขียน test ที่ fail**
  - `login_success_navigatesToOnboardingWhenIncomplete`
  - `login_locked_showsServerMessage`
  - `login_rateLimited_disablesButtonForRetryAfter`
  - `forgot_alwaysShowsSameConfirmation`
  - `verify_invalidToken_showsExpiredLinkState`
  - `passwordSchema_thaiOver72Bytes_invalid`
- [ ] **Step 2: Run** `pnpm --filter backoffice test -- auth` ต้อง FAIL
- [ ] **Step 3: Implement** ตาม artboard Login, ForgotPassword และ InviteAccept
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(backoffice): VDR-136 auth pages`

---

### Task VDR-137: Backoffice — onboarding wizard + settings

**Files:**
- Create: `apps/backoffice/src/features/onboarding/{OnboardingWizard.tsx,steps/{ProfileStep,LogoStep,HoursStep,PaymentStep,ThemeStep,LanguageStep,PublishStep}.tsx}`
- Create: `apps/backoffice/src/features/settings/{SettingsLayout,ProfileSettings,BusinessHoursSettings,PaymentSettings,ThemeSettings}.tsx`
- Create: `features/settings/{api.ts,schema.ts}`, `features/settings/components/{BusinessHoursEditor,StorefrontPreview,LogoUploader}.tsx`, `locales/{th,en}/{onboarding,settings}.json`
- Test: `features/settings/{schema.test.ts,BusinessHoursEditor.test.tsx,ThemeSettings.test.tsx}`, `features/onboarding/OnboardingWizard.test.tsx`

**Interfaces:**
- Consumes: doc 07 §2–§3 endpoints, `buildPalette` (VDR-133), `formatTime`/`dayName` (VDR-134)
- Wizard มี 7 ขั้นตาม doc 01: ชื่อ/slug → logo → ประเภทร้าน (แสดงอย่างเดียว เพราะเลือกไปแล้วตอนสมัคร และ BR-C3 ไม่ให้เปลี่ยน) → เวลาเปิด-ปิด → ช่องทางชำระ → theme → ภาษา (`default_locale`) → publish
  - ขั้นของ logo และ theme กดข้ามได้
  - สถานะแต่ละขั้นมาจาก `GET /admin/onboarding`
  - ปุ่ม publish ปิดไว้จนกว่า `paymentDone` เป็นจริง
  - ถ้า publish ได้ `ER-002-007 PUBLISH_REQUIREMENTS` ให้แสดงข้อความแล้วพาไปขั้นช่องทางชำระ
- `BusinessHoursEditor` แก้ได้ 7 วัน
  - toggle ปิดทั้งวันได้
  - ถ้าเวลาปิดน้อยกว่าเวลาเปิด ให้แสดงป้าย "ข้ามเที่ยงคืน"
  - เวลาเปิดเท่ากับเวลาปิดถือว่าผิด
  - มีปุ่ม "ใช้เวลาเดียวกันทุกวัน"
- `PaymentSettings` ตรวจรูปแบบตาม BR-C7 ด้วย Zod
  - PromptPay `^(0[0-9]{9}|[0-9]{13})$`
  - เลขบัญชี `^[0-9]{10,15}$`
  - ถ้าเปิดโอนเงิน ต้องกรอกครบ 3 ช่อง
- `ThemeSettings` มีการ์ด preset 7 สี และ color picker กับช่องกรอก hex
  - `StorefrontPreview` แสดงตัวอย่างหน้าร้านขนาดมือถือและแท็บเล็ตแบบสดด้วย CSS variables จาก `buildPalette`
  - ถ้า `adjusted` ให้แสดงข้อความ `settings.theme.adjusted`
  - ที่บันทึกคือ `primaryHex` ที่ผู้ใช้เลือก ส่วนการปรับให้อ่านง่ายคำนวณใหม่ทุกครั้งที่แสดงผล
- `ProfileSettings` มีช่องเปลี่ยน slug
  - เช็คว่าว่างไหมผ่าน `/signup/slug-availability` (debounce 400ms)
  - แสดงคำเตือน BR-C2 ว่าลิงก์ที่แชร์ไปแล้วจะใช้ไม่ได้
  - ถ้าได้ `ER-002-003 SLUG_CHANGE_TOO_SOON` ให้แสดงข้อความจาก server
- `LogoUploader` ตรวจฝั่ง client ว่าเป็น `image/jpeg|png|webp` และไม่เกิน 2 MB ก่อนส่ง (backend ตรวจซ้ำอีกครั้ง)

- [ ] **Step 1: เขียน test ที่ fail**
  - `hours_overnightShowsBadge_equalTimesInvalid`
  - `hours_applyToAllDays`
  - `payment_promptPayInvalid_showsFieldError`
  - `payment_bankRequiresAllThreeFields`
  - `theme_customYellow_showsAdjustedNotice`
  - `theme_previewUsesPaletteVars`
  - `wizard_publishDisabledUntilPaymentDone`
  - `wizard_publishRequirementsError_jumpsToPaymentStep`
- [ ] **Step 2: Run** `pnpm --filter backoffice test -- settings onboarding` ต้อง FAIL
- [ ] **Step 3: Implement** ตาม artboard Onboarding, Settings และ ThemeSettings
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(backoffice): VDR-137 onboarding wizard and shop settings`

---

### Task VDR-138: Backoffice — Staff

**Files:**
- Create: `apps/backoffice/src/features/staff/{StaffPage,InviteStaffDialog,StaffRowActions}.tsx`, `features/staff/api.ts`, `locales/{th,en}/staff.json`
- Test: `features/staff/StaffPage.test.tsx`

**Interfaces:**
- Consumes: doc 07 §4
- ตารางพนักงาน (TanStack Table) แสดง ชื่อ, email, role, สถานะ และเข้าใช้ล่าสุด บนจอ < 640 เปลี่ยนเป็นการ์ด
- มี dialog สำหรับเชิญพนักงาน, ปุ่มเปลี่ยน role, ปุ่ม disable/enable และปุ่มส่งคำเชิญซ้ำ (เฉพาะคนที่ INVITED)
- ถ้าได้ `ER-001-012 LAST_ADMIN` ให้แสดงข้อความจาก server ใน toast

- [ ] **Step 1: เขียน test ที่ fail**
  - `list_rendersCardsOnMobileWidth`
  - `invite_emailTaken_showsFieldError`
  - `disableLastAdmin_showsServerMessage`
  - `resendOnlyForInvited`
- [ ] **Step 2: Run** `pnpm --filter backoffice test -- staff` ต้อง FAIL
- [ ] **Step 3: Implement** ตาม artboard Staff
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(backoffice): VDR-138 staff management page`

---

### Task VDR-139: Backoffice — Console (SUPER_ADMIN)

**Files:**
- Create: `apps/backoffice/src/features/console/{ConsoleDashboard,ShopsPage,ShopDetailPage,CreateShopDialog,SuspendDialog,UsersPage,AuditLogPage,SystemPage}.tsx`, `features/console/api.ts`, `locales/{th,en}/console.json`
- Test: `features/console/{ShopsPage.test.tsx,ShopDetailPage.test.tsx,AuditLogPage.test.tsx}`

**Interfaces:**
- Consumes: doc 07 §16 (ยกเว้น reports rebuild)
- Route `/admin/console/**` ทั้งหมด lazy-load (`React.lazy`) และอยู่ใต้ `RequireAuth roles={['SUPER_ADMIN']}`
- `ShopsPage` ค้นหา/กรอง status และ shopType/แบ่งหน้า โดยเก็บค่าใน URL search params
- `ShopDetailPage` มีปุ่มระงับร้าน (dialog ที่ต้องใส่เหตุผล), ปุ่มเปิดใช้งาน และปุ่ม reset รหัสของเจ้าของร้าน
- `AuditLogPage` ใช้ cursor pagination แบบปุ่ม "โหลดเพิ่ม"

- [ ] **Step 1: เขียน test ที่ fail**
  - `shops_filtersSyncToUrl`
  - `suspend_requiresReason_thenShowsSuspendedBadge`
  - `ownerReset_showsConfirmationToast`
  - `audit_loadMoreAppendsUsingCursor`
- [ ] **Step 2: Run** `pnpm --filter backoffice test -- console` ต้อง FAIL
- [ ] **Step 3: Implement** ตาม artboard Console, ConsoleShop, ConsoleDashboard, ConsoleUsers และ ConsoleAudit
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(backoffice): VDR-139 super admin console`

---

### Task VDR-140: Storefront scaffold — next-intl, rewrites, landing, signup

**Files:**
- Create: `apps/storefront/{next.config.ts,middleware.ts,src/i18n/request.ts,src/lib/api.ts}`
- Create: `apps/storefront/src/app/(marketing)/{layout.tsx,page.tsx,signup/page.tsx,signup/SignupForm.tsx}`, `messages/{th,en}/{common,landing,signup}.json`
- Test: `apps/storefront/src/i18n/request.test.ts`, `src/app/(marketing)/signup/SignupForm.test.tsx`

**Interfaces:**
- Produces: `next.config.ts` มี `rewrites` ที่ส่ง `/api/:path*` ไป `${API_INTERNAL_ORIGIN}/api/:path*` (dev: `http://localhost:8080`) และ `/files/:path*` ในแบบเดียวกัน ใช้ `output: 'standalone'`
- Produces: `src/lib/api.ts` — `serverApi` เรียกจากฝั่ง server ด้วย `API_INTERNAL_URL` และส่งต่อ header `Cookie`/`Accept-Language` ส่วน `browserApi` เรียกจาก browser ด้วย `NEXT_PUBLIC_API_BASE`
- Produces: `pickLocale({ cookie?: string; acceptLanguage?: string; shopDefault: Locale }): Locale` ตามลำดับใน Review Focus #5
  - cookie `NEXT_LOCALE`
  - ถ้ายังไม่มี cookie ใช้ default ของร้าน
  - หน้าที่ไม่ใช่ของร้าน (landing/signup) ใช้ `Accept-Language` แล้วตามด้วย `th`
- Landing ตาม artboard Landing (Iteration 1 มีแค่ส่วนหลักและ CTA สมัคร)
- `SignupForm` มีช่อง email, รหัสผ่าน, ชื่อ, ชื่อร้าน, slug, ประเภทร้าน (การ์ด A/B พร้อมคำอธิบาย) และภาษา
  - slug เติมให้อัตโนมัติจากชื่อร้านภาษาอังกฤษ (ถ้าชื่อเป็นไทยล้วนให้เว้นว่างให้ผู้ใช้กรอกเอง)
  - เช็คว่า slug ว่างไหมด้วย debounce 400ms และแสดงค่า `normalized` ที่ backend คืนมาเป็น `vendora.app/s/{slug}`
  - สมัครสำเร็จแล้วแสดงหน้า "ตรวจสอบอีเมล" พร้อมปุ่มส่งอีเมลยืนยันซ้ำ

- [ ] **Step 1: เขียน test ที่ fail**
  - `pickLocale_cookieWins`
  - `pickLocale_shopDefaultWhenNoCookie`
  - `pickLocale_unsupportedAcceptLanguageFallsBack`
  - `signup_slugTaken_showsReason`
  - `signup_showsNormalizedSlugPreview`
  - `signup_success_showsCheckEmailWithResend`
- [ ] **Step 2: Run** `pnpm --filter storefront test` ต้อง FAIL
- [ ] **Step 3: Implement**
- [ ] **Step 4: Run** `pnpm --filter storefront test && pnpm --filter storefront build` ต้อง PASS
- [ ] **Step 5: Commit** `feat(storefront): VDR-140 next-intl setup, landing and shop signup`

---

### Task VDR-141: Storefront — หน้าร้าน `/s/[slug]` + customer login/register

**Files:**
- Create: `apps/storefront/src/app/s/[slug]/{layout.tsx,page.tsx,not-found.tsx,login/page.tsx,register/page.tsx,reset-password/page.tsx}`
- Create: `apps/storefront/src/lib/{shop.ts,customer-session.ts}`, `src/components/shop/{ShopHeader,OpenStatusBadge,HoursList,ClosedState,LanguageSwitcher,CustomerAuthForm}.tsx`, `messages/{th,en}/shop.json`
- Test: `src/components/shop/{ShopHeader.test.tsx,OpenStatusBadge.test.tsx,ClosedState.test.tsx}`, `src/lib/shop.test.ts`

**Interfaces:**
- Consumes: `GET /public/shops/{slug}` (`PublicShopDto` จาก backend VDR-113), customer auth จาก doc 07 §15, `buildPalette`/`toCssVars`/`cssVarsToStyle`
- `layout.tsx` (Server Component) เรียก `getShop(slug)` ด้วย `cache()` ของ React แล้วฝัง CSS variables ของ theme ลงใน `<div style>` ที่ครอบทั้งหน้า และเลือก locale ด้วย `pickLocale`
  - ถ้าได้ `ER-002-005 SHOP_NOT_PUBLISHED` หรือ 404 ให้เรียก `notFound()` และแสดงหน้า "ไม่พบร้านค้า" ตาม artboard States ซึ่งต้องไม่บอกว่าร้านถูกระงับ
  - ส่งต่อ header `Set-Cookie` ของ `vg` ที่ backend ส่งกลับมาให้ browser (ทำใน route handler หรือ middleware ให้ cookie ไปถึง browser)
- `page.tsx` แสดงตามนี้:
  - ส่วนหัวร้านมีโลโก้ ชื่อ (ตามภาษาที่เลือก ถ้า `nameEn` ว่างให้ใช้ชื่อไทย) และ `OpenStatusBadge`
  - รายการเวลาเปิด-ปิด 7 วัน (ไฮไลต์วันนี้ตาม timezone ของร้าน)
  - ช่องทางชำระที่รับ
  - ถ้า `closedReason === 'SUSPENDED'` แสดง `ClosedState` ที่มีข้อความ "ปิดให้บริการชั่วคราว" อย่างเดียว
  - ถ้าเป็น `TEMPORARILY_CLOSED` หรือ `OUTSIDE_HOURS` แสดงป้ายว่าปิดอยู่พร้อมเวลาที่จะเปิดครั้งถัดไป
  - ยังไม่มีเมนูสินค้า ให้แสดงข้อความ `shop.menuComingSoon` แทน (เมนูมาใน Iteration 2)
- `LanguageSwitcher` เขียน cookie `NEXT_LOCALE` (`Path=/; Max-Age=1y; SameSite=Lax`) แล้ว `router.refresh()`
- `customer-session.ts` เก็บ access token ของลูกค้าใน memory ฝั่ง client แยกต่อร้าน และ refresh ด้วย `POST /api/v1/customer/shops/{slug}/refresh`
  - หน้า login/register ใช้ฟอร์มเดียวที่มี 2 แท็บตาม artboard StoreLogin
  - ช่อง identifier รับทั้งเบอร์โทรและ email
- จัด layout ให้ถูกที่ 360/393/820/1440px ส่วนหัวร้านต้องตัดชื่อยาวได้ (Review Focus #4)

- [ ] **Step 1: เขียน test ที่ fail**
  - `header_longThaiName_truncatesWithoutPushingLanguageSwitcher` — render ที่ความกว้าง 360 แล้วตรวจว่ามี class `line-clamp-2` และ `min-w-0` และปุ่มภาษาเป็น `shrink-0`
  - `header_englishLocaleFallsBackToThaiName`
  - `badge_openClosedTemporarilyClosed`
  - `suspended_showsOnlyClosedMessage_noHoursNoPayments`
  - `notPublished_rendersNotFoundWithoutSuspendWording`
  - `getShop_themeCssVarsEmbeddedInHtml` — ทดสอบ `renderToString` ของ layout แล้วต้องเจอ `--primary:` ใน HTML
- [ ] **Step 2: Run** `pnpm --filter storefront test -- shop` ต้อง FAIL
- [ ] **Step 3: Implement** ตาม artboard StoreA/StoreB (เฉพาะส่วนหัว), StoreLogin และ States
- [ ] **Step 4: Run** ต้อง PASS
- [ ] **Step 5: Commit** `feat(storefront): VDR-141 shop page with theme, hours, closed states and customer auth`

---

### Task VDR-142: ความครบถ้วน i18n + responsive pass + size budget

**Files:**
- Create: `scripts/check-locales.ts`, root script `pnpm check:locales`
- Create: `apps/{backoffice,storefront}/.size-limit.json`
- Modify: หน้าใดก็ตามที่ไม่ผ่านการตรวจ

**Interfaces:**
- Produces: `check-locales.ts` ตรวจว่า key ใน `th` และ `en` ของทุก namespace ตรงกันทุกตัว และไม่มีค่าว่าง ถ้าไม่ตรงให้ exit 1 ใช้กับทั้ง `apps/backoffice/locales` และ `apps/storefront/messages` และเรียกจาก `pnpm -w run ci`
- Budget ตาม doc 04 §10 ใส่ใน `.size-limit.json` (คัดค่าจาก doc 04 §10 ทุกตัว)

- [ ] **Step 1: เพิ่ม `check:locales` และ size-limit** เข้า `ci` แล้ว Run `pnpm -w run ci` ผลที่คาด: ถ้ามี key ขาดหรือเกิน budget ต้อง FAIL ให้แก้ทีละจุดจนผ่าน
- [ ] **Step 2: ตรวจ responsive ด้วยมือ** เปิด dev (`pnpm --filter backoffice dev`, `pnpm --filter storefront dev`) ใน Chrome DevTools ที่ 375, 393, 820×1180 (ทั้ง 2 แนว), 800×1280 และ 1440 ทุกหน้าใน Iteration 1 ต้องไม่มี horizontal scroll และปุ่มต้องไม่เล็กกว่า 44px สลับภาษาแล้วทุกข้อความต้องเปลี่ยน
- [ ] **Step 3: Run** `pnpm -w run ci` ต้อง PASS
- [ ] **Step 4: Commit** `chore(web): VDR-142 locale completeness check, size budgets and responsive fixes`

---

## Self-Review (ทำแล้ว)

**Spec coverage (doc 01 ฝั่ง frontend)**

| งาน | Task |
|---|---|
| i18n th/en ทั้ง 2 แอป | 134, 135, 140, 142 |
| theme engine | 133, 137, 141 |
| layout shell ของหลังบ้าน | 135 |
| signup | 140 |
| verify | 136 |
| wizard | 137 |
| staff | 138 |
| console | 139 |
| หน้า `/s/{slug}` | 141 |
| customer login/register | 141 |
| หน้าร้าน "ปิดให้บริการ" | 141 |

**Type consistency:** `MeResponse`, `ThemeDto`, `PublicShopDto` และ `LoginResponse` มาจาก `schema.d.ts` ที่ generate จาก backend ตัวเดียวกัน ชื่อจึงตรงกับแผน api

**จุดที่ต่างจากเอกสาร:** ปุ่มสลับภาษาของ backoffice ยังไม่บันทึกลง `users.locale` เพราะยังไม่มี endpoint (Iteration 2) ระบุไว้ใน VDR-135 แล้ว

**Review Focus:** ทั้ง 5 ข้อมี test ใน task ที่รับผิดชอบแล้ว (133, 132, 135, 141, 140)
