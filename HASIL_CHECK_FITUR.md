# Hasil Check Fitur — Kelola HIMA S1 SI

**Tanggal:** 26 Desember 2026
**Alat:** `playwright-cli` (Chromium)
**Target:** `http://127.0.0.1:8765/todolist/index.html` (PHP built-in server, root proyek)
**Role diuji:** `admin` (`653889`) dan `viewer` (`352415`)
**Konfigurasi aktif (dari remote `f72d85d`):**
- `GIST_ID`: `14057bdbbf4178c7098b753f4076b18a`
- `WORKER_URL`: `https://himasiundika-writer.brainstorminghima.workers.dev`
- `ONESIGNAL_APP_ID`: `f2ea6611-206f-40ec-ae05-acc48e5a0809`
- Tombol notifikasi OneSignal: aktif

**Isolasi data:** request ke Worker dan `cdn.onesignal.com` di-mock agar tes tidak menulis ke Gist produksi dan tidak terkena blokir CORS localhost.

## Ringkasan

| Item | Hasil |
|---|---|
| Fitur di dropdown nav | 22/22 tampil, 1 view aktif per klik, konten ter-render |
| Proxy sidebar (Fitur) | 18/18 membuka view + button aktif yang benar |
| Regulasi di menu/sidebar | 0 referensi (hapus total terkonfirmasi) |
| Bank Sponsor CRUD | Lolos: tambah, edit, cari, hapus, link aktif |
| Timeline Proker 2 tampilan | Lolos: toggle, kalender Jan–Des 2027, CRUD dua arah, urutan sinkron, berfungsi saat data kosong |
| Role viewer | Lolos: tidak ada tombol tambah/edit/hapus dan FAB tersembunyi |
| Tampilan mobile (375px) | Lolos: toggle sidebar terbuka |
| Console error / pageerror selama tes | **0** |

## Daftar fitur

Fitur inti: Notulensi, Ruangan, Pemberitahuan, Pemasar, Lomba, Pers, Proyek, Spinner, Bracket, Papan Tulis, Hitung Mundur, Rundown, Bagan, **Bank Sponsor**, **Timeline Proker**, Kas, Inventaris, Pengaturan.

Fitur overview dari remote `f72d85d` (tetap aktif): **KPI, Media Center, Aspirasi, Pemasaran**.

Juga diuji: `Semua Anggota` (`allItem`), tab `Anggota` pada sidebar, dan pembukaan modal tambah pada fitur yang menyediakan tombol tambah — semuanya terbuka dengan benar tanpa error.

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
- Sinkronisasi urutan: penambahan `Proker Mar 1` di tampilan kalender langsung muncul di antara `10 Feb 2027` dan `23 Mar 2027` pada tampilan Timeline.
- Role `viewer`: 0 tombol edit/hapus, klik sel kalender tidak menawarkan tambah proker.
- **Perbaikan saat verifikasi:** saat `db.cultures` kosong, toggle `Kalender 2027` sebelumnya tidak merender kalender karena pengecekan data kosong dilakukan sebelum cabang tampilan; sudah diperbaiki agar kalender tetap tampil dan bisa dipakai menambah proker.

## Catatan integrasi rebase

1. Commit lokal `d6aa555` di-rebase ke `f72d85d` menghasilkan `b10b578` (+ perbaikan kalender kosong). Konfigurasi kredensial remote dipertahankan utuh; tidak perlu setting manual ulang.
2. Blok **"Fitur Plan"** dari remote yang memuat Regulasi (7 tab) dan Timeline Proker versi terstruktur (`db.timelineProker`) **dinonaktifkan UI-nya** sesuai keputusan: satu Timeline Proker 2 tampilan dari data Sejarah (`db.cultures`), Regulasi tidak tampil. Data `db.regulasi` dan `db.timelineProker` di Gist sengaja tetap dijaga saat load/merge agar tidak hilang.
3. Gist baru `14057bdb...` belum berisi proker 2025–2026 seperti Gist lama, jadi kalender 2027 awalnya kosong sampai proker 2027 ditambahkan.
4. **CORS / OneSignal di localhost:** tanpa route mock, Worker menolak origin `http://127.0.0.1:8765` (`Access-Control-Allow-Origin: https://dionisiusnp.github.io`) dan SDK OneSignal hanya berjalan di origin produksi. Ini batasan konfigurasi origin, bukan error kode aplikasi.
5. **Worker produksi:** `todolist/WORKER.md` sudah dimutakhirkan untuk me-merge `sponsors` dan menghapus `regulasi` dari merge aktif; Worker di `himasiundika-writer.brainstorminghima.workers.dev` perlu di-deploy ulang dari file tersebut agar sinkronisasi Bank Sponsor aktif di produksi.
