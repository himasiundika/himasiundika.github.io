# Hasil Check Fitur — Kelola HIMA S1 SI (Produksi)

**Tanggal:** 26 Desember 2026
**Alat:** `playwright-cli` (Chromium)
**Target produksi:** `https://himasiundika.github.io/todolist/index.html`
**Worker:** `https://himasiundika-writer.brainstorminghima.workers.dev`
**Gist:** `14057bdbbf4178c7098b753f4076b18a` (`alteco-data.json`)
**Role diuji:** `admin` (`653889`), tanpa mock — POST langsung ke Worker + Gist asli.

## Ringkasan

| Item | Hasil |
|---|---|
| 22 fitur di dropdown nav | 22/22 tampil, 1 view aktif per klik |
| Regulasi di menu/sidebar | 0 referensi |
| Bank Sponsor: create → edit → reload → delete | **Lolos**, tersimpan ke Gist via Worker |
| Timeline Proker: create kalender → reload → delete | **Lolos**, tanggal mulai/selesai tersimpan |
| Pemberitahuan: create → reload | **Lolos** |
| Notulensi (topik rapat): create → reload | **Lolos** |
| Pemasaran (fitur overview remote): create → reload | **Lolos** |
| Data uji dibersihkan | Lolos, 0 record aktif tersisa |
| Console error | 0 saat idle; `Access-Control-Allow-Credentials` muncul saat `sendBeacon` unload sebelum Worker di-deploy ulang |

## Detail uji simpan (create/edit/persist) di produksi

Setiap langkah diikuti reload halaman dan pembacaan ulang data dari Gist:

- **Bank Sponsor:** `TEST_LIVE_SPONSOR_A` dibuat lewat FAB `🏦` (kategori `Bank`, email `live@example.com`), diedit statusnya ke `Deal`, reload → status & field tetap ada; dihapus → reload → tidak tampil.
- **Timeline Proker:** `TEST_LIVE_PROKER_FEB` (`2027-02-10`) dan `TEST_LIVE_PROKER_MAR` (`2027-03-23` – `2027-03-25`) dibuat lewat `Kalender 2027`, reload → kedua tanggal dan rentang tetap ada; dihapus → reload → tidak tampil.
- **Pemberitahuan:** `TEST_LIVE_PEMBERITAHUAN` tersimpan setelah reload.
- **Notulensi:** `TEST_LIVE_TOPIK_RAPAT` tersimpan setelah reload.
- **Pemasaran:** `TEST_LIVE_PEMASARAN` (harga `100000`) tersimpan setelah reload.

Seluruh record uji diberi penanda `TEST_LIVE_` lalu di-soft-delete setelah verifikasi; sisa aktif = 0. Tombstone soft-delete tetap ada di Gist sesuai desain aplikasi.

## Bug produksi yang ditemukan dan diperbaiki

1. **FAB tertutup tombol lonceng OneSignal.** Di produksi `notifyButton: { enable: true }` menempatkan lonceng di kanan bawah tepat di atas FAB (`right:24px`), sehingga klik FAB untuk tambah Sponsor/Proker diblokir. Diperbaiki di `todolist/index.html`: `.fab-culture` digeser ke `right:88px`. Sudah ter-push (`69ef1db`), ter-deploy di GitHub Pages, dan diverifikasi klik FAB berhasil membuka modal `Tambah Sponsor`.
2. **`sendBeacon` gagal CORS saat reload.** `navigator.sendBeacon` memakai `credentials: 'include'`, sementara Worker belum mengirim `Access-Control-Allow-Credentials: true`. Tidak menggagalkan simpan (fetch biasa tetap `200`), tapi memunculkan error console. `todolist/WORKER.md` sudah ditambahi header tersebut (`4254b84`); **Worker perlu di-deploy ulang sekali lagi** dari `todolist/WORKER.md` agar error ini hilang.

## Perubahan PIC jadi dropdown anggota

Semua field PIC / penanggung jawab kini wajib dipilih dari anggota terdaftar di tools manajemen (`db.members`), bukan input teks bebas:
- Bank Sponsor: `fi-sp-pic`
- Ruangan (peminjaman): `fi-ru-pic`
- Papan Tulis (rundown bentuk): `spnl-rd-pic`
- Rundown Acara: inline `[data-field="pic"]` dan baris tambah `.rr-pic`
- Lomba peserta (`fi-peserta-pic`) dan 5 fitur overview (`FP.memberOpts`) sudah memakai dropdown anggota sebelumnya.

Helper `memberPicOptions()` menghasilkan opsi `- Pilih Anggota -` + nama anggota aktif terurut; nilai PIC lama yang tidak ada di daftar anggota tetap ditampilkan satu opsi agar data lama tidak hilang saat diedit, tapi pilihan baru hanya dari anggota terdaftar. Nilai disimpan sebagai nama anggota, konsisten dengan data yang sudah ada.

Diuji di produksi dengan 2 anggota uji: keempat dropdown ber-tag `SELECT` dan berisi tepat anggota terdaftar; pilihan tersimpan ke Gist setelah reload untuk Bank Sponsor, Ruangan, dan Rundown Acara; 0 console error; semua data uji dibersihkan. Catatan: Gist produksi saat ini belum punya anggota aktif, jadi dropdown hanya berisi placeholder sampai anggota didaftarkan lewat menu Anggota.

## Catatan

- **Deep merge 5 fitur overview sudah diperbaiki:** `WORKER.md` dan `mergeDbOnLoad` di `todolist/index.html` kini me-merge `timelineProker`, `kpi`, `mediaCenter`, `aspirasi`, `pemasaran` berdasarkan `id` + `updatedAt`, termasuk sub-array (`tahapan`, `indikator`, `pendampingan`, `items`, `tindakLanjut`, `varian`). Edit bersamaan tidak lagi saling menimpa. Sudah diuji dengan 4 skenario konflik (PASS semua); **Worker perlu di-deploy ulang dari `WORKER.md` terbaru** agar perbaikan ini aktif di produksi.
- `db.regulasi` lama sengaja tetap dijaga di Gist agar tidak hilang; UI Regulasi tidak tampil.
- Favicon `404` di root domain bersifat kosmetik, tidak memengaruhi fitur.
