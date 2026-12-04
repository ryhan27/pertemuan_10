# Push Notification Service & Admin Dashboard

Layanan backend REST API dan panel kontrol berbasis web yang dibangun menggunakan **Python Flask**, **MySQL**, dan **Firebase Cloud Messaging (FCM) HTTP v1**. Aplikasi ini bertugas mengelola sinkronisasi akun pengguna, registrasi token perangkat mobile, pengiriman *push notification* secara *real-time*, serta pencatatan riwayat notifikasi.

* **Pengembang:** Muhamad Rayhan Ramadhansyah
* **NIM / Kelas:** 1124160086 / TI24-P SE 2
* **Program Studi:** Teknik Informatika (Software Engineering) — Institut Bina Sarana Global

---

## Fitur Utama

* **Autentikasi Terpisah Dua Client:** Mengamankan endpoint administrator menggunakan `X-API-Key` dan memvalidasi permintaan aplikasi mobile Flutter menggunakan **Firebase ID Token** (`Bearer`).
* **Manajemen Pengguna & Perangkat:** Menyimpan data profil mahasiswa/pengguna beserta *FCM Device Token* aktif ke dalam database MySQL (`kampus_notif`).
* **Pengiriman Notifikasi FCM HTTP v1:** Mengirimkan pesan notifikasi langsung ke perangkat target melalui kredensial *Service Account* Firebase.
* **Panel Web Admin Terintegrasi:** Antarmuka browser untuk memantau statistik sistem, mengelola daftar user/device, mengirim pesan notifikasi, dan meninjau riwayat pengiriman.
* **Kotak Masuk Mobile (In-App Inbox):** Menyediakan endpoint bagi aplikasi Flutter untuk mengambil riwayat notifikasi pribadi serta menandai pesan sudah dibaca.

---

## Teknologi yang Digunakan

* **Backend Framework:** Python 3, Flask (Blueprints & JSON Error Handling)
* **Database:** MySQL 8.x (`PyMySQL`)
* **Push Notification:** Firebase Admin SDK / FCM HTTP v1 API
* **Frontend Web Admin:** HTML Templates & Vanilla JavaScript (`Fetch API`)
* **Deployment Opsional:** Docker & Docker Compose

---

## Cara Instalasi

### Opsi A: Instalasi Lokal (Laragon + Python Virtual Environment)

1. **Siapkan Virtual Environment & Dependency Python**
   Buka terminal di dalam direktori `notification_api`, lalu buat lingkungan virtual dan pasang seluruh pustaka yang dibutuhkan:
   ```powershell
   python -m venv venv
   .\venv\Scripts\Activate.ps1
   pip install -r requirements.txt
   ```
   *(Jika PowerShell memblokir eksekusi script aktivasi, jalankan `Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass` terlebih dahulu).*

2. **Konfigurasi Variabel Lingkungan (`.env`)**
   Salin file template konfigurasi menjadi `.env`:
   ```powershell
   copy .env.example .env
   ```
   Buka file `.env`, lalu atur nilai **`ADMIN_API_KEY`** dengan kunci rahasia pilihan Anda (contoh: `ADMIN_API_KEY=notif-admin-2026`) serta pastikan parameter koneksi database (`DB_HOST`, `DB_USER`, `DB_PASSWORD`, `DB_NAME`) sesuai dengan pengaturan MySQL lokal.

3. **Pasang Kredensial Firebase (`service-account.json`)**
   Letakkan file `service-account.json` yang diunduh dari **Firebase Console > Project Settings > Service Accounts** ke dalam folder `notification_api/` (atau pastikan file tersebut sudah tersedia di `../notification_sender/service-account.json`).

4. **Inisialisasi Database MySQL**
   Nyalakan layanan **MySQL** melalui Laragon (**Start All**), kemudian buat tabel dan isi data awal dengan mengimpor `schema.sql` dan `seed.sql` lewat terminal atau HeidiSQL:
   ```powershell
   mysql -u root < schema.sql
   mysql -u root < seed.sql
   ```

5. **Jalankan Server Flask**
   ```powershell
   python app.py
   ```
   Terminal akan menampilkan alamat akses untuk browser lokal (`http://localhost:5000`), emulator Android (`http://10.0.2.2:5000/api`), dan alamat IP jaringan Wi-Fi untuk pengujian pada perangkat fisik.

---

### Opsi B: Instalasi Menggunakan Docker Compose

Jika menggunakan **Docker Desktop**, database MySQL 8.4 dan server Flask dapat dijalankan bersamaan tanpa perlu mengonfigurasi Laragon maupun `venv`:

1. Salin `.env.example` menjadi `.env` dan isi nilai `ADMIN_API_KEY`. Pastikan tidak ada server lokal lain yang menggunakan port `5000`.
2. Jalankan perintah berikut di dalam folder `notification_api`:
   ```powershell
   docker compose up --build
   ```
3. Layanan akan otomatis aktif dengan rincian berikut:
   * **Web Admin & API:** `http://localhost:5000` (akses dari emulator Android: `http://10.0.2.2:5000/api`).
   * **Database MySQL Container:** Berjalan pada host `127.0.0.1` port `3307` (`user: root`, password default `rahasia`). File `schema.sql` dan `seed.sql` otomatis diimpor saat container pertama kali dibuat.

**Perintah Operasional Docker:**
* Jalankan di latar belakang: `docker compose up -d --build`
* Cek log server Flask: `docker compose logs -f api`
* Hentikan container (data database tetap tersimpan): `docker compose down`
* Hentikan container sekaligus reset ulang database: `docker compose down -v`

---

## Cara Penggunaan

### 1. Mengelola & Mengirim Notifikasi dari Web Admin
1. Akses **`http://localhost:5000`** melalui browser.
2. Masukkan kunci **`ADMIN_API_KEY`** (harus sama dengan isi file `.env`) pada kolom input di pojok kanan atas halaman, lalu klik **Simpan**.
3. Gunakan navigasi halaman untuk mengoperasikan sistem:
   * **Send:** Menentukan target penerima serta mengisi judul dan isi pesan untuk mengirim *push notification* ke perangkat Flutter.
   * **Users & Devices:** Memeriksa daftar akun pengguna yang terdaftar beserta token FCM masing-masing perangkat.
   * **History:** Melihat log dan status notifikasi yang telah dikirimkan.

### 2. Menghubungkan Aplikasi Mobile Flutter
1. **Konfigurasi Base URL:**
   * Pengujian di **Emulator Android**: gunakan `http://10.0.2.2:5000/api`
   * Pengujian di **HP Android Fisik**: gunakan `http://<IP-WiFi-Laptop>:5000/api` (pastikan laptop dan HP berada dalam satu jaringan Wi-Fi).
2. **Sertakan Header Autentikasi:**
   Ambil *ID Token* dari sesi pengguna Firebase yang sedang aktif (`FirebaseAuth.instance.currentUser?.getIdToken()`), lalu kirimkan pada setiap request ke endpoint `/api/me/...`:
   ```http
   Authorization: Bearer <FIREBASE_ID_TOKEN>
   Content-Type: application/json
   ```
3. **Alur Integrasi Mobile:**
   * Panggil `POST /api/me/login` setelah proses login Firebase berhasil agar data pengguna tercatat di MySQL.
   * Panggil `POST /api/me/devices` untuk menyimpan *FCM Device Token* perangkat ke server.
   * Panggil `GET /api/me/notifications` untuk memuat daftar notifikasi masuk, serta `PATCH /api/me/notifications/<id>/read` saat pesan dibuka oleh pengguna.

### 3. Pengujian API dengan Postman
1. Buka **Postman**, pilih **Import**, lalu masukkan file `API_Postman_Collection.json`.
2. Sesuaikan variabel pada collection:
   * `base_url`: `http://localhost:5000`
   * `api_key`: nilai `ADMIN_API_KEY` dari file `.env`
   * `token`: *Firebase ID Token* milik user yang login di aplikasi Flutter
3. Uji koneksi awal dengan menjalankan request `GET /api/health`.

---

## Referensi Endpoint API

### Endpoint Umum
* `GET /api/health` — Memeriksa status operasional server Flask dan koneksi database.

### Endpoint Web Admin (Wajib Header `X-API-Key`)
* `GET /api/stats` — Menampilkan ringkasan jumlah pengguna, perangkat terdaftar, dan notifikasi terkirim.
* `GET /api/prodi` — Mengambil daftar referensi program studi.
* `GET / PUT / DELETE /api/users` & `/api/users/<id>` — Melihat, memperbarui, atau menghapus data pengguna.
* `GET / DELETE /api/devices` & `/api/devices/<id>` — Memantau atau menghapus data token perangkat terdaftar.
* `GET / POST /api/notifications` & `GET /api/notifications/<id>` — Mengirim *push notification* baru dan melihat detail riwayat pengiriman.

### Endpoint Aplikasi Flutter (Wajib Header `Authorization: Bearer <token>`)
* `POST /api/me/login` — Sinkronisasi akun pengguna Firebase ke tabel database lokal.
* `GET / PUT /api/me` — Mengambil atau memperbarui informasi profil pengguna yang sedang login.
* `POST / DELETE /api/me/devices` — Mendaftarkan atau menghapus *FCM Device Token* milik perangkat pengguna.
* `GET /api/me/notifications` — Mengambil seluruh daftar kotak masuk notifikasi pengguna.
* `PATCH /api/me/notifications/<id>/read` — Menandai satu notifikasi tertentu telah dibaca.
* `PATCH /api/me/notifications/read-all` — Menandai seluruh notifikasi pengguna telah dibaca.

---

## Organisasi Kode

```text
notification_api/
├── app.py                        # Inisialisasi aplikasi Flask, registrasi blueprint, dan handler error JSON
├── config.py                     # Pemuatan variabel konfigurasi dari file .env
├── db.py                         # Koneksi MySQL (PyMySQL) dan fungsi helper eksekusi query
├── auth.py                       # Middleware validasi X-API-Key dan verifikasi Firebase ID Token
├── fcm.py                        # Integrasi pengiriman pesan ke Google FCM HTTP v1
├── responses.py                  # Pembentuk format respons JSON standar {success, message, data}
├── routes/
│   ├── admin_api.py              # Logika REST API untuk kebutuhan panel Web Admin
│   ├── mobile_api.py             # Logika REST API untuk kebutuhan klien aplikasi Flutter
│   └── web.py                    # Routing rendering halaman HTML Web Admin
├── templates/                    # Antarmuka HTML panel admin (send, users, devices, history)
├── static/api.js                 # Skrip browser untuk komunikasi asynchronous dengan REST API
├── schema.sql                    # Skema pembuatan tabel database kampus_notif
├── seed.sql                      # Data awal untuk keperluan pengujian
├── Dockerfile                    # Definisi image Docker untuk layanan Flask
├── docker-compose.yml            # Konfigurasi multi-container (Flask API + MySQL 8.4)
└── API_Postman_Collection.json   # Koleksi skenario pengujian API di Postman
```

---

## Catatan Keamanan
File `.env` dan `service-account.json` menyimpan kredensial rahasia aplikasi serta akses kunci proyek Firebase. Keduanya telah dikecualikan melalui `.gitignore` agar tidak ikut terunggah ke repository publik.

## Bukti Pengujian
![Tampilan Aplikasi](notif.png)