# Panduan Pemilik — Ruang Hitung

> Dokumen ini terpisah dari panduan siswa, guru, dan orang tua. Hanya untuk pengelola utama aplikasi (Andri). Jangan bagikan panduan ini kepada guru atau siswa.

Panduan ini sesuai aplikasi versi 7 (28 November 2026).

**Alamat aplikasi:** https://dfhstores-design.github.io/ruang-hitung-app/

---

## 1. Apa itu peran pemilik

Pemilik adalah pengelola utama aplikasi. Pemilik bisa melakukan **semua yang bisa dilakukan guru** (monitoring siswa, bank soal, paket, kuis langsung, rapor, audit, pengaturan) **ditambah mengelola guru**.

Hanya ada satu pemilik, dan hanya pemilik yang bisa membuka menu **Kelola guru**. Guru tidak bisa melihat menu itu.

## 2. Masuk sebagai pemilik

1. Buka alamat aplikasi di atas.
2. Pilih tab **Pemilik**.
3. Isi **Kode pemilik**, lalu ketuk **Masuk ke ruang pemilik**.

![Halaman masuk, tab Pemilik](images/pemilik-login.svg)

**Tentang kode pemilik:**

- Kode pemilik disimpan di Script Properties proyek Apps Script, bukan di dalam kode aplikasi.
- Jangan bagikan kode ini kepada siapa pun — termasuk guru. Siapa pun yang memegang kode ini bisa mengatur guru, siswa, bank soal, dan pengaturan.
- Kode pemilik **tidak tertulis di panduan ini** dan tidak boleh ditulis di dokumen mana pun.
- Kalau kode terlupa, hanya Andri yang bisa menggantinya lewat Script Properties di Apps Script (properti `CODE_OWNER`).

**Tanda kamu masuk sebagai pemilik:** di pojok kanan atas tertulis **Pemilik**, dan di dashboard ada tombol **Kelola guru** di paling kiri.

![Dashboard pemilik: tombol Kelola guru di paling kiri](images/pemilik-dashboard.svg)

## 3. Kelola guru

Ketuk **Kelola guru** di dashboard untuk membuka halaman **Daftar guru.**

Halaman ini menampilkan guru-guru tambahan beserta statusnya (**Aktif** / **Nonaktif**). Guru utama — yang memakai kode guru di Pengaturan — tidak tercantum di daftar ini; kode guru utama diatur terpisah di menu Pengaturan (lihat §5).

![Halaman daftar guru](images/pemilik-kelola-guru.svg)

### Tambah guru

1. Ketuk **Tambah guru**.
2. Isi **Nama guru** dan **Kode guru** (6–24 karakter, huruf, angka, atau tanda hubung).
3. Ketuk **Simpan guru**.
4. Berikan kode itu ke guru yang bersangkutan. Setiap guru memakai kodenya sendiri untuk masuk lewat tab Guru.

![Dialog tambah guru](images/pemilik-tambah-guru.svg)

**Yang perlu diingat:**

- Kode guru yang sudah tersimpan **tidak bisa dilihat kembali** dari halaman ini (disimpan terenkripsi). Catat kodenya saat pertama kali dibuat, atau buat kode baru bila terlupa.
- Satu guru = satu kode. Jangan memakai satu kode untuk beberapa guru.
- Guru yang ditambahkan hanya bisa mengelola siswa, bank soal, dan paket — mereka tidak bisa menambah guru lain atau membuka menu pemilik.

## 4. Semua fitur guru

Sebagai pemilik, semua menu guru terbuka untukmu dengan cara yang sama seperti di [Panduan Guru](MANUAL-GURU.md):

- **Tambah siswa / Kelola siswa** — tambah siswa (maks 40), atur nama dan PIN, nonaktifkan akun.
- **Bank soal** — kelola 309 soal aktif, aktifkan draf, generate soal (Gemini/offline), impor CSV.
- **Paket** — ubah jumlah soal, durasi, dan jadwal paket latihan/ujian.
- **Kuis Langsung** — buat ruangan, bagikan kode 6 huruf, jalankan kuis.
- **Rapor** — rapor per siswa dan rekap kelas (PDF dan Excel).
- **Soal sulit** — soal yang paling sering salah dan yang ditandai untuk dibahas.
- **Audit** — riwayat aktivitas terakhir di aplikasi.

## 5. Pengaturan

Di menu **Pengaturan** pemilik bisa melakukan semua yang bisa dilakukan guru, termasuk:

- **Mengubah kode guru utama** (kode yang dipakai guru untuk masuk lewat tab Guru). Kode 6–24 karakter.
- **Menyimpan Gemini API key** untuk generate soal cerita.
- **Membuka Google Sheet** data kelas dan melihat kapasitas kelas.

Kode pemilik sendiri **tidak** bisa diubah dari menu Pengaturan — hanya lewat Script Properties (lihat §2).

## 6. Keamanan — checklist singkat

1. Kode pemilik hanya untuk Andri. Jangan dibagikan, jangan ditulis di dokumen atau chat.
2. Kode guru utama diganti secara berkala dari Pengaturan, dan hanya dibagikan ke guru yang bersangkutan.
3. PIN siswa dan PIN orang tua hanya dibagikan ke yang berhak — PIN orang tua jangan diberikan kepada anak.
4. Kalau ada guru yang tidak lagi mengajar, nonaktifkan aksesnya dan ganti kode guru utama bila kode itu pernah ia pegang.
5. Kalau ada aktivitas mencurigakan di menu Audit, periksa siapa yang melakukannya dan kapan, lalu ganti kode yang terkait.
