# 📑 Product Requirement Document (PRD) — Enhanced
**UMKM-Site Engine (Multi-Tenant Website Builder)**

| Metadata | Detail |
|---|---|
| **Product Name** | UMKM-Site Engine |
| **Versi Dokumen** | v2.0 — Enhanced |
| **Status** | Draft for Review |
| **Target Pasar** | UMKM Indonesia (Non-Tech Savvy, 1M+ TAM) |
| **Model Bisnis** | SaaS Multi-Tenant, Freemium |
| **Harga Entry** | Rp 0 (Free) → Rp 99.000/bln (Starter) → Rp 199.000/bln (Pro) |

---

## 📍 1. Executive Summary & Core Value Proposition

Platform ini memecahkan satu masalah besar: **UMKM Indonesia tidak punya toko online karena ribet dan mahal.** Bukan karena tidak mau.

Solusinya bukan sekadar website builder — ini adalah **Mesin Penjualan Digital** yang bekerja di atas infrastruktur WhatsApp + QRIS yang sudah UMKM gunakan setiap hari.

### Tiga Pilar Nilai Utama:
1. **Zero Friction Setup** — Toko online jadi dalam < 10 menit, tanpa domain, hosting, atau koding.
2. **Bayar Pakai Cara Mereka** — QRIS Dinamis (tanpa payment gateway berbayar) + WhatsApp Checkout.
3. **Bahasa & Konteks Lokal** — Template, copy, dan UX dirancang untuk pasar Indonesia, bukan terjemahan produk barat.

---

## 🏗️ 2. System Architecture & Multi-Tenancy Design

```
                            [ Pembeli / Visitor ]
                                      │
                                      ▼
                        [ Cloudflare Edge / CDN ]
              (Wildcard *.saasmu.id + Custom Domain via CF API)
                                      │
              ┌───────────────────────┴───────────────────────┐
              ▼                                               ▼
  [ Main SaaS Platform ]                           [ Tenant Storefront ]
  Dashboard, Builder, Billing                     (SSR / Edge-Cached)
              │                                               │
              └───────────────────────┬───────────────────────┘
                                      ▼
                       [ API Gateway — Node.js / Express ]
                                      │
                     ┌────────────────┴────────────────┐
                     ▼                                 ▼
             [ PostgreSQL ]                    [ Redis Cache ]
          (Single DB, tenant_id)          (Session, Rate-Limit, QR Cache)
                     │
                     ▼
              [ Object Storage ]
           (Foto produk, logo toko,
            generated QR, template assets)
```

### Keputusan Teknis Utama:

| Keputusan | Pilihan | Alasan |
|---|---|---|
| Frontend Framework | **Next.js 14 (App Router)** | SSR + Static Generation, ecosystem matang, Vercel/Cloudflare friendly |
| Backend | **Node.js + Express / Fastify** | Tim familiar, performa cukup untuk MVP |
| Database | **PostgreSQL** (Single DB, shared schema) | Efisiensi cost, mudah migrasi, `tenant_id` row-level isolation |
| Cache | **Redis** | Session, rate limiting, cache QR code yang sudah di-generate |
| Storage | **Cloudflare R2 / AWS S3** | Murah, CDN built-in |
| DNS Automation | **Cloudflare API** | Wildcard + custom domain management |
| Auth | **NextAuth.js / Custom JWT** | Fleksibel, support OTP WhatsApp di masa depan |
| Billing | **Midtrans** | Lokal, support semua metode pembayaran Indonesia |

---

## 👤 3. Aktor & Permission System

### 3.1. Tabel Aktor

| Aktor | Deskripsi | Akses Utama |
|---|---|---|
| **Super Admin** | Tim internal SaaS | Semua tenant, billing, template management |
| **Tenant Owner** | Pemilik UMKM | Dashboard toko sendiri, billing, semua fitur |
| **Tenant Staff** | Karyawan UMKM (Pro Plan) | Kelola produk & pesanan, tidak bisa ubah billing/domain |
| **Buyer / Visitor** | Pengunjung toko | Lihat katalog, keranjang, checkout (tanpa akun wajib) |

### 3.2. Permission Matrix

| Fitur | Super Admin | Tenant Owner | Tenant Staff | Buyer |
|---|---|---|---|---|
| Kelola Template Bank | ✅ | ❌ | ❌ | ❌ |
| Edit Info Toko | ✅ | ✅ | ❌ | ❌ |
| Tambah/Edit Produk | ✅ | ✅ | ✅ | ❌ |
| Lihat Pesanan Masuk | ✅ | ✅ | ✅ | ❌ |
| Ubah Paket Berlangganan | ✅ | ✅ | ❌ | ❌ |
| Akses Data Toko Lain | ✅ | ❌ | ❌ | ❌ |
| Checkout Produk | ❌ | ❌ | ❌ | ✅ |

---

## 🗺️ 4. User Journey & Flow Utama

### 4.1. Flow Onboarding UMKM (< 10 Menit)

```
[Landing Page]
      │
      ▼
[Daftar: Email + Password / Lanjut dengan Google]
      │
      ▼
[Isi Info Toko Dasar]
  - Nama Toko
  - Kategori Bisnis (dropdown: Kuliner, Fashion, Jasa, dll)
  - Nomor WhatsApp Pemilik
      │
      ▼
[Pilih Template] ← Difilter otomatis berdasarkan kategori
      │
      ▼
[Preview Template dengan Nama Toko sudah terisi otomatis]
      │
      ▼
[Tambah Produk Pertama]
  - Foto (upload / ambil dari HP)
  - Nama, Harga, Deskripsi
  - Stok (opsional)
      │
      ▼
[Toko Live! URL: {namatoko}.saasmu.id]
      │
      ▼
[Prompt Upgrade] → Input NMID → Dynamic QRIS aktif
```

### 4.2. Flow Checkout Buyer

```
[Storefront Toko]
      │
      ▼
[Lihat Produk → Klik "Tambah ke Keranjang"]
      │
      ▼
[Keranjang Belanja]
  - Review item, kuantitas, total
  - Isi nama & alamat pengiriman (jika diperlukan toko)
      │
      ▼
[Pilih Metode Bayar]
  ┌──────────────┬──────────────────────┐
  ▼              ▼                      ▼
[QRIS Instan] [Transfer Manual]  [COD — jika aktif]
  │              │
  ▼              ▼
[QR Code      [Nomor Rekening
 otomatis      + instruksi]
 nominal pas]
      │
      ▼
[Klik "Konfirmasi Pesanan via WhatsApp"]
      │
      ▼
[WhatsApp terbuka → Pesan terformat otomatis terkirim ke WA toko]
      │
      ▼
[Buyer melihat halaman "Pesanan Terkirim" + ringkasan order]
```

### 4.3. Flow Upgrade Plan (UMKM)

```
[Dashboard → Notif "Limit 5 Produk Tercapai" / Banner Upgrade]
      │
      ▼
[Halaman Pricing — bandingkan Free vs Starter vs Pro]
      │
      ▼
[Pilih Starter (Rp 99.000/bln)]
      │
      ▼
[Checkout via Midtrans]
  - QRIS, Transfer Bank, GoPay, OVO, dll
      │
      ▼
[Pembayaran Berhasil → Plan aktif instan]
      │
      ▼
[Redirect ke Setup Custom Domain + Setup NMID QRIS]
      (Wizard guided, step-by-step)
```

---

## ⚡ 5. Feature Breakdown & Functional Requirements

### 5.1. Instant Dynamic QRIS Generator ⭐ (Killer Feature)

**Cara Kerja:**
1. UMKM memasukkan string QRIS Statis atau NMID di menu **Pengaturan Pembayaran**
2. Sistem validasi format string (parsing tag EMVCo, CRC16 check)
3. Saat buyer checkout, engine:
   - Ambil string QRIS statis tenant
   - Inject Tag `54` (Transaction Amount = total belanja)
   - Recalculate Tag `63` (CRC16-CCITT FFFF)
   - Render QR baru via Canvas/SVG
4. QR Code dinamis di-cache di Redis (TTL: 10 menit) per kombinasi `tenant_id + total_amount`

**Error Handling:**
| Kondisi | Respons Sistem |
|---|---|
| NMID tidak valid / format salah | Pesan error spesifik + link tutorial cara cek NMID |
| CRC16 tidak cocok setelah generate | Log error, fallback ke WA Manual Checkout, notif ke tenant |
| NMID belum diisi tenant | Tombol QRIS hidden di storefront, hanya tampil metode WA Manual |

---

### 5.2. WhatsApp Direct Checkout Engine

**Format Pesan Otomatis (dapat dikustomisasi per toko):**
```
Halo [Nama Toko] 👋, saya mau pesan dari website:
━━━━━━━━━━━━━━━━━━━━━━━
🛒 DETAIL PESANAN:
• 2x Kopi Nira Aren — Rp 36.000
• 1x Croissant Cokelat — Rp 22.000
━━━━━━━━━━━━━━━━━━━━━━━
💰 Total: Rp 58.000
💳 Bayar: Sudah Scan QRIS ✅

📦 Kirim ke:
Nama  : Budi Santoso
Alamat: Jl. Mawar No. 12, Jakarta Selatan
━━━━━━━━━━━━━━━━━━━━━━━
Mohon diproses ya Kak! 🙏
```

**Konfigurasi di Dashboard Toko:**
- Nomor WA aktif (wajib)
- Toggle: Tampilkan/sembunyikan tombol WA di storefront
- Custom pesan salam pembuka (opsional)

---

### 5.3. Website Builder — Block Editor

> ⚠️ **Ini komponen paling kompleks.** Keputusan arsitektur di sini menentukan 60% timeline.

**Rekomendasi: Block-Based Editor (bukan drag-and-drop bebas)**

Alasan: Drag-and-drop bebas (Webflow-style) terlalu kompleks untuk MVP dan terlalu sulit bagi UMKM non-teknis. Block editor (Notion/Framer-style) jauh lebih mudah digunakan dan cepat dibangun.

**Cara Kerja:**
- Setiap halaman terdiri dari **Sections/Blok** yang bisa ditambah, dihapus, dan diurutkan (drag reorder)
- Setiap blok punya tipe: HeroBanner, ProductGrid, Testimoni, Tentang Kami, Kontak, dll
- Klik blok → panel edit di sidebar kanan muncul (ubah teks, warna, gambar)
- Perubahan terlihat **live preview** langsung

**Blok Tersedia (MVP):**

| Tipe Blok | Deskripsi |
|---|---|
| `HeroBanner` | Judul besar + subtitle + tombol CTA + gambar latar |
| `ProductGrid` | Grid katalog produk (2-3 kolom) |
| `ProductList` | List produk vertikal (cocok mobile) |
| `AboutSection` | Teks "Tentang Toko" + foto |
| `Testimonials` | Slider atau grid ulasan pelanggan |
| `ContactBar` | Alamat, jam buka, peta embed, WA link |
| `PriceList` | Tabel harga layanan (untuk jasa) |
| `GalleryGrid` | Grid foto galeri (untuk fotografer, salon, dll) |
| `AnnouncementBanner` | Banner promo / pengumuman di atas halaman |
| `CountdownTimer` | Hitung mundur promo/event (untuk seasonal template) |

---

### 5.4. Dynamic JSON-Driven Template Architecture

Template disimpan sebagai **JSON Schema di database**, bukan hardcode di frontend. Ini memungkinkan:
- Template baru tanpa re-deploy
- A/B testing template
- Template Marketplace di masa depan

**Schema JSON Template (Lengkap):**
```json
{
  "template_id": "tpl_kuliner_01",
  "version": 1,
  "category": "Kuliner",
  "name": "Kopi Kekinian & Bistro",
  "preview_image": "https://cdn.saasmu.id/previews/tpl_kuliner_01.jpg",
  "tags": ["cafe", "kopi", "makanan", "minuman"],
  "is_seasonal": false,
  "theme_config": {
    "primary_color": "#4A2E2B",
    "secondary_color": "#E8D8C8",
    "accent_color": "#D4A853",
    "font_heading": "Plus Jakarta Sans",
    "font_body": "Inter",
    "border_radius": "12px",
    "button_style": "rounded"
  },
  "default_sections": [
    {
      "id": "hero_1",
      "type": "HeroBanner",
      "order": 1,
      "is_locked": false,
      "content": {
        "title": "{{store_name}}",
        "subtitle": "Seduhan hangat untuk hari yang produktif",
        "button_text": "Lihat Menu",
        "button_link": "#catalog",
        "image_url": "https://cdn.saasmu.id/templates/coffee-hero.jpg"
      }
    },
    {
      "id": "catalog_grid",
      "type": "ProductGrid",
      "order": 2,
      "is_locked": false,
      "content": {
        "title": "Menu Kami",
        "columns": 2,
        "show_price": true,
        "show_add_to_cart": true,
        "show_qr_button": false
      }
    },
    {
      "id": "contact_1",
      "type": "ContactBar",
      "order": 3,
      "is_locked": false,
      "content": {
        "show_whatsapp": true,
        "show_address": true,
        "show_hours": true,
        "show_map": false
      }
    }
  ]
}
```

**Variabel Template (`{{variable}}`):**
- `{{store_name}}` — Nama toko
- `{{store_tagline}}` — Tagline toko
- `{{store_whatsapp}}` — Nomor WA
- `{{store_logo}}` — URL logo
- `{{store_category}}` — Kategori bisnis

---

### 5.5. Product & Catalog Management

**Data Model Produk:**

```
Product {
  id              UUID
  tenant_id       UUID  (FK → tenants)
  name            String
  description     Text  (opsional)
  price           Integer (dalam Rupiah, tanpa desimal)
  price_original  Integer (untuk coret harga promo, opsional)
  images          String[] (array URL, max 5 foto)
  category        String (kategori dalam toko, bukan niche bisnis)
  variants        JSON  (contoh: [{label:"Ukuran", options:["S","M","L"]}])
  stock           Integer | null (null = unlimited/tidak dilacak)
  is_available    Boolean
  sort_order      Integer
  created_at      Timestamp
  updated_at      Timestamp
}
```

**Batasan per Plan:**

| Plan | Maks Produk | Foto per Produk | Varian |
|---|---|---|---|
| Free | 5 | 1 | ❌ |
| Starter | Unlimited | 5 | ✅ |
| Pro | Unlimited | 5 | ✅ |

---

### 5.6. Custom Domain Management

**Alur Setup Custom Domain:**
1. Tenant input domain yang dimiliki (misal: `tokobudistore.id`)
2. Sistem generate instruksi DNS: "Tambahkan CNAME `www` → `cname.saasmu.id`"
3. Tenant update DNS di registrar mereka (Niagahoster, Rumahweb, Namecheap, dll)
4. Sistem polling verifikasi DNS setiap 5 menit (maksimal 48 jam)
5. Setelah verified: SSL auto-provision via Cloudflare/Let's Encrypt
6. Status update real-time di dashboard tenant (Pending → Verified → Active)

**State Custom Domain:**

| Status | Deskripsi | Aksi Sistem |
|---|---|---|
| `PENDING` | Menunggu DNS propagasi | Polling, tampil instruksi ke user |
| `VERIFIED` | DNS sudah pointing ke server | Provision SSL |
| `ACTIVE` | Domain live dengan SSL | Routing aktif |
| `FAILED` | Timeout 48 jam / salah konfigurasi | Notif WA + email ke tenant |
| `EXPIRED` | Domain kadaluarsa di registrar | Notif 30 hari sebelum |

---

### 5.7. Order Management Dashboard (Fitur Baru ⭐)

> **Gap di PRD original yang krusial.** UMKM perlu tahu pesanan masuk, bukan hanya menunggu WA.

**Fitur:**
- List semua pesanan masuk yang datang dari storefront
- Status pesanan: `Baru` → `Diproses` → `Selesai` / `Dibatalkan`
- Detail pesanan: item, total, info pembeli, metode bayar, timestamp
- Notifikasi browser saat ada pesanan baru
- Export pesanan ke CSV/Excel (Pro Plan)

**Catatan:** Ini bukan pengganti WA checkout, melainkan **backup & tracking** — UMKM tetap balas via WA, tapi ada record terpusat.

---

## 🎨 6. Template Bank Blueprint (12 Template MVP)

| ID | Niche | Visual Style | Fitur Khusus |
|---|---|---|---|
| `TPL-KUL-01` | Warung & Resto Lokal | Warm, homey | Menu berkategori, WA float button, QRIS pop-up |
| `TPL-KUL-02` | Coffee Shop & Bakery | Minimalis, earthy | Pre-order/pickup toggle, galeri foto produk besar |
| `TPL-FAS-01` | Thrift & Fashion Boutique | Lookbook, editorial | Grid foto besar, varian ukuran & warna, badge "Sold Out" |
| `TPL-JAS-01` | Cuci Sepatu & Laundry | Clean, trust-building | Tabel pricelist, form estimasi berat |
| `TPL-JAS-02` | Salon & Barbershop | Sleek, premium | Form reservasi (tanggal/jam), daftar stylist + foto |
| `TPL-JAS-03` | Bengkel & Servis HP | Bold, informational | Form keluhan barang, embed Google Maps, jam operasional |
| `TPL-KLS-01` | Klinik Beauty & Skincare | Clean, medical | Katalog skincare + ingredients list, WhatsApp konsultasi |
| `TPL-KSM-01` | Hampers Lebaran/Natal | Festive, warm | Countdown promo, bundling paket, input ucapan kartu |
| `TPL-KSM-02` | Promo 17 Agustus | Merah-Putih, bold | Flash sale timer, tema nasional, badge diskon |
| `TPL-RET-01` | Toko Kelontong & Sembako | Dense, compact | Search produk, katalog rapat, kategori produk banyak |
| `TPL-JAS-04` | Jasa Foto / Fotografer | Portofolio, dark | Masonry gallery, paket harga event, form brief |
| `TPL-EDU-01` | Les Private & Kursus | Friendly, educational | Kurikulum list, profil pengajar, form pendaftaran |

**Standar Kualitas Template:**
- Setiap template wajib memiliki: preview desktop + mobile screenshot
- Responsive: mobile-first (80%+ traffic UMKM dari HP)
- Aksesibilitas: contrast ratio ≥ 4.5:1, font minimum 14px body
- Load time: < 1.5 detik di koneksi 3G (target Lighthouse score ≥ 85)

---

## 💡 7. Ide Tambahan yang Disarankan

> Ide-ide ini tidak ada di PRD original, tapi berpotensi menjadi diferensiasi kuat.

### 7.1. 🤖 AI Product Description Generator
**Apa:** UMKM upload foto produk → AI generate nama produk, deskripsi, dan suggested price range.
**Kenapa:** Hambatan terbesar UMKM onboarding bukan teknis, tapi "nulis deskripsi produk". Ini menghilangkan hambatan itu.
**Stack:** OpenAI GPT-4o Vision / Gemini API
**Milestone:** Bulan 4-5, opsional dengan rate limit per plan

### 7.2. 📱 Link-in-Bio Mode (Mini Storefront)
**Apa:** Versi ultra-ringkas toko yang dirancang untuk link di bio Instagram/TikTok — satu halaman, scroll vertical, produk teratas + tombol WA besar.
**Kenapa:** 90%+ UMKM sudah aktif di Instagram. Ini adalah jembatan konversi traffic sosmed ke penjualan.
**Implementasi:** URL khusus: `saasmu.id/link/{namatoko}` — beda dari storefront utama
**Milestone:** Bulan 2 (karena sederhana dan high-impact untuk akuisisi)

### 7.3. 📊 Heatmap Produk Terpopuler
**Apa:** Dashboard sederhana yang menampilkan: produk paling sering dilihat, produk paling sering masuk keranjang, jam ramai toko.
**Kenapa:** UMKM butuh insight ini untuk memutuskan stok dan promo — tanpa perlu pasang Google Analytics sendiri.
**Milestone:** Bulan 4-5

### 7.4. 🏪 Toko Offline Sync (QR Standee Generator)
**Apa:** UMKM bisa cetak/download QR Code yang mengarah ke toko online mereka + banner digital "Scan untuk Order Online" siap pakai.
**Kenapa:** Banyak UMKM punya lapak fisik (pasar, bazaar). Ini jembatan antara trafik offline ke online.
**Implementasi:** PDF generator sederhana dengan template desain
**Milestone:** Bulan 3 (effort rendah, value tinggi untuk akuisisi dari bazaar)

### 7.5. 💬 Broadcast WhatsApp ke Pelanggan
**Apa:** Tenant bisa kirim pesan promo ke semua pembeli yang pernah checkout via WA.
**Kenapa:** Retention tool yang powerful. Costnya nol karena pakai WA pribadi tenant.
**Catatan Penting:** Ini hanya bisa via WA pribadi tenant (bukan API), jadi sistemnya generate teks promo yang bisa di-copy-paste. Non-spammy karena opsional.
**Milestone:** Bulan 5-6

### 7.6. 🌟 Social Proof Auto-Collector
**Apa:** Setelah buyer klik "Pesanan Selesai" di WA, sistem kirim link ke halaman rating sederhana (1-5 bintang + ulasan teks). Rating tampil otomatis di storefront.
**Kenapa:** Social proof adalah konverter terbaik untuk UMKM. Tapi UMKM tidak sempat minta review secara manual.
**Milestone:** Bulan 4

### 7.7. 🔗 Catalog Sync dari Tokopedia/Shopee (Import)
**Apa:** UMKM yang sudah jualan di marketplace bisa import katalog produk mereka (nama, foto, harga) ke UMKM-Site dengan satu klik.
**Kenapa:** Menghilangkan hambatan data entry — ini alasan utama UMKM malas bikin website.
**Catatan:** Ini perlu scraping atau API marketplace (Tokopedia punya API publik terbatas). Prioritas rendah tapi differentiator besar.
**Milestone:** Bulan 6+

---

## 📊 8. Financial Strategy & Unit Economics

### 8.1. Pricing Plan

| Fitur | Free (Rp 0) | Starter (Rp 99rb/bln) | Pro (Rp 199rb/bln) |
|---|---|---|---|
| Subdomain `.saasmu.id` | ✅ | ✅ | ✅ |
| Custom Domain | ❌ | ✅ (domain .id gratis 1 tahun) | ✅ |
| Jumlah Produk | 5 | Unlimited | Unlimited |
| Foto per Produk | 1 | 5 | 5 |
| Varian Produk | ❌ | ✅ | ✅ |
| Dynamic QRIS | ❌ | ✅ | ✅ |
| WA Checkout | ✅ (manual) | ✅ (formatted) | ✅ (formatted) |
| Template Bank | 3 template basic | Semua template | Semua template |
| Watermark "Powered by SaaSmu" | ✅ (ada) | ❌ (hilang) | ❌ (hilang) |
| Order Dashboard | ❌ | ✅ | ✅ |
| Visitor Analytics | ❌ | Basic | Advanced |
| Multi-User Staff | ❌ | ❌ | 2 akun staff |
| Export Pesanan CSV | ❌ | ❌ | ✅ |
| Priority Support | ❌ | ❌ | ✅ (WA) |
| Link-in-Bio Mode | ✅ | ✅ | ✅ |
| AI Product Description | ❌ | 10x/bulan | Unlimited |

### 8.2. Kalkulasi Margin per User

```
Harga Jual Starter            : Rp  99.000 / bulan
────────────────────────────────────────────────────
Biaya Domain .id (180rb/thn)  : Rp  15.000 / bulan
Server & Database             : Rp   5.000 / bulan
Gateway & Infrastructure      : Rp   4.000 / bulan
────────────────────────────────────────────────────
Margin Bersih per Tenant      : Rp  75.000 / bulan
Margin %                      : 75.7%
```

### 8.3. Break-Even Analysis

```
Fixed Cost per Bulan (estimasi awal):
- Tim Dev (2 orang, part-time)        : Rp 6.000.000
- Tim Ops + Support (1 orang)         : Rp 2.500.000
- Server Dedicated (DB, Redis, API)   : Rp 1.500.000
- Tools & SaaS (CF, R2, Midtrans dll) : Rp   500.000
─────────────────────────────────────────────────────
Total Fixed Cost                      : Rp 10.500.000 / bulan

Break-Even Tenant (Starter @ margin Rp 75rb):
10.500.000 ÷ 75.000 = 140 tenant berbayar
```

> **Target**: 140 paying tenants untuk BEP. Dengan TAM 1M+ UMKM, ini sangat achievable di bulan 3-4.

### 8.4. Proyeksi Revenue (Konservatif)

| Bulan | Free Users | Paying Users | MRR |
|---|---|---|---|
| 1 | 50 | 5 | Rp 495.000 |
| 2 | 200 | 30 | Rp 2.970.000 |
| 3 | 500 | 100 | Rp 9.900.000 |
| 4 | 1.000 | 250 | Rp 24.750.000 |
| 6 | 3.000 | 700 | Rp 69.300.000 |
| 12 | 10.000 | 2.500 | Rp 247.500.000 |

**Asumsi:** Konversi Free → Paid 10%, Churn 5%/bulan, tidak termasuk Pro Plan.

---

## 🔒 9. Security & Data Requirements

### Row-Level Security (RLS)
Setiap query database **wajib** menyertakan kondisi `WHERE tenant_id = $current_tenant_id`. Ini ditegakkan di layer service/middleware, bukan dipercayakan ke frontend.

### Keamanan Data Kritis:
- Password: di-hash dengan **bcrypt (cost factor 12)**
- JWT: expire 7 hari, refresh token 30 hari
- QRIS String / NMID: dienkripsi at-rest (**AES-256**)
- Upload file: validasi tipe MIME + scan virus (ClamAV atau layanan cloud)
- Rate limiting: semua endpoint publik (storefront API, checkout) di-rate-limit per IP

### Kepatuhan:
- **Tidak menyimpan data kartu kredit** — semua transaksi via Midtrans (PCI-DSS compliant)
- **Data buyer minimal** — hanya nama + alamat + nomor WA, tidak disimpan kecuali buyer opt-in

---

## 🛞 10. Release Roadmap

```
Bulan 1-2: Core MVP
─────────────────
✅ Multi-tenant DB & auth system
✅ JSON Template Engine
✅ Block Editor (5 blok dasar)
✅ 12 Template Bank
✅ Katalog Produk (Free: 5 produk)
✅ WA Checkout (manual format)
✅ Link-in-Bio Mode
✅ Storefront SSR (performa mobile)

Bulan 3: Monetisasi & Killer Feature
─────────────────────────────────────
✅ Midtrans Billing (Free → Starter)
✅ Dynamic QRIS Generator (NMID)
✅ Custom Domain Binding (Cloudflare API)
✅ Unlock semua template (Starter)
✅ QR Standee Generator (PDF cetak)

Bulan 4-5: Retensi & Growth
──────────────────────────────
✅ Order Management Dashboard
✅ Visitor Analytics (basic heatmap)
✅ Social Proof / Review Collector
✅ AI Product Description (beta)
✅ SEO Auto-Tagging (meta, OG, sitemap)
✅ Pro Plan launch (multi-staff, analytics)

Bulan 6: Skala & Distribusi
──────────────────────────────
✅ Afiliasi / Reseller System (komisi 30%)
✅ Template Marketplace (kreator eksternal)
✅ Broadcast WA Promo Tool
✅ Catalog Import dari marketplace
✅ Public API (untuk integrasi pihak ketiga)
```

---

## ❗ 11. Open Questions (Perlu Keputusan Sebelum Dev)

| # | Pertanyaan | Opsi | Dampak |
|---|---|---|---|
| 1 | Metode auth utama? | Email/password vs Google SSO vs OTP WA | Menentukan auth library & flow onboarding |
| 2 | Frontend framework? | Next.js vs Nuxt vs Remix | Menentukan seluruh stack frontend |
| 3 | Editor style? | Block-based (rekomendasi) vs Drag-and-drop bebas | Menentukan 50%+ effort bulan 1-2 |
| 4 | Domain .id gratis: beli dari mana? | Niagahoster Reseller vs Rumahweb API vs Domainesia | Menentukan cost & otomasi domain |
| 5 | Storage foto produk: limit per toko? | 100MB? 500MB? | Menentukan tiering storage cost |
| 6 | WA checkout butuh nomor WA buyer? | Wajib vs opsional | UX friction vs data quality |

---

*PRD ini adalah living document — update setiap ada keputusan baru di Open Questions.*
