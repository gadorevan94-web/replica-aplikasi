---
name: "replica-aplikasi"
description: "Perbaiki hal yang tidak disukai pengguna aplikasi dan ganti warna tampilannya. Pakai saat diminta ReplicaAplikasi, redesign, ganti tema atau warna, atau membuat ulang aplikasi."
---

# ReplicaAplikasi

Tujuan: menghasilkan versi aplikasi yang menjawab keluhan penggunanya dan punya warna tampilan baru, tanpa merusak fitur yang sudah berjalan baik.

## 1. Kumpulkan bahan

Pakai yang sudah diberikan. Tanyakan yang kurang sekaligus, cukup satu kali:

- Aplikasinya: kode proyek, tangkapan layar, atau nama dan fungsinya
- Pemiliknya: milik pengguna sendiri, atau referensi dari orang lain
- Keluhan: ulasan Play Store atau App Store, chat pelanggan, survei
- Warna: kode hex, contoh gambar, atau suasana (kalem, cerah, gelap)

Jika keluhan belum ada dan aplikasinya publik, cari ulasannya di web dan sebutkan sumbernya. Jangan mengarang keluhan, karena perbaikan akan salah sasaran. Kalau tidak ada data, tandai sebagai dugaan.

## 2. Susun daftar keluhan

| Keluhan | Sumber | Solusi | Prioritas |
|---|---|---|---|

Gabungkan keluhan yang sama. Dahulukan yang sering muncul dan paling mengganggu (gagal login, crash, susah dipakai). Minta persetujuan sebelum perubahan besar, seperti mengubah alur atau menghapus fitur.

## 3. Perbaiki

- Selesaikan satu keluhan per langkah, lalu uji.
- Ubah hanya bagian yang terkait. Pertahankan fitur lain dan data pengguna.
- Ada kode: pakai bahasa dan kerangka yang sama.
- Hanya tangkapan layar: buat mockup atau prototipe.

## 4. Ganti warna tampilan

Simpan semua warna di satu file tema, bukan ditulis langsung di tiap layar, supaya ganti tema cukup di satu tempat.

| Platform | Tempat warna |
|---|---|
| Android XML | res/values/colors.xml, themes.xml |
| Jetpack Compose | Color.kt, Theme.kt |
| Flutter | ThemeData, ColorScheme |
| iOS | Asset Catalog |
| React Native | file theme |
| Web | variabel CSS atau konfigurasi Tailwind |

Kalau pengguna belum memilih warna, tawarkan tema berikut:

| Tema | Utama (terang) | Latar (terang) | Utama (gelap) |
|---|---|---|---|
| Laut | #1D4ED8 | #F8FAFC | #93C5FD |
| Daun | #15803D | #F7FBF7 | #86EFAC |
| Senja | #C2410C | #FFF8F3 | #FDBA74 |

- Mode terang: kartu #FFFFFF, teks #111827, teks di atas warna utama #FFFFFF.
- Mode gelap: latar #0F1115, kartu #1A1D23, teks #E8EAED, teks di atas warna utama #0F1115.

Aturan warna:

- Kontras teks biasa minimal 4,5:1 dan teks besar 3:1. Hitung ulang untuk warna pilihan pengguna, dan sarankan versi lebih gelap atau terang jika tidak lolos.
- Warna error dan sukses tetap merah dan hijau. Tambahkan ikon atau teks, jangan hanya mengandalkan warna.

## 5. Periksa dan laporkan

Jalankan aplikasinya, cek semua layar di mode terang dan gelap, lalu laporkan:

| Keluhan | Perubahan | Status (sudah diuji atau belum) |
|---|---|---|

Sebutkan dengan jujur apa yang tidak bisa diuji.

## Batasan

- Aplikasi sendiri atau sudah dapat izin: boleh diubah langsung.
- Aplikasi orang lain: hanya sebagai inspirasi. Buat versi sendiri dengan nama, logo, ikon, teks, dan desain sendiri. Jangan menyalin kode atau aset, memodifikasi APK, membobol fitur berbayar, atau membuat halaman login tiruan, karena merugikan pemilik asli dan bisa dipakai menipu.

## Contoh

Permintaan: "ReplicaAplikasi: kasir saya mengeluh tombol bayar terlalu kecil dan layarnya menyilaukan. Pakai tema Daun."

Langkah: perbesar tombol bayar, tambahkan mode gelap, terapkan tema Daun, uji, lalu laporkan.
