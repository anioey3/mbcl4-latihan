# BRIEF — Hitung Modal per Porsi (warung makan)

## Masalah
Penjual makanan menentukan harga berdasarkan feeling. Mereka sering tidak sadar marginnya tipis atau bahkan rugi, karena biaya di luar bahan (tenaga, gas, listrik, transport, sewa, kemasan) dan bahan yang susut atau tidak laku tidak pernah dihitung. Satu warung biasanya menjual beberapa menu yang memakai bahan yang sama.

## Pemakai
Penjual warung makan (pemilik). Bisa juga diisi oleh anak atau admin, lalu ringkasannya dikirim ke pemilik lewat WhatsApp.
Memakai HP Android biasa, sering dengan satu tangan dan sinyal yang tidak selalu bagus.

## Satu kalimat
Alat untuk penjual warung supaya tahu pasti modal dan untung setiap porsi di semua menunya, bukan menebak.

## Fitur inti
1. **Isi data warung sekali:** daftar bahan belanja (harga beli, isi kemasan, satuan) dan biaya di luar bahan (per hari atau per bulan), plus persentase susut.
2. **Resep per menu → modal per porsi:** pilih bahan dari daftar, isi jumlah pakai (dengan konversi satuan), lalu modal per porsi dihitung sudah termasuk bagian biaya di luar bahan dan susut.
3. **Harga jual & untung:** dari target untung (Rp atau %), keluar harga jual saran. Harga jual sendiri bisa dicek. Ditampilkan untung per porsi, per hari, per bulan, dan status setiap menu (aman / untung tipis / rugi).

## Keputusan desain
| Topik | Keputusan |
|---|---|
| Jumlah menu | Banyak menu; bahan dipakai bersama oleh semua menu |
| Pembagian biaya di luar bahan | **Rata per porsi**: total biaya per hari ÷ total porsi semua menu per hari |
| Target untung | Bawaan dalam **Rupiah per porsi**; bisa diganti ke **% dari harga jual** (margin, bukan markup) |
| Satuan | Beli kg → pakai gram/ons/kg; beli liter → pakai ml/sdm (15 ml)/sdt (5 ml)/liter; satuan hitung (butir, potong, pcs, dll.) dipakai apa adanya; bumbu bisa diisi "1 kemasan untuk N porsi" |
| Kemasan jualan | Box, cup, dan kantong dimasukkan sebagai bahan |
| Susut | Satu angka % untuk semua menu, menaikkan biaya bahan |
| Penyimpanan | Isian terakhir disimpan di HP itu saja (localStorage); tanpa akun |
| Proyeksi | Untung per hari dan per bulan (porsi per hari × hari jualan per bulan) |
| Istilah | "Modal per porsi" (HPP), "untung" |

## Non-goals
- Tanpa login atau akun
- Tanpa riwayat hitungan lama (hanya isian terakhir yang diingat)
- Tanpa stok atau persediaan
- Tanpa cetak struk
- Tanpa kurs atau harga otomatis; semua angka diisi manual
- Belum ada pembagian biaya yang proporsional per menu (lihat Catatan)

## Teknis
- Satu file `index.html`, tanpa framework, tanpa library dari luar, tanpa font dari luar
- Satu kolom untuk HP, tab di bawah layar: **Bahan · Biaya · Menu · Hasil**
- Target sentuh minimal 44px, input 16px, keyboard angka muncul untuk isian angka
- Tampilan terang dan gelap

## Checklist tugas
- [ ] **#1 Kerangka:** header, 4 tab di bawah layar, perpindahan tab, tata letak satu kolom untuk HP
- [ ] **#2 Tab Bahan:** tambah/hapus bahan; nama, harga beli, isi kemasan, satuan; pesan error per bahan; tampilkan menu yang memakai bahan itu
- [ ] **#3 Tab Biaya:** tambah/hapus biaya per hari/per bulan; hari jualan per bulan; susut %; total per hari dan bagian per porsi
- [ ] **#4 Tab Menu – resep:** pilih/tambah/hapus menu (chip); porsi terjual per hari; baris resep (pilih bahan, jumlah, satuan dengan konversi, opsi "porsi per kemasan"); biaya per baris dan total bahan per porsi
- [ ] **#5 Modal per porsi:** bahan × (1 + susut) + biaya di luar bahan dibagi rata = modal per porsi; bar perbandingan bahan vs biaya lain dan kalimat penjelasnya
- [ ] **#6 Harga jual:** target Rp/%; pembulatan Rp500/Rp1.000; harga jual sendiri (opsional); harga saran, untung per porsi/hari/bulan; status dan peringatan; "bahan boleh naik X% sebelum rugi"; ringkasan menempel di bawah layar
- [ ] **#7 Tab Hasil:** daftar semua menu dengan status dan untung per hari; total untung per hari dan per bulan; ketuk menu untuk membukanya
- [ ] **#8 Simpan isian:** simpan otomatis di HP; tombol "Hapus semua" dengan konfirmasi tekan dua kali
- [ ] **#9 Bagikan:** tombol Kirim ke WhatsApp dan Salin ringkasan
- [ ] **#10 Contoh & uji:** tombol "Isi contoh warung" (4 menu); uji semua kriteria selesai di HP sungguhan

## Selesai jika
1. Isi 2 bahan di tab Bahan, pakai keduanya di resep satu menu → modal per porsi muncul.
2. Isi biaya di luar bahan dan porsi per hari → modal per porsi ikut naik.
3. Ubah susut dari 0 ke 5% → biaya bahan naik 5%.
4. Beli minyak per liter dan pakai 2 sdm → biaya dihitung dari 30 ml.
5. Pesan error yang jelas untuk: isian wajib yang kosong, harga beli nol, isi kemasan nol, harga jual nol, target negatif, margin ≥ 100%, dan biaya per hari tanpa porsi per hari.
6. Harga jual sendiri di bawah modal → muncul peringatan "Rugi Rp… setiap porsi" beserta harga saran.
7. Tutup lalu buka lagi aplikasinya → isian masih ada.
8. Tombol Kirim ke WhatsApp membuka WhatsApp dengan ringkasan semua menu.
9. Nyaman dipakai dengan satu tangan di HP; tidak ada yang terpotong atau tergeser ke samping di layar 360px.

## Catatan / versi berikutnya
- Pembagian rata membuat menu murah (misalnya minuman) menanggung biaya di luar bahan yang sama besarnya dengan menu berat, sehingga untungnya terlihat lebih kecil dari kenyataan. Kandidat perbaikan: pembagian sebanding harga jual atau waktu masak.
- Susut per menu, bukan satu angka untuk semua menu.
- Mode offline penuh (PWA) setelah di-hosting sendiri, misalnya di Vercel.
