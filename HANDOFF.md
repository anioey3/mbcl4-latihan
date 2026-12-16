# HANDOFF — Hitung HPP per Porsi

Dokumen serah-terima untuk melanjutkan pengerjaan di **Claude Code**. Baca dokumen ini dulu, lalu `BRIEF.md`.

_Terakhir diperbarui: 16 Desember 2026_

---

## 1. Ringkasan singkat

| | |
|---|---|
| **Apa** | Web app satu halaman untuk penjual warung: menghitung HPP (modal) per porsi, harga jual dari margin, laba per porsi, dan proyeksi 30 porsi. |
| **Untuk siapa** | Penjual warung makan, dipakai di HP dengan satu tangan. |
| **Repo** | https://github.com/anioey3/mbcl4-latihan |
| **Sumber kebenaran** | `BRIEF.md` (teks brief asli pemilik + Checklist Tugas #1–#6) |
| **Teknis** | Satu file `index.html`, HTML/CSS/JS murni, tanpa framework, tanpa library, tanpa langkah build. |
| **Hosting** | Vercel (akun Hobby, `anioey3-1890`). Project belum dibuat, lihat bagian 7. |

---

## 2. Status repo saat ini

### Pull request

| PR | Judul | Branch → tujuan | Status | Tindakan |
|---|---|---|---|---|
| #1 | tugas #4 | `tugas-4` → `main` | Ditutup | Tidak dipakai (dibuat dari checklist lama) |
| #2 | tambah BRIEF.md | `tambah-brief` → `main` | **Terbuka** | **Merge pertama** |
| #3 | tugas #4 | `tugas-4-error` → `tambah-brief` | **Terbuka** | Merge setelah #2 |
| #4 | tugas #1, #2, #3, #5, #6 + HANDOFF.md | `tugas-sisa` → `tugas-4-error` | **Terbuka** | Merge setelah #3 |

### Branch

| Branch | Isi | Catatan |
|---|---|---|
| `main` | `BRIEF.md` **versi lama** (10 tugas) | Akan diganti saat PR #2 di-merge |
| `tambah-brief` | `BRIEF.md` **versi baru** (6 tugas) | Basis kerja yang benar |
| `tugas-4-error` | + `index.html` (tugas #4) | Ditumpuk di atas `tambah-brief` |
| `tugas-sisa` | + tugas #1, #2, #3, #5, #6 + `HANDOFF.md` | Ditumpuk di atas `tugas-4-error` |
| `tugas-4` | Tab Menu dari checklist lama | **Usang, boleh dihapus** |

### Urutan merge yang benar

1. Merge **PR #2** ke `main`, centang hapus branch `tambah-brief`. GitHub otomatis memindahkan tujuan PR #3 ke `main`.
2. Merge **PR #3**, centang hapus branch `tugas-4-error`. Tujuan PR #4 otomatis pindah ke `main`.
3. Merge **PR #4**.
4. Hapus branch `tugas-4` (usang).

Setelah itu `main` berisi `BRIEF.md` (versi baru), `index.html` (semua tugas #1–#6), dan `HANDOFF.md`.

> Jika GitHub tidak memindahkan tujuan PR secara otomatis, buka PR-nya → **Edit** → ganti *base* ke `main`.

---

## 3. Progres checklist

Checklist lengkap ada di `BRIEF.md`. Status per tugas:

| # | Tugas | Status | Di mana |
|---|---|---|---|
| 1 | Bahan per porsi → HPP muncul | ✅ Selesai, menunggu merge | PR #4 |
| 2 | Biaya lain per porsi → HPP ikut naik | ✅ Selesai, menunggu merge | PR #4 |
| 3 | Margin → harga jual & laba per porsi | ✅ Selesai, menunggu merge | PR #4 |
| 4 | Pesan error yang jelas | ✅ Selesai, menunggu merge | PR #3 |
| 5 | Proyeksi 30 porsi | ✅ Selesai, menunggu merge | PR #4 |
| 6 | Nyaman satu tangan di HP | ✅ Selesai (diuji di 360px), **perlu dicoba di HP sungguhan** | PR #4 |

Semua tugas di checklist sudah dikerjakan. Yang tersisa: merge, deploy ke Vercel, uji di HP sungguhan, dan konfirmasi definisi margin (bagian 8).

---

## 4. Isi `index.html` saat ini (tugas #1–#6)

### Struktur halaman
1. Header kuning: judul dan satu kalimat penjelasan.
2. Kartu **Bahan per porsi**: baris bahan (nama, harga beli, isi per kemasan, jumlah pakai) dengan biaya per porsi di tiap baris, tombol tambah/hapus, dan total bahan. Awalnya ada 2 baris kosong.
3. Kartu **Biaya lain per porsi**: baris biaya (nama, Rp per porsi), tombol tambah/hapus, dan total. Awalnya ada 1 baris kosong.
4. Kartu **Margin**: satu kolom `%` dengan penjelasan arti margin.
5. Tombol **Periksa isian**.
6. Kartu **Hasil**: HPP per porsi (dengan rincian bahan + biaya lain), harga jual, laba per porsi, **proyeksi 30 porsi** (uang masuk, modal, laba), dan status isian.
7. **Ringkasan menempel di bawah layar**: HPP, harga jual, dan laba per porsi selalu terlihat.

### Rumus
- Biaya bahan per porsi = harga beli ÷ isi per kemasan × jumlah pakai
- HPP = total bahan + total biaya lain
- Harga jual = HPP ÷ (1 − margin/100); laba = harga jual − HPP
- Proyeksi = nilai per porsi × 30 (konstanta `PROYEKSI`)
- Angka dihitung tanpa pembulatan; pembulatan ke rupiah hanya saat ditampilkan.

### Konvensi kode yang wajib diikuti tugas berikutnya

| Hal | Aturan |
|---|---|
| ID kolom bahan | `n_<rowId>` nama, `h_<rowId>` harga, `i_<rowId>` isi, `p_<rowId>` pakai |
| ID kolom biaya lain | `ln_<rowId>` nama, `lv_<rowId>` nilai |
| ID margin | `m` |
| ID pesan error | `e-<id kolom>` |
| Aturan validasi | Atribut `data-rule` pada input: `nama`, `harga`, `isi`, `pakai`, `biaya`, `margin`. Logikanya ada di objek `RULES`. |
| Tanda kolom salah | `aria-invalid="true"` (CSS memberi warna merah) |
| Data baris | Array `bahan` dan `lain` hanya menyimpan `{id}`; nilai dibaca dari DOM. Fungsi `render()` mempertahankan nilai yang sudah diketik. |
| Membaca angka | Fungsi `num(s)`: titik = pemisah ribuan, koma = desimal, mendukung minus dari keyboard HP (`−`). Mengembalikan `null` untuk kosong, `NaN` untuk bukan angka. |
| Format rupiah | Kolom `harga` dan `biaya` diformat otomatis dengan titik ribuan saat diketik. |
| Gerbang hasil | Di `update()`: **HPP** tampil jika minimal 1 bahan terisi dan tidak ada isian bahan/biaya yang salah; **harga jual, laba, dan proyeksi** tampil jika margin juga benar. `window.semuaValid()` tetap tersedia untuk mengecek semua isian sekaligus. Hasil yang salah tidak pernah ditampilkan (diganti "–"). |
| Kapan error tampil | Error "kosong" baru muncul setelah kolom ditinggalkan (`focusout`) atau setelah tombol *Periksa isian* ditekan (`showAll`). Error nilai salah (0, negatif, bukan angka) langsung muncul saat diketik. |
| Baris kosong | Baris bahan yang keempat kolomnya kosong, dan baris biaya lain yang nama **dan** nilainya kosong, dilewati (tidak dianggap salah). |

### Validasi yang sudah ada
- Kosong, bukan angka, negatif, dan nol untuk: harga beli, isi kemasan, jumlah pakai, biaya lain.
- Margin: kosong, bukan angka, negatif, dan ≥ 100%.
- Nama bahan wajib diisi.

---

## 5. Keputusan yang sudah diambil

| Topik | Keputusan | Alasan |
|---|---|---|
| Definisi margin | **Dari harga jual**: harga = HPP ÷ (1 − margin) | Tertulis di tes tugas #3. Kalau pemilik ternyata berpikir *markup* (HPP × (1 + margin)), ubah rumus **dan** tesnya di `BRIEF.md`. |
| Satuan bahan | Isi kemasan dan jumlah pakai dalam **satuan yang sama** (mis. 1000 gram, pakai 100 gram). Belum ada konversi kg ↔ gram. | Sesuai brief asli. Konversi masuk daftar ide (bagian 8). |
| Biaya lain | Diisi **per porsi** | Sesuai brief asli. |
| Penyimpanan | **Tidak ada** (tidak memakai localStorage) | Non-goal "tanpa riwayat". |
| Font & aset | Hanya font bawaan sistem, tanpa file atau CDN dari luar | Ringan untuk HP dengan sinyal lemah. |
| Warna | Kuning `#f6c026`, tinta coklat tua, merah untuk error; mendukung mode gelap lewat `light-dark()` | — |

### Angka uji dari `BRIEF.md` (dipakai untuk verifikasi)
- #1: Beras Rp15.000 / 1000 g, pakai 100 g + Telur Rp2.000 / 1, pakai 1 → **HPP Rp3.500**
- #2: + Kemasan Rp1.500 → **HPP Rp5.000**
- #3: HPP Rp5.000, margin 30% → **harga Rp7.143, laba Rp2.143**
- #5: → **laba 30 porsi Rp64.286**

---

## 6. Cara kerja dengan Claude Code

### Alur per tugas
Satu tugas = satu branch = satu PR. Prompt yang dipakai selama ini:

```
Baca BRIEF.md dan HANDOFF.md. Kerjakan HANYA tugas #N dari checklist.
Buat dalam SATU file index.html, tanpa framework, tanpa library baru.
Mulai dengan Plan Mode. Setelah selesai: push ke branch baru + buat PR
berjudul 'tugas #N', lalu berhenti.
```

### Aturan main
- Ubah **hanya** `index.html` untuk tugas kode. Update tabel progres dan bagian 4 di `HANDOFF.md` di PR yang sama.
- Jangan menghapus atau mengganti nama `data-rule`, ID kolom, ID hasil (`rH`, `rP`, `rL`, `pP`, `pH`, `pL`, `sH`, `sP`, `sL`), atau `semuaValid()`.
- Setiap PR mencantumkan: apa yang dikerjakan, apa yang sengaja belum dikerjakan, dan hasil tes dengan angka dari `BRIEF.md`.
- Rencana teknis dibuat dengan **Plan Mode** saat mulai build, tidak ditulis di `BRIEF.md`.

### Cara mengetes
- **Cepat:** buka `index.html` langsung di browser (tidak perlu server).
- **Di HP:** buka link preview Vercel dari PR (setelah bagian 7 disiapkan).
- **Otomatis (opsional):** selama ini logika diuji dengan `jsdom` di Node: memuat `index.html`, mengisi kolom lewat event `input` dan `focusout`, lalu memeriksa teks hasil dan pesan error.

---

## 7. Deploy ke Vercel

Status: akun Vercel `anioey3-1890` (Hobby) sudah ada dan tersambung ke Claude, tapi **belum ada project**.

### Langkah setup (sekali saja)
1. Pastikan akun GitHub sudah tersambung ke Vercel (Vercel → Settings → Git).
2. **Add New → Project →** pilih repo `anioey3/mbcl4-latihan` → **Import**.
3. Pengaturan project:
   - **Framework Preset:** Other
   - **Build Command:** kosong (tidak ada build)
   - **Output Directory:** kosong / root (`index.html` ada di root repo)
   - **Production Branch:** `main`
4. **Deploy.**

### Setelah tersambung
- Setiap merge ke `main` → deploy **production** otomatis.
- Setiap PR → link **preview** otomatis di halaman PR, untuk dites di HP sebelum merge.
- Tidak perlu `vercel.json` selama aplikasinya tetap satu file statis.

### Catatan
- Paket Hobby untuk pemakaian pribadi/non-komersial, cukup untuk latihan dan training. Kalau nanti dipakai untuk bisnis, cek ketentuan paket Pro.
- Link production bisa dibuka siapa saja yang punya link. Jangan masukkan data asli yang sensitif ke kode.

---

## 8. Masalah yang diketahui & ide versi berikutnya

### Perlu diputuskan
- **Definisi margin vs markup** (bagian 5). Sebaiknya dikonfirmasi ke calon pemakai sebelum tugas #3.

### Ide (di luar checklist; jangan dikerjakan tanpa persetujuan)
Pernah dibuat sebagai prototipe terpisah (artifact Claude "Hitung HPP per porsi"), bisa dijadikan referensi:
- Banyak menu dengan daftar bahan bersama
- Biaya lain diisi per hari atau per bulan, lalu dibagi rata ke porsi
- Konversi satuan (kg/gram/ons, liter/ml/sdm/sdt) dan "1 bungkus untuk N porsi"
- Target untung dalam Rupiah, persentase susut, "bahan boleh naik X% sebelum rugi"
- Simpan isian di HP, tombol kirim ke WhatsApp

Semua ini **mengubah brief** (beberapa bertentangan dengan non-goal). Masukkan ke `BRIEF.md` dulu sebelum dibangun.

---

## 9. Checklist serah-terima

- [ ] Merge PR #2 → PR #3 → PR #4 (urutan bagian 2)
- [ ] Hapus branch `tugas-4`
- [x] `HANDOFF.md` masuk lewat PR #4
- [ ] Buat project Vercel (bagian 7) dan cek link production terbuka di HP
- [ ] Konfirmasi definisi margin
- [ ] Uji semua tes `BRIEF.md` di HP sungguhan lewat link Vercel
- [ ] Untuk fitur baru: tambahkan dulu ke `BRIEF.md`, lalu kerjakan di Claude Code dengan prompt di bagian 6
