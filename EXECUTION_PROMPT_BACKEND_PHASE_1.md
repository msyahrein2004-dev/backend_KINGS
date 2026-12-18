# EXECUTION PROMPT — BACKEND PHASE 1 (Project Foundation & Database Setup)

Gunakan prompt ini untuk memulai implementasi **Phase 1** backend **KINGZ Barber Shop** setelah seluruh dokumen SOT (`sot_backend/*`) disetujui oleh pemilik proyek.

---

## Prompt Eksekusi Siap Pakai

```text
Anda bertugas mengimplementasikan **Phase 1 — Project Foundation & Database Setup** untuk backend sistem **KINGZ Barber Shop Booking System**.

### 1. Dokumen Source of Truth (WAJIB Dibaca Terlebih Dahulu)
Sebelum menulis satu baris kode pun, baca secara berurutan:
1. `sot_backend/agent.md`
2. `sot_backend/docs/prd.md`
3. `sot_backend/docs/implementation_plan.md`
4. `sot_backend/docs/API_SPECH.md`
5. `sot_backend/database/demoData.sql`

### 2. Ruang Lingkup Phase 1 (Hanya Kerjakan Fase Ini)
Lakukan langkah-langkah berikut secara berurutan di folder `backend/` (root proyek backend):

1. **Inspect Workspace:**
   - Pastikan tidak menimpa file frontend yang sudah ada (`src/`, `docs/`, `package.json` di root frontend).
   - Cek apakah folder `backend/` sudah ada atau belum, serta pastikan MySQL 8+ tersedia di environment jika akan diuji langsung.

2. **Setup `backend/package.json` & Konfigurasi:**
   - Inisialisasi `backend/package.json` (`type: "module"` atau CommonJS secara konsisten — pilih satu dan pertahankan di seluruh backend).
   - Pasang dependensi minimal yang diperlukan untuk Phase 1 & arsitektur backend:
     - `express`
     - `mysql2`
     - `dotenv`
     - `cors`
     - `bcryptjs`
     - `jsonwebtoken`
     - (Opsional devDependency: `nodemon`)
   - **Larangan Keras:** DILARANG memasang ORM apa pun (Sequelize, Prisma, TypeORM, Knex).
   - Buat `backend/.env.example` berisi:
     `PORT=5000`, `NODE_ENV=development`, `DB_HOST=localhost`, `DB_PORT=3306`, `DB_USER=root`, `DB_PASSWORD=`, `DB_NAME=kingz_barber_db`, `JWT_SECRET=ganti_dengan_rahasia_kuat`, `JWT_EXPIRES_IN=1d`, `CORS_ORIGIN=http://localhost:5173`.

3. **Database Pool & Environment Config:**
   - Buat `backend/src/config/env.js` untuk membaca dan memvalidasi env variables.
   - Buat `backend/src/config/database.js` menggunakan `mysql2/promise` (`createPool` dengan `waitForConnections: true`, `connectionLimit: 10`, `queueLimit: 0`, `dateStrings: true`).

4. **Utilities & Global Error Middleware:**
   - Buat `backend/src/utils/appError.js` (custom `AppError` class dengan `statusCode` dan `errorCode`).
   - Buat `backend/src/utils/responseFormatter.js` dengan helper `sendSuccess(res, statusCode, message, data, meta)` dan `sendError(res, statusCode, message, errorCode, details)` sesuai envelope `{ success, message, data, meta }` di `sot_backend/docs/API_SPECH.md`.
   - Buat `backend/src/middleware/errorHandler.js` untuk menangani `notFoundHandler` (404) dan `globalErrorHandler`.

5. **Health Check Endpoint & App Bootstrap:**
   - Buat `backend/src/routes/healthRoutes.js` dan controller/check sederhana yang mengeksekusi query `SELECT 1` pada MySQL pool.
   - Buat `backend/src/routes/index.js` yang me-mount `/health` di bawah prefix `/api/v1`.
   - Buat `backend/src/app.js` (CORS, `express.json({ limit: '10mb' })` untuk mendukung base64 bukti transfer, route `/api/v1`, serta `notFoundHandler` & `globalErrorHandler`).
   - Buat `backend/src/server.js` untuk menjalankan server Express, verifikasi awal koneksi pool database, dan graceful shutdown.

6. **Database Import (Jika MySQL Lokal Aktif):**
   - Impor `sot_backend/database/demoData.sql` ke MySQL lokal (atau siapkan instruksi/skrip verifikasi jika kredensial MySQL lokal belum tersedia).

### 3. Checklist Verifikasi Phase 1
Sebelum melaporkan selesai, pastikan seluruh poin ini terverifikasi:
- [ ] Struktur folder `backend/` sesuai dengan `sot_backend/docs/implementation_plan.md`.
- [ ] Tidak ada ORM maupun string concatenation SQL.
- [ ] Aplikasi frontend eksisting tidak terganggu.
- [ ] Server Express dapat start tanpa syntax error.
- [ ] `GET /api/v1/health` mengembalikan `200 OK` dengan format `{ success: true, message: "...", data: { service, status, database, timestamp }, meta: null }`.
- [ ] Route yang tidak terdaftar (misal `GET /api/v1/tidak-ada`) mengembalikan `404` dengan format error envelope standar.

### 4. Stop Condition (WAJIB)
Setelah Phase 1 selesai dan checklist verifikasi dijalankan:
- **BERHENTI TOTAL.**
- Jangan lanjut ke Phase 2 (Authentication & Dashboard).
- Sajikan ringkasan file yang dibuat, hasil eksekusi server & `GET /api/v1/health`, serta minta persetujuan eksplisit user untuk masuk ke **Phase 2**.
```

