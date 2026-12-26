# Hasil Check Fitur — Kelola Alteco

**Tanggal:** 26 Desember 2026
**Alat:** `playwright-cli` (Chromium)
**Target:** `http://127.0.0.1:8765/todolist/index.html` (PHP built-in server, root proyek)
**Role diuji:** `admin` (`19950328`) dan `viewer` (`20251208`)
**Isolasi data:** request ke `alteco-writer.dionisiusn1.workers.dev` dan `cdn.onesignal.com` di-mock agar tes tidak menulis ke Gist produksi dan tidak terkena blokir CORS localhost.

## Ringkasan

| Item | Hasil |
|---|---|
| Fitur di dropdown nav | 18/18 tampil, 1 view aktif per klik, konten ter-render |
| Proxy sidebar (Fitur) | 18/18 membuka view + button aktif yang benar |
| Regulasi di menu/sidebar | 0 referensi (hapus total terkonfirmasi) |
| Bank Sponsor CRUD | Lolos: tambah, edit, cari, hapus, link aktif |
| Timeline Proker 2 tampilan | Lolos: toggle, kalender Jan–Des 2027, CRUD dua arah, urutan sinkron |
| Role viewer | Lolos: tidak ada tombol tambah/edit/hapus dan FAB tersembunyi |
| Tampilan mobile (375px) | Lolos: toggle sidebar terbuka |
| Console error / pageerror selama tes | **0** |

## Detail per fitur

| Fitur | View | Render | Catatan |
|---|---|---|---|
| Notulensi | `notulensiView` | OK | Modal Tambah Rapat terbuka |
| Ruangan | `ruanganView` | OK | Modal Tambah Ruangan terbuka |
| Pemberitahuan | `infoView` | OK | Modal Tambah Pemberitahuan terbuka |
| Pemasar | `broadcastView` | OK | Modal Tambah Kondisi terbuka |
| Lomba | `lombaView` | OK | Modal Tambah Lomba terbuka |
| Pers | `persView` | OK | Modal Tambah Pers terbuka |
| Proyek | `projectView` | OK | Modal Tambah Proyek terbuka |
| Spinner | `spinnerView` | OK | Konten tampil |
| Bracket | `bracketView` | OK | Konten tampil |
| Papan Tulis | `papanTulisView` | OK | Konten tampil |
| Hitung Mundur | `hitungMundurView` | OK | Konten tampil |
| Rundown | `rundownView` | OK | Konten tampil |
| Bagan | `orgView` | OK | Konten tampil |
| **Bank Sponsor** | `sponsorView` | OK | Baru; FAB `🏦 Tambah Sponsor` aktif |
| **Timeline Proker** | `cultureView` | OK | Dimulai dari fitur Sejarah; FAB `🌱 Tambah Proker` aktif |
| Kas | `kasView` | OK | Konten tampil |
| Inventaris | `assetView` | OK | Modal Tambah Aset terbuka |
| Pengaturan | `settingsView` | OK | Konten tampil |

Juga diuji: `Semua Anggota` (`allItem`), tab `Anggota` pada sidebar, dan pembukaan modal tambah pada 9 fitur yang menyediakan tombol tambah — semuanya terbuka dengan judul dan field yang benar, tanpa error.

## Bank Sponsor

- Tambah via FAB `🏦`: data tersimpan, kartu tampil dengan nama, kategori, PIC, status, email (`mailto:`), WhatsApp (`https://wa.me/`), link eksternal (`https://...`), dan catatan.
- Pencarian: `Budi` → 1 kartu; `zzz-tidak-ada` → pesan kosong `Tidak ada sponsor yang cocok.`
- Edit via tombol `✎`: status berubah `Dihubungi` → `Deal` dan langsung tampil di kartu.
- Hapus via tombol `🗑` + konfirmasi: kartu hilang, `db.sponsors` aktif kembali 0.
- Role `viewer`: 0 tombol tambah/edit/hapus, FAB tersembunyi.

## Timeline Proker

- Toggle `Timeline` / `Kalender 2027` berfungsi; dropdown bulan berisi 12 opsi Jan–Des 2027.
- Klik tanggal kosong `10 Feb 2027` membuka modal `Tambah Proker` dengan `fi-cdate = 2027-02-10`.
- Proker berentang `23 Mar 2027` – `25 Mar 2027` tampil di chip tanggal 23, 24, dan 25; tanggal 26 kosong.
- Edit dari chip kalender: mengubah tanggal selesai ke `24 Mar 2027` langsung menghapus chip dari 25 Mar.
- Validasi: tanggal selesai lebih awal dari tanggal mulai ditolak (`Tanggal selesai tidak boleh sebelum tanggal mulai.`), modal tetap terbuka.
- Sinkronisasi urutan: penambahan `Proker Mar 1` di tampilan kalender langsung muncul di antara `10 Feb 2027` dan `23 Mar 2027` pada tampilan Timeline (urutan visual terbaru di atas, sesuai gaya timeline yang ada).
- Role `viewer`: 0 tombol edit/hapus, klik sel kalender tidak menawarkan tambah proker.

## Catatan

1. **Data proker existing:** 34 proker di Gist saat ini bertanggal 2025–2026, jadi kalender 2027 awalnya kosong sampai proker bertanggal 2027 ditambahkan. Ini sesuai spesifikasi kalender tahun 2027, bukan bug.
2. **CORS / OneSignal di localhost:** tanpa route mock, `alteco-writer.dionisiusn1.workers.dev` menolak origin `http://127.0.0.1:8765` (`Access-Control-Allow-Origin: https://dionisiusnp.github.io`) dan SDK OneSignal hanya berjalan di origin produksi. Keduanya adalah batasan konfigurasi origin, bukan error kode aplikasi.
3. **Worker produksi:** `todolist/WORKER.md` sudah diperbarui untuk me-merge `sponsors` dan menghapus `regulasi`, tetapi Cloudflare Worker yang terpasang perlu di-deploy ulang dari file tersebut agar sinkronisasi `sponsors` aktif di produksi.
4. Data uji dibuat di browser lokal saja; mock Worker mencegah perubahan masuk ke Gist produksi.
