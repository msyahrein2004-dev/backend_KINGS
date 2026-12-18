# agent.md — Kontrak Eksekusi Agent Backend KINGZ

Dokumen ini adalah kontrak kerja wajib bagi setiap coding agent yang mengimplementasikan backend **KINGZ Barber Shop Booking System**.

---

## 1. Project Identity

- **Nama Proyek:** KINGZ Barber Shop — Backend REST API
- **Runtime & Framework:** Node.js + Express.js
- **Database & Driver:** MySQL 8+ dengan `mysql2/promise` (**Tanpa ORM**)
- **Autentikasi:** JWT Bearer Token + `bcryptjs`
- **Domain Bahasa:** Bahasa Indonesia untuk pesan respons API/validasi pengguna; Bahasa Inggris untuk penamaan kode, tabel, kolom SQL, dan struktur file.

---

## 2. Urutan Prioritas Source of Truth (SOT)

Agent **WAJIB** membaca dan mematuhi dokumen berikut secara berurutan:
1. `sot_backend/docs/prd.md` — Batasan ruang lingkup, aktor/role, dan aturan bisnis.
2. `sot_backend/database/demoData.sql` — Skema tabel, tipe kolom, relasi, dan seed data resmi.
3. `sot_backend/docs/API_SPECH.md` — Kontrak endpoint `/api/v1/*`, format JSON envelope, dan status HTTP.
4. `sot_backend/docs/implementation_plan.md` — Arsitektur folder dan tahapan eksekusi *phase-gated*.

Jika ditemukan ketidaksesuaian antar dokumen, **berhenti segera** dan laporkan konflik kepada pemilik proyek alih-alih mengambil asumsi sepihak.

---

## 3. Aturan Wajib (Mandatory Rules)

1. **Strict Layered Architecture:**
   - `routes/` → hanya pemetaan endpoint & middleware (`authMiddleware`, `roleMiddleware`, validator).
   - `controllers/` → hanya membaca `req`, memanggil `service`, dan mengirim respons melalui `responseFormatter.js`.
   - `services/` → seluruh logika bisnis, validasi aturan domain, kalkulasi slot, dan pengelolaan transaksi SQL.
   - `repositories/` → **satu-satunya tempat** penulisan query SQL (`pool.query` / `connection.execute`).
2. **Parameterized Queries 100%:**
   - Setiap query yang menerima input dinamis **wajib** menggunakan placeholder `?` milik `mysql2/promise`.
3. **Database Transactions untuk Operasi Kritis:**
   - Operasi `createBooking` (cek overlap + insert booking + update/insert customer) dan `addReview` (insert review + hitung ulang rating barber) **wajib** menggunakan transaksi MySQL (`beginTransaction`, `FOR UPDATE`, `commit`, `rollback`).
4. **Standardized Response Envelope:**
   - Setiap respons sukses dan error **wajib** memakai format `{ success, message, data, meta }`.
5. **Pemisahan Status Booking & Pembayaran:**
   - `booking_status` dan `payment_status` adalah dua state machine terpisah. Pendapatan sah (`Lunas`) pada laporan hanya dihitung dari `payment_status = 'Lunas'`.
6. **Sinkronisasi Penuh dengan Frontend:**
   - Nama field JSON di API (`priceSnapshot`, `durationMinutes`, `paymentBank`, `paymentProofUrl`, dll.) harus sesuai 100% dengan kontrak di `API_SPECH.md` dan struktur frontend.

---

## 4. Larangan Keras (Hard Prohibitions)

1. **DILARANG menggunakan ORM atau Query Builder** (Sequelize, Prisma, TypeORM, Knex, Mongoose, dll.). Gunakan `mysql2/promise` murni.
2. **DILARANG menggunakan String Concatenation / Template Literal untuk nilai input dalam SQL** (contoh terlarang: `` `SELECT * FROM users WHERE email = '${email}'` ``).
3. **DILARANG menaruh query SQL di dalam `controllers/` atau `services/`.**
4. **DILARANG membocorkan kredensial, password hash, atau stack trace** di respons API maupun file frontend.
5. **DILARANG melompati fase (*Phase Gate*).** Setelah menyelesaikan 1 fase sesuai `implementation_plan.md`, agent **wajib berhenti**, menjalankan verifikasi fase tersebut, dan menunggu persetujuan eksplisit user sebelum memulai fase berikutnya.
6. **DILARANG menambahkan fitur di luar PRD** (seperti payment gateway otomatis, WhatsApp API berbayar, atau multi-cabang) tanpa persetujuan tertulis pemilik proyek.

---

## 5. Phase-Gate Execution Protocol

Setiap kali menyelesaikan satu fase:
1. Jalankan pengujian/verifikasi sesuai exit criteria fase tersebut (server start, endpoint health check, atau skrip uji API).
2. Laporkan daftar file yang dibuat/diubah, hasil command verifikasi secara akurat, serta batasan yang masih tersisa.
3. **Berhenti total** dan minta persetujuan user untuk melanjutkan ke fase berikutnya.

