# Objex

Aplikasi deteksi objek sehari-hari yang berjalan **100% offline** di Android berbasis **RF-DETR** (Apache 2.0).

## Fitur Utama
- **Dua mode model:** switch langsung antara **COCO (80 kelas, cepat)** dan **Objects365 (365 kelas, lebih lengkap)**.
- **Live Camera & Pilih Foto:** dukungan deteksi real-time dengan tombol ganti kamera depan/belakang, atau deteksi dari galeri.
- **Kontrol Threshold:** atur sensitivitas deteksi langsung dari layar utama untuk meminimalkan *false positive*.
- **Otomatis ikuti perangkat:** tema terang/gelap dan bahasa (Indonesia/Inggris) menyesuaikan pengaturan HP.
- **Sepenuhnya offline:** semua inferensi berjalan lokal di perangkat menggunakan ONNX Runtime tanpa kirim data ke server.

## Download & Install
1. Buka tab **Releases** di repo ini dan download file `app-release.apk` terbaru.
2. Buka file APK di HP Android (minimal Android 7.0 / API 24).
3. Izinkan **Install unknown apps** untuk browser jika diminta, lalu lanjutkan instalasi.
4. Berikan izin **Camera** saat aplikasi pertama kali dibuka.

## Lisensi & Model
- **RF-DETR** (Apache 2.0) — model COCO 80 kelas & Objects365 365 kelas.
