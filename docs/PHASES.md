# 🏗️ Build Phases — UMKM-Site Engine
**Skala Prioritas · Full Integration · Production-Grade · Tahan 10 Tahun**

---

## Prinsip Arsitektur (Tidak Boleh Dikompromikan)

Sebelum satu baris kode pun ditulis, 7 prinsip ini harus menjadi fondasi setiap keputusan teknis:

| # | Prinsip | Implementasi Konkret |
|---|---|---|
| 1 | **Mobile-First, Always** | Target Lighthouse ≥ 90 di mobile. Semua UI dirancang dari 375px ke atas. |
| 2 | **Tenant Isolation is Sacred** | Row-Level Security via `tenant_id` di SETIAP query. Middleware wajib reject request tanpa konteks tenant. |
| 3 | **Fail Loudly, Never Silently** | Tidak ada `try/catch` tanpa logging. Error dikategorikan: user error vs system error. |
| 4 | **Schema First** | Database schema, API contract, dan TypeScript types ditulis SEBELUM implementasi. |
| 5 | **Edge-Ready from Day 1** | Storefront harus bisa di-serve dari Cloudflare Workers/Edge tanpa refactor besar di masa depan. |
| 6 | **Observability Built-In** | Setiap request masuk ke log. Setiap error masuk ke Sentry. Setiap transaksi masuk ke audit trail. |
| 7 | **Dependency Minimalism** | Setiap library pihak ketiga harus bisa diganti dalam 1-2 hari kerja. Tidak ada vendor lock-in di core business logic. |

---

## 🔧 Tech Stack Final (Dipilih untuk 10 Tahun)

### Core Stack
| Layer | Teknologi | Alasan |
|---|---|---|
| **Frontend** | Next.js 14+ (App Router, TypeScript) | SSR + SSG + Edge Runtime, ecosystem terluas, tidak akan mati |
| **Styling** | Tailwind CSS + shadcn/ui | Utility-first, tidak ada runtime overhead, komponen bisa di-own sendiri |
| **Backend** | Node.js + Fastify (TypeScript) | 2-3x lebih cepat dari Express, schema validation built-in, future-proof |
| **Database** | PostgreSQL 16 | ACID, JSON support, row-level security native, terbukti 30+ tahun |
| **Cache & Queue** | Redis 7 (Upstash untuk serverless) | Session, rate-limit, job queue, pub/sub notifikasi |
| **ORM** | Drizzle ORM | Type-safe, zero overhead, SQL-first (tidak magic), migrasi eksplisit |
| **Auth** | Custom JWT + bcrypt (roadmap: OTP WA) | Full control, tidak bergantung vendor |
| **File Storage** | Cloudflare R2 + CDN | S3-compatible, tanpa egress fee, built-in CDN global |
| **Email** | Resend | Modern API, deliverability tinggi, murah |
| **Billing** | Midtrans | Lokal, semua metode Indonesia, dokumentasi bagus |
| **DNS/Domain** | Cloudflare API | Wildcard, custom domain, SSL otomatis |
| **Monitoring** | Sentry (error) + Posthog (analytics) | Open source friendly, bisa self-host di masa depan |
| **CI/CD** | GitHub Actions | Gratis, reliable, ecosystem luas |
| **Container** | Docker + docker-compose (dev) | Konsistensi environment dev ↔ prod |
| **Hosting** | Railway / Render (awal) → VPS dedicated (setelah 1000 tenant) | Mudah scale, tidak terikat satu vendor |

### Kenapa Stack Ini Tahan 10 Tahun?
- **Next.js + TypeScript**: Backed by Vercel + komunitas terbesar di web ecosystem. TypeScript menjadi standar industri.
- **PostgreSQL**: Database paling battle-tested di dunia. Tidak akan digantikan dalam 10 tahun.
- **Tailwind + shadcn**: Tidak ada runtime, komponen bisa di-copy ke codebase sendiri (no vendor lock-in).
- **Drizzle ORM**: SQL-first berarti tidak ada "magic query" yang tiba-tiba rusak saat upgrade.
- **Redis**: Standar de-facto untuk caching. Upstash memungkinkan scaling serverless tanpa refactor.

---

## 📁 Struktur Monorepo

```
umkm-site/
├── apps/
│   ├── web/                    # Next.js — Dashboard SaaS + Storefront
│   │   ├── app/
│   │   │   ├── (auth)/         # Login, Register, Lupa Password
│   │   │   ├── (dashboard)/    # Semua halaman UMKM setelah login
│   │   │   │   ├── builder/    # Block Editor
│   │   │   │   ├── products/   # Manajemen Produk
│   │   │   │   ├── orders/     # Order Management
│   │   │   │   ├── settings/   # Domain, QRIS, Profil Toko
│   │   │   │   └── billing/    # Upgrade Plan, Invoice
│   │   │   ├── [tenant]/       # Storefront publik (dynamic routing)
│   │   │   │   ├── page.tsx    # Homepage toko
│   │   │   │   ├── catalog/    # Katalog produk
│   │   │   │   └── checkout/   # Keranjang & checkout
│   │   │   └── api/            # API Routes (Next.js)
│   │   └── components/
│   │       ├── builder/        # Block Editor components
│   │       ├── storefront/     # Komponen storefront (render template)
│   │       ├── dashboard/      # UI dashboard
│   │       └── ui/             # shadcn/ui base components
│   │
│   └── api/                    # Fastify API — untuk operasi berat
│       ├── routes/
│       │   ├── auth/
│       │   ├── tenants/
│       │   ├── products/
│       │   ├── orders/
│       │   ├── qris/           # QRIS Dynamic Generator
│       │   ├── templates/
│       │   └── billing/
│       ├── services/           # Business logic
│       ├── middleware/         # Auth, tenant isolation, rate-limit
│       └── workers/            # Background jobs (domain check, notif)
│
├── packages/
│   ├── database/               # Drizzle schema, migrations, seed
│   │   ├── schema/
│   │   │   ├── tenants.ts
│   │   │   ├── users.ts
│   │   │   ├── products.ts
│   │   │   ├── orders.ts
│   │   │   ├── templates.ts
│   │   │   └── domains.ts
│   │   └── migrations/
│   ├── qris-engine/            # QRIS Dynamic Generator (isolated library)
│   │   ├── parser.ts           # EMVCo tag parser
│   │   ├── generator.ts        # Dynamic QR builder
│   │   └── crc16.ts            # CRC16-CCITT implementation
│   ├── template-engine/        # JSON Template renderer
│   ├── types/                  # Shared TypeScript types
│   └── utils/                  # Shared utilities
│
├── docs/
│   ├── PRD.md
│   ├── PHASES.md               # File ini
│   ├── API.md                  # API contract documentation
│   ├── DATABASE.md             # Schema documentation
│   └── RUNBOOK.md              # Ops runbook
│
├── docker-compose.yml          # PostgreSQL + Redis untuk dev lokal
├── turbo.json                  # Turborepo config
└── package.json                # Root workspace
```

---

## 🗄️ Database Schema (Master)

```sql
-- ============================================
-- TENANTS (Toko UMKM)
-- ============================================
CREATE TABLE tenants (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  slug            VARCHAR(63) UNIQUE NOT NULL,     -- namatoko.saasmu.id
  name            VARCHAR(255) NOT NULL,
  category        VARCHAR(100) NOT NULL,
  logo_url        TEXT,
  tagline         VARCHAR(255),
  whatsapp        VARCHAR(20) NOT NULL,
  plan            VARCHAR(20) NOT NULL DEFAULT 'free',  -- free|starter|pro
  plan_expires_at TIMESTAMPTZ,
  is_active       BOOLEAN NOT NULL DEFAULT true,
  nmid            TEXT,                            -- encrypted, QRIS NMID
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================
-- USERS (Pemilik & Staff)
-- ============================================
CREATE TABLE users (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  email           VARCHAR(255) UNIQUE NOT NULL,
  password_hash   TEXT NOT NULL,
  role            VARCHAR(20) NOT NULL DEFAULT 'owner',  -- owner|staff
  name            VARCHAR(255),
  is_active       BOOLEAN NOT NULL DEFAULT true,
  last_login_at   TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_users_tenant ON users(tenant_id);

-- ============================================
-- CUSTOM DOMAINS
-- ============================================
CREATE TABLE custom_domains (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  domain          VARCHAR(255) UNIQUE NOT NULL,
  status          VARCHAR(20) NOT NULL DEFAULT 'pending',
  -- pending|verified|active|failed|expired
  verified_at     TIMESTAMPTZ,
  ssl_issued_at   TIMESTAMPTZ,
  cf_zone_id      TEXT,               -- Cloudflare Zone ID
  last_checked_at TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================
-- STOREFRONT PAGES (JSON blocks)
-- ============================================
CREATE TABLE storefront_pages (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  template_id     VARCHAR(100),
  theme_config    JSONB NOT NULL DEFAULT '{}',
  sections        JSONB NOT NULL DEFAULT '[]',    -- Array of blocks
  published_at    TIMESTAMPTZ,
  published_hash  TEXT,                           -- hash of published sections
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE UNIQUE INDEX idx_pages_tenant ON storefront_pages(tenant_id);

-- ============================================
-- PRODUCTS
-- ============================================
CREATE TABLE products (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  name            VARCHAR(255) NOT NULL,
  description     TEXT,
  price           INTEGER NOT NULL,               -- Rupiah, tanpa desimal
  price_original  INTEGER,                        -- Harga coret (promo)
  images          TEXT[] NOT NULL DEFAULT '{}',   -- Array URL, max 5
  category        VARCHAR(100),
  variants        JSONB,                          -- [{label, options:[]}]
  stock           INTEGER,                        -- NULL = unlimited
  is_available    BOOLEAN NOT NULL DEFAULT true,
  sort_order      INTEGER NOT NULL DEFAULT 0,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_products_tenant ON products(tenant_id);
CREATE INDEX idx_products_tenant_available ON products(tenant_id, is_available);

-- ============================================
-- ORDERS
-- ============================================
CREATE TABLE orders (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  order_number    VARCHAR(20) NOT NULL,           -- ORD-XXXX-XXXXXX
  buyer_name      VARCHAR(255) NOT NULL,
  buyer_whatsapp  VARCHAR(20),
  buyer_address   TEXT,
  items           JSONB NOT NULL,                 -- snapshot produk saat order
  subtotal        INTEGER NOT NULL,
  payment_method  VARCHAR(20) NOT NULL,           -- qris|transfer|cod
  payment_status  VARCHAR(20) NOT NULL DEFAULT 'pending',
  order_status    VARCHAR(20) NOT NULL DEFAULT 'new',
  -- new|processing|completed|cancelled
  notes           TEXT,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_orders_tenant ON orders(tenant_id);
CREATE INDEX idx_orders_tenant_status ON orders(tenant_id, order_status);
CREATE INDEX idx_orders_created ON orders(created_at DESC);

-- ============================================
-- TEMPLATES (JSON-Driven)
-- ============================================
CREATE TABLE templates (
  id              VARCHAR(100) PRIMARY KEY,       -- tpl_kuliner_01
  name            VARCHAR(255) NOT NULL,
  category        VARCHAR(100) NOT NULL,
  preview_url     TEXT NOT NULL,
  tags            TEXT[] NOT NULL DEFAULT '{}',
  is_seasonal     BOOLEAN NOT NULL DEFAULT false,
  is_active       BOOLEAN NOT NULL DEFAULT true,
  plan_required   VARCHAR(20) NOT NULL DEFAULT 'free',
  payload         JSONB NOT NULL,                 -- full JSON schema
  sort_order      INTEGER NOT NULL DEFAULT 0,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- ============================================
-- BILLING / SUBSCRIPTIONS
-- ============================================
CREATE TABLE subscriptions (
  id              UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  tenant_id       UUID NOT NULL REFERENCES tenants(id) ON DELETE CASCADE,
  plan            VARCHAR(20) NOT NULL,
  status          VARCHAR(20) NOT NULL DEFAULT 'active',
  -- active|past_due|cancelled|expired
  midtrans_order_id TEXT,
  amount          INTEGER NOT NULL,
  billing_cycle   VARCHAR(10) NOT NULL DEFAULT 'monthly',
  starts_at       TIMESTAMPTZ NOT NULL,
  expires_at      TIMESTAMPTZ NOT NULL,
  cancelled_at    TIMESTAMPTZ,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
CREATE INDEX idx_subs_tenant ON subscriptions(tenant_id);
CREATE INDEX idx_subs_expires ON subscriptions(expires_at) WHERE status = 'active';

-- ============================================
-- ANALYTICS EVENTS (append-only)
-- ============================================
CREATE TABLE analytics_events (
  id              BIGSERIAL PRIMARY KEY,
  tenant_id       UUID NOT NULL,
  event_type      VARCHAR(50) NOT NULL,           -- page_view|product_view|add_to_cart|checkout
  product_id      UUID,
  session_id      VARCHAR(64),
  country         VARCHAR(2),
  device_type     VARCHAR(20),                    -- mobile|tablet|desktop
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
) PARTITION BY RANGE (created_at);
-- Partisi per bulan untuk performa query analytics

CREATE INDEX idx_events_tenant_type ON analytics_events(tenant_id, event_type);
CREATE INDEX idx_events_tenant_date ON analytics_events(tenant_id, created_at DESC);

-- ============================================
-- AUDIT LOG (immutable)
-- ============================================
CREATE TABLE audit_log (
  id              BIGSERIAL PRIMARY KEY,
  tenant_id       UUID,
  user_id         UUID,
  action          VARCHAR(100) NOT NULL,
  entity_type     VARCHAR(50),
  entity_id       UUID,
  old_value       JSONB,
  new_value       JSONB,
  ip_address      INET,
  created_at      TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

---

## 🔌 API Contract (Core Endpoints)

### Authentication
```
POST   /api/auth/register          — Daftar akun baru
POST   /api/auth/login             — Login, return JWT + refresh token
POST   /api/auth/refresh           — Refresh JWT
POST   /api/auth/logout            — Revoke refresh token
POST   /api/auth/forgot-password   — Kirim link reset
POST   /api/auth/reset-password    — Reset password dengan token
```

### Tenant / Toko
```
GET    /api/tenant/me              — Info toko + plan aktif
PATCH  /api/tenant/me              — Update info toko
POST   /api/tenant/domain          — Daftarkan custom domain
GET    /api/tenant/domain/status   — Cek status domain + SSL
DELETE /api/tenant/domain          — Hapus custom domain
PATCH  /api/tenant/payment         — Update NMID / pengaturan bayar
```

### Storefront Builder
```
GET    /api/builder/page           — Ambil layout halaman (sections JSON)
PUT    /api/builder/page           — Simpan draft layout
POST   /api/builder/page/publish   — Publish halaman ke live
GET    /api/builder/templates      — List template tersedia per plan
POST   /api/builder/apply-template — Apply template ke toko
```

### Products
```
GET    /api/products               — List produk (dengan filter, pagination)
POST   /api/products               — Tambah produk baru
GET    /api/products/:id           — Detail produk
PATCH  /api/products/:id           — Edit produk
DELETE /api/products/:id           — Hapus produk (soft delete)
PATCH  /api/products/:id/toggle    — Toggle available/unavailable
POST   /api/products/reorder       — Update sort_order (drag reorder)
POST   /api/products/upload-image  — Upload foto produk → R2
```

### Orders
```
POST   /api/orders                 — Buat order baru (dari storefront)
GET    /api/orders                 — List order masuk (dashboard tenant)
GET    /api/orders/:id             — Detail order
PATCH  /api/orders/:id/status      — Update status order
GET    /api/orders/export          — Export CSV (Pro Plan)
```

### QRIS Engine
```
POST   /api/qris/validate          — Validasi NMID / string QRIS statis
POST   /api/qris/generate          — Generate QR dinamis (nominal + NMID)
```

### Billing
```
GET    /api/billing/plans          — List plan + harga
POST   /api/billing/checkout       — Buat transaksi Midtrans
POST   /api/billing/webhook        — Midtrans payment notification
GET    /api/billing/history        — Riwayat pembayaran
GET    /api/billing/invoice/:id    — Download invoice PDF
```

### Storefront (Public, No Auth)
```
GET    /s/:slug                    — Ambil data storefront untuk render
GET    /s/:slug/products           — List produk publik (dengan cache)
POST   /s/:slug/orders             — Submit order dari storefront
POST   /s/:slug/track              — Analytics event tracking
```

---

## 📋 PHASE 1 — Foundation & Core Engine
**Durasi: 6 Minggu | Prioritas: MUST HAVE**
**Output: Sistem siap digunakan pertama kali, end-to-end**

### Week 1-2: Infrastructure & Auth

**Tujuan:** Project berjalan lokal dan di server, auth bekerja sempurna.

#### Setup Infrastruktur
- [ ] Init monorepo dengan Turborepo + pnpm workspaces
- [ ] Setup `docker-compose.yml` (PostgreSQL 16 + Redis 7)
- [ ] Setup `.env` schema + validasi environment variables saat startup (jika ada var wajib yang hilang, app TIDAK boleh start)
- [ ] Setup CI/CD pipeline dasar (GitHub Actions: lint + type-check + test on PR)
- [ ] Setup Sentry untuk error monitoring (web + api)
- [ ] Deploy skeleton ke Railway/Render (agar ada URL untuk testing mobile)

#### Database & Schema
- [ ] Buat semua tabel sesuai schema di atas menggunakan Drizzle ORM
- [ ] Setup migration system (drizzle-kit)
- [ ] Buat seed script: 1 super admin + 2 demo tenant + produk sample
- [ ] Implementasi Row-Level Security middleware (semua query wajib include `tenant_id`)
- [ ] Setup database connection pooling (PgBouncer atau Drizzle built-in pool)

#### Authentication System
- [ ] Implementasi `POST /api/auth/register` — validasi email, hash password bcrypt(12), buat tenant + user sekaligus
- [ ] Implementasi `POST /api/auth/login` — return JWT (15 menit) + refresh token (30 hari) disimpan di HttpOnly cookie
- [ ] Implementasi `POST /api/auth/refresh`
- [ ] Implementasi `POST /api/auth/logout` (revoke refresh token di Redis)
- [ ] Auth middleware — validasi JWT + inject `req.user` + `req.tenant`
- [ ] Rate limiting — login: 10x/15 menit per IP (Redis-based)

#### Multi-Tenancy Routing
- [ ] Next.js middleware untuk deteksi tenant dari: subdomain (`slug.saasmu.id`) ATAU custom domain ATAU path prefix
- [ ] Wildcard DNS setup di Cloudflare (`*.saasmu.id`)
- [ ] Slug validation & reservation (blacklist: `www`, `api`, `admin`, `app`, dll)

---

### Week 3-4: Product Management & Storefront Engine

**Tujuan:** UMKM bisa tambah produk. Storefront bisa diakses publik dengan performa tinggi.

#### Product CRUD
- [ ] Semua endpoint products (GET list, POST, PATCH, DELETE, toggle, reorder)
- [ ] Upload foto produk ke Cloudflare R2 — validasi MIME (jpg/png/webp saja), max 2MB per foto, resize otomatis (800px max width) sebelum simpan
- [ ] Validasi batas plan (Free: max 5 produk aktif — enforce di service layer, bukan hanya frontend)
- [ ] Soft delete (set `is_available = false` + flag deleted, bukan hapus dari DB)

#### Storefront Engine
- [ ] Next.js dynamic route `[tenant]` — resolve tenant dari subdomain/custom domain
- [ ] `GET /s/:slug` — return storefront data (sections JSON + produk + tema)
- [ ] Server-Side Rendering (SSR) dengan `revalidate: 60` (ISR — Incremental Static Regeneration)
- [ ] Renderer template JSON → React components
- [ ] Mobile-first CSS (base 375px, breakpoint 768px, 1280px)
- [ ] Skeleton loading states untuk semua blok
- [ ] Error boundary per blok (satu blok rusak tidak merusak seluruh halaman)

#### Performance Targets (wajib tercapai sebelum lanjut)
- [ ] Lighthouse Mobile Score ≥ 85
- [ ] LCP (Largest Contentful Paint) ≤ 2.5 detik di simulasi 3G
- [ ] CLS (Cumulative Layout Shift) ≤ 0.1
- [ ] Semua foto produk di-serve via CDN dengan `Cache-Control: public, max-age=31536000`

---

### Week 5-6: Block Editor & Template Bank

**Tujuan:** UMKM bisa edit tampilan toko tanpa koding.

#### Block Editor
- [ ] UI panel editor — sidebar kanan dengan form edit per blok
- [ ] Live preview — perubahan terlihat real-time (menggunakan React state, BUKAN reload halaman)
- [ ] Implementasi 10 tipe blok MVP (HeroBanner, ProductGrid, ProductList, AboutSection, Testimonials, ContactBar, PriceList, GalleryGrid, AnnouncementBanner, CountdownTimer)
- [ ] Drag-to-reorder sections (gunakan `@dnd-kit/sortable`)
- [ ] Tambah/hapus section
- [ ] Auto-save draft setiap 30 detik (optimistic update ke server)
- [ ] Tombol "Publish" — snapshot sections ke `published_hash`, ISR invalidation
- [ ] Tombol "Preview" — buka storefront di tab baru tanpa publish
- [ ] Undo/Redo (menggunakan `immer` + history stack, max 50 langkah)

#### Template Bank (12 Template)
- [ ] Buat payload JSON untuk semua 12 template sesuai spec di PRD
- [ ] Seed templates ke database
- [ ] UI gallery template — filter by kategori, preview full-width
- [ ] Apply template: replace sections + theme_config, pertahankan data produk yang sudah ada
- [ ] Template replacement warning dialog ("Desain kamu akan diganti, lanjutkan?")

#### WhatsApp Checkout
- [ ] Keranjang belanja (state management: Zustand + localStorage untuk persistence)
- [ ] Form data pembeli (nama, alamat, WA — WA opsional)
- [ ] Generator pesan WA (format lengkap sesuai spec PRD)
- [ ] Tombol "Checkout via WhatsApp" — buka `wa.me/{nomor}?text={encoded_message}`
- [ ] Halaman konfirmasi order ("Pesanan kamu sudah dikirim ke toko!")
- [ ] Simpan order ke database (status: `new`)

---

## 📋 PHASE 2 — Monetisasi & Killer Feature
**Durasi: 4 Minggu | Prioritas: MUST HAVE**
**Output: Platform menghasilkan revenue, QRIS Dinamis live**

### Week 7-8: Billing & Subscription System

#### Pricing & Plan Management
- [ ] Halaman pricing (`/pricing`) — tabel perbandingan 3 plan, CTA upgrade
- [ ] Plan enforcement di seluruh sistem: setiap fitur premium cek plan via middleware
- [ ] Grace period 3 hari setelah plan expired sebelum downgrade ke Free
- [ ] Downgrade logic: produk ke-6+ di-hide (bukan dihapus), fitur premium disabled

#### Midtrans Integration
- [ ] Setup Midtrans SDK (server-side)
- [ ] `POST /api/billing/checkout` — buat Midtrans transaction, return Snap token
- [ ] Midtrans Snap embed di frontend (modal payment)
- [ ] `POST /api/billing/webhook` — handle notifikasi payment:
  - `settlement` → aktifkan plan + set `plan_expires_at`
  - `expire` / `cancel` → log saja
- [ ] Webhook signature verification (WAJIB — validasi `SHA512(order_id+status_code+gross_amount+server_key)`)
- [ ] Retry mechanism untuk webhook yang gagal (maksimal 3x retry dengan exponential backoff)
- [ ] Invoice PDF generator (`@react-pdf/renderer`) — auto-generate setelah payment settlement
- [ ] Email konfirmasi pembayaran (via Resend)

#### Subscription Lifecycle
- [ ] Cron job harian: cek `plan_expires_at` → kirim email reminder H-7, H-3, H-1
- [ ] Cron job harian: downgrade tenant yang sudah 3 hari lewat expired
- [ ] Upgrade mid-cycle: hitung prorata (sisa hari × tarif harian)

---

### Week 9-10: Dynamic QRIS Engine & Custom Domain

#### QRIS Engine (`packages/qris-engine`)
- [ ] Implementasi EMVCo Tag Parser — parsing string QRIS statis menjadi tag map
- [ ] Implementasi CRC16-CCITT (seed FFFF) — algoritma murni, zero dependency
- [ ] NMID Validator — validasi format string QRIS standar Bank Indonesia
- [ ] Dynamic QR Generator:
  1. Parse QRIS statis tenant
  2. Inject/replace Tag 54 (Transaction Amount)
  3. Remove Tag 54 jika ada, tambahkan Tag 54 baru
  4. Recalculate CRC16 di Tag 63
  5. Render string QRIS baru → gambar QR via `qrcode` library
- [ ] Cache hasil QR di Redis: key = `qr:{tenant_id}:{amount_rupiah}`, TTL = 10 menit
- [ ] Unit tests untuk qris-engine — WAJIB 100% coverage (ini financial logic, tidak boleh ada bug)
- [ ] Error handling: NMID invalid → response 400 + pesan ramah + link tutorial

#### Custom Domain System
- [ ] `POST /api/tenant/domain` — daftar domain, generate instruksi DNS yang jelas
- [ ] Background worker (BullMQ + Redis): polling verifikasi DNS setiap 5 menit
- [ ] Cloudflare API integration: tambah custom hostname ke CF Zone setelah verified
- [ ] SSL provisioning via Cloudflare (automatic setelah hostname ditambahkan)
- [ ] `GET /api/tenant/domain/status` — polling dari frontend untuk status real-time
- [ ] Notif email + WA saat domain active / failed
- [ ] Next.js middleware update: handle routing custom domain ke tenant yang tepat

---

## 📋 PHASE 3 — Retensi & Growth Features
**Durasi: 5 Minggu | Prioritas: HIGH**
**Output: Fitur yang membuat tenant tidak churn**

### Week 11-12: Order Management Dashboard

- [ ] Halaman `Dashboard > Pesanan` — list semua order dengan filter status + search
- [ ] Detail order: item, total, info pembeli, metode bayar, timeline status
- [ ] Update status order: tombol satu klik (Proses → Selesai, atau Batalkan)
- [ ] Real-time notifikasi order baru via Server-Sent Events (SSE) — tidak perlu refresh
- [ ] Badge counter "Pesanan Baru" di sidebar dashboard
- [ ] Export pesanan CSV (Pro Plan) — nama, produk, total, status, tanggal

### Week 12-13: Visitor Analytics

- [ ] Event tracking di storefront: `page_view`, `product_view`, `add_to_cart`, `checkout_start`, `checkout_complete` — POST ke `/s/:slug/track` (fire-and-forget, non-blocking)
- [ ] Dashboard analytics sederhana:
  - Total pengunjung unik hari ini / 7 hari / 30 hari
  - Grafik tren pengunjung (line chart)
  - Produk paling sering dilihat (top 5)
  - Produk paling sering masuk keranjang (top 5)
  - Jam ramai toko (heatmap per jam)
  - Sumber traffic (langsung / dari Google / dari Instagram)
- [ ] Data analytics di-query dari `analytics_events` table (partisi bulanan)

### Week 13-14: SEO & Social Sharing

- [ ] Auto-generate meta tags per toko:
  - `title`: "{Nama Toko} — {Tagline}"
  - `description`: auto-generate dari kategori + nama produk teratas
  - `og:image`: foto produk pertama atau logo toko
  - `og:url`: URL canonical (subdomain atau custom domain)
- [ ] Sitemap XML otomatis per toko (diakses di `{domain}/sitemap.xml`)
- [ ] Robots.txt per toko
- [ ] Structured data (JSON-LD) untuk produk — eligible masuk Google Shopping
- [ ] Link-in-Bio Mode: route `/link/{slug}` — satu halaman vertikal mobile-only

### Week 15: Social Proof & Reviews

- [ ] Setelah buyer submit order → tampil halaman "Pesanan Terkirim" + link "Beri Penilaian"
- [ ] Halaman review: rating 1-5 bintang + teks ulasan + nama pembeli (nama opsional)
- [ ] Review tersimpan di DB, tampil di storefront pada blok `Testimonials`
- [ ] Dashboard tenant bisa moderate review (sembunyikan/tampilkan)
- [ ] Schema markup `Review` + `AggregateRating` untuk SEO

---

## 📋 PHASE 4 — Scale & Distribution
**Durasi: 4 Minggu | Prioritas: MEDIUM**
**Output: Mesin pertumbuhan organik**

### Week 16-17: Pro Plan Features

- [ ] Multi-User Staff: invite staff via email, role assignment (Owner / Staff)
- [ ] Staff session: JWT berbeda dengan scope terbatas
- [ ] Advanced analytics: funnel checkout, conversion rate per produk
- [ ] Priority support badge + dedicated WA support channel

### Week 17-18: Afiliasi / Reseller System

- [ ] Setiap Tenant Starter/Pro bisa generate link afiliasi unik (`saasmu.id/ref/{kode}`)
- [ ] Tracking klik + konversi via kode referral (cookie 30 hari)
- [ ] Komisi 30% dari bulan pertama bayar referral
- [ ] Dashboard afiliasi: total referral, yang sudah bayar, komisi pending, komisi terbayar
- [ ] Pencairan komisi: manual (transfer ke rekening) — automasi belum diperlukan di awal
- [ ] Anti-fraud: self-referral diblokir, IP yang sama diblokir

### Week 18-19: AI Product Description

- [ ] Upload foto produk → call OpenAI GPT-4o Vision API
- [ ] Prompt: "Kamu adalah copywriter e-commerce Indonesia. Berikan: nama produk, deskripsi 1-2 kalimat menarik, dan saran rentang harga. Bahasa: Indonesia. Tone: hangat dan natural."
- [ ] Hasil ditampilkan sebagai saran, UMKM bisa edit sebelum simpan
- [ ] Rate limit per plan: Free = 0, Starter = 10x/bulan, Pro = unlimited
- [ ] Fallback graceful jika API OpenAI down: tampil pesan "Coba lagi nanti"

### Week 19-20: QR Standee Generator

- [ ] PDF generator: A4 landscape + A5 portrait design
- [ ] Konten: QR code ke storefront + nama toko + tagline + "Scan untuk Order Online"
- [ ] 3 pilihan desain template standee (clean, colorful, minimal)
- [ ] Warna mengikuti tema toko otomatis
- [ ] Download PDF siap cetak (300 DPI, CMYK-safe colors)

---

## 📋 PHASE 5 — Platform Maturity
**Durasi: Ongoing | Prioritas: LONG-TERM**

### Template Marketplace
- [ ] Portal submission untuk kreator eksternal
- [ ] Review & approval workflow (tim internal)
- [ ] Revenue sharing: kreator dapat Rp X per kali template di-apply oleh tenant
- [ ] Versioning template (tenant tidak auto-update jika template berubah)

### Public API
- [ ] API key management per tenant
- [ ] Documented REST API untuk: produk, order, storefront data
- [ ] Webhook outgoing: notif ke URL tenant saat ada order baru
- [ ] Rate limiting per API key
- [ ] OpenAPI/Swagger docs

### Enterprise Features
- [ ] White-label: SaaS ini bisa dijalankan ulang dengan branding berbeda
- [ ] Bulk tenant management untuk reseller besar
- [ ] SLA monitoring dashboard
- [ ] Data export lengkap (GDPR-style data portability)

---

## 🧪 Testing Strategy

### Mandatory Tests (tidak boleh skip)
| Layer | Tool | Coverage Target |
|---|---|---|
| `packages/qris-engine` | Vitest | 100% — financial logic |
| API endpoints | Supertest + Vitest | ≥ 80% |
| Auth middleware | Vitest | 100% |
| Billing webhook | Vitest | 100% — payment logic |
| Drizzle schema migrations | Drizzle test mode | 100% |

### Integration Tests
- [ ] End-to-end checkout flow: tambah ke keranjang → generate QRIS → submit order → order tersimpan di DB
- [ ] Billing flow: pilih plan → Midtrans mock → webhook settlement → plan aktif
- [ ] Domain flow: daftar domain → DNS verified → SSL issued → routing aktif

### Performance Tests
- [ ] Artillery load test: storefront harus handle 100 req/detik tanpa degradasi
- [ ] Lighthouse CI: score harus ≥ 85 di setiap PR yang menyentuh storefront

---

## 🔒 Security Checklist (Per Phase)

### Phase 1 (wajib selesai sebelum Phase 2)
- [ ] Semua password di-hash bcrypt(12), tidak pernah di-log
- [ ] JWT secret minimal 256-bit entropy
- [ ] NMID/QRIS string dienkripsi at-rest (AES-256-GCM) sebelum masuk DB
- [ ] SQL injection: Drizzle ORM parameterized queries (tidak ada raw string concatenation)
- [ ] XSS: semua output di-escape (React default) + CSP header
- [ ] CSRF: SameSite=Strict cookie + custom request header validation
- [ ] File upload: validasi MIME type di server (tidak percaya Content-Type dari client), max size enforced

### Phase 2 (sebelum billing live)
- [ ] Midtrans webhook signature verification (WAJIB, sudah disebut di atas)
- [ ] Cloudflare WAF aktif di domain utama
- [ ] Rate limiting di semua endpoint publik (storefront, checkout, auth)
- [ ] Dependency audit otomatis di CI (npm audit, tidak ada HIGH/CRITICAL yang tidak di-address)

### Ongoing
- [ ] Dependency updates otomatis via Dependabot (weekly)
- [ ] Secret scanning di repo (GitHub secret scanning aktif)
- [ ] Penetration test sederhana sebelum setiap major launch

---

## 📊 Definition of Done (Per Phase)

### Phase 1 Done ✅ ketika:
- UMKM bisa daftar → pilih template → tambah produk → storefront live dalam < 10 menit
- Storefront load dalam < 2 detik di simulasi 3G
- Lighthouse mobile ≥ 85
- Semua unit tests lulus
- Tidak ada error di Sentry dalam 24 jam smoke test

### Phase 2 Done ✅ ketika:
- Tenant bisa upgrade plan dan bayar via Midtrans berhasil
- QRIS Dinamis generate QR yang bisa di-scan via semua e-wallet utama
- Custom domain propagasi dan SSL aktif dalam < 24 jam
- 100% unit test coverage untuk qris-engine

### Phase 3 Done ✅ ketika:
- Dashboard order menerima dan update pesanan real-time
- Analytics menampilkan data yang akurat (tidak ada event ganda)
- SEO: halaman storefront masuk Google Search Console dalam 30 hari
- Review system end-to-end bekerja

### Phase 4 Done ✅ ketika:
- Sistem afiliasi berjalan tanpa celah fraud
- AI description menghasilkan output yang relevan dan dalam Bahasa Indonesia
- Standee PDF siap cetak di percetakan lokal

---

## 🚨 Risk Register

| Risiko | Kemungkinan | Dampak | Mitigasi |
|---|---|---|---|
| QRIS string format berubah dari Bank Indonesia | Rendah | Tinggi | Abstract QRIS engine sebagai package terpisah, mudah update |
| Midtrans API down saat user checkout | Sedang | Tinggi | Tampil pesan error ramah + retry otomatis + manual konfirmasi via WA |
| Cloudflare custom domain rate limit | Rendah | Sedang | Monitor usage, siapkan fallback ke Vercel Platforms API |
| Database pertumbuhan besar (analytics events) | Sedang | Sedang | Partisi tabel bulanan + archival policy setelah 12 bulan |
| Tenant abuse (spam produk/toko) | Sedang | Rendah | Rate limiting + manual review untuk Free plan |
| Pergantian framework Next.js breaking | Rendah | Tinggi | Abstract storefront renderer, tidak coupled ke Next.js internals |
| Redis down (cache hilang) | Sedang | Rendah | Semua cache bersifat optional — app harus berjalan tanpa Redis (degraded mode) |

---

## 🗓️ Timeline Summary

```
Bulan 1    Bulan 2    Bulan 3    Bulan 4    Bulan 5    Bulan 6+
─────────  ─────────  ─────────  ─────────  ─────────  ────────────────
Phase 1:   Phase 1:   Phase 2:   Phase 3:   Phase 4:   Phase 5:
W1-W2      W3-W6      W7-W10     W11-W15    W16-W20    Ongoing
Infra +    Editor +   Billing +  Orders +   Afiliasi   Marketplace +
Auth +     Template   QRIS +     Analytics  + AI +     Public API +
Products   Bank +     Domain     + SEO +    Standee    Enterprise
           WA         Binding    Reviews
           Checkout
           
           ↓          ↓          ↓          ↓
          [SOFT      [QRIS      [Pro Plan  [Scale
          LAUNCH]    Live]      Launch]    Launch]
```

---

*Dokumen ini adalah living document. Update wajib setiap ada keputusan teknis baru atau perubahan scope.*
*Terakhir diperbarui: disesuaikan dengan PRD v2.0*
