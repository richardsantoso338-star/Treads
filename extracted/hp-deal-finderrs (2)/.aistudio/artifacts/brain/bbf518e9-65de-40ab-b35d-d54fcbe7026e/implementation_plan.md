# MallHunt AI — Radar & Perangkum Promo Free Item Otomatis (Ringan & Efisien)

Aplikasi Android native berbasis Jetpack Compose yang menjadi asisten pencari dan peringkas info barang gratis (*free item*), barang hibah, dan promo event mall—dirancang **super ringan di HP** karena seluruh proses berat pencarian & AI berjalan di **Cloud**, tanpa layanan latar belakang pemboros baterai, dengan **anti-duplikat**, **Share langsung dari Threads**, **filter feed 7 hari**, dan **auto-hapus simpanan 14 hari**.

---

### User Review & Critical Decisions

> [!IMPORTANT] Rencana ini menjamin aplikasi **tidak memberatkan HP, RAM, maupun baterai** karena pembagian kerja yang jelas antara HP dan Server Cloud.

- **Di Mana Prosesnya Berjalan? (Ringan di HP, Pintar di Cloud)**:
  - **Pencarian & AI Berjalan di Server Cloud (Firebase AI Logic / Gemini)**: HP **tidak** menyimpan model AI besar dan CPU HP **tidak** bekerja berat. HP hanya mengirim perintah teks kecil ke server Google, server yang mencari info & merangkumnya, lalu mengirim balik ringkasan teks ringan (hanya beberapa kilobyte).
  - **Tanpa Background Service Pemboros Baterai**: Aplikasi **tidak** berjalan diam-diam terus-menerus di latar belakang saat ditutup. Semua pengecekan berjalan sekejap saat aplikasi dibuka (*on-open*).
  - **Database Lokal Mini & Otomatis Bersih**: Aplikasi hanya menyimpan teks ringkasan di SQLite/Room dengan ukuran sangat kecil karena data basi otomatis terhapus (> 7 hari di feed, ≥ 14 hari di simpanan).
  - **Kompresi Foto Otomatis**: Jika pengguna memilih *screenshot* lewat **+ Tambah**, gambar otomatis diperkecil terlebih dahulu di memori agar hemat RAM dan cepat terkirim.
- **Kebijakan Gambar & Video**:
  - Feed utama hanya menampilkan kartu ringkasan padat (tanpa memutar video atau menumpuk gambar besar), plus tombol **"Buka Sumber ↗"** ke postingan asli.
- **Logika Sync & Hitung Waktu Per Hari (WIB / `UTC+7`)**:
  - **Auto-Sync 1x per Hari Baru + Cooldown 30 Menit**: Otomatis sinkron saat pertama kali dibuka di tanggal WIB yang baru; jika dibuka ulang < 30 menit, langsung tampil instan dari *cache* HP. Pengguna tetap bisa menekan **Sync** manual kapan saja.
  - **Batas Feed ≤ 7 Hari** (`604.800 detik`) & **Auto-Hapus Simpanan 14 Hari** (`1.209.600 detik`).
- **5 Tambahan Efisiensi**: Anti-Duplikat Event Viral, *Share* langsung dari Threads, Label Tingkat Usaha Klaim (*Gratis Murni / Modal Review / Syarat Belanja*), Filter Kota Prioritas, dan Cache + Auto-Urut Stok.

---

### 1. Overview & Core Concept

- **What It Does**:
  Mencari promo mall, barang gratis, hibah voucher/tiket, dan event *grand opening* (7 hari terakhir) di server AI Cloud, lalu menampilkannya di HP sebagai daftar kartu ringkas bebas duplikat dan bebas video berat.
- **Target Audience / Persona**:
  Pemburu promo dan pengguna Threads di Indonesia yang menginginkan aplikasi ringan, cepat dibuka, hemat baterai, dan langsung memberi inti promo siap klaim.
- **Key Value**:
  Kecerdasan AI skala penuh tanpa membebani RAM, penyimpanan, atau baterai HP pengguna.

---

### 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Startup Instan (< 100ms Cek Lokal)**:
     - Saat dibuka, HP langsung menghapus baris feed > 7 hari dan simpanan ≥ 14 hari di database mini lokal, lalu mengecek tanggal WIB *Sync* terakhir.
     - Jika hari ini sudah di-*sync*, feed tampil seketika tanpa menunggu internet. Jika hari baru atau kosong, baru memanggil AI Cloud.
  2. **Tab 1 — Feed Radar (≤ 7 Hari)**:
     - Header menampilkan **Kota Prioritas**, waktu *Sync* terakhir, dan tombol **Sync** manual.
     - Filter cepat: **Semua**, **Gratis Murni**, **Review GMap / Follow**, **Gratis & Hibah**, **Promo**, **Event**, **Giveaway**, dan sakelar sembunyikan **Stok Habis**.
     - Pengelompokan otomatis: **Hari Ini**, **Kemarin**, **2–7 Hari Lalu**, dengan kartu lengkap (*Brand, Free Item, Mall & Kota, Syarat Klaim, Kuota, Status Ada/Habis, Sisa Hari, Sumber*).
  3. **Input Cepat (`+ Tambah` & *Share* dari Threads)**:
     - Menerima teks/link dari *Share* Threads atau tombol **+ Tambah** (teks atau foto *screenshot* yang otomatis dikompres sebelum dikirim ke AI Cloud).
  4. **Tab 2 — Tersimpan (Auto-Hapus 14 Hari)**:
     - Daftar simpanan dengan hitung mundur (*"Auto-hapus dalam X hari"*), pencarian cepat, dan opsi hapus manual.
- **Visual Identity & Theme**:
  - *Aesthetic Direction*: **Clean Editorial Radar** (*Off-White* `#FAF8F5` / *Obsidian Dark* `#101216`), aksen mint (`#0D9F6E`) untuk **Gratis Murni / Tersedia**, biru lembut untuk **Modal Review**, dan amber/merah untuk kuota, stok habis, dan hitung mundur.
  - *Typography*: **Plus Jakarta Sans** (judul), **Inter** (isi), dan **JetBrains Mono** (angka tanggal/kuota/hitung mundur).

---

### 3. Key Product Decisions & Trade-Offs

- **Decision 1 — Eksekusi AI 100% di Cloud + Tanpa Background Service**:
  - *Chosen Approach*: Memanfaatkan **Firebase AI Logic (`gemini-3.8-flash`)** di server Google dan menjalankan pembersihan/pengecekan *sync* hanya saat aplikasi aktif dibuka (*lazy on-open check*).
  - *Why*: Tidak ada model AI berat di penyimpanan HP dan tidak ada proses latar belakang (*background daemon*) yang menguras baterai atau membuat HP panas.
- **Decision 2 — Kompresi Gambar & Cache Ringkas di Room**:
  - *Chosen Approach*: Feed menyimpan teks JSON ringan di **Room SQLite**, dan setiap foto *screenshot* yang dipilih di **+ Tambah** diperkecil resolusinya di memori sebelum dikirim ke AI.
  - *Why*: Konsumsi RAM dan memori HP tetap sangat kecil (hitungan KB), serta bebas risiko *OutOfMemory* atau kuota payload berlebih.

---

### 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Architecture & Component Diagram**:

```
┌──────────────────────────────────────────────────────────────────────┐
│              DI HP PENGGUNA (Ringan, Tanpa Background Service)       │
│  ┌─────────────────────────────┐  ┌───────────────────────────────┐  │
│  │  UI Jetpack Compose M3      │  │  Database Mini Room (KB)      │  │
│  │  • Radar ≤ 7 Hari           │◄─┤  • Cache Feed (≤ 604.800 dtk) │  │
│  │  • Tersimpan ≤ 14 Hari      │  │  • Simpanan (Auto-Del 14 hr)  │  │
│  │  • Share Sheet & + Tambah   │  │  • LastSyncWIB & Kota (Prefs) │  │
│  └──────────────┬──────────────┘  └───────────────────────────────┘  │
│                 │ (Panggil hanya saat ganti hari / Sync / + Tambah)  │
└─────────────────┼────────────────────────────────────────────────────┘
                  │ Request Teks Ringan / Foto Terkompresi (< 1 MB)
                  ▼
┌──────────────────────────────────────────────────────────────────────┐
│              DI SERVER CLOUD GOOGLE (Firebase AI Logic)              │
│  • Firebase App Check (Keamanan tanpa API key di HP)                 │
│  • Gemini 3.8 Flash + Google Search Grounding (Cari Threads & Web)   │
│  • Rangkum Syarat Klaim, Anti-Duplikat & Label Usaha → Kirim JSON    │
└──────────────────────────────────────────────────────────────────────┘
```

- **Data Model & State**:
  - Entitas `PromoSummary`: `id` (dedup key), `namaEvent`, `freeItem`, `effortLevel`, `syaratKlaim`, `namaMall`, `kotaLokasi`, `kategori`, `ringkasan`, `tanggalMulai`, `tanggalBerakhir`, `statusStok`, `kuotaInfo`, `sourceUrls`, `tagSemantik`, `eventTimestampMillis`, `isSaved`, `savedAtMillis`, `expiresAtMillis`.
- **Interactive Component & State Mapping**:
  - **Saat App Dibuka**: Cek lokal (< 100ms) bersihkan data kedaluwarsa (`> 7 hr` feed, `≥ 14 hr` simpanan); tampilkan cache langsung jika tanggal WIB sama, atau panggil Cloud AI jika hari berganti.
  - **Saat + Tambah Foto**: Bitmap diperkecil secara aman sebelum dikirim ke `gemini-3.8-flash` via `withTimeout(60_000L)`.
