# 11 — Deploy (VPS เครื่องเดียว)

## 1. Topology

```
                    Internet
                       │ 80/443
┌──────────────────────┼─────────────────────────────── VPS (Ubuntu 24.04) ─┐
│  ┌───────────────────▼──────────────┐                                     │
│  │ caddy  (TLS auto, routing,       │── /files/* ──► volume uploads/public │
│  │        static backoffice, gzip)  │── /admin/* ──► /srv/backoffice       │
│  └──────┬───────────────┬───────────┘                                     │
│         │ /api/*        │ /s/*, /                                          │
│  ┌──────▼──────┐  ┌─────▼───────┐                                          │
│  │ api :8080   │◄─┤ storefront  │   (internal network "backend")           │
│  │ Spring Boot │  │ Next :3000  │                                          │
│  └──┬──────┬───┘  └─────────────┘                                          │
│     │      │                                                               │
│  ┌──▼───┐ ┌▼─────┐   ┌──────────────┐   ┌──────────────┐                    │
│  │ pg17 │ │redis7│   │ uptime-kuma  │   │ backup (cron)│──► offsite target  │
│  └──────┘ └──────┘   └──────────────┘   └──────────────┘                    │
└────────────────────────────────────────────────────────────────────────────┘
```

## 2. VPS Sizing

| ระยะ | สเปก | รองรับโดยประมาณ |
|---|---|---|
| SIT / เริ่มต้น | 2 vCPU, 4 GB RAM, 80 GB SSD | ≤ 50 ร้าน, ~20 rps |
| Production MVP | **4 vCPU, 8 GB RAM, 160 GB SSD** | ≤ 300 ร้าน, ~50–80 rps |
| เมื่อโต | แยก Postgres ไปอีก VPS ก่อน (ขั้นแรกของการ scale) แล้วค่อยเพิ่ม api instance | |

Memory limit ต่อ container (4 GB): caddy 128M · api 1.2G · storefront 512M · postgres 1.2G (`shared_buffers=384MB`, `effective_cache_size=1GB`, `work_mem=8MB`, `max_connections=60`) · redis 160M · uptime-kuma 256M

## 3. `docker-compose.yml` (โครง — อยู่ใน repo `vendora-deploy`)

```yaml
name: vendora
services:
  caddy:
    image: caddy:2-alpine
    restart: unless-stopped
    ports: ["80:80", "443:443", "443:443/udp"]
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data
      - caddy_config:/config
      - backoffice_dist:/srv/backoffice:ro
      - uploads:/data/uploads:ro
    environment: [BASE_DOMAIN, ACME_EMAIL]
    networks: [edge, backend]
    depends_on: [api, storefront]

  api:
    image: ${API_IMAGE}
    restart: unless-stopped
    env_file: .env.api
    volumes: [uploads:/data/uploads]
    networks: [backend]
    depends_on:
      postgres: { condition: service_healthy }
      redis: { condition: service_healthy }
    healthcheck:
      test: ["CMD", "wget", "-qO-", "http://localhost:8081/actuator/health/readiness"]
      interval: 15s
      retries: 5
    deploy: { resources: { limits: { memory: 1200M } } }
    read_only: true
    tmpfs: [/tmp]

  storefront:
    image: ${STOREFRONT_IMAGE}
    restart: unless-stopped
    env_file: .env.storefront
    networks: [backend]
    deploy: { resources: { limits: { memory: 512M } } }

  backoffice-assets:              # copy static build เข้า volume แล้วจบ
    image: ${BACKOFFICE_IMAGE}
    volumes: [backoffice_dist:/out]
    command: ["sh", "-c", "rm -rf /out/* && cp -r /app/dist/. /out/"]
    restart: "no"

  postgres:
    image: postgres:17-alpine
    restart: unless-stopped
    environment:
      POSTGRES_DB: vendora
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    volumes:
      - pgdata:/var/lib/postgresql/data
      - ./postgres/init:/docker-entrypoint-initdb.d:ro     # สร้าง role vendora_owner / vendora_app
      - ./postgres/postgresql.conf:/etc/postgresql/postgresql.conf:ro
    command: ["postgres", "-c", "config_file=/etc/postgresql/postgresql.conf"]
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U postgres"]
      interval: 10s
    deploy: { resources: { limits: { memory: 1200M } } }

  redis:
    image: redis:7-alpine
    restart: unless-stopped
    command: ["redis-server", "/usr/local/etc/redis/redis.conf"]
    volumes:
      - ./redis/redis.conf:/usr/local/etc/redis/redis.conf:ro
      - redisdata:/data
    networks: [backend]
    healthcheck:
      test: ["CMD-SHELL", "redis-cli -a \"$$REDIS_PASSWORD\" ping | grep PONG"]
    environment: [REDIS_PASSWORD]
    deploy: { resources: { limits: { memory: 160M } } }

  uptime-kuma:
    image: louislam/uptime-kuma:1
    restart: unless-stopped
    volumes: [kuma:/app/data]
    networks: [backend]

networks:
  edge: {}
  backend: { internal: false }

volumes: { caddy_data: {}, caddy_config: {}, pgdata: {}, redisdata: {}, uploads: {}, backoffice_dist: {}, kuma: {} }
```

> Postgres / Redis **ไม่มี `ports:`** — เข้าถึงได้จาก network ภายในเท่านั้น; เข้า DB จากเครื่อง dev ใช้ SSH tunnel

## 4. Caddyfile

```caddy
{
    email {$ACME_EMAIL}
}

{$BASE_DOMAIN} {
    encode zstd gzip

    header {
        Strict-Transport-Security "max-age=31536000; includeSubDomains"
        X-Content-Type-Options nosniff
        Referrer-Policy strict-origin-when-cross-origin
        X-Frame-Options DENY
        Permissions-Policy "camera=(self), geolocation=(), microphone=()"
        -Server
    }

    # SSE — ห้าม buffer
    @sse path /api/v1/admin/events /api/v1/public/shops/*/bills/*/events
    handle @sse {
        reverse_proxy api:8080 {
            flush_interval -1
            header_up X-Forwarded-For {remote_host}
        }
    }

    handle /api/* {
        reverse_proxy api:8080 {
            header_up X-Forwarded-For {remote_host}     # เขียนทับ ไม่ต่อท้ายค่าที่ client ส่งมา
        }
    }

    handle_path /files/* {
        root * /data/uploads/public
        header Cache-Control "public, max-age=31536000, immutable"
        file_server
    }

    handle /admin* {
        root * /srv/backoffice
        @assets path /admin/assets/*
        header @assets Cache-Control "public, max-age=31536000, immutable"
        uri strip_prefix /admin
        try_files {path} /index.html
        file_server
    }

    handle {
        reverse_proxy storefront:3000
    }
}

uptime.{$BASE_DOMAIN} {
    basic_auth { admin {$KUMA_BASIC_AUTH_HASH} }
    reverse_proxy uptime-kuma:3001
}
```

- MVP ใช้ path-based → cert ปกติ (HTTP-01) ไม่ต้อง wildcard
- **v1.2 subdomain ต่อร้าน**: ต้อง wildcard cert `*.{BASE_DOMAIN}` ผ่าน DNS-01 → build Caddy ด้วย `xcaddy build --with github.com/caddy-dns/cloudflare` + `CLOUDFLARE_API_TOKEN`, เพิ่ม site `*.{BASE_DOMAIN}` ที่ rewrite `/{path}` → `/s/{label.1}{path}` ไปที่ storefront

## 5. ขั้นตอนเตรียม VPS (ครั้งเดียว)

```bash
# 1. ผู้ใช้ + SSH
adduser deploy && usermod -aG sudo deploy
# วาง public key ใน /home/deploy/.ssh/authorized_keys
sudo sed -i 's/^#\?PasswordAuthentication.*/PasswordAuthentication no/; s/^#\?PermitRootLogin.*/PermitRootLogin no/' /etc/ssh/sshd_config
sudo systemctl restart ssh

# 2. Firewall + fail2ban + auto security updates
sudo ufw default deny incoming && sudo ufw allow OpenSSH && sudo ufw allow 80,443/tcp && sudo ufw allow 443/udp && sudo ufw enable
sudo apt install -y fail2ban unattended-upgrades && sudo dpkg-reconfigure -plow unattended-upgrades

# 3. Docker
curl -fsSL https://get.docker.com | sh && sudo usermod -aG docker deploy

# 4. Swap 2GB (กัน OOM ตอน build/peak)
sudo fallocate -l 2G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab

# 5. โค้ด deploy
git clone git@github.com:<org>/vendora-deploy.git ~/vendora && cd ~/vendora
cp .env.example .env && cp .env.api.example .env.api && cp .env.storefront.example .env.storefront
chmod 600 .env*         # แล้วกรอกค่า
```

> ระวัง: Docker publish port จะข้าม UFW — ห้ามใส่ `ports:` ให้ service อื่นนอกจาก caddy

**DNS**: A record `{BASE_DOMAIN}` และ `uptime.{BASE_DOMAIN}` → IP VPS
**Email**: ตั้ง SPF, DKIM (จาก SMTP provider), DMARC `p=quarantine` ให้โดเมนผู้ส่ง ไม่งั้น email ลง spam

## 6. CI/CD (GitHub Actions)

```
push tag v*  ──►  vendora-api:  mvn verify (unit + Testcontainers + tenant isolation + ArchUnit)
                                → docker build (multi-stage, temurin 25 jre alpine, non-root) → push ghcr.io/<org>/vendora-api:{tag}
             ──►  vendora-web:  pnpm lint + typecheck + test + build → 2 images (storefront, backoffice) → push
             ──►  deploy job (manual approval สำหรับ prod):
                    ssh deploy@vps "cd ~/vendora && ./scripts/deploy.sh {tag}"
```

`scripts/deploy.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
TAG="$1"
cd ~/vendora
./scripts/backup.sh pre-deploy-"$TAG"                         # backup ก่อนทุก deploy
sed -i "s|^\(API_IMAGE=.*:\).*|\1$TAG|; s|^\(STOREFRONT_IMAGE=.*:\).*|\1$TAG|; s|^\(BACKOFFICE_IMAGE=.*:\).*|\1$TAG|" .env
docker compose pull
docker compose run --rm backoffice-assets
docker compose up -d --no-deps api                             # Flyway migrate ตอน start
docker compose up -d --no-deps storefront caddy
./scripts/smoke.sh                                             # curl health + หน้าร้าน demo (sit)
docker image prune -f
```

- Downtime ตอน restart api ~5–15 วินาที (ยอมรับได้ใน MVP — deploy ช่วงร้านปิด 02:00–05:00)
- **Migration ต้อง backward-compatible 1 version** (expand → migrate → contract) เพื่อ rollback image ได้โดยไม่ต้อง rollback DB
- Rollback: `./scripts/deploy.sh <tag ก่อนหน้า>`; ถ้า migration พัง → restore จาก backup `pre-deploy-*`

## 7. Backup & Restore

### 7.1 Backup (cron บน host — `scripts/backup.sh`)

```bash
#!/usr/bin/env bash
set -euo pipefail
LABEL="${1:-daily-$(date +%F)}"
DIR=~/backups/"$LABEL"; mkdir -p "$DIR"
docker compose exec -T postgres pg_dump -U postgres -Fc vendora > "$DIR/vendora.dump"
docker run --rm -v vendora_uploads:/u:ro -v "$DIR":/b alpine tar czf /b/uploads.tgz -C /u .
sha256sum "$DIR"/* > "$DIR/SHA256SUMS"
rsync -az --delete-after ~/backups/ "$BACKUP_TARGET"            # ปลายทางนอก VPS (เครื่องอื่น/NAS/VPS ที่สอง)
find ~/backups -maxdepth 1 -name 'daily-*' -mtime +7 -exec rm -rf {} +
find ~/backups -maxdepth 1 -name 'pre-deploy-*' -mtime +30 -exec rm -rf {} +
```

```
# crontab -e (user deploy)
30 3 * * *  cd ~/vendora && ./scripts/backup.sh >> ~/backups/backup.log 2>&1
0  4 * * 0  cd ~/vendora && ./scripts/backup.sh weekly-$(date +\%G-W\%V) >> ~/backups/backup.log 2>&1
```

- เก็บ: daily 7 วัน · weekly 8 สัปดาห์ · pre-deploy 30 วัน
- **Offsite บังคับ** — backup ที่อยู่บน VPS เดียวกับ DB ไม่นับว่าเป็น backup (เลือกได้: VPS ราคาถูกอีกตัว, NAS ที่บ้าน/ออฟฟิศผ่าน rsync+SSH)
- Uptime Kuma ตั้ง push monitor ให้ backup script ping หลังเสร็จ → ไม่มี ping 26 ชม. = แจ้งเตือน email

### 7.2 Restore (ทดสอบทุกเดือนบน SIT)

```bash
docker compose stop api storefront
docker compose exec -T postgres psql -U postgres -c "DROP DATABASE vendora WITH (FORCE);" -c "CREATE DATABASE vendora OWNER vendora_owner;"
docker compose exec -T postgres pg_restore -U postgres -d vendora --no-owner --role=vendora_owner < ~/backups/<label>/vendora.dump
docker run --rm -v vendora_uploads:/u -v ~/backups/<label>:/b alpine sh -c "rm -rf /u/* && tar xzf /b/uploads.tgz -C /u"
docker compose up -d api storefront && ./scripts/smoke.sh
```

เป้าหมาย: **RPO ≤ 24 ชม., RTO ≤ 1 ชม.** (MVP) — ถ้าต้อง RPO ต่ำกว่านี้ เพิ่ม WAL archiving (pgBackRest) ใน v1.1

## 8. Monitoring & Operations

| สิ่งที่เฝ้า | วิธี | แจ้งเตือน |
|---|---|---|
| เว็บล่ม | Uptime Kuma: `https://{BASE_DOMAIN}/api/v1/public/health`, หน้าร้าน demo | email ภายใน 2 นาที |
| Backup ไม่รัน | Kuma push monitor | 26 ชม. |
| Disk > 80% | cron `df` script → Kuma push | ทันที |
| Outbox DEAD > 0 | หน้า console + log ERROR | ดูทุกวัน |
| Cert หมดอายุ | Caddy ต่ออัตโนมัติ + Kuma cert check | 14 วันก่อนหมด |
| Log | `docker logs` + json-file rotation (`max-size: 20m`, `max-file: 5` ใน `/etc/docker/daemon.json`) | — |

Metrics/Grafana: ยังไม่ทำใน MVP (Actuator prometheus endpoint เตรียมไว้แล้ว)

## 9. Local Development

```bash
# vendora-api
docker compose -f docker-compose.dev.yml up -d     # postgres:17, redis:7, mailpit (UI :8026, db :5433, redis :6380 — คนละพอร์ตกับ project อื่น)
cp .env.example .env                               # ค่า dev
./mvnw spring-boot:run -Dspring-boot.run.profiles=dev
# Swagger: http://localhost:8080/api/v1/docs

# vendora-web
pnpm install
pnpm --filter storefront dev      # http://localhost:3000/s/vendora-coffee
pnpm --filter backoffice dev      # http://localhost:5173/admin  (Vite proxy /api → :8080)
pnpm gen:api                      # regenerate api-client จาก OpenAPI ของ backend ที่รันอยู่
```

Dev ใช้ Vite proxy + Next rewrites ให้ `/api` ชี้ backend → same-origin เหมือน production (cookie ทำงานเหมือนจริง)

## 10. Go-live Checklist

- [ ] DNS, SPF/DKIM/DMARC ตั้งแล้ว ส่ง email ทดสอบไม่ลง spam
- [ ] `.env*` ครบ, secret สร้างใหม่ (ไม่ใช่ค่าจาก SIT), `chmod 600`
- [ ] Bootstrap SUPER_ADMIN แล้วลบ env `BOOTSTRAP_*` ออก
- [ ] UFW/fail2ban/SSH hardening ตาม §5
- [ ] Backup รันได้ + ส่งไป offsite + restore ทดสอบผ่าน
- [ ] Uptime Kuma monitors ครบ §8
- [ ] Security checklist `08` §13 ผ่าน
- [ ] Load test `01` v1.0 ผ่านบนสเปกเดียวกับ prod
