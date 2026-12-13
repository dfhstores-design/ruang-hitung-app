# Panduan Guru — Ruang Hitung

Monitoring satu kelas: siswa, bank soal, paket latihan/ujian, kuis langsung, dan rapor. Panduan ini sesuai aplikasi versi 7 (28 November 2026).

**Alamat aplikasi:** https://dfhstores-design.github.io/ruang-hitung-app/

---

## 1. Masuk

1. Buka alamat aplikasi di atas.
2. Pilih tab **Guru**.
3. Isi **Kode guru**, lalu ketuk **Masuk ke ruang guru**.

Kode guru awal diberikan oleh pemilik kelas. Segera ganti di menu Pengaturan (lihat §10), dan jangan bagikan kepada siswa — kode ini membuka seluruh data siswa, bank soal, dan pengaturan.

![Halaman masuk, tab Guru](images/guru-login.svg)

## 2. Dashboard guru

Judulnya **Satu kelas, satu ruang monitoring.** Di atas ada empat angka:

- **Siswa aktif** — jumlah siswa yang akunnya aktif.
- **Sesi selesai** — jumlah sesi latihan/ujian yang sudah dikumpulkan.
- **Menunggu review** — biasanya 0, karena pembahasan terbuka otomatis setelah siswa mengumpulkan (lihat §8).
- **Soal di bank** — jumlah soal aktif di bank soal.

Di bawahnya ada daftar siswa (dengan kolom cari nama), lengkap dengan jumlah sesi, skor terakhir, dan status. Ketuk **Lihat** pada satu siswa untuk membuka jawaban dan riwayatnya.

Tombol-tombol di dashboard: **Tambah siswa**, **Kelola siswa**, **Bank soal**, **Paket**, **Kuis Langsung**, **Rapor**, **Soal sulit**, **Audit**, **Bagikan aplikasi**, **Pengaturan**.

![Dashboard guru](images/guru-dashboard.svg)

## 3. Tambah dan kelola siswa

### Tambah siswa

1. Ketuk **Tambah siswa** di dashboard atau di halaman Kelola siswa.
2. Isi **Nama siswa**, **PIN siswa**, dan **PIN orang tua** (masing-masing 4–8 angka).
3. Ketuk **Simpan siswa**.
4. Berikan PIN siswa ke anaknya dan PIN orang tua ke orang tuanya.

Kapasitas kelas maksimal **40 siswa**.

![Dialog tambah siswa](images/guru-tambah-siswa.svg)

### Kelola siswa

Di halaman **Kelola siswa** kamu bisa:

- Mengubah nama dan PIN siswa (ketuk siswa, lalu **Atur siswa**). Kosongkan PIN kalau tidak ingin mengubahnya.
- Menonaktifkan akun siswa (siswa nonaktif tidak bisa masuk).
- Melihat daftar seluruh siswa beserta statusnya.

![Halaman kelola siswa](images/guru-kelola-siswa.svg)

## 4. Bank soal

Halaman **Bank soal** menampilkan seluruh soal (309 soal aktif) dengan filter:

- **Semua soal** — seluruh bank soal.
- **Soal cerita** — soal cerita (logika).
- **Draf (belum aktif)** — soal yang belum bisa dipakai siswa.

![Halaman bank soal](images/guru-bank-soal.svg)

### Soal draf

Soal yang baru dibuat (generate atau impor) masuk sebagai **draf** dan belum terlihat oleh siswa. Buka draf itu lalu ketuk **Aktifkan**. Soal juga bisa dinonaktifkan lagi atau diedit dari daftar.

### Generate soal otomatis

1. Ketuk **Generate** di halaman Bank soal.
2. Pilih cara membuat:
   - **Gemini (soal cerita)** — butuh Gemini API key yang disimpan di Pengaturan (§10).
   - **Offline (hitung cepat, tanpa API key)** — soal hitung cepat tanpa API key.
3. Soal yang dihasilkan masuk sebagai **draf**. Periksa dulu isinya, lalu **Aktifkan** yang sudah benar.

### Impor CSV

1. Ketuk **Impor CSV**, lalu unduh template-nya.
2. Isi template dan impor kembali. Soal yang masuk berstatus draf — aktifkan setelah diperiksa.

## 5. Paket latihan dan ujian

Halaman **Paket** menampilkan semua paket beserta jumlah soal, durasi, dan status aktifnya:

| Paket | Isi |
|---|---|
| Latihan Campuran | 20 soal, tanpa batas waktu |
| Latihan per topik (6 topik) | 10 soal per topik, tanpa batas waktu |
| Simulasi Ujian Akhir | 60 soal, 90 menit |
| Ujian Kilat | 20 soal, 30 menit |
| Kuis Langsung | 10 soal, 20 detik per soal |
| Latihan Singkat | 5 soal, tanpa batas waktu |

Ketuk **Edit** pada satu paket untuk mengubah jumlah soal, durasi, jadwal, atau menonaktifkannya. Ketuk **Tambah paket** untuk membuat paket baru.

![Halaman paket, bagian atas](images/guru-paket.svg)

![Halaman paket, bagian bawah: ujian dan kuis](images/guru-paket-bawah.svg)

## 6. Kuis Langsung

1. Ketuk **Kuis Langsung** di dashboard. Ruangan langsung dibuat dan kode kuis (6 huruf) tampil di layar.
2. Bagikan kode itu ke siswa. Siswa bergabung dari beranda mereka dengan memasukkan kode.
3. Setelah ada peserta, ketuk **Mulai kuis**. Setiap soal diberi waktu 20 detik.
4. Saat waktu habis atau semua sudah menjawab, ketuk **Tampilkan jawaban** untuk membuka pembahasan, lalu **Soal berikutnya**.
5. Papan peringkat (leaderboard) tampil selama kuis berjalan. Akhiri dengan **Akhiri kuis**, atau **Batal** kalau kuis dibatalkan sebelum mulai.

![Lobby kuis langsung dengan kode kuis](images/guru-kuis-lobby.svg)

## 7. Rapor

Halaman **Rapor** punya dua laporan, masing-masing tersedia dalam PDF dan Excel:

- **Rapor per siswa** — pilih siswa, lalu ketuk **Buat rapor siswa**. Isinya skor, riwayat, ketepatan per topik, dan soal yang ditandai.
- **Rekap kelas** — ketuk **Buat rekap kelas**. Isinya seluruh siswa, jumlah sesi, rata-rata skor, dan sesi terbaru.

Tautan laporan hanya untuk guru, bukan untuk siswa.

![Halaman rapor](images/guru-rapor.svg)

## 8. Pembahasan

Pembahasan **terbuka otomatis** begitu siswa mengumpulkan sesi — untuk latihan maupun ujian. Siswa langsung bisa membaca kunci jawaban dan langkah penyelesaian tanpa menunggu dibuka.

Kalau ada ujian yang pembahasannya ingin ditutup lagi (misalnya untuk dibahas bersama di kelas), buka daftar sesi siswa itu dan gunakan tombol **Tutup pembahasan**. Tombol **Buka pembahasan** membukanya kembali.

## 9. Soal sulit dan Audit

- **Soal sulit** — soal yang paling sering dijawab salah dan soal yang ditandai siswa/orang tua untuk dibahas. Cocok sebagai bahan diskusi di kelas.

![Halaman soal sulit](images/guru-soal-sulit.svg)

- **Audit** — riwayat aktivitas terakhir: siapa melakukan apa dan kapan (misalnya tambah siswa, ubah soal, atau buat rapor).

![Halaman audit](images/guru-audit.svg)

## 10. Pengaturan

Halaman **Pengaturan** berisi:

- **Kode guru** — ganti kode guru di sini. Kode 6–24 karakter, huruf, angka, atau tanda hubung. Ganti secara berkala dan jangan bagikan kepada siswa.
- **Generator soal (Gemini)** — simpan Gemini API key dari aistudio.google.com untuk generate soal cerita. Statusnya terlihat di bawah kolom ("Kunci sudah tersimpan." / "Belum ada kunci tersimpan.").
- **Data kelas** — buka Google Sheet tempat semua jawaban, skor, dan bank soal tersimpan. Sheet ini hanya untuk data internal, bukan untuk dibagikan ke siswa. Di sini juga terlihat kapasitas kelas (misalnya "2 dari 40 siswa") dan **Panduan pasang** aplikasi.
- **Dukung Ruang Hitung** — kartu dukungan sukarela lewat Sociabuzz.

![Halaman pengaturan, bagian atas](images/guru-pengaturan.svg)

![Halaman pengaturan, bagian bawah: data kelas dan dukungan](images/guru-pengaturan-2.svg)

## 11. Bagikan aplikasi

Ketuk **Bagikan aplikasi** di dashboard untuk menyalin tautan aplikasi, lalu kirim ke siswa dan orang tua lewat WhatsApp atau media lain.
