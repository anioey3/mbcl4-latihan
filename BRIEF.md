# BRIEF

masalah: penjual makanan menentukan harga menurut feeling sering ga sadar marginnya tipis, bahkan rugi, karena biaya operasional di luar bahan tidak pernah dihitung

Pemakai: penjual warung

Fitur inti: rincian bahan per porsi(Harga beli + isi per kemasan+jumlah pakai); biaya lain per porsi (tenaga kerja/listrik/gas/transport/kemasan/sewa); hpp per porsi: margin&harga jual: laba per porsi + proyeksi 30 porsi

non goals: tanpa login, tanpa riwayat, tanpa stok, tanpa cetak struk, tanpa kurs otomatis-semua angka diisi manual

selesaikan jika: isi 2 bahan - hpp muncul; biaya lain diisi - hpp ikut naik, margin diubah: isi kosong/harha nol/%negatif- pesan error jelas; nyaman dipakai satu tangan dari hp

satu kalimat aktif: alat utk penjual makanan yang tahu pasti untung per porsinya, bukan menebak

---

## Checklist Tugas

Urut dari yang paling penting. Setiap tugas bisa dites sendiri.

- [ ] **#1 Bahan per porsi → HPP muncul**
  Isi nama bahan, harga beli, isi per kemasan, dan jumlah pakai per porsi; bisa tambah dan hapus bahan.
  *Tes:* Beras Rp15.000 isi 1000 g pakai 100 g, ditambah Telur Rp2.000 isi 1 pakai 1 → HPP per porsi **Rp3.500**.

- [ ] **#2 Biaya lain per porsi → HPP ikut naik**
  Daftar biaya di luar bahan (tenaga kerja, listrik, gas, transport, kemasan, sewa) dalam rupiah per porsi; ikut dijumlahkan ke HPP.
  *Tes:* dari tes #1, isi Kemasan Rp1.500 → HPP naik dari **Rp3.500** ke **Rp5.000**.

- [ ] **#3 Margin → harga jual & laba per porsi**
  Isi margin (%) → tampil harga jual dan laba per porsi. Margin dihitung dari harga jual: harga = HPP ÷ (1 − margin).
  *Tes:* HPP Rp5.000, margin 30% → harga jual **Rp7.143**, laba **Rp2.143** per porsi.

- [ ] **#4 Pesan error yang jelas**
  Isian kosong, harga nol, dan persen negatif memunculkan pesan di dekat kolomnya, kolomnya ditandai merah, dan hasil yang salah tidak ditampilkan.
  *Tes:* kosongkan margin, isi harga beli 0, isi margin −5 → masing-masing muncul pesan yang menyebut apa yang salah dan cara membetulkannya.

- [ ] **#5 Proyeksi 30 porsi**
  Tampilkan total uang masuk, total modal, dan laba untuk 30 porsi.
  *Tes:* dari tes #3 → laba 30 porsi **Rp64.286**.

- [ ] **#6 Nyaman satu tangan di HP**
  Satu kolom; tidak ada geser ke samping di layar 360px; target sentuh minimal 44px; keyboard angka muncul untuk isian angka; ringkasan HPP, harga jual, dan laba selalu terlihat di bawah layar.
  *Tes:* buka di HP sungguhan dan selesaikan tes #1–#5 dengan satu tangan.
