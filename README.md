# Tracking Proker PPG — Frontend GitHub Pages + Backend Apps Script

Versi split dari Sistem Tracking Proker PPG Jambi Kota 1, seperti web
ta'aruf bahagia:

- **Backend** tetap di Google Apps Script (`Kode-api.gs`), terikat ke
  spreadsheet Tracking_ProkerPPG. Semua keamanan versi perbaikan tetap
  berlaku: token sesi 6 jam wajib untuk fungsi yang butuh login, hash
  password bersalt, upload LPJ/foto privat dan tervalidasi.
- **Frontend** adalah `index.html` statis di GitHub Pages. Ia memanggil
  backend lewat `fetch` POST JSON `{action, args}` ke URL Web App.

## Isi folder ini

| File | Tempatnya |
|---|---|
| `Kode-api.gs` | Ditempel ke editor Apps Script (menggantikan Code.gs) |
| `index.html` | Diunggah ke repo GitHub publik |
| `README.md` | Panduan ini |

> **PENTING:** `Kode-api.gs` **JANGAN** diunggah ke repo GitHub publik.
> Repo publik hanya berisi `index.html` (dan README ini bila mau).
> Frontend aman di repo publik karena tidak ada password/token di dalamnya;
> yang menjaga data adalah token sesi di backend.

## Langkah pasang

### 1. Backend di Apps Script

1. Buka project Apps Script TRACKING_PROKER.
2. File `Code.gs`: Ctrl+A, tempel seluruh isi `Kode-api.gs`, Ctrl+S.
   (File `Index.html` lama di Apps Script boleh dibiarkan; halaman lama
   tetap jalan lewat `doGet`.)
3. **Deploy → Deployment baru** (atau Kelola deployment → edit → Versi
   baru). Jenis: **Aplikasi web**. Jalankan sebagai: **Saya**.
   Siapa yang memiliki akses: **Siapa saja** (Anyone) — perlu agar
   frontend GitHub bisa memanggil API; data tetap terkunci token sesi.
4. Salin URL Web App yang berakhiran `/exec`.

### 2. Frontend di GitHub

1. Buat repo GitHub **publik** baru, misalnya `tracking-proker`.
2. Unggah `index.html` ke repo itu.
3. Buka `index.html` di repo, cari baris
   `var API_URL = 'GANTI_DENGAN_URL_WEB_APP_APPS_SCRIPT';`
   dan ganti dengan URL `/exec` dari langkah 1. Simpan/commit.
4. Di repo: **Settings → Pages → Deploy from a branch → main → /(root)
   → Save**. Tunggu ±1 menit, situs live di
   `https://<username>.github.io/tracking-proker/`.

### 3. Urutan tes

1. Buka situs GitHub Pages — halaman login tampil.
2. **Login** akun admin/PJ — masuk dashboard.
3. **Dashboard** — data proker, statistik, grafik tampil.
4. **CRUD proker** — tambah, edit, hapus satu data uji.
5. **Upload LPJ (PDF) dan foto profil** — tersimpan, bisa dibuka lagi
   dari aplikasi, dan file-nya tidak terbuka untuk publik.
6. **Struktur pengurus** — tampil dan bisa disimpan admin.
7. Logout, lalu login lagi — sesi baru terbit normal.

## Catatan

- Setiap mengubah `Kode-api.gs`, deploy **versi baru** di Apps Script;
  URL `/exec` tetap sama selama deployment-nya sama.
- Setiap mengubah `index.html`, commit ke GitHub; Pages memperbarui
  otomatis (±1 menit). Muat ulang dengan Ctrl+Shift+R bila tampilan lama.
- API hanya menerima 26 fungsi yang benar-benar dipanggil frontend
  (login, registrasi, data proker, struktur, akun, data diri, LPJ,
  lupa kata sandi, pengingat per bidang, jadwal pengingat email).
  Fungsi internal tidak bisa dipanggil dari luar.
- Pengguna lama harus login ulang sekali setelah backend baru terpasang.

## Tambahan: view password, lupa kata sandi, pengingat per bidang

- Ikon mata di semua field password untuk tampil/sembunyi.
- **Lupa kata sandi** di halaman login: kode 6 digit dikirim ke email terdaftar (MailApp), berlaku 15 menit, sekali pakai. Saat pertama kali backend baru dipakai, Apps Script mungkin meminta izin tambahan mengirim email — setujui izin tersebut.
- **Pengingat semua nomor per bidang** (admin, tab Kalender): daftar penerima disusun dari akun aktif per bidang, nomor sama hanya sekali. WhatsApp dibuka satu per satu lewat wa.me dengan pesan terisi — WhatsApp **tidak** terkirim otomatis tanpa API WhatsApp Business. Tombol "Salin Daftar Penerima" untuk menyalin daftar.
- **SMS otomatis** hanya aktif bila gateway SMS dikonfigurasi di **Pengaturan proyek > Properti skrip (Script Properties)**:
  - `SMS_GATEWAY_URL` — URL API gateway (https), menerima POST JSON `{ "to": "628...", "message": "...", "sender": "..." }`
  - `SMS_GATEWAY_TOKEN` — token gateway (dikirim sebagai header `Authorization: Bearer ...`, tidak pernah tampil di frontend)
  - `SMS_GATEWAY_SENDER` — opsional, nama pengirim
  Bila belum diisi, tombol SMS nonaktif dan tidak ada SMS yang dikirim.

## Tambahan: pengingat email terjadwal otomatis (gratis)

Admin mengatur jadwal di tab **Kalender & Pengingat** → panel
**Pengingat Email Terjadwal Otomatis**: pilih bidang (atau Semua Bidang),
kegiatan opsional, tanggal + jam kirim, catatan tambahan opsional, lalu
**Jadwalkan Email**. Jadwal tersimpan di sheet `Pengingat_Terjadwal`
(dibuat otomatis) dan tampil dengan status Menunggu/Terkirim/Gagal/
Dibatalkan. Jadwal Menunggu bisa **dibatalkan**; tombol **Kirim Sekarang**
untuk tes/kirim manual. Isi email terisi otomatis (nama penerima,
kegiatan, waktu, tempat, sasaran, status, atau daftar kegiatan belum
terlaksana bidangnya) dan terkirim ke email semua akun aktif bidang
terpilih — akun Pending dilewati, email sama hanya sekali. Gratis memakai
kuota email harian Google; sisa kuota tampil di panel.

### Langkah wajib sekali: pasang pemicu

Agar email terkirim sendiri pada waktunya, pemilik project menjalankan
fungsi pemicu **sekali** di editor Apps Script:

1. Tempel `Kode-api.gs` terbaru, simpan, lalu **Deploy → Kelola deployment
   → Versi baru → Deploy** seperti biasa.
2. Di editor Apps Script, pilih fungsi **`pasangPemicuPengingat`** pada
   dropdown fungsi di toolbar, klik **Jalankan**.
3. Setujui izin yang diminta Google (mengirim email, pemicu waktu,
   spreadsheet) bila muncul.
4. Buka aplikasi sebagai admin, tab Kalender & Pengingat: peringatan
   "Pemicu belum terpasang" harus hilang dan sisa kuota email tampil.

Pemicu memeriksa jadwal **tiap 15 menit**, jadi email terkirim pada
pemeriksaan pertama setelah jam yang diatur (bisa terlambat sampai
±15 menit). Menjalankan `pasangPemicuPengingat` ulang aman: pemicu lama
diganti, tidak dobel. Tanpa langkah ini jadwal hanya tersimpan dan tidak
terkirim otomatis — panel menampilkan peringatan tersebut.
