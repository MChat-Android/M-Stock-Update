# M Stock Update

Repository publik khusus distribusi pembaruan aplikasi **M Stock**.

## Isi rilis

Setiap rilis terbaru menyediakan dua aset:

- `M-Stock.apk` — APK Android bertanda tangan resmi.
- `version.json` — nomor versi, URL APK, SHA-256, dan catatan pembaruan.

Aplikasi M Stock membaca informasi versi dari:

`https://github.com/MChat-Android/M-Stock-Update/releases/latest/download/version.json`

## Alur penerbitan

1. Kode sumber dan proses build tetap berada di repository privat [M-Stock](https://github.com/MChat-Android/M-Stock).
2. GitHub Actions membangun APK release menggunakan keystore rilis yang sama.
3. Workflow menerbitkan APK dan `version.json` ke bagian Releases repository ini.
4. M Stock memeriksa nomor versi, mengunduh APK, memverifikasi SHA-256, lalu meminta konfirmasi pemasangan Android.

## Keamanan dan pemeliharaan

- Jangan mengunggah keystore, password, token, atau kode sumber privat ke repository ini.
- APK pembaruan wajib ditandatangani dengan sertifikat yang sama dengan aplikasi yang sudah terpasang.
- SHA-256 digunakan untuk mendeteksi APK yang rusak atau tidak sesuai dengan metadata rilis.
- Pemasangan tetap memerlukan persetujuan pengguna melalui Android.

## Pengaturan wajib pada repository privat M-Stock

Tambahkan GitHub Actions repository secret bernama `MSTOCK_UPDATE_TOKEN`. Token harus memiliki izin **Contents: Read and write** hanya untuk repository `MChat-Android/M-Stock-Update`. Secret ini dipakai workflow privat untuk menerbitkan aset rilis ke repository publik. Jangan menaruh token di kode sumber atau file repository.
