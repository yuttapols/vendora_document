# Vendora — เอกสาร Spec

> **Run Your Store Smarter** — แพลตฟอร์ม SaaS ให้ร้านค้าขนาดเล็กในไทยใช้รับออเดอร์ (คิว / สั่งผ่านโต๊ะ),
> ยืนยันการชำระเงิน, พิมพ์ใบเสร็จ, ดู stock และยอดขาย — เว็บเดียวให้บริการทุกร้าน

เอกสารชุดนี้เขียนให้ **คนที่มารับงานต่ออ่านแล้วลงมือได้ทันที** โดยไม่ต้องกลับไปถามเจ้าของไอเดีย
ทุกการตัดสินใจที่สำคัญมีเหตุผลกำกับไว้ใน [`docs/13-decision-log.md`](docs/13-decision-log.md)

## ลำดับการอ่าน

| # | เอกสาร | อ่านเมื่อ |
|---|---|---|
| 00 | [Overview](docs/00-overview.md) | ทุกคน — ภาพรวม, role, ประเภทร้าน, คำศัพท์ |
| 01 | [Scope & Roadmap](docs/01-scope-roadmap.md) | ทุกคน — MVP / iteration / version / exit criteria |
| 02 | [Business Logic](docs/02-business-logic.md) | dev ทุกคน — กติกาธุรกิจ, state machine, การคำนวณเงิน |
| 03 | [Application Design](docs/03-application-design.md) | dev + designer — flow ผู้ใช้, รายการหน้าจอ, สิทธิ์ |
| 04 | [UI Design](docs/04-ui-design.md) | frontend + designer — brand, theme ร้าน, layout ต่อประเภทร้าน, responsive, i18n · [mockup canvas](https://claude.ai/artifact/KwCyyjQMGpMWmnj1vGTfVk) |
| 05 | [Technical Design](docs/05-technical-design.md) | dev — architecture, stack, โครงโฟลเดอร์, multi-tenant, auth, realtime |
| 06 | [Database Design](docs/06-database-design.md) | backend — ERD + DDL เต็ม + index |
| 07 | [API Specification](docs/07-api-specification.md) | backend + frontend — endpoint ทั้งหมด |
| 08 | [Security](docs/08-security.md) | ทุกคน — JWT, tenant isolation, injection, rate limit |
| 09 | [Error Handling](docs/09-error-handling.md) | ทุกคน — response format, error code catalog |
| 10 | [Config](docs/10-config.md) | dev + ops — env var, profile |
| 11 | [Deploy](docs/11-deploy.md) | ops — VPS, docker compose, Caddy, backup |
| 12 | [Coding Rules](docs/12-coding-rules.md) | dev ทุกคน — กฎกัน injection / tech debt / performance, DoD |
| 13 | [Decision Log](docs/13-decision-log.md) | ก่อนจะเปลี่ยนอะไรที่ "ดูแปลก" — เหตุผลอยู่ที่นี่ |

## สรุปสั้นที่สุด

- **Stack**: Spring Boot 4 (Java 25) modular monolith · PostgreSQL 17 · Redis 7 · Next.js (หน้าลูกค้า) ·
  Vite + React + Capacitor (หลังบ้าน, ต่อยอดเป็น app แท็บเล็ต) · Caddy · Docker Compose บน VPS เครื่องเดียว
- **Multi-tenant**: schema เดียว, ทุกตารางของร้านมี `company_id`, บังคับด้วย Hibernate `@TenantId` + composite FK + test
- **URL**: `https://{BASE_DOMAIN}/s/{shopSlug}` (ลูกค้า) · `/admin` (หลังบ้านร้าน) · `/admin/console` (เจ้าของแพลตฟอร์ม) · `/api` (backend)
- **ไม่มี Kafka / microservice** — email ส่งผ่าน outbox table ใน Postgres, realtime ผ่าน SSE + Redis pub/sub
- **เงิน** เก็บเป็นสตางค์ (`BIGINT`) เสมอ, ยอดรวมคำนวณที่ server เท่านั้น
- **ไม่ตัดเงินจริง** — ลูกค้าเลือก เงินสด / PromptPay QR / โอนธนาคาร แล้ว **พนักงานกดยืนยัน**

## Repository ที่จะสร้าง (ตอนเริ่มเขียนโค้ด)

| Repo | เนื้อหา |
|---|---|
| `vendora_document` | เอกสารชุดนี้ |
| `vendora-api` | Spring Boot backend |
| `vendora-web` | pnpm monorepo: `apps/storefront` (Next.js), `apps/backoffice` (Vite + Capacitor), `packages/*` |
| `vendora-deploy` | `docker-compose.yml`, `Caddyfile`, backup/restore scripts |

## สถานะเอกสาร

- เวอร์ชันเอกสาร: **v0.1 (draft for approval)** — 2026-12-12
- ยังไม่มีโค้ด — ต้องอนุมัติ schema (`06`) + โครงโฟลเดอร์ (`05`) ก่อนเริ่ม Iteration 1
