# Iteration 1 (v0.1.0 Foundation) — ภาพรวมแผน

แผน Iteration 1 มี 3 แผน แต่ละแผนได้ software ที่รันและทดสอบได้ด้วยตัวเอง. ผู้ใช้สร้าง git repo ไว้ให้ 2 ตัว
(ว่าง, branch `main`) — ใช้แทน 3 repo ในเอกสาร (`vendora-api` / `vendora-web` / `vendora-deploy`):

| ลำดับ | แผน | Repo (local) | แทน repo ในเอกสาร | Ticket |
|---|---|---|---|---|
| 1 | [`2026-12-12-iteration1-api.md`](2026-12-12-iteration1-api.md) | `/Users/iesuser/work_spec/GIT/vendora_backend` | `vendora-api` | VDR-101 … VDR-119 |
| 2 | [`2026-12-12-iteration1-web.md`](2026-12-12-iteration1-web.md) | `/Users/iesuser/work_spec/GIT/vendora_frontend` | `vendora-web` | VDR-131 … VDR-142 |
| 3 | [`2026-12-12-iteration1-local-deploy.md`](2026-12-12-iteration1-local-deploy.md) | `vendora_backend/deploy/` (ไม่มี repo แยก) | `vendora-deploy` | VDR-151 … VDR-154 |

ทำตามลำดับ 1 → 2 → 3. แผน 2 ต้องใช้ `openapi.json` จากแผน 1 (VDR-119). แผน 3 ต้องใช้ image ของทั้งสอง repo.
ทุกที่ในเอกสาร 05/10/11 ที่เขียน `vendora-api` ให้อ่านเป็น `vendora_backend`, `vendora-web` → `vendora_frontend`,
`vendora-deploy` → `vendora_backend/deploy`. Package Java ยังเป็น `com.vendora` และ artifactId `vendora-api` ตามเอกสาร.

## กติกา Ticket `VDR-`

- ทุก task มีรหัส `VDR-{nnn}` ไม่ซ้ำกัน. Iteration 1 ใช้ช่วง 1xx: api 101–129, web 131–149, deploy 151–159. Iteration ถัดไปใช้ 2xx, 3xx, …
- Branch: `feature/VDR-{nnn}-{short-name}`, เช่น `feature/VDR-107-staff-login`
- Commit: Conventional Commits ตาม doc 12 และใส่รหัส ticket ไว้หน้า subject:
  `feat(auth): VDR-107 staff login with lockout`
- Task ใหญ่ที่ต้องแตก commit ให้ทุก commit ใช้รหัส ticket เดียวกัน

## กติกา Local-only (ผู้ใช้สั่ง: "ไปต่อได้แค่ local ห้ามไปใช้อันอื่น")

- งานทั้งหมดอยู่บนเครื่องนี้: commit ลง repo local 2 ตัวได้, **ห้าม push** (ถึงแม้ repo จะมี remote `origin` ไป GitHub แล้วก็ตาม) จนกว่าผู้ใช้สั่ง, ห้ามใช้ GitHub Actions/GHCR/VPS
- DB, Redis และ SMTP รันใน Docker บนเครื่องนี้ อีเมลทุกฉบับไปที่ **Mailpit** (`http://localhost:8026`) ไม่มีอีเมลออกจริง
- SIT ใน exit criteria ใช้ **stack local ที่เหมือน SIT** แทน: `vendora_backend/deploy` + Caddy `https://vendora.localhost` (VDR-151). ขึ้น VPS จริงทำเมื่อผู้ใช้อนุมัติแยก
- การดาวน์โหลดจาก package registry ใช้เพื่อ build เท่านั้น: Maven Central, npm registry, Docker Hub image ทางการ (`postgres`, `redis`, `caddy`, `axllent/mailpit`, `eclipse-temurin`, `node`) และ Playwright browsers. **ต้องได้รับอนุมัติจากผู้ใช้ก่อนเริ่ม VDR-101**
- ห้ามติดตั้ง Claude skill/plugin จากภายนอก ใช้เฉพาะที่ติดตั้งอยู่แล้ว
- Secret ทุกตัวอยู่ในไฟล์ `.env` ที่ไม่ commit (`.gitignore`). ใน repo มีเฉพาะ `.env.example` ที่ใส่ค่า dev

## Toolchain ที่ต้องเตรียม (ตรวจแล้ว 2026-12-12)

| เครื่องมือ | สถานะตอนนี้ | ต้องทำ |
|---|---|---|
| JDK | มี OpenJDK 27.0.1 | ติดตั้ง Temurin 25 (`brew install --cask temurin@25`) ให้ตรง ADR-002 และ image runtime; กัน Mockito/ByteBuddy มีปัญหากับ class file ของ 27 |
| Maven | ไม่มี | `brew install maven` ครั้งเดียว แล้วสร้าง `./mvnw` (`mvn -N wrapper:wrapper -Dmaven=3.9.11`) ใน VDR-101 จากนั้นใช้ `./mvnw` อย่างเดียว |
| Node | v26.14.0 | ใช้ได้ |
| pnpm | ไม่มี | `npm install -g pnpm@10` และ pin `packageManager` ใน `package.json` |
| Docker / Compose | 29.8 / v5.5 | ใช้ได้ |
| Spring Boot | มี `4.1.1` ใน `~/.m2` | ใช้ `4.1.1` |

## Exit criteria → task ที่พิสูจน์

| Exit criterion (doc 01) | พิสูจน์ด้วย |
|---|---|
| สมัครร้าน → verify → wizard → `/s/{slug}` แสดงชื่อ/logo/theme/เวลาเปิด | VDR-111, 112, 113 (api) · VDR-137, 141 (web) · VDR-153 E2E `signup-to-storefront.spec.ts` |
| Tenant isolation: staff ร้าน A ยิงทุก endpoint ของร้าน B → ถูกปฏิเสธ | VDR-119 `TenantIsolationTest` |
| Login ผิด 5 ครั้ง → lock 15 นาที, refresh reuse → revoke ทั้ง family | VDR-107, 108 |
| SUPER_ADMIN ระงับร้าน → staff ใช้ไม่ได้ ≤ 60 วิ, หน้าร้านแสดง "ปิดให้บริการ" | VDR-105, 116 (api) · VDR-141 (web) · VDR-153 E2E `suspend.spec.ts` |
| สลับภาษา th/en ทุกหน้า, เปลี่ยน theme แล้วหน้าร้านเปลี่ยน | VDR-133, 135, 141 · VDR-153 E2E `locale-theme.spec.ts` |
| Deploy ขึ้น SIT แล้ว demo ได้ | **แทนด้วย** stack local VDR-151–152 (VPS ต้องรออนุมัติ) |

## นอก scope Iteration 1 (จงใจ)

- Catalog/stock/order/payment ทั้งหมด (Iteration 2+). ตาราง V1 สร้างครบทั้ง schema ตาม doc 06 แต่ entity/endpoint ทำเฉพาะของ Iteration 1
- Seed สินค้า/โต๊ะ/order ย้อนหลัง 60 วันตาม doc 06 §4.4 → ทำใน Iteration 2–5 เมื่อมี domain นั้น Iteration 1 seed แค่ร้าน + บัญชี + payment settings
- BR-U7 การผูกออเดอร์ guest: Iteration 1 ออก cookie `vg` และจำ `guestId`. การผูก `orders.guest_id` → customer ทำใน Iteration 3 ตอนมี orders
- Settings ordering/receipt/points (`/admin/settings/ordering|receipt|points`) → Iteration 3/4/5
- `/console/companies/{id}/reports/rebuild` → Iteration 5
- SSE, Idempotency-Key → Iteration 3
