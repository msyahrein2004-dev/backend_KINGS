# KINGZ Barber Shop — Backend REST API

Backend REST API untuk **KINGZ Barber Shop Booking System** menggunakan Node.js, Express.js, dan MySQL 8+ (`mysql2/promise` tanpa ORM).

## Struktur Proyek (Phase 1)

```text
backend/
├── scripts/
│   └── importDatabase.js
├── src/
│   ├── config/
│   │   ├── database.js
│   │   └── env.js
│   ├── controllers/
│   │   └── healthController.js
│   ├── middleware/
│   │   └── errorHandler.js
│   ├── routes/
│   │   ├── healthRoutes.js
│   │   └── index.js
│   ├── utils/
│   │   ├── appError.js
│   │   └── responseFormatter.js
│   ├── app.js
│   └── server.js
├── .env.example
├── .gitignore
├── package.json
└── README.md
```

## Setup Lokal

1. Salin `.env.example` menjadi `.env` dan sesuaikan kredensial MySQL serta `JWT_SECRET`:
   ```bash
   cp .env.example .env
   ```
2. Pasang dependensi:
   ```bash
   npm install
   ```
3. Impor skema & data demo dari `../sot_backend/database/demoData.sql`:
   ```bash
   npm run db:import
   ```
4. Jalankan server:
   ```bash
   npm run dev
   ```

## Verifikasi Phase 1

- `GET /api/v1/health` → `200 OK`
- Route tidak terdaftar (mis. `GET /api/v1/tidak-ada`) → `404 Not Found`

## Integrasi Frontend dan Endpoint Laporan

Gunakan base URL `/api/v1`, kirim dan terima JSON, serta sertakan `Authorization: Bearer <token>` pada route terlindungi. Respons sukses maupun error memakai envelope `{ success, message, data, meta }`. UI sebaiknya membaca `success` dan status HTTP; jangan menganggap respons error sebagai data kosong.

### Laporan keuangan

`GET /reports/financial?startDate=2026-10-01&endDate=2026-10-31` tersedia untuk role `admin` dan `owner`. Kedua tanggal opsional dan inklusif. Jika diberikan, gunakan tanggal kalender `YYYY-MM-DD`; format salah atau `startDate` sesudah `endDate` mendapat `400`. `data.summary.totalOmset` hanya menjumlahkan `priceSnapshot` dengan `paymentStatus` `Lunas`; `paidTransactionsCount` menghitung transaksi lunas. `completedServicesCount` menghitung layanan dengan booking berstatus `Selesai` di rentang itu. Daftar `data.bookings` membawa snapshot booking periode tersebut.

### Dashboard owner

`GET /reports/owner-dashboard?period=Semua` hanya tersedia untuk role `owner`. Nilai `period` yang didukung: `Semua`, `Hari Ini`, `7 Hari Terakhir`, `Bulan Ini`. Respons menyediakan KPI, `paymentDistribution` untuk Tunai dan Transfer Bank (hanya pembayaran `Lunas`), `barberMetrics` dengan kontribusi dari pembayaran `Lunas`, serta hingga 20 event status terbaru dalam `auditLog`. Event membedakan `booking_status` dan `payment_status` serta menyertakan `oldStatus`, `newStatus`, dan identitas pelaku jika tersedia. Filter periode menggunakan waktu perubahan status.

Untuk database yang sudah dibuat sebelum tabel audit ditambahkan, jalankan migrasi `CREATE TABLE booking_audit_events` dari bagian migrasi di `../sot_backend/database/demoData.sql` di phpMyAdmin sebelum deploy kode baru. Database baru mendapat tabel tersebut saat seluruh `demoData.sql` dijalankan.

### Verifikasi integrasi laporan

Jalankan server dengan skema `demoData.sql` terpasang, lalu set kredensial akun admin dan owner demo lewat environment (jangan commit nilainya):

```powershell
$env:ADMIN_USERNAME = '...'
$env:ADMIN_PASSWORD = '...'
$env:OWNER_IDENTIFIER = '...'
$env:OWNER_PASSWORD = '...'
npm run verify:integration
```

Script memeriksa health, kontrak dashboard admin, laporan finansial, validasi rentang tanggal, dashboard owner, dan status autentikasi/RBAC. Pemeriksaan SQL dilakukan dengan meninjau seluruh query di `src/repositories`: nilai dinamis harus menjadi argumen parameter `?`; interpolasi nama kolom yang berasal dari konstanta internal tetap diperbolehkan. Verifikasi integrasi menyeluruh untuk endpoint yang mengubah data memerlukan skenario fixture dan pembersihan database khusus; script ini tidak membuat atau mengubah data.

